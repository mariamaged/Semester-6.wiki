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
 - The access structure is built on the **`binary representation`** of the hashing function result, which is a string of bits.
    - We call this the **`hash value`** of a record.
