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
- In some systems, when a process creates another process, the parent process and child process continue to be `associated in certain ways`.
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