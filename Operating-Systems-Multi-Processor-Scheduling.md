# Operating Systems - Multiprocessor
## 10.1 Multi-processor and Multi-core
- We can classify multiprocessor systems as follows:
   - **Loosely-coupled or distributed multiprocessor or cluster**: 
      - It consists of a collection of relatively **`autonomous systems`**, each processor having **`its own main memory`** and **`I/O channels`**.
   - **Functionally specialized processors:** An example is an I/O processor.
      - In this case, there is a master, general-purpose processor.
      - Specialized processors are controlled by the master processor and provide services to it.
   - **Tightly-coupled multiprocessor:** 
     - It consists of a set of processors that **`share a common main memory`** and are under the **`integrated control`** of an **`operating system`**.

### Granularity
- A good way of categorizing multiprocessors and placing them in context with other architectures is to consider the synchronization granularity: `frequency of synchronization` between processes in a system.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/w4FPu_jpw-kdC1WK1vc81gEhbGk_s9D-H2qlws1l8EzgsuwOYKVHrGdmmf45quqKKrYcrktgB-65)

    Independent Parallelism
- With independent parallelism, there is no explicit synchronization among processes.
- Each represents a single, independent application or job.
> A typical use of this type of parallelism is in a time-sharing system.
- Each user is performing a particular application such as word processing or using a spreadsheet.
- The multiprocessor provides the same service as multiprogrammed uniprocessor.
- Because more then one processor is available, average response time to the users will be less.\
&nbsp;
- It is possible to achieve a similar performance gain by providing each user with a **personal computer** or **workstation**.
- If a file or information are to be shared, then the individual systems must be hooked together into a **distributed system** supported by a **network**.\
&nbsp;
- On the hand, a single, multiprocessor shared system in many instances is more ***cost-effective*** than a distributed system, allowing economies of scale in ***disks*** and other ***peripherals***.

***

    Coarse and Very Coarse-Grained Parallelism
  - With coarse and very coarse-grained parallelism, there is synchronization among processes, but at a very gross level.\
&nbsp;
- Imagine a program that:
   - Takes a specification of files needing `recompilation` to `rebuild` a `piece of software`.
   - And determines which of these compiles (usually all of them) can be run simultaneously.
   - The program then `spawns` one process for each parallel compile.\
&nbsp;
- In general, any collection of concurrent processes that need to communicate or synchronize can benefit from the use of a multiprocessor architecture.
- If the case of very <u>infrequent interaction</u> among processes, a distributed system can provide good support.
- However, if the interaction is somewhat <u>more frequent</u>, then the overhead of communication across the network may negate some of the potential speedup.
***

    Medium-Grained Parallelism
- Whereas independent, very-coarse, and coarse-grained parallelism can be either supported on either a multiprogrammed uni-processor or a multi-processor with <u>little or no impact on the scheduling function</u>, we need to reexamine scheduling when dealing with **scheduling of threads**.
***
    Fine-grained parallelism
- Fine-grained parallelism represents a much more complex use of parallelism than is found in the use of threads.

### Design Issues
- Scheduling on a multiprocessor involves three interrelated issues:
   - The assignment of processes to processors.
   - The use of multiprogramming on individual processors.
   - The actual dispatching of a process.
> This approach will depend on:
> 1. Degree of granularity of the applications.
> 2. Number of processors available.

#### 1. Assignment of Processes to Processors
- If we assume that the architecture of the multiprocessor is uniform, `in the sense that no processor has a particular physical advantage with respect to access to main memory or to I/O devices`, then the simplest scheduling approach is to:
  - Treat the processor as a **pooled resource** and assign processes to processors **on demand**.\
&nbsp;
> The question then arises as to whether the assignment should be <u>static</u> or <u>dynamic</u>.
- If a process is permanently assigned to one processor from activation until its completion, then a dedicated **<u>short-term queue</u>** is maintained for each processor.\
&nbsp;
- An advantage of this approach is that there may be **<u>less overhead</u>** in the scheduling function, because the processor assignment is made once and for all.
- Also, the use of dedicated processors allows a **strategy** known as **group or gang scheduling**.\
&nbsp;
- A disadvantage of static assignment is the one processor can be ***`idle`*** with an ***`empty queue`*** while another processor has a ***`backlog`*** .
- To prevent this situation, a common queue can be used.
  - All processes go into one global queue and are scheduled to any available processor.
  - Thus, over the life of a process, the process may be executed on different processors at different times.
  - In a tightly-coupled shared-memory architecture, the **`context information`** for all processes will be **`available`** to **`all processors`**, and therefore the **`cost`** of scheduling a process will be independent of the identity of the processor on which it is scheduled.
- Yet another option is **dynamic load balancing**, in which threads are moved from a queue for one processor to a queue for another processor; **Linux** uses this approach.
***
- Regardless of whether processes are dedicated to processors or not, some means is needed to assign processes to processors.
- Two approaches have been used:
  - Master/Slave.
  - Peer.
##### *Master/Slave*
- With a master/slave architecture, key kernel functions of the operating system always run on a particular processor.
- The other processors may only execute user programs.
- The master is responsible for scheduling jobs.
- Once a process is active, if the slave needs service (e.g., an I/O call), it must send a request to the master and wait for the service to be performed.\
&nbsp;
- This approach is quite simple and requires little enhancement to a uniprocessor multiprogramming operating system.
 - `Conflict resolution` is simplified because one processor has control of all (1) `memory` and (2) `I/O resources`.
- There are two disadvantages to this approach:
    - A failure of the master brings down the whole system.
    - The master can become a performance bottleneck. 

##### *Peer*
- The kernel can execute on any processor.
- Each processor does **self-scheduling** from the pool of available processes.
- The operating system must ensure that two processors do not choose the same process and that the processes are not somehow lost from the queue.

#### 2. The Use of Multiprogramming of Individual Processors
- When each process is statically assigned to a processor for the duration of its lifetime, a new question arises: Should that processor be multiprogrammed?
> It would appear particularly wasteful to tie up a processor with a single processor when that process may frequently be blocked waiting for I/O.
> > Or because the concurrency/synchronization considerations.
- In the traditional multiprocessor, 
    - <u>Coarse-grained or independent</u> synchronization granularity case: 
      - It is clear that each individual processor should be able to switch among a number of processes.
      - To achieve high utilization and therefore better performance.
    - <u>Medium-grained</u> applications case: 
      - Running on a multiprocessor with many processes, the situation is *`less clear`*.
      - When many processors are available, it is no longer paramount that every single processor **be busy** as possible.
      - Rather, we are concerned to provide the **best performance**, on average, for the applications.
      - An application that consists of a number of threads may run poorly unless all of its threads are available to run simultaneously.

#### 3. Process Dispatching
- We have seen that, on a multiprogrammed uni-processor, the use of **priorities** or of sophisticated scheduling algorithms based on **past usage** may improve performance over a simple-minded FCFS strategy.\
&nbsp;
- When we consider multiprocessors, these complexities `may be unnecessary` or even `counterproductive`.
- A simpler approach may be more effective with less overhead.