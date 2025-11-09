## 1. Visibility Problem

### Example

```java
volatile boolean flag = true;

Thread T1:
flag = false;   // update

Thread T2:
while (flag) {
    // do some work...
}
```

### Why the Problem Occurs
Each CPU core has its own <strong>local cache</strong>.

```
           Shared Main Memory
                   |
      -----------------------------
      |                           |
 Core 1 Cache                Core 2 Cache
 (Thread T1)                 (Thread T2)
```

<ul>
<li>
<p><code inline="">T1</code> updates <code inline="">flag</code> in its cache.</p>
</li>
<li>
<p><code inline="">T2</code> may still see the <strong>old value</strong> because its cache isn't refreshed.</p>
</li>
<li>
<p>So <code inline="">T2</code> <strong>loops forever</strong>.</p>
</li>
</ul>
<h3>Solution: Use <code inline="">volatile</code></h3>
<p>Making the variable <code inline="">volatile</code> ensures:</p>
<ol>
<li>
<p>Writes directly go to <strong>main memory</strong>.</p>
</li>
<li>
<p>Reads always fetch the <strong>latest value</strong> from main memory.</p>
</li>
</ol>
<pre><code>volatile is used to fix VISIBILITY issues.
</code></pre>
<p>Useful for:</p>
<ul>
<li>
<p>Stop flags</p>
</li>
<li>
<p>Configuration variables</p>
</li>
<li>
<p>States that are <em>written and read but not modified based on previous state</em></p>
</li>
</ul>
<hr>
<h2>2. Atomicity Problem</h2>
<h3>Example</h3>
<pre><code class="language-java">int value = 1;

Thread T1: value++;
Thread T2: value++;
</code></pre>
<p>Even if <code inline="">value</code> is declared <code inline="">volatile</code>, the increment operation is:</p>
<pre><code>value++  ==  read value  → add 1 → write value
</code></pre>
<p>This is <strong>not atomic</strong>. It is <strong>three separate operations</strong>.</p>
<h3>Possible Interleaving</h3>
<pre><code>T1 reads value = 1
T2 reads value = 1
T1 writes value = 2
T2 writes value = 2   ← lost update
</code></pre>
<p>Expected: 3<br>
Actual: <strong>2</strong></p>
<p>This is a <strong>race condition</strong> due to <strong>non-atomic operations</strong>.</p>
<hr>
<h2>3. Fixing Atomicity</h2>
<h3>Option 1: <code inline="">synchronized</code></h3>
<pre><code class="language-java">synchronized (this) {
    value++;
}
</code></pre>
<p>This allows only <strong>one thread</strong> to modify the variable at a time.</p>
<h3>Option 2: Use <code inline="">AtomicInteger</code></h3>
<pre><code class="language-java">AtomicInteger value = new AtomicInteger(1);
value.incrementAndGet();   // atomic operation
</code></pre>
<p><code inline="">AtomicInteger</code> performs read-modify-write as <strong>one indivisible CPU-level atomic operation</strong>, without locking.</p>
<hr>
<h2>4. Useful Methods in <code inline="">AtomicInteger</code></h2>

Method | What It Does
-- | --
incrementAndGet() | Increment and return updated value
getAndIncrement() | Return current value, then increment
decrementAndGet() | Decrement and return
addAndGet(n) | Add n and return updated value
compareAndSet(expected, newValue) | Atomically update only if old value matches expected


<hr>
<h2>Summary</h2>
<ul>
<li>
<p><code inline="">volatile</code> solves <strong>visibility</strong>, not atomicity.</p>
</li>
<li>
<p><code inline="">value++</code> is <strong>not atomic</strong> even if <code inline="">volatile</code>.</p>
</li>
<li>
<p>Use <code inline="">AtomicInteger</code> or <code inline="">synchronized</code> to fix <strong>race conditions</strong>.</p>
</li>
<li>
<p>For performance-sensitive shared state, use <strong>CAS-based atomic classes</strong>.</p>
</li>
</ul>
<pre><code>Visibility Problem → use volatile
Atomicity Problem → use AtomicInteger or synchronized
</code></pre>
<hr>

## Real-World Usage Examples: `volatile`, `AtomicInteger`, and `synchronized`


## 1. When to Use `volatile`

### Use Case  
You need to **communicate a simple state or flag** between threads, and there is **no dependency on the previous value**.

### Real Scenario: Graceful Stop Signal for a Background Thread

```java
public class ServerMonitor {

    private volatile boolean running = true; // Visibility guarantee

    public void start() {
        Thread monitorThread = new Thread(() -&gt; {
            while (running) {     // Always sees latest value of running
                System.out.println("Monitoring server...");
                try { Thread.sleep(500); } catch (InterruptedException e) {}
            }
            System.out.println("Monitoring stopped.");
        });

        monitorThread.start();
    }

    public void stop() {
        running = false; // Immediately visible to other thread
    }

    public static void main(String[] args) throws Exception {
        ServerMonitor monitor = new ServerMonitor();
        monitor.start();
        Thread.sleep(2000);
        monitor.stop();
    }
}
```

<h3>Why <code inline="">volatile</code>?</h3>
<ul>
<li>
<p>Ensures <strong>visibility</strong> of updates across threads.</p>
</li>
<li>
<p>No atomic modification required.</p>
</li>
<li>
<p>Typically used for <strong>flags, modes, ready-state indicators</strong>.</p>
</li>
</ul>
<hr>
<h2>2. When to Use <code inline="">AtomicInteger</code></h2>
<h3>Use Case</h3>
<p>A shared numeric value is <strong>modified frequently by multiple threads</strong> and needs a <strong>thread-safe increment</strong>.</p>
<h3>Real Scenario: Counting Incoming Requests / Events</h3>

```java
import java.util.concurrent.atomic.AtomicInteger;

public class RequestCounter {

    private static final AtomicInteger requestCount = new AtomicInteger(0);

    public static void handleRequest() {
        int current = requestCount.incrementAndGet(); // Atomic increment
        System.out.println("Handling request #" + current);
    }

    public static void main(String[] args) {
        for (int i = 0; i &lt; 5; i++) {
            new Thread(RequestCounter::handleRequest).start();
        }
    }
}
```

<h3>Why <code inline="">AtomicInteger</code>?</h3>
<ul>
<li>
<p><code inline="">value++</code> is <strong>not atomic</strong>.</p>
</li>
<li>
<p><code inline="">incrementAndGet()</code> is:</p>
<pre><code>read → increment → write  (done as one indivisible step)
</code></pre>
</li>
<li>
<p>Used for:</p>
<ul>
<li>
<p>Request counters</p>
</li>
<li>
<p>Online user counters</p>
</li>
<li>
<p>Dashboard metrics</p>
</li>
<li>
<p>Rate limiting</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>3. When to Use <code inline="">synchronized</code></h2>
<h3>Use Case</h3>
<p>Multiple shared variables must be modified together as <strong>one logical operation</strong>.</p>
<h3>Real Scenario: Bank Transfer (must be atomic)</h3>

```java
public class BankAccount {

    private int balance;

    public BankAccount(int initialBalance) {
        this.balance = initialBalance;
    }

    public synchronized void transfer(BankAccount target, int amount) {
        if (this.balance &gt;= amount) {
            this.balance -= amount;   // deduction
            target.balance += amount; // deposit
        }
    }

    public int getBalance() {
        return balance;
    }

    public static void main(String[] args) throws InterruptedException {
        BankAccount a = new BankAccount(1000);
        BankAccount b = new BankAccount(1000);

        Thread t1 = new Thread(() -&gt; a.transfer(b, 100));
        Thread t2 = new Thread(() -&gt; b.transfer(a, 200));

        t1.start();
        t2.start();
        t1.join();
        t2.join();

        System.out.println("Account A Balance: " + a.getBalance());
        System.out.println("Account B Balance: " + b.getBalance());
    }
}
```

<h3>Why <code inline="">synchronized</code>?</h3>
<ul>
<li>
<p>Transfer requires <strong>complex read-modify-write operations</strong>.</p>
</li>
<li>
<p>Must prevent simultaneous access.</p>
</li>
<li>
<p>Ensures <strong>only one thread executes inside method at a time</strong>.</p>
</li>
</ul>
<hr>
<h2>Comparison Summary</h2>

Situation | Best Choice | Reason
-- | -- | --
A thread needs to signal another thread | volatile | Fixes visibility problem only
Many threads increment a shared counter | AtomicInteger | Atomic increment without locking
Need to update shared state across multiple variables in one step | synchronized | Ensures atomic block of execution
Advanced lock-free shared state updates | AtomicReference + CAS | Used in high-performance concurrent structures


<hr>
<h2>Quick Decision Rules (Interview Cheat Sheet)</h2>
<pre><code>Visibility Problem → Use volatile
Atomicity Problem → Use AtomicInteger or synchronized
Multiple-step business logic → synchronized
High-performance lock-free → AtomicReference + compareAndSet
</code></pre>
<hr>