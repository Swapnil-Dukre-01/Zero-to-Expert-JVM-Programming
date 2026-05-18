# Zero to Expert JVM Programming 🚀

> **Anchor Case Study:** Every concept is taught through the lens of an
> **Ultra-Low Latency High-Frequency Trading (HFT) Order Execution Engine**,
> making abstract JVM internals immediately actionable for production engineers.

---

## 📌 Suggested Repository Names (SEO-Friendly)

| # | Name | Why it ranks |
|---|------|-------------|
| 1 | `low-latency-jvm-hft` | Targets "low latency Java" + "HFT Java" searches |
| 2 | `master-the-jvm` | Broad authority keyword; high search volume |
| 3 | `hft-jvm-internals` | Niche, high-intent audience; strong on LinkedIn |

---

## 🗺️ Curriculum Progress Tracker

```
┌──────────────────────────────────────────────────────────────┐
│           ZERO → EXPERT JVM LEARNING PATH                    │
│                                                              │
│  [Module 1] ──► [Module 2] ──► [Module 3] ──► [Module 4]   │
│  Foundation     Memory & GC    Tuning &        Concurrent   │
│  & Bytecode     Deep Dive      Diagnostics     Expert       │
│  ✅ Beginner    ✅ Intermediate ✅ Advanced      ✅ Expert    │
└──────────────────────────────────────────────────────────────┘
```

| Module | Title | Difficulty | Status |
|--------|-------|-----------|--------|
| [Module 1](tutorials/module_1_jvm_foundations.md) | JVM Foundation – Zero to Competent | 🟢 Beginner | Ready |
| [Module 2](tutorials/module_2_memory_and_gc.md) | Memory Management & Garbage Collection | 🟡 Intermediate | Ready |
| [Module 3](tutorials/module_3_tuning_and_diagnostics.md) | Advanced JVM Tuning & Diagnostics | 🔴 Advanced | Ready |
| [Module 4](tutorials/module_4_high_performance_concurrency.md) | High-Performance Concurrent Programming | ⚫ Expert | Ready |

---

## 🏦 The Unified Case Study: HFT Order Execution Engine

Throughout this curriculum you will build deep intuition by following a single
trading system. The core domain objects are:

```java
// A single price level entry in the limit order book
class OrderBook { ... }

// An incoming market data event (tick) from an exchange feed
class MarketDataTick { ... }

// A fill/execution report sent back to the trading algorithm
class ExecutionReport { ... }
```

Each module explains how these objects travel through the JVM – from source
code to bytecode, through heap regions, across CPU cache lines, and finally
through lock-free concurrent data structures – all with sub-microsecond
latency requirements.

---

## 🛠️ How to Use This Repository

1. **Read sequentially** – each module builds on the last.
2. **Run every code snippet** – all examples are self-contained and compilable
   with `javac` / `java` (JDK 21+ recommended for Virtual Thread support).
3. **Complete the Verification Labs** – the 3 exercises at the end of every
   module are deliberately challenging.
4. **Benchmark relentlessly** – use JMH (Java Microbenchmark Harness) for
   all performance claims.

---

## 📋 Prerequisites

- JDK 21+ (for Project Loom / Virtual Threads)
- Maven or Gradle (for JMH benchmarks)
- VisualVM or JDK Mission Control
- Linux recommended for `numactl` / CPU affinity experiments

---

*Built with ❤️ for engineers who demand microsecond precision.*
