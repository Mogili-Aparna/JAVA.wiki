# Concurrency in Java — Introduction

## 1. Why Do We Need Concurrency?

Modern applications often need to perform **multiple tasks at the same time**. Without concurrency, tasks would run **sequentially**, making applications slow, unresponsive, and unable to scale.

Examples:
- A web server handling many user requests
- A UI application responding to user input while updating the screen
- A service processing messages while writing logs and calling APIs

### Hardware Angle

Modern CPUs have **multiple cores** and **hardware threads**.  
Concurrency allows programs to **utilize multiple CPU cores effectively**.

```

Single-Core CPU                Multi-Core CPU

---

Executes one task              Can truly perform multiple
at a time.                     tasks in parallel.

```

---

## 2. Concurrency vs Parallelism

| Concept | Meaning | Example |
|--------|---------|---------|
| **Concurrency** | Multiple tasks *in progress* (interleaved) | Switching between tasks rapidly (even on 1 CPU) |
| **Parallelism** | Tasks running *at the exact same time* | Running 4 tasks on 4 cores simultaneously |

Concurrency is about **structure**.  
Parallelism is about **execution**.

---

## 3. Why Concurrency Is Needed

| Reason | Description |
|--------|-------------|
| **Performance / Throughput** | Handle more tasks efficiently. |
| **Responsiveness** | Prevent blocking the main thread (avoid UI freeze). |
| **CPU Utilization** | Fully use multi-core processors. |
| **Non-blocking I/O** | Avoid waiting while reading/writing from network/disk. |

---

## 4. How Java Supports Concurrency (High-Level Overview)

| Level | Concept / API | Description |
|------|---------------|-------------|
| Low-Level | `Thread`, `Runnable` | Direct thread management. |
| Medium-Level | `ExecutorService` (Thread Pools) | Efficient management of multiple threads. |
| High-Level | **Fork/Join Pool** | Divide tasks into smaller sub-tasks and run in parallel. |
| High-Level | **Parallel Streams** | Automatically parallelize stream operations. |
| Async Programming | `CompletableFuture` | Compose asynchronous workflows without blocking. |
| Lock-Free Concurrency | `AtomicInteger`, `AtomicReference` | Perform atomic operations without synchronization. |

---

## 5. Real-World Use Cases

| Domain | Example |
|--------|---------|
| Web Servers | Serving multiple HTTP requests. |
| Databases | Handling concurrent queries / transactions. |
| Messaging Systems | Kafka / RabbitMQ consumers processing messages. |
| UI/Frontend | Background processing without blocking the main UI thread. |
| Gaming / Simulation | Physics, AI, rendering running simultaneously. |

---

## 6. Challenges Introduced By Concurrency

| Problem | Description |
|---------|-------------|
| **Visibility Issues** | One thread may not see updates made by another. |
| **Race Conditions** | Incorrect updates when two threads access shared data. |
| **Deadlock** | Threads wait on each other forever. |
| **Starvation / Livelock** | Some threads never get a chance to run. |

These will be solved using:
- `volatile`
- `synchronized`
- Locks and Semaphores
- Atomic variables
- Lock-free algorithms

---

## Summary

- Concurrency makes applications **faster, scalable, and responsive**.
- Java provides multiple concurrency mechanisms from basic `Thread` to advanced `CompletableFuture` and `Atomic` classes.
- Concurrency introduces complexity, which must be carefully managed.

---