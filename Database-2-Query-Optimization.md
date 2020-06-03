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