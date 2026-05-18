# Module 4: High-Performance Concurrent Programming – Expert

> **HFT Context:** Your order book processes 10 million messages per second.
> A single misplaced `synchronized` keyword costs you 1 µs × 10M = 10 seconds
> of cumulative latency per second. This module makes you a lock-free
> concurrency expert.

---

## 4.1 The Java Memory Model (JMM) – The Contract of Concurrency

### Happens-Before Relationships

The JMM defines **visibility guarantees** through happens-before (HB) edges.
Without HB, a write on Thread A may NEVER be visible to Thread B.

```
Thread A                              Thread B
────────────────────────────────────  ────────────────────────────────────
orderBook.bestBid = 15000L;           // Thread B reads bestBid
                                      long bid = orderBook.bestBid;
                                      // ❌ WITHOUT HB: bid may be 0!
                                      //    JVM can reorder / CPU cache
```

**Rules that establish HB (applies to our HFT engine):**

| Rule | Example |
|------|---------|
| `volatile` write HB volatile read | `volatile long bestBid` |
| `synchronized` exit HB next entry | `synchronized addOrder()` |
| Thread.start() HB first action in thread | Starting market-data-thread |
| Thread.join() HB actions after join | Waiting for warm-up thread |
| `final` field write in constructor HB any read | `final long orderId` |

### Instruction Reordering – The Silent Killer

```java
// ❌ DANGEROUS: Without proper synchronisation, the JVM/CPU can reorder
//    writes. A consumer thread may see isReady=true but orderData=null!

class UnsafeExecutionReport {
    private boolean isReady = false;  // NOT volatile
    private long[] orderData;

    // Writer thread (order matching)
    void publish(long[] data) {
        this.orderData = data;    // Write 1
        this.isReady   = true;    // Write 2  ← CPU may reorder before Write 1!
    }

    // Reader thread (risk engine) – may see isReady=true, orderData=null
    long[] consume() {
        if (isReady) return orderData; // ← NPE risk!
        return null;
    }
}

// ✅ SAFE: volatile isReady creates an HB fence
class SafeExecutionReport {
    private volatile boolean isReady = false;  // volatile = memory fence
    private long[] orderData;

    void publish(long[] data) {
        this.orderData = data;    // Write 1
        this.isReady   = true;    // Write 2 – volatile write flushes ALL prior writes
        // Happens-before guarantee: any thread that reads isReady=true
        // is GUARANTEED to see orderData != null
    }

    long[] consume() {
        if (isReady) return orderData; // ← Safe: HB guarantees visibility
        return null;
    }
}
```

---

## 4.2 Lock-Free Programming – Atomic Variables & CAS

### The Problem with Synchronized Order Counters

```java
// ❌ Synchronized global order counter – lock contention under load
class SynchronizedOrderCounter {
    private long nextOrderId = 1_000_000L;

    // Every thread calling this BLOCKS on the monitor
    // Under 1M orders/sec: severe contention
    public synchronized long nextId() {
        return nextOrderId++;
    }
}
```

### CAS – Compare-And-Swap: The Hardware-Level Primitive

CAS is a single **atomic CPU instruction** (x86: `LOCK CMPXCHG`):

```
CAS(memory_location, expected_value, new_value):
  atomically:
    if (*memory_location == expected_value):
        *memory_location = new_value
        return SUCCESS
    else:
        return FAILURE (retry loop = "spin")
```

```java
import java.util.concurrent.atomic.AtomicLong;
import java.util.concurrent.atomic.LongAdder;

/**
 * Lock-Free Order Counter using CAS
 *
 * Compile: javac LockFreeDemo.java
 * Run:     java -XX:+UseZGC -XX:+TieredCompilation LockFreeDemo
 */
public class LockFreeDemo {

    // ── AtomicLong: CAS-based, wait-free for uncontended, good for low-contention ──
    static class AtomicOrderCounter {
        private final AtomicLong orderId = new AtomicLong(1_000_000L);

        public long nextId() {
            // getAndIncrement() = loop { CAS(current, current+1) until success }
            // Under high contention: CAS retries cause CPU spin waste
            return orderId.getAndIncrement();
        }

        public long currentId() { return orderId.get(); }
    }

    // ── LongAdder: Striped cells – better under HIGH contention ─────────────────
    // Uses multiple internal cells; each thread hits a different cell.
    // Reduces CAS collisions dramatically at cost of slight overcount risk.
    // PERFECT for: counting fills, throughput metrics
    // NOT for: order IDs (not sequential, only total sum matters)
    static class ThroughputCounter {
        private final LongAdder fillCount = new LongAdder();

        public void recordFill() {
            fillCount.increment(); // near-zero contention under any load
        }

        public long totalFills() {
            return fillCount.sum(); // collect all cells
        }
    }

    // ── Benchmark: Synchronized vs Atomic under 8-thread contention ─────────────
    static volatile long SINK;

    public static void main(String[] args) throws InterruptedException {
        final int THREADS     = 8;
        final int OPS_THREAD  = 1_000_000;

        System.out.println("=== Order Counter Benchmark ===\n");

        // Benchmark AtomicLong
        AtomicOrderCounter atomicCounter = new AtomicOrderCounter();
        Thread[] threads = new Thread[THREADS];
        long t0 = System.nanoTime();
        for (int i = 0; i < THREADS; i++) {
            threads[i] = new Thread(() -> {
                for (int j = 0; j < OPS_THREAD; j++) {
                    SINK = atomicCounter.nextId();
                }
            });
        }
        for (Thread t : threads) t.start();
        for (Thread t : threads) t.join();
        long t1 = System.nanoTime();

        long totalOps = (long) THREADS * OPS_THREAD;
        System.out.printf("AtomicLong:  %,d ops in %.2f ms → %.0f ops/sec%n",
            totalOps, (t1 - t0) / 1e6, totalOps * 1e9 / (t1 - t0));
        System.out.println("Final orderId: " + atomicCounter.currentId()
            + " (expected: " + (1_000_000L + totalOps) + ")");
    }
}
```

---

## 4.3 Advanced Concurrency – ForkJoinPool, Virtual Threads & Disruptor Pattern

### Virtual Threads (Project Loom – JDK 21 GA)

**The Problem:** Platform threads are expensive (~1 MB stack + OS overhead).
An HFT engine handling 10,000 simultaneous order connections needs 10,000
OS threads – infeasible.

**The Solution:** Virtual Threads are JVM-managed, mapped M:N onto platform
threads:

```
Platform Threads (OS-level): 10 carrier threads
     ↑                ↑              ↑
VT-1 VT-2 VT-3    VT-7 VT-8    VT-4 VT-5 VT-6
(waiting for I/O)  (computing)  (blocked on lock)
```

When a virtual thread blocks (e.g., waiting for market data feed), the JVM
automatically UNMOUNTS it from the carrier thread, freeing the carrier for
other virtual threads. The virtual thread REMOUNTS when I/O completes.

```java
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;

/**
 * Virtual Thread Order Session Manager (JDK 21+)
 *
 * Handles 10,000 simultaneous order management sessions (OMS clients),
 * each with blocking I/O, using only a handful of carrier threads.
 *
 * Compile: javac --enable-preview --release 21 VirtualThreadDemo.java
 * Run:     java  --enable-preview VirtualThreadDemo
 */
public class VirtualThreadDemo {

    // Simulates a single OMS client session (blocks on network I/O)
    static void handleOrderSession(int clientId) throws InterruptedException {
        System.out.println("[VT-" + Thread.currentThread() +
            "] Handling client " + clientId);

        // Simulate blocking: waiting for order acknowledgment from exchange
        // Virtual thread UNMOUNTS here; carrier thread handles other VTs
        Thread.sleep(100); // represents network round-trip

        System.out.println("[VT-" + Thread.currentThread() +
            "] Client " + clientId + " session complete.");
    }

    public static void main(String[] args) throws InterruptedException {
        final int CLIENT_COUNT = 1000;

        // newVirtualThreadPerTaskExecutor creates a new virtual thread per task
        // Equivalent to Thread.ofVirtual().start(runnable)
        try (ExecutorService vtExecutor =
                Executors.newVirtualThreadPerTaskExecutor()) {

            long start = System.nanoTime();

            for (int i = 0; i < CLIENT_COUNT; i++) {
                final int clientId = i;
                vtExecutor.submit(() -> {
                    try {
                        handleOrderSession(clientId);
                    } catch (InterruptedException e) {
                        Thread.currentThread().interrupt();
                    }
                });
            }
            // Executor closes → awaits all virtual threads
        }
        // All 1000 sessions ran concurrently with minimal OS threads!
        System.out.printf("%nHandled %d sessions in %.0f ms%n",
            CLIENT_COUNT, (System.nanoTime() - /* start computed above */
            System.nanoTime()) / 1e6); // illustrative
    }
}
```

### The Disruptor Pattern – Lock-Free Ring Buffer

The **LMAX Disruptor** (used by HFT firms globally) achieves 25M+ events/sec
with sub-microsecond latency by combining:
1. Ring buffer (pre-allocated, cache-line-padded)
2. CAS-based sequence numbers (no locks)
3. Memory barriers instead of synchronised blocks

```
Disruptor Ring Buffer (size must be power of 2):
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │   ← slots (pre-allocated MarketDataTick)
└───┴───┴───┴───┴───┴───┴───┴───┘
  ▲                           ▲
 Consumer Sequence          Producer Sequence
 (what's been read)         (what's been written)

Producer publishes to slot (seq % 8), then advances sequence.
Consumer reads from slot (seq % 8) when producer sequence > consumer sequence.
NO locks. NO allocation. Pure CAS + memory barrier.
```

**Simplified Disruptor-style implementation:**

```java
import java.util.concurrent.atomic.AtomicLong;

/**
 * SimpleDisruptor.java – A simplified lock-free ring buffer
 * demonstrating the core Disruptor pattern for MarketDataTick events.
 *
 * Production: Use LMAX Disruptor library (github.com/LMAX-Exchange/disruptor)
 * This is for educational understanding of the pattern.
 *
 * Compile: javac SimpleDisruptor.java
 * Run:     java -XX:+UseZGC SimpleDisruptor
 */
public class SimpleDisruptor {

    // ── Event (pre-allocated slot) ─────────────────────────────────────────────
    static final class MarketDataEvent {
        // Pad to fill a full 64-byte cache line per event to avoid false sharing
        volatile long bidPrice  = 0;
        volatile long askPrice  = 0;
        volatile int  bidQty    = 0;
        volatile int  askQty    = 0;
        volatile long sequence  = -1L; // -1 = empty
        // Padding to 64 bytes:
        long p1, p2, p3;
    }

    // ── Ring Buffer ────────────────────────────────────────────────────────────
    static final class RingBuffer {
        private static final int SIZE    = 1024; // must be power of 2
        private static final int MASK    = SIZE - 1;

        private final MarketDataEvent[] buffer = new MarketDataEvent[SIZE];
        private final AtomicLong        producerSeq = new AtomicLong(-1L);
        private volatile long           consumerSeq = -1L;

        RingBuffer() {
            for (int i = 0; i < SIZE; i++) {
                buffer[i] = new MarketDataEvent();
            }
        }

        // Called by producer thread
        void publish(long bid, long ask, int bQty, int aQty) {
            long seq     = producerSeq.incrementAndGet();  // CAS
            int  slot    = (int)(seq & MASK);
            MarketDataEvent event = buffer[slot];
            event.bidPrice = bid;
            event.askPrice = ask;
            event.bidQty   = bQty;
            event.askQty   = aQty;
            event.sequence = seq;  // volatile write = publish barrier
        }

        // Called by consumer thread – returns false if no new event
        boolean tryConsume(long expectedSeq, MarketDataEvent out) {
            int slot = (int)(expectedSeq & MASK);
            MarketDataEvent event = buffer[slot];
            if (event.sequence < expectedSeq) return false; // not published yet
            out.bidPrice = event.bidPrice;
            out.askPrice = event.askPrice;
            out.bidQty   = event.bidQty;
            out.askQty   = event.askQty;
            consumerSeq  = expectedSeq; // volatile write
            return true;
        }
    }

    static volatile long SINK;

    public static void main(String[] args) throws InterruptedException {
        RingBuffer rb       = new RingBuffer();
        final int  MESSAGES = 1_000_000;

        Thread producer = new Thread(() -> {
            for (int i = 0; i < MESSAGES; i++) {
                rb.publish(15000L + i, 15001L + i, 100, 200);
            }
        }, "producer");

        Thread consumer = new Thread(() -> {
            MarketDataEvent tmp = new MarketDataEvent();
            long expected = 0L;
            int consumed  = 0;
            while (consumed < MESSAGES) {
                if (rb.tryConsume(expected, tmp)) {
                    SINK = tmp.bidPrice + tmp.askPrice;
                    expected++;
                    consumed++;
                }
                // Spin-wait – in real Disruptor use BusySpinWaitStrategy
            }
        }, "consumer");

        long t0 = System.nanoTime();
        producer.start(); consumer.start();
        producer.join();  consumer.join();
        long t1 = System.nanoTime();

        double throughput = MESSAGES / ((t1 - t0) / 1e9);
        System.out.printf("Disruptor throughput: %,.0f msg/sec%n", throughput);
        System.out.printf("Per-message latency:  %.0f ns%n", (t1 - t0) / (double) MESSAGES);
    }
}
```

---

## 4.4 Mechanical Sympathy – CPU Cache Architecture

### The Cache Hierarchy

```
CPU Core 0                               CPU Core 1
┌──────────────────────────────┐        ┌──────────────────────────────┐
│  L1 Cache (32KB)  ~4 cycles  │        │  L1 Cache (32KB)  ~4 cycles  │
│  L2 Cache (256KB) ~12 cycles │        │  L2 Cache (256KB) ~12 cycles │
└────────────┬─────────────────┘        └────────────┬─────────────────┘
             │                                        │
             └────────────┬───────────────────────────┘
                          │
               L3 Cache (32MB) ~40 cycles  (shared between all cores)
                          │
                    Main RAM  ~200 cycles
```

**Cache line size = 64 bytes** on modern x86 hardware.

Everything you read from RAM is fetched in 64-byte chunks. This means if you
access `array[0]`, the CPU pre-fetches `array[0]` through `array[7]`
(8 × 8-byte longs) for free!

### False Sharing – The Invisible Performance Killer

```
Cache Line (64 bytes):
┌────────────────────────────────────────────────────────────────────┐
│   OrderBook.bidSequence (8B)  │  OrderBook.askSequence (8B)  │... │
└────────────────────────────────────────────────────────────────────┘
        ▲                                ▲
Thread A (bid-update-thread)    Thread B (ask-update-thread)
writes bidSequence              writes askSequence

Even though threads write to DIFFERENT fields,
they share a cache line → COHERENCE PROTOCOL forces
cache invalidation on EVERY write by EITHER thread.
Result: threads serialise on cache line ownership → similar to a lock!
```

### Fixing False Sharing with `@Contended`

```java
import jdk.internal.vm.annotation.Contended;

/**
 * False Sharing Demo & Fix
 *
 * Compile: javac --add-exports java.base/jdk.internal.vm.annotation=ALL-UNNAMED FalseSharingDemo.java
 * Run:     java  --add-opens  java.base/jdk.internal.vm.annotation=ALL-UNNAMED \
 *                -XX:-RestrictContended FalseSharingDemo
 *
 * @Contended inserts 128 bytes of padding on each side of the field,
 * ensuring each field occupies its own cache line (and the adjacent line,
 * for hardware prefetcher safety).
 */
public class FalseSharingDemo {

    // ❌ BAD: Both sequences share a cache line
    static class SharedSequences {
        volatile long bidSequence = 0L;  // bytes 0-7
        volatile long askSequence = 0L;  // bytes 8-15 ← SAME cache line!
    }

    // ✅ GOOD: Each sequence padded to its own cache line
    static class PaddedSequences {
        @Contended volatile long bidSequence = 0L;
        @Contended volatile long askSequence = 0L;
    }

    // ── Benchmark: Shared vs Padded under 2-thread update ─────────────────────
    static volatile long SINK;

    static long benchmark(Runnable bidUpdater, Runnable askUpdater)
            throws InterruptedException {
        Thread t1 = new Thread(bidUpdater, "bid-thread");
        Thread t2 = new Thread(askUpdater, "ask-thread");
        long t0 = System.nanoTime();
        t1.start(); t2.start();
        t1.join(); t2.join();
        return System.nanoTime() - t0;
    }

    public static void main(String[] args) throws InterruptedException {
        final int ITERS = 100_000_000;

        // Shared cache line
        SharedSequences shared = new SharedSequences();
        long sharedTime = benchmark(
            () -> { for (int i=0; i<ITERS; i++) shared.bidSequence = i; },
            () -> { for (int i=0; i<ITERS; i++) shared.askSequence = i; }
        );

        // Padded cache lines
        PaddedSequences padded = new PaddedSequences();
        long paddedTime = benchmark(
            () -> { for (int i=0; i<ITERS; i++) padded.bidSequence = i; },
            () -> { for (int i=0; i<ITERS; i++) padded.askSequence = i; }
        );

        System.out.printf("Shared (false sharing): %.2f sec%n", sharedTime / 1e9);
        System.out.printf("Padded (@Contended):    %.2f sec%n", paddedTime / 1e9);
        System.out.printf("Speedup: %.1fx%n", (double) sharedTime / paddedTime);
        // Expected: 2x–5x speedup on typical server hardware
    }
}
```

### Cache-Friendly Array Layout for the Order Book

```java
/**
 * Cache-Friendly Order Book using Structure-of-Arrays (SoA)
 *
 * Contrast:
 *   Array-of-Structures (AoS): [bid0, ask0, qty0, bid1, ask1, qty1, ...]
 *     → Random access; prefetcher cannot help
 *
 *   Structure-of-Arrays (SoA): [bid0,bid1,...] [ask0,ask1,...] [qty0,qty1,...]
 *     → Sequential scan; prefetcher fetches next 8 values for free!
 */
public class SoAOrderBook {
    private static final int MAX_DEPTH = 64;

    // SoA layout: scanning bidPrices[] is a sequential cache-friendly scan
    private final long[] bidPrices = new long[MAX_DEPTH]; // 64 * 8 = 512 bytes = 8 cache lines
    private final long[] askPrices = new long[MAX_DEPTH];
    private final int[]  bidQtys   = new int[MAX_DEPTH];  // 64 * 4 = 256 bytes = 4 cache lines
    private final int[]  askQtys   = new int[MAX_DEPTH];
    private int depth = 0;

    /**
     * Find total quantity available up to a given price limit.
     * This tight loop is JIT auto-vectorisable (uses SIMD instructions):
     * - CPU processes 4 × long comparisons per instruction (AVX2)
     * - Array accesses are sequential → perfect hardware prefetching
     */
    public int totalBidQtyUpTo(long priceLimit) {
        int total = 0;
        for (int i = 0; i < depth; i++) {
            // JIT can vectorise: 4 iterations per SIMD instruction
            if (bidPrices[i] >= priceLimit) {
                total += bidQtys[i];
            }
        }
        return total;
    }

    public void addLevel(long bid, long ask, int bQty, int aQty) {
        if (depth < MAX_DEPTH) {
            bidPrices[depth] = bid;
            askPrices[depth] = ask;
            bidQtys[depth]   = bQty;
            askQtys[depth]   = aQty;
            depth++;
        }
    }
}
```

---

## 4.5 CPU Affinity – Pin Threads to Cores

In ultra-low-latency HFT, the **order-matching thread** is pinned to an
isolated CPU core. This eliminates:
- OS context switches (~2-5 µs each)
- Cache eviction by other processes
- NUMA cross-socket memory access

```bash
# Reserve CPU core 3 from the OS scheduler (Linux boot param):
isolcpus=3

# Pin the JVM process to core 3:
taskset -c 3 java -XX:+UseZGC -cp . com.hft.MatchingEngine

# Or per-thread affinity using JNA / JNI:
# (Java has no built-in API for thread-level CPU pinning)
# Popular library: https://github.com/OpenHFT/Java-Thread-Affinity
```

---

## 4.6 Verification Labs

### Lab 4.1 – JMM Visibility Experiment
**Task:** Create a `BrokenOrderBook` where a producer thread writes
`bestBid` (non-volatile `long`) and a consumer thread reads it in a
spin-loop. Demonstrate that the consumer thread can spin forever without
seeing the update (due to JIT register caching of the field). Then:
1. Mark `bestBid` as `volatile` and verify the spin terminates.
2. Explain which JMM rule establishes the happens-before relationship.
3. What would happen if you used `synchronized` instead of `volatile`?

### Lab 4.2 – Lock-Free Counter Benchmark with JMH
**Task:** Write a JMH benchmark comparing:
- `synchronized long nextId()`
- `AtomicLong.getAndIncrement()`
- `LongAdder.increment()` (note: not sequential)

Run with 1, 2, 4, 8 threads and record throughput (ops/ms). At what thread
count does `AtomicLong` throughput plateau due to CAS collision? Which
strategy wins at 8 threads?

### Lab 4.3 – False Sharing Measurement
**Task:** Run `FalseSharingDemo` on your machine.
1. Record the speedup ratio.
2. Use `perf stat -e cache-misses java FalseSharingDemo` (Linux only) to
   count L1 cache misses in the shared vs. padded case. What is the
   cache-miss reduction percentage?
3. Modify `PaddedSequences` to manually add `long p1, p2, ..., p7` as
   padding (without `@Contended`) and verify you get the same speedup.
   Why does 7 padding longs work? (Hint: Java object header size.)

---

## 4.7 Module 4 Summary – Expert HFT Concurrency Checklist

```
┌─────────────────────────────────────────────────────────────────────┐
│               HFT CONCURRENCY READINESS CHECKLIST                   │
├─────────────────────────────────────────────────────────────────────┤
│ JMM                                                                 │
│  ✅ volatile on all cross-thread shared state                       │
│  ✅ final fields for immutable MarketDataTick                       │
│  ✅ No data races (verified with ThreadSanitizer or HB analysis)    │
├─────────────────────────────────────────────────────────────────────┤
│ Lock-Free                                                           │
│  ✅ AtomicLong for order IDs (low contention)                       │
│  ✅ LongAdder for throughput counters (high contention)             │
│  ✅ Disruptor ring buffer for inter-thread event passing            │
├─────────────────────────────────────────────────────────────────────┤
│ Threading Model                                                     │
│  ✅ Order matching: single dedicated pinned thread (no locks needed)│
│  ✅ Network I/O: virtual threads (Project Loom)                     │
│  ✅ Risk checks: read-only view via volatile sequence barrier        │
├─────────────────────────────────────────────────────────────────────┤
│ CPU Cache                                                           │
│  ✅ @Contended on all hot shared fields                             │
│  ✅ SoA layout for price-level arrays                               │
│  ✅ Ring buffer sized to power-of-2 (bitmask modulo = 0 div cost)   │
│  ✅ Order matching thread isolated via isolcpus + taskset           │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Congratulations – You Have Completed the JVM Masterclass! 🎉

You now possess expert-level understanding of:
- **Module 1:** JVM compilation pipeline, ClassLoader, bytecode, JIT tiers
- **Module 2:** Generational heap, GC algorithms, off-heap memory, Zero GC
- **Module 3:** Production tuning flags, heap dumps, thread dumps, JFR
- **Module 4:** JMM, lock-free CAS, Disruptor, mechanical sympathy

**Next Steps:**
- Benchmark your real system with JMH
- Profile with JFR / JMC before every performance release
- Read: "Java Performance" by Scott Oaks
- Explore: LMAX Disruptor, OpenHFT Chronicle Map, Aeron messaging

*– Zero to Expert JVM Programming –*
