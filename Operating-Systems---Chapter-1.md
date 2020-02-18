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

> The program that users interact with, usually called the **shell** when it is `text-based` and the **Graphical User Interface (GUI)** when it uses `icons`, is actually *not part of the operating system*, although it uses the operating system to get its work done.
#### Modes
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

## 1.1 WHAT IS AN OPERATING SYSTEM?
 - Operating systems are **programs** that perform **two** essentially unrelated functions:
    1. Providing application programmers and application programs a `clean abstract of resources` instead of the messy hardware ones.
   2. Managing these hardware resources.
       - A computer system has many resources that maybe required to solve a problem:
           - **CPU time**.
           - **Memory space**.
          - **File-storage space**.
         - **I/O devices**.
      - The operating system acts as a manager for these resources.
      - Facing numerous and possibly conflicting requests for resources, the operating system must decide how to allocate them to **specific programs** and **specific users** so that it can operate the computer system **efficiently** and **fairly**.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/eIShMjRfeb6DVb3x89hTKGeWISsiBXexz8lqWQ6ng-mFCO75h6UmHdM6hX-HykPhZBjFQAXGM1Tb)

#### Size
 - Operating systems are `huge`, `complex`, and `long-lived`, and thus must be created `piece by piece`.
 - Each of these pieces should be a `well-delineated portion` of the system, with carefully defined `inputs`, `outputs`, and `functions`.\
&nbsp;
 - The source code of the heart of an operating system like **Linux** or **Windows** is on the order of `5 million lines` of code or mode.
 - When `essential shared libraries` are included, Windows is well `over 70 million lines of code`.
    - This `excludes basic application` software (like Windows Explorer, Windows Media Player, and so on).
#### User View
  - **Mainframe operating systems:** are designed primarily to `optimize utilization of hardware`.
  - **Personal Computer (PC) operating systems:** support complex games, business applications, and everything in between.
  - **Mobile computer operating systems:** provide an environment in which a user can easily interface with the computer to execute programs.
> Thus, some operating systems are designed to be **convenient**, others to be **efficient**, and others to be **some combination** of the two.
 - **User in front of a PC (monitor, keyboard, mouse, and a system unit) -->**
    - Such a system is designed for one user to monopolize its resources.
    - Then goal is maximize the work (or play) that the user is performing.
    - In this case, the operating system is designed mostly for **use of use**, with some attention paid to **performance** and none paid to **resource utilization** - how various hardware and software resources are shared.
 - **User in front of a terminal connected to a mainframe or minicomputer -->** 
   - Other users are accessing the same computer through other terminals.
   - These users share resources and may exchange information.
   - The operating system in such cases are designed to maximize **resource utilization** - to assure that all available CPU time, memory, and I/O are used efficiently and that no individual user takes more than his fair share use.
 - **User in front of a workstation connected to networks of other workstations and servers -->**
    - These users have `dedicated resources at their disposal`, but they share resources such as `networking` and `servers`, including `file`, `compute` and `print` servers.
    - Therefore, their operating systems is designed to compromise between **individual usability** and **resource utilization**.

### 1.1.1 The Operating System as an Extended Machine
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

### 1.1.2 The Operating System as a Resource Manager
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

## 1.2 HISTORY OF OPERATING SYSTEMS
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
 - When the whole batch was done, the operator removed the input/output tapes, replaced the input tape with the next batch, and brought the output tape to a 1401 for printing **off line**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/f60v1o-JV616I3_7HW0DmM_S3KFXCscHaMYBI2eczHHLmnsMUfjRPBRMfmGHCqoDEUqFA3jtsaMH)

##### Structure of Job
![enter image description here](https://lh3.googleusercontent.com/kv4ViTucINy8FlmEXw8yjp5FkUi8rnEYhGLXmuTD4T8n8hP4DGfr25rlGylXDZC_SHaBQo8Zlhke)
 - It started with a $JOB card, specifying:
    - The maximum run time in minutes.
    - The account number to be charged.
    - The programmer's name.
 - Then came a $FORTRAN card, telling the operating system to lead the FORTRAN compiler from the `system tape`.
 - It was directly followed by the program to be compiled.
 - Then a $LOAD card, directing the operating system to load the object program just compiled.
 - Next came the $RUN card, telling the operating system to run the program with the data following it.
 - Finally, the $END card marked the end of the job.
> These primitive control cards were the **forerunners** of modern shells and command-line interface.

 - Large second-generation computers were used mostly for **scientific** and **engineering** calculations, such as `solving partial differential equations` that often occur in physics and engineering.
 - Typical operating systems were **FMS (FORTRAN Moniter System)**, IBM's operating system for the 7094.

### 1.2.3 The Third Generation (1965-1980): IC and Multiprogramming
 - By the early 1960s, most computer manufacturers has two distinct, incompatible product lines.
   - On the one hand, there were the `word-oriented`, large-scale scientific computers, such as the 7094, which were used for industrial-strength numerical calculations in science and engineering.
   - On the other hand, there were the `character-oriented`, commercial computers, such as the 1401, which were widely used for tape sorting and printing by banks and insurance companies.

#### System/360
 - The machines differed only in `price and performance` (maximum memory, processor speed, number of I/O devices permitted, and so forth).
 - Since they all had the same architecture and instruction set, programs written for one machine could run on all others.
 - In subsequent years, IBM came with **backward compatible successors** to the 360 line, using modern technology, known as the 370, 4300, 3080, and 3090.
 - The **zSeries** is the most recent descendant of this line, although it has diverged considerably from the original.\
&nbsp;
> The IBM 360 was the first major computer line to use (small-scale) **ICs (Integrated Circuits)**, thus providing a **major price/performance advantage** over the second-generation machines, which were built up from individual transistors.
 - Nowadays, they are often used for:
    -  Managing huge databases (e.g., for airline reservation systems).
    - Servers for World Wide Web sites that must process thousands of requests per second.\
 &nbsp;
  - **`The greatest strength`** of the "single family" idea was simultaneously its **`greatest weakness`**.
     - The original intention was that all software, including the operating system, **OS/360**, had to work on all models.
     - It had to run on :
       - Small systems, which often replaced 1401s for copying cards to tape.
       - Very large systems, which often replaced 7094s for doing `weather forecasting` and other heavy computing.
    - The result was an enormous and extraordinarily complex operating system, probably two to three orders of magnitude larger than FMS.
       - It consisted of `millions of lines` of `assembly language` written by `thousands of programmers`, and contained `thousands upon thousands` of **bugs**, which necessitated a continuous stream of new releases in an attempt to correct them.
       - They also popularized several key techniques absent in second-generation operating systems: probably the most important of these was **multiprogramming**.

#### Multiprogramming
##### Problem
 - On the 7094, when the current job paused to wait for a tape or other I/O operation to complete, the CPU simply sat idle until the I/O finished.
   - With heavily CPU-bound scientific calculations, I/O is infrequent, so this wasted time is `not significant`.
   - With commercial data processing, the I/O wait time can often be 80 or 90% of the total time, so something had to be done to avoid having the (**expensive**) CPU idle so much. 

##### Solution
> The solution that evolved was to **partition memory into several pieces**, with a different job in each partition.
 - While one job was waiting for I/O to complete, another job was could be using the CPU.
 - If enough jobs could be held in main memory at once, the CPU could be kept busy nearly 100% of the time.
 - Having multiple jobs safely in memory at once requires special hardware to protect each job against **snooping** and **mischief** by the other ones, but the 360 and other third-generation systems were equipped with this hardware.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/yS-r6tMWAloCwyCf9XkkQtmuOm-GibgwaQUuieYejgoOi05AfWxFnlnvcvi_PbiruXu3IbmHNXDS)

#### Spooling (Simultaneous Peripheral Operation On Line)
 - Another major feature present in third-generation operating systems was the ability to:
    - Read jobs from cards into disks as soon as they were brought to the computer room.
    - Then, whenever a running job finished, the operating system could load a new job from the disk into the now empty-partition and run it. 
    - It was also used for output.
    - With spooling, the 1401s were **`no longer needed`**, and much carrying of tapes disappeared.

#### Timesharing
> The desire for quick response time paved the way for **timesharing**.
 - **Timesharing:** sharing of a computer resource among many users at the same time by means of `multiprogramming` and `multi-tasking` in which each user has a user terminal.\
&nbsp;
 - The first general-purpose timesharing system, **CTSS (Compatible Time Sharing System)**, was developed at M.I.T. on a specially modified 7094.
 - After the success of the CTSS system, M.I.T., Bell labs, and General Electric (at that time a major computer manufacturer) decided to embark on the development of a **"computer utility"**, that is, a machine that would support some hundreds of simultaneous timesharing users.
   -  Their model was the electricity system - when you need electric power, you just stack a plug in the wall, and within reason, as much power as you need will be there.

#### Multics (MULtiplxed Information and Computing Service)
- It was designed to support hundreds of users on a machine only slightly more powerful than an `Intel 386-based PC`, although it has `more I/O capacity`.
- They were written in **PL/I** programming language.
  - The Pl/I compiler was years late and barely worked at when it arrived.
#### Cloud Computing
 - By the end of the 20th century, the concept of computer utility had fizzled out, but may well come back in the form of **cloud computing**, in which relatively small computers (including smartphones, tablets, and the like) are connected to servers in vast and distant data centers where all the computing is done, with the local computer just handling the user interface. 
#### Multics Influence
 - Despite its lack of commercial success, MULTICS had a huge influence on subsequent operating systems (especially `UNIX` and its derivatives, `FreeBSD`, `Linux`, `iOS`, and `Android`).\
&nbsp;
 - Another major development during the third generation was the phenomenal growth of `minicomputers`, starting with `DEC PDP-1` in `1961`.
   -  It had only 4K of 18-bit words, but at `$120,000` per machine (less than 5% of the price of a 7094). 
   - For certain kinds of nonnumerical work, it was almost as fast as the 7094 and gave birth to a whole new industry.

#### Development of Unix
 - One of the computer scientists at Bell Labs who had worked on the MULTICS project, `Ken Thompson`, subsequently found a small `PDP-7` minicomputer that no one was using and set out to write a stripped-down, one-user version of MULTICS.
 - This work later developed into the **UNIX** operating system, which became popular:
   - In the academic world.
   - With agencies.
   - With many companies.
 - Because he source code was **widely available**, various organizations developed their own (`incompatible`) versions.
   -  **System V** from AT & T.
   - **BSD (Berkley Software Distribution)** from the University of California at Berkley.
   - These had minor variants as well.
  - To make it possible to write programs that could run on any UNIX system:
     - IEEE developed a standard for UNIX, called **POSIX**, that most versions of UNIX now support.
      - POSIX defines a `minimal system-call interface` that conformant UNIX systems must support.
      - In fact, some other operating systems now also support the POSIX interface.
 - In 1987, the author released a small clone of UNIX, called **MINIX**, for educational purposes.
   -  Since that time, the original version has evolved into MINIX 3, which is `highly modular` and focused on very `high reliability`.
   - It has the ability to detect and replace faulty or even crashed modules (such as I/O device drivers) on the fly without a reboot and without disturbing running programs.
 - The desire for a free production (as opposed to educational) version of MINIX led a Finnish student, Linus Torvalds, to write **Linux**. 
    - The system was directly inspired by and developed on MINIX and originally supported various MINIX features (e.g., the file system).

### 1.2.4 The Fourth Generation (1980-Present): Personal Computers
 - With the development of **LSI (Large Scale Integration)** circuits:
   - Chips containing thousands of transistors on a square centimeter of silicon  - the age of personal computers dawned. 
  - In terms of `architecture`, **personal computers** (initially called **microcomputers**) were not all that different from **minicomputers** of the **PDP-11 class**, but in terms of price they certainly were different.
  - Where the minicomputer made it possible for a department in a company or university to have its own computer, the `microprocessor chip` made it possible for a single individual to have his or her own personal computer.\
 &nbsp;
  - In `1974`, when `Intel` came out with the `8080`, the first general-purpose `8-bit CPU`, it wanted an operating system for the 8080, in part to be able to be to test it.
  - Intel asked one of its consultants, Gary Kildall, to write one.
  - Kildall and a friend first built a `controller` for the `newly released Shugart Associates 8-inch floppy disk` and hooked the floppy disk up to the 8080, thus producing the first microcomputer with a disk.
  - Kildall then built a disk-based operating system called **CP/M (Control Program for Microcomputers)** for it.\
&nbsp;
 - Bill Gates bought **DOS (Disk Operating System)** from `Seattle Computer Products`.
 - Gates then offered a `DOS/BASIC` package, which IBM accepted.
 - The revised system was renamed **MS-DOS (Microsoft Disk Operating System** and quickly came to dominate the IBM PC market.\
 &nbsp;
 - By the time the successor to the IBM PC, the `IBM PC/AT`, came out in `1983` with the `Intel 80286` CPU, MS-DOS was firmly entrenched.
 - MS-DOS was later widely used on the 80386 and 80486.
 - Although the initial version of MS-DOS was fairly primitive, subsequent versions included more advanced features, including many taken from UNIX.

##### GUI Development
 - CP/M, MS-DOS, and other operating systems for early microcomputers were all based on **users typing in commands from the computer**.
 - That eventually changed due to a research done by **Doug Engelbart** at **Standford Research Institute** in the 1960s.
   - Engelbert invented the Graphical User Interface, complete with windows, icons, menus, and mouse.
   - These ideas were adopted by researchers at Xerox PARC and incorporated into machines they built.
 - The **Apple Macintosh** was a huge success, not only because it was much `cheaper` than the Lisa, but also because it was `user-friendly`.
 - In 1999, Apple adopted a kernel derived from Carnegie Mellon University's Mach microkernel which was originally developed to replace the kernel of BSD UNIX.
 - Thus, **MAC OS X** is a UNIX-based operating system, albeit with a very distinctive user interface.

##### Windows Development
 - Microsoft produced a GUI-based system called Windows, which originally ran on top of MS-DOS (it was more like a `shell` than a true operating system).
 - For about 10 years, from 1985 to 1995, Windows was just a graphical environment on top of MS DOS).\
&nbsp;
 - However, starting in 1995 a freestanding version, **Windows 95**, was released that incorporated many operating system features into it, using the underlying MS-DOS system only for `booting` and `running old MS-DOS programs`.
 - In 1998, a slightly modified version of this system, called **Windows 98** was released.
 - Nevertheless, both Windows 95 and Windows 98 still contained a large amount of 16-bit Intel assembly language.\
&nbsp;
 - Another Microsoft operating system, **Windows NT (Windows new Technology)**, which was compatible with Windows 95 at a certain level, but a complete rewrite from scratch internally.
   - It was a full 32-bit system.
   - Only with Windows NT 4.0 did it finally catch on a big way, especially on corporate networks.
   - Version 5 of Windows NT was renamed Windows 2000 in early 1999.
   - It was meant to be the successor to both Windows 98 and Windows NT 4.0.\
&nbsp;
 - Microsoft came with another version of Windows 98 called **Windows Me (Millennium Edition)** .
 - In 2001, a slightly upgraded version of Windows 2000, called **Windows XP** was released.\
&nbsp;
 - After Windows 2000, Microsoft broke up the Windows family into a `client` and `server` line.
   - The client line was based on XP and its successors.
   - The server line included Windows Server 2003 and Windows 2008.
   - A third line for the embedded world appeared a bit later.
 - All these version of Windows forked off their variations in the form of **service packs**.\
&nbsp;
##### Windows Vista
 - In `January 2007`, Microsoft finally released the successor to Windows XP, called **VISTA**.
    - It came with:
      - A new graphical interface.
      - Improved security.
      - Many new or upgraded user programs.
    - It received criticism and a bad press, mostly due to:
      - The high system requirements.
      - Restrictive licensing terms.
      - Support for **Digital Rights Management**.\
&nbsp;
##### Windows 7
 - With the arrival of Windows 7, a new and much `less resource hungry` version of the operating system, many people decided to skip Vista altogether.
 - It was relatively small and quite stable.
 - In `less than three weeks`, Windows 7 had obtained more market share than Vista in `seven months`.
##### Windows 8
 - In `2012`, Microsoft launched its successor, Windows 8, an operating system with a completely `new look and feel`, geared for `touch screens`.
 - So far, however, the market penetration is slow compared to Windows 7.\
&nbsp;
##### UNIX
  - UNIX is strongest on network and enterprise servers but is also present on desktop computers, notebooks, tablets, and smartphones.
  - On x86-based computers, Linux is becoming a popular alternative to Windows for students and increasingly many corporate workers.
    - We will use **x86** to refer to all `modern processors` based on the family of instruction set architectures that started with the 8086 in the 1970s.
    - There are many such processors, manufactured by companies like `AMD` and `Intel`, and under the hood they often differ considerably: processors may be `32 bits` or `64 bits` with few or many cores and pipelines that may be deep or shallow, and so on.

## 1.3 COMPUTER HARDWARE REVIEW

![enter image description here](https://lh3.googleusercontent.com/fDT2_E6-t3Wmhh1iL5ZMXw-KANpYIlSEMUBRHATGC6uCvETOjCx6e9ajSnGPnl8HZ60T5qA1rdMS)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/oXndtOAgEW0wi02afxO_GqXR4e9gsQy2kkkMCWRJekOAHG2aJEFqEE3mvEfKLYUbSQGcO-2L3aGq)
 - The `CPU`, `memory`, `I/O devices` are all connected by a **system bus** and communicate with each another over it.
 - Modern personal computers have a more complicated structure, involving **`multiple buses`**.\
&nbsp;
 - The CPU and the device controllers can execute in `parallel`, competing for `memory cycles`.
 - To ensure orderly access to the shared memory, a `memory controller synchronizes` access to the memory.

### 1.3.1 Processors
> The "brain" of the computer is the CPU.

 - It fetches instructions from memory and executes them.
 - The basic cycle of the CPU is to:
    - Fetch the first instruction from memory.
    -  Decode it to determine its type and operands.
    - Execute it.
    - Fetch, decode, and execute subsequent instructions.
 - In this way, programs are carried out.\
  &nbsp;
- Each CPU has a specific set of instruction that it can execute.
- Thus an `x86` processor cannot execute `ARM` programs and an `ARM` processor cannot execute `x86` programs.\
&nbsp;
 - Because accessing memory to get an `instruction` or `data word` takes much longer than executing an instruction, all CPUs contain some registers inside to hold `key variables` and `temporary results`. 
 - Thus the instruction set generally contains instructions to:
   - Load a word from memory into a register.
   - Store a word from a register into memory.\
&nbsp;
 - In addition to the general registers used to hold variables and temporary results, most computers have `several special registers` that are `visible to the programmer`.
   1. One of these is the **program counter**, which contains the `memory address` of the next instruction to be fetched.
      - After that instruction has been fetched, the program counter is updated to point to to its successor.
   2. Another register is the **stack pointer**, which points to the top of the current stack in memory.
      - The stack contains one frame for each procedure that `has been entered but not existed`.
      - A procedure's stack frame holds those `(1) input parameters`, `(2) local variables`, and `(3) temporary variables that are not kept in registers`, `(4) The return address`.
     3. Yet another register is the **PSW (Program Status Word)**.
        - This register contains the condition code bits, which are set by `comparison instructions`, the `CPU priority`, the `mode` (user or kernel), and `various other control bits`.
        - The PSW plays an important role in **system calls** and **I/O**.

#### Performance and Different Design
 - To improve performance, CPU designers have long abandoned the simple model of fetching, decoding, and executing one instruction `at a time`.
 - Many modern CPUs have facilities for executing more than one instruction at the same time.
 - For example, a CPU may might have separate fetch, decode, and execute units, so that while executing instruction **n**, it could also be decoding instruction **n+1** and fetching instruction **n+2**.
 - Such an organization is called a **pipeline**.
 - In most pipeline designs, once an instruction has been fetched into the pipeline, it `must be executed`, even if the `preceding instruction` was a `conditional branch` that was taken.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/klN-9Hf9N84itax_itnHG7BzSpBkmV-vji7Rkp5z_KPaoD-hOW2CrbOnwqOG8l6DT5L8gOpOyJWl)\
&nbsp;
 - Even more advanced than a pipeline design is a **superscalar** CPU.
 - In this design, multiple execution units are present, for example,
    - One for `integer arithmetic`.
    - One for `floating-point arithmetic`.
    - One for `Boolean operations`.
 - Two or more instructions are fetched at once, decoded, and dumped into a holding buffer until they can be executed.
 - As soon as an execution unit becomes available, it looks in the **holding buffer** to see if there is an instruction that it can handle, and if so, it removes the instruction from the buffer and executes it.
 - An application of this design is that program instructions are often executed `out of order`.
 - For the most part, it is up to the hardware to make sure that the result produced is the same one a **sequential** implementation would have produced.

#### Modes
> Most CPUs, except very simple ones used in embedded systems, have two modes, kernel and user mode.</br>
> Usually, a bit in PSW controls the mode.
 - Kernel mode -->
    - The CPU can execute every instruction in its instruction set.
    - Use every feature of its hardware.
 - User mode -->
   - Permits only a subset of  the instructions to be executed.
   - Permits only a subset of the features to be accessed.
   - Generally, all instructions involving I/O and memory protection are disallowed.
   - Setting the PSW mode bit to enter kernel mode is also forbidden, of course.
 - To obtain services from the operating system, a user program must make a **system call**, which traps into the kernal and invokes the operating system.
 - The **TRAP** instruction switches from user mode to kernel mode and starts the operating system.
 - When the work has been completed, control is returned to the user program at the instruction following the system call.\
&nbsp;
 - It is worth noting that computers have traps other than the instruction for executing a system call.
 - Most of the traps are caused by the `hardware` to `warn` of an `exceptional situation` such as an `attempt to divide by 0` or a `floating point underflow`.
 - In all cases, the operating system gets control and must decide what to do.
    - Sometimes the program must be `terminated` with an `error`.
    - Other times the error can be `ignored` (an `underflowed number` can be set to `0`).

#### Multithreaded and Multicore chips
 - Moore's law states that the number of transistors on a chip **doubles** every **18 months**.
 - This is an observation by `Intel cofounder Gordan Moore` of how fast process engineers at the semiconductor companies are able to shrink their transistors.
 - Moore's law has held for over **three decades** now and is expected to hold for **at least one more**.
 - After that, the number of atoms per transistor will become too small and quantum mechanics will start to play a big role, preventing a further shrinkage of transistor sizes.\
&nbsp;
> The abundance of transistors is leading to a problem: what to do with all of them?
 - We saw one approach above: superscalar architectures, with multiple functional units.\
 &nbsp;
 - The next obvious step is to replicate not only the functional units, but also some of the `control units`.
   - The Intel Pentium 4 introduced this property, called **multithreading** or **hyperthreading**, to the **x86 processor**, and several other CPU chips also have it- including:
     - The SPARC.
     - The Power5.
     - The Intel Xeon.
     - The Intel Core family.\
 &nbsp;
  - Beyond multithreading, many CPU chips now have four, eight, or more complete processors or **cores** on them.
  - Some CPU chips already, like **Intel Xeon Phi** and the **Tilera TilePro** already sport more than 60 cores on a single chip.
  - Making use of such a multicore chip will definitely require a `microprocessor operating system`.\
&nbsp;
 - Incidentally, in terms of sheer numbers, nothing beats a modern **GPU (Graphics Processing Unit)**.
 - A GPU is a CPU chip with, literally, thousands of tiny cores.
 - **Advantages:**
   - They are very good for many `small computations` done in `parallel`, like rendering polygons in graphics applications.
   - While GPUs can be useful for operating systems (encryption or processing of network traffic), it is not likely that much of the operating system itself will run on the the GPUs.
 - **Disadvantages:**
   - They are not so good at `serial tasks`.
   - They are also hard to program.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/O9r8R5PrH2PKpuIiwtlUD4AIrrpqrZl2Qtc08hIL1xz-DzZcgou3PvnsKlxogWbjKZpm7x3k4-2t)

### 1.3.2 Memory
 - Ideally, a memory should be `extremely fast` (faster than executing an instruction so that the CPU is not held up by the memory), `abundantly large`, and `dirt cheap`.
 - No current technology satisfies all of these goals, so a different approach is taken.
   - The memory system is constructed as a **hierarchy of layers**.
   - The top layers have higher speed, smaller capacity, and greater cost per bit then the lower ones, often by factors of a billion or more.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/wo_i3wx1e1kYwI3DCzm1JKhULo9f1Zkb--IB4yolBt1iBwPPhR55vlmwE2iMwIjKLWsePt9h8lsZ)

#### Top Layer
   - The top layer consists of registers internal to the CPU.
   - They are made of the same material as the CPU and are thus just as fast as the CPU.
   - Consequently, there is not delay in accessing them.\
&nbsp;
   - The storage capacity available to them is typically 32x32 bits on a 32-bit CPU and 64x64 bits on a 64 bits CPU. 
   - Less than 1 KB in both cases.
   - Programs must manage the registers (i.e., decide what to keep in them) themselves, in software.
#### Second Layer
> Next comes the cache memory, which is mostly controlled by the hardware.
 - Main Memory is divided into **cache lines**, typically `64 bytes`, with address 0 to 63 in cache line 0, 64 to 127 in cache line 1, and so on.
 - The most heavily used cache line are kept in a `high-speed cache` located **inside or very close to the CPU**.\
&nbsp;
 - When the program needs to read a memory word, the cache hardware checks to see if the line needed is in the cache.
 - If it is, called a **cache hit**, the request is satisfied from the cache and no memory request is sent over the bus to the main memory.
 - Cache hits normally take about two clock cycles.
 - Cache misses have to got to memory, with substantial time penalty.
##### Other Cache Uses
 - Most operating systems keep (pieces of) heavily used files in main memory to avoid having to fetch them from the disk repeatedly.
 - Similarly, the results of converting long path names like\
/home/ast/projects/minix3/src/kernel/clock.c\
into the disk address where the file is located can be cached to avoid repeated lookups.
 - Finally, when the address of a Web page (URL) is converted to a network address (IP address), the result can be cached for future use.\
&nbsp;
 - In any caching system, several question come up fairly soon, including:
    1. When to put a new item into the cache.
    2. Which cache line to put the new item in.
    3. Which item to remove from the cache when a slot is needed.
    4. Where to put a newly evicted item in the larger memory.\
&nbsp;
> Not every question is relevant to every caching situation.
 - For caching lines of main memory in the CPU cache, a new item will generally be entered on every **cache miss**.
 - The cache line to use is generally computed by using some of the `high-order bits` of the `memory address referenced`.
   - With 4096 cache lines (0 to 4095).
   - And 64 bytes (0 to 63).
   - And 32-bit address.
   -  Bits 0 to 5 might be used to specify the byte within the cache line.
   - Bits 6 to 17 might be used to specify the cache line.
 - In this case, the item to remove is the same one as the new data goes into, but in other systems it may not be.
 - Finally, when a cache line is rewritten to main memory (if it has been modified since it was cached), the place in memory to write it to is uniquely determined by the address in question.\
&nbsp;
> Caching are such a good idea that modern CPUs have two levels of them.
##### First Level of Cache (L1) vs Second Level of Cache
| Cache Level  | Size  | Place  | Usage  |  Access time |
|---|---|---|---|---|
| L1 cache (1)  | 16 KB   |  Always inside the CPU | Feeds decoded instructions into the CPU's execution engine.   | Done without any delay.  |
| L1 cache (2)  | 16 KB  | Always inside the CPU  | Heavily used data words.  | Done without any delay.  |
| L2 cache   | several MB  |  - |  Recently used data words. | Delay of one or two clock cycles.  |

 - On multicore chips, the designers have to decide where to place the caches.
 - **Intel strategy:** a single L2 cache is shared by all the cores.
 - **AMD strategy:** each core has it own L2 cache.
 - Each strategy has its own `pros` and `cons`.
 - For example, the Intel shared L2 cache requires a more complicated `cache controller` but the AMD way makes keeping the L2 caches consistent more difficult.

#### Third Layer
 - Main memory is the workhouse of the memory system.
 - Main memory is usually called **RAM (Random Access Mmeory)**.
 - Old timers call it **core memory**, because computers in the `1950s` and `1960` used `tiny magnetizable ferrite cores for main memory`. They have been gone for decades but the name persists.\
&nbsp;
 - Currently, memories are hundreds of megabytes to several gigabytes and growing rapidly.
 - All CPU requests that can not be satisfied out of the cache go to main memory.
##### ROM 
 - In addition to the main memory, many computers have a small amount of **nonvolatile** random-access memory.
   - Unlike RAM, nonvolatile memory `does not lose its contents` when the `power is switched off`.
 - **ROM (Read Only Memory)** is `programmed at the factory` and `cannot be changed afterwards`.
 - It is fast and expensive.
 - On some computers, the `bootstrap loader` used to start the computer is contained in ROM.
##### EEPROM
- **EEPROM (Electrically Erasable PROM)** and **flash memory** are also nonvolatile, but in contrast to ROM can be erased and written.
- However, writing them takes orders of magnitude more time than writing RAM, so they are used in the same way ROM is, with additional feature that it is now possible to correct bugs in programs they hold by rewriting them in the field.
- Flash memory is also used commonly used as the `storage medium` in `portable electronic devices`.
  - It serves as **film** in `digital cameras`.
  - And as the **disk** in `portable music players`.
 - Flash memory is intermediate in speed between RAM and disk.
 - Also, unlike disk memory, if it is erased too many times, it wears out.

##### CMOS
- Yet another kind of memory is **CMOS (Complementary Metal Oxide Semiconductor)**  , which is **volatile**.
- Many computers use CMOS memory to hold the `current time and date`.
- The CMOS and the `clock circuit` that `increments the time` in it are `powered` by a `small battery`, so the time is correctly updated, even when the computer is unplugged.
- The CMOS memory can also hold the **configuration parameters**, such as which disk to boot from.
- CMOS is used because it draws `so little power` that the original factory installed battery often lasts for several years.
   - However, when it begins to fail, the computer can appear to have Alzheimer's disease, forgetting things that it has known for years, such as which disk to boot from.

### 1.3.3 Disks
 - Disk storage is two orders of magnitude:
    - Cheaper than RAM per bit.
    - Larger than RAM.
 - Disk storage is three order of magnitude:
    - Slower than RAM to randomly access data.
    - The reason is that a disk is a `mechanical device`.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/OSraFmiX_4ujhnh-TTcR1m0PfAg0TpM-CGcdsAegFF1qFCsMLy0kKgvfJbBo0C1c2aK-E-PRpy8A)\
&nbsp;
 - A disk consists of one or more **metal platters** that `rotate` at **5400, 7200, 10800** RPM or more.
 - A **mechanical arm** pivots over the platters from the corner, similar to the pickup arm on an old 33-RPM phonograph for playing vinyl records.
 - Information is written onto the disk in a series of **concentric circles**.\
 &nbsp;
 - At any given **arm position**, each head can read an annular region called a **track**.
 - Together, all the tracks for a given arm position form a **cylinder**.
 - Each track is divided into some number of **sectors**, typically 512 bytes per sector.
 - On modern disks, the outer cylinders contain more sectors than the inner ones.\
 &nbsp;
 - Moving the arm from one cylinder to the next takes about `1 msec`.
 - Moving it to a random cylinder typically takes `5` to `10 msec`. 
 - Once the arm is on the correct track, the drive must wait for the needed sector to rotate under the head, an additional delay of `5` to `10 msec`, depending on the drive's RPM.
 - Once the sector is under the head, reading or writing occurs at a rate of `50MB/sec` on `low-end disks` to `160 MB/sec` on `faster ones`.

### 1.3.4 I/O Devices

##### Controllers
 - The **controller** is a `chip` or `set of chips` that physically controls the device.
 - It `accepts commands` from the operating system and carries them out.
   - For example, to read data from the device.\
&nbsp;
 - For example, a disk controller might accept a command to read sector 11,206 from disk 2.
   - The controller has to convert this linear sector number to a cylinder, sector, and head.
   - This conversion may be complicated by the fact that outer cylinders have more sectors than inner ones and that some bad sectors have been remapped into other ones.\
   &nbsp;
   - Then the controller has to determine which cylinder the disk arm is on and give it a command to move in or out the requisite number of cylinders.
   - It has to wait until the proper sector has rotated under the head.\
   &nbsp;
   - And then `start reading` and `storing the bits as they come off`, **removing** the `preamble` and **computing** the `checksum`.
   - Finally, it has to assemble the incoming bits into words and store them in memory.\
  &nbsp;
   - To do all this work, controllers often contain small embedded computers that are programmed to do their work.

##### Devices
 - Devices have fairly `simple interfaces`, both because they `cannot do much` and to `make them standard`.
 - The latter is needed so that any SATA disk controller can handle any SATA disk, for example.\
&nbsp;
 - **SATA** stands for **Serial ATA** and **ATA** in turn stands for **AT Attachment**.
 - **AT** refers to IBM's second generation "Personal Computer Advanced Technology" built around the then-extremely-potent 6-MHz 80286 processor that the computer introduced in 1986.\
&nbsp;
##### Drivers
 - Because each type of controller is different, different software is needed to control each one.
 - **Device Driver:** the `software` that talks to a controller,`giving it commands` and `accepting responses`.
 - Each controller manufacturer has to supply a driver for each operating system it supports.\
 &nbsp;
 ##### Drivers' Location
 - To be used, the driver has to be put into the operating system so it can run in kernel mode.
 - Drivers can actually run outside the kernel, and operating systems like **Windows** and **Linux** nowadays do offer support for doing so.
 - Only very few current systems, such as **MINIX 3**, run all drivers in user space.
 - Drivers in user space must be allowed to access the device in a controlled way, which is not straightforward.\
&nbsp;
##### Putting the Drivers in the Kernel
 -  There are three different ways the driver can be put in the kernel:
    1. The first way is to `relink the kernel with the new driver` and then `reboot the system`. Many **older UNIX systems** work like this.
    2. The second way is to make an `entry in an operating system file` telling it that it needs the driver.
       - And then reboot the system. 
       - At boot time, the operating system goes and finds the drivers it needs and loads them. 
       - **Windows** works this way.
    4. The third way is for the operating system to be able to `accept new drivers while running and install them on the fly without the need to reboot`. **Hot-pluggable devices**, such as **USB** and and **IEEE 1394 devices**, always need **`dynamically loaded drivers`**.\
&nbsp;
 - Every controller has a **number of registers** that are used to communicate with it. 
 - For example, a minimal disk controller might have registers for specifying:    
    - The disk address.
    - Memory Address.
    - Sector count.
    - Direction (read or write).
 - To activate the controller, the driver gets a command from the operating system, then **translates it** into the **appropriate values** to **write** into **the device registers**.
 - The collection of all device registers forms the **I/O port space**.

##### Input and Output
![enter image description here](https://lh3.googleusercontent.com/CZ8IwjEY2uLdSYYwRaan_2rPIzBFlHl5qzc9T8wzzFLeg2XBlqARV9GfRLTIGZcdLwh8kTzZVL9Q)
 - Input and output can be done in three ways:
    1. In the simplest method, a `user program issues` a **system call/monitor call**, which the kernel then translates into a **procedure call** to the **appropriate driver**.
       -  The driver then `starts the I/O` and sits in a tight loop continuously polling the device to see if it is done (usually there is some bit that indicates that the device is still busy).
       - The controller starts the transfer of data from the device to its local buffer.
       - When the I/O has completed, the driver `puts the data (if any) where they are needed` and `returns`.
       - The operating system then returns controls to the caller.
       - The method is called **busy waiting** and has the disadvantage of tying up the CPU polling the device until it is finished.
   2. The second method is for the driver to start the device and ask it to give an interrupt when it is finished.
      - At that point, the driver returns, and the operating system may return control to the caller.
      - The operating system then blocks the caller if need be and looks for other work to do.
      - When the **controller detects the end of the transfer**, it generates an **interrupt** to signal completion.
 ##### Interrupts
 ![enter image description here](https://lh3.googleusercontent.com/FgNyW4muMEplHt9Ljze5FnOkOmlOdFI0ARB5kB766nYniDFA1Y_dDKGZADSnz_v8574Cv_FPFJaf)![enter image description here](https://lh3.googleusercontent.com/crHlQgh0bojrhAm8Z7r8TiKA5rZbqpewRRro5MK2ojG_oaPBptuccuaYZ0C8_t9BOcR9rksfQSTJ)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/eglY5Tb5cL7hw3tHBmV37pQhoQBf9HwrM8pRzvXxacUj-1l4YlU7XDmXeNHbqD4cpEME20Q6g_Zs)\
 &nbsp;
 
  - **In step 1 -->** 
    - The driver tells the controller what to do by writing into its device registers.
    - The controller then starts the device.
- **In step 2 -->** 
  - When the controller has finished `reading or writing the number of bytes it has been told to transfer`, it `signals` the `interrupt controller chip` using `certain bus lines`.
- **In step 3 -->**
  - If the interrupt controller is ready to accept the interrupt (which it may not be if it is busy handling higher-priority one or if its disabled), it **`asserts`** a **`pin`** on the CPU chip telling it.  
 - **In step 4 -->**
   - The interrupt controller **`puts the number of the device on the bus`** so the CPU can read it and know which device just finished (many devices may be running at the same time).
  - **In step 5** -->
     - Once the CPU has decided to take the interrupt, the program counter and PSW are typically then pushed into the`current control stack` and the CPU switched into kernel mode.
     - The `device number` may be used as an `index` into `part of memory` to find the **address** of the **interrupt handler** for this device.
     - This part of memory is called **interrupt vector**.
     - Once the interrupt handler (part of the driver for the interrupting device) has started, it `removes the stacked program counter` and `PSW` and saves them, then `queries the device` to learn its status.
     - When the handler is all finished, it returns to the previously running user program to the first instruction that was not yet executed.

3. The third method for doing I/O makes use of special hardware: a **DMA (Direct Memory Access)** chip that can control the flow of bits between memory and some controller without constant CPU intervention.
     -  The CPU sets up the DMA chip, telling it:  
        - How many bytes to transfer.
        - The device.
        - Memory addresses involved.
        - Direction.
      - When the DMA chip is done, it causes an interrupt, which is handled as described above.\
  &nbsp;
   - Interrupts can (and often do) happen at highly inconvenient moments.
   - For example, while another interrupt handler is running.
   - For this reason, the CPU has a way to **disable interrupts** and then **reenable them later**.
   - While interrupts are disabled, any devices that finish continue to assert their interrupt signals, but the CPU is not interrupted until interrupts are enabled again.
   - If multiple devices finish while interrupts are disabled, the interrupt controller decides which one to let through first, usually based on **static priorities** assigned to each device.

### 1.3.6 Buses
![enter image description here](https://lh3.googleusercontent.com/bP1ZkuXJuscWna4tKwENOJsa3SDngIMWNoXnh9UuT9nWgfKu699rfiuResNBTJxUYD3E7ARpwb4P)\
&nbsp;
 - The organization of Fig. 1-6 was used on `minicomputers` for `years` and for the `original IBM PC`.
 - However, additional buses were added for:
    - **Faster I/O devices.**
    - **CPU-TO-MEMORY traffic.**
 - As a consequence of this evolution, a large x86 system currently looks something like the above figure.\
&nbsp;
> The main bus is the **PCIe (Peripheral Component Interconnect Express) bus**.
- The PCIe was `invented` by `Intel` as a `successor` --> to the older **PCI** bus, which was in turn was a replacement --> for the original **ISA (Industry Standard Architecture)** bus.
- Capable of transferring tens of gigabits per second, PCIe is much faster than its predecessors. It is also different in nature.

##### Architectures
- **Shared bus architecture:** 
  - Means that multiple devices use the `same wires` to transfer data
  - Thus, when multiple devices have data to send, you need an arbiter to determine who can use the bus. 
 - **Point to point connections:**
   - PCIe makes use of dedicated point to point connections.
 - **Parallel bus architecture:**  
    - Used in tradition PCI.
    - Means that you send each word of data over multiple wires.
    - For instance, in regular PCI buses, a single 32-bit number is sent over 32 parallel wires.
 - **Serial bus architecture:**
    - Used in regular PCIe buses.
    - Sends all bits in a message through a single connection, known as **lane**, much like a network packet.
    - This much simpler, because you do not have to ensure that all 32 bits arrive at the destination at exactly the same time.
    - Parallelism is still used, because you can have multiple lanes in parallel.
    - For example, we may use 32 lanes to carry 32 messages in parallel.\
 &nbsp;
 ##### Upgrades to PCIe
  - As the speed of `peripheral devices` like `network cards` and `graphics adapters` increases rapidly, the PCIe standard is upgraded every `3-5 years`.
    - For instance, `16 lanes` of `PCIe 2.0` offer `64 gigabits per second`.
    - Upgrading to `PCIe 3.0` will give twice that speed.
    - Upgrading to `PCIe 4.0` will double that again.

##### Legacy Devices and PCI Standard
 - Meanwhile, we still have many legacy devices for the old PCI standard.
 - As we see in Figure 1-12, these devices are hooked up to a **separate hub processor**.
 - In the future, when we consider PCI no longer merely *old*, but *ancient*, it is possible that all PCI devices will attach to **yet another hub** that in turn connects them to the main hub, creating a **tree of buses**.

##### Configuration
 - In the configuration, 
   - The CPU talks to memory over a fast **DDR3** bus.
   - The CPU talks to an external graphics device over **PCIe** bus.
   - The CPU talks to all other devices via a hub over a **DMI (Direct Media Interface)** bus.
   - The hub talks to USB devices using the **Universal Serial Bus**.
   - The hub interacts with hard disks and DVDs using the **SATA Bus**.
   - The hub uses **PCIe** to transfer Ethernet frames.
   - The dedicated caches and shared cache each introduces another bus.\
 &nbsp;
##### Universal Serial Bus
 - The **USB** was invented to attach all the **slow I/O devices**, such as the **keyboard** and **mouse**, to the computer.
> A modern **USB 3.0** hums along 5 Gbps which is not considered slow compared with the 8 Mbps ISA bus which was the main bus in the first IBM PCs.
 - A USB uses a **small connector** with **4 to 11 wires (depending on the version)**, some of which supply `electrical power to the USB devices` or `connect to the ground`.
 - USB is a `centralized bus` in which a `root device` polls all the I/O devices every `1 msec` to see if they have any traffic.
 - Any USB device can be connected to a computer and it will function immediately, `without requiring reboot`, something that pre-USB devices required, much to the consternation of a generation of frustrated users.

|USB Version|Speed  |
|--|--|
| USB 1.0 | 12 Mbps |
| USB 2.0 | 480 Mbps |
| USB 3.0 |no less than 5 Gbps  |

##### Small Computer System Interface
 - The **SCSI (Small Computer System Interface)** bus is a `high-performance bus` intended for `fast disks`, `scanners`, and other devices needing `considerate bandwidth`.
 - Nowadays, we find them mostly in `servers` and `workstations`.
 - They can run up to `640 MB/sec`.
##### Plug and Play
 - To work in an environment such as that of Fig. 1-12, the operating system has to know which peripheral devices are connected to the computer and **configure them**.
 - This requirement led `Intel` and `Microsoft` to design a `PC system` called **plug and play**, based on a similar concept first implemented in the `Apple Macintosh`.
 - Before Plug and Play, each I/O card had:
    - A fixed interrupt request level.
    - A fixed address for its registers.
     - For example, the keyboard was `interrupt 1` and used I/O addresses `0x60 to 0x64`.
     - The floppy disk controller was `interrupt 6` and used I/O addresses `0x3F0 to 0x3F7`.
     - The printer was `interrupt 7` and used I/O addresses `0x378 to 0x37A`.
     - The trouble came in when the user bought a sound card and a modem card and both happened to use, say, interrupt 4. They would conflict and would not work together.
 - What plug and play does is have the system:
   -  `Automatically collect information` about the I/O devices.
   - Centrally assign interrupt levels and I/O addresses.
   - Then tell each card what its numbers are.
 - This work is closely related to booting the computer.
 - It is not completely trivial.  

### 1.3.6 Booting the Computer
 - Every PC contains a **parentboard** formerly called **motherboard**.
 - On the parentboard is a `program` called the **system BIOS (Basic Input Output System)**.
 - The BIOS contains `low-level I/O software`, including:
    - Procedures to read the keyboard.
    - Procedure to write to the screen.
    - Procedures to do disk I/O.
 - Nowadays, the system BIOS is held in **firmware:** `ROM` or `EEPROM` or `flash RAM,` which is `nonvolatile` but which `can be updated by the operating system` or when bugs are found.\
&nbsp;
 - When the computer is booted,
   1. The BIOS is started.\
&nbsp;
   3. It first checks to see how much RAM is installed.
   4. Whether the keyboard and other basic devices are `installed` and `responding correctly`.
   5. It starts out by scanning the PCIe and PCI buses to detect all the devices attached to them.
   6. If the devices present are different from when the system was last booted, the new devices are configured.\
&nbsp;
   7. The BIOS then determines the boot device by trying a list of devices stored in the CMOS memory.
   8. The user can change this list by entering a `BIOS configuration program` just after booting.
   9. Typically, an attempt is made to boot from a `CD-ROM drive` (or sometimes `USB drive`).
   10. If that fails, the system boots from the hard disk.\
&nbsp;
   11. The first sector from the boot device is read into memory and executed.
   12.  This sector contains a program that normally examines the `partition table` at the end of the `boot sector` to determine which `partition is active`.
   13. Then a secondary boot loader is read in from that partition.
   14. It initializes all aspects of the system, from `CPU registers` to `device controllers` to `memory contents`.
   15. This loader reads in the operating system from the active partition and starts it.\
  &nbsp;
   17. The operating system then queries the BIOS to get the configuration information.
   18. For each device, it checks to see if it has the device driver.
   19. If not, it asks the user for a CD-ROM containing the driver (supplied by the device manufacturer) or to download it from the internet.
   20. Once it has all the device drivers, the operating system loads them into the kernel.
   21. Then it `initializes all its tables`, creates whatever `background processes (system process) or (system daemons)` are needed, and starts up a `login program or GUI`.
   22. On **Unix**, the first system process is **"init"**, and it starts many other daemons.
### 1.3.7 Computer System Architecture
#### Single-Processor Systems
> Until recently, most computer systems used a single processor.
- On a single-processor system, there is **`one main CPU`** capable of executing a `general-purpose instruction set`, including instructions from user processes.
- Almost all single-processor systems have other **`special-purpose processors`** as well.
  - They may come in the form of device-specific processors such as `hard disk, keyboard, and graphics controllers`.
  - Or in` mainframes`, they may come in the form of more general-purpose processors, such as `I/O processors` that move data rapidly among the components of the system.\
 &nbsp;
  - All of these special-purpose processors run a `limited instruction set` and do no run user processors.\
  &nbsp;
  - Sometimes, they are managed by the operating system, in that the operating system sends them information about their task and monitors their status. 
    - For example, a `disk-controller microprocessor` receives a sequence of requests from the main CPU and implements its own **disk queue and scheduling algorithm**.
    - For example, a `micropessor inside the keyboard` converts the `keystrokes` into `codes` to be sent to the CPU.
   - In other systems or circumstances, special-purpose processors are **low-level components** **built into the hardware**. The operating system cannot communicate with these processors. They do their job autonomously.
#### Multiprocessor Systems
> Within the past several years, **multiprocessor systems/ parallel systems/ multi-core systems** have begun to dominate the landscape of computing.

![enter image description here](https://lh3.googleusercontent.com/b7Vc9wQbBvQ6qSSkXQmnbQ3Z9bsum2QNeRIDP9pmZBz1-iBmYyjmAwtUBChaxUORQXk_9QMsEm9M)
#### Advantages
1. **Increased throughput:**
  - By increasing the number of processors, we expect to get more work done in less time.
  - The speed-up ratio with *N* processors is not *N*, however; rather, it is `less than` *N*.
  - When multiple processors cooperate on a task, a certain amount of **`overhead`** is incurred in keeping all the parts working correctly.
  - This overhead, plus **`contention for shared resources`**, lowers the expected gain from additional resources.
2. **Economy of a scale.**
 - Multiprocessor systems can cost less than equivalent multiple single-processor systems, because they can share `peripherals`, `mass storage`, and `power supplies`.
3. **Increased reliability**. 
- If `functions` can be `distributed properly` among several processors, then the `failure` of one processor will not `halt` the system, only `slow it down`.
- Increased reliability of a computer system is crucial in many applications.
- The ability to continue providing service proportional to the level of surviving hardware is **graceful degeneration**.
- Some systems go beyond graceful degeneration and are called **fault tolerant**, because they can suffer a failure of any single component and still continue operation.

#### Fault Tolerance
 - Requires a mechanism to allow the failure to be `detected`, `diagnosed`, and if possible, `corrected`.
 - The system consists of **multiple pairs** of CPUs, working in **lockstep**.
 - Both processors in the pair execute each instruction and `compare the results`.
 - If the results differ, then one CPU of the pair is at fault, and `both are halted`.
 - The process that was being executed is then moved to another pair of CPUs, and the instruction that failed is restarted.
 - This solution is **expensive**, since it involves special hardware and considerable hardware duplication.\
&nbsp;
 - **Asymmetric multiprocessing:** in which each processor is assigned a specific task.
   - A **boss** processor controls the system.
   - The other processors look to the boss for instruction.
   - Or have predefined tasks.
   - This scheme defines a **`boss-worker`** relationship.
   - The boss processor schedules and allocates work to the worker processors.
  - **Symmetric multiprocessing:** in which each processor performs all tasks within the operating system.
     - SMP means that all processors are peers; no boss-worker relationship exists between processors.
    - Notice that each processor has its `own set of registers`, as well as `private or-local-cache`.
    - However, all processors share `physical memory`.\
    &nbsp;
    - An example of a SMP system is AIX, a commercial version of **UNIX** designed by **IBM**.
    - An AIX system can be configured to employ dozens of processors.
    - The benefit of this model is that many processes can run simultaneously - *N* processes can run if there *N* processors - without causing performance to deteriorate significantly.\
    &nbsp;
    - However, we must carefully control I/O to ensure that the data reach the appropriate processor.
    - Also, since the CPUs are separate, one may be sitting **`idle`** while another is **`overloaded`**, resulting in **`efficiencies`**.
    - These inefficiencies can be avoided if the processors share certain data structures.\
   &nbsp;
    - The difference between symmetric and asymmetric multiprocessing may result from either **hardware** or **software**.
    - Separate hardware can differentiate the multiple processors.
    - The software can be written to allow only boss and multiple workers.\
  &nbsp;
   - A recent trend in CPU design is to include multiple computing **cores** on a **single chip**.
   - They can be more efficient than multiple chips with single cores because **on-chip communication is faster** than between-chip communication.
   - In addition, one chip with multiple cores uses significantly **less power** than multiple single-core chips.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/bA5H55nZGnIC9pk0FT81Ede36XGM6Xw1U86r2F36eblrYrCmh4ovK0yhIH6lTE_MUwIE7btb9OIe)
## 1.4 Operating System Structures/Operations/Services
### 1.4.1 Operating Systems Structure
#### Multiprogramming
 - Single users frequently have multiple programs running.
 - The operating system keeps several job in memory simultaneously.
 - The jobs are kept initially on the disk in the **job pool**.
 -  Multiprogramming increases `CPU utilization` by organizing jobs (code and data) so that the CPU always has one to execute.\
&nbsp;
 - The operating system picks and begins to execute one of the jobs in memory.
 - Eventually, the job may have to wait for some task, such as an `I/O operation` to complete.
 - In a **non-multiprogrammed system,** the CPU would sit idle.
 - In a **multiprogrammed system,** the operating system simply switches to, and executes, another job.   
    - Eventually, the first job finishes waiting and gets the CPU back.\
 &nbsp;
> Multiprogramming does not provide for user interaction with the system.
#### Time-sharing/ multi-tasking
- It is a logical extension of multiprogramming.
- In time-sharing systems, the CPU executes multiple jobs by switching among them, but the switches occur **so frequently** that the user can interact with each program while it is running.
- Time-sharing requires an **interactive computer system**, which provides direct communication between the user and the system.
- The user gives instruction to the operating system or to `a program directly`, using an input device such as keyboard, mouse, touch pad, or touch screen, and waits for immediate results on an output device.
- Accordingly, the **response time** should be short-typically `less than one second`.\
&nbsp;

## 1.4 THE OPERATING SYSTEM ZOO
### 1.4.1 Mainframe Operating System
 - Mainframes are making something of a comeback :
   - As high-end Web servers.
   - As servers for large-scale electronic commerce sites.
   - As servers for business-to-business transactions.
 - Operating systems for mainframes are heavily oriented toward **processing many jobs at once**, most of which need **prodigious amount of I/O**.
 - They typically offer three kinds of services:
   - Batch.
   - Transaction processing.
   - Timesharing.\
&nbsp;
 - **A batch system:** is one that processes routine jobs without any interactive user present.
   - Claims processing in an insurance company.
   - Sales reporting for a chain of stores.
   - Are typically done in batch mode. 
 - **Transaction processing systems:** handle large number of small requests.
   - Check processing at a bank.
   - Airline reservations.
   - Each unit of work is small, but the system must handle hundreds or thousands per second.
 - **Timesharing systems:** allow multiple users to run jobs on the computer at once.
    - Such as querying a large database.\
 &nbsp;
  - An example of mainframe operating system is **OS/390**, a descendant of **OS/360**.
  - However, mainframe operating systems are gradually being replaced by **UNIX variants** such **LINUX**.\
&nbsp;
### 1.4.2 Server Operating Systems
 - Servers are either very large personal computers, workstations, or even mainframes.
 - They serve multiple users at once **over a network** and allow the users to share hardware and software resources.
 - Servers can provide `print service`, `file service`, or `Web service`.\
&nbsp;
 - Internet providers run many server machines to support their customers.
 - Websites use servers to store the Web pages and handle the incoming requests.\
&nbsp;
 - Typical server operating systems are **Solaris**, **FreeBSD**, **LINUX**, and **Windows Server 201x**.

### 1.4.3 Multiprocessor Operating Systems
- An increasingly common way to get major-league computing power is to connect multiple CPUs into a single system.
- Depending on precisely `how they are connected` and `what is shared`, those systems are called **parallel computers**, **multicomputers**, or **multiprocessors**.\
&nbsp;
- They need special operating systems, with special features for **`communication`**, **`connectivity`**, and **`consistency`**.\
&nbsp;
> With the recent advent of multicore chips for personal computers, even conventional desktop and notebook operating systems are starting to deal with at least small-scale multiprocessors and the number of cores is likely to grow over time.

 - Many popular operating systems, including **Windows** and **LINUX**, run on multiprocesors.

### 1.4.4 Personal Computer Operating System
 - Modern ones all support `multiprogramming`, often with dozens of programs started up at boot time.
 - Their job is to provide `good support` to a `single user`.
 - They are widely used for `word processing`, `spreadsheets`, `games`, and `Internet access`.
 - Common examples are **LINUX**, **FreeBSD**, **Windows 7**, **Windows 8**, and Apple's **OS X**.

### 1.4.5 Handheld Computer Operating Systems
- A handheld computer, originally known as **PDA (Personal Digital Assistant)**, is a small computer that can be held in your hand during operation. 
- Smartphones and tablets are the best-known examples.
- This market is currently dominated by **Google's Android** and **Apple's iOS**, but they have many competitors.
- Most of these devices boast multicore CPUs, GPS, cameras and other sensors, copious amounts of memory, and sophisticated operating systems.

### 1.4.6 Embedded Operating Systems
 - Embedded systems run on the computers that `control devices` that are `not generally thought of as computers` and which `do not accept user-installed software`.
 - Typical examples are:
   - Microwave ovens.
   - TV sets.
   - Cars.
   - DVD recorders.
   - Traditional phones.
   - MP3 players.
 - The main property which distinguishes embedded systems from handhelds is the certainty that **no untrusted software** will ever run on it.
 - You cannot download new applications to your microwave oven - all the software is in **ROM**. 
 - This means that there is **no need for protection between applications**, leading to design simplification.
 - Systems such as **Embedded LINUX**, **QNX**, **VxWorks** are popular in this domain.

### 1.4.7 Sensor-Node Operating Systems
 - Networks of tiny sensors nodes are being deployed for numerous purposes.
 - These nodes are tiny computers that communicate with each other and with a `base station` using a `wireless connection`.\
&nbsp;
 - Sensor networks are used to:
   - Protect the perimeters of buildings.
   - Detect fires in forest.
   - Measure temperature and precipitation for weather forecasting.\
 &nbsp;
 - The sensors are small `battery-powered computers` with `built-in radios`.
 - They have `limited power` and must work for long periods of time `unattended outdoors`, frequently in environmentally harsh environments.
 - The network must be robust enough to tolerate failures of individual nodes, which happen with ever-increasing frequency as the batteries begin to run down.\
&nbsp;
 - The operating system is usually one that is event-driven, responding to external events or making measurements periodically based on an internal clock.
 - The operating system has to be small and simple because the nodes have little RAM and battery lifetime is a major issue.
 - **TinyOS** is a well-known operating system for a sensor node.

### 1.4.8 Real-Time Operating Systems
 - These systems are characterized by having **time** as a **key parameter**.
 - In industrial process-control systems, real-time computers have to collect `data` about the `production process` and use it to `control machines` in the `factory`.
 - Often, there are hard deadlines that must be met.
   - For example, if a car is moving down an assembly line, certain actions must be take place at certain instants of time.
   - If, for example, a welding robots welds too early or too late, the car will be ruined.
 - **Hard real-time system:** if the action absolutely *must* occur at a certain moment (or within a certain range).
   - Many of these are found in `industrial process control`, `avionics`, (and similar application areas).
 - **Soft real-time system:** is one where missing an occasional deadline, while not desirable, is acceptable and does not cause any permanent damage.
    - `Digital audio` or `multimedia systems`. `Smartphones` as well.\
  &nbsp;
- The categories of handhelds, embedded systems, and real-time systems overlap considerably. Nearly all of them leave some soft real-time aspects.
- The embedded and real-time systems run only software put in by the system designers; users cannot add their own software, which makes protection easier.
- The handhelds and embedded systems are intended for **customers**, where real-time systems are made for **industrial** usage. 

### 1.4.9 Smart Card Operating Systems
 - The smallest operating systems run on `smart cards`, which are `credit-card-sized devices` containing a `CPU chip`.
 - They have very severe `processing power` and `memory constraints`.
 - Some are powered by `contacts` in the `reader` in which they are `inserted`.
 - Contactless smart cards are `inductively powered`, which greatly limits what they can do.\
&nbsp;
 - Some of them can handle only a single function, such as **electronic payments**, but others can handle multiple functions.\
&nbsp;
 - Some smart cards are Java oriented.
 - This means that the ROM on the smart card holds an interpreter for the Java Virtual Machine (JVM).
 - Java Applets (small Java programs) are downloaded to the card and are interpreted by the JVM interpreter.\
 &nbsp;
 - Some of these cards can handle multiple Java applets at the same time, leading to `multiprogramming` and the need to schedule them.
 - Resource management and protection also become an issue when two or more applets are present at the same time.
 - These issues must be handled by the (usually extremely primitive) operating system present on the card.

## 1.5 OPERATING SYSTEMS CONCEPTS
### 1.5.1 Processes
> A **process** is basically a **program in execution**.
 - Associated with each process is its **address space** --> a list of `memory locations` from `0 to some maximum`, which which the process can `read` and `write`.
 - The address space contains:
    - The executable program (instructions).
    - The program's data (static, global variables).
    - Its stack.
  - Also associated with each process is a set of **resources**:
     -  Registers (program counter, stack pointer).
     - List of open files.
     - Outstanding alarms.
     - Lists of related processes.
     - All the other information needed to run the program.\
 &nbsp;
 > Scenario:</br>
 > 1. Think about a multiprogramming system.</br>
 > 2. The user may have started a video editing program and instructed it to convert a one-hour video to a certain format (something that can take hours).</br>
 > 3. And then gone off to surf the Web.
 >  4. Meanwhile, a background process that wakes up periodically to check for incoming email may have started running.
 >  5. Thus, we have (at least) 3 active processes: the video editor, the Web browser, and the email receiver.
 - Periodically, the operating system decides to **stop running one process** and **start another**, perhaps because the first one used up more than its share of CPU time in the past second or two.
 - When a process is **suspended temporarily** like this, it must later be restarted in exactly the same state it had when it was stopped.
 - This means that that all information about the process must be `explicitly saved somewhere` during the suspension.\
&nbsp;
 - For example, the process may have several files open for reading at once.
 - Associated with each of these files is a **pointer** giving the current position (i.e., the number of the byte or record to be read next).
 - When a process is temporarily suspended, all these pointers must be saved so that a **`read`** call executed after the process is restarted will read the proper data.\
&nbsp;
 - In many operating systems, all the information about each process, other than the contents of it own address space, is stored in an **operating system table called the process table**, which is an `array of structures, one for each process currently in existence`.
 - Thus, a (suspended) process consists of its address space, usually called the **core image**, and its **process table entry**, which contains the contents of its registers and many other times needed to start the process later.

#### System Calls
 - The key process-management system calls are those dealing with the **creation of** and **termination of** processes.
> Consider a typical example:</br>
>  1. A process called the **command interpreter** or **shell** reads commands from a terminal.</br>
>  2. The user has just typed a command requesting that a program be compiled.</br>
>  3. The shell must now create a new process that will run the compiler.</br>
>  4. When that process has finished the compilation, it executes a system call to terminate itself.

 - If a process can create one or more other processes (referred to as **child processes**) and these processes in turn can create child processes, we quickly arrive at the process tree structure of Fig. 1-13.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/wznRp1_iaFIk12Wxg_jZduowyPSuDAqb-XXBP9e4OV0b2NB01bfR12zlBpi1ZVROuCspTwdJodQq)\
&nbsp;
 - **Interprocess communication:** related processes that are cooperating to get some job done often need to communicate with one other and synchronize their activities.\
&nbsp;
 - Other process system calls are available to:
   - Request more memory (or release unused memory).
   - Wait for a child process to terminate.
   - Overlay its program with a different one.
 - Occasionally, there is a need to **`convey information`** to a running process that is not sitting around waiting for this information.
   - For example, a process that is communicating with another process on a different computer does so by sending messages to the remote process over a **`computer network`**.
   - To guard against the possibility that a **`message or its reply`** is lost, the sender may request that its own operating system **`notify it`** after a **`specified number of seconds`**, so that it can **`re-transmit the message`** if no acknowledgement has been received yet.
   - After setting this timer, the program may continue doing other work.
   - When the specified number of seconds has elapsed, the operating system sends an **alarm signal** to the process.
   - The signal causes the procedure to:
     - Temporarily suspend whatever it was doing.
     - Save its registers on the stack.
     - Start running a special signal-handling procedure, for example, to retransmit a presumably lost message.
     - When the signal handler is done, the running procedure is restarted in the state it was in just before the signal.
 - Many traps detected by hardware, such as executing an illegal instruction or using an invalid address, are also converted into signals to the guilty process.

#### Users
 - Each person authorized to use a system is a assigned a **UID (User IDentification)** by the **system administrator**.
 - Each process started has the UID of the person who started it.
 - A child process has the same UID as its parent.
 - Users can be members of groups, each of which has a **GID (Group IDentification)**.\
&nbsp;
> One UID, called the **superuser** (in UNIX), or **Administrator** (in Windows), has special power and may override many of the protection rules.

### 1.5.2 Address Spaces
 - Every computer has some main memory that it uses to hold executing programs.
 - In a very simple operating system, 
    - `Only one program at a time` is in memory.
    - To run a second program, the first one has to be removed and the second one placed in memory.
  - More sophisticated operating systems:
     - Allow multiple programs to be in memory at the same time.
     - To keep them from interfering with one another (and with the operating system), some kind of protection mechanism is needed.
     - While this mechanism has to be in the hardware, it is controlled by the operating system.

#### Memory Issue
 - On many computers addresses are 32 or 64 bits.
 - Giving an address space of <a href="https://www.codecogs.com/eqnedit.php?latex=2^{32}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?2^{32}" title="2^{32}" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=2^{64}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?2^{64}" title="2^{64}" /></a> bytes.
> Scenario:</br>
> What happens if a process has more address space than the computer has main memory and the process wants to use it all?
 - In the first computers, such a process was just out of luck.
 - Nowadays, a technique called **virtual memory** exists.
   - In which the operating system keeps part of the address space in main memory.
   - And part on disk and shuttles pieces back and forth between them as needed.

### 1.5.3 Files
- A major function of the operating system is to hide the peculiarities of the disks and and other I/O devices and present the programmer with a **`nice, clean abstract model of device-independent files`**.
- System calls are obviously needed to: 
   - Create files.
   - Remove files.
   - Read files.
   - Write files.
 - Before a file can be read, it must be located on the disk and opened.
 - After being read it should be closed.\
&nbsp;
- To provide a place to keep files, most PC operating systems have the concept of **directory** as a way of grouping files together.
- System calls are then needed to create and remove directories.
- Systems calls are also provided to put an existing file in a directory and to remove a file from a directory.
- Directory entries may be either files or or other directories.
> A student, for example, might have:</br>
> One directory for each course he is taking (for the programs needed for this course).</br>
> Another directory for his electronic mail.</br>
> And still another directory for his World Wide Web home page.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/fTfnUZfvYsH4wM1Woh_pmKSxMA-RSRohEiMIqIMLcxEiJOZRqeBXIXeib-Tc1SmFk5T5fQ-RC9RG)

|Process Hierarchies| File Hierarchies |
|--|--|
| Not very deep (more than three levels is unusual). | Commonly four, five, or even more levels deep. |
| Typically short-lived, generally minutes at most. | May exist for years. |
|Only a parent process may control or even access a child process.  |  Mechanisms nearly always exist to allow files and directories to be read by a wider group than just the owner. |
#### Paths
- Every file within the directory hierarchy can be specified by giving its **path name** from the top of the directory hierarchy, the root directory.
- Such `absolute path names` consist of the `list of directories` that `must be traversed` `from the root directory` to get to the file, with slashes separating the components.
- The **leading slash** indicates that the path is absolute.

|Unix| Windows |
|--|--|
| /| \ |

 - At every instant, each process has a current **working directory**.
 - Processes can change their working directly by issuing a system call specifying the new working directory.\
&nbsp;
 - Before a file can be read or written, it must be opened, at which time the permission is checked.
    - **If the access is permitted,** the system returns a small integer called a `file descriptor` to use in subsequent operations.
    - **If the access is prohibited,** an error code is returned.

#### Mounted File System
> Most desktop computers have a one or more `optical drives` into which `CD-ROMs`, `DVDs`, and `Blu-ray disks` can be inserted.</br>
> They almost always have `USB ports`, into which `USB memory sticks` (really, solid state disk drives).</br>
> Some computers have `floppy disks` or `external hard drives`.

 - To provide an elegant way to deal with these removable media UNIX allows the file system on the optical disk to be attached to the main tree.
 - Before the ***mount*** call, the **root file system**, on the hard disk, and a second file system, on a CD-ROM, are separated and unrelated.
    - However, the file system on the CD-ROM cannot be used, because there is no way to specify path names on it.
    - UNIX does not allow path names to be prefixed by a drive name or number; that would be precisely the kind of device dependence that operating system ought to eliminate.
    - Instead, the ***mount*** system call allows the file system on the CD-ROM to be attached to the root file system `wherever the program want it to be`.
    - If the directory had contained other files before the ***mount*** system call, they would not be accessible while the CD-ROM was mounted.\
  &nbsp;
   ![enter image description here](https://lh3.googleusercontent.com/lrg1QQbJL08TBg7swKHcnt4OaV3PI9ezapkmRI9VXr8izDah6hzlMYZpCfEscsRNSLo6ncY4CdEK)

#### Special File
- **Special files -->**  are provided in order to make I/O devices look like files.
- That way, they can be read and written using the system calls as are used for reading and writing files.
- Two kinds of special files exist:
  - `Block special files`.
  - `Character special files`.\
&nbsp;
 - **Block special files**: are used to model devices that consist of a collection of randomly addressable blocks, such as `disks`.
   - By opening a block special file and reading, say, block 4, a program can directly access the fourth block on the devices, without regard to the structure of the file system contained on it.
 - **Character special files**: are used to model `printers`, `modems` and other devices that accept or output a character stream.\
&nbsp;
 - By convention, the special files are kept in the **/dev** directory.
 - For example, **/dev/Ip** might be the printer (once called the line printer).

#### Pipe
> A pipe is a sort of **pseudofile** that can be used to connect two processes.
![enter image description here](https://lh3.googleusercontent.com/fUmorsJpK6OchsSSCmErwCgFjP2K3ZhYSiwu4bI8GD4oqdTDfa3ky6lj5M-ndkUnH_Ppz8uNBmWg)
 - If processes *A* and *B* wish to talk using a pipe, they must set it up in advance.
 - When process *A* wants to send data to process *B*, it writes on the pipe as though it were an **output file**.
 - Process *B* can read the data by reading from the pipe as though it were an **input file**.

### 1.5.4 Input/Output
> All computers have `physical devices` for `acquiring input` and `producing output`.
 - Many kinds of input and output devices exist, including `keyboard`, `monitors`, `printers`, and so on.
 - Consequently, every operating system has an `I/O subsystem` for managing its I/O devices.
 - Some of the I/O software is device independent.
 - Other parts of it, such as device drivers, are specific to particular I/O devices.

### 1.5.6 The Shell
> The operating system is the code that **carries out system calls**.</br>
> Editors, compilers, assemblers, linkers, utility programs, and command interpreters definitely are not part of the operating system.

- **Shell** is the main interface between a user sitting at his terminal and the operating system, unless the user is using a graphical user interface.
 - Many shells exist, including:
    - *sh*.
    - *csh*.
    - *ksh*.
    - *bash*.\
 &nbsp;
  - When any user logs in, a shell is started up.
  - The shell has the terminal as standard input and output.
  - It starts out by typing the **prompt**, a `character` such as a dollar sign, which tells the user that the shell is waiting to accept a command.\
 &nbsp;
 - If the user now types:\
*date*\
for example, the shell creates a child process and runs the *date* program.
 - While the child process is running, the shell waits for it to terminate.
 - When the child finishes, the shell types the prompt again and tries to read the next input line.
 - The output of one program can be used as the input for another program by connecting them with a pipe.

|Command | Usage |
|--|--|
| date >file | Invokes the `date program` and standard output should be redirected to a file. |
| sort \<file1 >file2 | Invokes the `sort program` with input from file1 and output sent to file2. |
| cat file1 file2 file3\|sort >/dev/lp | Invokes the `cat program` to concatenate the three files and sends the output to the `sort program` which arranges the lines in alphabetical order. The output of sort is redirected to the file /dev/lp, typically the printer. |
| cat file1 file2 file3\|sort >/dev/lp & | If a user puts a  `ampersand` after a command, the shell does not wait for it to complete. Instead it just gives the prompt immediately. |
 - Most personal computers these days use a GUI.
 - In fact, the GUI is just a program running on top of the operating system, like a shell.
 - In Linux, this fact is made obvious because the user has the choice of (at least) two GUIs: **Gnome** or **KDE** or none at all (using a terminal window on **X11**).


## 1.6 SYSTEM CALLS
- We have seen that operating systems have two main functions:
  - Providing abstractions to user programs.
  - Managing the computer's resources.
- The system calls available in the interface `vary from one operating system to another`.\
&nbsp;
- This discussion specifically refers to **POSIX** (International Standard 9945-1), hence also to **UNIX**, **BSD**, **LINUX**, **System V**, **MINIX 3**.
- POSIX has about 100 procedure calls.
- The mapping of POSIX procedure calls into system calls is not one-to-one.
- The POSIX standard specifies a number of procedures that a conformant system must supply, but it does not specify if they are system calls, library calls, or something else.
- If a procedure can be carried out without invoking a system call, it will usually be done in user space for `reasons of performance`.\
&nbsp;
> Since the actual mechanics of issuing a system call are highly machine dependent and often must be expressed in assembly code, a procedure library is provided to make it possible to make system calls from *C programs* and often from other language as well.
 - Any single-CPU computer can execute one instruction at a time.
 - If a process is running a user program in user mode and needs a system service, such as `reading data from a file`, it has to execute a `trap instruction` to transfer control to the operating system.
 - The operating system then figures out what the calling process wants by `inspecting its parameters`.
- Then, it carries out the system call and returns the control the instruction after the system call.

#### Read system call example
- A call from a C program:
```c
count = read(fd, buffer, nbytes);
```
- **fd** refers to the file.
- **buffer** points to the buffer.
- **nbytes** refers to the number of bytes to read.\
&nbsp;
- The system call and (and the library procedure) return the number of bytes actually read in count.
- This value is normally as *nbytes*, but maybe smaller, if, for example, **end-of-file** is encountered while reading.
- If the system call cannot be carried out owing to an `invalid parameter` or a `disk error`, *count* is set to `0`, and the error number is put in a global variable, *`errno`*.

#### Steps
![enter image description here](https://lh3.googleusercontent.com/fVjChD7k7J9sVqWv7MNKEoVKqqvXqxs1HlJ6PdEq8mlUS0CT8vw56cMUOtfnkj0Keg2kTsuyqSLr)
 - **Step 1, 2, 3, 4:** 
   - The calling program first pushes the parameters into the stack.
   - **C** and **C++** compilers push the parameters onto the stack in **reverse order** for historical reasons (having to do with making the first parameter to *printf*, the format string, appear on top of the stack).
   - The first and third parameters are `called by value`.
   - The second parameter is `passed by reference`, meaning that the address of the buffer (indicated by &) is passed, **not the contents of the buffer**.\
 &nbsp;
   - Then comes the actual `call instruction` to the `library procedure`.
   - The call instruction `activates an out-of-line procedure`, saving on the stack the `address of the instruction following the call instruction`.
  - **Step 5,6:**
    - The library procedure, possibly written in **assembly**, typically puts the `system call number` in a place where the operating system expects it, such as a `register`.
    - Then, it executes a `TRAP instruction` to switch from user mode to kernel mode and start execution at a fixed address within the kernel.\
  &nbsp;
     - The trap instruction saves on the stack the `address of the instruction following the trap instruction`.
    - Rather than giving a relative or absolute address where the procedure is located, the TRAP instruction cannot jump to an arbitrary address.
    - Depending on the architecture, either it jumps to a `single fixed location` or there is a there is an `8 bit field in the instruction` giving the `index` to a table in memory containing `jump addresses`, or equivalent.

- **Step 7:**
  - The kernel code that starts following the TRAP examines the system-call number and then dispatches to the **correct system-call handler**, usually via a **table of pointers** to system-call handlers indexed on system-call number.
 - **Step 8:** 
   - The system-call handler runs.
 - **Step 9:**
   - Once it has completed its work, control may be returned to the user-space library procedure at the instruction following the TRAP instruction.
   - The **MAY** was mentioned because the system call may block the caller, preventing it from continuing.
   - For example, if it is trying to read from the keyboard and nothing has been typed yet.
   - In this case, the operating system will look around to see if some other process can be run next.
   - Later, when the desired input is available, this process will get the attention of the system and **run steps 9-11**.
 - **Step 10:**
   - This procedure then returns to the user program in the usual way procedure calls return.
 - **Step 11:** 
    - To finish the job, the user program has to clean up the stack, as it does after any procedure call.
    - Assuming the stack `grows downwards`, as it often does, the compiled code increments the stack pointer exactly enough to remove the parameters pushed before the call to ***read***.
   - The program is now *free* to do whatever it wants next.

### 1.6.1 System Calls for Process Management
![enter image description here](https://lh3.googleusercontent.com/frz_XNxl4vQ8BosWtbuJFgzguJz2X1RTJYD7MHJMs_GyY_z5836Dnge5lzbw4V2niVoECFhfrakS)
> Consider the case of a shell. </br>
> (1) It reads a command from the terminal. </br>
> (2) Forks off a child process.</br>
> (3) Waits for the child to execute the command. </br> 
> (4) Then, reads the next command when the child terminates.
#### Step 1: fork()

- Fork `creates` an `exact copy` of the `original process`:
  - Including all the file descriptors, registers-everything.
 - After the Fork, the original process and the copy (parent and child) go their separate ways.
 - Subsequent changes in one of them do not affect the other one.
 - The program text, which is unchangeable, is shared between parent and child.\
&nbsp;
 - The fork call returns a value, which is:
     - Zero in the child.
     - Equal to the child's **PID (Process IDentifier)** in the parent.
 - Using the returned PID, the two processes can see which one is the parent process and which one is the child process.
 #### Step 2: waitpid(pid,$statloc,options)
 - To wait for the child to finish, 
   - The parent executes a **waitpid** system call, which just waits until the child terminates (any child if more than one exists).
   - Witpid can wait for a specific child, or for any old child by **setting the first parameter to -1**.
   - When waitpid completes, the address pointed to by the second parameter, *statloc*, will be set to the child process' `exist status` (normal or abnormal termination and exit value).
   - Various options are also provided, specified by the third parameter.
   - For example, returning immediately if no child has already exited.

#### Step 3: execve(name,argv,environp)
 - In most cases, after a **fork**, the child will need to execute different code from the parent.
 - It does so by the **execve** system call, which causes its entire core image to be replaed by the file named in its first parameter.
 - Various library routines, including *execl*, *execv*, *execle*, and *execve*, are provided to allow the parameters to be omitted or specified in other ways.
```
#define TRUE 1
while(TRUE) {
type_prompt();
read_command(command,parameters);

if(fork()!=0){
waitpid(-1,&status,0);
}
else {
execve(command,parameters,0);
}
```
 - Processes in `UNIX` have their memory divided up into three segments:
    - **The text segment**.
    - **The data segment**.
    - **The stack segment**.
 - The data segment `grows upwards`.
 - The stack `grows downwards`.
 - Between them is a gap of unused address space.
 - The stack grows into the gap automatically, as needed, but expansion of the data segment is done explicitly by using a system call, **brk**, which specifies the new address where the data segment is to end.
 - This call, however, is not defined by the POSIX standard, since programmers are encouraged to use the ***malloc*** `library procedure` for `dynamically allocating storage`, and the underlying implementation of ***malloc*** was not thought to be a suitable subject for standardization since few programmers use it directly and it is doubtful that anyone even notices that **brk** is not in **POSIX**.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/plAm5g1DlTW9FLGftgXGzMw9GYHDTfjzTUiXSIv2aZvmFC1bgB_aUKuGLxbDe0X2sNOl9OwvcUV5)
### 1.6.2 System Calls for File Management
![enter image description here](https://lh3.googleusercontent.com/Vzhwijqi6kAEbGZ4w1e1fzBHa6SZVR_OPB8tC9LbaTriNrPCx0wnwBvl-mrJ3Uroe_zJcr4pOVcC)
> To read or write a file, it must first be opened.
 - This call specifies the **`file name`** `to be opened`, either as an `absolute path name` or `relative to the working directory`, as well as a code of:
    1. *O_RDONLY*. [Read Only].
    2. *O_WRONLY*. [Write Only].
    3. *O_RDWR*. [Read and Write].
 - To create a new file, the 0_CREAT parameter is used.
 - The **file descriptor** returned can then be used for reading or writing.
 - Afterward, the file can be closed by **close**, which makes the file descriptor available for reuse on a subsequent **open**.\
&nbsp;
> Although most programs read and write files `sequentially`, for some application, programs need to be able to access any part of file at `random`.
- Associated with each file is a **pointer** that indicates the **current position** in the file.
   - When reading (or writing) sequentially, it normally points to the next byte to be read (written).
   - The **`Iseek`** call changes the value of the position pointer, so that subsequent calls to **read** or **write** can begin anywhere.
   - `Parameter 1:` file descriptor for the file.
   - `Parameter 2:` file position.
   - `Parameter 3:` whether the file position is relative to the beginning of the file, the current position, or the end of the file.
   - `Return Value:` the absolute position in the file (in bytes) after changing the pointer.\
&nbsp;
 - For each file, UNIX keeps track of the **file mode**:
     - Regular file.
     - Special file.
     - Directory.
 - As well as:
    -  Size.
    - Time of last modification.
    - Other information.
 - Programs can ask to see this information via the **stat** system call.
 - `Parameter 1:` specifies the file to be inspected.
 - `Parameter 2:` pointer to a structure where the information is to be put.
 - Programs can ask to see this information via the **fstat** system call if the file is open.
 
## 1.8 The World According to C
### 1.8.1 The C Language
- Java, Python and C are all `imperative languages` with `data types`, `variables`, and `control statements`.
- The `primitive data types` in C are integers (including short and long ones), characters, and floating point numbers.
- The `composite data types` in C can be constructed using **arrays**, **structures**, and **unions**.
- The `control statements` in C are similar to those in Java, including if, switch, for, and while statements.
- Functions and parameters are roughly the same in both languages.
- Some things that C does not have include:
   - Built-in strings.
   - Threads.
   - Packages.
   - Classses.
   - Objects.
   - Type safety.
   - Garbage collection.
- All `storage` in C is either **static** or **explicitly allocated and released** by the programmer, usually with the `library functions` ***malloc*** and ***free***.\
&nbsp;
- A **pointer** is a variable that points to (i.e., contains the address) a variable or data structure.
- In theory, pointers are **typed**, so you are not supposed to assign the address of a floating-point number to a character pointer.
- In practice compilers accept such assignments, albeit sometimes with a `warning`.
 - Consider the statements:
```c
char c1,c2,*p;
c1 = 'c';
p = &c1;
c2 = *p;
```
- It declares *c1* and *c2* to character variables and *p* to be a variable that points to (i.e., contains the address of a character).
- *c1* = 'c'; (ASCII code for 'c').
- *p* = (address of *c1* in memory);
- *c2* = 'c'; (ASCII code for 'c').
### 1.8.2 Header Files
 - An operating system generally consists of `some number of directories`, each containing:
    - Many **.c files** containing the `code` for some part of the system.
    - Along with **.h header files** that contain `declarations` and `definitions` used by one or more code files.
 - **Macros**:
    -  Header files can also include simple **macros**, such as `#define BUFFER_SIZE 4096`, which allows the programmer to name constants, so that when *BUFFER_SIZE* is used in the code, it is replaced `during compilation` by the number 4096.
    - Good programming practice is to name every constant except `-1`,`1`,`0`, and sometimes even them.
    - Macros can have parameters, such as `#define max(a,b) (a > b ? a:b)`.
    - A *.c file* can bodily include zero or more header files using the **#include** directive.
    - There are also many header files that are common to nearly every *.c* and are stored in a **central directory**.

### 1.8.3 Large Programming Projects
- To build the operating system, each *.c* is `compiled` into an **object file .o file**.
  - Object files contain `binary instructions` for the `target machine`.
  - They will later be directly `executed by the CPU`.
 - The first pass of the C compiler is called the **C preprocessor**.
   - As it reads each *.c file*, every time it hits a **#include** directive:
      - It goes and `gets the header file` named in it and `processes it`,
      - Expanding macros.
      - Handling conditional compilation.
      - Passing the results to the next pass of the compiler as if they were physically included.\
 &nbsp;
 - Since operating systems are very large, having to recompile the entire thing every time one file is changed would be unbearable.
 - On the other hand, changing a key header file that is included in thousands of other files does require recompiling those files.\
&nbsp;
 -  Fortunately, on **UNIX systems**, there is a program called ***make*** (with numerous variants such as ***gmake***, ***pmake***)  that reads the ***Makefile***, which tells it `which files are dependent on which other files`.
 - What make does is:
    - See which object files are needed to build the operating system binary         
    - And for each one, check to see if any of the files it depends on (the coder and headers) have been modified subsequent to the last time the object file was created.
    -  If so, that object file has to be recompiled. 
    - When make determine which *.c* files have to be recompiled, it then invokes the C compiler to recompile them, thus reducing the number of compilations to the bare minimum.
    - In large projects, creating the *Makefile* is **error prone**, so there are tools that do it automatically.

##### Linkers
 - Once the *o. files* are ready, they are passed to a program called the **linker** to combine all of them into a **`single executable binary file`**, traditionally called **a.out** in UNIX systems.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/5kZj3uHpy8e4GR3jM_B01RrfiaGd82RJIOtckqwj6nYxhg9EkEe-fQoY1u6F6hNbgzLCJPP2_u7Q)
### 1.8.4 The Model of Run Time
 - Once the operating system binary has been linked, the computer can be rebooted and the new operating system started.
 - Once running, it may `dynamically load pieces` that were `not statically included` in the binary, such as `device drivers` and `file systems`.
 - At run time the operating system may consist of multiple segments, for the text (the program code), the data, and the stack.
    - **The text segment:** is normally **immutable**, not changing during execution.
    - **The data segment:** starts out a certain size and initialized with certain values, but it can change and grow as need be.
    - **The stack:** is initially empty but grows and shrinks as functions are called and returned from.
 ## 1.11 Metric Units
 ![enter image description here](https://lh3.googleusercontent.com/OAP07bkZEGGCNpwwRle2KnLj4TlF7GYPRixx_EulaJrKBsDPNebPPtUgAzvLHA0A9ZBL2Bv-RGOw)
  - The prefixes are typically abbreviated by their first letters, with the units greater than 1 capitalized.
  - Since milli and micro both start with m, a choice had to be made:
    - m is **milli**.
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\mu" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\mu" title="\large \mu" /></a> is **micro**.
 - It is also pointing out that, in common industry practice, the units for measuring memory sizes have slightly different meanings.
    - Memories are a power of two.
    - **KB:** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{10}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{10}" title="\large 2^{10}" /></a> = 1024 bytes.
    - **MB:** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{20}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{20}" title="\large 2^{20}" /></a> = 1,048,576 bytes.
    - **GB:** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{30}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{30}" title="\large 2^{30}" /></a> = 1,073,741,824 bytes.
    - Speeds are a power of 10.
    - **Kbps:** 1000 bits/sec.
    - **Mbps:** 1,000,000 bits/sec.
    - **Gbps:** 1,000,000,000 bits/sec.