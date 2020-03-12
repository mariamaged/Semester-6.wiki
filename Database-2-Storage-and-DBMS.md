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
  - `The requests of data are passed to the buffer manager`.
  - The buffer manager's task is to bring appropriate portions of the data from secondary storage (disk) where it is kept permanently, to the main-memory buffers.
  - Normally, the **"page"** or **"disk block"** is the unit of transfer between buffers and disk.
  - The buffer manager communicates with a storage manager to get data from disk.
  - The storage manager might involve operating-system commands, but more typically, the DBMS issues commands directly to the disk controller.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/rhrpiNfZ0MvgOUXdQ17PuGr0IXPppibO-SiqtBGmv9uMPKKdPt_aCDPiwXYw8ZH2_XRnOes8f8xO)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/LeiwAr1xZiQEOSSvMAA377bv1mUr6p1-M4f9rX8nPkqv7yLAZjTSQSqhne6tvECcy8EKt_cLnLCv)

#### Transaction Processing
- `Queries` and other `DML actions` are grouped into ***transactions***, which are units that must be executed automatically and in isolation from one another.
   - Any query or modification action can be a transaction by itself.
- The ***execution*** of transactions must be ***durable***:
    - Meaning that the `effect of any completed transaction` must be `preserved` even if the `system fails` in some way right after completion of the transaction.
- We divide the transaction processor into two parts:
   1. **A concurrency-control manager**, or a **scheduler**, responsible for assuring atomicity and isolation of transactions.
   2. **A logging and recovery manager**, responsible for the durability of transactions.

### 1.2.3 Storage and Buffer Management
> The data of a database normally resides in secondary storage; in today's computer systems "secondary storage" generally means magnetic disk.

> However, to perform any useful operations on data, that data must be in main memory.

- It is the job of **`storage manager`** to:
   - Control the placement of data on disk.
   - Control its movement between disk and main memory.
- The **`storage manager`** keeps track of the location of files on the disk and obtains the block or blocks containing a file or on request from the buffer manager.
1. In a simple database system, the storage manager might be nothing more than the **`file system`** of the underlying **`operating system`**.
2. However, for efficiency reasons, DBMS's normally control storage on the disk directly, at least under some circumstances.
- The **`buffer manager`** is responsible for partitioning the available main memory into **`buffers`**, which are page-sized regions into which disk blocks can be transferred.
- Thus, all DBMS components that need information from the disk will interact with the buffers and the buffer manager, either directly or through the execution engine.
- The kind of information that various components may need:
   1. **Data:** the contents of the database itself.
   2. **Metadata:** the database schema that describes the structure of, and constraints on, the database.
   3. **Log records:** information about recent changes to the database; these support durability of the database.
   4. **Statistics:** information gathered and stored by the DBMS about data properties such the size of, and values in, various relations or other components of the database.
   5. **Indexes:** data structures that support efficient access to the data.

## 13.5 Arranging Data on Disk
- Collections such as relations are usually represented by placing the records that represent their data elements in **`one or more blocks`**.
- It is normal for a disk block to hold only elements of one relation, although there are organizations where blocks hold tuples of several relations.

### 13.5.1 Fixed-Length Records
- The simplest sort of record consists of `fixed-length` ***fields***, one for each attribute of the represented tuple.
- Many machines allow more efficient reading and writing of main memory when data begins at an address that is a multiple of 4 or 8; some even require us to do so.
  - Thus, it is common to begin all fields at a multiple of 4 or 8.
- Space not used by the previous field is not wasted.\
&nbsp;
- Note that, even though records are kept in secondary, not main, memory, they are `manipulated in main memory`.
- Thus it is necessary to lay out the record so it can be `moved to main memory` and accessed efficiently there.\
&nbsp;
- Often the record begins with a **`header`**, a **`fixed-length region`** where information about the record itself is kept.
   1. A pointer to the schema for the data stored in the record.
      - For example, a tuple's record could point to the schema for the relation to which the tuple belongs.
      - This information helps us find the fields of the record.
  2. The length of the record.
     - This information helps us skip over records without consulting the schema.
  3. Timestamps indicating the time the record was last modified, or last read.
     - This information may be useful for implementing database transactions.
   4. Pointers to the fields of the record.
      - This information can substitute for schema information.
      - It will be seen to be important when we consider variable-length records.
#### Example
![enter image description here](https://lh3.googleusercontent.com/BvQTqxl2arOolidDblcIKbx-e9C7OVRXlSh7uJHbo7H3ZmEMSKDnugh20pX3asoRRxI0JMoaanXc)\
&nbsp;

    Fields

1. The first field is for **name**, and this field requires **30 bytes**.
    - If we assume that all fields begin at a multiple of 4, then we allocate **32 bytes** for the name.
2. The next attribute is **address**. A **VARCHAR** attribute requires a fixed-length segment of bytes, with one or more bytes than the maximum length (for the string's endmarker). Thus, we need **256 bytes** for address.
3. Attribute **gender** is a **single byte**, holding either the characters 'M' or 'F'. We allocate **4 bytes**, so the next field can start at a multiple of 4.
4. Attribute **birthdate** is a **SQL DATE** value, which is 10-byte string. We shall allocate **12 bytes** to its field, to keep subsequent records in the block aligned at multiples of 4.
***

    Headers
5. A pointer to the record schema.
6. The record length.
7. A timestamp indicating when the record was created.
> We shall assume each of these items is **4 bytes long**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/jRzby9YbbNxU2DM4y7QZ4TaHkaGI7j59gZPn-E9sTzI0pQ19uI7QDKJsNPStZc7g0k9_IQ431n5o)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/jgzoqMb-zZhJR2IoV-qvPE-RuKO43Vg62UqlZgLzNDWz-qdooPPMdoSBPw9yuSrAIJr9XGWoy8DZ)

***
### 13.5.2 Packing Fixed-Length Records into Blocks
- In addition to records, there is a ***block header*** holding information such as:
  1. Links to one or more other blocks that are part of a network of blocks.
  2. Information about the role played by this block in such a network.
  3. Information about which relation the tuples of this block belong to.
  4. A "directory" giving the offset of each record in the block.
  5. Timestamp(s) indicating the time of the block's last modification and/or access.
***

    Inserting and Deleting to Fixed Length Records
 - **Insertion:**
    - Simply append at the end of the record.
- **Deletion:**
   - Rearrange (defrag).
- **Disadvantages:**
   - Wasted Space.


## 13.6 Representing Block and Record Address
- When in main memory, the address of a block is the `virtual-memory address of its first byte`, and the address of a record within that block is the `virtual-memory address of the first byte of that record`.
- However, in secondary storage, the block is not part of the application's virtual memory address space.
- Rather, a **sequence of bytes** describes the location of the block within the overall system of data accessible to the DBMS:
   - The device ID for the disk.
   - The cylinder number.
   - And so on.
### 13.6.1 Addresses in Client-Server System
> Commonly, a database system consists of a ***server*** process that provides data from secondary storage to one or more ***client*** processes that are applications using the data.
- The server and client processes may be on `one machine`, or the server, and the various clients can be distributed over `many machines`.\
&nbsp;
 - The server's data lives in a ***database address space***.
 - The addresses of this space refers to blocks, and possibly to offsets within the block.
 - There are several ways that addresses in that space can be represented:
1. **Physical addresses**. 
  - These are the byte strings that let us determine place within the secondary storage system where the block or record can be found.
  - One or more bytes of the physical address are used to indicate each of:
     - The host to which the storage is attached (if the database is distributed across more than one machine).
     - An identifier for the disk or other device on which the block is located.
     - The number of the cylinder of the disk.
     - The number of the track within the cylinder.
     - The number of the block within the track, and
     - In some cases, the offset of the beginning of the record within the block.
