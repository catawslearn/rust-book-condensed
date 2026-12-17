# Fundamentals of Asynchronous Programming: Async, Await, Futures, and Streams

Many operations take a while, and it would be good to do other work while
waiting. Computers offer parallelism and concurrency, but program logic is
written mostly linearly. _Asynchronous programming_ lets you write code in terms
of potential pause points and eventual results, and handles the coordination
for you, without fixing in advance the order and manner in which each piece
runs.

Building on the threads of Chapter 16, this chapter covers futures, streams,
`async`/`await`, and the third-party crates that provide _async runtimes_, which
manage and coordinate the execution of async operations. The model is close to
C++20 coroutines (stackless state machines, with an executor you bring) and to
Kotlin coroutines, but with **no built-in runtime** and **lazy** futures.

Two kinds of slow operations:

- _CPU-bound_ (_compute-bound_): exporting a family video, which uses as much
  CPU and GPU as it can and may take minutes to hours. It is limited by
  processing speed and how much of it the operation gets. With one core and no
  preemption, that is, if the export ran _synchronously_, you couldn’t do
  anything else until it finished. The OS invisibly interrupts it often enough
  to let you keep working.
- _I/O-bound_: downloading a shared video, which uses little CPU and mostly
  waits for the network. It can only go as fast as the data arrives, and even
  loading a large file once it’s all there can take a second or two, which is a
  very long time for a processor doing billions of operations per second. Again
  the OS interrupts the program so the CPU can do other work.

OS preemption gives concurrency only **per program**: the OS interrupts one
program so others can run. We understand our own programs in more detail than
the OS does, so we can see opportunities for concurrency it can’t. A download
manager, for example, shouldn’t lock up its UI when a download starts, and should
allow several downloads at once. But many OS network APIs are _blocking_: they
stop the program until the data is completely ready.

> Note: Most function calls “block” in this sense. The term is usually reserved
> for calls that interact with files, the network, or other system resources,
> because those are where a program would benefit from the operation being
> _non_-blocking.

A thread per download avoids blocking the main thread, but the resources those
threads use eventually become a problem. Better: calls that don’t block in the
first place, and a set of tasks whose order and manner of execution the runtime
chooses. That is what _async_ (short for _asynchronous_) provides. Topics:

- How to use Rust’s `async` and `await` syntax and execute asynchronous
  functions with a runtime
- How to use the async model to solve some of the same challenges we looked at
  in Chapter 16
- How multithreading and async provide complementary solutions that you can
  combine in many cases

## Parallelism and Concurrency

The two terms now need separating. Think of a team splitting up work on a
software project.

**Concurrency**: one person works on several tasks before any of them is
complete, switching between them, like having two projects checked out and
switching when bored or stuck on one. Only one thing makes progress at any
instant.

<figure>

<img src="img/trpl17-01.svg" class="center" alt="A diagram with stacked boxes labeled Task A and Task B, with diamonds in them representing subtasks. Arrows point from A1 to B1, B1 to A2, A2 to B2, B2 to A3, A3 to A4, and A4 to B3. The arrows between the subtasks cross the boxes between Task A and Task B." />

<figcaption>Figure 17-1: A concurrent workflow, switching between Task A and Task B</figcaption>

</figure>

**Parallelism**: each team member takes one task and works on it alone, so
progress happens at the exact same time.

<figure>

<img src="img/trpl17-02.svg" class="center" alt="A diagram with stacked boxes labeled Task A and Task B, with diamonds in them representing subtasks. Arrows point from A1 to A2, A2 to A3, A3 to A4, B1 to B2, and B2 to B3. No arrows cross between the boxes for Task A and Task B." />

<figcaption>Figure 17-2: A parallel workflow, where work happens on Task A and Task B independently</figcaption>

</figure>

Both workflows may need coordination. A task thought to be independent may need
someone else to finish first, so some work that could be parallel is actually
_serial_: it can only happen in series, one task after another.

<figure>

<img src="img/trpl17-03.svg" class="center" alt="A diagram with stacked boxes labeled Task A and Task B, with diamonds in them representing subtasks. In Task A, arrows point from A1 to A2, from A2 to a pair of thick vertical lines like a “pause” symbol, and from that symbol to A3. In task B, arrows point from B1 to B2, from B2 to B3, from B3 to A3, and from B3 to B4." />

<figcaption>Figure 17-3: A partially parallel workflow, where work happens on Task A and Task B independently until Task A3 is blocked on the results of Task B3.</figcaption>

</figure>

The same goes for your own tasks: if one depends on another, your concurrent
work becomes serial too. The two can also interact. If a colleague is blocked
until you finish a task, you’ll likely focus only on that task to unblock them,
so you are no longer working in parallel with them, nor concurrently on your own
tasks.

The same applies to hardware. A single core performs one operation at a time
but can still be **concurrent**: with threads, processes, or async it pauses one
activity, switches to others, and eventually comes back. Multiple cores can also
be **parallel**, with unrelated tasks truly running at the same time.

Async Rust is usually concurrent. Depending on the hardware, the OS, and the
async runtime, that concurrency may also use parallelism under the hood.
