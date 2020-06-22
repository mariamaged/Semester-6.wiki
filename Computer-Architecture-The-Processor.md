# Computer Architecture - The Processor
## 4.1 Introduction
### An Overview of the Implementation
- For every instruction, the first two steps are identical:
  1. Send the *program counter* (PC) to the memory that contains the code and fetch the instruction from that memory.
  2. Read one or two registers, using *`fields of the instruction`* to select the *`registers to read`*. 
     - For the load word instruction, we need to read only one register, but most instructions require reading two or more registers.


## 4.2 Logic Design Conventions
- The **datapath elements** in the MIPS implementation consist of two different types of **logic elements**:
  1. Elements that operate on **data values**.
     - These elements are all `combinational`, which means that their outputs depend only on the current inputs.
     -  Given the same input, a combinational element always produces the same output.
     - The **`ALU`** is an example because it has no internal storage.
  2. Elements that contain **state**.
     - These elements are all `state elements`, because, if we pulled the power plug on the computer, we could restart it accurately by loading the state elements with the values they contained before we pulled the plug.
      - The **`instruction, data memories and registers`** are examples.
      - A state element has at ***least two inputs and one output***.
      - The <u>required inputs</u> are the (1) `data value to be written` into the element and the (2) `clock` which determines when the data value is written.
      - The <u>output</u> from a state element provides the `data value that was written` in an earlier clock cycle.
      - For registers and memories, the clock is used to determine when the state element should be written.
      - A state element can be read at any time.

### Clocking Methodology
- A **clocking methodology** defines when signals can be read and when they can be written.
> It is important to specify the timing of reads and writes, because if a signal is written at the same time it is read, the value of the read could correspond to the (1) `old value`, (2) `the newly written value`, (3) `or even some mix of the two`.
> > A clocking methodology is designed to make hardware ***predictable***.
- For ***simplicity***, we will assume an ***edge-triggered*** clocking methodology.
  - It means that any values stored in a sequential logic element are updated only on ***clock edge***, `which is a quick transition from low to high or vice versa`. 
- Because only state elements can store a data value, any collection of combinational logic must have its `inputs` come from a `set of state elements` and `outputs` written into a `set of state elements`.
  - <u>Inputs</u>: values that were written in a previous clock cycle.
  - <u>Outputs</u>: values that can be used in a following clock cycle.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/fHndSOPezRToawJkx6nce3ZmRh33HdZWroQQPXfXqrcdZGqcFRuHT71TBE5-xpECd0cPYnNcpzPg)
> The time necessary for the signals to reach state element 2 defines the length of the clock cycle.
- If a state element is not updated on every clock, then an explicit **write control signal** is required.
- Both the clock signal and the write control are inputs, and the state element is changed only when the (1) write control signal is **asserted** and (2) a clock signal occurs.

## 4.3 Building a Datapath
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
- The adder is a **combinational circuit** and can be built from the **ALU** simply by wiring the **control lines** so that the control always specifies an add operation.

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
- In addition, we will need a **unit** to **`sign-extend`** the `16-bit offset/constant` field in the instruction to a `32-bit signed value`.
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
   - This means that **`no datapath resource`** can be used **`more than once per instruction`**, so any element needed more than once must be **`duplicated`**.

> To share a datapath element between two different instruction classes, we may need to allow multiple connections to the input of an element, using a `multiplexor` and `control signal` to select among the multiple inputs.

![enter image description here](https://lh3.googleusercontent.com/BoGw_TAkTPxN00tTMOpOXGIujzpu-5EoQCUeWFCkQWcnsPjgEwJ8HkkvV5zeDilMDCX5Oa5rh_I0)
![enter image description here](https://lh3.googleusercontent.com/t1_sMWqIxm05UFwLs4Gh2zq0gZHfR9Dt6MN8pwU2wfr_S21zylELStt1XgcyuWyy2u70HdeA59jH)
![enter image description here](https://lh3.googleusercontent.com/K06jnA2KF4fENdzoHjbYg1rwC336pxed0Sq_6SXCDgoc4022XId-gOlsZnGrSyV44nPWEAlantTo) 

## 4.4 A Simple Implementation Scheme
### The ALU Control
![enter image description here](https://lh3.googleusercontent.com/I3u4hinISPoNPb4miSy4f4Eq6gKBhzTA_0e-YOMpkc1uBepuQc12fN7xnC1kVEOYe32LeVzerwvb)

- Depending on the instruction class, the ALU will need to perform one of these first five instructions.
- **<u>For load word and store word instructions</u>** , we use the ALU to compute the memory address by `addition`.
- **<u> For the R-type instructions</u>**, the ALU needs to perform one of the five actions (AND, OR, subtract, add or set on less than), depending on the value of the `6-bit funct` (or function) field in the low-order bits of the instruction.
- **<u>For branch equal</u>**, the ALU must perform a `subtraction`.\
&nbsp;
- We can generate the **4-bit ALU control input** using a small control unit that takes as inputs the **`function field of the instruction`** and a **`2-bit control field called ALUOp`**.
  - Data transfer instructions take ALUOp: `add (00)`.
  - Conditional branches take ALUOp: `sub (01)`.
  - R-type/R-format instructions take: `determined by the operation encoded in funct field (10)`.\
&nbsp;
> This style of using multiple levels of **decoding**- that is the **main control unit** generates the ALUOp bits, which are then used as inputs the **ALU control** that generates the actual signals to control the ALU unit - is a common implementation.
- <u>Advantage 1:</u> This can reduce the size of the main control unit.
- <u>Advantage 2:</u> This increases the speed of the main control unit.
  - Such optimizations are important, since the speed of the control unit is often critical to clock cycle time.

#### *Truth Table*
![enter image description here](https://lh3.googleusercontent.com/aEhzT4XUT74IujQF-JEqtglJnavh2xMDRwArQjemwMx27hwDW0jX7zrVM42HBCqfU0IIu-59hazr)
> Since the truth table is `very large (256 entries)` and we don't care about the value of the ALU control for many of these input combinations, we show only the truth table entries for which the ALU control must have a specific value.

#### Designing the Main Control Unit
![enter image description here](https://lh3.googleusercontent.com/V0XloNQqXyNrjuVIeDjkcVmmvUrLn6NAkas3LJZM9UEyyeTSsc2KF4FeeuQtm7YuK4Q6OrrOtq9w)
- There are several major observations about this instruction format that we will rely on:
  - **The op field** is the called the **opcode** and is always contained in **bits 31:26**. We will refer to this as **Op[5:0]**.
  - The two registers to be read are always specified by the **`rs`** and **`rt`** fields, at positions **`25:21`** and **`20:16`**. This is true for R-type instructions, branch equal, and store.
  - The base register for load and store instructions is always in bit positions **`25:21`** (rs).
  - The 16-bit offset for branch equal, load and store is always in positions **`15:0`**.
  - The destination register is in one of two places. 
      - For a load, it is in bit positions **`20:16 (rt)`**.
      - While for an R-type instruction, it is in bit positions **`15:11 (rd)`**.
      - Thus, we will to add a multiplexor to select which field of the instruction is used to indicate the register number to be written.

> ***Simplicity favors regularity pays off here in specifying control.***
#### *Adding ALU Control and RegDst*
![enter image description here](https://lh3.googleusercontent.com/WcmQQBtZ7mzpFx9n7hhSeWTQS70N_jgiSTdesMPKKEVF6KUx8XWI1-ckl-zblqntI-I-Kvul4bqh)
#### *The Nine Control Signals*
![enter image description here](https://lh3.googleusercontent.com/YsGTcE0jvg3pb96cMJ8lHZR71mf1TWAGMYVxgmX3NCcWeqW8BcLnO62UP0U4y8-Ul6KoSiWk1Mct)
- **<u>The main control unit</u>:** can set all but one of the control signals based ***`solely`*** on the ***`opcode`*** of the instruction.
  - The exception is **PCSrc**.
  - That control line should be *asserted* if 
     - (1) The instruction is *branch on equal* (a decision that the control unit can make).
     - (2) The Zero output of the ALU, which is used for equality comparison, is asserted.
     - To generate the PCSrc signal, we will need to **AND together** a signal from the control unit, which we call **Branch**, with the **Zero signal** out of the ALU.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/odJSohl-i7WL5iFocmkdJKkggaQuDMTEETf8M9vxEJp1Yj1I_yvY_-X917JbFpVK4Yy76by_F9my)
![enter image description here](https://lh3.googleusercontent.com/Ys9biP6kUFJg4I3t-X3LJIKLEq13c70Ux11WrF6MZl8063Ii9lyqt7liiTSIZy7DJHQQt9d9pr0H)

#### *Operation of the Datapath*

    R-type/ R-format
![enter image description here](https://lh3.googleusercontent.com/x0bxZxHuopGJlsgRrpxtwmcQqauYQn39t7mjx_Ib3SnQgvwZGoNn_84UfSwi2q3syeX2j8UasdDN)
- Instruction: **add \$t1,\$t2,\$t3**.
1. The instruction is fetched from the instruction memory, and the PC is incremented.
2. Two registers, **\$t2** and **\$t3**, are read from the register file; also, the main control unit computes the control lines during this step.
3. The ALU operates on the data read from the register file, using the function code (bits 5:0, which is the funct field, of the instruction) to generate the ALU function.
4. The result from the ALU is written into the register file using bits 15:11 of the instruction to select the destination register ($t1).
***

    Load Word
![enter image description here](https://lh3.googleusercontent.com/xVQ5iysgXI6LnQ67sOMk74Egr555O2tn_Se_glL_pCf3IwvaqEuBkfiaK9Lei34L-5eIq299MHXh)
- Instruction: **lw \$t1, offset(\$t2)**
5. The instruction is fetched from the instruction memory, and the PC is incremented.
6. The register **\$t2** is read from the register file; 
7. The ALU computes the value of the sum of the value read from the register file and the sign-extended, lower 16 bits of the instruction (16 bit).
8. The sum from the ALU is used as the address for the data memory.
9. The data from the memory unit is written into the register file; the register destination is given by bits 20:16 of the instruction (**\$t1**).
***

    Branch on equal
![enter image description here](https://lh3.googleusercontent.com/p5D8Z68PnsyS8eFffCtp-uXgD3prLXEI3kW-Hu0TqNVw37AgO9Mdd94ss_YixKOyO_yVoJNFv1NS)
- Instruction: **beq \$t1, \$t2, offset**.
1. The instruction is fetched from the instruction memory, and the PC is incremented.
11. Two register, (**\$t1** and **\$t2**), are read from the register file.
12. The ALU performs a subtract on the data values read from the register file. The value of PC + 4 is added to the sign-extended, lower 16 bits of the instruction (offset) shifted left by two; the result is the branch target address.
13. The Zero result from the ALU is used to decide which adder result to store into the PC.

 

## 4.5 An Overview of Pipelining
- **Pipelining** is an **implementation technique** in which `multiple instructions` are `overlapped in execution`.
- At this point all steps - called ***stages*** in pipelining - are operating ***concurrently***.
- As long as we have separate resources for each stage, we can pipeline the tasks.
- If:
   - All the stages take about the same amount of time.
   - There is enough work to do, then the speed-up due to pipelining is equal to the ***number of stages*** in the pipeline.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/eZ4ziisRaCy2NU3IFMjYGFnEO-xaNocSvxM_qibL9d-H1qcmuUQet3xGworIbD4DFQYzxwCObgR3)
> 20 loads would take about 5 times as long as 1 load, while 20 loads of sequential laundry takes 20 times as long as 1 load.
> > Notice that at the beginning and end of workload in the pipelined versions in this figure, the pipeline is not completely full; this `start up` and `wind down` affects performance when the number of tasks is not large compared to the number of stages in the pipelines.
- MIPS instructions classically take five steps:
   1. Fetch instructions from memory.
   2. Read registers while decoding the instruction. The regular format of MIPS instruction allows reading and decoding to occur simultaneously.
   3. Execute the operation or calculate an address.
   4. Access an operand in data memory.
   5. Write the result into the register.

### Example
![enter image description here](https://lh3.googleusercontent.com/kSKtn8yxLLhdFPpeOJkqCjHeXyeOAX7I-w1znDf-54GZje7jcGzVP5tKZIYc04mt1SIy5Zetixte)
![enter image description here](https://lh3.googleusercontent.com/VG_rZiNeRXK_Rz-XI1OILYBz38stArjsyc0jxhgEmOpO8lyU2VFVxPMUS2-zmMxlgydJRfXLnxcf)
![enter image description here](https://lh3.googleusercontent.com/D5eNx23J4icMmpTBswLHquW_LM_vASSEiRBpIw3TxAMYKe7kBmroaWSP1hXWnwHdqmYZUVcvFRfU)
![enter image description here](https://lh3.googleusercontent.com/rERI-qj1zkNMhnNVvgk4wQJgQjFNwXr1qLF0yFT5J7Bpz76aFUkoPUlvYNfFtWGgy4PtgFXs2NZu)
- Moreover, even our claim of **fourfold** improvement for our example is not reflected in the total execution time for the three instructions.
   - `It's 1400 ps vs 2400 ps`.
   - Of course, this is because the **`number of instructions`** is **`not large`**.
   - We could extend the previous figure to 1,000,003 instructions.
   -  <u>In the pipelined example</u>: We could add 1,000,00 instructions; each instruction adds 200ps to the total execution time.
      -  The total execution time would be 1,000,000 x 200 = 1,400 = 200,001,400 ps.
   - <u> In the non-pipelined example</u>: We would add 1,000,000 instructions, each taking 800 ps.
     - The total execution time would be 1,000,000 x 800 + 2,400 = 800,002,400 ps.
   - Under these conditions, the ratio of `total execution times` for real programs on nonpipelined to pipelined processors is close to the ratio of `times between instructions`.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/I6kJ4aQKpVDhGQUcFlqCDcK7_Of23ejrfeoDXnQ5vyQdV8zxorlABqCrW-b1BLZ46aJKift5hJA-)

> Pipelining improves performance by *increasing instruction throughput, as opposed to decreasing the execution time of an individual instruction*, but **instruction throughput** is the more important metric because real programs execute ***billions of instructions***.

![enter image description here](https://lh3.googleusercontent.com/1juTqDIh965jUeRLyL9vcWQ56SgHKTKEYqtFXaHQ3qqIx33mA6l0vLuFQR20CPt_ShBffmUZ9R0_)
## Pipeline Hazards
#### Hazards
- The first hazard is called a **`structural hazard`**.
  - It means that the hardware cannot support the `combination of instructions` that we want to `execute in the same clock cycle`.
  - Our carefully scheduled pipelined plans would then be <u>foiled</u>.
  - The **`MIPS instruction set`** was designed to be pipelined, making it fairly easy for designers to `avoid structural hazards` when designing a pipeline.
  - Suppose, however, that we had a **single memory** instead of **two memories**.
  - If the pipleine in figure 4.7 had a fourth instruction, we would see that in the same clock cycle the <u>first instruction</u> is `accessing data from memory` while the <u>fourth instruction</u> is `fetching an instruction from the same memory`.
  - Without two memories, our pipeline could have a structural hazard.

#### Data Hazard
- **Data hazards** occur when the pipeline must be stalled because `one step` must `wait` for `another` to `complete`.
> In a computer pipeline, data hazards arise from the <u>dependence</u> of one instruction on an earlier one that is still in the pipeline.
- Example:
   - add $s0, $t0, $t1
   - sub $t2, $s0, $t3
   - The add instruction doesn't write its result until the fifth stage, meaning that we would have to waste *three clock cycles* in the pipeline.

> Although we could rely on **compilers** to remove all such hazards, the results would not be satisfactory.
> > These dependences happen `just so often` and the `delay is just too long` to expect the compiler to rescue us from this dilemma. 
- Solution:
   - Is based on the observation that we don't need to wait for the instruction to complete before trying to resolve the data hazard.
   - For the code sequence sequence above, as soon as the ALU creates the sum for the add, we can supply it as an input for the subtract.
   - **`Adding extra hardware`** to retrieve the **`missing item early from the internal resources`** is called **forwarding** or **bypassing**.
   - Forwarding paths are valid only if the destination register is later in time than the source stage.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/UNaYyswTq2TbBNvm9J7pwBuDotMyXG7piRoAxmc7Zd0ANkitQtDpE8EuWsicPh0hcFCQi1dDoKfi)

- Forwarding cannot prevent all **pipeline stalls**.
- Example:
  - Suppose that the first instruction was a load of $s0 instead of an add.
  - The desired data would be available only *after* the <u>fourth stage</u> of the first instruction in the dependence, which is too late for the *input* of the third stage of $s0.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/Szwf4eRJNmTS61NovMXPbYRASxfVMuuJwKfdh5ZMDaJysX1R_dXc3gt07E9Bly9uQvORRwDKE2ns)

> Hence, even with forwarding, we would have to `stall one stage` for a **load-use** data hazard.

#### *Avoiding Pipelining Stalls*
![enter image description here](https://lh3.googleusercontent.com/HcdiGvNtzuSVwzxVfSB0fG8ViRqLqchTVReLgsKWvGLYhCxbYt0IVwzofuDgVZFGZzuS_VKW9M5E)
![enter image description here](https://lh3.googleusercontent.com/QcusZUtJjn0EG9f72ePFkviD1HZpY-fNF0hVjSF6gxtLUuTs9E9tHBPN5lchGV5YBtS4QJOkmCCi)

#### Control Hazards
- The third type of hazard is called a **control hazard**, arising from the need to make a decision based on the results of one instruction while others are executing.
   - When the `proper instruction` cannot execute in the `proper pipeline clock cycle` because the instruction that was fetched is not the one that is needed; that is, the flow of instruction addresses is not what the pipeline expected.
> The equivalent decision task in a computer is the branch instruction.
> 1. We must begin fetching the instruction following the branch on the very next clock cycle.
> 2. Nevertheless, the pipeline cannot possibly know what the next instruction should be, since *it only just received* the branch instruction from memory!
> 3. One possible solution is to <u>`stall immediately`</u> after we fetch a branch, waiting until the pipeline determines outcome of the branch and knows what instruction address to fetch from.

- <u>Assumption</u>: we put in enough extra hardware so that we can 
    - (1) Test registers.
    - (2) Calculate the branch address.
    - (3) Update the PC.
    - During the ***second stage of the pipelining***.
    -  The *lw* instruction, executed if branch fails, is stalled one extra 200 ps clock cycle before starting.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/FzaqGI4rm79LorFoREqIwGvCy6RlSd3weN3JmTOY6PAba7t7JUb_nXJ5dZdLIjBa3_pQXXXdI06p)
#### *Impact of Performance of "Stall on Branch"*
- Assume all instructions have a CPI of 1.
- Branches are **17%** of the instructions executed in **SPECint2006**.
- Since the other instructions run have a CPI of 1, and branches took one extra clock cycle for the stall, then we would see a **CPI** of **1.17** and hence a slowdown of 1.17 versus the ideal case.\
&nbsp;
- If we ***cannot resolve*** the branch in the ***second stage***, as is often the case for` longer pipelines`, then we'd see an even larger slowdown if we stall on branches.
  - The cost of this option is too high for most computers to use and motivates a second solution to the control hazard.\
&nbsp;
- <u>Second solution:</u> Predict.
   - This options does not show down the pipeline when you are correct.
   - When you are wrong, however, you need to redo the load that was washed while guessing the decision.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/-C9JdS7vkSX98zjxEVXFUf0QspFEizwJL2M-rFcRd4WBAFBinEtziPnMXYBBfioFGhs60BWXW0YT)
- <u>Simple prediction:</u> predict always that branches will be untaken.
   - When you're right, the pipeline proceeds at full speed.
   - Only when branches are taken does the pipeline stall.
- <u> More sophisticated prediction:</u> 
  - Have some branches predicted as taken.
  - Some as untaken.
  - **`Dynamic branch predictors`** can correctly predict branches with more than 90% accuracy.

## 4.6 Pipelined Datapath and Control
- We must separate the datapath into five pieces, with each piece named corresponding to a stage of instruction execution.
   1. **IF: Instruction fetch**.
   2. **ID: Instruction decode and register file read**.
   3. **EX: Execution or address calculation**.
   4. **MEM: Data memory access**.
   5. **WB: Write Back**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/UT9nD1O_zAvjE3UC2_BCWQPQIVtkHxOOUckF3VQHb2-qm8Xg99z6SL6mszPhUvDAdmO0z8pN_oWB)
- There are two exceptions to this `left-to-right flow` of instructions: 
   - <u>The Write-Back stage</u>, which places the result back into the register file in the middle of the datapath.
   -  <u> The selection of the next value from the PC</u>, choosing between the incremented PC and the branch address from the MEM stage.
> Data flowing from from right to left does not affect the `current instruction`; these reverse data movements influence only `later instructions` in the pipeline.
>  - The first one leads to **data hazard**.
>  - The second one leads to **control hazard**.

#### *Combining Datapaths*
![enter image description here](https://lh3.googleusercontent.com/4Ao4ICfjo_JEtCIg-2UTMhzVxhhSLXeNJChtuyWuk9UYKO66GcxWdw0vRtBl31nEULEkKo3pv6Mi)
- The instruction memory is used during only one of the five stages of an instruction, allowing it to be shared by following instructions during the other four stages.
   - To retain the value of an `individual instruction` for its other four stages, the value read from **instruction memory** must be ***saved*** in a **register**.
> Similar arguments apply to every pipeline stage, so we must place <u>registers</u> wherever there are <u>dividing lines</u> between stages.

![enter image description here](https://lh3.googleusercontent.com/1zlkfJZQ7-70yG3CIgcSKohQulqP5FeQHMzImaVhd2f4h-l7rRPVoHa03QIFZxX66SzCpfLto7FP)
- <u> Note 1: </u> All instructions advance during each clock cycle from one **pipeline register** to the next.
- <u> Note 2: </u> The registers are named for the two stages separated by that register.
***
    Load Instruction
![enter image description here](https://lh3.googleusercontent.com/7y5UJuENDRZxZbfQMXSNh6TFmP2W6xIZcNoxm3OsszM0qP8ZetNZw0qBxxqK2WsTC4BIc5KP9jLs)
![enter image description here](https://lh3.googleusercontent.com/SHXwoB4fwMmvHXdqMyEk6RC7xZLN1rsSLf2k70QCwhj0ovq3aOpL-JEvtyts-emJCWjcmeiYr4V6)
![enter image description here](https://lh3.googleusercontent.com/rauPe2qULsDyMMIVZ7DzF7WRnzWDESzQQAre72aLBW_47IQ9XXsqZ4mTVIFsZKA78iteS27Pup6m)
![enter image description here](https://lh3.googleusercontent.com/9VqczAKvvzysGpi4pK6DioeTEtET9b0G0yzNYMLwYMuMD86nDV0NhBJt_WFq9mZeSOUoFXoeshyc)

1. <u>Instruction fetch</u>
   - The **instruction** is fetched from memory using the address in the PC and then `is placed in the IF/ID pipeline register`.
   - The **PC** is incremented by **4** and then written back into the PC to be ready for the next clock cycle.
   - This **incremented address** is `also saved in the IF/ID pipeline register in case it is needed later for an instruction, such as beq`.
   - The computer cannot know which type of instruction is being fetched, so it must prepare for any instruction, passing potentially needed information down the pipeline.
2. <u> Instruction decode and register file read</u>
   - The bottom portion shows the **instruction portion** of the **IF/ID pipeline register** supplying the:
       - 16-bit immediate field, which is sign-extended to 32 bits.
       - The register numbers to read the two registers.
       - ***All three values*** are stored in the ID/EX pipeline register.
       - ***Along with the incremented PC***.
3. <u> Execute or address calculation</u> 
     - The load instruction reads the contents of register 1 and the sign-extended immediate from the ID/EX pipeline register and `adds them using the ALU`.
     - The sum is placed in the **EX/MEM pipeline register**.
4. <u>Memory access</u>:
   - The top portion shows the load instruction reading the data memory using the address from the **EX/MEM pipeline register** and loading the data into the **MEM/WB pipeline register**.
5. <u>Write back</u>:
   - The bottom portion shows the final step: reading the data from the **MEM/WB pipeline register** and writing it into the register file in the middle of the figure.

***

    Store Instruction
![enter image description here](https://lh3.googleusercontent.com/uNgMIKbPZmc5CGZ6QYg28t5gvmAWeC0n9CaT4TBi9WOvyDqs2hT27TJdeXUEYPZnsjEUvJp1yiUl)
![enter image description here](https://lh3.googleusercontent.com/sKxOQKlW77qSRnTV2CmR2eHVsGwcJD8do9dtKlkv2K2YNtGZ_j-n4LtwjmRShT531cPfgpGJyqGu)

1. <u> Instruction fetch</u>:
   - The **instruction** is fetched from memory using the address in the PC and then `is placed in the IF/ID pipeline register`.
   - This stage occurs before the instruction is identified.
   - The **PC** is incremented by **4** and then written back to the PC to be ready for the next clock cycle.
   - This **incremented PC** is `also saved in the IF/ID pipeline register, in case it is needed later for an instruction, such as beq`.
2. <u>Instruction decode and register file read</u>:
      - The bottom portion shows the **instruction portion** of the **IF/ID pipeline register** supplying the:
       - 16-bit immediate field, which is sign-extended to 32 bits.
       - The register numbers to read the two registers.
       - ***All three values*** are stored in the ID/EX pipeline register.
       - ***Along with the incremented PC***.
       - `These first two stages are executed by all instructions, since it is too early to know the type of the instruction`.
3. <u> Execute and address calculation</u>
   - The effective address is placed in placed in **EX/MEM pipeline register**.
4. <u> Memory access</u>:
   - The top portion shows the data being written to memory.
   - Note that the register containing the data to be written was read in an earlier stage and stored in **ID/EX pipeline register**.
   - The only way to make the data available during the MEM stage is to place the data into the **EX/MEM pipeline register** in the EX stage, just as we stored the effective address into **EX/MEM pipeline register**.
5. <u> Write back</u>  
     - For this instruction, nothing happens in the write-back stage.
     - Since every instruction behind the store is already in progress, we have no way to accelerate those instructions.
     - Hence, an instruction passes through a stage `even though there is nothing to do`, because the later instructions are already progressing at the maximum rate.
***
> <u> Note:</u> Just as `store` passed the **register contents** from the ID/EX to the EX/MEM pipeline registers for use in the MEM stage, `load` must pass the the **register number** from the ID/EX through EX/MEM to the MEM/WB pipeline registers for use in the WB stage.

![enter image description here](https://lh3.googleusercontent.com/XfppHaK0iweeV8jQfB1IiCx7YmjxBUH36xNgW9TCsb3Xf8aInfzsSLrHaL6MtmBfrH71iX6Za5dR)

#### *Graphically Representing Pipelines*
1. *Multiple Clock Cycle Pipeline Diagram*.
   - They are simpler but do not contain all the details.
   - Time advances from left to right across the page in these diagrams.
   - Instructions advance from the top to the bottom of the page.
   - A representation of the **`pipeline stages`** is placed in each portion along the instruction axis, occupying the proper clock cycles.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/CJvz2LEr3_7uFRLiGchf2_Nr_Jiq3Xh0f4o4DuRta3yKMfHMlgsEx1e9DMu5E84rL1WKgxUe_6sB)
2. *Single Clock Cycle Pipeline Diagram*.
    - Shows the state of the entire datapath during a **`single clock cycle`**.
    - Usually all **`five instructions`** in the pipeline are identified by labels above their respective pipeline stages.
    - We use this type of figure to show the ***details*** of what is happening during the pipeline during **`each clock cycle`**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/lalbPfL7B6kpH1dliyN8lIKlRbbMB-T84eOiCDcQp6nJKkbF-eV73GeQeSHTofbb_g-NXb7UYf6o)

#### *Comparison*
![enter image description here](https://lh3.googleusercontent.com/UOi9t44LKY-A8hRXgHI-x2FJ2GphGMJ5cmRwKdp983n8Wyp3rOb7QC6p0kHFSagpTdOiugBi9QkG)

#### Pipelined Control
- To specify control for the pipeline, we need only set the **control values** during **each pipeline stage**.
- Because each control line is associated with a **component active** in only a **single pipeline stage**, we can divide the control lines into five group according to the pipeline stage:
   1. *Instruction fetch*.
        - The control signals to read instruction memory and to write the PC are always asserted, so there is no specific control in this pipeline stage.
  2. *Instruction decode/ register file read*.
     - The `same thing` happens at every `clock cycle`, so there is no optional control lines to set.
  3. *Execution/address calculation*.
     - The signals to be set are **RegDst**, **ALUOp**, **ALUSrc**.
     - Respectively, these signals select the Result register, the ALU operation, and either Read data 2 or a sign-extended immediate from the ALU.
  4. *Memory access*.
     - The control lines set in this stage are **Branch**, **MemRead** and **MemWrite**.
     - The branch equal, load and store instructions set these signals respectively.
   5. *Write-back*.
      - The two control lines are:
         -  **MemtoReg**, which decides between sending the ALU result or the memory value to the register file.
        - **RegWrite**, which writes the chosen value.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/BqHMEqozKWA5glY-B2rp-dQKtQCiNNaVqc1MIByZdp6_0zAesIKnZzyRsIBIi1T6UW7IWSy-bXf6)
