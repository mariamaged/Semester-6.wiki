# Database 2 - Hash Tables
- **Hash file:** organization which provides very fast access to records on certain search conditions.
   - The search condition must be an **`equality condition`** on a **`single field`**, called the **`hash field`** of the file.
## Primary Hash Tables
- In most cases, the hash field is also a key field of the file, in which case it is called the **`hash key`**.
- **Hashing function/ randomizing function:** is applied to the hash field value of a record and yields the **`address`** of the **`disk block`** in which the record is stored.
- A search for the record within the block can be carried out in a **`main memory buffer`**.
- For most records, we need only a **`single-block access`** to retrieve that record.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/bUGAg6o9kRks84Dup2P2Ld1oHaVCYyvmcGxpIkJf-M62DfUZc62PizRDRCyQmIh2mvvwPSUGbTF4)
## Secondary-Storage Hash Tables
- **Hash function/ randomizing function:** takes a search key (the **hash key**) as an argument and computes from it an **`integer`** in the range **`0 to B-1`**, where *B* is the **`number of buckets`**.
- Non-integer hash field values can be transformed into integers before the mod function is applied.
   - For character strings, the numeric (ASCII) codes associated with characters can be used in the transformation-for example, by multiplying those code values.\
&nbsp;
- One common hash function is the **`h(k) = k mod B`**.
- One technique, called **`folding`**, involves applying an arithmetic function such as **`addition`** or a logical function such as **`exclusive or`** to **`different portions`** of the hash field value.\
&nbsp;
- The problem with most hashing functions is that they do not guarantee that distinct values will hash to distinct addresses, because the **hash field space**- the number of possible values a hash field can take- is usally much longer than the **address space**-the number of available addresses for records.
   - The hashing function maps the hash field space to the address space.\
&nbsp;
- A **collision** occurs when the hash field value of a record that is being inserted hashes to an address that already contains a `different record`.
- In this situation, we must insert the new record in some other position, since its hash address is occupied.
- The process of finding another position is called **collision resolution**.

#### Collision Resolution
1. **Open Addressing:** proceeding from the occupied position specified by the hash function, the program checks the subsequent positions in order until an unused (empty) position is found.
2. **Chaining:** For this method, `various overflow locations` are kept, usually by extending the array with a number of overflow positions.
    - In addition, a `pointer field` is added to each record location.
    - A collision is resolved by placing the new record in an unused overflow location and setting the pointer of the occupied hash address location to the address of that overflow location.
    - A linked list of overflow records for each hash address is thus maintained.
3. **Multiple Hashing:** The program applies a second hash function if the first results in a collision.
    -  If another collision results, the program uses open addressing or applies a third hash function and then uses open addressing if necessary.
- Each collision resolution method requires its own `algorithms` for `insertion, retrieval, and deletion of records`.\
&nbsp;
 - The goal of a good hashing function is to `distribute the records uniformly` over the address space so as to (1) `minimize collisions` while (2) `not leaving many unused locations`.
 - **`Simulation`** and **`analysis studies`** have shown that it is usually best to keep a hash table between `70 and 90 percent full` so that the number of collisions remains low and we do not waste too much space.\
&nbsp;
 - Hence, if we expect to have ***r*** records to store in the table, we must choose ***M*** locations for the address space such that (r/M) is between 0.7 and 0.9.
 - It may also be useful to choose a `prime number for M`, since it has been demonstrated that this distributes the hash address better over the address space when the mod function is used.

### External Hashing for Hard Disks
- To suit the characteristics of disk storage, the target address space is made up of **buckets**, each of which holds **multiple records**.
  - A bucket is either `one disk block` or a `cluster of contiguous blocks`.
  - The hashing function maps a key into a relative bucket number, rather than assign an absolute block address to the bucket.
  - A **`table maintained in the file header`** converts the bucket number into the corresponding disk block address.\
&nbsp;
 - The collision problem is less severe with buckets, because as many records as will fit in a bucket can hash to the same bucket without causing problems.
 - However, we must make provisions for the case where a bucket is filled to a capacity and a new record being inserted hashes to that bucket.
 - We can use a variations of chaining in which a pointer is maintained in each bucket to a **`linked list of overflow records for the bucket`**.
    - The pointers in the linked list should be **record pointers**, which include both a (1) `block address` and a (2) `relative record position within the block`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/qJjKPx1ULw-RsCmFlHKIimql4ryDz9ehNSkMOX0LHgIiYZYeykrTv1LS0DhFC-QsE9O6lKd4CFD1)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/qOtE-3Ia1j79wkOLwWouvjrHrheWa2x22HFwCz9Ng-EyGKpRq51IpfLLxEnepmN4yCdj3JO3xwRz)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/BZnzHyadDqecpX84nAPf9RrJ-7CjWOnX6G2Xd9llI0kzZkkS97PRmcMyJ4ffDdMdYz03BwC-SUTg)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/PIFgMGD-5RZ7EBOYg8bYgajmZ5kzCBaPkxLbjf5ZOA9CYna17oJhAUp57gqd7fVaV8Ly8Hd_NlRY)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/ETgVIjdFd7ZUGG-Vb7aCXEKleBOOTU1Jza1MMvMNn2WKiaGlOEAUHaL1eobmdrIjLYSv2E5q9w9P)
***

    Advantages

- Hashing provides the **`fastest possible access`** for **`retrieving an arbitrary record`** given the value of its hash field.
***

    Variants

- Although most good hash functions do not maintain records in order of hash field values, some functions-called **order preserving**-do.
- A simple example of an order preserving hash function is to:
  - Take the leftmost three digits of an invoice number field as the hash address and keep the records sorted by invoice number within each bucket.
***

    Static Hashing
- The hashing scheme described is called **static hashing**.
  - Because a `fixed number of buckets M is allocated`.
  - This can be a `serious drawback` for dynamic files.
  - Suppose that we allocate *M* buckets for the address space and let *m* be the `maximum number of records that can fit in one bucket`, then at most `(m * M) records` will fit in the allocated space.
  - **Case 1:** If the number of records turns out to be substantially fewer than (m * M), we are left with a lot of `unused space`.
  - **Case 2:** On the other hand, if the number of records increases to be substantially more than (m * M), numerous collisions will result and retrieval will be slowed down because of the long lists of overflow records.
  - In either case, we may have to change the number of blocks M allocated and then use a new hashing function (based on the new value of M) to redistribute the records.
  - These organizations can be quite time consuming for large files.
***

    External hashing deletion/updating
 - When using external hashing, searching for a record given a value of some field other the hash field is `expensive` as in the case of an ordered file.
 - `Record deletion` can be implemented by removing the record from its bucket.
   - If the bucket has an overflow chain, we can move one of the overflow records into the bucket to replace the deleted record.
 - Modifying a record's field value depends on two factors:
   1. The search condition to locate the record.
   2. The field to be modified.
 - If the search condition is an equality comparison on the the hash field, we can locate the record efficiently by using the hashing function; otherwise, we must do a **`linear search`**.
 - A `nonhash field can be modified` by changing the record and rewriting it in the same bucket.
 - `Modifying the hash field` means that the record can move to another bucket, which requires:
    - Deletion of the old record
    - Followed by insertion of the modified record.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/jJa7ApF3a5aV3yyCkV4TZDm14pmzhTKpqbzAaQljjyRz60F7ru8FpI4alIbA4jF0RmBMYxUGSwUA)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/k_7zm50O_T-iQ75ZrUsH0_frwPlxcdwiNBDS7cXisINPyXeSReCIJl4cYVfP0fJFrDe3EIX4x-AA)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/e6__HwDvuiaE9QIx3QYdB64M8ZEn85is-EbLUKV5t3YD9hLhNTno-urPpp-8Rgep-V30F9akIyzO)

## Dynamic Hashing
 - These hashing schemes take advantage of the fact that the result of applying a hashing function is a **`nonnegative number`** and hence can be represented as an **`binary number`**.
 - The access structure is built on the **`binary representation`** of the hashing function result, which is a **`string of bits`**.
- We call this the **`hash value`** of a record.

### Extensible Hashing
![enter image description here](https://lh3.googleusercontent.com/T-VofDMNI21eUSku-iHHG6MEWBKUAQdXKGnE96x9F9npxNrpdGxIzgKZZf1sHo5qoQkKc7zmQapC)\
&nbsp;
- A type of **directory**- an array of **`2^d`** bucket addresses-is maintained, where *`d`* is called the **global depth** of the directory.
- The **integer value** corresponding to the **`first (high-order)`** *d* bits of a hash value is used as an index to the array to determine a directory entry, and the address in that entry determines the bucket in which the corresponding records are stored.
- However, there does not need to be a distinct bucket for each of the 2^d directory locations. 
  - A **local depth d'**-stored with each bucket-specifies the number of bits on which the bucket contents are based.
 - The value of *d* can be increased or decreased by one at a time, thus doubling or halving the number of entries in the director array.
    - **Doubling** is needed if a bucket, whose local depth d' is equal to the global depth, **`overflows`**.
    - **Halving** occurs if d>d' for all the buckets after some deletions occur.
  - Most record retrievals require two block accesses-one to the directory and the other to the bucket.
***
### Rephrasing from Other Book
1. There is a level of `indirection` for the buckets.
    - That is, an array of pointers to blocks represents the buckets, instead of the array holding the data blocks themselves.
2. The array of pointers can grow.
    - Its length is always a `power of 2`, so in a `growing step` the `number of buckets doubles`.
3. However, there does not have to be a data block for each bucket.
   - Certain buckets can share a block if the total number of records in these buckets can fit in the block.
4. The hash function *h* computes for each key a sequence of *k* bits for some large *k*, say 32.
   - However, the bucket numbers will at all times use some smaller number of bits, say *i* bits, from the beginning or end of this sequence.
    - The bucket array will have 2^i entries when *i* is the number of bits used.
### Insertion into Extensible Hashtable
1. If d' < d and an overflow occurs, then nothing needs to be done to the bucket array. We:
  - Split Block B into two.
  - Distribute records in B to the two blocks, based on the value of their **`(j+1)st bit`** - records whose key has 0 in that bit stay in *B* and those with 1 there go to the new block.
  - Put **`(j+1)`** in each block's "nub" d' local depth header to indicate the number of bits used to **`determine membership`**.
  - Adjust the pointers in the bucket array so entries that formerly pointed to *B* now point either to *B* or the new block, depending on their (j+1)st bit.
  - Note that splitting block *B* may not solve the problem, since by chance all the records of *B* may go into one of the two blocks into which it was split.
     - If so, we need to **`repeat the process`** on the overfull block, using the **`next higher value`** of *j* and the block that is still overfull.
     - Or, we can use overflow chains if there are many duplicate values.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/rAxoiblKYvLW6iH5b-djRKDlwAPkjIVjCk9YQbyaMjwMz_jEswffv5udr_EQ_zVHazkPygKN6sUq)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/6wbYVl5WeMGPBk91W7LWCZOAEJNtBpua28N9mCmJ86s4iFF_opxt7eDby-fyy77DRlUup1OlfYsR)

#### Examples
![enter image description here](https://lh3.googleusercontent.com/_iHVbDIWKxT-8SY91EEtq_NDtsLrVIhfmUHiIp6krklX12nqoCB6eGqaGKi56s1cCEW43T_nJJu7)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/wvGpZ3iuvWBRO5O62r83HzW7hujokjqm6DeNdRaI_3O5qLOTaj3KxaXJgjcFZTGI1ZQ0hDQlZNAH)

#### Example Doubling the Global Depth [Because of Overflow of a Bucket With Local Depth Equal to Global Depth]
##### Example 1
![enter image description here](https://lh3.googleusercontent.com/EgnZmRlHxI9vyvUrEHWY1jLwO4By65ttiDeks1QdtojHhgf84CdQwliJ7_85eBj-bwKWHf7gDuR2)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/LBhy40bL4Ve13FtyeqMwivqgOQvW4A8gwplI8oM7gdskzOX_KQkGOHj7dVrak6d4ZWPxP7vJ852l)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/xHFb67d0f4VIDvMv0ZzcWO3_rTYrWT0ipuqJf6FUzdOb0BYqgaXisvSbdMlG8PLF7ft6rPTxJNUv)

##### Example 2
![enter image description here](https://lh3.googleusercontent.com/ClDSJX8hFgC7GmaIXPxKUWCuM3_j0qMZBgqKhtg41gjXlUuj267Ig6uiADuwkfyIj14B2Zi1Fmgc)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/5xoXBZLBCr85oW7hE0ncTFFOq6rnSdhzy06dNdbyaPwGpi_aFVCTZJ0zUyzORXsIcWhqAPOHYxf6)

#### Example Overflow of Bucket With Different Local Depth than Global Depth
![enter image description here](https://lh3.googleusercontent.com/FTOOe1bEs7i081-IEt9cjYTxXBGefeqwwseVfTwYi8XKRemhiQOVYTXu1vUH61BSGTpkL5Bn5EEj)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/HIeZ3TFXK7u5oN9Pm6sGoSUKtmNabyVYnvV1ZiGhZgvIYma9CudF6lqORBrS_C2FO-l1lUI2t2PU)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/MiqHSi_IApKc0TPfvf7f21CCTZwzlu7t5NkLk60V3nkQZ9EgxBZim_op2rVTZ8DNHjkLrAJ_lVRm)
***

    Advantages of extensible hashing
1. The `performance` of the `file` `does not degrade` as the `file grows`, as opposed to `static external hashing` where collisions increase and the `corresponding chaining causes additional accesses`.\
&nbsp;
2. In addition, `no space is allocated` in extendible hashing for `future growth`, but additional buckets can be allocated `dynamically as needed`.
   - The **space overhead** for the **`directory table`** is **`negligible`**.
   - The maximum directory size is **`2^k`**, where *k* is the **`number of bits in the hash value`**.\
&nbsp;
3. Another advantage is that splitting causes `minor reorganization` in most cases, since only the records in one bucket are redistributed to the two new buckets.
    - The only time a reorganization is more expensive is when the directory has to be doubled (or halved).\
&nbsp;
4. When looking for a record, we never need to search **`more than one data block`**.\
&nbsp;
5. We also have to examine an entry of the **`directory`**, but if the directory is **`small enough`** to be kept in **`main memory`**, then there is no disk I/O needed to access the directory.
***

    Disadvantages

1. A disadvantage is that the directory must be searched before accessing the buckets themselves, resulting in **`two block accesses`** instead of one in static hashing.
   - This `performance penalty` is considered `minor` and hence the scheme is considered quite `desirable for dynamic files`.\
&nbsp;
7. When the directory needs to be doubled in size, there is `substantial amount of work to be done` (when *i* is large). This work `interrupts access to the data file`, or makes `certain insertions appear to take a long time`.\
&nbsp;

9. When the directory is doubled in size, it may no longer fit in main memory, or may crowd out the other data that we would like to hold in main memory. As a result, a system that was performing well might suddenly start using more disk I/Os per operation.
10. If the number of records per block is small, then there is likely to be one block that needs to be split well in advance of the logical time to do so. For instance, if there are `two records per block` as in our running example, there might be one sequence of 20 bits that begins the key of three records, even though the total number of records is much less than 2^20. In that case, we would have to use i = 20, and a million-bucket array, even though the number of blocks holding records was much smaller than million.

### Linear Hashing
- The idea behind linear hashing is to allow a hash file to expand and shrink its number of buckets dynamically ***without needing*** a directory.
- This strategy grows the number of buckets more slowly.\
&nbsp;
 > Suppose that the file starts with M buckets numbered 0,1, ..., M - 1 and uses the mod hash function h(K) = k mod M.

> This hash function is called the `initial hash function h_i`.

> Overflow because of collisions is still needed and can be handled by maintaining individual overflow chains for each bucket.

- However, when a collision leads to an overflow record in any file bucket, the **first** bucket in the file-bucket 0- is split into two buckets:
   - The original bucket 0.
   - A new bucket M at the end of the file.
- The `records` originally in bucket 0 are `distributed` between the two buckets based on a different hashing function **`h_i+1(k) = k mod 2M`**.
- A key function property of the two hash functions h_i and h_{i+1} is that any records that hashed to bucket 0 based on h_i will hash to either bucket 0 or bucket M based on h_{i+1}.
- This is necessary for linear hashing to work.\
&nbsp;
#### Principals of Linear Hashing
- The number of bits used to number the entries of the bucket array is [<a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log_2(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log_2(n)" title="\large log_2(n)" /></a>], where **n** is:
   - The **`current number of buckets`**.  
  - Always chosen so the `average number` of `records per bucket` is a `fixed fraction`, say `80%`, of the number of records that fill one block.
- These bits are always are taken from the **`right (low-order) end of the bit sequence`** that is produced by the hash function.\
&nbsp;
- Since blocks `cannot always be split`, `overflow blocks are permitted`, although the average number of overflow blocks per bucket will be much less than 1.
 - Suppose *i* bits of the hash function are being used to number array entries, and a record with key *K* is intended for bucket <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a_1a_2a_3...a_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;a_1a_2a_3...a_3" title="\large a_1a_2a_3...a_3" /></a>; that is, <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a_1a_2a_3...a_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;a_1a_2a_3...a_3" title="\large a_1a_2a_3...a_3" /></a> are the last i bits of h(K).
   - Then let <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;a_1a_2a_3...a_3" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;a_1a_2a_3...a_3" title="\large a_1a_2a_3...a_3" /></a> be *m*, treated as an *i-bit binary integer*. 
   - If m < n, then the bucket numbered *m* exists, and we place the record in that bucket.
   - If <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;n&space;<=m&space;<&space;2^i" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;n&space;<=m&space;<&space;2^i" title="\large n <=m < 2^i" /></a>, then the bucket *m* does not yet exists, so we place the record in bucket <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;m&space;-&space;2^{i-1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;m&space;-&space;2^{i-1}" title="\large m - 2^{i-1}" /></a>.

#### Example
![enter image description here](https://lh3.googleusercontent.com/FEosazi6rN-TaAiI1szO8AuxQzmVi_uOSPEwaGEDgrTHcrsI69zyIHXItkVXyQ_MTCbMXD1263BY)\
&nbsp;
 - All records whose hash value ends in 0 go in the first bucket.
 - Those whose hash value ends in 1 go in the second.\
&nbsp;
 - The ratio `r/n` will be limited so that the typical bucket will need about `one disk block`.
 - We shall the policy of choosing *n*, the number of buckets, so that there are no more than **`1.7n`** records in the file; i.e., **`r <= 1.7n`**.
 - That is, the since blocks hold two records, the average occupancy of a bucket does not exceed 85% of the capacity of a block.



