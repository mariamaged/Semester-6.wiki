# Computer Architecture - Computer Systems Organization
## 2.1 PROCESSORS
![enter image description here](https://lh3.googleusercontent.com/4cgL0NXPiUlvCJ8dIBMgN-hAThq8WmoVKy3kmpDHFTWAgY88qBlfKIjvMfovC_9INIFnMKcsIXe2)
- The CPU is the "brain of the computer".
- Its function is to execute programs stored in the main memory by fetching their instructions, examining them, and then executing them one after the another.
- The components are connected by a **bus**, which is a collection of **parallel wires**, for transmitting **addresses, data, and control signals**.
- Buses can be external to the CPU, connecting it to memory, and I/O devices, but also internal to the CPU.
- Modern computers have `multiple buses`.\
&nbsp;
 - The CPU is composed of several distinct parts:
    - **Control Unit:** responsible for fetching instructions from main memory and determining their type.
    - **Arithmetic logic unit:** performs operations such as addition and Boolean AND needed to carry out the instructions.
    - The CPU also contains a **small, high-speed** **`memory`** used to store **temporary results** and **certain control information**.
       - This memory is made up of a number of `registers`, each having a certain size and function.
       - Usually all registers have the same size.
       - The most important register is the **Program Counter (PC)**, which points to the next instruction to be fetched for execution.
       - **Instruction Register (IR)**, which holds the instruction currently being executed.

### 2.1.1 CPU Organization
![enter image description here](https://lh3.googleusercontent.com/RcInVS74nMQeGbtK9nVMehcnKdRXctg6me46OZgaMLJek3iLOMzFcXMlNqahVoyAQXKFe10z0HyJ)\
&nbsp;
 - This a simple von Neumann CPU.
 - This part is called the **datapath** and consists of the registers (typically 1 to 32), the ALU and several buses connecting the pieces.
 - **Two registers** `feed` into two ALU input registers, labelled A and B in the figure.
    - These registers hold the ALU input while the ALU is performing some computation.
 - The ALU itself performs addition, subtraction, and other simple operations on its inputs, thus yielding a result in the **output register**.
    - This output register can be stored back into a register.\
 &nbsp;
  - Most instructions can be divided into one of two categories:
     - **Register-Memory.**
     - **Register-Register**.

### 2.1.2 Instruction Execution
#### Steps
- The sequence of steps is frequently referred to as the **fetch-decode-execute** cycle.
1. Fetch the next instruction from memory into the instruction register.
2. Change the program counter to point to the following instruction.
3. Determine the type of instruction just fetched.
4. If the instruction uses a word in memory, determine where it is.
5. Fetch the word, if needed, into a CPU register.
6. Execute the instruction.
7. Go to step 1 to begin executing the following instruction.

 - Figure 2.3 shows an information program written as a `Java method` called **interpret**.
 - The very fact that it is possible to write a program that can imitate the function of a CPU shows that a program need not be executed by a **"hardware"** CPU consisting of a box full of electronics.
 - A program that that fetches, examines and executes the instructions of another program is called an **interpreter**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/nFbUOEBBtn3xCaHYAaU6udi4KOfNFiaP3z15WDtWGw3KgaFeD_dvrPKIgAsgHOltqD-p_PQYDo4N)\
&nbsp;
> The equivalence between hardware processors  and interpreters has important implications for computer organization and the design of computer systems.
 - After having specified the machine language, *L*, for a new computer, the design team can decide whether they want to build a hardware processor to execute programs in *L* directly or whether they want to write an interpreter to interpret programs in *L* instead.
   - If you choose to write an interpreter, they must also provide some hardware machine to run the interpreter.
 - **Certain hybrid constructions are also possible**, with some hardware execution as well as some software implementation.