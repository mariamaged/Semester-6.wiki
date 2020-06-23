# Database 2 - Concurrency Control
> ***Scheduler*** --> regulates the timing of individual steps of different transactions.

> ***Concurrency Control*** --> assuring that transactions preserve consistency when executing simultaneously.

![enter image description here](https://lh3.googleusercontent.com/J1kvCAk_eiR4g_m7jVWHzfgvKpgleFd1trzEB8ygGDiuS02rF85pjnAUK3hRA9UXoObxjLXU8LFD)

- In most situations, the ***scheduler*** will `execute` the `reads and writes` directly, first calling calling on the ***buffer manager*** if the desired element is `not in a buffer`.
  - However, it is not safe for the request to be executed **`immediately`**.
  - The scheduler must **delay the request**; in some concurrency-control techniques, the scheduler may even **abort the transaction** that issued the request.

## 18.1 Serial and Serializable Schedules
### 18.1.1 Schedules
- **A schedule:** is a `sequence` of the `important actions` taken by `one or more transactions`.\
&nbsp;
- When studying concurrency control, the important read and write actions take place in the main memory buffers, not the disk.
  - That is, a database element *A* that is brought to a buffer by some transaction *T* `may be read or written` in that buffer not only from *T* but by other transactions that access *A*.
***

    Example 18.1
- The variables *t* and *s* are local variables of *T1* and *T2*, respectively; they are ***not*** database elements.
- <u>Assumption:</u> the only consistency constraint on the database state is that **A = B**.
    - *T1* adds 100 to both *A* and *B*.
    - *T2* multiplies both *A* and *B* by 2.
    - We know that each transaction, `run in isolation`, will preserve `consistency`.

![enter image description here](https://lh3.googleusercontent.com/E9y4FLbnctQ2Lov_GK_Aso9roZxsPdqMfyMR5LUCMShCEIKa58q9SyHl2XwJFlXJupzFK83gJe99)

### 18.1.2 Serial Schedules
- A ***schedule*** is ***serial*** if its actions consist `of all the actions of one transaction`, then all the `actions of another transaction`, and so on.
   - `No mixing of actions allowed`.\
&nbsp;
- We shall take the convention that when displayed vertically, time proceeds down the page.
- Also, the values of *A* and *B* shown refer to their values in **main-memory buffers**, not necessarily to their values on disk.\
&nbsp;
- The initial state in both schedules is assumed to be **A = B = 25**.
- Note that the final values of *A* and *B* are different for the two schedules; they both have value <u>250</u> when *T1* goes first and <u>150</u> when *T2* goes first. 
- In general, we `would not expect` the final state of a database to be `independent` of the `order` of transactions.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/79zUS5CX5hVvBbjqsulNL5NcU5AKwFSGJVEFv40FU_7ySEGMMI3eWsx8Yv_aF11iaOcKsZAoahU1)
![enter image description here](https://lh3.googleusercontent.com/BqMXwAraviZ8xvjbUmgbw_WQJgJMRs_6b7UqjN30sSfbUQucdSnATIyy_b2qNfuHx5ovpulzS356)

> Since the order of actions in a serial schedule depends only on the order of the transactions themselves, we shall sometimes represent a serial schedule by the **`list of transactions`**.
> > Thus, the schedule of figure 18.3 is represented (*T1, T2*).\
> And the schedule of figure 18.4 is represented (*T2, T1*).
- <u>Disadvantage:</u>
   - However, it is too `slow to use` since it means running `one transaction at a time` and thus `no support for concurrency`.
 - <u>Advantage:</u>
    - The `correctness principle` for transactions tells us that every serial schedule will preserve `consistency` of the database state.
### 18.1.2 Serializable Schedules
- In general, we say a schedule *S* is serializable if there is a serial schedule *S'* such that for every initial database state, the effects of *S* and *S'* are the same.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/wDKxQhwqQw4F7gVPvnhSZ-MBOq0XnftdaGDn8tWO61YFWgW_9yqZIAyNhLXCJiEuCvv4rTVB20tf)
- This schedule, *T2* acts on *A* after *T1* does, but `before` *T1* acts on *B*.
   - However, we see that the effect of the two transactions scheduled in this manner is the same as for the serial schedule (*T1, T2*).
> To convince ourselves of the truth of this statement, we must consider not only the effect from the database state **A = B = 25**, but from any <u>consistent database state</u>.
> - Since all consistent database states have **A = B = c** for some constant *c*, it is not hard to deduce that the in schedule, both *A* and *B* will be left with the value 2(c + 100), and thus consistency is preserved from any consistent state.
***

    Unserializable Schedule

![enter image description here](https://lh3.googleusercontent.com/wMMrC--M7NpZmA2JtTVI1AeXJTdXyXcfd-66CYmSGrSFUGtfmNEx8wk4mKHzIt_ln9hDpgYB0Ixw)
- The reason we can be sure that it is not serializable is that it takes the consistent state **A = B = 25** and leaves the database in an <u>inconsistent state</u> where **A = 250** and **B = 150**.

> Notice that in this order of actions, where:
>    - *T1* operates on *A* first.
>    - *T2* operates on *B* first.
>    - We have in effect applied different computations to *A* and *B*, that is **A := 2(A + 100)** versus **B := 2B + 100**.

> This schedule is the sort of behavior that concurrency control mechanisms *must avoid*.

### 18.1.4 The Effect of Transaction Semantics
![enter image description here](https://lh3.googleusercontent.com/OXwGzQoOy64f5Fhae-2pWc4LyubkoBpZ3fXrsJ7OX6dzvtLhY76m53_6H_o7aa5jcAh2J-vLkwR-)
- This examples differs from the previous example only in the computation that *T2* performs.
   - That is, instead of multiplying *A* and and *B* by *2*, *T2* adds 200 to each.
   - One can easily check that regardless of the consistent initial state, the final state is the one that results from the schedule *(T1, T2)*.
   - Coincidentally, it also results from the other serial schedule *(T2, T1)*.

> Unfortunately, it is not realistic for the scheduler to concern itself with the **details of computation** undertaken by transactions.
> > Some transactions often involve code written in a:
>   - General-purpose programming language.
>   -  As well as SQL.
>   -  Other high-level-language statements.
>   -  So it is impossible to know to say for certain what a transaction is doing.

> However, the **scheduler** does get to see the <u>**read and write requests**</u> from the transactions, so it can know <u>**what database elements each transaction reads**</u>, and *what* elements it might change.
- To simplify the job of the scheduler, it is conventional to assume that:
   - Any database element *A* that a transaction *T* writes is given a value that depends on the database state in such a way that `no arithmetic coincidences occur`.\
&nbsp;
- An example of a "coincidence" is that in Example 18.4, where:
   - A + 100 + 200 = 
   - B + 200 + 100.
   - Whenever A = B, even though the two operations are carried out in different orders on the two variables.

### 18.1.5 A Notation for Transactions and Schedules
> If we assume "no coincidences", then only the reads and writes performed by the transaction matter, not the actual values involved.
- Thus, we shall represent transactions and schedules by a **shorthand notation**, in which the actions are:
  1. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_T(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_T(X)" title="\large r_T(X)" /></a> meaning that the transaction *T* reads database element *X*.
  2.  <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_T(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_T(X)" title="\large w_T(X)" /></a> meaning that the transaction *T* writes database element *X*.
- Moreover, since we shall usually name our transactions <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_1,&space;T_2,&space;..." target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_1,&space;T_2,&space;..." title="\large T_1, T_2, ..." /></a>, we adopt the convention that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_i(X)" title="\large r_i(X)" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_i(X)" title="\large w_i(X)" /></a> are synonyms for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_{T_i}(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_{T_i}(X)" title="\large r_{T_i}(X)" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_{T_i}(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_{T_i}(X)" title="\large w_{T_i}(X)" /></a> respectively.

***

    Example for notation
 - The previous transaction can be written as:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/vYRnqpuPUzv0i626ELTuUX9jFBcfFOraq2v6m1Ve200-RHuY6Gz5U5H8ywuzD_wIazIuuSEpvUGm)

- The previous serializable schedule can be written as:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/569GbAAcXWW4TrzjH7LWk8lOIXbOiNEWGWEDfLJr1ayKZxcCka6_sSz7xcc2HD8FDcHWVyl9secj)
- To make the notation precise:
   1. ***An action*** is an expression of the form <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_i(X)" title="\large r_i(X)" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_i(X)" title="\large w_i(X)" /></a>, meaning that transaction <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> reads or writes, respectively, the database element *X*.
   2. ***A transaction*** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> is a sequence of actions with subscript *i*.
   3. ***A schedule*** S  of a set of transactions <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T" title="\large T" /></a> is a sequence of actions, in which for each transaction <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> in <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T" title="\large T" /></a>, the actions of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> appear in *S* in the same order that they appear in the definition of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> itself.
       - We say the *S* is an ***interleaving*** the actions of the transactions of which it is composed.

## 18.2 Conflict- Serializability

