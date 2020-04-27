# Database 2 - Query Execution
- *`Query processor`*  is the group of components of a DBMS that turns `user queries` and `data-modification commands` into a sequence of **`database operations`** and **`executes those operations`**.

#### Preview of Query Compilation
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

