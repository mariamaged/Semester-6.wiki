# Database 2 - Storage and DBMS
## 13.2.1 Mechanics of Disks
> There are two principal moving pieces of a disk drive:
>   1. **Disk Assembly**.
>   2. **Head Assembly**.

    Disk Assembly

#### Platters
- The `disk assembly` consists of one or more circular `platters` that rotate around a central `spindle`.
- The upper and lower `surfaces` of the platters are covered with a thin layer of magnetic material, on which bits are stored.
  - 0's and 1's are represented by different patterns in the magnetic material.
- A common diameter for disk platters is `3.5 inches`, although disks with diameters from an inch to several feet have been built.\
&nbsp;
#### Tracks and Cylinders
- The disk is organized into `tracks` which are `concentric circles` on a single platter.
- The tracks that are at a fixed radius from the center, among `all of the surfaces`, form one `cylinder`.
- Tracks occupy most of a surface, except for the region closest to the spindle, as can be seen by the top view.
- The density of data is much greater along a track than radially.\
&nbsp;
#### Sectors and Blocks
- Tracks are organized into `sectors`, which are `segments` of the circle separated by **`gaps`** that are **`not magnetized`** to represent either 0's or 1's.
- The sector is an `indivisible` unit, as far as reading and writing the disk is concerned.
- Should a portion of the magnetic layer be corrupted in some way, so that it cannot store information, then the entire sector cannot be used.
- Gap often represent 10% of the total track and are used to help identify the beginnings of sectors.
- As we mentioned before, blocks are logical units of data that are transferred between disk and main memory; **`blocks consist of one or more sectors`**.
***

    Head Assembly
   - The second moving object, the `head assembly`, holds the **`disk heads`**.
   - For `each surface` there is one head, riding extremely close to the surface but never touching it (or else a "head crash" occurs and the disk is destroyed).
   - A head reads the magnetism passing under it, and can also alter the magnetism to write information on the disk.
   - The heads are each attached to to an arm, and the arms for all the surfaces **`move in and out together`** being part of the rigid head assembly.
***
#### Example
- The Megatron 747 disk has the following characteristics, which are typical of a large vintage-2008 disk drive:
   1. There are 8 platters providing 16 surfaces.
   2. The are <a href="https://www.codecogs.com/eqnedit.php?latex=2^{16}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?2^{16}" title="2^{16}" /></a>, or 65,536 tracks per surface.
   3. There are (on average) <a href="https://www.codecogs.com/eqnedit.php?latex=2^8" target="_blank"><img src="https://latex.codecogs.com/svg.latex?2^8" title="2^8" /></a> = 256 sectors per track.
   4. There are <a href="https://www.codecogs.com/eqnedit.php?latex=2^{12}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?2^{12}" title="2^{12}" /></a> = 4096 bytes per sector.\
&nbsp;
 - The **`capacity`** of the disk is the product of 16 surfaces, times 65,536 tracks, times 256 sectors, times 4096 bytes, or <a href="https://www.codecogs.com/eqnedit.php?latex=2^{40}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?2^{40}" title="2^{40}" /></a> bytes.
 - The Megatron is thus a terabyte disk.
 - A single track holds 256 x 4096 bytes = 1 megabyte.
 - If blocks are <a href="https://www.codecogs.com/eqnedit.php?latex=2^{14}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?2^{14}" title="2^{14}" /></a>, or 16, 384 bytes, then one block uses 4 consecutive sectors, and there are (on average) 32 blocks per track.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/dz3qKAPH1FuPdxzwaxkbTnFQdZ4W8DVWSD2OapU8spmRYbwGPs-HWYQJkc9Ma2DkNgX9icCSpIE1)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/K9raQD6HulWTsGYfIGcoPC3cS9Z7rF7UaPBO5ypa4Ldtn9ui2GNOA7Va3hPQxbrskFFtji5xnoyM)

## 1.2 Overview of a Database Management System
- **`Single boxes`** represent `system components`.
- **`Double boxes`** represent `in-memory structures`.
- **`Solid lines`** indicate `control` and `data flow`.
- **`Dashed lines`** indicate `data flow only`.\
&nbsp;
- A the top, we suggest that there are two distinct sources of commands to the DBMS:
  1. Conventional users and application programs that ask for data or modify data.
  2. A `database administrator`: a person or persons responsible for the structure or schema of the database.
### 1.2.1 Data-Definition Language Commands
- The database administrator, or *DBA*, for a university registrar's database might decide that there should be a table or relation with columns for:
   - A student.
   - A course the student has taken.
   - A grade for that student in that course.
- The DBA might also decide that the only allowable grades are A, B, C, D, and F.
- This (1)`structure` and (2)`constraint information` is all part of the `schema of the database`.
- It is shown as being `entered by the DBA`, who needs **special authority** to execute schema altering commands, since these can have profound effects on the database.
- These schema-altering data-definition language (DDL) commands are parsed by a **DDL processor** and passed to the **execution engine**, which then goes through the **index/file/record manager** to alter the **metadata**, that is, the schema information for the database.

### 1.2.2 Overview of Query Processing
- A **`user`** or an **`application program`** initiates some action, using the **data-manipulation language (DML)**.
- This command does not affect schema of the database, but:
   - It may affect the content of the database (if the action is a `modification command`).
   - Or will extract data from the database (if the action is a `query command`).
#### Answering the Query
- **Query compiler:** parses and optimizes a query.
  - The resulting *query plan*, or *sequence of actions* the DBMS will perform to answer the query, is passed to the **execution engine**.
  - The execution engine issues a sequence of requests for small pieces of data, typically records or tuples of a relation, to a **resource manager** that knows about:
    - **Data files (holding relations)**.
    - The format and size of records in those files.
    - **Index files, which help find elements of data files quickly**.\
    &nbsp;
  - The requests of data are passed to the *buffer manager*.
  - The buffer manager's task is to bring appropriate portions of the data from secondary storage (disk) where it is kept permanently, to the main-memory buffers.
  - Normally, the page or **"disk block"** is the unit of transfer between buffers and disk.
  - The buffer manager communicates with a storage manager tog et data from disk.
  - The storage manager might involve operating-system commands, but more typically, the DBMS issues commands directly to the disk controller.
