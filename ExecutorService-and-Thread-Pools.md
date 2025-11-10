# ExecutorService and Thread Pools

This page contains:
 * why we need thread pools in Java.
 * how raw thread creation works.
 * how excessive thread creation impacts performance. 
 * Types of Thread Pools & Scheduling
 * Callable + Future

---

## Running Code Asynchronously Using Threads

In Java, we can run a task asynchronously from the `main` thread using `Thread`.

```java
Thread t = new Thread(() -> {
    // your task here
});
t.start();
```

This allows the main program and the new task to run independently.

---

## Example: Creating Two Threads Manually

```java
Thread t1 = new Thread(() -> task1());
Thread t2 = new Thread(() -> task2());

t1.start();
t2.start();
```

### Works fine for a small number of tasks.

---

## Scaling Problem

What if we must run **100 tasks**?

```java
for (int i = 0; i < 100; i++) {
    Thread t = new Thread(() -> task());
    t.start();
}
```

### Issues:
1. Each thread needs memory (stack space).
2. Too many threads → high **context switching** overhead.
3. Thread creation/destruction itself is expensive.

---

## Why Infinite / Large Threads Are Bad

### Memory Consumption
Each thread allocates memory for:
- stack
- registers
- scheduling control structures

### Context Switching
When many threads compete for CPU:

```
CPU runs Thread A
→ pause A → save state
→ run Thread B → pause B → save state
→ run Thread C → ...
```

This uses CPU time without doing real work.

---

## Need a Better Approach: Thread Pool

Instead of creating a new thread every time:
- Create **a fixed number of threads once**
- Submit tasks to a queue
- Threads pick tasks from the queue and execute them

```
            +-------------------+
            |   Task Queue      |
            +--------+----------+
                     |
         +-----------+------------+
         |           |            |
      Thread 1    Thread 2     Thread 3
         |           |            |
       executes     executes     executes
       tasks        tasks        tasks
```

---

## Java ExecutorService

Java provides a built-in thread pool system:

```java
ExecutorService pool = Executors.newFixedThreadPool(4);
```

Now, to run a task:

```java
pool.submit(() -> processRequest());
```

You can submit **10, 100, or 1000** tasks; the same **4 threads** will execute them.

---

## Tasks and Worker Threads

```
      Submit tasks →
   +-----------------+
   |  Blocking Queue |
   +--------+--------+
            |
  +---------+---------+
  |   Thread Pool     |
  | (Fixed # threads) |
  +---------+---------+
            |
       Executes tasks
```

- Tasks wait in the **queue**
- Threads continuously **pull** tasks and run them
- No new threads are created unnecessarily

---

## Why Thread Pools Are More Efficient

| Aspect | New Thread per Task | Thread Pool |
|--------|---------------------|-------------|
| Thread Creation | Every task creates new thread | Threads created once |
| Memory Usage | High | Controlled |
| Context Switching | High if many threads | Controlled (fixed threads) |
| Throughput | Slower | Faster and stable |

---

## Summary

```
Raw threads → simple but do not scale.
Thread pools → reuse threads → reduce overhead.
Blocking queue → holds submitted tasks.
ExecutorService → manages thread lifecycle.
```

---

## Code Recap

```java
ExecutorService service = Executors.newFixedThreadPool(4);

for (int i = 0; i < 1000; i++) {
    service.submit(() -> processTask(i));
}
```

- Only 4 threads run
- 1000 tasks wait in queue
- Threads pick tasks one by one

---
# Types of Thread Pools & Scheduling

## 1. Fixed Thread Pool

This is the thread pool we saw earlier.

- The pool has a **fixed number of threads**.
- All submitted tasks are stored in a **thread-safe queue** (typically `BlockingQueue`).
- Threads continuously take tasks from the queue and execute them one-by-one.

### Diagram (ASCII Recreation)

```
               Blocking Queue (Unbounded)
        +--------------------------------------+
        | T1 | T2 | T3 | T4 | T5 | ...         |
        +-----+----+----+----+-----------------+
               |     |     |     |
               v     v     v     v
          +----+----+----+----+----+
          |  T0 |  T1 |  T2 | ...  |   (Fixed number of threads)
          +----+----+----+----+----+
               Each thread pulls a task and executes it
```

### Code

```java
ExecutorService service = Executors.newFixedThreadPool(10);
service.submit(() -> task());
```

---

## 2. Cached Thread Pool

- **No fixed thread count**.
- Uses a **SynchronousQueue**, which **does not store tasks**.
- When a task is submitted:
  - First, the pool tries to **hand off the task to an existing idle thread**.
  - If none is idle → **a new thread is created**.
- Threads that remain idle for **60 seconds** are **terminated** automatically.
- This pool can **grow and shrink** dynamically.

### Diagram (ASCII)

```
Submit Task
    |
    v
+-----------+
|Synchronous|
|   Queue   |   (acts like "no queue", tasks are handed off directly)
+-----------+
     |
     +--> If idle thread available → give task to thread
     |
     +--> Else create new thread
```

Thread count expansion:

```
Tasks: 1000           Threads: start small → grow up to 1000 if needed
Idle threads decay after 60s → thread pool shrinks again
```

### Code

```java
ExecutorService service = Executors.newCachedThreadPool();
service.submit(() -> task());
```

---

## 3. Scheduled Thread Pool

- Used for **tasks that should run after a delay** or **periodically**.
- Uses a **DelayQueue** internally.
- Tasks are arranged based on **execution time**, not insertion order.

### Diagram

```
          DelayQueue
+------------------------------------------------+
| Task (exec in 10s) | Task (exec in 10m) | ... |
+------------------------------------------------+
               |                 ^
               |                 |
         Closer execution time  Later execution time
```

### Common APIs

| Method | Behavior |
|--------|-----------|
| `schedule(task, delay, unit)` | Runs **once** after specified delay |
| `scheduleAtFixedRate(task, initialDelay, period, unit)` | Runs periodically **every period**, regardless of task duration |
| `scheduleWithFixedDelay(task, initialDelay, delay, unit)` | Waits until **task finishes**, then waits delay, then runs again |

### Code

```java
ScheduledExecutorService scheduler = Executors.newScheduledThreadPool(10);

// run once after 10 seconds
scheduler.schedule(task, 10, TimeUnit.SECONDS);

// run every 10 seconds, regardless of task duration
scheduler.scheduleAtFixedRate(task, 15, 10, TimeUnit.SECONDS);

// run again 10 seconds after each execution completes
scheduler.scheduleWithFixedDelay(task, 15, 10, TimeUnit.SECONDS);
```

---

## 4. Single-Threaded Executor

- Internally same as fixed thread pool **but pool size = 1**.
- Tasks run **strictly sequentially**.
- If the single thread dies (due to exception), the **executor creates a new thread** automatically to keep processing tasks.

### Diagram

```
      Queue (FIFO)
+-----------------------------------+
| Task1 | Task2 | Task3 | Task4 ... |
+----------------+------------------+
                 |
                 v
            +---------+
            | Thread  |
            +---------+
 Executes tasks **one at a time**, in order
```

### Why Use This

```
Guarantees: Task1 runs before Task2 runs before Task3 ...
```

### Code

```java
ExecutorService service = Executors.newSingleThreadExecutor();
service.submit(task);
```

---

## Summary Table

| Thread Pool Type | # Threads | Queue Used | Grows? | Shrinks? | Use Case |
|-----------------|-----------|------------|--------|----------|----------|
| Fixed | Fixed | BlockingQueue | No | No | Stable workload |
| Cached | Dynamic | SynchronousQueue | Yes | Yes (after idle) | Many short tasks / burst load |
| Scheduled | Fixed | DelayQueue | No | No | Timers, periodic jobs |
| Single-Threaded | 1 | BlockingQueue | No | Auto-recreate thread | Strict ordering required |

---

### 1. Why Thread Pools?
Creating a new thread per task is expensive:
- Memory cost per thread (stack, metadata)
- Time cost to create/start threads
- Too many threads → heavy context switching → slowdown

A **Thread Pool** reuses a fixed set of worker threads to execute tasks efficiently.

---

### 2. Common Thread Pool Types and Their Queues

| Pool Type | Queue Used | Behavior / Reason |
|----------|------------|------------------|
| **FixedThreadPool** | `LinkedBlockingQueue` (unbounded) | Threads are limited; queue holds all extra tasks. |
| **SingleThreadExecutor** | `LinkedBlockingQueue` | Only 1 worker thread → tasks run **strictly in order**. |
| **CachedThreadPool** | `SynchronousQueue` (no storage) | If idle thread available → reuse, else create new thread. Can grow unlimited. |
| **ScheduledThreadPool** | `DelayedWorkQueue` | Used for **delayed** and **repeated** tasks. |
| **Custom ThreadPool** | `ArrayBlockingQueue` (bounded) | Allows **backpressure** and prevents uncontrolled queue growth. |

---

### 3. ThreadPoolExecutor Constructor Parameters

```
ThreadPoolExecutor(
    corePoolSize,
    maximumPoolSize,
    keepAliveTime,
    timeUnit,
    workQueue,
    threadFactory,
    rejectedExecutionHandler
)
```

| Parameter | Description |
|----------|-------------|
| `corePoolSize` | Minimum threads kept alive even when idle |
| `maximumPoolSize` | Maximum number of threads allowed |
| `keepAliveTime` | Idle timeout for **non-core** threads |
| `workQueue` | Queue to store tasks when all core threads are busy |
| `threadFactory` | Custom creation: thread naming, priority, daemon |
| `handler` | Strategy when queue is full & cannot add task |

> `allowCoreThreadTimeOut(true)` allows shrinking below core count.

---

### 4. Lifecycle Example

```java
ExecutorService service = Executors.newFixedThreadPool(10);

for (int i = 0; i < 100; i++) {
    service.execute(new Task());
}

service.shutdown();                 // No new tasks allowed
service.awaitTermination(10, TimeUnit.SECONDS);

List<Runnable> remaining = service.shutdownNow(); // Force stop
```

---

### 5. Custom Thread Pool Example

```java
ExecutorService service =
    new ThreadPoolExecutor(
        10,                      // core
        100,                     // max
        120, TimeUnit.SECONDS,   // idle timeout
        new ArrayBlockingQueue<>(300),  // bounded queue
        new ThreadPoolExecutor.AbortPolicy()  // rejection policy
    );
```

---

### 6. Rejection Policies

| Policy | Behavior |
|--------|----------|
| **AbortPolicy** | Throw exception when task cannot be accepted |
| **DiscardPolicy** | Drop new task silently |
| **DiscardOldestPolicy** | Drop **oldest** queued task, enqueue new one |
| **CallerRunsPolicy** | Submitter thread executes task → provides backpressure |

---

### 7. Queue Full + All Threads Busy (Rejection Scenario)

```
main thread
    |
    | service.execute(new Task())
    v
+----------------------------------------------------------+
|                        thread-pool                       |
|                                                          |
|   blocking queue (FULL): [task1][task2][task3]...        |
|                                                          |
|   worker threads:   t0   t1   t2   ...   t9              |
|   (all working)                                           |
+----------------------------------------------------------+
                          ^
                          |
                     reject task
```

Task is rejected if:
- Thread count reached `maximumPoolSize`
- Queue is full
- OR pool is shutting down

---

### 8. Pool Behavior Summary

| Feature | FixedThreadPool | CachedThreadPool | ScheduledThreadPool | SingleThreadExecutor |
|--------|----------------|-----------------|---------------------|---------------------|
| Threads Always Alive? | Yes (core) | No | Yes (core) | Yes (1) |
| Queue | LinkedBlockingQueue | SynchronousQueue | DelayQueue | LinkedBlockingQueue |
| Growth Behavior | No growth | Grows up to unlimited threads | Grows if needed | Never grows |
| Use Case | Steady workloads | Burst / unpredictable workloads | Timers / Cron-like scheduling | Sequential execution guarantee |

---
### Callable + Future: Returning Results from Threads

When a task needs to return a result, we use `Callable<V>` instead of `Runnable`.
- `Runnable` → `run()` → **returns nothing**
- `Callable<V>` → `call()` → **returns V** (a value)

We submit a `Callable` to executor using `submit()` which returns a `Future<V>`.

#### Example
```java
ExecutorService service = Executors.newFixedThreadPool(10);

// Task returning Integer
Future<Integer> future = service.submit(new Task()); // Task implements Callable<Integer>

// some unrelated work here...

Integer result = future.get(); // BLOCKING call
System.out.println("Result = " + result);
```

---

### Future as a Placeholder (Key Concept Diagram)

```
main thread                                thread-pool
-------------                              -------------------------------------
Future f = service.submit(task)  --->       [ task1 task2 task3 task4 ... ]  (queue)

[f]  <--- placeholder (empty)               worker thread picks task:
                                             fetch next → execute → produce result

future.get()  --> BLOCKS until result ready

Once result is ready:
[f] now contains actual result
main thread unblocks and continues
```

---

### Multiple Futures Example (Caution)

Submitting many callables gives **many placeholders**:

```java
List<Future<Integer>> futures = new ArrayList<>();

for (int i = 0; i < 100; i++) {
    futures.add(service.submit(new Task()));
}

// later...
for (Future<Integer> f : futures) {
    Integer r = f.get(); // may block!
    System.out.println(r);
}
```

#### Diagram

```
main thread submits 4 tasks:
[ f1 ][ f2 ][ f3 ][ f4 ]   ← placeholders

Suppose thread-pool finishes tasks 3 and 4 first:

[f1] (not ready)   → f.get() blocks
[f2] (not ready)   → f.get() blocks
[f3] (ready)       → immediate
[f4] (ready)       → immediate
```

So calling `get()` sequentially **may block long**, even if later futures are done.

---

### Avoid Blocking Forever: Use Timeout on get()

```java
try {
    Integer result = future.get(1, TimeUnit.SECONDS);
} catch (TimeoutException e) {
    System.out.println("Couldn't complete task before timeout");
}
```

---

### Cancelling a Task

```java
future.cancel(false);     // cancel only if task has not started
future.cancel(true);      // attempts to interrupt if running

future.isCancelled();     // returns true if successfully cancelled
future.isDone();          // returns true if task finished (success OR failure)
```

---

### submit() vs execute()

| Method       | Accepts        | Returns        | Used When                                 |
|--------------|----------------|----------------|-------------------------------------------|
| `execute()`  | Runnable       | void           | Fire-and-forget tasks (no result needed)   |
| `submit()`   | Runnable/Callable | Future<?>   | When task may **return value** or be cancelled |

---

### Runnable vs Callable Code Comparison

```java
// Runnable (no return)
static class Task implements Runnable {
    public void run() {
        System.out.println("Thread: " + Thread.currentThread().getName());
    }
}
service.execute(new Task());
```

```java
// Callable (returns value)
static class Task implements Callable<Integer> {
    public Integer call() throws Exception {
        Thread.sleep(3000);
        return new Random().nextInt();
    }
}
Future<Integer> f = service.submit(new Task());
Integer result = f.get();
```

