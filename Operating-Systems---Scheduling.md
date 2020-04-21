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
    - This is a decision whether to add a process to those that are at least `partially in memory` and therefore `available for execution`.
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
- In some systems, a newly created process begins in a swapped-out condition, in which case it is is added to a queue for the medium-term scheduler.    
