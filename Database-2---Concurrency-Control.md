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