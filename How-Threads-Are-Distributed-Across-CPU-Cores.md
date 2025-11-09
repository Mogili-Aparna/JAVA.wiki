# How Threads Are Distributed Across CPU Cores

## 1. Who Decides Which Thread Runs on Which Core?

In Java, developers do **not** directly control which thread runs on which CPU core.

Thread-to-core assignment is handled by:
- The **Operating System Scheduler**
- The **JVM runtime (cooperating with OS)**
- The **CPU hardware** itself (final execution stage)

When you write:

```java
Thread t = new Thread(task);
t.start();
```

<p>You are only <em>requesting</em> execution.<br>
<strong>The OS scheduler ultimately decides where the thread runs.</strong></p>
<hr>
<h2>2. Can a Developer Force a Thread to Run on a Specific Core?</h2>
<p><strong>Not in standard Java.</strong></p>
<p>Some operating systems allow configuring <strong>CPU Affinity</strong> (binding threads to cores), but:</p>
<ul>
<li>
<p>Java does <strong>not</strong> provide built-in APIs for this.</p>
</li>
<li>
<p>Requires OS-specific native calls (via JNI).</p>
</li>
<li>
<p>Generally <strong>hurts performance</strong> because it limits scheduler flexibility.</p>
</li>
</ul>
<p>Therefore, <strong>in normal software development, we do NOT manually assign cores.</strong></p>
<hr>
<h2>3. How Scheduling Works (Simplified Model)</h2>
<ol>
<li>
<p>JVM creates threads.</p>
</li>
<li>
<p>Threads enter the <strong>Runnable Queue</strong>.</p>
</li>
<li>
<p>OS scheduler assigns runnable threads to available CPU cores.</p>
</li>
<li>
<p>If there are more runnable threads than cores, the threads <strong>take turns</strong>.</p>
</li>
</ol>
<pre><code>Threads &gt; Cores  → Time Slicing (Context Switching)
Threads ≤ Cores  → Threads can run simultaneously
</code></pre>
<p>Context switching has cost — too many threads reduces performance.</p>
<hr>
<h2>4. Example: Multi-Core System Behavior</h2>
<p>Machine: <strong>8 logical CPU cores</strong></p>
<p>If your Java program creates <strong>20 threads</strong>, the OS will do:</p>
<pre><code>Core 1: Run thread A (then switch to B, etc.)
Core 2: Run thread C
...
Core 8: Run thread H
Remaining 12 threads wait in queue.
</code></pre>
<p>So:</p>
<ul>
<li>
<p><strong>Not all threads run at the same time</strong></p>
</li>
<li>
<p><strong>More threads ≠ faster program</strong></p>
</li>
</ul>
<hr>
<h2>5. What About Hyper-Threading (SMT)?</h2>
<p>Many CPUs allow <strong>multiple hardware threads per physical core</strong> (e.g., Intel Hyper-Threading).</p>
<p>Example:</p>
<pre><code>4 physical cores × 2 hardware threads = 8 logical cores
</code></pre>
<p>Java sees <strong>8 available processors</strong> (<code inline="">Runtime.getRuntime().availableProcessors()</code>).</p>
<p>Hyper-threading improves utilization but does <strong>not double performance</strong>.</p>
<hr>
<h2>6. What Happens If You Create a Large Thread Pool?</h2>
<p>Example on an 8-core system:</p>
<pre><code class="language-java">ExecutorService pool = Executors.newFixedThreadPool(100);
</code></pre>
<ul>
<li>
<p><strong>100 Java threads</strong> are created.</p>
</li>
<li>
<p>But <strong>only 8</strong> can run <em>at the same time</em>.</p>
</li>
<li>
<p>Remaining threads <strong>wait</strong> and get CPU time through <strong>context switching</strong>.</p>
</li>
</ul>
<p>This leads to:</p>
<ul>
<li>
<p>Increased <strong>overhead</strong></p>
</li>
<li>
<p>Potential <strong>slower performance</strong></p>
</li>
<li>
<p>Higher memory usage</p>
</li>
</ul>
<p>So <strong>more threads is not always better</strong>.</p>
<hr>
<h2>7. How Many Threads Should You Use?</h2>
<h3>For <strong>CPU-Bound Tasks</strong> (calculations, encryption, image processing)</h3>
<pre><code>Optimal Threads ≈ Number of CPU Cores
</code></pre>
<pre><code class="language-java">int cores = Runtime.getRuntime().availableProcessors();
ExecutorService pool = Executors.newFixedThreadPool(cores);
</code></pre>
<h3>For <strong>I/O-Bound Tasks</strong> (networking, DB reads, file I/O)</h3>
<p>Threads spend time <strong>waiting</strong>, so you can create more:</p>
<pre><code>Optimal Threads ≈ Cores * 2 (or more depending on wait time)
</code></pre>
<hr>
<h2>Summary</h2>

Question | Answer
-- | --
Who assigns threads to cores? | The OS scheduler, not the developer.
Can developers choose the core? | Not in pure Java (only with native / OS-specific hacks).
What happens when threads > cores? | The OS uses time slicing, causing performance overhead.
How should thread pools be sized? | CPU-bound tasks ≈ cores, I/O-bound tasks = more than cores.


<hr>
<h2>Key Takeaway</h2>
<p>Concurrency is not about creating <em>many</em> threads.<br>
It's about creating the <strong>right number of threads</strong> to match the CPU and workload characteristics.</p>
<pre><code>More threads ≠ More performance
Efficient scheduling and pool sizing = Better performance
</code></pre>
<hr>

<h2>Example Scenario — Shared Data Between Two Threads</h2>

```java
class Worker {
    int counter = 0; // shared data

    void start() {
        Thread t1 = new Thread(() -> doWork());
        Thread t2 = new Thread(() -> doWork());
        t1.start();
        t2.start();
    }

    void doWork() {
        // uses shared counter
    }
}
```


Will t1 and t2 run on different CPU cores?
  `Yes — they may run on different cores if multiple cores exist.
   We do not control this.

Will they share the same memory?
 `Yes. counter is part of the same object → shared across threads.'

<hr>

Topic | Explanation
-- | --
Who decides where threads run? | The Operating System Scheduler, not the developer.
Can t1 and t2 run on different CPU cores? | Yes, they can — if multiple cores are available.
Can we force t1 → Core 0 and t2 → Core 1? | No, not in pure Java.
What if only one core exists? | Both threads will time-share that one core (context switching).


<h2>Visual Representation</h2>

```
           JVM Threads
         t1        t2
          \        /
           \      /
        Runnable Queue (OS Scheduler)
              ↓           ↓
         CPU Core 1    CPU Core 2    ← If available
```

If only one core exists:

```
Core 1:
Runs t1 for a short slice
Then runs t2
Then t1
Then t2
...
(context switching)
```

Key Points :
* Even though the threads may run on different cores, the shared data is still shared, meaning:
* You must handle visibility issues (volatile)
* And atomicity issues (synchronized or AtomicInteger)
* The CPU core assignment does not solve concurrency issues.

<h2>Single-Core vs Multi-Core and the Need for volatile</h2>


System | Can threads truly run at same time? | Visibility Problem Possible? | Is volatile still needed?
-- | -- | -- | --
Single-Core CPU | No (threads time-slice, one at a time) | Yes (due to compiler + CPU reordering + caches) | Yes, still needed
Multi-Core CPU | Yes (threads can run on different cores) | Definitely Yes (each core has its own cache) | Yes


Key Points:
* Even on single-core, visibility issues still occur because:
* Each thread has its own working memory / registers
* JVM and CPU perform instruction reordering
* Variables may be cached, not read from main memory
So:
`volatile is about VISIBILITY, not about number of cores.`

