# Module 2: Memory Management & Garbage Collection

> **HFT Context:** A single GC pause of 10 ms during peak trading can mean
> missing thousands of micro-arbitrage opportunities. In this module you will
> learn *exactly* how heap memory works and how to program defensively to
> achieve **"Zero GC"** during trading sessions.

---

## 2.1 Stack vs. Heap – The Fundamental Divide

```
┌────────────────────────────────────────────────────────────────────┐
│                 MEMORY ALLOCATION DECISION TREE                    │
│                                                                    │
│   New Java value?                                                  │
│         │                                                          │
│   ┌─────┴──────┐                                                  │
│   │            │                                                   │
│  primitive   reference type (object)                               │
│   │            │                                                   │
│   ▼            ▼                                                   │
│  STACK        Escape Analysis                                      │
│  (local var)   │                                                   │
│               ┌┴─────────────────┐                                │
│               │                  │                                 │
│           Does NOT escape     ESCAPES method                       │
│           method boundary     (stored in field,                    │
│               │               returned, etc.)                      │
│               ▼                   │                                │
│       Stack allocation            ▼                                │
│       (JIT may apply)           HEAP allocation                    │
│                               (GC managed)                         │
└────────────────────────────────────────────────────────────────────┘
```

### Stack Allocation – Volatile Market Ticks

Short-lived market ticks that are consumed locally are **ideal** candidates
for stack allocation. They incur zero GC pressure:

```java
public double computeSignal(long rawBid, long rawAsk) {
    // MarketDataTick is created, used, and discarded within this stack frame.
    // With Escape Analysis ON (-XX:+DoEscapeAnalysis, default since JDK 6),
    // the JIT may decompose this object into its scalar fields and keep them
    // in CPU registers – NO heap allocation, NO GC object.
    MarketDataTick tick = new MarketDataTick(rawBid, rawAsk, 0, 0);

    // Only tick.midpoint() is used; tick never stored anywhere else
    return (double) tick.midpoint() / 10_000.0; // convert basis points → price
}
```

### Heap Allocation – Persistent Trading Positions

Long-lived objects that must survive across many method calls must live on the
heap and will eventually be garbage-collected:

```java
public class PositionTracker {
    // This Map lives on the heap in Old/Tenured generation
    // It accumulates net positions per instrument over the trading day
    private final Map<String, Long> netPositions = new ConcurrentHashMap<>();

    public void recordFill(ExecutionReport report) {
        // Objects stored in a field ESCAPE the method → heap allocated
        netPositions.merge(
            report.instrument(),
            (long) report.filledQty() * (report.side() == Side.BUY ? 1 : -1),
            Long::sum
        );
    }
}
```

---

## 2.2 The Heap in Detail – Generational Memory Model

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          JVM HEAP LAYOUT                                │
│                                                                         │
│  Young Generation (~25% of heap by default)                            │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Eden Space (80%)      │ Survivor 0 (10%) │ Survivor 1 (10%)     │ │
│  │                        │                  │                       │ │
│  │  All new objects born  │  Live objects    │  Live objects after   │ │
│  │  here via TLAB         │  after 1st Minor │  2nd Minor GC        │ │
│  │                        │  GC              │                       │ │
│  └───────────────────────────────────────────────────────────────────┘ │
│                                                                         │
│  Old / Tenured Generation (~75% of heap by default)                    │
│  ┌───────────────────────────────────────────────────────────────────┐ │
│  │  Objects that survived XX:MaxTenuringThreshold Minor GCs          │ │
│  │  (default threshold = 15 GC cycles)                               │ │
│  │                                                                   │ │
│  │  ExecutionReport[] audit log  │  PositionTracker map             │ │
│  └───────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────────┘
```

### Thread-Local Allocation Buffers (TLABs)

Every thread gets a private slice of Eden called a **TLAB**. This means
`new MarketDataTick()` is just a **pointer bump** – no synchronisation
required:

```
TLAB for "order-matching-thread":
  ┌──────────────────────────────────────────────┐
  │ allocated │ ←── top pointer                  │
  │  objects  │                                  │
  │           │     free space                   │
  └──────────────────────────────────────────────┘
                                       ▲ end of TLAB

  new MarketDataTick() ──► bump top ptr by sizeof(MarketDataTick)
                           = ~2 CPU instructions!
```

---

## 2.3 Off-Heap Memory – Direct ByteBuffers for Zero-Copy Network I/O

HFT firms read market data from kernel socket buffers directly into
**off-heap DirectByteBuffers** to avoid one copy:

```
  Kernel Space          JVM Process Space
  ┌──────────────┐      ┌──────────────────────────────────────────┐
  │ Socket Recv  │      │                                          │
  │ Buffer       │─────►│ DirectByteBuffer (off-heap native memory)│
  │              │ zero │    ↑                                     │
  │ (raw bytes   │ copy │ Mapped by sun.misc.Unsafe or MappedByteB │
  │  from exch.) │      │                                          │
  └──────────────┘      │ NOT managed by GC – you must free it!   │
                        └──────────────────────────────────────────┘
```

```java
import java.nio.ByteBuffer;

/**
 * Demonstrates off-heap DirectByteBuffer for reading market data ticks.
 *
 * Key insight: DirectByteBuffer is allocated OUTSIDE the Java heap.
 * - Pro: Not subject to GC pauses (not in Old Gen)
 * - Pro: Can be passed to native code (JNI) without copying
 * - Con: Allocation is expensive (~microseconds); MUST be pre-allocated at startup
 * - Con: Memory leaks are possible; GC does NOT collect native memory
 */
public class DirectBufferTickReader {

    // Pre-allocate at startup; reuse for entire trading session
    // A MarketDataTick binary encoding: 8 (bid) + 8 (ask) + 4 (bQty) + 4 (aQty) = 24 bytes
    private static final int TICK_SIZE_BYTES = 24;
    private final ByteBuffer tickBuffer;

    public DirectBufferTickReader(int maxBufferedTicks) {
        // ByteBuffer.allocateDirect() → native memory, NO heap allocation
        this.tickBuffer = ByteBuffer.allocateDirect(maxBufferedTicks * TICK_SIZE_BYTES);
        System.out.println("Off-heap tick buffer: "
            + (maxBufferedTicks * TICK_SIZE_BYTES) + " bytes (native memory)");
    }

    /**
     * Parse a single tick from the current buffer position.
     * Returns a value object; caller decides whether to store it.
     */
    public long readBidPrice() {
        return tickBuffer.getLong(); // reads 8 bytes, advances position
    }

    public long readAskPrice() {
        return tickBuffer.getLong();
    }

    public int readBidQty() {
        return tickBuffer.getInt();
    }

    public int readAskQty() {
        return tickBuffer.getInt();
    }

    public void reset() {
        tickBuffer.clear(); // resets position to 0, no memory freed
    }

    // Force release native memory immediately (don't wait for GC/Cleaner)
    public void destroy() {
        // Java 9+ API (preferred over Unsafe.invokeCleaner)
        if (tickBuffer.isDirect()) {
            ((sun.nio.ch.DirectBuffer) tickBuffer).cleaner().clean();
        }
    }
}
```

---

## 2.4 Metaspace & Code Cache

### Metaspace (JDK 8+, replaces PermGen)

Metaspace stores class metadata in **native memory** (not heap):
- Class structures, method metadata, field descriptors
- Grows dynamically by default (`-XX:MaxMetaspaceSize` is unbounded unless set)
- Relevant for HFT when using frameworks that generate bytecode at runtime
  (e.g., Javassist, ASM, cglib)

**HFT Metaspace Anti-Pattern:**
```java
// ❌ Generating new classes at runtime during trading – causes Metaspace growth
//    and potential GC triggered by Metaspace pressure
ClassPool pool = ClassPool.getDefault();
CtClass cc = pool.makeClass("DynamicOrder_" + System.nanoTime()); // ← DANGER
```

### Code Cache

The JIT stores compiled native code here. If it fills up, the JVM falls back
to interpretation (catastrophic latency regression):

```
-XX:ReservedCodeCacheSize=512m   # Reserve plenty of Code Cache upfront
-XX:+UseCodeCacheFlushing        # Allow eviction of cold methods (risky for HFT)
# For HFT: set large and NEVER flush – every eviction = re-interpretation penalty
```

Monitor Code Cache usage:
```bash
java -XX:+PrintCodeCache -XX:+PrintCodeCacheOnCompilation YourApp
```

---

## 2.5 The Generational Hypothesis & GC Algorithms

### Why Generational GC Works

**The Generational Hypothesis:** Most objects die young.

In an HFT system this is strikingly true:
- `MarketDataTick` – lives for microseconds (consumed in one processing cycle)
- `ExecutionReport` – lives for milliseconds (sent to algo, then discarded)
- `PositionTracker` – lives for hours (entire trading session)

### GC Algorithm Comparison for Low-Latency Workloads

| Algorithm | Stop-The-World Pauses | Throughput | Best For |
|-----------|----------------------|-----------|---------|
| **Serial GC** | Full GC = seconds | Low | Never for HFT |
| **Parallel GC** | Full GC = hundreds of ms | Highest | Batch processing |
| **G1 GC** | ~10-200 ms (concurrent most) | High | General purpose |
| **ZGC** | <1 ms (sub-millisecond!) | Good | **HFT latency SLA** |
| **Shenandoah** | <1 ms | Good | **HFT latency SLA** |

### The G1 GC – Region-Based Collection

G1 divides the heap into equal-size **regions** (1-32 MB each):

```
G1 Heap (regions, each 4MB in this example):
┌────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┬────┐
│ E  │ E  │ S  │ E  │ O  │ E  │ O  │ E  │ E  │ H  │ O  │ E  │
│Eden│Eden│Surv│Eden│Old │Eden│Old │Eden│Eden│Huge│Old │Eden│
└────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┴────┘
E=Eden, S=Survivor, O=Old, H=Humongous (objects > 50% of region)
```

G1 targets a **pause time goal** (`-XX:MaxGCPauseMillis=200` default).
For HFT, setting `MaxGCPauseMillis=10` makes G1 more aggressive but
**cannot guarantee** sub-millisecond pauses during Mixed GC.

### ZGC – Sub-Millisecond Concurrent Collection (JDK 15+ Production)

ZGC achieves <1 ms pauses using:
1. **Coloured pointers** – 4 metadata bits embedded in 64-bit references
2. **Load barriers** – every object READ checks if a concurrent move is in
   progress (minimal per-read overhead, ~5% throughput cost)
3. **Fully concurrent marking and compaction** – GC runs alongside your code

```
ZGC Pause Phases (all other work is concurrent):
  ┌──────────────────────────────────────────────────────────┐
  │  Pause Mark Start   │ < 1ms  │ Root scanning            │
  │  Concurrent Mark    │ ~ms    │ Heap traversal (no pause) │
  │  Pause Mark End     │ < 1ms  │ Weak ref processing      │
  │  Concurrent Relocate│ ~ms    │ Object moving (no pause) │
  │  Pause Relocate Start│< 1ms  │ Root relocation          │
  └──────────────────────────────────────────────────────────┘
  Total application pause: < 3 × 1ms = < 3ms worst case
  (In practice < 0.5ms on modern hardware)
```

---

## 2.6 Programming for "Zero GC" – Object Pooling & Value Types

### Object Pooling – Reuse ExecutionReport Instances

```java
import java.util.ArrayDeque;

/**
 * Pool of pre-allocated ExecutionReport objects.
 *
 * Strategy: Allocate N objects at startup; lease/return during trading.
 * Zero heap allocation after warm-up = Zero GC pressure.
 *
 * Compile & Run:
 *   javac ObjectPoolDemo.java
 *   java -verbose:gc -XX:+UseZGC ObjectPoolDemo
 *   → You should see ZERO GC events during the "Market Hours" phase.
 */
public class ObjectPoolDemo {

    // ── Domain Object ─────────────────────────────────────────────────────
    static class ExecutionReport {
        // Mutable fields – reset on return to pool
        long   orderId;
        long   filledPrice;
        int    filledQty;
        char   side;          // 'B' or 'S'
        String instrument;
        boolean inUse;

        void reset() {
            orderId = 0; filledPrice = 0; filledQty = 0;
            side = 0; instrument = null; inUse = false;
        }

        void populate(long oid, long price, int qty, char s, String sym) {
            orderId = oid; filledPrice = price; filledQty = qty;
            side = s; instrument = sym; inUse = true;
        }
    }

    // ── Pool Implementation ───────────────────────────────────────────────
    static class ExecutionReportPool {
        private final ArrayDeque<ExecutionReport> pool;

        ExecutionReportPool(int capacity) {
            pool = new ArrayDeque<>(capacity);
            // Pre-allocate ALL objects at startup
            for (int i = 0; i < capacity; i++) {
                pool.push(new ExecutionReport());
            }
            System.out.println("[POOL] Pre-allocated " + capacity
                + " ExecutionReport objects.");
        }

        /**
         * Lease an object. Returns null if pool is exhausted.
         * In production HFT, pool exhaustion is a critical alert!
         */
        ExecutionReport acquire() {
            ExecutionReport r = pool.poll();
            if (r == null) throw new IllegalStateException("Pool exhausted!");
            r.inUse = true;
            return r;
        }

        /**
         * Return object to pool for reuse. MUST be called after processing.
         */
        void release(ExecutionReport r) {
            r.reset();
            pool.push(r);
        }

        int available() { return pool.size(); }
    }

    // ── Simulation ────────────────────────────────────────────────────────
    static volatile long SINK; // prevent dead-code elimination

    public static void main(String[] args) throws InterruptedException {
        ExecutionReportPool pool = new ExecutionReportPool(1000);

        System.out.println("\n=== Market Hours Simulation (10_000 fills) ===");
        System.out.println("Watch for '[GC' lines – there should be NONE:\n");

        long start = System.nanoTime();
        for (int i = 0; i < 10_000; i++) {
            // Acquire from pool (no allocation)
            ExecutionReport r = pool.acquire();
            r.populate(100_000L + i, 15_000L + (i % 100), 100 + i % 50,
                       i % 2 == 0 ? 'B' : 'S', "AAPL");

            // Simulate downstream processing
            SINK = r.orderId * r.filledPrice + r.filledQty;

            // Return to pool (no GC needed)
            pool.release(r);
        }
        long end = System.nanoTime();

        System.out.printf("Processed 10,000 fills in %.2f ms%n",
            (end - start) / 1_000_000.0);
        System.out.println("Pool objects available: " + pool.available()
            + " / 1000 (should be 1000 – no leaks!)");
    }
}
```

---

## 2.7 Verification Labs

### Lab 2.1 – GC Pause Measurement
**Task:** Run the following two versions of a tick processing loop and measure
GC pause times using `-Xlog:gc*`:
- Version A: `new MarketDataTick()` inside the loop (allocation pressure).
- Version B: Pre-allocated pool with reset (zero allocation).

Compare `p99` GC pause and total GC time. Record your findings.

### Lab 2.2 – DirectByteBuffer Leak Hunt
**Task:** Modify `DirectBufferTickReader` to intentionally NOT call
`destroy()`. Run with `-XX:MaxDirectMemorySize=64m` and enough iterations
to trigger `OutOfMemoryError: Direct buffer memory`. Then fix the leak and
verify it no longer occurs. What triggers DirectByteBuffer cleanup if you
don't call `cleaner.clean()`?

### Lab 2.3 – GC Algorithm Benchmark
**Task:** Run `ObjectPoolDemo` 3 times, each with a different GC:
```
java -XX:+UseSerialGC ObjectPoolDemo
java -XX:+UseG1GC     ObjectPoolDemo
java -XX:+UseZGC      ObjectPoolDemo
```
For each run, add `-Xlog:gc*:file=gc_<algo>.log` and compare:
- Total number of GC events
- Maximum single pause duration
- Overall throughput (time for 10,000 fills)

---
*Next: [Module 3 – Advanced JVM Tuning & Diagnostics](module_3_tuning_and_diagnostics.md)*
