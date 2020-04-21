# Operating Systems - Scheduling
> In a **`multiprogramming system`**, `multiple processes` exist `concurrently` in `main memory`.
- Each process alternates between 
   - Using a processor.
   - Waiting for some event to occur, such as the **completion** of an **I/O operation**.
- The processor or processors are kept busy by executing one process while the others wait.

## 9.1 Types of Processor Scheduling
> The aim of processor scheduling is to assign processes to be executed by the processor or processors over time, in a way that meets `system objectives`, such as:
>   - Response time.
>   - Throughput.
>   - Processor efficiency.

- In many systems, this scheduling activity is broken down into `three separate functions`:
   - long-
   - medium-
   - short-
   term scheduling.
- The names suggest the **`relative time scales`** with which these functions are performed.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/EIIrvEhZu61AIHdv_NOueDmbq8RHYNsYVKtg_XbrdceGp_TmS8rmFFdZuabuPOnu8SaEEymyPeCQ)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/qIb9FCw2GQce-h0THWAmCMYC-mYPZD-WKkhHXezp0QrbE4TZaTjnBQKEYxiWXxY3DHSgtmS9xcZP)\
&nbsp;
- <u>Long-term scheduling</u>: is performed when a **`new process`** is **`created`**.
   - This is a decision whether to add a new process to the `set of processes` that are `currently active`.
 - <u>Medium-term scheduling</u>: is a part of the **`swapping function`**.
    - This is a decision whether to add a process to those that are `at least partially in memory` and therefore `available for execution`.
- <u>Short-term scheduling</u>: is the actual decision of `which ready process` to `execute next`.

***

    Effects of Scheduling
- Scheduling affects the performance of the system because it `determines which processes will wait and which will progress`.
- Fundamentally, scheduling is a matter of managing queues to:
   1. Minimize queuing delay.
   2. Optimize performance in a queuing environment.

### Long-Term Scheduling
> The long-term scheduler determines which programs are `admitted to the system for processing.`
- Thus, it controls the **degree** of **multiprogramming**.
- Once admitted, a `job` or `user program` becomes a `process` and is added to the queue for the short-term scheduler.
- In some systems, a newly created process begins in a swapped-out condition, in which case it is is added to a queue for the medium-term scheduler.    \
&nbsp;
- In a **batch system**, or for the **batch portion of an OS**, newly-submitted jobs are:
    - Routed to `disk`.
    - Held in a `batch queue`.
- The long-term scheduler, creates processes from the queue when it can.
- There are two decision involved:
   1. The scheduler must decide `when` the OS can take on one or more additional processes.
   2. And the scheduler must decide `which` `job` or `jobs` to `accept` and `turn` into `processes`.

##### Decision One
> Generally driven by the desired degree of multiprogramming.
- The **`more processes`** that are created, the **`smaller`** is the `percentage of time` that each process `can be executed` (i.e., more processes are competing for the same amount of processor time).
- Thus, the long-term scheduler may limit the degree of multiprogramming to provide satisfactory service to the the current set of processes.\
&nbsp;
- Each time a job terminates, the scheduler may decide to add one or more jobs.\
&nbsp;
- Additionally, if the `fraction of time` that the `processor` is `idle` `exceeds a certain threshold`, the long-term scheduler may be invoked.

##### Decision Two
- The decision as to which job to admit next can be a simple **`first-come-first-served (FCFS)`** basis.
   - Or it can be a tool to manage system performance.
- The criteria used may include:
   - Priority.
   - Expected execution time.
   - I/O requirements.
- For example, if the information is available, the scheduler may attempt to keep a `mix` of `processor-bound` and `I/O-bound` processes.
- Also, the decision can be depend **`on which I/O resources`** are to be requested, in an attempt to **`balance I/O usage`**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/GGnuDWXqLl2FJioqIzmDDw0MxZs36MZ4MQ3y921jcTwoelIF48M7qawnifdS1JldMxZBygF7eomz)

### Medium-Term Scheduling
- Typically, swapping-in decision is based on the need to manage the **degree of multiprogramming**.
- On a system that `does not use virtual memory`, `memory management` is also an issue.
- Thus, the swapping-in decision decision will consider the `memory requirements` of the swapped-out processes.

### Short-Term Scheduling
- In terms of **`frequency of execution`**, the long-term scheduler executes `relatively infrequently` and makes the coarse-grained decision of:
   - Whether or not to take on a new process.
   - Which one to take.
- The medium-term scheduler is executed somewhat `more frequently` to:     
   - Make a swapping decision.
- The short-term scheduler, also known as the **dispatcher**, executes `most frequently` and makes the fine-grained decision of:
   - Which process to execute next.\
&nbsp;
 - The short-time scheduler is invoked whenever an event occurs that:
    - May lead to the **`blocking`** of the current process.
    - Or that may provide an opportunity to `preempt a currently running process in favor of another`.
- Examples of such events include:
   - Clock interrupts.
   - I/O interrupts.
   - Operating system calls.
   - Signals (e.g., semaphores).

