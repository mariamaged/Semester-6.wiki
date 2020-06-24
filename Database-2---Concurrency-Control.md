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
> It is based on the idea of a ***conflict***: 
>  - A pair of consecutive actions in a schedule such that, if their ***order*** is ***interchanged***, then the <u>behavior</u> of at least one of the transactions involved <u>can change</u>.

### 18.2.1 Conflicts
- In what follows, we assume that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_j" title="\large T_j" /></a> are different transactions; i.e., <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;i&space;\neq&space;j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;i&space;\neq&space;j" title="\large i \neq j" /></a>.
   1. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_i(X)" title="\large r_i(X)" /></a>;<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_j(Y)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_j(Y)" title="\large r_j(Y)" /></a>; is never a conflict, even if X = Y.
      - The reason is that `neither of these steps` `change` the `value` of any `database element`.
  2. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_i(X)" title="\large r_i(X)" /></a>;<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_j(Y)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_j(Y)" title="\large w_j(Y)" /></a>; is not a conflict provided <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\neq&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\neq&space;Y" title="\large X \neq Y" /></a>.
      - The reason is that should <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_j" title="\large T_j" /></a> write *Y* before <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> reads *X*, the value of *X* is not changed.
      - Also, the read of *X* by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> has no effect on <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_j" title="\large T_j" /></a>, so it does not affect the value <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_j" title="\large T_j" /></a> writes for *Y*.
    3. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_i(X);r_j(Y)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_i(X);r_j(Y)" title="\large w_i(X);r_j(Y)" /></a> is not a conflict if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\neq&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\neq&space;Y" title="\large X \neq Y" /></a>, for the same reason as (2).
    4. Similarly, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_i(X)" title="\large w_i(X)" /></a>;<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_j(Y)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_j(Y)" title="\large w_j(Y)" /></a>; is not a conflict as long as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X&space;\neq&space;Y" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X&space;\neq&space;Y" title="\large X \neq Y" /></a>.\
&nbsp;
- On the other hand, there are three situations where we may not swap the order of actions: 
   - **(a)**  <u>Two actions of the same transaction</u>, e.g., <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_i(X);w_i(Y)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_i(X);w_i(Y)" title="\large r_i(X);w_i(Y)" /></a> always conflict.
       - The reason is that the ***`order of actions`*** of a single transaction are ***`fixed`*** and ***`may not be reordered.`***
   - **(b)** <u> Two writes of the same database element by different transactions</u>, e.g., <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_i(X),&space;w_j(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_i(X),&space;w_j(X)" title="\large w_i(X), w_j(X)" /></a> always conflict.
     - The reason is that as written, the value of *X* remains afterward as whatever <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_j" title="\large T_j" /></a> computed it to be.
     - If we swap the order, as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_j(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_j(X)" title="\large w_j(X)" /></a> ;<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_i(X)" title="\large w_i(X)" /></a>;, then we leave *X* with the value computed by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a>.
     - Our assumption of **"no coincidences"** tells us that the values written by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_j" title="\large T_j" /></a> will be different, at least for some initial states of the database. 
   - **\(c\)** A read and a write of the same database element by different transactions by different transactions also conflict.
     - That is, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_i(X);w_j(X);" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_i(X);w_j(X);" title="\large r_i(X);w_j(X);" /></a> is a conflict, and so is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_i(X);r_j(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_i(X);r_j(X)" title="\large w_i(X);r_j(X)" /></a>.
     - If we move, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_j(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_j(X)" title="\large w_j(X)" /></a> ahead of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_i(X)" title="\large r_i(X)" /></a>, then the value of *X* read by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> will be written by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_j" title="\large T_j" /></a>, which we assume is not necessarily the same as the previous of *X*.
     - Thus, swapping the order of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;r_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;r_i(X)" title="\large r_i(X)" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;w_j(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;w_j(X)" title="\large w_j(X)" /></a> affects the value <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> reads for *X* and could therefore affect the value <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> reads for *X* and could therefore affect what <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T_i" title="\large T_i" /></a> does. 

***

    The Conclusion
- Any two actions of different transactions may be swapped unless:
   1. They involve the same database element.
   2. At least one is a write.  
***
> Extending this idea, we may take any schedule and make as ***many non-conflicting swaps*** as we wish, with the goal of turning the schedule into a **serial schedule**.

><u>Note: </u> We say that two schedules are ***conflict-equivalent*** if they can be turned into the other by a sequence of ***nonconflicting swaps*** of <u>adjacent action</u>.

> <u>Note:</u> We shall call a schedule ***conflict-serializable*** if it is `conflict-equivalent` to a `serial schedule`.

> <u>Note:</u> Conflict-serializability is a sufficient condition for serializability; i.e., a conflict-serializable schedule is a serializable schedule.

> <u>Note:</u> Conflict-serializability is not required for a schedule to be serializable.
***

    Example
![enter image description here](https://lh3.googleusercontent.com/qWI73ppZyNWzOutE2b_P_k9yiika-9JA0mUYoyk_kxCo67a4r1zhC7lcmpvu2_4O9mVqld55hGsp)

- Non-conflicting swaps:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/K76To_Nl66km4EUe0kfDPaMYtJsFPQuWd_853yMPYzZzIiy4NHcgjCshDfLA0lNbbZWWJfUKpPtV)

### 18.2.2 Precedence Graphs and a Test for Conflict-Serializability
> It is relatively simple to examine a schedule *S* and decide whether or not it is conflict-serializable.
- When a `pair of conflicting actions` appears `anywhere` in *S*, the `transactions` performing those actions must appear in the `same order` in any conflict-equivalent serial schedule as the actions appear in *S*. 
   - Thus, conflicting pairs of actions put **constraints** on the order of transactions in the hypothetical, conflict-equivalent serial schedule.
&nbsp;
- <u>Case 1:</u> If these constraints are **`not contradictory`**, we can find a conflict-equivalent serial schedule.
- <u>Case 2:</u> If they are **`contradictory`**, we know that no such serial schedule exists.
***
- Given a schedule *S*, involving transactions *T1* and *T2*, perhaps among other transactions, we say that *T1* `takes precedence over` *T2*, written <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_1&space;<_S&space;T_2" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\inline&space;T_1&space;<_S&space;T_2" title="T_1 <_S T_2" /></a>, if there are actions `A1` of `T1` and `A2` of `T2`, such that:
   1. A1 is ahead of A2 in *S*.
   2. Both A1 and A2 involve the same database element.
   3. At least one of A1 and A2 is a write action.
- Notice that these are exactly the conditions under which we `cannot swap the order` of `A1` and `A2`.
- Thus, A1 will appear before A2 in any schedule that is conflict-equivalent to *S*.
- As a result, a conflict-equivalent serial schedule must have `T1` before `T2`.
***
- We can summarize these **precedences** in a ***precedence graph***.
- The `nodes` of the precedence graph are the `transactions` of a schedule *S*.
- When the transactions are <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_i" title="T_i" /></a> for various *i*, we shall label the node for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_i" title="T_i" /></a> by **only the integer i**.
   - There is an <u>arc</u> from node *i* to node *j* if <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_i&space;<_S&space;T_j" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_i&space;<_S&space;T_j" title="T_i <_S T_j" /></a>.

***
- To tell whether a schedule *S* is conflict-serializable, construct the precedence graph for *S* and ask if there are **any cycles**.
   - If so, then *S* is not conflict-serializable.
   - If not, then *S* id conflict-serializable, and moreover, any topological order of the nodes is a conflict-equivalent serial order.

> A ***topological order*** of an ***acyclic graph*** is an <u>order of the nodes</u> such that for every arc a -> b, node *a* precedes node *b* in the topological order.
> > We can find a topological order for any acyclic graph by repeatedly `removing nodes` that have `no predecessors` among the `remaining nodes`.
***
    Example
  ![enter image description here](https://lh3.googleusercontent.com/npbP7G2cYoPaW83zL-dMjZxgERrB3MqmNLWNQTg0qfPgKoLz2y4tQ3RxY6lvSCy1_xb-weuUShIP)
![enter image description here](https://lh3.googleusercontent.com/Xemwye9_xGr_ZEMwYPcRQc8pJdWW1-LBRe8kyig-E-GaV00RTIWsc6D2XEIQxYzqw4BjocbGNuR0)

- If we look at the actions involving *A*, we find several reasons why <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_2&space;<_S&space;T_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_2&space;<_S&space;T_3" title="T_2 <_S T_3" /></a>.
- For example, 
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_2(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_2(A)" title="r_2(A)" /></a> comes ahead of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_3(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_3(A)" title="w_3(A)" /></a> in *S*.
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_2(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_2(A)" title="w_2(A)" /></a> comes ahead of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_3(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_3(A)" title="r_3(A)" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_3(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_3(A)" title="w_3(A)" /></a>.\
&nbsp;
- Similarly, if we look at the actions involving *B*, we find that there are several reasons why <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_1&space;<_S&space;T_2" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_1&space;<_S&space;T_2" title="T_1 <_S T_2" /></a>.
- For instance,
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_1(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_1(B)" title="r_1(B)" /></a> comes before <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_2(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_2(B)" title="w_2(B)" /></a>.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_1(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_1(B)" title="w_1(B)" /></a> comes ahead of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_2(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_2(B)" title="r_2(B)" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_2(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_2(B)" title="w_2(B)" /></a>.\
&nbsp;
- Steps to convert it to the serial schedule (T1, T2, T3).
   - We move <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_1(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_1(B)" title="r_1(B)" /></a> ahead of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_2(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_2(A)" title="r_2(A)" /></a> without conflict.
   - Then, by three swaps we can move <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_1(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_1(B)" title="w_1(B)" /></a> just after <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_1(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_1(B)" title="r_1(B)" /></a>, because each of the **intervening actions** involves *A* and not *B*.
   - We can then move <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_2(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_2(B)" title="r_2(B)" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_2(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_2(B)" title="w_2(B)" /></a> to a position just after <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_2(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_2(A)" title="w_2(A)" /></a>, moving through only actions involving *A*; the result is *S'*.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/eDeefC2DPxW3kDBvQr39gr25L-crXTJ7vumlo6N3Gwt7o7hocLpQ9EheSMQvXDxL29BYzgzQDbEl)

***

    Cyclic Precedence Graph
![enter image description here](https://lh3.googleusercontent.com/TB0oGBQpU9BRyi51eaSH0bai0Pkt1UZRZx5i_nmpFmVpgZej2JnUguOn_0VS-f-KRnxC56dzsM_a)
![enter image description here](https://lh3.googleusercontent.com/mMi2jWI2uuA23QGoH5spxzvihCfGzAro93ZklJiJPHcALVr7u7BzQf84CG24Gl9iFbSYwnBMEonw)
- It differs from the previous schedule in that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_2(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_2(B)" title="r_2(B)" /></a> has been moved forward `three positions`.
- Examination of these actions involving *A* still give us only the precedence <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_2&space;<_S&space;T_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_2&space;<_S&space;T_3" title="T_2 <_S T_3" /></a>.
- However, when we examine *B* we get not only <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_1&space;<_S_1&space;T_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_1&space;<_S_1&space;T_3" title="T_1 <_S_1 T_3" /></a>  [because <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_1(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_1(B)" title="r_1(B)" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_1(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_1(B)" title="w_1(B)" /></a> appear before <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_2(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_2(B)" title="w_2(B)" /></a>].
- But also <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_2&space;<_S_1&space;T_1" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_2&space;<_S_1&space;T_1" title="T_2 <_S_1 T_1" /></a> [because <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_2(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_2(B)" title="r_2(B)" /></a> appears before <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_1(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_1(B)" title="w_1(B)" /></a>].

> We conclude that S1 is **not conflict-serializable**.
***
![enter image description here](https://lh3.googleusercontent.com/l6U3HsvZQ3B6OKG4aPDhvTn8by6hdNWWY00WJ4BDJWxkXVVRpjrCOq8cgIsH30_03yH_2NLpLxT9)

## 18.3 Enforcing Serializability by Locks
> Intuitively, a **transaction** obtains **locks** on **database elements** it **accesses** to **prevent** other transactions from accessing these elements at `roughly the same time` and thereby incurring the risk of unserializability.

### 18.3.1 Locks
![enter image description here](https://lh3.googleusercontent.com/3lkPRSwGKsmUJmLu9_YsXKejbjslzdsDt5y-hYzG9QoZ0_LIquL0K5dnt88aiyKf1_as5GRfO_c9)
- Ideally, a `scheduler` would ***forward a request*** if and only if its execution cannot possibly lead to an ***inconsistent database state*** after all active transactions commit or abort.
    - A `locking scheduler`, like most types of schedulers, instead enforces (1) conflict serializability, which is a more stringent condition than (2) correctness, or even than (3) serializability.
- When a scheduler uses locks, transactions must request and release locks, in addition to reading and writing database elements.
  - The use of locks must be proper in two senses:
     1. One applying to the structure of transactions.
     2. The other applying to the structure of schedules.\
&nbsp;
- ***Consistency of Transactions***: Actions and locks must relate in the expected ways:
  1. A transaction can only read or write an element if it previously was granted a lock on that element and hasn't yet released the lock.
  2. If a transaction locks an element, it must later unlock that element.
- ***Legality of Schedules***: Locks must have intended meaning:
    1. No two transactions may have locked the same element without one having first released the lock.

#### *New Notation*
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;l_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;l_i(X)" title="l_i(X)" /></a>: Transaction <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_i" title="T_i" /></a> requests a lock on a database element *X*.
- <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;u_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;u_i(X)" title="u_i(X)" /></a>: Transaction <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_i" title="T_i" /></a> releases ("unlocks") its lock on database element *X*.\
&nbsp;
- Thus, the consistency of transactions for transactions can be states as:
   - Whenever a transaction <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;T_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;T_i" title="T_i" /></a> has an action <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;r_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;r_i(X)" title="r_i(X)" /></a> or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;w_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;w_i(X)" title="w_i(X)" /></a> , then there is a previous action <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;l_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;l_i(X)" title="l_i(X)" /></a> with no intervening action <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;u_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;u_i(X)" title="u_i(X)" /></a>.
   - And there is a subsequent <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;u_i(X)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;u_i(X)" title="u_i(X)" /></a> action.
***

    Example 18.10
- Let us consider the two transactions *T1* and *T2* that we introduced before.
- Recall that:
   -  *T1* adds 100 to a database element *A and B*.  
   - While *T2* doubles them.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/KW9JzSOWImMV-omxapd0T5_pU9PEdgfpI6MN3my2m7sM7YV_OBwtoc8aIJmla8z58709CuMvSm9T)
- Each of these transactions is consistent.
  - They each release the locks on *A* and *B* that they take.
  - Moreover, they each operate on *A* and *B* only at steps where they have previously requested a lock on that element and have not yet released the lock.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/IMURAy14zdNGgG6YpNvTqtdYqs7IJXev2Vf9Je2tfSmtulQxt_oGaB0EiTujmi_r0z6PrjiZr62_)
- This is a **legal** schedule of these two schedules.
  - The schedule is legal because the two transactions never hold a lock on *A* at the same time, and likewise for *B*.
  - Specifically, *T2* does not execute <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;l_2(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;l_2(A)" title="l_2(A)" /></a> until after *T1* executes <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;u_1(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;u_1(A)" title="u_1(A)" /></a>.
  - And, *T1* does not execute <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;l_1(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;l_1(B)" title="l_1(B)" /></a> until after *T2* executes <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;u_2(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;u_2(B)" title="u_2(B)" /></a>.


