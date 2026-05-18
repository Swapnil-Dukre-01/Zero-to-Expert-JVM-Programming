# Module 1: The JVM Foundation – Zero to Competent

> **HFT Context:** Before your `OrderBook` can match a single trade at
> nanosecond speed, you must understand exactly how the JVM transforms your
> Java source into executable machine instructions. Ignorance here costs
> microseconds you cannot afford.

---

## 1.1 The Big Picture – From Source to Execution

```
┌──────────────────────────────────────────────────────────────────────────┐
│                        JVM EXECUTION PIPELINE                            │
│                                                                          │
│  OrderBook.java                                                          │
│       │                                                                  │
│       ▼  javac (front-end compiler)                                      │
│  OrderBook.class  ◄── Platform-neutral bytecode (.class)                │
│       │                                                                  │
│       ▼  ClassLoader subsystem                                           │
│  [ Method Area / Metaspace ]  ◄── Class metadata, static fields         │
│       │                                                                  │
│       ▼  Execution Engine                                                │
│  ┌────────────────────────────────────────┐                             │
│  │  Interpreter  ──► C1 JIT ──► C2 JIT   │                             │
│  │  (slow start)   (quick)   (optimised) │                             │
│  └────────────────────────────────────────┘                             │
│       │                                                                  │
│       ▼                                                                  │
│  Native Machine Code (x86-64 / ARM64)                                   │
└──────────────────────────────────────────────────────────────────────────┘
```

**Why this matters for HFT:** Every time a new class is loaded for the first
time (e.g., your `ExecutionReport` factory), the JVM pays a one-off loading
cost. Elite HFT shops **warm up** every code path during a startup phase
before market open to ensure the JIT has compiled all hot loops.

---

## 1.2 The ClassLoader Subsystem

The ClassLoader system follows the **delegation model**:

```
Bootstrap ClassLoader  (loads rt.jar / java.base)
        │
        ▼
Platform ClassLoader   (loads java.*, javax.*)
        │
        ▼
Application ClassLoader (loads your classpath)
        │
        ▼
Custom ClassLoader     (optional – used by HFT frameworks for hot-reload)
```

### Key ClassLoader phases:

| Phase | What Happens | HFT Implication |
|-------|-------------|-----------------|
| **Loading** | Reads `.class` bytes into memory | One-time disk I/O cost |
| **Linking – Verification** | Bytecode safety checks | Can be skipped with `-Xverify:none` (risky!) |
| **Linking – Preparation** | Static fields get default values | `OrderBook.MAX_DEPTH = 0` before `<clinit>` |
| **Linking – Resolution** | Symbolic refs → direct refs | Lazy by default; eager with `+ResolveSymbols` |
| **Initialisation** | `<clinit>` runs | Static initialisers execute here |

### HFT Anti-Pattern: Class Loading During Trading Hours

```java
// ❌ BAD: Creating a new class instance at runtime for the first time
//         triggers class loading and resolution – unpredictable latency spike
public void onMarketData(byte[] rawFeed) {
    ExecutionReport report = new ExecutionReport(); // first-time load = latency bomb
    report.fill(rawFeed);
}

// ✅ GOOD: Pre-load and warm up ALL classes before market open
public void warmUp() {
    // Force class initialisation at startup
    Class.forName("com.hft.ExecutionReport");
    // Allocate and discard a few instances to trigger JIT compilation
    for (int i = 0; i < 10_000; i++) {
        ExecutionReport r = new ExecutionReport();
        r.fill(DUMMY_BYTES);
        BLACK_HOLE = r; // prevent dead-code elimination
    }
}
```

---

## 1.3 JVM Runtime Data Areas (Memory Regions)

```
┌─────────────────────────────────────────────────────────────────────┐
│                     JVM RUNTIME DATA AREAS                          │
│                                                                     │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │                        HEAP                                  │  │
│  │   ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐  │  │
│  │   │   Eden Space │  │  Survivor S0 │  │   Old / Tenured │  │  │
│  │   │ (new objects)│  │  Survivor S1 │  │ (long-lived obj)│  │  │
│  │   └──────────────┘  └──────────────┘  └─────────────────┘  │  │
│  └─────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌───────────────┐  ┌──────────────────┐  ┌──────────────────┐   │
│  │   Metaspace   │  │   Code Cache     │  │  Direct Memory   │   │
│  │ (class meta)  │  │ (JIT-compiled)   │  │ (off-heap NIO)   │   │
│  └───────────────┘  └──────────────────┘  └──────────────────┘   │
│                                                                     │
│  Per-Thread (NOT shared):                                          │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │  PC Register │  JVM Stack  │  Native Method Stack            │  │
│  └──────────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
```

### The JVM Stack – Your Function Call Ledger

Each thread owns its own **JVM Stack**, which holds **Stack Frames**.
Every method invocation pushes a new frame; every return pops one.

A Stack Frame contains:
- **Local Variable Array** – method parameters + local vars (indexed by slot)
- **Operand Stack** – where arithmetic and method args are computed
- **Frame Data** – reference to the Constant Pool, return address

```
Thread: order-matching-thread
  │
  ├─ Frame: OrderBook.matchOrders()
  │    Local vars: [this=0x7f3a, side=BUY, qty=100, price=150.25]
  │    Operand stack: [150.25, 100]  ← during multiplication
  │
  └─ Frame: PriceLevel.consume(int qty)
       Local vars: [this=0x9c2d, qty=100, remaining=0]
       Operand stack: []
```

---

## 1.4 The Execution Engine – Interpreter, C1, C2 JIT

The JVM does NOT compile everything upfront. It profiles code at runtime:

```
Invocation Count:
  0 ──────────────────────► 2,000 ──────────────────► 10,000+
  │                              │                        │
  ▼                              ▼                        ▼
Interpreter               C1 JIT Compile            C2 JIT Compile
(bytecode loop)           (quick, light opt)         (aggressive opt)
~10-50 ns/op              ~1-5 ns/op                 ~0.1-1 ns/op
```

**Tiered Compilation thresholds** (JDK 17+, `-XX:+TieredCompilation` is ON
by default):

| Tier | Trigger | What Compiles |
|------|---------|--------------|
| 0 | Always | Interpreted |
| 1 | 2K calls | C1 with no profiling |
| 2 | 2K calls | C1 with limited profiling |
| 3 | 2K calls | C1 with full profiling |
| 4 | 15K calls or 15K back-edges | C2 (Server Compiler) |

### JIT Optimisations That Matter for HFT

**Method Inlining** – the single most impactful JIT optimisation:

```java
// Source code – two method calls
public boolean matches(Order incoming) {
    return incoming.getPrice() >= this.bestAsk();
}

// After C2 inlining – zero method-call overhead:
// JIT folds getPrice() and bestAsk() directly into matches()
// CPU never sees a CALL instruction – just inline arithmetic
```

**Control flags:**
```
-XX:MaxInlineSize=35        # Max bytecodes to inline unconditionally
-XX:FreqInlineSize=325      # Max bytecodes for hot methods
-XX:+PrintInlining          # Debug: print every inlining decision
```

**Escape Analysis** – avoids heap allocation for short-lived objects:

```java
// The JVM may allocate MarketDataTick ON THE STACK (stack allocation)
// if it provably never escapes the method boundary.
public void processTickLocal(long price, int qty) {
    MarketDataTick tick = new MarketDataTick(price, qty); // may be stack-allocated!
    double signal = tick.computeMidpoint(); // used only here
    // tick goes out of scope – no GC needed if stack-allocated
}
```

---

## 1.5 Bytecode Deep Dive – Reading `javap -c` Output

### Our Subject: OrderBook.addOrder()

```java
// Source: OrderBook.java
public class OrderBook {
    private int bidCount = 0;

    public void addOrder(int price, int qty) {
        bidCount += qty;          // line A
        if (bidCount > 10_000) {  // line B
            bidCount = 10_000;    // line C
        }
    }
}
```

**Compile and disassemble:**
```bash
javac OrderBook.java
javap -c OrderBook
```

**Annotated bytecode output:**
```
public void addOrder(int, int);
  Code:
   // ── Line A: bidCount += qty ──────────────────────────────────────
   0: aload_0          // Push 'this' onto operand stack
   1: dup              // Duplicate 'this' (needed for putfield later)
   2: getfield #7      // Get this.bidCount → push onto stack
   5: iload_2          // Push method parameter 'qty' (slot 2)
   6: iadd             // Pop two ints, add them, push result
   7: putfield #7      // Pop result → store into this.bidCount

   // ── Line B: if (bidCount > 10_000) ──────────────────────────────
   10: aload_0         // Push 'this'
   11: getfield #7     // Get this.bidCount again
   14: sipush 10000    // Push constant 10_000
   17: if_icmple 26    // If bidCount <= 10000, jump to offset 26 (skip)

   // ── Line C: bidCount = 10_000 ────────────────────────────────────
   20: aload_0         // Push 'this'
   21: sipush 10000    // Push 10_000
   24: putfield #7     // Store 10_000 into this.bidCount

   // ── Return ───────────────────────────────────────────────────────
   26: return          // Method return (void)
```

**Reading the Constant Pool entry `#7`:**
```bash
javap -verbose OrderBook | grep bidCount
# Output: #7 = Fieldref  #1.#27  // OrderBook.bidCount:I
# 'I' is the JVM type descriptor for 'int'
```

### JVM Type Descriptors Quick Reference

| Descriptor | Java Type |
|------------|-----------|
| `B` | byte |
| `C` | char |
| `D` | double |
| `F` | float |
| `I` | int |
| `J` | long |
| `S` | short |
| `Z` | boolean |
| `[I` | int[] |
| `Ljava/lang/String;` | String |

---

## 1.6 Complete Compilable Example – HFT Warm-Up Harness

```java
import java.lang.reflect.Field;

/**
 * HFT System Warm-Up Harness
 *
 * Demonstrates:
 * 1. Explicit class pre-loading to eliminate first-use latency spikes
 * 2. JIT warm-up by running hot loops before market open
 * 3. Using a BlackHole-style field to prevent dead-code elimination
 *
 * Compile: javac WarmUpHarness.java
 * Run:     java -XX:+TieredCompilation -XX:+PrintCompilation WarmUpHarness
 */
public class WarmUpHarness {

    // Volatile sink prevents the JIT from optimising away our warm-up loops
    @SuppressWarnings("unused")
    private static volatile long BLACK_HOLE;

    // ── Domain Objects ───────────────────────────────────────────────────

    static class MarketDataTick {
        final long bidPrice;  // in basis points (avoid floating-point)
        final long askPrice;
        final int  bidQty;
        final int  askQty;
        final long timestampNs;

        MarketDataTick(long bid, long ask, int bQty, int aQty) {
            this.bidPrice    = bid;
            this.askPrice    = ask;
            this.bidQty      = bQty;
            this.askQty      = aQty;
            this.timestampNs = System.nanoTime();
        }

        /** Spread in basis points */
        long spread() { return askPrice - bidPrice; }

        /** Midpoint price in basis points */
        long midpoint() { return (bidPrice + askPrice) >>> 1; }
    }

    static class OrderBook {
        private static final int MAX_DEPTH = 20;

        // Parallel arrays for price levels (cache-friendly layout)
        private final long[] bidPrices = new long[MAX_DEPTH];
        private final int[]  bidQtys   = new int[MAX_DEPTH];
        private int bidDepth = 0;

        /** Update best bid from incoming tick */
        void applyTick(MarketDataTick tick) {
            if (bidDepth < MAX_DEPTH) {
                bidPrices[bidDepth] = tick.bidPrice;
                bidQtys[bidDepth]   = tick.bidQty;
                bidDepth++;
            }
        }

        long bestBid() {
            return bidDepth > 0 ? bidPrices[0] : 0L;
        }

        int totalBidQty() {
            int total = 0;
            // This tight loop is a prime JIT inlining + auto-vectorisation target
            for (int i = 0; i < bidDepth; i++) {
                total += bidQtys[i];
            }
            return total;
        }
    }

    // ── Warm-Up Logic ────────────────────────────────────────────────────

    private static final int WARMUP_ITERATIONS = 50_000;

    static void warmUpOrderBook(OrderBook book) {
        System.out.println("[WARMUP] Warming up OrderBook hot paths...");
        for (int i = 0; i < WARMUP_ITERATIONS; i++) {
            MarketDataTick tick = new MarketDataTick(
                15000L + i,    // bid price
                15001L + i,    // ask price
                100 + i % 50,  // bid qty
                200 + i % 30   // ask qty
            );
            book.applyTick(tick);
            // Feed into BLACK_HOLE so JIT cannot eliminate this loop
            BLACK_HOLE = book.bestBid() + book.totalBidQty() + tick.spread();
        }
        System.out.println("[WARMUP] OrderBook warm-up complete. Tier-4 JIT should now be active.");
    }

    // ── Main ─────────────────────────────────────────────────────────────

    public static void main(String[] args) throws Exception {
        // Phase 1: Pre-load classes
        System.out.println("=== HFT Engine Start-Up ===");
        Class.forName("WarmUpHarness$MarketDataTick");
        Class.forName("WarmUpHarness$OrderBook");
        System.out.println("[LOAD] Core classes loaded into Metaspace.");

        OrderBook book = new OrderBook();

        // Phase 2: JIT warm-up
        long warmupStart = System.nanoTime();
        warmUpOrderBook(book);
        long warmupEnd   = System.nanoTime();
        System.out.printf("[WARMUP] Duration: %.2f ms%n",
            (warmupEnd - warmupStart) / 1_000_000.0);

        // Phase 3: Simulate "market open" – now every hot path is C2-compiled
        System.out.println("\n=== Market Open – Measuring Latencies ===");
        int SAMPLES = 1_000;
        long[] latencies = new long[SAMPLES];
        for (int i = 0; i < SAMPLES; i++) {
            MarketDataTick tick = new MarketDataTick(16000L, 16001L, 500, 300);
            long t0 = System.nanoTime();
            book.applyTick(tick);
            long signal = book.totalBidQty();
            long t1 = System.nanoTime();
            latencies[i] = t1 - t0;
            BLACK_HOLE   = signal;
        }

        // Compute p50 / p99
        java.util.Arrays.sort(latencies);
        System.out.printf("Tick-to-signal latency p50 = %d ns%n", latencies[SAMPLES / 2]);
        System.out.printf("Tick-to-signal latency p99 = %d ns%n", latencies[(int)(SAMPLES * 0.99)]);
    }
}
```

---

## 1.7 Verification Labs

### Lab 1.1 – Bytecode Archaeology
**Task:** Add a method `boolean isCrossed(long incomingAsk)` to `OrderBook`
that returns `true` when the incoming ask price is ≤ the best bid.
Compile it, then run `javap -c -verbose OrderBook` and answer:
- What bytecode opcode is used for the long comparison?
- How many entries does the method add to the Constant Pool?
- Does the JVM use `lcmp` or `if_lcmple`? Why?

### Lab 1.2 – JIT Observation
**Task:** Run `WarmUpHarness` with the flag `-XX:+PrintCompilation`.
1. At which iteration count does `applyTick` first appear in the compilation
   log?
2. What compilation tier does `totalBidQty` reach?
3. Increase `WARMUP_ITERATIONS` to 200,000. Does `totalBidQty` get compiled
   at a higher tier? Record the `compile_id` from the log.

### Lab 1.3 – Escape Analysis Experiment
**Task:** Add `-XX:+PrintEscapeAnalysis -XX:+EliminateAllocations` to the JVM
flags when running `WarmUpHarness`.
1. Does the JVM report that `MarketDataTick` instances inside `warmUpOrderBook`
   are eligible for scalar replacement?
2. Modify the method to store the tick in an instance field of `OrderBook`.
   Does the escape analysis conclusion change? Why?

---
*Next: [Module 2 – Memory Management & Garbage Collection](module_2_memory_and_gc.md)*
