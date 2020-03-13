# Operating System - Concurrency
> Concurrency encompasses a `host of design issues`, including:
>  - Communication among processes.
>  - Sharing of and competing for resources (such as memory, files, and I/O access).
>  - Synchronization of the activities of multiple processes.
>  - Allocation of processor time to processes.

- Concurrency arises in three different contexts:
  - **Multiple applications:** Multiprogramming was invented to allow processing time to be dynamically shared among a number of active applications.
  - **Structured applications:** As an extension of the principles of modular design and structured programming, some applications can be effectively programmed as a set of concurrent processes.
  - **Operating system structure:** The same structuring advantages apply to system programs, and we have seen that operating systems are themselves often implemented as a set of processes or threads.

## 5.1 Principles of Concurrency
> In a **`single-processor multi-programming system`**, processes are `interleaved in time` to yield the appearance of `simultaneous execution`.
- Even though actual parallel processing is not achieved, and even though there is a certain amount of overhead involved in switching back and forth between processes, interleaved execution provides major benefits in processing efficiency and in program structuring.
- The problems stem from a basic characteristics of multi-programming systems: the relative speed of execution of processes cannot be predicted.
     - It depends on the activities of other processes.
     - The way in which the OS handles interrupts.
     - The scheduling policies of the OS.
- **Problem 1:** 
  - The sharing of global resources is fraught with peril.
  - For example, if two processes both make use of the same global variable and both perform reads and writes on that variable, then the order in which the various reads and writes are executed is critical.
- **Problem 2:** 
  - It is difficult for the OS to manage the allocation of resources optimally.
  - For example, process A may request use of, and be granted control of, a particular I/O channel and then be suspended before using that channel.
  - It may be undesirable for the OS simply to lock the channel and prevent its use by other processes.
- **Problem 3:** 
  - It becomes very difficult to locate a **programming error** because results are typically not **deterministic and reproducible**.

> In a **`multiple-processor system`**, it is possible not only to interleave the execution of multiple processes but also to `overlap them`.

#### Simple Example
![enter image description here](https://lh3.googleusercontent.com/nBDilvVgmH6EGpEkKp78gVz8ynEjKiLMafxgmTmuKo4Jk_IWIuyl-njyhCA_SCc0M1_tUTYopSah)\
&nbsp;
 - **getchar():** input is obtained from a keyboard one keystroke at a time.
 - **chin:** stores each input character.
 - **putchar(chout):** it is then transferred to variable chout and sent to the display.
> Now consider that we have a single-processor multiprogramming system supporting a single user.
> The user can jump from one application to another, and each application uses the same keyboard for input and the same screen for output.

- Because each application needs to use the procedure **echo**, it makes sense for it to be a `shared` procedure that is loaded into a portion of memory `global` to all applications.
- Thus, only a single copy of the **echo** procedure is used, saving space.
***
    Advantages

- The sharing of main memory among processes is useful to permit efficient and close interaction among processes.
***

    Problems

- However, such sharing can lead to problems:
   1. **Process P1:** invokes the echo procedure and is interrupted immediately after `getchar` returns its value and stores it in `chin`. At this point, the most recently entered character, x, is stored in the variable `chin`.
   2. **Process P2:** is activated and invokes the `echo` procedure, which `runs to conclusion`, inputting and then displaying a character, y, on the screen.
   3. **Process P3:** is resumed. By this time, the value x has been overwritten in `chin` and therefore lost. Instead, `chin` contains y, which is transferred to `chout` and displayed.\
&nbsp;
 - The essence of the problem is the shared global variable *`chin`*.
 - Multiple programs have access to this variable.
 - If one process updates the global variable and is then interrupted, another process may alter the variable before the first process can use its value.
***

    Solution

 > Suppose, however, that we permit only one process at a time to be in that procedure.
- **Process P1:** invokes the `echo` procedure and is `interrupted` immediately after the conclusion of the `input function`. At this point, the most recently entered character, x, is stored in the variable `chin`.
- **Process P2:** is activated and invokes the echo procedure. However, because P1 is still inside the `echo` procedure, although currently suspended, P2 is `blocked` from `entering` the procedure. 
  - Therefore, P2 is suspended awaiting the availability of the `echo` procedure.
- **Process P1:** at a later time, it is resumed and completes and completes execution of `echo`. The proper character, x, is displayed. 
- **Process P2:** when P1 exists `echo`, this removes the block on P2. When P2 is later `resumed`, the `echo` procedure is successfully `invoked`.\
&nbsp;
- The example shows that it is necessary to protect shared global variables (and other shared global resources) and that the only way to do that is to control the code that accesses the variable.
- If we impose the discipline that only one process at a time may enter `echo` and that once in `echo` the procedure must run to completion before it is available for another process, then the type of error just discussed will not occur.
***

    Problem in  Multi-processor Systems
 - Processes **P1** and **P2** are both executing, each on a separate processor. Both processes invoke the `echo` procedure.
 - The following events occur; events on the same line take place in parallel:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/6Pa4amekkJXB_jOcles-1IXXQuvUomhwoH_4zeaNd13Fczcc-78zi3Be0Uz_7dAu6BioHzgrLoEc)\
&nbsp;
 - The result is that:
     - The character input to **P1** is lost before being displayed.
    - The character input to **P2** is displayed by both P1 and P2.
***

    Solution in Multi-processor systems
-  Processes **P1** and **P2** are both executing, each on a separate processor. 
    - **P1** invokes the `echo` procedure.
- While **P1** is inside the `echo` procedure, **P2** invokes `echo`.
   - Because **P1** is still inside the `echo` procedure (whether **P1** is suspended or executing), **P2** is blocked from entering the procedure.
   - Therefore, **P2** is suspended awaiting the availability of the `echo` procedure.
- At a later time, process **P1** completes execution of `echo`, exits that procedure, and continues executing. 
  - Immediately upon the exit of **P1** from echo, **P2** is resumed and begins executing `echo`.
***
### Race Condition
> A race condition occurs when multiple processes or threads read and write data items so that the final result depends on the `order of execution` of instructions in the multiple processes.
- The **"loser"** of the race is the determines the **final value** of the shared global variable.
### Operating System Concerns
1. The OS must be able to keep track of the various processes. 
2. The OS must `allocate` and `deallocate` various resources for each active process.
    - At times, multiple processes want access to the same resource.
    - These processes include:
       - **Processor time:** This is the scheduling function.
       - **Memory:** Most operating systems use a virtual memory scheme.
       - **Files.**
       - **I/O devices.**
3. The system must protect the `data and physical resources` of each process against unintended interference by other processes.
   - This involves techniques that relate to the memory, files, and I/O devices.
4. The **`functioning`** of a process, and the **`output`** it produces, must be independent of the speed at which its execution is carried out relative to the speed of other concurrent processes.

### Process Interaction
- **Processes unaware of each other:** 
   - These are independent processes that are not intended to work together.
   - Although the processes are not working together, the OS needs to be concerned about **`competition`** for resources.
   - For example, two independent applications may both want to access the same `disk` or `file` or `printer`.
   - The OS must regulate these accesses.
- **Processes indirectly aware of each other:**
  - These are processes that are not necessarily aware of each other by their respective **`process IDs`** but that share access to some object, such as an **`I/O buffer`**.
  - Such processes exhibit **`cooperation`** in sharing the same object.
- **Processes directly aware of each other:**
  - These are processes that are able to communicate with each other by **`process ID`** and that are designed to work jointly on some activity.
  - Again, such processes exhibit **`cooperation`**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/QFoVJS85HAADsXXBR_73cyyazyOygauqKsyBY3c2gcUcoYr1ycgTwHxTqedpS1Yy2TBInZfVa2PQ)

###  1. Competition Among Processes For Resources
- In its pure form, two or more processes need to access a resource during the course of their execution.
- Each process is (1)`unaware` of the existence of other processes, and each is to (2) `be unaffected` by the execution of the other process.
- It follow from this that each process should leave the state of any resource that it uses unaffected.
- Examples of resources include:
   - **I/O devices**.
   - **Memory**.
   - **Processor time**.
   - **The clock**.\
&nbsp;
- If two processes both wish access to a single resource, then one process will be allocated that resource by the OS, and the other will have to wait.
- Therefore, the process that is `denied access` will be slowed down.
- In an extreme case, the blocked process may never get access to the resource and hence will never terminate successfully.
