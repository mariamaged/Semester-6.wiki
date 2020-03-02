# Database - PA 1
## Question 1 - True or False
1. When a sparse index is used, each record must have an entry in the index.
- **False**. 
- Each block/page must have an entry in the index.
2. One level secondary index must be dense.
 - **True**.
 - Because these indexes are for columns other than the one the table is sorted with.
3. Considering 2 levels of secondary indexes , any of them can be either sparse or dense.
  - **False**.
  - The first level has to be dense.
4. You can only use a sparse index if the table is sorted by the search key, while a dense index can be used for any search key.

 - **True**.
 - Sparse indexes are given a sense of location as where the data is, so they can only work if the keys are sorted.

5. A type of index, which is based on any candidate key or a non-key field which may have duplicate values and is not clustered or sorted by this key, can be classified as a primary index.
- **False**.
- Any index built on a column that is not used to sort the table is considered a secondary index.

## Question 2
- Suppose blocks hold either `3 records` or `10 key-pointer pairs`.
- As a function of *n*, find the number of records, and how many blocks do we need to hold a data file and:
1. A dense index.
2. A sparse index.

### Solution
#### Dense Index
- For dense index, we need a key-pointer pair for each record, and so we will need (n/10) blocks.
- For the data, we will need (n/3) blocks.
- The total number of blocks will be (13n/30 blocks).
#### Sparse Index
- For sparse index, we need a key-pointer pair for each of the data block, and so we will need (n/30 blocks).
- For the data, we will need (n/3 blocks).
- And so, the total number of blocks will be (11n/30).

## Question 3
 - Repeat the exercise above if we use as many levels of index as is appropriate, until the first level of index has only one block.
### Solution
#### Dense Index
- For dense, we will need <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log_{10}(n)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log_{10}(n)" title="\large log_{10}(n)" /></a> levels, therefore, the total number of blocks is:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/G7DXKf4BInb3_9L7oeDWullvZ88oyf7zX2pPjWEX4yFgSE6gl57jK5ZdnRk2A5A7gEg7h_MYzpXB)

#### Sparse Index
- For sparse, we will need <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log_{10}(n/3)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log_{10}(n/3)" title="\large log_{10}(n/3)" /></a> levels as well, therefore the total number of blocks is:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/BjipOjEQpAaTOZuZDYWRa20ACCKEigsKANI0XZnkvLd_Tyt6uizEWtaDaM2WvWOnM1HgKwJTdQ7y)

## Question 4
- Assume that a page can hold up to **`two rows`**. If we have a Table D with 16 row with the following keys:
  - **D = 50; 80; 100; 100; 100; 150; 150; 200; 200; 300; 410; 410; 410; 420; 430; 450**.
 - Build a 3-level index on D, one of which must be dense. Clearly explain how you handle duplicates.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/mnlduSptDl2bbWPk3c2Uwxt7iZKMv9dTvoL4QgcgjL5Hj-FNDyBtH6yOELu_fmuJ83KiqOifaro5)