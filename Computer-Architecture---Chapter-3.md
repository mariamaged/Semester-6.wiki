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
 - **Two registers** `feed` into two ALU input registers, labelled A in the figure.
    - These registers hold the ALU input while the ALU is performing some computation.
 - The ALU itself performs addition, subtraction, and other simple operations on its inputs, thus yielding a result in the **output register**.
    - This output register can be stored back into the register.