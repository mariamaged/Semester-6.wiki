# Database 2 - Query Optimization
# The Query Compiler
1. The query, written in a language like SQL, is ***parsed***, that is, turned into a **`parse tree`** representing the **`structure`** of the query in a useful way.
2. The parse tree is transformed into an **`expression tree`** of **`relational algebra`** (or a similar notation), which we term a ***logical query plan***.
3. The logical query plan must be turned into a ***physical query plan***, which indicates: 
     - (1) `Operations involved`.
     - (2) `The order` in which they are performed.
     - (3) `The algorithm` used to perform each step.
     - (4) `The ways` in which stored data is obtained and data is passed from one operation to another.

## 16.2 Algebraic Laws for Improving Query Plans
### 16.2.1 Commutative and Associative Laws
- A ***commutative law*** about an `operator` says that it does not matter in which `order` you present the arguments of the operator; the results will be the same.
- An ***associative law*** about an `operator` says that we may `group two uses` of the operator either from the `left` or the `right`.

> When an operation is both associative and commutative, then any number of operands connected by this operator can be grouped and ordered as we wish without changing the results.
- Several of the operators of relation algebra are both associative and commutative.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/xE8bqXXHEb6934DbvpVwhQo_dYmJoCqWNGMI8jZxgTGVLMhie8Q6qeRuWOhlmdp0s2ouzCqCcbwA)

> Note that these laws hold for both **sets** and **bags**. 

    Natural Join

- **Example 16.4:** verify the commutative law for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\bowtie" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\bowtie" title="\large \bowtie" /></a>: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;\bowtie&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;\bowtie&space;S" title="\large R \bowtie S" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;\bowtie&space;R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;\bowtie&space;R" title="\large S \bowtie R" /></a>.
- **Sets:**
  - First, suppose a **tuple t** is in the result of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;\bowtie&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;\bowtie&space;S" title="\large R \bowtie S" /></a>.
  - Then, there must be a **tuple r** in *R* and a **tuple s** in *S* that agree with **t** on every attribute that each shares with t.
  - Thus, when we evaluate the expression on the right, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;\bowtie&space;R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;\bowtie&space;R" title="\large S \bowtie R" /></a>, the tuples **s** and **r** will again combine to form **t**.
> **<u>Note:</u>** we might imagine that the order of components of **t** will be different on the `left and right`, but formally, tuples in relational algebra have `no fixed order` of attributes.
> > Rather, we are free to reorder components, as long as we carry the proper attributes along in the column header.
- **Bags:**
   - We must also verify that if **t** appears *n* times on the left, then it appears *n* times on the right, and vice versa.
   - Suppose **t** appears *n* times on the left.
   - Then, it must be that the **tuple r** from *R* that agrees with **t** appears some number of times <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_R" title="\large n_R" /></a>, and the **tuple s** from *S* that agrees with *t* appears some <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_S" title="\large n_S" /></a> times, where <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_Rn_S&space;=&space;n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_Rn_S&space;=&space;n" title="\large n_Rn_S = n" /></a>.
   - Then, when we evaluate the expression <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;\bowtie&space;R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;\bowtie&space;R" title="\large S \bowtie R" /></a> on the right, we find that **s** appears <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_S" title="\large n_S" /></a> times, and **r** appears and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_R" title="\large n_R" /></a> times, so we get <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n_Sn_R" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n_Sn_R" title="\large n_Sn_R" /></a> copies of **t**, or n copies.

***

    Theta Join
- This operator is commutative.
- <u>Moreover</u>, if the conditions involved make sense where they are positioned, then the theta-join is associative.
- <u>However</u>, there are examples, such as the following, where cannot apply the associative law because the conditions do not apply to attributes of the relation being joined.
- **Examples 16.5:**
    - Suppose that we have three relations *R(a, b)*, *S(b, c)*, and *T(c, d)*.
    - The expression: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(R&space;\bowtie_{R.b>S.b}S)&space;\bowtie_{a>d}T" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(R&space;\bowtie_{R.b>S.b}S)&space;\bowtie_{a>d}T" title="\large (R \bowtie_{R.b>S.b}S) \bowtie_{a>d}T" /></a>.
    - Is transformed by a hypothetical associative law into: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;\bowtie_{R.b>S.b}(S&space;\bowtie_{a>d}T)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;\bowtie_{R.b>S.b}(S&space;\bowtie_{a>d}T)" title="\large R \bowtie_{R.b>S.b}(S \bowtie_{a>d}T)" /></a>.
   - However, we cannot join *S* and *T* using the condition `a < d`, because *a* is an attribute of neither *S* nor *T*.
   - Thus, the associative law for theta-joins cannot be applied arbitrarily.

### 16.2.2 Laws Involving Selection
- To start, when the condition of a selection is complex (i.e., it involves conditions connected by **AND** or **OR**), it helps to break the condition into its constituent parts.
- The motivation is that one part, involving fewer attributes than the whole condition, may be moved to a convenient place where the entire condition cannot be evaluated.
- Thus, our first two laws for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma" title="\large \sigma" /></a> are the ***splitting laws***:
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C1\;AND\;C2}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C1\;AND\;C2}(R)" title="\large \sigma_{C1\;AND\;C2}(R)" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C1}(\sigma_{C2}(R))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C1}(\sigma_{C2}(R))" title="\large \sigma_{C1}(\sigma_{C2}(R))" /></a>.
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C1\;OR\;&space;C2}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C1\;OR\;&space;C2}(R)" title="\large \sigma_{C1\;OR\; C2}(R)" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(\sigma_{C1}(R))&space;\cup_S&space;(\sigma_{C2}(R))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(\sigma_{C1}(R))&space;\cup_S&space;(\sigma_{C2}(R))" title="\large (\sigma_{C1}(R)) \cup_S (\sigma_{C2}(R))" /></a>.

> **<u> Note 1:</u>** However, the second law, for OR, works only if the relation *R* is a **set**.
> > Notice that if *R* were a **bag**, the ***set-union*** would have the effect of ***eliminating duplicates*** incorrectly.

> **<u> Note 2:</u>** Notice that the order of C1 and C2 is ***flexible***.

- **Example 16.6:** Let *R(a, b, c)* be a relation. Then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{(a&space;=&space;1\;OR\;a&space;=&space;3)\;AND\;b<c}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{(a&space;=&space;1\;OR\;a&space;=&space;3)\;AND\;b<c}(R)" title="\large \sigma_{(a = 1\;OR\;a = 3)\;AND\;b<c}(R)" /></a> can be split as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{a=1\;OR\;a=3}(\sigma_{b<c}(R))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{a=1\;OR\;a=3}(\sigma_{b<c}(R))" title="\large \sigma_{a=1\;OR\;a=3}(\sigma_{b<c}(R))" /></a>.
  - We can then split this expression at the OR into <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{a=1}(\sigma_{b<c}(R))&space;\cup_B&space;\sigma_{a=3}(\sigma_{b<c}(R))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{a=1}(\sigma_{b<c}(R))&space;\cup_B&space;\sigma_{a=3}(\sigma_{b<c}(R))" title="\large \sigma_{a=1}(\sigma_{b<c}(R)) \cup_B \sigma_{a=3}(\sigma_{b<c}(R))" /></a>.
  - In this case, because it is impossible for a tuple to satisfy both a = 1 and a = 3, this transformation holds regardless of whether or not *R* is a set, as long as bag union is used.
 - We can have an <u>alternative</u> solution: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{b<c}(\sigma_{a=1}(R)&space;\cup_B&space;\sigma_{a=3}(R))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{b<c}(\sigma_{a=1}(R)&space;\cup_B&space;\sigma_{a=3}(R))" title="\large \sigma_{b<c}(\sigma_{a=1}(R) \cup_B \sigma_{a=3}(R))" /></a>.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/9LURHJfgomUJwKNgivbycdh9z1mVrklrp-fJ5VRDtF46tNyfAb9zdhCrJGqvLhaKALRzagulVYFt)
***

    Other Laws Regarding Selection
- They allow us to push selection through the binary operators:
   - Product.
   - Union.
   - Intersection.
   - Difference.
   - Join
- There are three types of laws, depending on whether it is `optional` or `required` to push the selection to each of the arguments:
   1. For a <u>union</u>, the selection ***must*** be pushed to both arguments.
   2. For a <u>difference</u>, the selection ***must*** be pushed to the first argument and optionally may be pushed to the second.
   3. For the other operators it is only required that the selection be pushed to one argument. 
      - For <u> joins and products</u>, it may not make sense to push the selection to both the arguments, since an argument may or may not have the attributes that the selection requires.
      - When it is possible to push to both, it may or may not improve the plan to do so.
