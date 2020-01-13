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
   - A single processor may be shared among several processes, with some scheduling algorithm being accustomed to determine when to stop work on one process and service a different one.
 - A **program** is something that may be stored on disk, not doing anything. 
 - It is worth noting that --> if a program is running twice, it counts as two processes.