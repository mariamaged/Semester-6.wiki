# Operating Systems - Scheduling
> In a **`multiprogramming system`**, `multiple processes` exist `concurrently` in `main memory`.
- Each process alternates between 
   - Using a processor.
   - Waiting for some event to occur, such as the **completion** of an **I/O operation**.
- The processor or processors are kept busy by executing one process while the others wait.

## 9.1 Types of Processor Scheduling
> The aim of processor scheduling is to `assign processes to be executed` by the processor or processors over time, in a way that meets `system objectives`, such as:
>   - Response time.
>   - Throughput.
>   - Processor efficiency.

- In many systems, this scheduling activity is broken down into **`three separate functions`**:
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
- Fundamentally, scheduling is a matter of `managing queues` to:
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
- The long-term scheduler creates processes from the queue when it can.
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
- Additionally, if the `fraction of time` that the `processor` is `idle` `exceeds a certain threshold`, the long-term scheduler may be `invoked`.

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
    - May `lead` to the **`blocking`** of the current process.
    - Or that may `provide` an **`opportunity`** to `preempt a currently running process in favor of another`.
- Examples of such events include:
   - Clock interrupts.
   - I/O interrupts.
   - Operating system calls.
   - Signals (e.g., semaphores).

## 9.2 Scheduling Algorithms
### Short-Term Scheduling Criteria
> The main objective of short-time scheduling is to allocate processor time in such a way to optimize one or more aspects of the system behaviour.
- Generally, a set of criteria is established against which various scheduling policies may be evaluated.
- The commonly used criteria can be categorized along two dimensions:
   - **User-oriented**.
   - **System-oriented**.

##### User-oriented
> **`User-oriented:`** criteria relate to the behaviour of the system as perceived by the individual user or process.
- An example is response time in interactive systems.
- Response time is the elapsed time between submission of a request until the response begins to appear as output.
   - This quantity is visible to the user and is naturally of an interest to the user.\
&nbsp;
 - We would like a scheduling policy that provides **"good service"** to **"various users"**.
 - In the case of response time, a threshold may be defined, say two seconds.
 - Then, a goal of the scheduling mechanism should be to maximize the number of users who experience an **average response time** of two seconds or less.

##### System-oriented
> **`System oriented:`** the focus is on effective and efficient utilization of the processor.
- An example is throughput, which is the rate at which which processes are completed.
- This is certainly a worthwhile measure of system performance and one that we would like to maximize.
- However, it focuses on **`system performance`** rather than **`service`** provided to the user.

> Whereas user-oriented criteria are important on virtually all systems, system-oriented criteria are generally of minor importance on single-user systems.

##### Performance-related
- Performance-related criteria are classified as **`quantitative`** and generally can be **`readily measured`**.
- Example include:
    - Response time.
    - Throughput.

##### Not Directly Performance-related
- Either qualitative in nature.
- Or do not lend themselves readily to measurement and analysis.\
&nbsp;
 - An example of such criterion is predictability.
 - We would like for the service provided to users to exhibit the `same characteristics` over time, independent of other work being performed by the system.
 - To some extent, this criterion can be measured by calculating `variances` as a function of `workload`.
 - However, this is **`not nearly straightforward`** as measuring throughput or response time as a function of `workload`.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/KTRgS4Zt--evMJG37puUeaUb9Ve5ySeoybGILhqWspsgP3wE6T3ugZXiqNnrb-Q1DV7Z-t-eFxug)

- Those are **interdependent**, and it is `impossible to optimize all of them`  **simultaneously**.
- For example, providing good response time may require a scheduling algorithm that switches between processes frequently.
   - This increases the overhead of the system, reducing throughput.

### The Use of Priorities
- In many systems, each process is assigned a priority and the scheduler will always choose a process of `higher priority` over one of `lower priority`.
> The queuing diagram is simplified, ignoring the existence of multiple blocked queues and of suspended states.

> Instead of a **single ready queue**, we provide a `set of queues`, in **descending order of priority**: RQ0, RQ1, ..., RQn with priority[RQi] > priority[RQj] for i > j.

![enter image description here](https://lh3.googleusercontent.com/qk-XJmY-FsAYFjK9koUEBrT8_KQciPZ9nZwZsXkIVLOHLIjJ1E0ry0VrjhF5gfd69jRI1QlT6zZj)

- When a scheduling decision is to be made, the scheduler will start at the highest-priority ready queue (RQ0).
   - If there are one or more processes in the queue, a process is selected using **`some scheduling policy`**.
- If RQ0 is empty, then RQ1 is examined, and so on.\
&nbsp;
- One problem with a **`pure priority scheduling scheme`** is that a lower priority processes may suffer **`starvation`**.
- This will happen if there is always a steady supply of higher-priority ready processes.
- If this behaviour is not desirable, the priority of a process can change with its **age** or **its execution history**.

#### Alternative Scheduling Policies
- The **scheduling function** determines which process, among ready processes, is selected next for execution.
- The function may be based on:
   - Priority.
   - Resource requirements.
   - Execution characteristics of the process.\
&nbsp;
- The **decision mode** specifies the `instants in time` at which the `selection function is exercised` (`the dispatcher is invoked`).
- There are two general categories:
   - **Nonpreemptive:** In this case, once a process is in the Running state, it continues to execute until:
      - (a) It terminates.
      - (b) It blocks itself to wait for I/O or to request some OS service.  
   - **Preemptive:** The currently running process may be interrupted and moved to the Ready state by the OS.
     - (a) The decision to preempt may be performed when a new process arrives.
     - (b) When an interrupt occurs that places a blocked process in the Ready state.
     - \(c\) Periodically, based on a clock interrupt.\
&nbsp;
- Preemptive policies incur **`greater overhead`** than non-preemptive ones but may provide **`better service`** to the total population of processes, because `they prevent any one process from monopolizing the processor`.
- In addition, the **`cost`** of preemption may be **`kept relatively low`** by:
   - Using efficient process-switching mechanisms. 
   - Providing a large main memory to keep a high percentage of programs in main memory.

#### Comparison

    Service Time (Ts)

- We can think of these processes as **`batch jobs`**, with the service time being the **`total execution time`**.
- Alternatively, we can think of them as **`ongoing processes`** that require alternate use of the processor and I/O in a repetitive fashion. 
   - In this latter case, the service times represent the **`process time required in one cycle`**.
- In either case, in terms of `queuing model`, this quantity responds to the service time.
***

    Turnaround Time (TAT)
- First, the finish time of each process is determined.
- From this, we can determine the turnaround time.
- **Turnaround time (TAT):** is the **Residence time (Tr)**, or the **total time** that the item spends in the system (waiting time plus service time).
- A more useful figure is is the **`normalized turnaround time`**.
   - Which is the ratio of turnaround time to service time.
   - This value indicates the **`relative delay`** experienced by a process.
   - Typically, the longer the process execution time, the greater is the absolute amount of delay that can be tolerated.
  - The minimum possible value for this ratio is **1.0**.
  - Increasing values correspond to a a decreasing level of service.
## First-Come-First-Served (First-in-First-out)
- It is also known as strict queuing scheme.
- As each process becomes ready, it joins the ready queue.
- When the currently running process ceases to execute, the process that has been in the ready queue the longest is selected for running.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/cK827hYo6uVRVuRqzrUz0ognSxc4E9r0CWwCh8JJwCVJPlyClB9uAMZMgCoAfOK5k8qHAD2NlDFT)
***
    Disadvantages of FCFS

- FCFS performs much better for `long processes than short ones`.
   - The normalized turn around time for process Y is way out of line compared to other processes.
   - The turn around time is 100 times the required processing time.
   - This will happen whenever a short process arrives after a long process.\
&nbsp;
- Another difficulty with FCFS is that it tends to favor `processor-bound processes over I/O processes`.
   - When a processor-bound process is running, all of the I/O-bound processes must wait.
   - Some of these may be in I/O queues (blocked state) but may move back to the ready queue while the processor-bound process is executing.
   - At this point, most or all of the I/O devices may be idle, even though there is potentially work for them to do.
   - When the currently-running process leaves the Running state, the ready I/O-bound processes quickly move through the Running state and become blocked on I/O events.
   - If the processor-bound process is also blocked, the processor becomes idle.
   - Thus, the FCFS may result in **efficient use of both the processor and the I/O devices**.

> FCFS is not an attractive alternative on its own for a uniprocessor system.
> > However, it is often combined with a priority scheme to provide an effective scheduler.
> - Thus, the scheduler may maintain a number of queues, one for each priority level, and dispatch within each queue on **`first-come-first-served`** basis.

## Round Robin
> A straightforward way to reduce the penalty that short jobs suffer with FCFS is to use **`preemption`** based on a **`clock`**.

- A clock interrupt is generated at **periodic intervals**.
  - When the interrupt occurs, the currently running process is placed in the Ready queue.
  - The next Ready job is selected on FCFS basis.

> This technique is also known as **time slicing**, because each process is given a slice of time before being preempted.
- With round robin, the principal design issue is the `length` of **time quantum**, or **slice**, to be used.
- If the quantum is very short, then short processes will move through the system relatively quickly.\
&nbsp;
- On the other hand, there is processing overhead involved in:
   - Handling the clock interrupt.
   - Performing the scheduling and dispatching function.
- Thus, very short time quanta should be avoided.
- One useful guide is that the time quantum should be ***slightly greater*** than the time required for a **`typical interaction`** or **`process function`**.
- If it less, then most processes will require ***at least two time quanta***.
> Note, that in the limiting case of a time quantum that is longer than the longest-running process, round robin degenerates to FCFS.

![enter image description here](https://lh3.googleusercontent.com/JA28Q2lSo0UENcx4uwlIOjUPqV4k2HDG13VkXDigxEqVqVLULFvLX5-bWlbXrOGEPBZZUsrfKIAa)
![enter image description here](https://lh3.googleusercontent.com/gccyQFPGcdAxOOdnKv6Yp0xN9GUeaehUPa5TSHGEWpH-TBxb_a6cp4t-Z8KL42ecLPCsPEX6Wnaf)
![enter image description here](https://lh3.googleusercontent.com/a-EJDtpBS0ec8qbt7lghZXSJsWIulreSuhIXjy1bi8blKA0CEC1xoze3HLj9Wx-9EZhFDCReqN9g)
- Round Robin is particularly effective in a:
  - **General-purpose time-sharing** system.
  - **Transaction processing** system.\
&nbsp;
- One drawback to Round Robin is its relative treatment of **`processor-bound`** and **`I/O bound`** processes.
- Generally, an I/O bound process has a `shorter processor burst` (amount of time executing between I/O operations) than a processor-bound process.
   - If there is a mix of processor-bound and I/O-bound processes, then the following will happen:
   - An I/O-bound process uses a processor for a short period and then is blocked for I/O.
   - It waits for the I/O operation to complete and then joins the Ready queue.
   - On the other hand, a processor-bound generally uses a complete time quantum while executing and immediately return to the Ready queue.
   - Thus, processor-bound processes tend to receive an unfair amount of processor time, which results in:
     -  Poor performance for I/O-bound processes.
     - Inefficient use of I/O devices.
     - An increase in the variance of response time.

## Shortest Job First (SPN) [Shortest Process Next]
> Another way to reducing the bias in favor of long processes inherent in FCFS is the shortest process next (SPN) policy.
- This is a ***non-preemptive*** policy in which the process with the shortest expected process processing time is selected next.
- Thus, a short process will jump to the head of the queue past longer jobs.
## Shortest Remaining Time [SRT]
> SRT is a ***preemptive version*** of SPN.
- In this case, the scheduler always chooses the process that has the `shortest expected remaining processing time`.
   - When a ***new process joins the ready queue***, it may in fact have a shorter remaining time than the currently running process.
   - Accordingly, the scheduler must have an estimate of processing time to perform the selection function, and there is a ***risk*** of ***starvation*** of ***longer processes***.\
&nbsp;
- SRT does not have the bias in favor of long processes found in <u>FCFS</u>.
- Unlike <u>round robin</u>, no additional interrupts are generated, reducing overhead.
- On the other hand, ***elapsed service times*** must be recorded, contributing to overhead.
- SRT should also give superior turnaround time performance to <u>SPN</u>, because a short job is given ***immediate preference*** to a running longer job.

## Summary
![enter image description here](https://lh3.googleusercontent.com/bqzRM7UxQp3nUaZInOl4qp3A9MhSfyaKd96YmaubNkpV53BbKUJYdQdcq3z6cNqryjFXwWExf3QI)

![enter image description here](https://lh3.googleusercontent.com/xJwNYCO3B0iuUEgv7JDTUiZpNibeaku7IR4Bg5BEJfPUm6U-Q17PGfddvVXH54OuZ6QQHM78sXPQ)

![enter image description here](https://lh3.googleusercontent.com/PCUZMX3O2kKEhrmuGwRdhjsfBtY_IzeWZy7ni4Ir3jf5SG73_2VK-VZnOYP4sBALbFPfXFpb773q)

![enter image description here](https://lh3.googleusercontent.com/KpXgLEyBOE82SOwmbBSfhHEpzuwAyoFGvvHuWN8CZF15tWH9X1mZH71ZWwe4SUqPu8J3rX2ArWGe)