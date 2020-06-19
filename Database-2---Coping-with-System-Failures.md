# Database 2- Coping with System Failures
## 17.1 Issues and Models for Resilient Operation
### 17.1.1 Failure Modes

    Erroneous Data Entry
- Some data errors to impossible to detect.
   - For example, if a clerk mistypes one digit of your phone number, the data will still look like a phone number that *could* be yours.
- On the other hand, if the clerk omits a digit from your phone number, then the data is evidently in error, since it does not have the form of a phone number.
   - The principal technique for addressing data-entry errors is to (1) `write constraints` and (2) `triggers` that detect data believed to be erroneous.
***

    Media Failures
- A **local failure** of a **disk**, one that changes only `a bit` or a `few bits`, can normally be detected by **parity checks** associated with the <u>sectors</u> of the disk.\
&nbsp;
- **Head crashes**, where the **entire disk** becomes ***unreadable***, are generally handled by one or both of the following approaches: 
   1. Use one of the `RAID schemes`, so the lost disk can be restored.
   2. Maintain an `archive`, a copy of the database on a medium such as `tape` or `optical disk`.
      - The archive is <u>periodically created</u>, either <u>fully</u> or <u>incrementally</u>, and stored at a <u>safe distance</u> from the database itself.
   3. Instead of an archive, one could keep `redundant copies` of the database `on-line`, distributed among `several websites`.
***

    Catastrophic Failure
- In this category are a number of situations in which the media holding database is completely destroyed.
   - Fires.
   - Explosions.
   - Vandalism at the site of the database.
- `RAID` will not help, since all `data disks` and their `parity checks disks` become useless simultaneously.
- However, the other approaches that can be used to protect against media failure - archiving and redundant, distributed copies - will also protect against a catastrophic failure.
***

    System Failures
- The ***processes*** that ***query*** and ***modify*** the database are called **transactions**.
  - A transaction, like any program, executes a `number of steps in sequence`; often, several of these steps will modify the database.
  - Each transaction has a `state`, which represents what has happened so far in the transaction.
  - The state includes:
     - The current place in the transaction's code being executed.
     - The values of any local variables of the transaction that will be needed later on.\
&nbsp;
- ***System failures*** are problems that cause the state of a transaction to be lost.
   - Power loss.
   - Software errors.
1. Since main memory is <u>volatile</u>, a power failure will cause the *`contents of main memory to disappear`*, along with the *`result`* of any *`transaction step`* that was kept only in main memory, rather than on (non-volatile disk).
2. Similarly, a software error may overwrite part of main memory, possibly including values that were part of the state of the program.

> When main memory is lost, the transaction state is lost; that is, we can no longer tell what `parts of the transaction`, including its `database modifications`, were made.
> > Running the transaction again may not fix the problem.\
> For example, if the transaction must add 1 to a value in the database, we do not know whether to repeat the addition of 1 or not.
### 17.1.2 More About Transactions
- **The transaction** is the **`unit of execution`** of **`database operations`**. 
   - For example, if we are issuing ad-hoc commands to a SQL system, then each `query` or `database modification` `statement` (plus any `resulting trigger actions`) is a transaction.
- When using <u>embedded SQL interface</u>, the programmer controls the extent of a transaction, which may include (1)`several queries or database modification statements`, as well as (2) `operations performed in the host language`. 
  - In the typical embedded SQL system, transactions:
     - Begin as soon as operations on the database are executed.
     - End with an explicit **COMMIT** or **ROLLBACK ("abort")** command.

> A transaction must execute atomically, that is, all-or-nothing and as if it were executed at an instant in time.
- Assuring that transactions are ***executed correctly*** is the job of a ***`transaction manager`*** , a subsystem that performs several functions, including:
   1. Issuing signals to the log manager so that necessary information in the form of "log records" can be stored on the log,
   2. Assuring that ***concurrently*** executing transactions do not interfere with each other in ways that introduce errors.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/xetXtOZlmVQTZ-7X8zCsfVNl7yfYxZhyNh7pskZREkFC-on69CFZAQJqqqNkUf-U6FYcaQSAEGaZ)

### 17.1.3 Correct Execution of Transactions
- **An element**:
   - Has a value.
   - Can be accessed or modified by transactions.
- Different database systems use different notions of elements, but they are usually chosen from one or more of the following:
   1. Relations.
   2. Disk blocks or pages.
   3. Individual tuples or objects.
- In examples to follow, one can imagine that database elements are `tuples`, or in many examples, simply `integers`.
- However, there are several good reasons in practice to use choice (2) - `disk blocks or pages` - as the database element. 
   - In this way, ***buffer-contents*** become single elements, allowing us to avoid some serious problems with logging  and transactions that we shall explore periodically.
   - `Avoiding` database elements that are `bigger than disk blocks` also prevents a situation where `part but not all of an element` has been placed in non-volatile storage when a `crash occurs`.\
&nbsp;
- A database has a **state**, which  is a value for each of its elements.
- Intuitively, we regard certain states as **consistent**, and others as **inconsistent**.
   - **<u>Consistent states:</u>** satisfy all constraints of the database schema, such as key constraints and constraints on values.
      - However, consistent states must also satisfy implicit constraints that are in the mind of a database designer.
      - The implicit constraints may be maintained by **triggers** that are part of the database schema.
      - But they might also be maintained only by **policy statements** concerning the database, or **warnings** associated with the user interface through which updates are made.
