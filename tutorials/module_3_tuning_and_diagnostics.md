# Module 3: Advanced JVM Tuning & Diagnostics

> **HFT Context:** Your trading engine is live. Suddenly p99 latency spikes
> from 50 µs to 800 µs. This module gives you the exact tools to diagnose
> and fix production JVM problems under fire.

---

## 3.1 Production JVM Flag Reference for Sub-Millisecond Trading

### The Canonical HFT JVM Start Script

```bash
#!/bin/bash
# hft-launcher.sh – Production JVM flags for an HFT Order Execution Engine
# Hardware: Linux x86-64, 64-core server, 256 GB RAM

java \
  # ── Heap Sizing ────────────────────────────────────────────────────────
  -Xms16g \                          # Min heap = Max heap → avoid resize pauses
  -Xmx16g \                          # Fix heap at 16 GB
  -XX:+AlwaysPreTouch \              # Zero all heap pages at startup (no page fault during trading)

  # ── GC Algorithm ───────────────────────────────────────────────────────
  -XX:+UseZGC \                      # Sub-ms pauses; production-ready JDK 15+
  -XX:SoftMaxHeapSize=14g \          # ZGC targets 14g; 2g headroom before OOM
  -XX:ZCollectionInterval=0 \        # ZGC: collect only when needed (not on timer)

  # ── JIT Compiler ───────────────────────────────────────────────────────
  -XX:+TieredCompilation \           # ON by default; verify it's not disabled
  -XX:ReservedCodeCacheSize=512m \   # Plenty of space for compiled hot methods
  -XX:+OptimizeStringConcat \        # Avoid StringBuilder allocation in logging
  -XX:+UseStringDeduplication \      # Deduplicate repeated instrument symbols

  # ── Inlining Tuning ────────────────────────────────────────────────────
  -XX:MaxInlineSize=70 \             # Allow slightly larger methods to be inlined
  -XX:FreqInlineSize=600 \           # Hot methods up to 600 bytecodes can inline

  # ── OS & Threading ─────────────────────────────────────────────────────
  -XX:+UseNUMA \                     # NUMA-aware allocation (multi-socket servers)
  -Djava.lang.Thread.affinity=true \ # Enable CPU affinity (with numactl wrapper)

  # ── Startup & Profiling ────────────────────────────────────────────────
  -XX:+FlightRecorder \              # Enable JFR profiling (near-zero overhead)
  -XX:StartFlightRecording=duration=24h,filename=/logs/hft_$(date +%Y%m%d).jfr \

  # ── Diagnostics (disable in ultra-prod, enable for profiling runs) ─────
  # -XX:+PrintCompilation \
  # -XX:+PrintInlining \
  # -Xlog:gc*:file=/logs/gc.log:time,uptime,level,tags \

  # ── Main Class ─────────────────────────────────────────────────────────
  -cp /opt/hft/lib/*:/opt/hft/hft-engine.jar \
  com.hft.engine.Main
```

### Flag-by-Flag Explanation Table

| Flag | Purpose | HFT Implication |
|------|---------|-----------------|
| `-Xms == -Xmx` | Prevent heap resize | Heap resize triggers stop-the-world pause |
| `-XX:+AlwaysPreTouch` | Pre-fault all memory pages | Eliminates page fault latency spikes mid-trade |
| `-XX:+UseZGC` | Sub-ms GC pauses | G1 can pause 50-200ms; ZGC <1ms |
| `-XX:ReservedCodeCacheSize=512m` | Code cache space | Cache overflow → de-optimisation → 10x slowdown |
| `-XX:+UseNUMA` | NUMA allocation | Cross-socket memory access adds ~60ns vs local |

---

## 3.2 Heap Dump Analysis – Diagnosing a Memory Leak in the Audit Log

### Scenario: Trade Audit Array Growing Without Bound

```java
/**
 * BuggyAuditLog.java – Intentionally leaks ExecutionReports
 *
 * Symptom: Old Gen fills up over 6 hours → Full GC → 500ms pause
 * → Trading engine misses order book updates → P&L loss
 */
public class BuggyAuditLog {
    // BUG: This list is never trimmed or rotated
    // ExecutionReport objects accumulate for the ENTIRE trading day
    private static final List<ExecutionReport> ALL_FILLS = new ArrayList<>();

    public static void recordFill(ExecutionReport r) {
        ALL_FILLS.add(r); // ← memory leak!
    }

    // Fix: Bound the list or use an off-heap Chronicle Map / ring buffer
}
```

### How to Capture a Heap Dump

**Method 1: On OOM (automatic)**
```bash
java -XX:+HeapDumpOnOutOfMemoryError \
     -XX:HeapDumpPath=/dumps/hft_oom.hprof \
     com.hft.engine.Main
```

**Method 2: On-demand from running process**
```bash
# Find the PID
jps -l
# Capture dump (process PAUSES during dump – schedule during off-market hours)
jcmd <PID> GC.heap_dump /dumps/hft_live.hprof
# Or with jmap:
jmap -dump:format=b,file=/dumps/hft_live.hprof <PID>
```

### Parsing with Eclipse MAT (Memory Analyser Tool)

**Step-by-step workflow:**

```
1. Open MAT → File → Open Heap Dump → select hft_oom.hprof

2. Run "Leak Suspects Report"
   MAT will identify:
     Problem 1: java.util.ArrayList @ 0x7f3a2b00
                Total: 3.2 GB (89% of heap)
                → Retained by: BuggyAuditLog.ALL_FILLS

3. OQL Query to count ExecutionReport instances:
   SELECT COUNT(*) FROM com.hft.ExecutionReport
   → Returns: 18,400,000 objects (one per fill over 6 hours)

4. Histogram View (sorted by Shallow Heap):
   Class                        | Objects   | Shallow Heap | Retained Heap
   com.hft.ExecutionReport      | 18,400,000| 2.1 GB       | 3.2 GB
   java.lang.String (instrument)| 36,800,000| 0.8 GB       | 0.9 GB

5. Path to GC Root from one ExecutionReport:
   ExecutionReport → ArrayList.elementData[] → BuggyAuditLog.ALL_FILLS
   → Class: BuggyAuditLog (static field = GC root)
```

### The Fix – Bounded Ring Buffer Audit Log

```java
import java.util.concurrent.ArrayBlockingQueue;

/**
 * FixedAuditLog.java
 *
 * Keeps only the last MAX_FILLS ExecutionReports in memory.
 * Older fills are written asynchronously to a Chronicle Map / disk.
 */
public class FixedAuditLog {
    private static final int MAX_FILLS = 100_000; // ~10 MB at 100 bytes/report

    // Fixed-capacity queue; oldest entries evicted automatically
    private final ArrayBlockingQueue<ExecutionReport> recentFills =
        new ArrayBlockingQueue<>(MAX_FILLS);

    public void recordFill(ExecutionReport r) {
        if (!recentFills.offer(r)) {
            // Queue full: drain oldest, then retry (or write to disk)
            recentFills.poll(); // discard oldest
            recentFills.offer(r);
        }
    }

    public int size() { return recentFills.size(); }
}
```

---

## 3.3 Troubleshooting OutOfMemoryError Types

### OOM Taxonomy for HFT Engineers

```
java.lang.OutOfMemoryError: Java heap space
  → Old Gen is full. Causes: memory leak, undersized heap, data accumulation.
  → Tools: Heap dump + MAT.

java.lang.OutOfMemoryError: GC overhead limit exceeded
  → GC spending >98% of time collecting, recovering <2% of heap.
  → Usually indicates a memory leak or heap too small for workload.

java.lang.OutOfMemoryError: Metaspace
  → Too many class definitions loaded. Check: dynamic code generation,
    classloader leaks (common in hot-deploy frameworks).
  → Fix: -XX:MaxMetaspaceSize=512m + investigate classloader leaks.

java.lang.OutOfMemoryError: Direct buffer memory
  → Off-heap direct buffers not released. Fix: explicit cleaner calls.

java.lang.OutOfMemoryError: Unable to create new native thread
  → OS thread limit reached. Fix: reduce -Xss (stack size), use virtual threads.
```

---

## 3.4 Thread Dump Analysis – Diagnosing Order-Matching Contention

### Capture a Thread Dump

```bash
# Method 1: jstack (external, non-invasive)
jstack <PID> > /tmp/thread_dump_$(date +%H%M%S).txt

# Method 2: jcmd (preferred – more complete)
jcmd <PID> Thread.print > /tmp/thread_dump.txt

# Method 3: kill -3 (SIGQUIT) – dumps to stdout
kill -3 <PID>
```

### Reading a Thread Dump – Contention on OrderBook

```
# Snippet from thread_dump.txt showing a deadlock-adjacent scenario:

"order-matching-thread" #12 prio=10 os_prio=0 cpu=5842.00ms elapsed=3.45s
   java.lang.Thread.State: BLOCKED (on object monitor)
    at com.hft.OrderBook.addOrder(OrderBook.java:87)
    - waiting to lock <0x00000007a1b2c3d4> (a com.hft.OrderBook)
    at com.hft.MatchingEngine.processOrder(MatchingEngine.java:203)

"market-data-thread" #8 prio=10 os_prio=0 cpu=1203.00ms elapsed=3.45s
   java.lang.Thread.State: BLOCKED (on object monitor)
    at com.hft.OrderBook.updateBid(OrderBook.java:124)
    - waiting to lock <0x00000007a1b2c3d4> (a com.hft.OrderBook)
    at com.hft.MarketDataHandler.onTick(MarketDataHandler.java:67)

"risk-check-thread" #15 prio=5 os_prio=0 cpu=344.00ms elapsed=3.45s
   java.lang.Thread.State: RUNNABLE
    at com.hft.RiskEngine.checkExposure(RiskEngine.java:55)
    - locked <0x00000007a1b2c3d4> (a com.hft.OrderBook)
    at com.hft.RiskEngine.preTradeCheck(RiskEngine.java:31)
```

**Analysis:**
- `risk-check-thread` HOLDS the lock on `OrderBook` (0x00000007a1b2c3d4)
- `order-matching-thread` and `market-data-thread` are BLOCKED waiting
- Fix: Replace `synchronized` with a lock-free SPSC queue (see Module 4)

---

## 3.5 Java Flight Recorder (JFR) – Microsecond Profiling

JFR is a production-safe, always-on profiler with overhead < 1%.

### Starting JFR Programmatically

```java
import jdk.jfr.Configuration;
import jdk.jfr.Recording;
import java.io.IOException;
import java.nio.file.Path;
import java.time.Duration;

/**
 * JFR Profiler Wrapper for HFT Engine
 *
 * Usage: Call startRecording() before market open,
 *        stopAndSave() after market close.
 *
 * Requires: JDK 11+ (JFR is free/open since JDK 11)
 * Run: java --enable-preview -XX:+FlightRecorder JfrProfilerDemo
 */
public class JfrProfilerDemo {

    private static Recording recording;

    public static void startRecording(String sessionName) throws IOException {
        // Use "profile" configuration for detailed method profiling
        // Use "default" for minimal overhead continuous recording
        Configuration config = Configuration.getConfiguration("profile");
        recording = new Recording(config);
        recording.setName(sessionName);

        // Capture GC events, JIT compilations, lock contention, thread park
        recording.enable("jdk.GarbageCollection").withThreshold(Duration.ofMillis(1));
        recording.enable("jdk.JavaMonitorWait").withThreshold(Duration.ofMicros(100));
        recording.enable("jdk.JavaMonitorEnter").withThreshold(Duration.ofMicros(50));
        recording.enable("jdk.MethodSample").withPeriod(Duration.ofMillis(10));

        recording.setMaxSize(500 * 1024 * 1024); // 500 MB rolling file
        recording.start();
        System.out.println("[JFR] Recording started: " + sessionName);
    }

    public static void stopAndSave(Path outputPath) throws IOException {
        recording.stop();
        recording.dump(outputPath);
        recording.close();
        System.out.println("[JFR] Recording saved to: " + outputPath);
    }

    public static void main(String[] args) throws Exception {
        startRecording("hft-session-" + System.currentTimeMillis());

        // Simulate 5 seconds of trading
        simulateTrading();

        Path jfrFile = Path.of("/tmp/hft_session.jfr");
        stopAndSave(jfrFile);
        System.out.println("Open in JDK Mission Control: jmc " + jfrFile);
    }

    static void simulateTrading() throws InterruptedException {
        // Simulate order matching with deliberate contention
        OrderBookMonitored book = new OrderBookMonitored();
        Thread t1 = new Thread(() -> {
            for (int i = 0; i < 100_000; i++) book.addOrder(15000 + i, 100);
        }, "order-thread");
        Thread t2 = new Thread(() -> {
            for (int i = 0; i < 100_000; i++) book.getBestBid();
        }, "query-thread");
        t1.start(); t2.start();
        t1.join(); t2.join();
    }

    static class OrderBookMonitored {
        private long bestBid = 0;
        synchronized void addOrder(long price, int qty) {
            if (price > bestBid) bestBid = price;
        }
        synchronized long getBestBid() { return bestBid; }
    }
}
```

### What to Look for in JMC (JDK Mission Control)

```
JMC Analysis Checklist for HFT:

1. Memory → Heap Usage: Is heap growing monotonically? → memory leak
2. GC → Garbage Collections: Any pauses > 1ms? → tune GC or fix allocation
3. Code → Hot Methods: What are the top 5 CPU consumers?
4. Threads → Lock Instances: Which lock has highest contention?
   Look for: OrderBook.synchronized methods
5. I/O → Socket Reads: Time spent in network I/O reads (market data feed)
6. Latency → Method Profiling: Find methods with p99 > your SLA
```

---

## 3.6 Verification Labs

### Lab 3.1 – OOM Reproduction & Heap Dump
**Task:** Run `BuggyAuditLog` with `-Xmx256m -XX:+HeapDumpOnOutOfMemoryError`.
Fill the audit log with dummy `ExecutionReport` objects in a loop. When OOM
occurs, open the heap dump in Eclipse MAT and:
1. Identify the dominator object (largest retained size).
2. Write an OQL query to count how many `String` objects are inside the log.
3. Implement `FixedAuditLog` and verify the OOM no longer occurs.

### Lab 3.2 – Thread Dump Contention Analysis
**Task:** Run `JfrProfilerDemo.simulateTrading()` in isolation with heavy
contention (increase loop counts to 1,000,000). While it runs:
```bash
for i in 1 2 3; do jstack <PID> > dump_$i.txt; sleep 1; done
```
1. In how many of the 3 dumps is `order-thread` in `BLOCKED` state?
2. What percentage of time is each thread blocked vs. runnable?
3. What single JVM flag would you add to get lock-profiling automatically?

### Lab 3.3 – JFR Deep Dive
**Task:** After running `JfrProfilerDemo`, open the `.jfr` file in JMC.
1. Find the `JavaMonitorEnter` events. What is the p99 wait time on
   `OrderBookMonitored`?
2. Which thread holds the lock most often?
3. Propose and implement a lock-free alternative (preview Module 4 concepts)
   and run JFR again. Compare p99 wait time before and after.

---
*Next: [Module 4 – High-Performance Concurrent Programming](module_4_high_performance_concurrency.md)*
