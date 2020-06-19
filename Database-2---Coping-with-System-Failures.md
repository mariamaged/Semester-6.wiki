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
