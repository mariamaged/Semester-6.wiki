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
   - We give `ranges` for `one or more dimensions`, and we ask for the `set of points` within those range.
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

#### Example 3
- Suppose that we have the "gold jewelry" data.
- Which we want to store as a partitioned hash table with `eight buckets` (i.i, three bits for bucket numbers).
- We assume as before that `two records` are all that can fit in one block.
- We shall devote one but to the age attribute.
- And the remaining two bits to the salary attribute.
- For the hash function on age, we shall take the `age modulo 2`.
- The hash function for salary will be the `salary (in thousands) modulo 4`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/yj1iqmbn2tTEUhGTcuIHhIjWdKNy5EQhnasFmL6wTAtJZrCuDFlTCGYn0erSPmZCpswcERwndV5W)
***

    Advantages of Paritioned Hash tables
 - O(1) access + K checks on entries in the same cell.
 - Can answer partial queries.
 - We can use fewer buckets, and/or have fewer overflow blocks in a partitioned hash table than in a grid file because a well-chosen hash function will randomize the buckets into which points fall, and thus buckets will tend to be **`equally occupied`**.
***

    Disadvantages of Paritioned Hash Tables
 - Partitioned hash tables are quite useless for range queries and next neighbor queries.\
&nbsp;
 - The problem is that **`physical distance between points`** is not reflected by the **`closeness of bucket numbers`**.
 - Of course, we could design the hash function on some attribute *a* so the smallest values were assigned the first bit string (all 0s), the next values were assigned the next bit string (00..01), and so on.
 - If we do so, then we have reinvented the grid file.
***
#### Grid Files
- Think of the space of points partitioned in a grid.
- In each **`dimension`**, **`grid lines`** partition the space into **`stripes`**.
- Points that fall on a grid line will be considered to belong to the stripe for which that grid line is the lower boundary.
- The `number of grid lines` in `different dimensions` may `vary`, and there may be `different spacings` between adjacent grid lines, even between lines in the same dimension.

#### Example
> Let us introduce a running example for multidimensional indexes: "who buys gold jewelry?"
- Imagine a database of customers who have bought gold jewelry.
- To make things simple, we assume that the only relevant attributes are the:
   1. The customer's age.
   2. The customer's salary.
- Our example database has twelve customers, which we can represent by the following age-salary pairs:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/fWhGFpHuJPWdvKfdjX2c6p14DfWrhzF9r9iDhGz8wbK3E0xkG9NfXPcVJTk1Ivp-RE9bn5X-w6Fv)\
&nbsp;
- For this simple example, we have chosen two lines in each dimension.
  - Dividing the space into nine rectangular regions.
  - But there is no reason why the same number of lines must be used in each dimension.
- In general, a rectangle includes points on its `lower and left` boundaries, not on its `upper and right` boundaries.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/UY5qplmCOZa70Iut2FOPkxZhmSDEdlJPcVVhR6SShPeNWUBEof1vRQhQuO5eN-tdB4jwyYPnnqRC)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/TpyYWSAwqWYl9e9r3UTYsG-Qp3J4DtC2pFDyJ75IPrA-WT_GFy8xZgWHE7r2Yf112i8nj96aBLJX)

#### Lookup in a Grid File
- To locate the proper bucket for a point, we need to know, for each dimension, the list of values at which the grid lines occur.
- Hashing a point is thus somewhat different from applying a hashing function to the values of its components.
- Rather, we we look at each component of the point and determine the position of the point in the grid for that dimension.
- The **`positions`** of the point in **`each of the dimensions`** together determine the bucket.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/GIsroymW-k19icaEQvUOe9DK1KIYWgE7qEif2DRn7ADat5FxXx-XTftDQrM4Cv34z-BdVsnYY0JZ)
##### Example
- Since the grids in both dimensions divide the space into three regions, the **`bucket array`** is a 3 x 3 matrix.\
&nbsp;
- Two of the buckets:
   1. Salary between $90K and $225 and age between 0 and 40, and
   2. Salary between $90K and age above 55,\
are empty, and we do not show a block for that bucket.
- In this simple example, no bucket has more than two members, so `no overflow blocks are needed`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/0bV7Bk9xvNVetVpceuvcGq1YFQOZHPIdf2YF3Z-qiNwMaLCW9N1HuuTDayzc4_ZM54j7fOIz7KUw)

####  Grid Files Queries

    Partial Match Queries
 - **All dimensions:**\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/mjoud13XxJAi4Bqzz6sfWyGwbTJYFlAlX6v64htPMTuln1ltuV7klf6HcwxMVxTMsFDww8hbrX6M)\
&nbsp;
 - We are directed to the proper bucket, so the `only disk I/O` is what is necessary to read the bucket.
 - If we are inserting or deleting, then an `additional disk write` is needed.
 - Inserts that require the creation of an overflow block cause an `additional write`.\
&nbsp;
- **Not all dimensions:**
   - Examples of this query include "find all customers aged 50", or "find all customers with a salary of $200K."
   - Now, we need to look at all the buckets in a row or column of the bucket matrix.
   - The number of disk I/Os can be quite high if there are many buckets in a row or column, but only a small fraction of all the buckets will be accessed.
***

    Range Queries
![enter image description here](https://lh3.googleusercontent.com/uyd4cRDdXOUdXULQ69A7iBWl7-42aOD-Shwrr2_gUOfI1rY27bFgkRylZ1LtZEQS5Yy7u4ekJ2AL)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/AqKYtgpLtbdSNzXzcS6krKWsnWPx8w7yyQKCBisa5Pk3NJFGu9ykpP3SvrasbnGpFHTY54YfR6yb)
***

    Nearest Neighbour Queries
![enter image description here](https://lh3.googleusercontent.com/3yqGNUOP_ZKDoZRNCOYSZcvYt06X5RofcUEzHC9SCcErNNaDB4v-unb1F8biP9_OyFIAIsIWmD9h)

***
#### Insertion into a Grid File
- When we insert a record into a grid file, we follow the procedure for lookup of the record, and we place the new record in that bucket.
- If there is no room in the block for the bucket then there is nothing more to do.
- There are two general approaches:
   1. Add overflow blocks to the buckets, if needed.
   2. Reorganize the structure by adding or moving the grid lines.
      - This approach is similar to the dynamic hashing techniques discussed.
#### Performance of Grid Files
- One major problem in the `high dimensional case` is that the **`number`** of **`buckets`** grows **`exponentially`** with the number of dimensions.
- If large portions of a space are empty, then there will be many empty buckets.
  - We can envision the problem even in two dimensions.
  - Suppose that there were a high `correlation` between age and salary, so all points in Fig. 14.32 lay along the diagonal.
  - Then no matter where we placed the grid lines, the buckets off the diagonal would have to be empty.\
&nbsp;
- However, if the data is **`well distributed`**, and the **`data file`** itself is **`not too large`**, then we can choose grid lines so that:
    1. There are sufficiently few buckets that we can keep the bucket matrix in `main memory`, thus not incurring disk I/O to consult it, or to add rows or columns to the matrix when we introduce a new grid line.
    2. We can also keep in memory indexes on the values of the grid lines in each dimension, or we can void the indexes altogether and use main-memory binary search of the values defining the grid lines in each dimension.
    3. The typical bucket does not have more than a few overflow blocks, so we do not incur too many disk I/Os when we search through a bucket.
***

    Advantages of Grid Files
  - O(log(n)) for every dimension -> O(log(n)) + m checks on entries in the same bucket.
  - Grid index supports exact value, partial, range and nearest neighbor queries.
  - However, `creating and updating the ranges` used is `in-efficient`.
  - This makes grid index most useful in cases when majority of data is inserted `first into the table` we are building an index on and next the index is created and queried.
***

    Disadvantages of Grid Files
 - Space, management overhead.
 - Need partitioning ranges that evenly split keys.    
***
 #### Multiple Key Indexes
 - Suppose that we have `several attributes` representing `dimensions` of our `data points`.
 - And we want to support range queries or nearest-neighbor queries.\
&nbsp;
 - A simple tree scheme for accessing these points is an **`index of indexes`**, or more generally a tree in which the nodes at each level are indexes for one attribute.\
&nbsp;
- The root of the tree is an index for the first of the first of the two attributes.
- This index could be any type of conventional index, such as B-tree or a hash table.
- The index associates with each of its search keys- a **`pointer to another index`**.
- If *V* is a value of the first attribute, then the index we reach by following key *V* and its pointer is an index into the `set of points that have V for their value in the first attribute and any value for the second attribute`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/FRk4qk-9MvFdSO1sivPHWV9yf11NPUlFOClR6yP_M_aYU5dvd9DyVXRpqZF2pBMOTNjjk-ZnptkB)

#### Example
![enter image description here](https://lh3.googleusercontent.com/CwQuGFKOZr1Zjh4UWsADDlYk8S5kNkVN2sMyK9skr1Ss9y7cErW4AHcM-YIlmzRkMzhcRnPWQkqT)\
&nbsp;
- The first attribute is `age`.
- The second attribute is `salary`.
- The root index, on age, is suggested at the left.
- At the right are seven indexes that provide access to the points themselves.\
&nbsp;
- For example, if we follow the pointer associated with age 50 in the root index, we get to a smaller index where salary is the key, and the four key values in the index are the four salaries associated with points that have age 50:
  - 75
  - 100
  - 125
  - 275\
&nbsp;
 - In multiple-key indexes, some of the second-or higher-level indexes may be very small.
 - For example, the example above has four second-level indexes with but a single pair.
 - Thus, it might be appropriate to implement these indexes as **`simple tables`** that are **`packed several to a block`**.

#### Performance of Multiple-Key Indexes
##### Partial-Match Queries
- If the first attribute is specified, then the access is quite efficient.
  - We use the `root index` to find `one subindex`that leads to the pomits we want.
- On the other hand, if the first attribute does not have a specified value, then we must search every sub-index, a potentially time-consuming process.''

##### Range Queries
- The multiple-key works quite well for a range query, provided the individual indexes themselves support range queries on their attribute - B-trees or indexed-sequential files, for instance.
- To answer a range query, we use the root index and the range of the first attribute to find all the subindexes that might contain answer points.
   - We then search these each of these subindexes, using the range specified for the second attribute.

##### Nearest-neighbor Queries
- These queries can be answered by a series of range queries.\
&nbsp;
- Almost any data structure we will use will allow us to answer a nearest neighbor question by:
  - Picking a range in each dimension.
  - Asking the range query.
  - And selecting the point closest to the target within that range.
- Unfortunately, there are two things that could go wrong:
   1. There is no point within that selected range.
   2. The closest point within the range might not be the closest point overall.
 - The general technique we shall use for answering nearest neighbor queries is:
    - To begin by estimating a range in which the nearest neighbor is likely to be found.
    - And executing the corresponding range query.
    - If no points are found within that range, we repeat with larger range.
    - If no points are found within that range, we repeat with a larger range, until `eventually we find at least one point`.
    - We then consider whether there is the possibility that a closer point exists, but that point is outside the range just used.
    - If so, we increase the range just used and retrieve all the points in the larger range, to check.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/nFdOB-WbW6Z0oCT5SkxzE3PG0LNF0FQiFo3QqyPN-NeF5QnzhsZym7rKkPCIyRfRMPt8r0BsZt-U)

#### *kd* - Trees
- A kd tree (k-dimensional search tree) is a **`main-memory data structure`** generalizing the **`binary search tree`** to **`multidimensional data`**.
- A kd-tree is a binary tree in which `interior nodes` have an associated `attribute` *a* and a `value` *V* that splits the data points to two parts:
  - Those with *a*-value less than *V*.
  - Those with *a*-value equal to or greater than *V*.
 - The attributes at different levels of the tree are different, with levels rotating among the attributes of all dimensions.
 - In the classical *kd*-tree, the data points are placed at the nodes, just as in a binary search tree.
 - However, we shall make two modifications in our initial presentation of the idea to make some limited advantage of the block model of storage.\
&nbsp;
1. Interior nodes will have only an attribute, a dividing value for that attribute, and pointers to left and right children.
2. `Leaves` will be `blocks`, with space for as many `records as blocks can hold`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/aPn4CKLaJurCt270uW6LGP-Y2AkpJHJQ02fZjknwUY6bSFxDoaz_kT2KGFTKDSfzWVEOIJK-Meif)\
&nbsp;
- Figure 14.40 suggests how the various interior nodes split the space of points into leaf blocks.
- For example, the `horizontal` line at salary = 150 represents the split at the root.
- The space `below` that line is split vertically at age 60, while the space `above` is split at age 47.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/LZgE_d-roGB5FZscxFLyTKYGHv9O63PkhqkjmhFQy4hmdm5_2ORJzGAA1c-4zEQt6bNBYdzWj_Cf)

#### Example
![enter image description here](https://lh3.googleusercontent.com/cjUECtt6bCffPS1pomToCMOLSZixU9SMGv-ArEOjgpQQdEH908NQNuy-U2XzOyUCn8WaiIe4qVPd)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/48ZGpCS7C4pXGg9MxD0epf09lBHHK9SyOR2rYMnrIjpIXNoG_JpYlWQ9XwN1OEOSrNWXzVAhpKTl)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/mwUy8QVxMTkquVJosymf5l-h1lMfCnSdW84FZzYo8FQeN8gd8PbussAQQhserxYqyvzqst2MHQVf)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/xqyqPTKZiRY4zJJd53qlLjscK9Pn1huhvK_af7LGKWn36V24JX48NG9iytligRXfHOg9UcgmVVlL)

#### Operations on *kd*-Trees



#### Bitmap Indexes
- We begin by thinking that records of a file have permanent numbers, `1, 2, ..., n`.
- Moreover, there is some data structure for the file that lets us find the *i*th record easily for any *i*.
- A ***bitmap index*** for a field ***F*** is a `collection` of `bit-vectors` of length *n* where n is the total number of records, one for each possible value that may appear in the field ***F***.
- The vector for value *v* has 1 in position *i* if the *i*th record has *v* in field ***F*** and it has 0 if there if not.

#### Example
- Suppose a file consists of records with two fields, ***F*** and ***G***, of type `integer` and `string`, respectively.
- The current file has six records, numbered `1 to 6`, with the following values in order: (30, foo), (30, bar), (40, baz), (50, foo), (40, bar), (30, baz).\
&nbsp;
- **Bitmap index for F:** would have three bit-vectors, each of length 6.
  - The first, for value 30, is 110001.
  - The second, for value 40, is 001010.
  - The third, for value 50, is 000100.
- **Bitmap index for G:** would have three bit-vectors, each of length 6.
   - The first, for value foo, is 100100.
   - The second, for value bar, is 010010.
   - Th third, for value baz, is 001001.

#### Motivation for Bitmap Indexes
- It might appear that bitmap indexes require too much space, especially when there are `many different values for a field`, since the total number of bits is the product of the number of records and the number of unique values --> (O(n) space).
- For example, if the field is a key, and there are n records, then n^2 bits are used among all the bit-vectors for that field.
- However, **`compression`** can be used to make the number of bits closer to *n*, **`independent of the number of different values`**.\
&nbsp;
- You might also suspect that there are problems managing the bitmap indexes.
- For example, they depend on the **`number`** of records **`remaining the same throughout time`**.
***

    Advantages of a Bitmap Index
  - They allow us to answer **`partial-match queries`** very efficiently in many situations.
  - In a sense, they offer the **`advantages of buckets`**, where we found the **Movie** tuples with `specified values` in `several attributes` without first retrieving all the records that matched in each of the attributes.\
&nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/071gzKMSXbesN6KZFApRcoZmJqMPXEzIMdMW_hB00XfawIaFhiG6v39HN45MLghL1ZZB3Fe27MgT)\
 &nbsp;
 > Suppose there are bitmap indexes on both attributes `studioName` and `year`.
 
 - Then, we can intersect the vector for `year = 2005` and `studioName = 'Disney'`.
 - That is, we take the `bitwise AND` of these vectors, which will give us a vector with a 1 in position *i* if and only if the *i*th **Movie** tuple is for a movie made by Disney in 2005.
 - If we can retrieve tuples of a **Movie** given their numbers, then we need to read **`only those blocks`** containing one or more of the tuples.
 - To intersect the bit vectors, we must **`read them into memory`**, which requires a disk I/O for each block occupied by one of the two vectors.\
&nbsp;
 - They answer many query types including on specific value, AND, OR, XOR, and range.
 - Bitwise operations are super fast.
 - It performs best when the data has a lot of duplicates.
***

    Bitmap Index and Range Queries

 - Bitmap indexes can also help answer range queries.
 - Consider the gold-jewelry data.
 - Suppose that the twelve points of that example are are records numbered from `1 to 12`.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/FPMoi-BfwOgl49VGz7mrGGdUmRznhFOGmmLDv5vOSJmacK7Kiuipa_xKccLejwas200rZJ_kJhch)\
&nbsp;
- **Age component:** there are `seven` different values:
   - 25: 100000001000.
   - 30: 000000010000.
   - 45: 010000000100.
   - 50: 001110000010.
   - 60: 000000000001.
   - 70: 000001000000.
   - 85: 000000100000.
- **Salary component:** there are `ten` different values.
  - 60: 110000000000.
  - 75: 001000000000.
  - 100: 000100000000.
  - 110: 000001000000.
  - 120: 000010000000.
  - 140: 000000100000.
  - 260: 000000010001.
  - 275: 000000000010.
  - 350: 000000000100.
  - 400: 000000001000.\
&nbsp;
> Suppose that we want to find the jewelry buyers with an age in the range 45-55 and a salary in the range 100-200.
 - We first find the bit-vectors for the **`age values`** in this **`range`**.
   - In this example, there are only two: 010000000100 and 001110000010 for 45 and 50, respectively.
 - If we take their `bitwise OR`, we have a new bit-vector with 1 in position *i* if and only if the *i*the record has an age in the desired age.
 - This bit vector is 011110000110.\
 &nbsp;
 - Next, we find the bit-vectors for the salaries between 100 and 200 thousand, respectively.
 - There are four, corresponding to salaries 100, 110, 120 and 140.
 - Their bitwise OR is 000111100000.\
&nbsp;
- The last step is to take the bitwise AND of the two bit-vectors we calculated by OR.
- That is: 011110000110 AND 000111100000 = 000110000000.
- We this find that only the `fourth` and `fifth` records which are (50,100) and (50,120), are in the desired range.
***

#### SQL for Bitmap Index
```sql
CREATE BITMAP INDEX IndexName ON TableName(ColumnName);
```