# Database 2 - Query Execution
- *`Query processor`*  is the group of components of a DBMS that turns `user queries` and `data-modification commands` into a sequence of **`database operations`** and **`executes those operations`**.

### Preview of Query Compilation
**a) Parsing**:  A parse tree for the query is constructed.\
**b) Query Rewrite**: The parse tree is converted into an **`initial query plan`**, which is usually an **`algebraic representation`** of the query.
   - This initial plan is then transformed into an **`equivalent plan`** that is expected to require less time to execute.

**c) Physical Plan Generation**: The abstract query plan from (b), often called a ***`logical query plan`*** is turned into a ***`physical query plan`*** by:
   - Selecting algorithms to implement each of the operators of the logical plan.
   - Selecting an order of execution for these operators.
   - The physical plan, like the result of parsing and the logical plan, is represented by an **`expression tree`**.
   - The physical plan also includes details such as how the queried relations are accessed.
   - And when and if a relation should be sorted.

***
> Parts (b) and (c) are often called the *query optimizer*, and these are the hard parts of the query compilation.
- To select the best query plan we need to decide:

  1. Which of the algebraically equivalent forms of a query leads to the most efficient algorithm for answering the query?
  2. For each operation of the selected form, what algorithm should we use to implement that operation?
  3. How should the operations pass data from one to the other, e.g., in a pipe-lined fashion, in main memory buffers, or via the disk?
***
> Each of these choices depend on the **`metadata`** about the database.
- Typical metadata that is available to the query optimizer includes:
   - **Size** of each relation.
   - **Statistics** such as the `approximate number` and `frequency of different values for an attribute`.
   - The **existence** of certain **indices**.
   - The **layout** of the data on **disk**.\
 &nbsp;
 
![enter image description here](https://lh3.googleusercontent.com/SrRCabjFduIon9xIxK8CRhPL_MVrzjRXZz1YhOzQPh4aNUqwNpnP8EQrDRx8dx5RsempExtl5ne4)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/dbhZISJouHtmeDZb1HRWHg5bgBW7DNqAqsPYbF21QBAdYf2jqNwT0CWkMPRktwy-hlUmY-rAXDaP)

## 15.1 Introduction to Physical-Query-Plan Operators
> Physical query plans are built from operators, each of which implements one step of the plan.
- Often, the physical operators are particular implementations for one of the operations of relational algebra.
- However, we also need physical operators for other tasks that do not involve an operation of relational algebra.
   - For example, we often need to **`"scan"`** a **`table`**, that is, bring into **main memory** each tuple of some relation.
   - The relation is typically an operand of some other operation.

### 15.1.1 Scanning Tables
> Perhaps the most basic thing we can do in a physical query plan is to `read the entire contents of a relation R`.

> A `variation` of this operator involves a `simple predicate`, where we read only those tuples of relation R that `satisfy this predicate`.

- There are two basic approaches to locating the tuples of a relation R:
1. In many cases, the **`relation R`** is stored in an **`area of secondary memory`**, with its **`tuples`** arranged in **`blocks`**.
    - The blocks containing the tuples of R are **`known to the system`**, and it is possible to get the blocks one by one.
    - This operation is called **table-scan**.
2. If there is an **`index`** on any **`attribute`** of R, we may be able to use this index to get all the tuples of R.
    - For example, a **`sparse index`** on R, can be used to lead us to all the blocks holding R, even if we don't know otherwise which blocks these are.
    - This operation is called **index scan**.
    - The important observation is that we can use the index not only to get `all the tuples of the relation it indexes`, but to get `those tuples` that have a `particular value` (or sometimes a `particular range of values`) in the attribute or attributes that form the **search key** for the index.

### 15.1.2 Sorting While Scanning Tables
> There are a number or reasons why we might want to sort a relation as we read its tuples.
1. The query could include an **ORDER BY** clause, requiring that a relation be sorted.
2. Some approaches to implementing **relational-algebra operations** require one or both arguments to be sorted relations.\
&nbsp;
 - The physical-query-plan operator **sort-scan**:
    - Takes a relation R.
    - And a specification of the attributes on which the sort is to be made.
    - And produces R in that sorted order.\
&nbsp;
 - There are several ways that sort-scan can be implemented:
    1. If a relation *R* must be sorted by attribute *a*, and there is a **B-tree index** on *a*, then a scan of the index allows us to produce *R* in the desired order.
    2. If *R* is small enough to fit in main memory, then we can retrieve its tuples using a table scan or index scan, and then use a **main-memory sorting algorithm**.
    3. If R is too large to fit in main memory, then we can use a **multi-way merge sort**.

### 15.1.3 The Computation Model for Physical Operators
> A query generally consists of **`several operations of relational algebra`**, and the corresponding physical query plan is composed of **`several physical operators`**.

- Since choosing physical-plan operators wisely is an essential of good query processor, we must **`estimate the "cost" of each operator we use`**.
  - We shall measure the **number of disk I/Os** as our measure of cost for an operation.
  - This measure is consistent with our view that that is takes longer to get data from disk than to do anything useful with it once the data is in main memory.
***
> When comparing algorithms for the same operations, we shall make an assumption:
> - We assume that the arguments of any operator are found on disk, but the result of the operator is left in main memory.
- If the operator produces a final answer to a query, and that result is indeed written to disk, then the cost of doing so depends only on the size of the answer, and not on how the answer was computed.
    - `We can simply add the final write-back cost to the total cost of the query`.
- However, in many applications, the answer is not stored on disk at all, but **`printed`** or **`passed`** to some **`formatting program`**.
- Then, the disk I/O cost of the output either is:
   - Zero.
   - Depends upon what **`some unknown application`** program does with data.
- In either case, the cost of writing the answer does not influence our choice of algorithm for executing the operator.

### 15.1.4 Parameters for Measuring Costs
> Now, let's introduce the parameters (statistics) that we use to express the cost of an operator.

> We need a parameter to represent the **`portion of main memory`** that the operator uses, and we require **`other parameters`** to measure the **size of its arguments**.

- Assume that main memory is divided into **buffers**, whose **size** is the same as the size of **disk blocks**.
- Then *M* will denote the **number of main-memory buffers** available to an execution of a particular operator.\
&nbsp;
- Sometimes, we think of *M* as the `entire main memory`, or `most of the main memory`.
- However, we shall also see situations where several operations share the main memory, so *M* could be `much smaller than the total main memory`.
> The number of buffers available to an operation **`may not be a predictable constant`**, but may be decided **`during execution`**, based on **`what other processes are executing at the same time`**.
***
- Next, let consider the parameters that measure the cost of accessing **argument relations**.
- These parameters, measuring **size** and **distribution of data** in a relation, are often `computed periodically` to help the query optimizer choose physical operators.\
&nbsp;
- We shall make the simplifying assumption that data is accessed **`one block at a time`** from disk.
- There are three parameter families, ***B***, ***T***, and ***V***:
   - When describing the size of a relation R, we are most often concerned with the **number of blocks (B)** that are needed to hold all the tuples of R.
      - Usually, we assume that R is **clustered**; that is, it is stored in B blocks or in approximately B blocks.
  - Sometimes, we need to know the **number of tuples in R (T)**.
    - If we need the number of number of tuples of R that can fit in one block, we can use the **ratio T/B**.
  - Finally, we shall sometimes want to refer to the **number of distinct values** that appear in a column of a relation.
    - If *R* is a relation,
    - And one of its attributes is *a*,
    - then V(R, a) is the number of distinct values of the column for a in R.
    - More generally, if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;[a_1,&space;a_2,&space;...,&space;a_n]" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;[a_1,&space;a_2,&space;...,&space;a_n]" title="\large [a_1, a_2, ..., a_n]" /></a> is a list of attributes, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;V(R,&space;[a_1,&space;a_2,&space;...,&space;a_n])" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;V(R,&space;[a_1,&space;a_2,&space;...,&space;a_n])" title="\large V(R, [a_1, a_2, ..., a_n])" /></a> is the number of distinct n-tuples in the columns of R for attributes <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a_1,&space;a_2,&space;...,&space;a_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;a_1,&space;a_2,&space;...,&space;a_n" title="\large a_1, a_2, ..., a_n" /></a>.
    - Put formally, it is the number of tuples in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta(\pi_{a_1,&space;a_2,&space;..,&space;a_n}(R))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta(\pi_{a_1,&space;a_2,&space;..,&space;a_n}(R))" title="\large \delta(\pi_{a_1, a_2, .., a_n}(R))" /></a>.
      
