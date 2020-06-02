# Computer Architecture - The Processor
## 4.1 Introduction
### An Overview of the Implementation
- For every instruction, the first two steps are identical:
  1. Send the *program counter* (PC) to the memory that contains the code and fetch the instruction from that memory.
  2. Red one or two registers, using *`fields of the instruction`* to select the *`registers to read`*. For the load word instruction, we need to read only one register, but most instructions require reading two registers.

## 4.2 Building a Datapath
- **Datapath element:** a **`unit`** used to operate on or hold data within a processor. 
   - In the MIPS implementation, the datapath elements include the 
      - Instruction and data memories.
      - The register file.
      - The ALU.
      - And adders.
- When we show the show the datapath elements, we will also show their **`control signals`**.\
&nbsp;
#### Step 1: Incrementing the Program Counter by 4
![enter image description here](https://lh3.googleusercontent.com/NwK2x4apqsW4ksot6heuLqshQEF0CweroMDSpIdh_hjh7GuoadwdJmUhP8HgN5Q-zamZb0WfJ4PH)
![enter image description here](https://lh3.googleusercontent.com/3dDDSdjmDGO_oUIM6qM2xgUAV6RHuwQGKC0JkuxzUFZRHh9kBs_nntbByt3BzYgNNfN1X40Aszy5)
- The adder is a **computational circuit** and can be built from the **ALU** simply by wiring the **control lines** so that the control always specifies an add operation.

#### Step 2: Reading the Registers
- Let's consider **R-format instruction**, **R-type instructions** or **arithmetic-logical instructions**.
   - They include: `ADD`, `SUB`, `AND`, `OR`, `SLT`.
- **<u>Register file:</u>** is a collection of registers in which any register can be read or written by specifying the number of the register in the file.
    - The register file contains the **`register state`** of the computer.
> R-format instructions have three register operands, so we will need to
> -  Read two data words.
> - Write one data word.

> <u>For each data word to be read from the registers</u>, we need an input to the register file that specifies the *register number* to be read and an output from the register file that will carry the value that been read by the registers.

> <u>To write a data word</u>, we will need two inputs: (1) one to specify the register number and (2) one to supply the *data* to be written into the register.
> > Writes are controlled by the **`write control`** which must be asserted for a write to occur at the clock edge.

> Thus, overall, we need a total of four inputs (three register numbers and data) and two outputs (both for data).

![enter image description here](https://lh3.googleusercontent.com/Kv_mk0oD32jFvpOuCEPcyOLeseV4atEzxQ1PuU4KIBg8DBL3Yr8gPk7ZPjgGP6cUP7S9IAon2ZFj)

#### Step 3: I-type Instructions
- **Sign extend:** to increase the size of a data item by replicating the `high-order sign bit` of the original data item in the high-order bits of the larger, destination data item.
- In addition, we will need a **`unit`** to **sign-extend** the 16-bit offset field in the instruction to a 32-bit signed value.
- The data memory must be written on store instructions; hence, data memory has:
    - Read and write control signals.
    - An address input.
    - An input for the data to be written into memory.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/k7RjMyJLX-z1Hgp9eCfCeSsh15_K3zIlyyOSOHVBpo-Y0OzHiLwzb_5PL7P58GczMnEsERSJUjRH)

#### Step 4: Conditional Branch: beq
- The beq instruction has three operands:
   - Two registers that are compared for equality.
   - A 16-bit offset used to compute the **`branch target address`**. relative to the branch instruction address.
- To implement this instruction, we must compute the branch target address by `adding the sign-extended offset field of the instruction to the PC`.
> The target branch address computation
- The instruction set states that the base for the branch address calculation is the address of the instruction following the branch.
   - Since we compute **PC + 4** (the address of the next instruction) in the instruction fetch datapath, it is easy to use this value as the base for computing the branch address.
- The architecture also states that the **`offset field`** is **`shifted left`** 2 bits so that it is a word offset; this shift increases the effective range of the offset field by a factor of 4.\
&nbsp;
> <u> Branch is not taken:</u> the two register operands are not equal, and the incremented PC should replace the current PC.

> <u> Branch is taken:</u> the branch target address becomes the new PC.  

> The comparison calculation
- We can send the two register operands to the ALU with the **`control`** set to do a **`subtract`**.  
   - If the Zero signal out of the ALU unit is asserted, we know that the two values are equal.

#### Step 4: Unconditional branch: jump
- It operates by replacing the lower 28 bits of the PC with the lower 26 bits of the instruction shifted left by 2 bits.
- Simply concatenating **00** to the jump offset accomplishes this shift.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/u31x0Nd-AyxVsLGAxMO4URgFsfRB7wfgdieKkO4qROkS-YT7ypN3QNVrSAMyM37TB2HG_EF5RHcB)

### Creating a Single Datapath
- This simple datapath will attempt to execute all instructions in ***one clock cycle***.
   - This means that no datapath resource can be used **`more than once per instruction`**, so any element needed more than once must be **`duplicated`**.

> To share a datapath element between two different instruction classes, we may need to allow multiple connections to the input of an element, using a `multiplexor` and `control signal` to select among the multiple inputs.

![enter image description here](https://lh3.googleusercontent.com/BoGw_TAkTPxN00tTMOpOXGIujzpu-5EoQCUeWFCkQWcnsPjgEwJ8HkkvV5zeDilMDCX5Oa5rh_I0)
![enter image description here](https://lh3.googleusercontent.com/t1_sMWqIxm05UFwLs4Gh2zq0gZHfR9Dt6MN8pwU2wfr_S21zylELStt1XgcyuWyy2u70HdeA59jH)
![enter image description here](https://lh3.googleusercontent.com/K06jnA2KF4fENdzoHjbYg1rwC336pxed0Sq_6SXCDgoc4022XId-gOlsZnGrSyV44nPWEAlantTo) 

## 4.4 A Simple Implementation Scheme
### The ALU Control
![enter image description here](https://lh3.googleusercontent.com/I3u4hinISPoNPb4miSy4f4Eq6gKBhzTA_0e-YOMpkc1uBepuQc12fN7xnC1kVEOYe32LeVzerwvb)

- Depending on the instruction class, the ALU will need to perform one of these first five instructions.
- **<u>For load word and store word instructions</u>** , we use the ALU to compute the memory address by addition.
- **<u> For the R-type instructions</u>**, the ALU needs to perform one of the five actions (AND, OR, subtract, add or set on less than), depending on the value of the `6-bit funct` (or function) field in the low-order bits of the instruction.
- **<u>For branch equal</u>**, the ALU must perform a subtraction.
