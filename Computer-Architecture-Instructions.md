# Computer Architecture - Instructions
## 2.1 Introduction
- To demonstrate how easy it is to pick up other instruction sets, we will take a quick look at three other popular instruction sets:
1. **ARMv7** is similar to MIPS. More than `9 billion chips` with ARM processors were manufactured in `2011`, making it the `most popular` instruction set in the world.
2. The second example is the **Intel x86**, which powers both the PC and the cloud of the PostPC era.
3. The third example is **ARMv8**, which extends the address size of the **ARMv7** from `32 bits to 64 bits`. Ironically, as we shall see, this `2013` instruction set is closer to MIPS than it is to ARMv7.\
&nbsp;
> Computer designers have a common goal:
>  - To find a language that makes it easy to build the hardware and the compiler.
>   - While maximizing the performance.
>   -  And minimizing cost and energy.

![enter image description here](https://lh3.googleusercontent.com/HDZFTbuZtQJDAwd5oshKY0SMZtz5xRGN0keiJVLzzRfmKa61pp7_dzFXGerUTOzetulNx1c4L3Rs)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/JTCcMVXUgrTVCWaXvj9sXOPcnnkAf5MuujCS7fStZvwkD_avSY5nr8CGChXqlz7n8XWEmF_bv4TD)

## 2.2 Operations of the Computer Hardware [Operations/control - categories of supported operations? flow instructions?]
> Every computer must be able to to perform arithmetic.
- This MIPS assembly language notation instructs the computer to add two variables b and c and to put their sum in a:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/KcpIe--8xpgbSfr7_f7uLoZqYOVGl33hgWmuSTl7pOvnoPV40iElZ4e_PKTTxjuWSY1mIKbT68Hz)\
&nbsp;
 - This notation is rigid in that each MIPS arithmetic instruction performs only `one operation` and must always have `exactly three variables`.
 - For example, suppose that we want to place the sum of four variables: b,c,d,e into variable a:\
&nbsp; 
![enter image description here](https://lh3.googleusercontent.com/Ywz6HR-u0x7b6UbrzadX0AGGZJ0dIBe_PvbLOLPT8hbMpwlUS42-sZorVL5Hsx-AJ9QP4X13nTvH)\
&nbsp;
- Requiring every instruction to have exactly three operands, no more and no less, conforms to the philosophy of `keeping the hardware simple`: hardware for a variable number of operands is `more complicated` than hardware for a fixed number.
- This situation illustrates the first of three underlying design principles of hardware design:
  1. *Design principle 1: Simplicity favors regularity*.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/WrnDAeHihZGq-y9A8risEH2q6Gz8lnrshgq3BGzkMho9QGAsxn7LP88sWsF7-V6ZbBBm23fGz7HE)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/1nVuMW5V-LbxpPrZOpUXENNicv7zXdiSzMFOJXS3SZg83a3nnLa86zvIyzdrhus4-HQsGvySXqX6)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/oQ5SQOq5SawcEt93aN9ayZEymadEMJZ595kTK9k9vfcApLV1KmmxgqTDGGJvbDXmzE35JBfaMb7o)\
&nbsp;
- **Elaboration:** To increase portability, Java was originally envisioned as relying on a `software interpreter`.
   - The instruction set of this interpreter is called ***Java Bytecodes***, which is quite different from the ***MIPS instruction set***.
   - To get performance close to the equivalent C program, Java systems typically compile Java bytecodes into the native instruction sets like MIPS.
   - Because this compilation is normally done much later than for C programs, such Java compilers are often called **`Just In Time (JIT) compilers`**.

## 2.3 Operands of the Computer Hardware
- Unlike computers in high-level languages, the operands of arithmetic instructions are restricted; they must be from a `limited number of special locations in hardware called registers`.
- Registers are **`primitives`** used in hardware design that are also visible to the programmer when the computer is completed, so you can think of registers as the bricks of computer construction.\
&nbsp;
- The size of a register in the MIPS architecture is 32 bits.
- Groups of 32 occur so frequently that they are given the name **word** in the MIPS architecture.\
&nbsp;
- One major difference between the variables of a programming language and registers is the `limited number of registers`, `typically 32` on current computers, like MIPS.
- Thus, continuing in out top-down, step-wise evolution of the symbolic representation of the MIPS language, in this section we have added that the three operands of the MIPS arithmetic instructions must each be chosen from one of the 32 bits registers.\
&nbsp;
 - The reason for the limit of 32 registers may be found in the second of our three underlying design principles:
   2. *Design Principle 2: Smaller is faster*.
     - A very large number of registers may increase the clock cycle time simply because its takes **`electronic signals longer when they must travel farther`**.
     - Guidelines such as "smaller is faster" are not `absolutes`; 31 registers may not be faster than 32.
     -  Yet, the truth behind such observations causes computer designers to take them seriously.\
 &nbsp;
  - Although we could simply write instructions using number for registers, from 0 to 31, the MIPS convention is to use **`two-character names following a dollar sign`** to represent a register.
  - For now, we will use $s0, $s1, ... for registers that correspond to variables in C and Java programs and $t0, $t1, ... for temporary registers needed to compile the program into MIPS instructions.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/95xucj64Qpf7qZp-1Bj9Fs6__QMtOiA14zras4qqWsJF9Dp83TXtt7siogLux1J8aqpbvFa9Ne9l)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/4VQ4e5eJOXjmBssqiwmGkCFK8LgXMPUcPFI7k0wj64zsaN89obFZF_2OABEKI4W5tkJUffig81YE)

### Memory Operands
- Programming languages have **simple variables** that contain  single data elements, as in these examples.
  - But they also have more **`complex data structures-arrays and structures`**.
  - These complex data structures can contain many more data elements than there are registers in a computer.
  - `How can a computer represent and access such large structures?`
  - The processor can keep only a small amount of data in registers, but computer memory contains billions of data structures.
  - Hence, data structures (arrays and structures) are kept in memory.\
&nbsp;
 - **Data Transfer Instructions:** MIPS must include instructions that transfer data between memory and registers.
 - To access a word in memory, the instruction must supply the **`memory address`**.
 - Memory is just a large, single-dimensional array, with the address acting as the index to that array, starting at 0.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/2a9IKNbsIPvLqFcTMwA9x3xbdzglfvZdZzjCm2zyY6lm7Oxu5vjmYh6ia895bfjOyvSWPEJb1O1e)\
&nbsp;
#### Load Word
 - The data transfer instruction that copies data from memory to a register is called ***load word/ lw***.
 - The format of that the load instruction is:
    - The name of the operation.
    - Followed by the register to be loaded.
    - Then a constant.
    - Register used to access memory.
    - **`The sum of the constant portion of the instruction and the contents of the second register forms the memory address`**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/X16px_1LZKcEgusXslcEv35mifkmM4kBk67lbsPg2mHTv_-pmE9gnMFo5zNzmnI1iXJZga7eobYG)\
&nbsp;
  ![enter image description here](https://lh3.googleusercontent.com/7t3nla8n6PIrRue8OD8fd2WVKDN2NGatAV86ggkpDfGl5-r0OZEkv9rHUhoE98mt-ePttej_yMVa)\
 &nbsp;
  - In addition to associating variables with registers, the compiler allocates data structures like arrays and structures to locations in memory.
  - The compiler can then place the proper starting address into the data transfer instruction.\
 &nbsp;
 #### Byte Addressing
  - Since 8-bit bytes are useful in many programs, virtually all architectures today address `individual bytes`.
  - Therefore, the address of a word matches the address of one of the 4 bytes within the word, and addresses of sequential words differ by 4.
  - In MIPS, words must start at addresses that are multiples of 4.
  - This requirement is called an **alignment restriction**, and many architectures have it.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/WBDIlWY5C6ZzOGHenHCMqc12ZYP-TV5fKbXjC826mDRQP9WhcdgYBWhB7GMNVIhSstaNclAfl0z9)\
&nbsp;
#### Big Endian and Little Endian
- Computers divide into those that use the address of the `leftmost` or **`"big end" byte`** as the `word address` versus those that use the `rightmost` or **`"little end" byte`** as the `word address`.
- MIPS is in the ***big endian camp***.
- Since the order matters only if you access the the identical data both as a word and as four bytes, few need to be aware of the endianess.\
&nbsp;
- Byte addressing also affects the array index.
- To get the proper byte address in the code above, ***`the offset to be added to the base register $s3 must be 4 x 8`*** , so that the load address will select A[8] and not A[8/4].\
&nbsp;
#### Store Word
- The instruction complementary to load is traditionally called ***store word/ sw***.
- It copies data from a register to memory.
- The format of a store is similar to that of load:
   -  The name of the operation.
   - Followed by the register to be stored.
   - Then offset to select the array element.
   - And finally the base register.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/Uzf9y5njYPMpbV97qSG9DQ6JwTRrJRLTZUkLAqy5OlgCCKWKNctvvKlIc1-4tNqBea6En7AktV5z)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/AJvWddjGuACjeLuUPZBQq9B5HQw8LV1K7Kj14EL92j7lWph7S-O-UmlUEiEjn7ElOXb_bHcCGGQV)\
&nbsp;
### Hardware/ Software Interface
- Many programs have more variables than computers have registers.
- Consequently, the compiler tries to keep the **most frequently used variables** in `registers` and `places` the `rest in memory`, using loads and stores to move variables between registers and memory.
- The process of putting less commonly used variables (or those needed later) into memory is called ***`spilling registers.`*** \
&nbsp;
 - The hardware principle relating size and speed suggests that memory must be slower than register, since there are fewer registers.
 - This is indeed the case; data accesses are faster if data is in registers instead of memory.\
 &nbsp;
 - A MIPS arithmetic instruction can read two registers, operate on them, and write the result.
 - A MIPS data transfer instruction only reads one operand and writes one operand, without operating on it.
 - Thus, registers take less time to access **and** have higher throughput than memory, making data in registers both faster to access and simpler to use.
 - Accessing registers also uses `less energy` than accessing memory.
 - To achieve highest performance and conserve energy, an instruction set architecture must have a **`sufficient number of registers`**, and **`compilers must use registers sufficiently`**.

### Constants or Immediate Operands
> Many times a program will use a `constant` in an operation-for example, incrementing an index to point to the next element of the array.

> In fact, `more than half of the MIPS arithmetic instructions` have a constant as an `operand` when running the `SPEC CPU2006 benchmarks`.

- This quick add instruction with one constant operand is called ***add immediate or addi***.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/yc8x_19Jn6Fzo1rjmLSqKnjnL1iRBGVF10cEs9R1TdSh1Sy7VlvMGPs6L1tR50yA9ZkeJWAgHGYK)\
&nbsp;
 - Constant operands occur frequently, and by including constants inside arithmetic instructions, operations are much faster and use less energy than if constants were loaded from memory.\
&nbsp;
- The constant zero has another role, which is to simplify the instructions set by offering useful variations.
- For example, the `move operation` is just an add instruction where one operand is zero.
- Hence, MIPS dedicates a register (**$zero**) to be hardwired to the value zero (As you might expect, it is register number 0).
- Using `frequency` to justify the `inclusion of constants` is another example of the great idea of making the **common-case fast**. \
&nbsp;
 ##### Check Yourself
 - Given the importance of registers, what is the rate of increase in the number of registers in a chip over time?
    1. `Very fast:` they increase in as fast as Moore's law, which predicts doubling the number of transistors on a chip every 18 months.
    2. `Very slow:` Since programs are usually distributed in the language of the computer; there is inertia in instruction set architecture, and so the number of registers increases only as fast as new instruction sets become viable.

##### Elaborations

    Elaboration 1

- Although the MIPS registers in this book are 32 bit wide, there is a 64-bit version of the MIPS instruction set with 32 64-bit registers.
- To keep them straight, they are officially called MIPS-32 and MIPS-64.
- In this chapter, we use a subset of MIPS-32.
***

    Elaboration 2
  - The MIPS offset plus base register addressing is an excellent match to structures as well as arrays, since the register can point to the beginning of the structure and the offset can select the desired element.

***

    Elaboration 3
  - Since MIPS supports negative constants, there is no need for subtract immediate in MIPS.

## RISC vs CISC
### RISC (Reduced Instruction Set Computer)
1. Simplicity = Regularity
   - Fixed size instruction.
   - 3 Register operands in every arithmetic operation.
   - Register fields at the same place in every instruction format.
2. Smaller is faster. 
   - A small number of registers.
3. Try to make the common case fast: 
   - Most procedures can be satisfied with up to 4 arguments.
   - 2 registers for a return value.
   - 8 saved registers.
   - 10 temporary registers without every going to memory.
4. Good design = good comprises.
   - Keep all the instructions at the same length, thereby requiring different kinds of instructions formats for different kinds of instructions.

### CISC Philosophy (Complex Instruction Set Computer)
- Each instruction can execute **several** low-level operations such as:
   - A load from memory.
   - An arithmetic operation.
   - And a memory store.

#### Advantages
- Supports higher-level languages.
- Smaller program sizes.
- Fewer calls to main memory.
- Less RAM needed.

#### Disadvantages
  - Greater overhead in decoding instructions, therefore slowdown of execution.
  - Designing the chip is complex.
  - Harder to use register efficiently.
  - Higher power consumption.
  - Many specialized instructions aren't used frequently enough to justify their existence -- approximately 20% of the available instructions are used in a typical program.

## 2.5 Representing Instructions in the Computer
- Instructions are kept in the computer as a series of high and low electronic signals and may be represented as number.
- In fact, each piece of an instruction can be considered as an **`individual numbers`**, and placing these numbers side by side forms the instruction.\
&nbsp;
 - Since registers are referred to in instructions, there must be a convention to **map register names into numbers**.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/WwNHd9FXyP5NxHMQ1iybx8wTKBELLaFFJSPJfAh4ALEWD4CDT53lNtXrIef29cpQO7bnO2NJ36Th)\
 &nbsp;
 - The layout of this instruction is called the **`instruction format`**.
 - As you can see from counting the number of bits, this MIPS instruction takes exactly 32 bits-the same size as a data word.
   - In keeping with our design principle that `simplicity favors regularity`, all `MIPS instructions are 32 bits long`.
   - To distinguish it from assembly language, we call the numeric version of instructions **machine language** and a sequence of such instructions **machine code**.

#### Conversion from Hexadecimal to Binary
![enter image description here](https://lh3.googleusercontent.com/ffjFztoRdVBYUEi7Wfoj-GKV72K-M2VL2tdGH4hpR-ks05Rur46uzGb4O7VM05_wwuBWkFnMnxtF)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/aKgz45W_9L1W2kXffDabv7svTA9ZIHZq3nkWYxg4fUUGqzShaPcYOVQ-7JnQ6_EM_EBsWLJ4Mj07)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Y8IUOSRDxHbmyUtLclUQeUWVUf5hbuAyvw5OtoWlACSuKZOWY45ZPPl1r8qxzB4c8TqVLR60aivw)

### MIPS Fields
#### R-format (Register Format)
![enter image description here](https://lh3.googleusercontent.com/HaVWLjl-ZtUp4ClQ47K_gy1h_cw1dEhSkr_WWA1MlmsKBOD6wOPa6brmvtS3sDxayrbgWa2x7Tzk)
 - **op**: Basic operation of the instruction, traditionally called the **`opcode`**.
 - **rs**: The first register source operand.
 - **rt**: The second register operand.
 - **rd**: The register destination operand. It gets the result of the operation.
 - **shamt**: Shift Amount. 
 - **funct**: Function. This field, often called the *function code*, selects the specific variant of the operation in the op field.\
&nbsp;
> A problem occurs when an instruction needs longer fields than those shown above.
 - For example, the load word instruction must specify two registers and a constant.
     - If the address were to use one of the 5-bit fields in the format above, the constant within the load word instruction would be **`limited to 32`**.
     - This constant is used to select elements from arrays or data structures, and it often needs to be much larger than 32.
     - This 5-bit is too small to be useful. 

#### I-format (Instruction Format)
- Used for immediate and data transfer instructions.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/x5qOJPQfaCxzX1UuKFLAoL1bkqXBfIPEY8n9T4OBSRJ7ajgHSaJSgYe6OECdLvWONL5j0YJIpuKV)\
&nbsp;
 - The  16-bit address means a load word instruction can load any word within a region of `32,768 bytes` of the address in the base register `rs`.
 - Similarly, add immediate is limited to constants no larger than `+-2^15`.\
&nbsp;
 - The formats are distinguished by the values in the opcode.
 - Each format is assigned a distinct set of values in the first field (op) so that the hardware knows whether to treat the last half of the instruction as three fields (R type) or as a single field (I-type).\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/A7BvhPVRyVNv9-dBolvBeFTI1ar2APGOZVo9b9IRwnrKAB6bAeVhR4zvg1BGKIzEhajpDL_1CHjR)

## 2.6 Instructions for Making Decisions
### Equality
- The first instruction is:
> beq register1, register2, L1
- The **mnemonic beq** stands for *branch if equal*.
   - The instructions means: `go to the statement labelled L1 if the value in register1 equals the value in register2`.
- The second instructions is:
> bne register1, register2, L1
- The **mnemonic bne** stands for *branch if not equal*.
   - The instructions means: `go to the statement labeled L1 if the value in register1 does not equal the value in register2`.\
&nbsp;
> These two instructions are traditionally called **conditional branches**.

#### Example
![enter image description here](https://lh3.googleusercontent.com/yiL75xvqB-6Frczrm0OszGnTy7nSHYkLtHww__xWcyewYhq18qh0B75V4n5OPc_gHIIFTW62ukll)
![enter image description here](https://lh3.googleusercontent.com/tmDL4mvmbIAeDHRmU_yEILJWjHLeg9_TuF_APcIgU5FSWmRZ4XMHTAOSTnznDRHR7Ss6Ogv3Sw36)
![enter image description here](https://lh3.googleusercontent.com/Z1Ulc-RQhnzdo0ropcqGFCUumvWyPLhAN4tNsGXRiZ4T8qw0VuL99HK8wGL05ttztYfP2LJsFogq)

- Notice that the assembler relieves the **`compiler`** and the **`assembly language`** programmer from tedium of calculating *`addresses for branches`*, just as it does for calculating data addresses for loads and stores.
- **<u>Note:</u>** Compilers frequently create branches and labels where they do not appear in the programming language. Avoiding the burden of writing explicit labels and branches is one benefit of writing in high-level programming languages and is a reason reading coding is faster at that level.

### Loops
#### Example
![enter image description here](https://lh3.googleusercontent.com/5edmFk-itz7UyzXtgh_LMFDvIWpvgk9UNP2MPh5BNg8vjzjODWBCNB1bWiuQN--7-HUcj54znIJV)
![enter image description here](https://lh3.googleusercontent.com/WsC1K-gVzCVsLx1h7Q3en7UE07xnXef0dbVYutMI2OeljI60ufONWMUB7ATfxidVosiKnHLsTybG)

- **Basic blocks:** such sequences of instructions that are so fundamental to compiling.
   - They are a sequence of instructions without branches, except possibly at the *end*.
   - And without `branch targets` or `branch labels`, except possibly at the *beginning*.
   - One of the first early phases of compilation is breaking the program into basic blocks.

### Comparison
- Such comparisons are accomplished in MIPS assembly language with an instruction that:
   1. Compares two registers.
   2. Sets a third register to 1 if the first is less than the second; `otherwise, it is set to 0`.
> slt $t0, $s3, $s4 // $t0 = 1 if $s3 < $s4
- Constants operands are popular in comparisons, so there is an immediate version of the set on less than instruction.
- To test if register $s2 is less than the constant 10, we can just write:
> slti $t0, $s2, 10 // $t0 = 1 if $s2 < 10






