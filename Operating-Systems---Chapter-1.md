# Operating Systems - Introduction
> A modern computer consists of:</br>
> 1. One or more processors.</br>
> 2. Some main memory.</br>
> 3. Disks.</br>
> 4. A keyboard.</br>
> 5. A mouse. </br>
> 6. A display. </br>
> 7. Network interfaces.</br>
> 8. Various other input/output devices.

 - The program that users interact with, usually called the **shell** when it is `text-based` and the **Graphical User Interface (GUI)** when it uses `icons`, is actually *not part of the operating system*, although it uses the operating system to get its work done.\
 &nbsp;
 - Most computers have two modes of operation:
    1. **Kernel mode (supervisor mode).** 
    2. **User mode.**
 - The operating system, the most fundamental piece of software, runs in **kernel mode**.
    - In this mode it has `complete access to all hardware` and `can execute any instruction` the machine is capable of executing.
 - The rest of software runs in **user mode**.
    -  In which only a `subset of the machine instructions` is `available`.
    -  In particular, those instructions that **affect control** of the machine or **do input/output** are forbidden to user mode.
    - The user interface program, shell, or GUI, is the lowest level of user-mode software, and allow the user to start other programs, such as Web browser, email reader, or music player.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/XCyluIwvTUUCJfoy5qwtQOcqD9VmX6npIJVFMGyuk57adEe-WCevfGRiiAFgTj1HveL8FNRWLUXp)\
&nbsp;
#### Distinctions
 - An important distinction between the operating system and normal (user-made) software is that if a user does not like a particular email reader, he is free to get a different one or writes his own; he is not free to write his own **clock interrupt handler**, which is part of the operating system and is `protected` by `hardware` against attempts by users to `modify` it.
 - This distinct mode, however, is sometimes blurred in:
    - Embedded systems (which may not have kernel mode).
    - Interpreted systems (such as Java-based systems that use interpretation, not hardware, to separate the components).
    - Also, in many systems there are programs that run is user mode but help the operating system or perform `privileged functions`.
       - For example, there is often a program that allows users to change their passwords
     - Pieces of what is traditionally considered to be the operating system (such as the file system) runs in user space.

#### Size
 - Operating systems are huge, complex, and long lived.
 - The source code of the heart of an operating system like **Linux** or **Windows** is on the order of `5 million lines` of code or mode.
 - When essential shared libraries are included, Windows is well `over 70 million lines of code`.
    - This excludes basic application software (like Windows Explorer, Windows Media Player, and so on).

### 1.1 WHAT IS AN OPERATING SYSTEM?
 - Operating systems perform two essentially unrelated functions:
    1. Providing application programmers and application programs a `clean abstract of resources` instead of the messy hardware ones.
    2. Managing these hardware resources.
#### 1.1.1 The Operating System as an Extended Machine
 - The **architecture** (`instruction set, memory organization, I/O, and bus structures`) of most computers at the machine-language level is primitive and awkward to program, especially for input and output.\
&nbsp;
 - The modern **SATA (Serial ATA)** hard disks used on most computers.
   - A book (Anderson, 2007) describing an early version of the `interface to the disk` - what a programmer would have to know to use the disk - `ran over 450 pages`.
   - Since then, the interface has been revised multiple times and is more complicated than it was in 2007.
   - **Disk Driver:** a piece of software that deals with the hardware and provides an interface to read and write disk blocks, without getting into the details. 
   - Operating systems contain many drivers for controlling I/O devices.
   - All operating systems provide yet another level of abstraction for using disks: **files**.
   - Using this abstraction, programs can create, read, and write files, without having to deal with the messy details of the how the hardware actually works.\
&nbsp;
> The job of the operating system is to `create` **good abstractions** and then `implement` and `manage` the abstract objects thus created.

![enter image description here](https://lh3.googleusercontent.com/Ugm3vUolUodRXaKjW-GB7KORfT8hp9A9s90IrnHclib7OqiNOSJwFDLwnVms1uLEdT2eCLB-pJLm)\
&nbsp;
 - End users deal with the abstractions provided by the user interface.
    - Both `Windows Desktop` and `line-oriented command prompt` are programs running on the Windows operating system and use the abstractions Windows provides, but they offer very different user interfaces.
    - Similarly, a Linux user running `Gnome or KDE` sees a very different interface than a Linux user working directly on top of the `underlying X Window System`, but the underlying operating system abstractions are the **same in both cases**.

### 1.2 The Operating System as a Resource Manager
 - The concept of operating systems as primarily providing abstractions to application programmers is a **top-down approach**.
 - An alternative, **bottom-up**, view the job of the operating system is to provide for an `orderly and controlled allocation` of the processors, memories, and I/O devices among the `various programs wanting them`.
 - In short, this view of the operating system holds that its primary task is:
    -  To keep track of which programs are using which resource.
    - To grant resource requests.
    - To account for usage.
    - To mediate conflicting requests from different programs and users.
 - Resource management includes **multiplexing** (sharing) resources in two different ways: in `time` and in `space`.
    - The disk is `space-multiplexed`.
    - Allocating disk space and keeping track of who is using which disk blocks is a typical operating system task.  \
&nbsp;
> Modern operating systems allow multiple programs to be in memory and run at the same time.

 - Imagine what would happen if three programs running on some computer all tried to print their output simultaneously on the same printer.
 - The first lines of printout might be from program 1, the next few from program 2, then some from program 3, and so forth. The result would be `utter chaos`.
 - The operating system can bring order to the potential chaos by **buffering all the output** destined for the printer on the **disk**.

### 1.2 HISTORY OF OPERATING SYSTEMS
 - The first true digital computer was designed by the `English mathematician` **Charles Babbage** (1792-1871).
   -  He never got his "analytical engine" to work properly because it was purely mechanical, and the technology of his day could not produce the required wheels, gears, and cogs to the high precision he needed.
   - He hired the woman `Ada Lovelace` as the world's first programmer.
#### 1.2.1 The First Generation (1945-55): Vacuum Tubes
 - Some were `binary`, some used `vacuum tubes`, some were `programmable`, but all were very primitive and took seconds to perform even the simplest calculation.
  - Programming languages were unknown (even assembly language was unknown).
  - Operating systems were unheard of.
  - Virtually all the problems were simple straightforward, mathematical and numerical calculations, such as grinding out tables of sines, cosines and logarithms.

|  Description | Who  | Where  |
|---|---|---|
|  First functional digital computer  - used 300 vacuum tubes|  Professor John Atanasoff and his graduate student Clifford Berry | Iowa State University  |
| Z3 computer out of electromechanical relays  | Konrad Zuse  |   Berlin|
| Colossus  | Group of scientists (including Alan Turing)  |  Bletchley Park, England |
| Mark I  | Howard Aiken  | Harvard  |
| ENIAC  | William Mauchley and his graduate student J.Presper Eckert |  University of Pennsylvania |

#### 1.2.2 The Second Generation (1955-65): Transistors and Batch Systems
 - The introduction of the transistor in the mid-1950s changed the picture radically. 
 - Computers became `reliable enough` that they could be manufactured and sold to paying customers with the expectation that they would continue to function long enough to get some useful work done.
 - For the first time, there was a clear separation between **designers**, **builders**, **operators**, **programmers**, and **maintenance personnel**.\
&nbsp;
  - These machines, now called **mainframes**, were locked away in large, specially air-conditioned computer rooms, with staffs of professional operators to run them.
  - Only large corporations or major agencies or universities could afford the multi-million dollar price tag. 
  - To run a **job**, a programmer would first write the program on paper (in **FORTRAN** or **assembler**), then punch it on cards.
    -  He would then bring the card down to the input room and hand it to one of the operators and go drink coffee until the output was ready.
    - If the FORTRAN compiler was needed, the operator would have to get it from a file cabinet and read it in.\
 &nbsp;
> Given the high cost of the equipment, it is not surprising that people quickly looked for ways to reduce the wasted time.
##### Batch System
 - The idea was behind it was to collect a **tray full of jobs** in the input room and then read them onto a **magnetic tape** using a small (relatively) inexpensive computer, such as **IBM 1401**, which was quite good at:
   - Reading cards.
   - Copying tapes.
   - Printing output.
   - Not good at numerical calculations.
 - Other, more expensive machines, such as the **IBM 7094**, were used for the real computing.
 - The magnetic tape was mounted on a **tape drive**.
 - The operator then loaded a special program which read the first job from the tape and ran it.
 - The output was written into a second tape, instead of being printed.
 - After each job finished, the operating system automatically read the next job from the tape and began running it.
 - When the whole batch was done, the operator removed the input tapes, replaced the input tape with the next batch, and brought the output tape to a 1401 for printing **off line**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/f60v1o-JV616I3_7HW0DmM_S3KFXCscHaMYBI2eczHHLmnsMUfjRPBRMfmGHCqoDEUqFA3jtsaMH)