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
- In this category are a number of situations in which 
