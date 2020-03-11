# Database 2 - Multidemensional Indexes
 - So far in this chapter, we took advantage of a one-dimensional search-key space in several ways:
     - Indexes on `sequential files` and `B-trees` both take advantage of having a single linear order for the keys.
     - Hash tables require that the search key be completely known for any lookup.
       - If a key consists of several fields, and even one is unknown, we cannot apply the hash function, but must instead search all buckets.\
&nbsp;
- In many retrieval and update requests, **`multiple attributes`** are involved.
- If a **`certain combination of attributes`** is used very frequently, it is advantageous to set up an access structure to provide efficient access by a key value that is a combination of both those attributes.\
&nbsp;
#### Example
- Consider an `EMPLOYEE` file containing attributes **DNO** (department number), **AGE**, **STREET**, **CITY**, **ZIPCODE**, **SALARY**, **SKILL_CODE**, with the key of SSN (Social Security Number).
> Consider the query: "List the employees in department number 4 whose age is 59."

> Note that both DNO and AGE are nonkey attributes, which means that a search value for either of these will point to multiple records.

#### Strategies
1. **Strategy 1:** 
   - Assuming DNO has an index, but AGE does not, access the records having DNO = 4 using the index then select from among them those records that satisfy AGE = 59.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/0KRDkPaqtW4dWqiJ2B65xJRvWFC31BvmXHWdS4YXz-0dXimMuNmwrsPnzyeI8RmrLKL2RsDthrn7)
2. **Strategy 2:** 
   - Alternately, if AGE is indexed but DNO is not, access the records having AGE = 59 using the index then select from among them those records that satisfy DNO = 4.
3. **Strategy 3:** 
   - If indexes have been created on both DNO and AGE, both indexes may be used.
   - Each gives a set of records or a set of pointers (to blocks or records).
   - An intersection of those set of records or pointers yields those records that satisfy both conditions, or the blocks in which records satisfy both conditions are located.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/9R8yQju_om7MtsbYWlIrxbTSAjotQcZOxqP8xOvwJFnTTXGSpkTYBUGjAfEfU8dB1E_rNb5VE-Mh)

### Applications of Multidimensional Data
- There are a number of applications that require us to view data as existing in a `2-dimensional space`, or sometimes in higher dimensions.
- Some of these applications can be supported by conventional DBMS's, but there are also some specialized systems designed for multidimensional applications.
- One way in which these specialized systems distinguish themselves is by using `data structures` that `support certain kinds of queries` that are `not common in SQL applications`.\
&nbsp;
#### Geographic Information Systems
- It stores objects in a (typically) two-dimensional space.
  - The **`objects`** may be **`points`** or **`shapes`**.
  - Often, these databases are **`maps`**, where the stored objects could represent houses, roads, bridges, pipelines, and many other physical objects.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/0k9PRpV-iCWAt4mifedu9ceFkSg-1CPcLwgIyetC_DXCXMhV-CTDz-QWThsNy95eeJPO0HHPudAi)\
&nbsp;
- An **`integrated circuit design`** is a two-dimensional map of regions, often `rectangles`, composed of specific materials, called **"layers"**.
- Likewise, we can think of the windows and icons on a screen as a collection of objects in two-dimensional space.

#### Type of Queries
1. ***Partial match queries:*** 
   - We specify `values` for `one or more dimensions` and look for `all points` matching those values in those dimensions.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/naPR6uHgw6uUrNEQinpHY_9aQIMYr6r0MQnK8UHy2DLWsbvaSEhVzsOeTSM9WwXXs4IyTE-0pQzz)
2. ***Range Queries:*** 
   - We give `ranges` for `one or more of the dimensions`, and we ask for the `set of points` within those range.
   - If `shapes` are represented, then we may ask for shapes that are `partially or wholly` **`within the range`**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/tEIBs54pnc2KR4auDVZB-EjOiHkCViMYfM1sGU3kHm8Zi43MjBeDhUO2rw-CsTmxSoKFrmJLP8ZS)
3. ***Nearest-neighbor queries:***
   - We ask for the closest point to a given point.
   - For instance, if points represent cities, we might want to find the city of over 100,000 population closest to a given small city.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/ol_Ee3m6Zh4jXmDoYBcb5VbeKM3KaitE_2-7-PqnX1hmaxPwj24-LoFXMtJHV4b7zaclDRLAQzOy)
 4. ***Where-am-I queries:***
     - We are given a `point` and we want to know `in which shape`, `if any`, the point is located.
     - A familiar example is what happens when you click your mouse, and the system determines which of the displayed elements you were clicking.

### Overview of Multidimensional Index Structures
- Most data structures for supporting queries on multidimensional data fall into one of the two categories:
   1. **Hash-table-like approaches**.
   2. **Tree-like approaches**.
> For each of these structures, we give up something that we have in one-dimensional index structures.
- With the hash-based schemes - grid files and partitioned hash functions - we no longer have the advantage that the answer to our query is in `exactly one bucket`.
   - However, each of these schemes limit our search to a `subset of the buckets`.\
&nbsp;
- With the tree-based schemes, we give at least one of the important properties of B-trees:
   1. The balance of the trees, where all leaves are at the same level.
   2. The correspondence between tree nodes and disk blocks.
   3. The speed with which modifications to the data may be performed.
- As we shall see, trees often will be deeper in some parts than in others; often the deep parts correspond to regions that have many points.
- We shall also see that is common that the information corresponding to a tree node is `considerably smaller` than what fits in `one block`.
  - It is thus necessary to group nodes into blocks in some useful ways.

#### Partitioned Hash Functions
- The hash function *h* is actually a list of hash functions <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(h_1,&space;h_2,&space;h_3,&space;...,&space;h_n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(h_1,&space;h_2,&space;h_3,&space;...,&space;h_n)" title="\large (h_1, h_2, h_3, ..., h_n)" /></a>, such that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;h_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;h_i" title="\large h_i" /></a> applies to a value of the *i*th attribute and produces a sequence of <a href="https://www.codecogs.com/eqnedit.php?latex=\large&space;k_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\large&space;k_i" title="\large k_i" /></a> bits.
- The bucket in which to place a tuple with values <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;(v_1,&space;v_2,&space;v_3,&space;...,&space;v_n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;(v_1,&space;v_2,&space;v_3,&space;...,&space;v_n)" title="\large (v_1, v_2, v_3, ..., v_n)" /></a> , for the *n* attributes is computed by **`concatenating`** the bit sequences: <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;h_1(v_1)h_2(v_2)...h_n(v_n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;h_1(v_1)h_2(v_2)...h_n(v_n)" title="\large h_1(v_1)h_2(v_2)...h_n(v_n)" /></a>.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/C9SAAzuOOHP1LstvReW802UJeW5P4XuqsUulKKR_D7Lx8xnuE5Wht7oeEyOxFntJcHCiIFRMC_Ru)
#### Example 1
- If we have a hash table with 10-bits bucket numbers (1024 buckets), we could devote `four bits` to attribute *a* and the remaining `six bits` to to attribute *b*.
> Suppose that we have a tuple with a-value *A* and b-value *B*, perhaps with other attributes that are **`not involved in the hash`**.

- If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;h_a(A)&space;=&space;0101" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;h_a(A)&space;=&space;0101" title="\large h_a(A) = 0101" /></a> and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;h_b(B)&space;=&space;111000" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;h_b(B)&space;=&space;111000" title="\large h_b(B) = 111000" /></a>, then the tuple hashes to bucket 0101111000, the concatenation of the two bit sequences.
- By partitioning the hash function this way, we get some advantage from knowing values `for any one or more of the attributes` that contribute to the hash function.
- For instance, if we are given a value *A* for attribute *a*, and we find that <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;h_a(A)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;h_a(A)" title="\large h_a(A)" /></a> = 0101, then we know that the only tuples with *a-value A* are in the 64 whose numbers are in the form 0101..., where the ... represents any six bits.
- Similarly, if we are given the *b-value B* of a tuple, we can isolate the possible buckets of the tuple to 16 buckets whose number ends in the six bits <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;h_b(B)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;h_b(B)" title="\large h_b(B)" /></a>.

#### Example 2 - Insertion
![enter image description here](https://lh3.googleusercontent.com/TMT-wVvepPuUwX7O3ZVgDfjSZBoiomGTNduK6gcHaN_eCmOQa9LZeuzKg1HhQv7DIUNtfXCc43yO)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/INFsIyu2B8JJUD9qraEa62Em92EZ9M-ICC8jdIqrxSlkrzold_Ma0c6rOhzCqHiS5yV8jbNmYhaW)

#### Example 2 - Lookup
![enter image description here](https://lh3.googleusercontent.com/0aVJM6Eg2c4PLOyP3E4W3NmIk-n6TVnwCuj8ixHTddouflHngK4ft3NHENpzd23m81W5lvqLl2-p)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/lzXpcdoSKSLDckuOvoYqcBhoKDHo-7BdmDX_jgEw6OHYne9C0LGn_FeNpimXLRt85jC0bJll1AAf)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/KW_wK89GS-jl8DQ-nDUghtR2K8naYqidELjdzq8fgZZ39PJjdilyAO_nUI57lHn4wkZ1Ke0TBdTS)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/ah5JAFXtoAlyHG7dOD0AG1G1Wzv5r9MZw1LyuQyPVLyKsgChMRY90DeLKa4q4ip0vifqw7fgZ8b-)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/c1-ARnt88TERDFNS4TVNZiKQugb83ktstyhI57sbpgXojHntPyrgHW0lSMDEE-pJmkYOlzOLbCpp)
