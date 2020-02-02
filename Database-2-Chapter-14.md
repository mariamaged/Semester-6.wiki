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