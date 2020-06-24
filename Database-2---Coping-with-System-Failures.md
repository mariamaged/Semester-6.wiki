# Database 2- Coping with System Failures
## 17.1 Issues and Models for Resilient Operation
### 17.1.1 Failure Modes

    Erroneous Data Entry
- Some data errors are to impossible to detect.
   - For example, if a clerk mistypes one digit of your phone number, the data will still look like a phone number that *could* be yours.
- On the other hand, if the clerk omits a digit from your phone number, then the data is `evidently in error`, since it does not have the form of a phone number.
   - The principal technique for addressing data-entry errors is to (1) `write constraints` and (2) `triggers` that `detect` data believed to be erroneous.
***

    Media Failures
- A **local failure** of a **disk**, one that changes only `a bit` or a `few bits`, can normally be detected by **parity checks** associated with the <u>sectors</u> of the disk.\
&nbsp;
- **Head crashes**, where the **entire disk** becomes **unreadable**, are generally handled by one or both of the following approaches: 
   1. Use one of the `RAID schemes`, so the lost disk can be `restored`.
   2. Maintain an `archive`, a `copy` of the database on a medium such as `tape` or `optical disk`.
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
2. Similarly, a software error may *`overwrite part of main memory`*, possibly including values that were part of the state of the program.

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
   1. Issuing signals to the **`log manager`** so that necessary information in the form of "log records" can be stored on the log.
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
   - In this way, ***buffer-contents*** become ***single elements***, allowing us to avoid some serious problems with logging  and transactions that we shall explore periodically.
   - `Avoiding` database elements that are `bigger than disk blocks` also prevents a situation where `part but not all of an element` has been placed in non-volatile storage when a `crash occurs`.\
&nbsp;
- A database has a **state**, which  is a value for each of its elements.
- Intuitively, we regard certain states as **consistent**, and others as **inconsistent**.
   - **<u>Consistent states:</u>** satisfy all constraints of the database schema, such as `key constraints` and `constraints on values`.
      - However, consistent states must also satisfy `implicit constraints` that are in the mind of a database designer.
      - The implicit constraints may be maintained by **triggers** that are part of the database schema.
      - But they might also be maintained only by **policy statements** concerning the database, or **warnings** associated with the user interface through which updates are made.

> ***The Correctness Principle:*** If a transaction executes in the absence of any other transactions or system errors, and it starts with the database in a consistent state, then the database is also in a consistent state when the transaction ends.
- There is a converse to the correctness principle that involves two points:
   1. A transaction is *atomic*; that is, it must be executed as a whole or not at all. If only part of a transaction executes, then the resulting database state may not be consistent.
   2. Transactions that execute simultaneously are likely to lead to an inconsistent state unless we take steps to control their interactions.

### 17.1.4 The Primitive Operations of Transactions
- There are three address spaces that interact in important ways:
  1. The space of disk blocks holding the database elements.
  2. The virtual or main memory address space that is managed by the buffer manager.
  3. The local address space of the transaction.\
&nbsp;
- **Step 1 (Read element):** For a transaction to read a database element, that element must first be brought to a main-memory buffer or buffers, if it is not already there.
- **Step 2 (Read element):** The contents of the buffer(s) can be read by the transaction into its own address space.
- **Step 3 (Write Element):** The new value is first created by the transaction in its own space.
- **Step 4 (Write Element):** Then, this value is copied to the appropriate buffer(s).
- **Step 5 (Write Element):** The buffer may or may not be copied to disk immediately, that decision is the responsibility of the buffer manager in general.\
&nbsp;
- **INPUT(X):** Copy the `disk block` containing database element *X* to a `memory buffer`.
- **READ(X, t):** copy the database element *X* to the transaction's local variable *t*.
   - More precisely, if the block containing database element *X* is not in a main memory buffer then first execute **`INPUT(X)`**.
- **WRITE(X, t):** copy the value of local variable *t* to the database element *X* in a memory buffer. 
   - More precisely, if the block containing database element *X* is not in main memory then first execute **`INPUT(X)`**.
- **OUTPUT(X):** copy the `disk block` containing *X* from its `memory buffer` to disk.\
&nbsp;
- The above operations make sense as long as database elements reside within a `single disk block`, and therefore withing a `single memory buffer`.
- If a database element occupies several blocks, we shall imagine that each block-sized portion of the element is an element by itself.
 - **The logging mechanism** to be used will assure that the transaction cannot be complete *`without the write of X being atomic`*; i.e., either all blocks of *X* are written to disk, or none are.
***

    Example 17.1
- Let us consider a database that has two elements, *A* and *B*, with the constraint that they must be **equal** in all consistent states.
- Transaction *T* consists logically of the following two steps:
   - A := A*2;
   - B := B*2;
- If *T* starts in a consistent state (i.e., A = B) and completes its activities without interference from another transaction or system error, then the final state must also be consistent.
  - That is, *T* doubles two equal elements to get new two equal elements.
- We assume that initially A = B = 8.
- The relevant steps of *T* are thus:
   - **READ(A, t);**
   - **t := t + 2;**
   - **WRITE(A, t);** 
   - **READ(B, t);**
   - **t := t + 2;**
   - **WRITE(B, t);**\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/dY4kWqvrhxEy9cFJDDyy95fWLnb1il4eC2XoRQjdLu6p3HHg4WmMiljaHD4V4dtCs3quuldoztqt)

- Observe that as long as all these steps execute, consistency of the database is preserved.
   -  If a system errors occurs `before OUTPUT(A)` is executed, then there is no effect to the database stored on the disk; it is as if *T* never ran, and consistency is preserved.
   - However, if there is a system error `after OUTPUT(A)` but `before OUTPUT(B)`, then the database is left in an inconsistent state.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/GJZSlb2AMJtyeu9lbzzrk3GVrVY0U4QOTuGcI_T3lBEAZWJQKT6CNgXrpGboPQmyWypvotumhaSz)

## 17.2 Undo Logging
- **A log** is a **file** of ***log records***, each telling something about what some transaction has done.
   - If log records appear in non-volatile storage, we can use them to restore the database to a consistent state after a system crash.
   - Our first style of logging - *undo logging* - makes repairs to the database state by ***undoing*** the effects of transactions that may not have completed before the crash.

### 17.2.1 Log Records
- Imagine the log as a file opened for appending only.
> As transactions execute, the ***log manager*** has the job of recording in the log each important event.
- `One block` of the `log` at a time is filled with log records, each representing one of these events.
- `Log blocks` are initially created in ***main memory*** and are allocated by the ***buffer manager*** like any other blocks the DBMS needs.
- The `log blocks` are written to ***nonvolatile storage on disk*** as soon as it is feasible.\
&nbsp;
- There are several forms of log records that are used with each of the types of logging. These are:
   - **\<START T>**: 
       - This indicates that transaction *T* has begin.
   - **\<COMMIT T>**: 
       - Transaction *T* has `completed successfully` and will `make no changes to database elements`.
       - Any changes to the database made by *T* should `appear on disk`.
       - However, because we cannot control when the **buffer manager** chooses to copy blocks from main memory to disk, we cannot in general be sure that the changes are already in disk.
       - If we insist that the changes already be on disk, this requirement must be enforced by the ***log manager***.
  - **\<ABORT T>**: 
       - Transaction *T* `could not complete successfully`.
       - If Transaction *T* aborts, `no changes it made can have been copied to disk`, and it is the job of the transaction manager to 
          1. Make sure that such changes never appear on disk.
          2. Or that their effect on disk is cancelled if they do.
   - **\<UPDATE T,X,V>**:
      - Transaction *T* has changed database element *X*, and its former value was *v*.
      - The change reflected by an update record normally occurs in memory, not disk, i.e., the log record is a <u>response</u> to a **WRITE** action into memory, not an **OUTPUT** action.

### 17.2.2 The Undo-Logging Rules
- An undo-log is sufficient to allow recovery from a system failure, provided ***transactions*** and the ***buffer manager*** obey two rule:
   - Rule 1: If transaction *T* modifies database element *X*, then the log record of the form **\<UPDATE T,X,v>** must be written to disk *before* the new value of *X* is `written to disk`.
   - Rule 2: If a transaction commits, then its **\<COMMIT T>** log record must be written to disk only *after* ***all database elements*** changed by the transaction have been written into disk, but as soon thereafter as possible.

> The order of writing to disk:
> 1. The log records indicating changed database elements.
> 2. The changed database elements.
> 3. The COMMIT log record.
> - The order of **(1)** and **(2)** applies to each database elements *individually*.
- In order to force log records to disk, the ***log manager*** needs a ***flush log [FLUSH LOG]*** command that tells the ***buffer manager*** to copy to disk any log blocks that:
   - Have not previously been copied to disk.
   - Have been changed since they were lost copied.

***

    Examples using Undo Logging
  ![enter image description here](https://lh3.googleusercontent.com/cNVSmI2juCl1GlEZin-YyUXPSi4nKqc80hLSnzuovxlBNRjeDBgPhHjACZh1HVohGNFwy12ECOzw)
- At **step (9)**, *A* and *B* cannot be copied to disk until the log records for the changes are on disk.
   - Thus, at **step (8)** the log is flushed, assuring that these records appear on disk.
   - Then, **steps (9)** and **step (10)** copy *A* and *B* to disk.
   - The transaction manager requests these steps from the buffer manager in order to commit *T*.
   - Finally, we must flush the log again again at **step (12)** to make sure that the **\<COMMIT>** record of the log appears on disk.

> Notice that without writing this record to disk, we could have a situation where a transaction <u>has committed</u>, but for a long time a <u>review of the log</u> does not tell us that it <u>has committed</u>.
> > That situation could cause strange behavior if there were a crash, because a transaction that appeared to the user to have completed a long time ago would then be undone and effectively aborted.

### 17.2.3 Recovery Using Undo Logging
- The first task of the recovery manager is to divide the transactions into:
   - Committed transactions.
   - Uncommitted transactions.
***
    Case 1

 - If there is a log record **\<COMMIT T>**, then by undo rule 2, all changes made by transaction *T* were previously written to disk.
    - Thus, *T* by itself could not have left the database in an inconsistent state when the system failure occured.
***

    Case 2
  - Suppose that we find a **\<START T>** record on the log but not **\<COMMIT>**.
     - Then, there could have been some changes to the database made by *T* that were written to disk before the crash, while other changes by *T* either  
       - Were not made.
       - Were made in the main memory buffers but not copied to disk.

> In this case, *T* is an *incomplete transaction* and must be *undone*.
> - That is, whatever changes *T* made must be reset to their previous value.
> - Fortunately, undo log rule 1 assures that if *T* changed *X* on disk before the crash, then there will be a <UPDATE T, X, v> record on the log, and that record will have been copied to disk before the crash.
> - Thus, during recovery, we must write the value *v* for a database element *X*.

- **<u>Note:</u>** since there may be several uncommitted transactions in the log, and there may even be several uncommitted transactions that modified *X*, we have to be systematic about the order in which we restore values.
   - Thus, the recover manager, must **`scan the log from the end (i.e., from the most recently written record to the earliest written)`**.
   - As it travels, it remembers all those transactions for which it has seen a **\<COMMIT T>** record or an an **\<ABORT T>** record.\
&nbsp;
- As it travels backwards, if it sees a record <T, X, v>:
1. If *T* is a transaction whose COMMIT record has been seen, then do nothing.
   - T is committed and must not be undone.
2. Otherwise, *T* is an incomplete transaction, or an aborted transaction.
   - The recovery manager must change the value of *X* in the database to *v*, in case *X* had been altered just before the crash.

- After making these changes, the recovery manager must write a log record **\<ABORT T>** for each incomplete transaction *T* that was previously aborted, and then flush the log.
***

    Example with recovery manager

1. The crash occurs after **step (12)**.
   - Then, the **\<COMMIT T>** record reached disk before the crash.
   - When we cover, we do not undo the results of *T*, and all log records concerning *T* are ignored by the recovery manager.\
&nbsp;
2. The crash occurs between **steps (11) and (12)**.
   - [CASE 1] --> It is possible that the log record containing the **\<COMMIT T>** got flushed to disk; for instance, the buffer manager may have needed the buffer containing the end of the log for another transaction. `If so, then the recovery is the same as in case (1) as far as T is concerned`.
   - [CASE 2] --> However, if the **COMMIT** record never reached disk, then the recovery manager considers *T* incomplete.
     - When it scans the log backwards, it comes first to the record **<T, B, 8>**. It therefore stores 8 as the value of B on disk.
     - It then comes to the record **<T, A, 8>** and makes *A* have value 8 on disk. 
     - Finally, the record **\<ABORT T>** is written to the log, and the log is flushed.\
&nbsp;
3. The crash occurs between **steps (10) and steps (11)**.
    - Now, the COMMIT record surely was not written, so *T* is incomplete and is undone as in case (2).
4. The crash occurs between **steps (8) and steps (10)**.
   - Again, *T* is undone.
   - In this case, the change to *A* and/or *B* may not have reached disk.
   - Nevertheless, the proper value, 8, is restored for each of these database elements.
5. The crash occurs prior to **step (8)**.
   - Now, it is not certain whether any of the log records concerning *T* have reached disk.
   - However, we know by undo log rule 1 that if the change to *A* and/or *B* reached disk, then the corresponding log record reached disk.
   - Therefore, if there were changes to *A* and/or *B* made by on disk by *T*, then the corresponding log record will cause the recovery manager to undo those changes.

### 17.2.4 Checkpointing
- We might imagine that we could delete the log prior to a **COMMIT** log, but sometimes we cannot.
   - The reason is that often `many transactions` execute `at once`.
   - If we truncated the log after one transaction committed, log records pertaining to some other active transaction *T* might be lost and could not be used to undo *T* if recovery were unnecessary.\
  &nbsp;
  - In a simple checkpoint,
     1. Stop accepting new transactions.
     2. Wait until all currently active transactions commit or abort and have written a COMMIT or ABORT on the log.
     3. Flush the log to disk.
     4. Write a log record **\<CKPT>**.
     5. Flush the log again.
     6. Resume accepting transactions.

> Any transaction that executed prior to the checkpoint will have finished, and by rule U2 its changes will have reached the disk.
> > Thus, there will be no need to undo any of these transactions during recovery.
> - During a **`recovery`**, we scan the log backward from the end, `identifying incomplete transactions`.
> - However, when we find a **\<CKPT>** record, we know that we have seen all the incomplete transactions.
> - Thus, there is no need to scan prior to the **\<CKPT>**, and in fact the log before that point can be **`deleted`** or **`overwritten`** safely.
***

    Example 17.4
![enter image description here](https://lh3.googleusercontent.com/hM0pU9bGDcSd4ET3QhJVAvwEER_qsnZxkvFBSYaUcExzWI47yAk6L8xwnHpmnZdzQajI51DZx_p_)
![enter image description here](https://lh3.googleusercontent.com/x8JQVwPDLhsc6XmQcR9VyXK9Ir0nx-HDQo2dfblxnq8qTePhzRWzGAPULTib5wNXfqvvPgkyg_qm)
- At this time, we decide to do a checkpoint.
- Since `T1` and `T2` are the active (incomplete transactions), we shall have to wait until they complete before writing the **\<CKPT>** record on the log.\
&nbsp;
- For the possible extension:
   - Suppose a crash occurs.
   - Scanning the log from the end, we identify *T3* as the only incomplete transaction, and restore *E* and *F* to their former values *25* and *30*.
   - When we reach the **\<CKPT>** record, we know there is no need to examine prior log records and the restoration of the database state is complete.
