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
    - More generally, if <img src="https://render.githubusercontent.com/render/math?math=\large [a_1, a_2, ..., a_n]"> is a list of attributes, then <img src="https://render.githubusercontent.com/render/math?math=\large V(R, [a_1, a_2, ..., a_n])"> is the number of distinct n-tuples in the columns of R for attributes <img src="https://render.githubusercontent.com/render/math?math=\large a_1, a_2, ..., a_n">.
    - Put formally, it is the number of tuples in <img src="https://render.githubusercontent.com/render/math?math=\large \delta(\pi_{a_1, a_2, .., a_n}(R))">.
      
### 15.1.5 I/O Cost for Scan Operators
- If relation **`R`** is **`clustered`**, then the **number of disk I/Os** for the **table-scan** operator is **approximately B**.
   - Likewise, if B can fit in main-memory, then we can implement **sort-scan** by reading R into memory and performing in-memory sort, again requiring **only B disk I/Os**.
- However, if **`R`** is **`not clustered`**, then the **number of disk I/Os** is generally much higher.
   - If R is distributed among tuples of other relations, then a **table-scan** for R may require reading as many blocks as there are tuples of R; that is, the I/O cost is **T**.
   - Similarly, if we want to sort R, but R fits in memory, then **T** disk I/Os are what we need to get all of R into memory.
***
> Finally, let us consider the cost of an index-scan.
- Generally, an index on a relation R occupies **many fewer** than **B\(R\) blocks**.
- Therefore, a scan of the entire R, which takes at least **B** disk I/Os will require significantly more I/Os than does examining the entire index.
- Thus, even though index-scan requires examining **`both the relation and its index`**,
    - We continue using **B** or **T**, respectively, to estimate the cost of accessing the a clustered or unclustered relation in its entirety, using an index.
    - However, if we `only want a part of R`, we often are able to `avoid looking` at the `entire index` and the `entire R`.

### 15.1.6 Iterators for Implementation of Physical Operators
> Many **`physical operators`** can be **`implemented`** as an **`iterator`**, which is a `group of three methods` that allows a `consumer of the result` of the physical operator to get the result `one tuple at a time`.

- The three methods forming the iterator of an operation are:
1. **Open()**. 
   - This method starts the process of getting tuples, but does not get a tuple.
   - It **`initializes`** any **`data structures`** needed to perform the operation.
   - And **`calls`** **`Open()`** for any arguments of the operation.
2. **GetNext()**.
    - This method returns the next tuple in the result.
    - And **`adjusts`** **`data structures`** as necessary to allow subsequent tuples to be obtained.
    - In getting the next tuple of its result, it typically calls **`GetNext()`** one or more times on its argument(s).
    - If there `are no more tuples to return`, **`GetNext()`** returns a special value **NotFound**, which we assume cannot be taken for a tuple.
3. **Close()**.
   - This method **`ends the iteration`** after all tuples, or all the tuples that the consumer wanted, have been obtained.
   - Typically, it calls **`Close()`** on any arguments of the operator.

***
> When describing iterators and their methods, we shall assume that there is a **`"class"`** for each type of **`"iterator"`** (i.e., for each type of physical operator implemented as an iterator), and the class defines **`Open()`**, **`GetNext()`**, and **`Close()`** methods.

#### Example 15.1
- The iterator is implemented by a class **TableScan**, and a table-scan operator in a query plan is an **`instance`** of this class is **`parameterized`** by the **`relation R`** we wish to scan.\
&nbsp;
> We imagine a `block pointer b` and a `tuple pointer t` that points to a tuple within block b.
- We assume that both pointers **can point "beyond" the last block or last tuple of a block**, respectively, and that it is possible to identify when these conditions occur.
   - Notice **Close()** in this example does nothing.
   - In practice, a **Close()** method for an iterator might clean up the internal structure of a DBMS in various ways.
   - It might inform the **`buffer manager`** that certain buffers are no longer needed, or inform the **`concurrency manager`** that the read of a relation has completed.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/KaEnG7oqMTcNkVZaOj7CgZOYZc2IllJeE5Dss5gL3EztZctqoI3eSAf_e426SU35ecC4mKEx2aaY)

#### Example 15.2
- Now, let us consider an example where the iterator does **`most of the work`** in its **`Open()`** method.
  -  The operator is **sort-scan**, where we read tuples of a relation *R* but return them in **sorted order**.
  - We cannot return even the first until we have examined each tuple of R.
  - For simplicity, assume that R is small enough to fit in main memory.
- **`Open()`** must read the entire R into main memory.
   - It might also `sort` the tuples of R, in which case the **`GetNext()`** needs only to return each tuple in turn, in the sorted order.
   - Alternatively, **`Open()`** could leave R unsorted, and **`GetNext()`** could select the first of the remaining tuples, in effect performing one pass of selection sort.

#### Example 15.3 
- Finally, let us consider a simple example of how iterators can be combined by calling other iterators.
- The operation is the bag union <img src="https://render.githubusercontent.com/render/math?math=\large R \cup S"> , in which we produce:
   - First all the tuples of R.
   - And then all the tuples of S.
   - Without regard for the existence of duplicates.\
  &nbsp;
- Let ***R*** and ***S*** denote the iterators that produce relations *R* and *S*, and thus are the "children" of the union operator in a query plan for <img src="https://render.githubusercontent.com/render/math?math=\large R \cup S">
- Iterators ***R*** and ***S*** could be:
     1. Table scans applied to stored relations *R* and *S*.
     2. Or they could be iterators that call a network of other iterators to compute *R* and *S*.
- Regardless, all that is important is that we have available methods **R.open()**, **R.GetNext()**, and **R.Close()**, and analogous methods for iterator ***S***.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/YdkflP7tWwqr0zViVC63zoJM09yqjnG9d8vwu3BoCGuexnZwoCFxXriWq81kPfy-aT07LoNoydfR)


## 15.2 One-Pass Algorithms
> While many algorithms for operators have been proposed, they largely fall into three classes:
   1. Sorting-based methods.
   2. Hash-based methods.
   3. Index-based methods.


> In addition, we can divide algorithms for operators into three "degrees" of difficulty and cost:

**a)** Some methods involve reading the data only once from disk.
- These are the ***one-pass*** algorithms.
- Usually, they require **`at least one`** of the arguments to **`fit in main memory`**, although there are **`exceptions`**, especially for **selection** and **projection**.

**b)** Some methods work for data that is too large to fit in available main memory but not for the largest imaginable data sets.
- These ***two-pass*** algorithms are characterized by:
   - Reading data a first time from disk.
   - Processing it in some way.
   - Writing all, or almost all, of it to disk.
   - And then reading it a second time for further processing during the second pass.

**c)** Some methods work without a limit on the size of data.
- These methods use three or more passes to do their jobs.
- And are neutral, recursive generalizations of the two-pass algorithms.

> We shall classify operators into three broad groups:

1. **Tuple-at-a-time, unary operations**.
   - These operations - **`selection`** and **`projection`** - do not require an entire relation, or even a large part of it, in memory once.
     - Thus, we can read a block at a time.
     - Use one main-memory buffer.
     - And produce our output.
2. **Full relation, unary operations**.
   - These one-argument operations require seeing **`all or most of the tuples in memory`** at once.
       - So one-pass algorithms are limited to relations that are approximately of size *M* (the number of main-memory buffers) or less.
   - The operations of this class are the <img src="https://render.githubusercontent.com/render/math?math=\large \gamma"> (the `grouping operator`) and the <img src="https://render.githubusercontent.com/render/math?math=\delta"> (the `duplicate-elimination operator`).
3. **Full-relation, binary operations**.
   - All other operations are in this class: 
      - Set and bag versions of union.
      - Intersection.
      - Difference.
      - Joins.
      - And products.
   - Except for `bag union`, each of these operations requires at least one argument to be limited to size ***M***, if we are `to use a one-pass algorithm`.

### 15.2.1 One-Pass Algorithms for Tuple-at-a-Time Operations
- The tuple-at-a-time operations <img src="https://render.githubusercontent.com/render/math?math=\large \sigma(R)"> and <img src="https://render.githubusercontent.com/render/math?math=\large \pi(R)"> have obvious algorithms, regarding of whether the relation fits in main memory.
 - We read the blocks of *R* one at a time 
     1. Into an **input buffer**
     2. Perform the operation on each tuple.
     3. Move the selected tuples or the projected tuples to the **output buffer**.
- Since the **output buffer** may be an **input buffer** of some other operator, or may be sending data to a **`user`** or **`application`**, we do not count the output buffer as needed space.
- Thus, we require only that **M >= 1** for the input buffer, regardless of *B*.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/rRXQbncNRpiwa2J8fOagqXMy42kIpwfdi0_Z_SPjmT_2r21croxQiTWkldrMBgUiztrBMMSD0_Va)


    Disk I/Os requirement
- If R is initially on disk, then the cost is whatever it takes to perform a **table-scan** or **index-scan** of R.
- Typically, the cost is ***B*** if ***R*** is clustered and ***T*** if it is not clustered.\
&nbsp;
- However, remember the important exception where the operation being performed is a `selection`, and the `condition` compares a `constant` to an `attribute` that has an `index`.
- In that case, we can use the index to retrieve only a **`subset of the blocks`** holding R, thus improving performance, often markedly.

### 15.2.2 One-Pass Algorithms for Unary, Full-Relation Operations 

#### Duplicate Elimination
- To eliminate duplicates, we can read each block of *R* one at a time, but for each tuple we need to make a decision as to whether:
1. It is the first time we have seen this tuple, in which case we copy it to the output, or
2. We have seen this tuple before, in which case we must not output this tuple.

> **To support this decision we need to keep in memory one copy of every tuple we have seen.**
 - **One memory buffer** holds **`one block`** of *R*'s tuples, and the **remaining M-1 buffers** can be used to hold a **`single copy`** of every tuple seen so far.
***

    Data Structures

> When storing the already-seen tuples, we must be careful about the main-memory data structure we use.
 - Naively, we might just list the tuples we have seen.
 - When a new tuple from *R* is considered, we compare it with all tuples seen so far, and if it is not equal to any of these tuples we both copy it to the output and add it to the in-memory list of tuples we have seen.\
&nbsp;
- However, if there are ***n*** tuples in main memory, `each new tuple` takes `processor time` proportional to ***n***, so the `complete operation` takes `processor time` proportional to ***n^2***.
- Since ***n*** could be very large, this amount of time calls into serious question our assumption that only disk I/O is significant.
> Thus, we need a main-memory structure that allows us to add a new tuple and to tell whether a given tuple is already there, in time that `grows slowly with n`.

> For example, we could use a **hash table** with a **large number of buckets**, or some form of a **balanced binary search tree**.

> Each of these structures has some **space overhead** in addition to the space needed to store the tuples; for instance, a main-memory hash table needs a (1) **`bucket array`** and (2) **`space for pointers`** to link the tuples in a bucket.

- On this assumption, we may store in the M-1 available buffers of main memory as many tuples as will fit in **M-1 blocks of R**.
   - If we want one copy of each distinct tuple of *R* to fit in main memory, then <img src="https://render.githubusercontent.com/render/math?math=\large B(\delta(R))">  must be no larger than **M-1**.
   - Since we expect **M** to be much larger than **1**, a simpler approximation to this rule would be:
   - <img src="https://render.githubusercontent.com/render/math?math=\large B(\delta(R)) < = M."> 
- Note that we cannot in general compute the size of <img src="https://render.githubusercontent.com/render/math?math=\large \delta(R)"> without computing <img src="https://render.githubusercontent.com/render/math?math=\large \delta(R)"> itself.
   - Should we underestimate that size, so <img src="https://render.githubusercontent.com/render/math?math=\large B(\delta(R))"> is actually larger than *M*, we shall pay a significant penalty due to **thrashing**, as the blocks holding the distinct tuples of R `must be brought into and out of main memory frequently`.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/mHRmG3AZUS-g4HSHmHDsraHsi2-aLfyhywG_P1U4fBHycAMme1KmpUEXlFH3ahB4yQFJV4h_tgKO)

#### Grouping
- A grouping operation <img src="https://render.githubusercontent.com/render/math?math=\large \gamma_L"> gives us :
    - **`Zero`** or **`more`** `grouping attributes` and presumably 
    - **`One`** or **`more`** `aggregated attributes`.
- If we create in main memory **one entry** for **each group** - that is, for **each value** of the grouping attributes - then we can scan the tuples of R, one block at a time.
   - The **entry** for a group consists of:
      - Values for the grouping attributes.
      - An accumulated value or values for each aggregation.

> MIN(a) or MAX(a) aggregation.
- Record the minimum or maximum value, respectively, of attribute *a* seen for any tuple in the group so far.
- Change this minimum or maximum, if appropriate, each time a tuple of the group is seen.

> COUNT aggregation
- Add one for each tuple of the group that is seen.

> SUM(a) aggregation
- Add the value of attribute *a* to the accumulated sum for its group, provided *a* is **NOT NULL**.

> AVG(a)
- We must maintain two accumulations:
   - The count of the numbers of tuples in the group.
   - The sum of the *a*-values of these tuples.
   - Each is computed as we would for a **COUNT** and **SUM** aggregation, respectively.
- After all tuples of *R* are seen, we take the **`quotient`** of the **`sum`** and count to obtain the average.
***
- When all tuples of *R* have been read into the **input buffer** and contributed to the aggregations for each group, we can produce the **output**: `by writing the tuple for each group`.
- Note that until the last tuple is seen, we cannot begin to create output for <img src="https://render.githubusercontent.com/render/math?math=\large \gamma"> operation.
- Thus, this algorithm does not fit the iterator framework very well; the entire grouping has to be done by the **Open** method before the first tuple can be retrieved by **GetNext**.

***

    Data Structure
> In order that the in-memory processing of each tuple be efficient, we need to use a main-memory structure that lets us find the entry for each group, given values for the grouping attributes.

> Common data structures such as:
> - Hash tables.
> - Balanced trees.

> We should remember, however, that the search key for this structure is the grouping attributes only.
***

    Number of disk I/Os
- Number of disk I/Os needed for this one-pass algorithm is ***B***, as must be the case for any one-pass algorithm for a unary operator.
***

    Memory Buffers

- The number of required memory buffers ***M*** is not related to ***B*** in a simple way, although typically ***M*** will be `less` than ***B***.
- The problem is that:
    - The entries for the groups could be longer or shorter than tuples of R.
    - The number of groups could be anything equal to or less than the number of tuples of R.
- However, in most cases, group entries will be *`no longer`* than R's tuples, and there will be *`many fewer groups`* than tuples.

### 15.2.3 One-Pass Algorithms for Binary Operations
> To simplify the discussion of joins, we shall consider only the **natural join**.

- **An equijoin** can be implemented in the same way, after `attributes` are `renamed properly`.
- **Theta-joins** can be thought of as a product or equijoin followed by a selection for these conditions that cannot be expressed in equijoins.\
&nbsp;
- **Bag Union** can be computed by a very simple `one-pass algorithm`.
   - To compute <img src="https://render.githubusercontent.com/render/math?math=\large B \cup_B S">, we copy each tuple of R to the output and then copy every tuple of S.
   - Then number of disk I/Os is **B\(R\) + B(S)**.
   - While **M = 1** suffices regardless of how large *R* and *S* are.\
&nbsp;
- Other binary operations require reading the smaller of operands *R* and *S* into main memory and building a **`suitable data structure`** so tuples can be both `inserted quickly` and `found quickly`.
- As before, a **hash table** or **balanced tree suffices**.\
&nbsp;
- Thus, the approximate requirement for a binary relation on relations *R* and *S* to be performed in **one pass** is:
   - <img src="https://render.githubusercontent.com/render/math?math=\large min(B(R), B(s)) < = M"> 
- More precisely, 
   - **One buffer** is used to read the blocks of the larger relation.
   - While approximately **M buffers** are needed to house the entire smaller relation and its main-memory data structure.

> In each case, assume *R* is the larger of relations, and we house *S* in main memory.

#### Set Union
1. We read *S* into *M-1* buffers of main memory.
2. And build a search structure whose search key is the `entire tuple`.
3. All these tuples are also copied to the output.
4. We then read each block of R into the *M* buffer, one at a time.
   - For each tuple *t* of *R*, we see if *t* is in *S*, and if not, we copy *t* to the output.
   - If *t* is also in *S*, we skip *t*.

#### Set Intersection
1. Read *S* into *M-1* buffers of main memory.
2. And build a search structure with full tuples as the search key.
3. Read each block of *R*.
    - For each tuple *t* of *R*, see if *t* is also in *S*. If so, copy *t* to the output.
    - If not, ignore *t*.

#### Set Difference
> Since difference is not commutative, we must distinguish between *R* - *S* and *S* - *R*, continuing to assume that *R* is the larger relation.

1. In each case, read *S* into *M - 1* buffers.
2. Build a search structure with full tuples as the search key.

> To compute **R - S**:
3. We read each block of *R* and examine each tuple *t* on that block.
   - If *t* is in *S*, then ignore *t*.
   - If it is not in *S* then copy *t* to the output.

> To compute **S - R**:

3.  We again read the blocks of *R* and examine each tuple *t* in turn.
     - If *t* is in *S*, then we delete *t* from the copy of *S* in main memory.
     - While if *t* is not in *S*, we do nothing.
4. After considering each tuple of *R*, we copy to the output those tuples of *S* that remain.

#### Product
1. Read *S* into *M - 1* buffers of main memory.
2. No special data structure is needed.
3. Then, read each block of R, and for each tuple *t* of *R* **concatenate** *t* with **each tuple** of *S* in main memory.
4. Output each concatenated tuple as it is formed.

> This algorithm may take a considerable amount of processor time per tuple of *R*, because each such tuple must be matched with ***M - 1*** blocks full of tuples.

> However, the output size also large, and the time per output tuple is small.

#### Natural Join
> Like this and other join algorithms, let us take the convention that **R(X, Y)** is being joined with **S(Y, Z)**, where:
>   -  **Y** represents `all attributes` that R and S have in common.
>   - **X** is `all attributes` of R that are not in the schema of S.
>   - **Z** is `all attributes` of S that are not in the schema of R.
1. Read all the tuples of S in *M - 1* memory buffers.
2. Form them into a main-memory search structure with the attributes of *Y* as the search key.
3. Reach each block of R into the one remaining main-memory buffer.
   - For each tuple *t* of *R*, find the tuples of *S* that agree with *t* on all attributes of *Y*, using the search structure.
   - For each `matching tuple` of *S*, form a tuple by joining it with *t*, and move the resulting tuple to the output.


> Like all the one-pass, binary algorithms, this one takes **B\(R\) + B(S)** disk I/Os to read the operands.

> It works as long as **B(S) <= M - 1**, or approximately, **B(S) <= M**.

## 15.4 Two-Pass Algorithms Based on Sorting
> We concentrate on ***two-pass algorithms***, where data from the operand relations is read into main-memory, processed in some way, written out to disk again, and then reread from disk to complete the operation.

>  We concentrate on two-pass algorithms because:
>  - **(a)** Two passes are usually enough, even for large relations.
>  - **(b)** Generalizing to more than two passes is not hard.

### 15.4.1 Two-Phase, Multiway Merge-Sort
> Suppose that we have *M* main-memory buffers to use for the sort.
- TPMMS sorts a relation *R* as follows:
   - **`Phase 1:`** Repeatedly fill the *M* buffers with new tuples from R and sort them, using any main-memory sorting algorithm.
      - Write out each **sorted sublist** to **secondary storage**.
   - **`Phase 2:`** Merge the sorted sublists.
      - For this phase work, there can be `at most M - 1 sorted sublists`, which limits the size of *R*.
      - We allocate one input block to each sorted sublist.
      - We allocate one block to the output.
      - A pointer to each input block indicates the first element in the sorted order that has not yet been moved to the output.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/719SrC8ukFmmcDcRB49c8IFtF44AKyL8DD4rUbTGUQ0sGPGM8psAH21cPF7rWH2D1ia0f7byIsQm)
***

    Merge Algorithm

   1. Find the smallest key among the first remaining elements of all the lists.     
      - Since this comparison is done in main memory, a **`linear search`** is sufficient, taking a number of **`machine instructions`** proportional to the number of sublists.
      - However, if we wish, there is a method based on **`"priority queues"`** that takes time proportional to the **`logarithm`** of the number of sublists to find the smallest element.
   2. Move the smallest element to the first available position of the output block.
   3. If the output block is full, write it to disk and reinitialize the same buffer in main memory to hold the next output block.
   4. If the block from which the smallest element was just taken is now exhausted of records, read the next block from the same sorted sublist into the same buffer that was used for the block just exhausted.
      - If `no blocks remain`, then `leave its buffer empty` and do not consider elements from that list in any further competition for smallest remaining elements.

***

    Calculations
> In order for TPMMS to work, there must be no more *M - 1* sublists.
- Suppose that R fits on *B* blocks.
- Since each sublist consists of *M* blocks, the number of sublists is **B/M**.
- We thus require that **B/M <= M - 1**  or **B <= M (M-1)** or about **B <= M^2**.\
&nbsp;
 - The algorithm requires us to read *B* blocks in the first pass
    - And another *B* disk I/Os to write the sorted sublists.
    - The sorted sublists are each read in the second pass.
    - Resulting in a total of **3B disk I/Os**.
- If, as is customery, we do not count the cost of writing the result to disk (since the result may be pipelined and never written to the disk).
  - However, if we need to store the result on disk, then the requirement is **4B disk I/Os**.

#### Example 15.5
- Suppose that blocks are **`64K bytes`**.
- We have **`one gigbyte`** of main memory.
- Then we can afford *M* of **`16K bytes`**.
- Thus, a relation fitting in *B* blocks can be sorted as long as *B* is no more than **`(16K)^2 = 2^28 bytes`**.
- Since blocks are of size **64K = 2^14 bytes**, a relations can be sorted as long as its size is no greater than **2^42 bytes, or 4 terabytes**.

### 15.4.2 Duplicate Elimination Using Sorting
- To perform the <img src="https://render.githubusercontent.com/render/math?math=\large \delta(R)"> in two passes, we:
  - Use the available main memory to hold one block from each sorted sublist.
  - And one output block.
- However, instead of sorting on the second pass, we repeatedly select the first (in sorted order) unconsidered tuple *t* among all the sorted tuples.
   - We write one copy of *t* to the output.
   - Eliminate from the input blocks all occurrences of *t*. 
- Thus, the output will consists of exactly one copy of any tuple in R; `they will in fact be produced in sorted order`.
- When an output block is full or an input block empty, we manage the buffers exactly as in 2PMMS.
****

    Calculations
- The number of disk I/Os performed by this algorithm, as always ignoring the handling of the output, is the same as sorting: **3B(R)**.
- As for 2PMMS, approximately **B <= M^2** is required for the two-pass algorithm to be feasible, compared with **B <= M** for the one-pass algorithm.
- Put another way, to eliminate duplicates with the two-pass algorithm requires only <img src="https://render.githubusercontent.com/render/math?math=\large \sqrt{B(R)}">    blocks of main memory, rather than the <img src="https://render.githubusercontent.com/render/math?math=\large B(R)"> blocks required for a one-pass algorithm.

### 15.4.3 Grouping and Aggregation Using Sorting
1. Read the tuples of *R* into memory, *M* blocks at a time 
   - Sort the tuples in each set of *M* blocks using the grouping attributes of *L* as the sort key.
   - Write each sorted sublist to disk.
2. Use one-main memory buffer for each sublist, and initially load the first block of each sublist into its buffer.
3. Repeatedly find the least value of the sort key (grouping attributes) present among the first available tuples in the buffers. This value, v, becomes the new group for which we:
   - **(a)** Prepare to compute all the aggregates on List *L* for this group.
   - **(b)** Examine each of the tuples with sort key *v*, and accumulate the needed aggregates.
   - **\(c\)** If a buffer becomes empty, replace it with the next block from the sublist.

> When there are no more tuples with sort key *v* available, output a tuple consisting of the grouping attributes of *L* and the associated values of the aggregations we have computed for the group.
***

    Calculations
- As for the duplicate elimination algorithm, this two-pass algorithm for grouping takes **3B(R)** disk I/Os.
- And will work as long as **B(R) <= M^2**.



