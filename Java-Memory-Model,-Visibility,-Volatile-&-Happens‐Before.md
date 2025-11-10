# Java Memory Model, Visibility, Volatile & Happens-Before

This page contains:
- Why visibility issues occur in multi-core systems
- How `volatile` solves visibility
- How `synchronized` and `Lock` also provide visibility guarantees
- What *happens-before* means

---

## 1. CPU Caches and Visibility Problem

On multi-core CPUs, each core has its **own small memory area**:

| Level | Location | Speed | Size | Shared? |
|------|----------|--------|------|--------|
| Registers | Inside core | Fastest | Smallest | No |
| L1 Cache | Per core | Fast | Small | No |
| L2 Cache | Per 1–2 cores | Medium | Medium | Sometimes |
| L3 Cache | Across all cores | Slower | Large | Yes |
| RAM | Outside CPU | Slowest | Very Large | Yes |

```
Closer to core → Faster, smaller
Farther from core → Slower, bigger
```

CPU Cache Layout (Per Core Memory Layers)

```
                Closer to CPU Core  →  Faster (but smaller)
                Farther from Core   →  Slower (but bigger)

          +------------+   +------------+   +------------+   +------------+
          |  Core 1    |   |  Core 2    |   |  Core 3    |   |  Core 4    |
          +------------+   +------------+   +------------+   +------------+
          | Registers  |   | Registers  |   | Registers  |   | Registers  |   (private)
          +------------+   +------------+   +------------+   +------------+
          |  L1 Cache  |   |  L1 Cache  |   |  L1 Cache  |   |  L1 Cache  |   (private)
          +---------------------------------------------------------------+
          |                       L2 Cache (per core group)               |
          +---------------------------------------------------------------+
          |                           L3 Cache                            | (shared)
          +---------------------------------------------------------------+
          |                              RAM                              | (shared)
          +---------------------------------------------------------------+
```

---

### Visibility Example (Without volatile)

```
Writer Thread (Core 1)              Reader Thread (Core 2)
----------------------------------------------------------------
x = 1;   (stored only in L1)        r2 = x;   // reads old value 0
----------------------------------------------------------------

Local caches are NOT automatically synchronized.
```

```
Core 1 (writer)            Shared Cache           Core 2 (reader)
------------------         -------------          -----------------
x = 1   (local)   --X-->   (still x = 0)   <--X-- r2 loads 0
```

Reader never sees the new value.  
This is the visibility issue.

```
core 1                                   core 2
writer-thread                            reader-thread
----------------------------------       ---------------------------------
x = 1 (stored in L1 cache)               r2 = x  // may still read old value 0
```

The update **may never be flushed** to shared memory.  
So other threads **see stale values** → **visibility problem**.

---

## 2. Using `volatile` to Fix Visibility

```
volatile int x = 0;
```

This forces:

1. Writes to **flush** from local cache → shared cache
2. Reads to **reload** from shared cache → bypass stale cache values

Forces **write flush** and **read reload**:

```
Writer Core                     Shared Cache                 Reader Core
------------                    -------------                -------------
x = 1;   ---- FLUSH ---->       x = 1     ---- LOAD ---->     r2 = 1
```

```
Core 1 (writer)            Shared Cache            Core 2 (reader)
------------------         --------------         -----------------
x = 1   (local)   ---->    x = 1 (updated)   ----> r2 = 1 (correct)
```
---

## 3. Out-of-Order Execution (Instruction Reordering)

Compilers, JVM, and CPUs **reorder instructions** for speed.  
Semantic meaning remains same *in single-threaded code*, but in multi-threading this can break correctness.

Example:

```java
a = 3;
b = 2;
a++;
```

May be reordered internally to avoid loading `a` twice.

---

## 4. Happens-Before Relationship (Key JMM Rule)

```
If A happens-before B → then all writes before A are visible to B.
```

Examples where happens-before is guaranteed:

| Construct | Happens-Before Relationship Ensured |
|----------|-------------------------------------|
| volatile write → volatile read | Yes |
| synchronized unlock → synchronized lock (same monitor) | Yes |
| lock.unlock() → lock.lock() (same Lock instance) | Yes |
| Thread.start() starts-before thread begins | Yes |
| Thread.join() happens-after thread finishes | Yes |

```
All writes before x=1 are visible to the thread that reads x.
```

Example:

```java
a = 1;
b = 1;
c = 1;
x = 1;       // volatile
```

Then:

```
read x;
read a, b, c;   // will see updated values of a, b, c
```

---

## 5. Lock / Synchronized Also Guarantee Visibility

### Example Using `Lock`

```java
public class LockVisibility {
    int a = 0, b = 0, c = 0, x = 0;
    Lock lock = new ReentrantLock();

    public void writerThread() {
        lock.lock();
        a = 1;
        b = 1;
        c = 1;
        x = 1;
        lock.unlock();
    }

    public void readerThread() {
        lock.lock();
        int r2 = x;
        int d1 = a;
        int d2 = b;
        int d3 = c;
        lock.unlock();
    }
}
```

### Happens-Before with `synchronized`

```
synchronized(monitor) {
    write variables...
}          
synchronized(monitor) {
    read variables...
}
```

ASCII visualization:

```
Thread 1 (Writer)                Thread 2 (Reader)
-----------------               -------------------
lock(monitor)                    lock(monitor)
a=1; b=1; c=1; x=1;              r1=x; r2=a; r3=b; r4=c;
unlock(monitor)                  unlock(monitor)
        |                                ^
        |________ happens-before ________|
```

---

### Happens-Before with `ReentrantLock`

```
lock.unlock()  happens-before  lock.lock()
```

Example:

```
writerThread(): lock → write → unlock
readerThread(): lock → read → unlock
```

Guarantees same visibility as `synchronized`.

---

---

## 6. Volatile vs Synchronized vs Lock

| Feature | volatile | synchronized | ReentrantLock |
|--------|----------|--------------|---------------|
| Fixes visibility issues | Yes | Yes | Yes |
| Fixes atomicity of multi-step ops | No | Yes | Yes |
| Allows tryLock / timeout | No | No | Yes |
| Allows fairness | No | No | Yes |
| Interruptible waiting | No | No | Yes |

---

## 7. When to Use What

| Scenario | Correct Choice | Reason |
|---------|----------------|--------|
| One thread writes, others read | `volatile` | Only visibility needed |
| Multiple threads updating shared state | `synchronized` or `ReentrantLock` | Need atomicity |
| High contention / Need tryLock / Need fairness | `ReentrantLock` | More control |

---

## Key Takeaways

```
volatile = visibility guarantee only
synchronized/Lock = visibility + mutual exclusion (atomicity)
happens-before = rule ensuring visibility ordering
```

```
            VISIBILITY GUARANTEE PROVIDED BY:
    -------------------------------------------------
    | volatile | synchronized | ReentrantLock       |
    -------------------------------------------------
    | Yes      | Yes          | Yes                |
    -------------------------------------------------

             ATOMICITY (multi-step safety)
    -------------------------------------------------
    | volatile | synchronized | ReentrantLock       |
    -------------------------------------------------
    | No       | Yes          | Yes                |
    -------------------------------------------------
```

```
volatile solves visibility
synchronized/Lock solve visibility + atomicity
```
