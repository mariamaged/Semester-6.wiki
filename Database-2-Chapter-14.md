# Database 2 - Index Structures
> It is not sufficient simply to scatter the `records` that represent `tuples` of a `relation` among `various blocks`.
```sql
SELECT *
FROM R;
```
> We would have to `examine every block` in the storage system to find the tuples of R.

>  A better idea is to `reserve some blocks`, perhaps several whole cylinders, for *R*.

> Now, at least we can find the tuples of *R* without without scanning the entire data store.

- **Index:**
  - Any data structure that takes the value of one or more fields and finds the records with that value "quickly".
  - In particular, an index lets us find a record without having to look at more than a `small fraction` of all possible records.
 - **Search key:**
   - The field(s) on whose values the index is based.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/kl5374L-LhrHnwQcOdK5PxAmu8p0srDXTbgORmWUhnQpVXT5Eg5boHHnTXT7udKLIqW44pxVF5aW)

## 14.1 Index-Structure Basics
- Storage structures consist of ***files***, which are similar to the files used by operating systems.
  -  ***Data file:*** may be used to store a relation, for example.
  - ***Index file:*** 
     - The data file may have one or more index files.
    - Each index file associates values of the search key with `pointers` to the  data-file records that have that value for the attribute(s) of the search key. 
 - **Dense indexes:** meaning there is an entry in the index file for `every record` of the data file.
 - **Sparse indexes:** meaning that only `some of the data records` are represented in the index, often one index entry per block of the data file.
 - **Primary index:** determines the location of the records of the data file.
 - **Secondary index:** does not.
 - For example, it is common to create a primary index on the primary key of a relation.
 - And to create secondary indexes on some of the the other attributes.

### 14.1.1 Sequential Files
- **Sequential file:** 
  - Is created by `sorting` tuples of a relation by their `primary key`.
  - The tuples are then `distributed` among `blocks`, in this order.\
&nbsp;
 - In this example,
   - We imagine that the primary key is an integer.
   - We show only the primary key field.
   - We make the atypical assumption that there is room for only two records in one one block.
   - In this and several other examples, we use integers that are sequential multiples of 10 as keys, although there is surely no requirement that keys form an arithmetic sequence.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/yfNw0h-f-1u2xN_NlM6g0HSSSQRL14R66LU6tX9nx5PLLuUnm_-4kWRvQgZoBtxqAf00Ye08s3D3)

### 14.1.2 Dense Indexes
- If records are sorted, we can build on them using a ***dense index***.
- ***Dense index:*** is a `sequence of blocks` holding only the **search keys  of the records** and **pointers** to the records themselves.
   - `Pointers` are addresses.
   - The index blocks of the dense index maintain these keys in the `same sorted order` as in the file itself.
- Since keys and pointers presumably `take much less space` than complete records, we expect to use `many fewer blocks` for the index than for the file itself.
- The index is especially advantageous when it, but not the data file, `can fit in main memory`.
- Then, by using the index, we can find any record given its search key, with only `one disk I/O per lookup`.

 #### Steps
 1. Given search key value *K*, we search the index blocks for *K*.
 2. When we find it, we follow the associated pointer to the record with key *K*.
 3. It might appear that we need to examine every block of the index, or half the blocks of index, on average before we find *K*.

#### Efficiency
1. The number of index blocks is usually small compared with the number of data blocks.
2. Since keys are sorted, we can use binary search to find *K*. If there are *n* blocks of the index, we only look at <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log_2(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log_2(n)" title="\large log_2(n)" /></a> of them.
3. The index may be small enough to be kept permanently in main memory buffers. If so, the search for key *K* involves only main-memory access and there are `no expensive disk I/O's to be performed`.

### 14.1.3 Sparse Indexes
- A sparse index typically has **one** key-pointer pair per **block** of the data file.
- It thus uses `less space` than a dense index, at the expense of somewhat `more time` to find a record given its key.
- You can only use a sparse index if the **`data file`** is **`sorted by the search key`**, while a dense index can be used for any search key.\
&nbsp;
- In the example,
  - The **first sparse index block** has indexes for the first keys on the first four blocks, which are 10, 30, 50 and 70.
  - The **second sparse index block** has indexes for the first keys on the second four blocks, which are 90, 110, 130, 150.
  - The **third sparse index block** has indexes for the first keys on the third four blocks, which are 170, 190, 210, 230.
![enter image description here](https://lh3.googleusercontent.com/Ci2_5nVyCvWbFi4ZIjPXtqGM-SxU23RR86b85y-IYqJjPmfMtuqxsRnMbikQXdmP6LlXgcdfKpX-)

#### Steps
1. To find the record with search-key *K*, we search the sparse index for the largest key **less than or equal** to *K*.
2. Since the index file is sorted by key, a binary search can locate this entry.
3. We follow the associated pointer to a data block.
4. Now, we must search this block for the key *K*.

### 14.1.4 Multiple Levels of Index
> An index file can cover many blocks.
  - Even if we use binary search to find the desired index entry, we still may need to do `many disk I/O's` to get the record we want.
  - By putting an index on the index, we can make the use of the first level of index more efficient.
  - The same idea would let us place a `third-level index` on the second level, and so on.
  - However, this idea has its limits and we `prefer the B-tree structure` over building many levels of index.\
 &nbsp;
 - In this example, the first-level index is sparse, although we could have chosen a dense index for this first level.
 - However, the second and higher levels **must be sparse**.
 - The reason is that a dense index on an index would have exactly as many key-pointer pairs as the first-level index, and therefore would take exactly as many space as the first-level index.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/aNGDbxNglMiSZgrkTrK50Lq9QpVJYzyabwPgnBtX0zelY25RgFKPObxP-4IW_0PruqiQgchPIfyz)

### 14.1.5 Secondary Indexes
- A secondary index serves the purpose of any index:
   -  It is a `data structure` that facilitates finding records given a `value` for `one or more fields`.
   - However, the secondary index is distinguished from the primary index in that a secondary index **`does not determine`** the **`placement of records`** in the data file.
   - Rather, the secondary index tells us the current location of records; that location may have been decided by a primary index on some other field.
   - An important consequence of the distinction between primary and secondary index is that:
      - `Secondary indexes` are **always dense**.
      - It makes no sense to talk of a sparse, secondary index.
      - Since the secondary index does not influence location, we could not use it to predict the location of any record whose key was not mentioned in the key explicitly.

## 14.3 Dynamic Multilevel Indexes Using B-Trees and B+- Trees
> A **trees** is formed of **nodes**.
- Each node in the tree, except for a special node called the `root`, has `one` **parent node** and `several-zero or more`-**child nodes**.
  - **Root node:** has no parent node.
  - **Leaf node:** a node that does not have any child nodes.
  - **Non-leaf node:** is called an **internal node**.
  - The **level** of a node is always `one more` than the level of its parent, with the level of the `root node` being `zero`.
  - A **subtree** of a node consists of that node and all its descendant nodes-its child nodes, the child nodes of its child nodes, and so on.
   - A precise `recursive` definition of a subtree is that it consists of a `node n` and the `subtrees of all the child nodes of n`.\
 &nbsp;
  - Usually, we display a tree with the `root node at the top`.
  - One way to implement a tree is to have `as many pointers in each node as there are child nodes of that node`.
  - In some cases, a `parent pointer` is also stored in each node.
  - In addition to pointers, a node usually contains some kind of `stored information`.
  - When a multi-level index is implemented as a tree structure, this information includes the values of the file's indexing field that are used to guide the search for a particular record.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/PkjkI5Eq4ylCuAb3mGdc-gOqdhDRoGU0J8KanZwa6RDmL-ee99dEsZv_uo66CidN0Qt79Cl3D8X1)


### 14.3.2 B+ Trees

    Difference between B-trees and B+-trees

- In a B-tree:
   - **`Every value`** of the **`search field`** appears `once at some level in the tree`, along with a **`data pointer`**.
- In a B+ tree:
   - **`Data pointers`** are stored `only at the leaf nodes of the tree`.
- Hence, the **`structure`** of leaf nodes differs from the **`structure`** of internal nodes.\
&nbsp;
 - The leaf nodes have an entry for **`every value`** of the **`search field`**, along with a **`data pointer`**:
    - To the record if search field is a key field.
    - A block containing pointers to the data file records if the search field is a nonkey field.
 - The `leaf nodes` of the B+-trees are usually `linked together` to provide `ordered access` on the search field to the  records.
 - Some search field values from the nodes are *`repeated`* in the internet nodes of the B+ trees to guide the search.\
&nbsp;
#### Structure of  Internal Nodes in B+ Trees
> The structure of the *internal nodes* of a B+ tree of `order p` is as follows:
1. Each internal node is of the form:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/RbECFvkFzF3p9FGXuUkquP1ede2wU-86mwXvJ0qzS6PtUKoMM_aIXb1lr0pm3j1I36EXT3FOpaSH)\
where q <= p and each <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_i" title="\large P_i" /></a> is a **tree pointer**.
2. Within each internal node, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;K_1&space;<&space;K_2&space;<...<K_{q-1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;K_1&space;<&space;K_2&space;<...<K_{q-1}" title="\large K_1 < K_2 <...<K_{q-1}" /></a>.
3. For all search field values X in the subtree pointed at by <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_i" title="\large P_i" /></a>, we have <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;K_{i-1}&space;<=&space;X&space;<&space;K_{i}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;K_{i-1}&space;<=&space;X&space;<&space;K_{i}" title="\large K_{i-1} <= X < K_{i}" /></a> for <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;1&space;<=&space;i&space;<=&space;q" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;1&space;<=&space;i&space;<=&space;q" title="\large 1 <= i <= q" /></a>.
4. Each internal node has at most p tree pointers.
5. Each internal node has, except the root, has at least <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\ceil[p/2]" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\ceil[p/2]" title="\large \ceil[p/2]" /></a> (`ceil`) tree pointers. The root node has at least two tree pointers if is an internal node.
6. An internal node with q pointers, q <= p, has q-1 search field values.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/BSNqidXM5A8EvS9JhM_6rPnVi5Rzw0eFcVh3tBrfXQrEamPWSw4CkAGROEcMbRsmaSHRt3MmHhRp)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/oH5Da5g8_WpeH-X0Jg5IYAMey8nLTFGAMYG1LN6J4o2UpA_Yrs3tlhSOtf42AjkERjNVYqVNIXsy)

> The structure of the *leaf nodes* of a B+ tree of order p is as follows:

1. Each leaf node is the form:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/8D_mikvLvWujvI0C-GiexE-pCQ9ykm6DfJN5Vb4r7qGVpO8Fem5P_QdZwDYgFhcTSoj-FY8307HI)\
where q <= p, each <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Pr_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Pr_i" title="\large Pr_i" /></a> is a data pointer, and <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;P_{next}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;P_{next}" title="\large P_{next}" /></a> points to the leaf node of the B+tree.
2. Within each leaf node, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;K_1&space;<&space;K_2&space;<&space;...&space;<&space;K_{q-1},&space;q&space;<=p" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;K_1&space;<&space;K_2&space;<&space;...&space;<&space;K_{q-1},&space;q&space;<=p" title="\large K_1 < K_2 < ... < K_{q-1}, q <=p" /></a>.
3. Each <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;Pr_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;Pr_i" title="\large Pr_i" /></a> is a **data pointer** that points to the record whose search field value is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;K_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;K_i" title="\large K_i" /></a> or to a file block containing the record (or to a block of record pointers that point to records whose search field value is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;K_i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;K_i" title="\large K_i" /></a> if the search field is not a key).
4. Each leaf node has at least <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;\ceil[p/2]" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;\ceil[p/2]" title="\large \ceil[p/2]" /></a> pointers (`floor`). The number of keys is (`equal + 1 for the Pnext pointer`).
5. All leaf nodes are **`at the same level`**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/TQwhH_3RhiBQpyUsUz25QJipmrOpWxewlJjjVrzmj1seJ_QXg1Ey9FMBE27pJtntSTbs2zSTQ7sr)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/TQwhH_3RhiBQpyUsUz25QJipmrOpWxewlJjjVrzmj1seJ_QXg1Ey9FMBE27pJtntSTbs2zSTQ7sr)


#### 14.3.2.1 Application of B+ Trees
- The B-tree is a **`powerful tool`** for building **`indexes`**.
- The sequence of pointers at the leaves of a B-tree can play the role of any of the pointer sequences coming out of an index file.

> **Examples:**
1. The search key of the B-tree is the primary key for the data file, and the index is dense. That is, there is one key-pointer pair in a leaf for every record of the data file. The data file may or may not be sorted by primary key.
2. The data file is sorted by its primary key, and the B-tree is a sparse index with one key-pointer pair at the a leaf for each block of the data file.
3. The data file is sorted by an attribute that is not a key, and this attribute is the search key for the B-tree. For each key value K that appears in the data file there is one key-pointer pair at a leaf. That pointer goes to the first of the records that have K as their sort-key value.

#### 14.3.2.2 Lookup in B-trees
> We now revert to our assumption that there are `no duplicate keys` at the leaves.

> We also suppose that the B-tree is a `dense index`, so every search-key value that appears in the data file will also appear at a leaf.

> These assumptions make the discussion of B-tree **`operations`** `simpler`, but is `not essential` for these operations.

- Suppose that we have a B-tree index and we want to find a record with search key value ***K***.
- We search for ***K*** `recursively`, starting at the root and ending at a leaf.
- The search procedure is:\
&nbsp;
##### BASIS
- If we are at a leaf, look among the keys there. If the *i*'s key is ***K***, then the *i*'s pointer will take us to the desired root.
##### INDUCTION
- If we are at an interior node with keys ***K1, K2,...,Kn***, follow the rules given to decide which of the children of this node should next be examined. That is, there is only one child that could lead to a leaf with key ***K***.
- If **`K < K1`**, then it is `first child`, then it is the first child, if **`K1 <= K < K2`**, it is the second child, and so on.
- Recursively apply the search procedure at this child.

##### Example
- Suppose that we have B-tree of Figure 14.13,\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/orSNRE5cXvldyh515Y4olZJFuWayN7kyY3u_lnE41egxTc5QG2x0WLka06W9kxtTizqjK3lmtuFR)\
and we want to find a record with search key 40.
- We start with the root, where this only one key, 13.
- Since 13 <= 40, we follow the second pointer, which leads us to the second-level node with keys 23, 31, and 43.
- At that node we find 31 <= 40 < 43, so we follow the third pointer.
- We are thus lead to the leaf with keys 31, 37, and 41.
- If there had been a record in the data file with key 40, we would have found key 40 at this leaf.
- Since we do not find 40, we conclude that there is no record with key 40 in the underlying data.

#### 14.3.2 Range Queries
- Typically, **`range queries`** have a term in the WHERE-clause that compares the search key with `a value` or `set of values`, using one of the `comparison operators` other than **=** or **<>**.
- Examples of range queries using a search-key attribute ***k*** are:
```sql
SELECT * FROM R
WHERE R.k > 40;
```

```sql
SELECT * FROM R
WHERE R.k >= 10 AND R.k <= 25;
```

- If we want to find all keys in the range `[a,b]` at the leaves of a B-tree, we do a lookup to find the key *a*.
- Whether or not it exists, we are lead to a leaf where *a* could be, and we search the leaf for keys that are *`a or greater`*.
- Each such key we find has an associated pointer to one of the records whose keys is in the desired range.
- As long as we do not find a key greater than *b* in the current block, we follow the pointer to the next leaf and repeat our search for keys in the range [a,b].\
&nbsp;
- The above search algorithm also works if *`b`* is *`infinite`*, i.e., there is only one lower bound and **`no upper bound`**.
   - In that case, we search all the leaves from the one that would hold key *a* to the end of the chain of leaves.
 - If *`a`* is *`negative infinity`* (that is, there is an upper bound on the range but **`no lower bound`**), then the search for "minus infinity" as a search key will always take us to the `first leaf`.
   - The search then proceeds as above, stopping only when we pass the key *b*.

##### Example
- Suppose that we have B-tree of Figure 14.13,\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/orSNRE5cXvldyh515Y4olZJFuWayN7kyY3u_lnE41egxTc5QG2x0WLka06W9kxtTizqjK3lmtuFR)\
&nbsp;
and we are given the range (10,25) to search for.
- We look for key 10, which leads us to the second leaf.
- The first key is less than 10, but the second, 11, is at least 10.
- We follow its associated pointer to get the record with key 11.
- Since there are no more keys in the second leaf, we follow the chain to the third leaf, where we find keys 13, 17, and 19.
- All are less than or equal to 25, so we follow their associated pointer and retrieve the records with these keys.
- Finally, we move to the fourth leaf, where we find key 23.
- But the next key of that leaf, 29, exceeds 25, so we are done with our search.

#### 14.3.2.5 Insertion into B-Trees
> The insertion is, in principle, recursive.

> When we insert a new key into B-tree, the `corresponding record` will be inserted into the file being indexed by the B-tree.
- We try to `find a place` for the new key in the `appropriate leaf`, and we put it there `if there is room`.
- If there is `no room` in the `appropriate leaf`, we `split the leaf into two` and **`divide the keys between the two nodes`**, so each is **`half full or just over half full`**.
- The splitting of nodes at one level appears to the **level above** as if a `new` **key-pointer pair** needs to be inserted at that higher level. We may thus recursively apply this strategy to insert at the next level: if there is room, insert it; if not, split the parent node and continue up the tree.
- As an exception, if we try to insert into the **`root`**, and there is no **`room`**, then we `split the root into two nodes` and create a **new root** at the next higher level; the new root has the two nodes resulting from the split as its children.\
&nbsp;
#### Example 1 
![enter image description here](https://lh3.googleusercontent.com/54_f_2GoEnr7snwL0v_MGBIXqtPlSj7pfI13Oi5VaNFqYc3InfvFvY6MozIrdmSn4_0wxhs5IE1v)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/hiybbLfwR6S-IFYuJ2Q5Ys2hfV_-XUucykU8XXH3uE0sfbNfjLR6An9ao0JVRUYipc_D6kk43Umw)
#### Example 2
![enter image description here](https://lh3.googleusercontent.com/bPmSpvEEBUfrYJytTatw19dMglDkVhaIC_WFgDKECeX11yauRa9pHQ3riwGKuOD-mNvsevuq9wbe)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/iKpIVjxjiJsX-OPt8QHUiTx0XJhe6I7YfUr6gPPneZxpDcCR9v4Lp9Sxq4CtY3uON2gFEoOYzdXl)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/XKx3BcXPRCnrIB54anj9xHEUZc6dSUoJ8H-lqmK93n7vgRaFxXIrIfEYe3lgwelDkSBRwl4EtDHj)

#### Example 3
![enter image description here](https://lh3.googleusercontent.com/ZPAYx5j8XGm7cj4BJquJlV_C8Z1OsgAxTvPYT_cP7pVTJQELFzzQAOGHfx1hfODGhaRRPLd0Gam4)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/gr-VCoC_igV9U0ij0mQ4sTCfEnrPpssWt2AFPmoKGA-KuligVOky1y5U2UldsbZqW6zd8e1O5JAM)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/SslOdv0-45w90GataFZCCkjUwJRHX5d7t6E6YPwnc3_ybBVUuTmteXW9T5zEfZnXcjqEBskXRI6H)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/dZhMKa_Mou5wFTC9Lxk9OQ6h8ALH4tsIQ8SAcGKffuL2qMriRDmQSfOXCMAn-FCKuxQOTQ6Jpb7A)

#### Example 4
![enter image description here](https://lh3.googleusercontent.com/NN63HmZu5Jz0UtA2gL3vhHCU8ZagKXIAhwG-dOb_s8LsGeR8GdrhcmUHrdoKxCkJku2LoL0uqTun)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/f_FDYDsoyzsRrBx5kb17RhkXpHw7i_f-yeySI66U-AGJJFfcMc3NoUN4ZM4sZK6yCXVpLufOaSiy)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/brQ9hVYO7iOnA-t_7uHgtHmzWAHnhjNnK9f3tpYc58KihGRCFhjsolab_77cFL3Lo7aJfX5tOEXj)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/akF_S39RiPw1-tJ3TYFEtZCt66nSzG9T132PaupK7h2-NjguFooiq8hGhhGyuVM7_dZX8aOQCdIV)

#### Summary
##### Non-leaf
| |Max | Min |  
|--|--|--|
| Pointer | p | ceil of (p/2) | 
| Key | p - 1 | ceil of (p/2) -1 |

##### Leaf
| |Max | Min |  
|--|--|--|
| Pointer | p | floor of (p/2) + 1| 
| Key | p - 1 | floor of (p/2) |

##### Root
| |Max | Min |  
|--|--|--|
| Pointer | p | 1| 
| Key | p - 1 | 1 |