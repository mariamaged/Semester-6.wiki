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
 - **Sparse indexes:** meaning that only some of the data records are represented in the index, often one index entry per block of the data file.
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
3. The index may be small enough to be kept permanently in main memory buffers. If so, the search for key *K* involves only main-memory accessand there are `no expensive disk I/O's to be performed`.

### 14.1.3 Sparse Index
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
