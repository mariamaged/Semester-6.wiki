Computer Architecture Chapter 1
Computer Architecture Chapter 1
# Computer Architecture - Introduction
- **Program:** A sequence of instructions describing how to perform a certain task.
- The `electronic circuits` of each computer can **`recognize`** and directly **`execute`** a `limited set of simple instructions` into which all its programs must be converted before they can be executed.\
&nbsp;
- **Machine language:** together, a computer's primitive instructions form a language in which people can communicate with the computer.
- People designing a computer try to make the primitive instructions as simple as possible consistent with the computer's intended use and performance requirements, in order to **`reduce the complexity`** and **`cost of the electronics needed`**.

## 1.1 Structured Computer Organization
### 1.1.1 Languages, Levels, and Virtual Machines
> Taken together, these new instructions also form a language, which we will call **L1**, just as the built-in machine instructions form a language **L0**.
- Executing a program in L1:
  - **Translation:** 
     - First replace each instruction in it by an equivalent sequence of instructions in **L0**. 
     - The resulting program consists entirely of L0 instructions.
     - The computer then executes the new L0 program instead of the old L1 program.
  - **Interpretation:** 
    - Write a program in L0 that takes program in L1 as `input data`.
    - Carries them out by examining each instruction in turn and executing the equivalent sequence of L0 instructions directly.
    - Executed by an **interpreter**.

#### Hypothetical Computer (Virtual Machine)
 - Let us call the virtual machine whose machine language is L0, M0.
 - Let us call the virtual machine whose machine language is L1, M1.
 - If such a machine M1 could be **`constructed cheaply enough`**, there would be no need for for having language L0 or a machine that executed programs in L0 at all.
 - People could simply write their programs in L1 and have the computer execute them directly.
 - These programs can be either interpreted or translated by a program written in L0 itself that can be directly executed by the existing computer.\
 &nbsp;
  - To make translation or interpretation **practical**, the languages L0 and L1 **must not be too different**.\
 &nbsp;
  - Each language uses its predecessor as a basis, so we may view a computer using this technique as a series of **layers** or **levels**.\
 &nbsp;
  - A machine with C or C++ or Java as its machine language would be complex indeed but could be built using today's technology.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/2nzBTBbc4DS7Bav98t5ogg9gwvhuA1m3YUNAKN06pW-ebZW5rpLLijLL9z7ReYi8hsrXnQUcvJG_)

### 1.1.2 Contemporary Multilevel machines 
![enter image description here](https://lh3.googleusercontent.com/Dxf52Q2rEFl8q7ec_PcUE97bFc3Pr9H_f4GSXggOFoYKuKSfvdzkONQb5mklCUazKdddpsgHL4BU)
 - **Level 0 [Digital Logic Level] :** machine's true hardware. 
   - Its circuits carry out the machine language programs of level 1.
   - Although built from analog components, such as `transistors`, gates can be accurately modeled as digital devices.
   - Each gate has one or more digital inputs (signals representing 0 or 1).
   - And computes as output some simple function of these inputs, such as AND, OR.
   - A small number of gates can be combined to form a 1-bit memory, which can store a 1 or 0.
   - The 1-bit memories can be combined in groups of (for example) 16, 32, or 64 to form **registers**.
   - Gates can also be combined to form the main computing engine itself. 
 - **Level 1 [Microarchitecture Level]** 
     - We see a collection of (typically) `8 to 32 registers` that form a `local memory`.
     - A **`circuit`** called **`Arithmetic Logic Unit`**, which is capable of performing `simple arithmetic operation`.
     - The registers are connected to the ALU to form a **data path**, over the data flow.
     - The basic operation of the data path consists of selecting one or two registers, having the ALU operate on them (for example, adding them together), and storing the result back in some register.
     - On some machines, the operation of the data path is **controlled** by a **program** called a **microprogram**.
          - On machines with software control of the data path, the microprogram is an interpreter for the instructions at level 2.
       - It fetches, examines, and executes instructions one by one, using the data path to do.
       - For example, for an **ADD** instruction, the instruction would be fetched, its operands located, and brought from registers, the sum computed by the ALU, and finally the result routed back to the place it belongs.
     - On other machines, the data path is **controlled** directly by the **hardware**.
       - On a machine with hardwired control of the data path, similar steps would be take place, but without an `explicit stored program` to `control the interpretation of the level 2 instructions`.
 - **Level 2:** Instruction Set Architecture (ISA level).
    - Every computer manufacturer publishes a manual for each of the computers it sells: entitled **"Machine Language Reference Manual"** or **"Principles of Operation of the Western Wombat Model 100X computer"**.
    - When they describe the machine's instruction set, they are in fact describing the instructions carried out interpretively by the microprogram or hardware execution circuits.
    - If a computer manufacturer provides two interpreters for one of its machines, interpreting two different ISA levels, it will need to provide two "machine language" reference manuals, one for each interpreter.
Computer Architecture - Introduction
Program: A sequence of instructions describing how to perform a certain task.
The electronic circuits of each computer can recognize and directly execute a limited set of simple instructions into which all its programs must be converted before they can be executed.
 
Machine language: together, a computer’s primitive instructions form a language in which people can communicate with the computer.
People designing a computer try to make the primitive instructions as simple as possible consistent with the computer’s intended use and performance requirements, in order to reduce the complexity and cost of the electronics needed.
1.1 Structured Computer Organization
1.1.1 Languages, Levels, and Virtual Machines
Taken together, these new instructions also form a language, which we will call L1, just as the built-in machine instructions form a language L0.

Executing a program in L1:
Translation:
First replace each instruction in it by an equivalent sequence of instructions in L0.
The resulting program consists entirely of L0 instructions.
The computer then executes the new L0 program instead of the old L1 program.
Interpretation:
Write a program in L0 that takes program in L1 as input data.
Carries them out by examining each instruction in turn and executing the equivalent sequence of L0 instructions directly.
Executed by an interpreter.
Hypothetical Computer (Virtual Machine)
Let us call the virtual machine whose machine language is L0, M0.
Let us call the virtual machine whose machine language is L1, M1.
If such a machine M1 could be constructed cheaply enough, there would be no need for for having language L0 or a machine that executed programs in L0 at all.
People could simply write their programs in L1 and have the computer execute them directly.
These programs can be either interpreted or translated by a program written in L0 itself that can be directly executed by the existing computer.
 
To make translation or interpretation practical, the languages L0 and L1 must not be too different.
 
Each language uses its predecessor as a basis, so we may view a computer using this technique as a series of layers or levels.
 
A machine with C or C++ or Java as its machine language would be complex indeed but could be built using today’s technology.
 
enter image description here
1.1.2 Contemporary Multilevel machines
enter image description here

Level 0 [Digital Logic Level] : machine’s true hardware.
Its circuits carry out the machine language programs of level 1.
Although built from analog components, such as transistors, gates can be accurately modeled as digital devices.
Each gate has one or more digital inputs (signals representing 0 or 1).
And computes as output some simple function of these inputs, such as AND, OR.
A small number of gates can be combined to form a 1-bit memory, which can store a 1 or 0.
The 1-bit memories can be combined in groups of (for example) 16, 32, or 64 to form registers.
Gates can also be combined to form the main computing engine itself.
Level 1 [Microarchitecture Level]
We see a collection of (typically) 8 to 32 registers that form a local memory.
A circuit called Arithmetic Logic Unit, which is capable of performing simple arithmetic operation.
The registers are connected to the ALU to form a data path, over the data flow.
The basic operation of the data path consists of selecting one or two registers, having the ALU operate on them (for example, adding them together), and storing the result back in some register.
On some machines, the operation of the data path is controlled by a program called a microprogram.
On machines with software control of the data path, the microprogram is an interpreter for the instructions at level 2.
It fetches, examines, and executes instructions one by one, using the data path to do.
For example, for an ADD instruction, the instruction would be fetched, its operands located, and brought from registers, the sum computed by the ALU, and finally the result routed back to the place it belongs.
On other machines, the data path is controlled directly by the hardware.
On a machine with hardwired control of the data path, similar steps would be take place, but without an explicit stored program to control the interpretation of the level 2 instructions.
Level 2: Instruction Set Architecture (ISA level).
Every computer manufacturer publishes a manual for each of the computers it sells: entitled “Machine Language Reference Manual” or “Principles of Operation of the Western Wombat Model 100X computer”.
When they describe the machine’s instruction set, they are in fact describing the instructions carried out interpretively by the microprogram or hardware execution circuits.
If a computer manufacturer provides two interpreters for one of its machines, interpreting two different ISA levels, it will need to provide two “machine language” reference manuals, one for each interpreter.