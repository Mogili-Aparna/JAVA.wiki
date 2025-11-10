# synchronized vs Lock in Java

Both `synchronized` and `Lock` provide **mutual exclusion** — ensuring only one thread executes a critical section at a time.  
You **do not use both together**. You choose one depending on your needs.

---

## 1. synchronized (Intrinsic Lock)

### Characteristics
| Feature | Behavior |
|--------|----------|
| Lock Type | Built-in JVM monitor lock |
| Acquire / Release | Automatic (enter/exit code block) |
| Exception Safety | Automatic release on exception |
| Fairness | Not guaranteed |
| Try-Acquire / Timeout | Not supported |
| Interruptible | No |
| Usage Complexity | Very simple |

### Example
```java
public synchronized void increment() {
    counter++;
}
```

Or using a lock object:
```java
synchronized(lockObject) {
    counter++;
}
```

### When to Use
- Critical section is small and simple
- No need for advanced control
- Code readability matters

---

## 2. ReentrantLock (Explicit Lock)

### Characteristics
| Feature | Behavior |
|--------|----------|
| Lock Type | Explicit software lock object |
| Acquire / Release | Manual (must call unlock()) |
| Fairness Option | Yes (`new ReentrantLock(true)`) |
| tryLock / tryLock(timeout) | Yes |
| Interruptible Lock Acquisition | Yes (`lockInterruptibly()`) |
| Usage Complexity | More advanced control |

### Example
```java
private final ReentrantLock lock = new ReentrantLock();

public void increment() {
    lock.lock();
    try {
        counter++;
    } finally {
        lock.unlock();
    }
}
```

### When to Use
- High contention (many threads competing)
- Need *tryLock()* to avoid blocking
- Need fair lock ordering
- Need interruptible locking

---

## Summary Comparison

| Aspect | synchronized | ReentrantLock |
|-------|--------------|---------------|
| Simplicity | Very easy | More control |
| Fairness | No | Optional fair lock |
| tryLock() support | No | Yes |
| interruptible lock wait | No | Yes |
| Auto unlock on exception | Yes | Must use `finally` |
| Performance | Good | Better under heavy contention |

---

## Final Rule

```
If code is simple → use synchronized.
If you need advanced lock control → use ReentrantLock.
```
