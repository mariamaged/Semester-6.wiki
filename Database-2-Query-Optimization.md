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
   2. For a <u>difference</u>, the selection ***must*** be pushed to the first argument and ***optionally*** may be pushed to the second.
   3. For the other operators it is ***only required*** that the selection be pushed to one argument. 
      - For <u> joins and products</u>, it may not make sense to push the selection to both the arguments, since an argument may or may not have the attributes that the selection requires.
      - When it is possible to push to both, it may or may not improve the plan to do so.
- Thus, the law for union is:
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R&space;\cup&space;S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R&space;\cup&space;S)" title="\large \sigma_{C}(R \cup S)" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R)&space;\cup&space;\sigma_{C}(S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R)&space;\cup&space;\sigma_{C}(S)" title="\large \sigma_{C}(R) \cup \sigma_{C}(S)" /></a>.
- Thus, the law for difference is:
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R&space;-&space;S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R&space;-&space;S)" title="\large \sigma_{C}(R - S)" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R)&space;-&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R)&space;-&space;S" title="\large \sigma_{C}(R) - S" /></a>.
- However, it is also permissible to push the selection to both arguments, as:
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R&space;-&space;S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R&space;-&space;S)" title="\large \sigma_{C}(R - S)" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R)&space;-&space;\sigma_{C}(S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R)&space;-&space;\sigma_{C}(S)" title="\large \sigma_{C}(R) - \sigma_{C}(S)" /></a>.
- In the next laws, if the selection is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}" title="\large \sigma_{C}" /></a>, then we can only push this selection to a relation that has all the attributes mentioned in *C*, if there is one. `We shall show the laws below assuming that the relation R has all the attributes mentioned in C`.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R\;x\;S)&space;=&space;\sigma_{C}(R)\;x\;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R\;x\;S)&space;=&space;\sigma_{C}(R)\;x\;S" title="\large \sigma_{C}(R\;x\;S) = \sigma_{C}(R)\;x\;S" /></a>.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R&space;\bowtie&space;S)&space;=&space;\sigma_{C}(R)&space;\bowtie&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R&space;\bowtie&space;S)&space;=&space;\sigma_{C}(R)&space;\bowtie&space;S" title="\large \sigma_{C}(R \bowtie S) = \sigma_{C}(R) \bowtie S" /></a>
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R&space;\bowtie_D&space;S)&space;=&space;\sigma_{C}(R)&space;\bowtie_D&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R&space;\bowtie_D&space;S)&space;=&space;\sigma_{C}(R)&space;\bowtie_D&space;S" title="\large \sigma_{C}(R \bowtie_D S) = \sigma_{C}(R) \bowtie_D S" /></a>.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R&space;\cap&space;S)&space;=&space;\sigma_{C}(R)&space;\cap&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R&space;\cap&space;S)&space;=&space;\sigma_{C}(R)&space;\cap&space;S" title="\large \sigma_{C}(R \cap S) = \sigma_{C}(R) \cap S" /></a>.
- If *C* has only attributes of *S*, then we can instead write 
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R&space;\cap&space;S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R&space;\cap&space;S)" title="\large \sigma_{C}(R \cap S)" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;\cap&space;\sigma_{C}(S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;\cap&space;\sigma_{C}(S)" title="\large R \cap \sigma_{C}(S)" /></a>.
- If both *R* and *S* both happen to have all the attributes of *C*, then we can use laws such as :
    - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R&space;\bowtie&space;S)&space;=&space;\sigma_C(R)&space;\bowtie&space;\sigma_C(S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R&space;\bowtie&space;S)&space;=&space;\sigma_C(R)&space;\bowtie&space;\sigma_C(S)" title="\large \sigma_{C}(R \bowtie S) = \sigma_C(R) \bowtie \sigma_C(S)" /></a>.
> Note that it is impossible for this variant to apply if the operator is **x** or <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\bowtie_D" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\bowtie_D" title="\large \bowtie_D" /></a>, since in those cases *R* and *S* have no shared attributes.

> On the other hand, for intersection this form of law always applies, since the schemas *R* and *S* must then be the same.

- **Example 16.7:** Consider relations *R(a,b)* and *S(b,c)* and the expressions:
     - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{(a=1\;OR\;a=3)\;AND\;b<c}(R&space;\bowtie&space;S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{(a=1\;OR\;a=3)\;AND\;b<c}(R&space;\bowtie&space;S)" title="\large \sigma_{(a=1\;OR\;a=3)\;AND\;b<c}(R \bowtie S)" /></a>.
     - `Step 1:` the condition ***b < c*** applies only to *S*, and the condition ***a = 1 OR a = 3*** applies only to *R*.
        - We thus begin by splitting the AND of the two conditions.
        - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{a=1\;OR\;a=3}(\sigma_{b<c}(R&space;\bowtie&space;S))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{a=1\;OR\;a=3}(\sigma_{b<c}(R&space;\bowtie&space;S))" title="\large \sigma_{a=1\;OR\;a=3}(\sigma_{b<c}(R \bowtie S))" /></a>.
   - `Step 2:` next, we can push the selection <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma{b<c}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma{b<c}" title="\large \sigma{b<c}" /></a> to *S*:
      - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{a=1\;OR\;a=3}(\sigma_{b<c}(S)&space;\bowtie&space;R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{a=1\;OR\;a=3}(\sigma_{b<c}(S)&space;\bowtie&space;R)" title="\large \sigma_{a=1\;OR\;a=3}(\sigma_{b<c}(S) \bowtie R)" /></a>.
- `Step 3:` finally, push the first condition to *R*, yielding:
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{a=1\;OR\;a=3}(R)&space;\bowtie&space;\sigma_{b<c}(S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{a=1\;OR\;a=3}(R)&space;\bowtie&space;\sigma_{b<c}(S)" title="\large \sigma_{a=1\;OR\;a=3}(R) \bowtie \sigma_{b<c}(S)" /></a>.

### 16.2.3 Pushing Selections
- **Example 16.8:** Suppose we have the relations:
   - StarsIn(title, year, starName)
   - Movies(title, year, length, genre, studioName, producerC#)\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/ws4HMFZLz2IH5SYEi5zSc3FMBmjlOyVtJ1xCq_KWwcTSjTbj-a55DRbWX3QgXVrOCpGgleKUG_Z-)
> Define view MoviesOf1996
```sql
CREATE VIEW MoviesOf1996 AS
	SELECT *
	FROM Movies
	WHERE year = 1996;
```
> We can ask the query "which stars worked for which studios in 1996"? by the SQL query:

```sql
SELECT starName, studioName
FROM MoviesOf1996 
NATRUAL JOIN StarsIn;
```
- The view MoviesOf1996 is defined by the relational algebra: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{year=1996}(Movies)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{year=1996}(Movies)" title="\large \sigma_{year=1996}(Movies)" /></a>.
- Thus, the query, which is the ***natural join*** of this expression with StarsIn, followed by a ***projection***, has the expression below.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/iXz7hSVTdj5qJfqhguy6xHXgWvkkfhUkQeFXXP2AZwazUFvhuAbgL9oQ5wnU0lgnVrxe9e5qti6R)
- Since *year* is an attribute of both **Movies** and **StarsIn**, we may push the the selection down to *both* children of the ***join node***.
- It is likely to be an improvement, since we ***reduce the size*** of the relation StarsIn before we join it with the movies of 1996.

### 16.2.4 Laws Involving Projection
> Pushing projections differs from pushing selections in that when we push projections, it is quite usual for the projection also to remain where it is.
> > Put another way, "pushing" projections really involves introducing a new projection somewhere below an existing projection.

- Pushing projections is useful, but ***generally less so*** than pushing selections.
   - The reason is that while selections often reduce the size of a relation by a large factor, projection keeps the number of tuples the same.
- Consider a term **E -> x** on the list for a projection, where E is an **`attribute`** or an **`expression`** involving `attributes and constants`.
   - We say all attributes mentioned in *E* are **`input attributes`** of the projection, and x is an **`output attributes`**.
> If a term is a **`single attribute`**, then it is both an input and output attribute.

> If a projection list consists only of attributes, with no renaming or expressions other than a single attribute, than we say the projection is **`simple`**.
- **Example 16.9:** 
   - Projection <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\pi_{a,&space;b,&space;c}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\pi_{a,&space;b,&space;c}(R)" title="\large \pi_{a, b, c}(R)" /></a> is simple.
   - On the other hand, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\pi_{a&plus;b&space;->&space;x,c}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\pi_{a&plus;b&space;->&space;x,c}(R)" title="\large \pi_{a+b -> x,c}(R)" /></a> is not simple.
      - It has input attributes: a, b, c.
      - Its output attributes are: c, x.
> The principle behind laws for projection is that:
- We may introduce a projection anywhere in an expression tree, as long as it eliminates only attributes that are:
   - Neither used by an operator above.
   - Nor are in the result of the entire expression.
***

    Projection laws

- In the most basic form of these laws, the introduced projections are always simple, although the pre-existing projections, such as *L* below need not be.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\pi_{L}(R&space;\bowtie&space;S)&space;=&space;\pi_L({\pi_{M}(R)&space;\bowtie&space;\pi_{N}(S)})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\pi_{L}(R&space;\bowtie&space;S)&space;=&space;\pi_L({\pi_{M}(R)&space;\bowtie&space;\pi_{N}(S)})" title="\large \pi_{L}(R \bowtie S) = \pi_L({\pi_{M}(R) \bowtie \pi_{N}(S)})" /></a>, where **M** and **N** are the join attributes and the input attributes of *L* that are found among the attributes of *R* and *S*, respectively.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\pi_{L}(R&space;\bowtie_C&space;S)&space;=&space;\pi_L({\pi_{M}(R)&space;\bowtie_C&space;\pi_{N}(S)})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\pi_{L}(R&space;\bowtie_C&space;S)&space;=&space;\pi_L({\pi_{M}(R)&space;\bowtie_C&space;\pi_{N}(S)})" title="\large \pi_{L}(R \bowtie_C S) = \pi_L({\pi_{M}(R) \bowtie_C \pi_{N}(S)})" /></a>, where **M** and **N** are the join attributes and the input attributes of *L* that are found among the attributes of *R* and *S* respectively.
   - <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\pi_{L}(R\;x\;S)&space;=&space;\pi_L({\pi_{M}(R)\;x\;\pi_{N}(S)})" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\pi_{L}(R\;x\;S)&space;=&space;\pi_L({\pi_{M}(R)\;x\;\pi_{N}(S)})" title="\large \pi_{L}(R\;x\;S) = \pi_L({\pi_{M}(R)\;x\;\pi_{N}(S)})" /></a>, where **M** and **N** are the lists of all attributes of *R* and *S*, respectively, that are input attributes of *L*.

## 16.4 Estimating the Cost of Operations
- Having parsed a query and transformed it into a logical query plan, we must next turn the logical plan into a physical plan.
   - We normally do so by considering many different physical plans that are derived from the logical plan, and ***evaluating or estimating the cost*** of each.
   - After this evaluation, often called ***cost-based enumeration***, we pick the physical query plan with the ***least estimated cost***; that plan is the one passed to the query execution engine.
- When enumerating possible physical plans derived from a given logical plan, we select for each logical plan:
   1. An `order` and `grouping` for associative-and-commutative operations like joins, unions and intersections.
   2. An `algorithm` for each `operator` in the `logical plan`, for instance deciding whether a **`nested loop join`** or a **`hash join`** should be used.
   3. Additional operators - scanning, sorting and so on.- that are needed for the physical plan but that `were not present explicitly in the logical plan`.
   4. The way in which arguments are passed from one operator to the next, for instance, by:
      - Storing the intermediate result on disk.
      - Or by using iterators and passing an argument one tuple.
      - Or one main-memory buffer at a time.
> We cannot know the cost of a physical plan without executing it.
> > But most always, the cost of executing a query plan is significantly greater than all the work done by the query compiler in selecting a plan.
> - Thus, we do not want to execute more than one plan for one query, `and we are forced to estimate the cost of any plan without executing it`.

![enter image description here](https://lh3.googleusercontent.com/DaBomJcY9ayQkyydJ7LJ_2BFerhjdHX9Jt6KPpW592ul-FQM_thJSQbwQ1qmZsRYJWJUrRgJasIK)

### 16.5.1 Estimating Sizes of Intermediate Relations
- Ideally, we want rules for estimating the ***number of tuples*** in an ***intermediate relation*** so that the rules:
   1. Give accurate estimates.
   2. Are easy to compute.
   3. Are logically consistent; that is, the size estimate for an intermediate relation should not depend on **`how the relation is computed`**. For instance, the size estimate for a join of several relations should not depend on the order in which we join the relations.

> The goal of size estimation is not to predict the exact size; it is to help select a physical query plan.
> > Even an inaccurate size estimation method will serve that purpose well if it errs consistently, that is, if the size estimator assigns the least cost to the the best physical query plan, even if the actual cost of that plan turns out to be different from what was predicted.

### 16.4.2 Estimating the Size of a Projection
- We shall treat a **`classical`**, **`duplicate-eliminating`** projection as a bag projection followed by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\delta" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\delta" title="\large \delta" /></a>.
- The **`extended projection of bags`** is different from the other operators, in that the size of the result is computable exactly.\
&nbsp;
- **Example 16.20:** 
   - Suppose *R(a, b, c)* is a relation, where *a* and *b* are `integers` of **four bytes** each, and *c* is a `string` of **100 bytes**.
  - Let `tuple headers` require **12 bytes**.
  - Then each tuple of R requires **120 bytes**.
  - Let `blocks` be **1024 bytes** long, with `block headers` of **24 bytes**.
  - We can thus fit **8 tuples** in one block.
  - Suppose *T\(R\)* = 10,000; i.e., there are 10,000 tuples in R.
  - Then, *B\(R\)* = 1250.\
&nbsp;
- Consider <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\pi_{a&plus;b&space;->&space;x,&space;c}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\pi_{a&plus;b&space;->&space;x,&space;c}(R)" title="\large S = \pi_{a+b -> x, c}(R)" /></a>; that is, we replace *a* and *b* by their sum.
- Tuples of *S* require **116 bytes**: 12 for header, 4 for the sum, and 100 for the string.
- Although tuples of *S* are slightly smaller than tuples of *R*, we can still fit only 8 tuples in a block.
- Thus, *T\(R\)* = 10,000 and B(S) = 1250.\
&nbsp;
- Now, consider <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;U&space;=&space;\pi_{a,b}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;U&space;=&space;\pi_{a,b}(R)" title="\large U = \pi_{a,b}(R)" /></a>, where we eliminate the string component.
   - Tuples of *U* are only **20 bytes long**.
   - *T(U)* is still 10,000.
   - However, we can now pack **50 tuples** of *U* into one block, so *B(U)* = 200.
   - This projection thus shrinks the relation by a factor slightly more than 6.

### 16.4.3 Estimating the Size of a Selection
 - When we perform a selection, we generally reduce the ***number*** of tuples, although the ***sizes*** of tuples remain the same.
 - In the simplest kind of selection, where an ***attribute is equated to a constant***, there is an easy way to estimate the size of the result, provided we know, or can estimate, the number of different values the attribute has.\
&nbsp;
- Let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\sigma_{A=c}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\sigma_{A=c}(R)" title="\large S = \sigma_{A=c}(R)" /></a>, where *A* is an attribute of *R* and *c* is a constant.
- Then, we recommend as an estimate: *T(A)/V(R,A)*.
- This rule ***surely*** holds if the value of *A* is chosen ***randomly*** from among all the possible values.\
&nbsp;
- The size estimate is more problematic when the selection involves an **`inequality comparison`**, for instance, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\sigma_{a<10}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\sigma_{a<10}(R)" title="\large S = \sigma_{a<10}(R)" /></a>.
- One might think that on the average, half the tuples would satisfy the comparison and half not, so *T\(R\)/2* would estimate the size of *S*.
- However, there is an intuition that queries involving an inequality tend to retrieve a small fraction of the possible tuples.
   - Thus, we propose a rule that acknowledges this tendency, and assumes the typical inequality will return about one third of the tuples, rather than half the tuples.\
&nbsp;
- The case of a **"not equals"** comparison is rare.
- However, should we encounter a selection like <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\sigma_{a&space;\neq10}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\sigma_{a&space;\neq10}(R)" title="\large S = \sigma_{a \neq10}(R)" /></a>, we recommend assuming that ***essentially all tuples*** will satisfy the condition.
- That is, take *T(S) = T\(R\)* as an estimate.
- Alternatively, we may use *T(S)=T\(R\)(V(R,a) - 1)/V(R,a)*, which is slightly less, as an estimate, acknowledging that about fraction *1/V(R,a)* tuples of *R* will fail to meet the condition because their a-value *does* equal the constant.
***

    ANDing of the Selection

- When the selection condition *C* is the AND of several equalities and inequalities, we can treat the selection <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\sigma_{C}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\sigma_{C}(R)" title="\large \sigma_{C}(R)" /></a> as a **cascade of simple selections**, each of which checks for one of the conditions.
   - **<u>Note:</u>** the order in which we place these selections doesn't matter.
   - The effect will be that the size estimate for the result is the size of the original relation multiplied by the ***selectivity factor*** for each condition.
   - `Inequality:` 1/3.
   - `not equals`: 1.
   - `equals a constant`: 1/V(R,a).\
&nbsp;
- **Example 16.21:** 
    - Let R(a,b,c) be a relation.
    - And <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\sigma_{a=10\;AND\;b<20}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\sigma_{a=10\;AND\;b<20}(R)" title="\large S = \sigma_{a=10\;AND\;b<20}(R)" /></a>.
    - Also, let *T\(R\)* = 10,000.
    - And *V\(R\,a)* = 50.
    - Then our best estimate of *T(S)* is *T\(R\)/(50 x 3)* or 67 tuples.
    - However, it should be clear that no tuple can have both a = 10 and a > 20, so the correct answer is T(S) = 0.
    - When rewriting the logical query plan, the ***query optimizer*** can look for instances of many ***special-case rules***.
    - In the above instance, the optimizer can apply a rule that finds the selection condition logically equivalent to FALSE and replaces the expression for *S* by the **empty set**.
***

    ORing of the selection
- When a selection involves an OR of conditions, say <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\sigma_{C_1\;OR\;C_2}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\sigma_{C_1\;OR\;C_2}(R)" title="\large S = \sigma_{C_1\;OR\;C_2}(R)" /></a>, then we have less certainty about the size of the result.
   - One <u>simple assumption</u> is that <u>no tuple will satisfy both conditions</u>, so the size of the result is the ***sum of the number*** of tuples that satisfy each.
   - That measure is generally an overestimate, and in fact can sometimes lead us to the absurd conclusion that there are more tuples in *S* than in the original relation of *R*.\
&nbsp;
- A less simply, but possibly more accurate estimate of the size is to **`assume that C1 and C2`** are **independent**.
   - Then, if *R* has *n* tuples:
       - m1 which satisfy C1.
       - m2 which satisfy C2.
- We would estimate the number of tuples in *S* as n(1-(1-m1/n)(1-m2/n)).
   - In explanation, 1-m1/n is the fraction of tuples that do not satisfy C1.
   - 1-m2/n is the fraction of tuples that do not satisfy C2.
   - The product of these numbers is a fraction of *R*'s tuples that are *not* in *S*, and 1 minus this product is the fraction that are in *S*.
- **Example 16.22:** 
   - Suppose *R(a,b)* has T\(R\)= 10,000 tuples, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;S&space;=&space;\sigma_{a=10\;OR\;b<20}(R)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;S&space;=&space;\sigma_{a=10\;OR\;b<20}(R)" title="\large S = \sigma_{a=10\;OR\;b<20}(R)" /></a>.
   - Let V(R, a) = 50.
   - Then the number of tuples that satisfy **a = 10** we estimate at 200, i.e., T\(R\)/V(R,a).
   - The number of tuples that satisfy **b < 20** we estimate at T(R)/ 3, or 3333.
   - The **<u>simplest estimate</u>** for the size of *S* is the sum of these numbers, or 3533.
   - The more complex estimate based on **independence of the conditions** gives 10000(1- (1-200/10000)(1-3333)), or 3466.
   - In this case, there is little difference between the two estimates, and it is very unlikely that choosing one over the other would change our estimate of the **best physical query plan**.
***

    Not a condition
- The estimated number of tuples of *R* that satisfy condition NOT *C* is T(R) minus the estimated number that satisfy *C*.

### 16.4.4 Estimating the Size of a Join
> We shall consider here only the natural join.
- Other joins can be handled according to the following outline:  
   1. The number of tuples in the result of an **`equijoin`** can be computed exactly as for a natural join, after accounting for the change in variable names.
   2. Other theta-joins can be estimated as if they were a (1) **selection** following a (2) **product**.
       - Note that the number of tuples in a product is the **`product of the number of tuples`** in the relations involved.
> We shall begin our study with the assumption that the natural join of two relations involves only the equality of two attributes.
- That is, we study the join <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R(X,&space;Y)&space;\bowtie&space;S(Y,&space;Z)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R(X,&space;Y)&space;\bowtie&space;S(Y,&space;Z)" title="\large R(X, Y) \bowtie S(Y, Z)" /></a>, but initially we assume that *Y* is a **<u>single attribute</u>** although *X* and *Z* can represent any **<u>set of attributes</u>**.
- The problem is that we don't know how the Y-values in *R* and *S* relate.
   1. The two relations could have **disjoint sets** of **Y-values**, in which case the join is empty and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(R&space;\bowtie&space;S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(R&space;\bowtie&space;S)" title="\large T(R \bowtie S)" /></a> = 0.
   2. *Y* might be the **key** of <u>*S*</u> and the **corresponding foreign key** of <u>*R*</u>, so each tuple of *R* joins with exactly one tuples of *S*, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(R&space;\bowtie&space;S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(R&space;\bowtie&space;S)" title="\large T(R \bowtie S)" /></a> = T\(R\).
   3. Almost all the tuples of *R* and *S* could have the same *Y*-value, in which case, in which case <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(R&space;\bowtie&space;S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(R&space;\bowtie&space;S)" title="\large T(R \bowtie S)" /></a> is about T\(R\)T\(S\).\
&nbsp;
> To focus on the most common situations, we shall make two simplifying assumptions:
   - *Containment of Value Sets*.
      - If *Y* is an attribute appearing in several relations, then each relation chooses its values from the front of a **fixed list of values** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;y_1,&space;y_2,&space;y_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;y_1,&space;y_2,&space;y_3" title="\large y_1, y_2, y_3" /></a>, ... and has all the values in that prefix.
     - As a consequence, if *R* and *S* are two relations with an attribute *Y*, and **`V(R, Y) <= V(S, Y)`**, then every Y-value of R will be a Y-value of S.
- *Preservation of Value Sets*.
    - If we join a relation *R* with another relation, then an attribute *A* that is not a join attribute (i.e., not present in both relations) does not lose values from its set of possible values.
    - More precisely, if *A* is an attribute of *R* but not of *S*, then <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;V(R&space;\bowtie&space;S,&space;A)&space;=&space;V(R,&space;A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;V(R&space;\bowtie&space;S,&space;A)&space;=&space;V(R,&space;A)" title="\large V(R \bowtie S, A) = V(R, A)" /></a>.\
&nbsp;
- ***Assumption 1:*** clearly might be violated.
   - But it is satisfied when *Y* is a **Key** in *S* and the corresponding **Foreign key** in *R*.
   - It also is approximately true in many other cases, since we would instinctively expect that if *S* has many Y-values, then a given Y-value that appears in *R* has a good chance of appearing in *S*.\
&nbsp;
- ***Assumption 2:*** also might be violated.
    - But it is true when the join attribute(s) of <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;\bowtie&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;\bowtie&space;S" title="\large R \bowtie S" /></a> are a **Key** of S and corresponding **Foreign Key** of R.
    - In fact, (2) can be violated when there are "dangling tuples in R", that is, tuples of R that join with no tuples of *S*; and even if there are dangling tuples in *R*, the assumption is might still hold.\
&nbsp;
> Suppose that r is a tuple in R and s is a tuple in S.
> > What is the probability that r and s agree on attribute Y?
> - Suppose that V(R, Y) >= V(S, Y).
- Then, the Y-value of s is surely one of the Y-values that appear in R, by the containment-of-values assumption.
- Hence, the chance that *r* has the same Y-value as s is 1/V(R, Y).
- Similarly, if V(R, Y) < V(S, Z), then the value of Y in r will appear in S, and the probability is 1/V(S, Y) that r and s will share the same Y-value.
- In general, we see that the probability of agreement on the *Y* value is 1/max(V(R,Y),V(S,Y)).
- Thus, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(R&space;\bowtie&space;S)&space;=&space;T(R)T(S)/max((V(R,&space;Y),&space;V(S,&space;Y))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(R&space;\bowtie&space;S)&space;=&space;T(R)T(S)/max((V(R,&space;Y),&space;V(S,&space;Y))" title="\large T(R \bowtie S) = T(R)T(S)/max((V(R, Y), V(S, Y))" /></a>.\
&nbsp;
- **Example 16.23:** Let us consider the following three relations and their important statistics:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/ZN8odZfcyXhRd91ragwoHKeD_68y1RsIDMDhBRz3nl2O6OLmpfH5F50Iz9YL9feekNb2HyR9MgaE)

> Suppose that we want to compute the **`natural join`**:
<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;\bowtie&space;S&space;\bowtie&space;U" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;\bowtie&space;S&space;\bowtie&space;U" title="\large R \bowtie S \bowtie U" /></a>.

- One way is to group **R** and **S** first, as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(R&space;\bowtie&space;S)&space;\bowtie&space;U" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(R&space;\bowtie&space;S)&space;\bowtie&space;U" title="\large (R \bowtie S) \bowtie U" /></a>.
   - Our estimate for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(R&space;\bowtie&space;S)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(R&space;\bowtie&space;S)" title="\large T(R \bowtie S)" /></a> is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(R)T(S)/&space;max(V(R,&space;b),&space;V(R,&space;b))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(R)T(S)/&space;max(V(R,&space;b),&space;V(R,&space;b))" title="\large T(R)T(S)/ max(V(R, b), V(R, b))" /></a>, which is 1000 x 2000/50 or 40000.
- We then need to join <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;R&space;\bowtie&space;S" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;R&space;\bowtie&space;S" title="\large R \bowtie S" /></a> with U.
   - Our estimate for the size of the result is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(R&space;\bowtie&space;S)T(U)/&space;max(V(R,&space;b),&space;V(S,&space;b))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(R&space;\bowtie&space;S)T(U)/&space;max(V(R,&space;b),&space;V(S,&space;b))" title="\large T(R \bowtie S)T(U)/ max(V(R, b), V(S, b))" /></a>.
   - By our assumption that value sets are preserved, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;V(R&space;\bowtie&space;S,&space;c)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;V(R&space;\bowtie&space;S,&space;c)" title="\large V(R \bowtie S, c)" /></a> is the same as <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;V(S,&space;c)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;V(S,&space;c)" title="\large V(S, c)" /></a>, or 100; that is no values of attribute *c* disappeared when we performed the join.
   - In that case, we get as our estimate for the number of tuples the value 40000 x 5000/max(100, 500) , or 400000.\
&nbsp;
- We could also start by joining **S** and **U**.
  - If we do, then we get the estimate <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(S&space;\bowtie&space;U)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(S&space;\bowtie&space;U)" title="\large T(S \bowtie U)" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(S)T(U)/max(V(S,&space;c),&space;V(U,c))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(S)T(U)/max(V(S,&space;c),&space;V(U,c))" title="\large T(S)T(U)/max(V(S, c), V(U,c))" /></a> = 2000 x 5000/500 = 20000.
  - By our assumption that value sets are preserved, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;V(S&space;\bowtie&space;U,&space;b)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;V(S&space;\bowtie&space;U,&space;b)" title="\large V(S \bowtie U, b)" /></a> = <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;V(S,&space;b)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;V(S,&space;b)" title="\large V(S, b)" /></a> = 50.
  - So the estimated size of the result is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;T(R)T(S&space;\bowtie&space;U)/max(V(R,&space;b),&space;V(S&space;\bowtie&space;U,&space;b))" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;T(R)T(S&space;\bowtie&space;U)/max(V(R,&space;b),&space;V(S&space;\bowtie&space;U,&space;b))" title="\large T(R)T(S \bowtie U)/max(V(R, b), V(S \bowtie U, b))" /></a>  = 1000 x 20000/50 = 4000000.