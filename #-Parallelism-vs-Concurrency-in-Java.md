# Parallelism vs Concurrency in Java

This following page has the difference between **parallelism** and **concurrency**, along with thread scheduling behavior, shared-resource handling, and how Java provides tools to manage both.

---

## 1. Example Setup

We start with a program that has **three independent tasks**:

```java
Thread t1 = new Thread(() -> processTax(user1));
Thread t2 = new Thread(() -> processTax(user2));

t1.start();
t2.start();

heavyCalculations(); // runs on main thread
```

- **Task 1** → `processTax(user1)` (Thread 1)
- **Task 2** → `processTax(user2)` (Thread 2)
- **Task 3** → `heavyCalculations()` (Main Thread)

None of the tasks depend on each other.

---

## 2. Parallelism

If the machine has a **multi-core CPU**, threads can truly run in parallel.

```
Core 1 → Main Thread (Task 3)
Core 2 → Thread 1 (Task 1)
Core 3 → Thread 2 (Task 2)
```

```
Parallelism = Doing multiple tasks at the same time to speed up execution.
```

### Achieving Parallelism in Java
- Raw `Thread`
- `ExecutorService` / Thread Pools
- Fork-Join Pool
- Parallel Streams

Example:

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
pool.submit(() -> processTax(user1));
pool.submit(() -> processTax(user2));
heavyCalculations();
```

---

## 3. Concurrency

Now consider a shared variable scenario:

```java
int availableTickets = 1;

Thread t1 = new Thread(() -> { ... updateAvailableTickets ... });
Thread t2 = new Thread(() -> { ... updateAvailableTickets ... });
```

On both **single-core** and **multi-core** systems:
- Threads may **interleave execution**
- Both threads may read and update the shared variable incorrectly
- This causes a **race condition**

---

## 4. Fixing Shared Resource Issues

### Using `synchronized`

```java
ReentrantLock lock = new ReentrantLock();
lock.lock();
void updateAvailableTickets(){
  try {
       // critical section
       if (availableTickets > 0) {
          bookTicket();
          availableTickets--;
      }
    } finally {
      lock.unlock();
    }
}
```

Only **one thread** executes the critical section at a time.

---

## 5. Summary: Parallelism vs Concurrency

| Aspect | Parallelism | Concurrency |
|-------|-------------|-------------|
| Goal | Speed | Correctness |
| Requires Multi-Core? | Yes | No |
| Use Case | Independent tasks | Shared resources |
| Tools | Threads, Thread Pools | Locks, synchronized, Atomics, Concurrent Data Structures |

---

## 6. Concurrency Tools in Java

| Tool | Purpose |
|------|---------|
| `synchronized` | Mutual exclusion |
| `ReentrantLock` | Advanced locking controls |
| `AtomicInteger` | Lock-free counters |
| `ConcurrentHashMap` | Thread-safe map |
| `BlockingQueue` | Thread-safe producer/consumer |
| `CompletableFuture` | Async workflows |
| `CountDownLatch`, `CyclicBarrier` | Coordination |

---

## Final Takeaway

```
Parallelism → Doing multiple tasks at the same time (performance).
Concurrency → Managing shared data safely among threads (correctness).
```
