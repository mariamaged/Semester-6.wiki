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