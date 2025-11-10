# Where to Create the Lock Object

A lock is useful **only if it is shared** among threads accessing the same resource.

```
If every thread creates its own lock → No synchronization occurs.
```

Therefore, the lock **must be created once**, not inside the method.

---

## ✅ Correct: Lock Defined as a Field (Shared Among Threads)

```java
public class TicketBookingService {

    private final ReentrantLock lock = new ReentrantLock(); // one shared lock
    private int availableTickets = 1;

    public void bookTicket() {
        lock.lock();
        try {
            if (availableTickets > 0) {
                availableTickets--;
                System.out.println("Ticket booked!");
            }
        } finally {
            lock.unlock();
        }
    }
}
```

### Why This Works
- All threads calling `bookTicket()` use **the same lock**
- Only one thread can enter the critical section at a time

---

## ❌ Incorrect: Lock Created Inside Method (Not Shared)

```java
public void bookTicket() {
    ReentrantLock lock = new ReentrantLock(); // NEW lock every call
    lock.lock();
    try {
        // critical section NOT protected
    } finally {
        lock.unlock();
    }
}
```

### Why This Fails
- Each thread gets its **own private lock**
- No mutual exclusion
- Race conditions still occur

---

## Visual Explanation

### Incorrect (lock per call)
```
Thread 1 → lock1
Thread 2 → lock2
Thread 3 → lock3
```
No thread waits → **Unsafe**

### Correct (shared lock)
```
                Shared Lock
                     |
        ---------------------------------
        |               |               |
    Thread 1        Thread 2        Thread 3
```
Only one enters at a time → **Safe**

---

## Where to Place the Lock

| Need | Where to Declare Lock | Example |
|------|-----------------------|---------|
| Protect instance fields | instance field | `private final ReentrantLock lock = new ReentrantLock();` |
| Protect static/shared data | static field | `private static final ReentrantLock lock = new ReentrantLock();` |

---

## Final Rule

```
A lock must be shared to ensure synchronization.
Therefore: Create the lock as a field, not inside the method.
```
