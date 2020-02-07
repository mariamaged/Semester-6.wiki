# Chapter 2 - Processes and Threads
## 2.1 PROCESSES
> All modern computers often do several things at the same time.</br>
></br>
> Web server scenario:</br>
> 1. Requests come in from all over asking for web pages.</br>
> 2. When a request comes in, the server checks to see if the page needed is in the cache.</br>
> 3. If it is, it is sent back.</br>
> 4. If it is not, a disk request is started to fetch it.</br>
> 5. However, from the CPU's perspective, disk requests take forever.</br>
> 6. While waiting for a disk request to complete, many more requests may come in.</br>
> 7. If there are multiple disks present, some or all of the newer ones may be fired off to other disks long before the first request is satisified.</br>
> 8. Clearly some way is needed to model and control this concurrencty.

> User PC scenario:</br>
> 1. When the system is booted, many processes are secretly started.</br>
> &nbsp;&nbsp;&nbsp;1. A process may be started up to check for incoming email.</br>
> &nbsp;&nbsp;&nbsp;2. Another process may run on behalf of the Antivirus program to check periodically if any new virus definitions are available.</br>
> 4. Explicit user process may be running, printing files    and backing up the user's photos on a USB stick, all while the user is surfing the web.</br>
> 3. All this activity has to be managed, and a **multiprogramming system** supporting **multiple processes** comes in handy here.

- In a multiprogramming system, the CPU switches from process to process quickly, running `each` for **tens** or **hundreds** of **milliseconds**.
- While, strictly speaking, at any one instant the CPU is running only one process, in the course of 1 second it may work on several of them, giving the `illusion of parallelism`.
- Sometimes people speak of **pseudo-parallelism** in this context, to contrast it with the true hardware parallelism of **multiprocessor systems** (which have two or more CPUs sharing the same physical memory).

### 2.1.1 The Process Model
> A process is just an instance of an executing program, including the current values of the `program counter`, `registers`, and `variables`.</br>

> Conceptually, each process has its **OWN VIRTUAL CPU**.</br>

> In reality, of course, the real CPU switches back and forth from process to process.

![enter image description here](https://lh3.googleusercontent.com/YwqheAXkBH8_gEk_5ZFJBnD36FIL-tirw__RaZfObzqq_lU2nGjjIWf3gu3PYB1KqyzmPFtsbe4Q)
 - With the CPU switching back and forth among the processes, the rate at which a process performs it computation will **not be uniform** and probably **not even reproducible** if the same processes are run again.
 - Thus, processes must not be programmed with built-in assumptions about timing.

#### Program vs Process
 - A **process** is an activity of some kind.
   - It has a program, input, output, and a state.
   - A single processor may be shared among several processes, with some `scheduling algorithm` being accustomed to determine when to stop work on one process and service a different one.
 - A **program** is something that may be stored on disk, not doing anything. 
 - It is worth noting that --> if a program is running twice, it counts as two processes.

### 2.1.2 Process Creation
 - Four principal events cause processes to be created: 
1. **System initialization**.
2. **Execution of a process-creation system call by a running process**.
3. **A user request to create a new process**.
4. **Initiation of a new batch job**.
#### System Inialization
 - `Foreground processes:` processes that interact with users and perform work for them.
 - `Background processes:` processes that run in the background and are not associated with particular users, but instead have some specific function.
     - One background process may be designed to accept incoming email, sleeping most of the day but suddenly springing to life when email arrives.
     - Another background process may be designed to accept incoming requests for web pages hosted on that machine, waking up when a request arrives to service the request.
     - They are called **daemons**.
     - Large systems like UNIX commonly have dozens of them.
- In Unix --> the ***ps*** program can be used to list the running processes.
- In Windows --> the ***task manager*** can be used.

#### Execution of a process-creation system call by a running process
  - Creating new processes is particularly useful when the work to be done can easily be formulated in terms of several related, but otherwise independent interacting processes.
> For example, if a large amount of data is being fetched over a network for subsequent processing,</br>
> 1. It may be convenient to create one process to fetch the data and put them in a shared buffer.</br>
> 2. While a second process removes the data items and processes them.
 - In **interactive systems**, 
    - Users can start a program by typing a command.
    - Or double-clicking an icon.
 - Technically, in all these cases, a new process is created by having an existing process execute a process creation system call.
   - That process may be a **running user process**, **system process invoked from the keyboard or mouse**, or a **batch-manager process**.
- After the **fork**, the two processes have the same `environmental strings/variables`, `core/memory image`, and the same `open files/file descriptors`.
- In both UNIX and Windows systems, after a process is created, the parent and child have their own `distinct address spaces`. If either process changes a word in its address space, the change is not visible to the other process.
##### Unix
- Usually, the child process then executes **execve** or similar system call to change its memory image and run a new program.
- The reason for this two-step process is to allow the child to `manipulate its file descriptors` after the fork but before the execve in order to accomplish `redirection` of `standard input`, `standard output`, and `standard error`.
- Some UNIX `implementations` share the program text between the two since that cannot be modified.
- Alternatively, the child may share all of the parent's memory, but in that case the memory is shared **copy-on-write**, which means that whenever either of the two wants to modify part of the memory, that chunk of memory is explicitly copied first to make sure that the modification occurs in `private memory area`.
- It is, however, possible for a newly created process to share some of its creator's other resources, such as **open files**.
##### Windows 
 - In Windows, in contrast, a single Win32 function call, **CreateProcess**, handles both process creation and loading the correct program into the new process. 
 - This call has 10 parameters, which include:
    -  The program to be executed.
    - The command line parameters to feed that program.
    - Various security attributes.
    - Bits that control whether open files are inherited.
    - Priority information.
    - A specification of the window to be created for that process (if any).
    - A pointer to a structure in which information about the newly created process is returned to the caller.

### 2.1.3 Process Termination
1. Normal exit (voluntary).
2. Error exit (voluntary).
3. Fatal error (involuntary).
4. Killed by another process (involuntary).
#### Normal exit
 - Most processes terminate because they have done their work.
>When a compiler has compiled the program given to it, the compiler executes a system call to tell the operating system that it is finished.
- **Unix:** this call is called `exit`.
- **Windows:** this call is called `ExitProcess`.
#### Error Exit
> If a user types the command --> cc foo.c

to compile the program foo.c and no such file exists, the compiler simply announces this fact and exists.
 - Instead, they pop up a dialog box and ask the user to try again.
#### Fatal Error
- The reason for termination is an error caused by the process, often due to a **program bug**.
- Examples include: 
  - Executing an illegal machine instruction.
  - Referencing non-existent memory.
  - Dividing by zero.
 - In some systems (**UNIX**), a process can tell the operating system that it wishes to handle certain errors itself, in which case the process is **signaled (interrupted)** instead of terminated when one of the errors occurs.
#### Killed by Another Process
- A process may execute a system call telling the operating system to kill some other process.
- **Unix:** this system call is called `kill`.
- **Windows:** this system call is called `TerminateProcess`.
- In both cases, the killer must have the necessary `authorization` to do this.
- In some system, when a process terminates, wither voluntarily or otherwise, all processes it created are immediately killed as well.
    - Neither **Unix** or **Windows** work like this though.

### 2.1.4 Process Hierarchies
- In some systems, when a process creates another process, the `parent process` and `child process` continue to be `associated in certain ways`.
   - The child process can itself create more processes, forming a **process hierarchy**.

#### Unix
- A `process` and `all of its children` and `further descendants` together form a **process group**.
- When a user sends a signal from the keyboard, the signal is delivered to all members of the process group currently associated with the keyboard (`usually all active processes that were created in the current window`).
- Individually, each process can:
   - Catch the signal.
   - Ignore the signal.
   - Take the default action, which is to be killed the signal.\
 &nbsp;
 - A special process, called `init` is present in the boot image.
 - When it starts running, it `reads a file` telling how much `terminals` there are.
 - Then it forks off a new process per terminal.
 - These processes wait for someone to log in.
 - If a login is successful, the login process executes a shell to accept commands.
 - These commands may start up more processes, and so forth.
 - Thus, all processes in the whole system belong to a single tree, with *init* at the root.

#### Windows
- In contrast, Windows has no concept of process hierarchy. All processes are **equal**.
- The only hint of a process hierarchy is when a process is created, the parent is given a special token (called a **handle**) that it can use to **control the child**.
- However, it is free to pass this token to some other process, thus `invalidating the hierarchy`.
- Processes in Unix cannot disinherit their children.

### 2.1.5 Process States
- Although each process is an independent activity, with its own `program counter` and `internal state`, processes often need to interact with other processes.
- One process may generate some **output** that another process uses as **input**.
> cat chapter1 chapter2 chapter 3|grep treee
- The first process, running ***cat***, concatenates and outputs three files.
- The second process, running ***grep***, selects all lines containing the word grep.\
&nbsp;
- Depending on the relative speed of the two processes which depends on both:
   - The relative complexity of the programs.
   - How much CPU time each one has had.
 - It may happen that ***grep*** is ready to run, but there is no input waiting for it.
 - It must then get blocked until some input is available.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/PuretjVXjaTuXWDJnxdBJRhjZIy63gmILD2jdqNDBsWXc2aqZn40ZdXepXmAgey2msQNGcvKwFMd)
1. **Transition 1:** 
   - When the operating system discovers that a process `cannot continue right now`.
   - In some systems, the process can execute a `system call`, such as **pause**, to get into blocked state.
   - In other systems, including **UNIX**, when a process reads from a `pipe` or `special file (e.g., a terminal)` and there is `no input available`, the process is `automatically blocked`.
2. **Transition 2:**
   - Occurs when the scheduler decides that the running process has run long enough, and it is time to let another process have some CPU time.
3. **Transition 3:**
   - Occurs when all the other processes have had their fair share and it is time for the first process to get the CPU to run again.
4. **Transition 4:**
   - Occurs when the external event for which a process was waiting (such as the arrival of some input) happens.
   - If no other process is running at that time, transition 3 will be triggered and the process will start running.
   - Otherwise, it may have to wait in ***ready*** state for a little while until the CPU is available and its turn comes.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/E47sPSw9bTP1KehWGJe6nKgc6yNkvWSsNNsblKHP3tS7lcI9EEMhgR3-Hq86AAKgnOsEaDNHKNri)

### 2.1.6 Implementation of Processes
- To implement the process model, the operating system maintains a table, called the **process table**, with one entry per process (**process control blocks**).
- This entry contains important information about the process' state including its:
   - Program counter.
   - Stack pointer.
   - Memory allocation.
   - The status of its open files.
   - Its accounting and scheduling information.
   - Everything else about the process that that must be saved when the process is switched from ***running*** to ***ready*** or ***blocked*** state so that it can be restarted later as if ti had never been stopped.\
 &nbsp;
> It should be noted that precisely which fields the process table has is `highly system dependent`, but this figure gives a general idea of this kinds of information needed.

![enter image description here](https://lh3.googleusercontent.com/3SbYmdg70gHlmzgt-WuRA7NTNK348JB-Pm8nY9Dcu1W3DPgZRRHIFQzJ5--QEcb14st8xsmy4mZv)

#### Interrupt Handler/Service Procedures
- All interrupts start by saving the registers, often in the process table entry for the current process.
- Then the information pushed onto the stack by the interrupt is removed.
- The stack pointer is set to point to a temporary stack used by the process handler.
- These actions are performed by a small **assembly routine**, usually the same one for all the interrupts since the work of saving the registers is identical, no matter what the cause of the interrupt is.\
&nbsp;
 - When this routine is finished, it calls a **C procedure** to do the rest of the work for this specific interrupt type.\
&nbsp;
 - The scheduler is called to to see who to run next.
 - After that, control is passed back to the **`assembly language code`** to **`load up the registers and memory map`** for the now-current process and start it running.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/tib5ZwR3Vt8kwaxDI5quyKwV8SAlMOmrgWD1ktQQTg1aYASdrlPenMYC_t6PonbQTHE5suPZcIh0)
### 2.1.7 Modeling Multiprogramming
- When multiprogamming is used, the CPU utilization can be improved.
- Crudely put, if the average process computes only 20% of the time it is sitting in memory, then with five processes in memory at once the CPU should be busy all the time.
- This model is unrealistically optimistic, since it tacitly assumes that all five processes will never be waiting for the I/O at the same time.\
&nbsp;
- A better model is to look at the CPU usage from a **probabilistic viewpoint**.
- Suppose that a process spends a fraction ***p*** of its time waiting for the I/O to complete.
- With ***n*** processes in memory at once, the probability that all ***n*** are waiting for I/O (in which case the CPU will be idle) is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;p^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;p^n" title="\large p^n" /></a>.
- The CPU utilization is then given by the formula (**as a function of n which is called the degree of multiprogramming**):
   - CPU utilization = 1 - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;p^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;p^n" title="\large p^n" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/IwQlP3q-13Ncx5PXipSJeJ2GgJP_u4ZfRggK3hNHid8e3MNSWGClJdLodeawNLCBOJmS1pWXp_-3)\
&nbsp; 
 - For the sake of accuracy, it should be pointed out that the probabilistic model just described is only an `approximation`.
 - It implicitly assumes that **n** processes are **independent**, meaning it is quite acceptable for a system with five processes in memory to have three running and two waiting,
 - But with a single CPU, we cannot have three process running at once, so a process becoming ready while the CPU is busy will have to wait.

##### Using This Simple Model
- Assume that a program has 8 GB if memory.
- The operating system and its tables takes 2 GB.
- 3 programs each taking each 2 GB.
- With an average 80% I/O wait.
- We have CPU utilization of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;1&space;-&space;0.8^3&space;=&space;$&space;about&space;49&space;percent$" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;1&space;-&space;0.8^3&space;=&space;$&space;about&space;49&space;percent$" title="\large 1 - 0.8^3 = $ about 49 percent$" /></a>.
- Adding another 8 GB of memory allows the system to go from three-way multiprogramming to seven-way multiprogramming.
- Thus, raising the CPU utilization to 79%.
- In other words, the additional 8 GB will raise the throughput by 30 %.
- Adding yet another 8 GB would increase CPU utilization only from 79% to 91%.
- Thus, raising the CPU utilization by only another 12%.
- Using this mode, the computer's owner might decide that the first addition was a good investment, but that the second was not.