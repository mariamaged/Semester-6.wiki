# Computer Architecture - Memory Hierarchy
## 5.2 Memory Technologies
- **Main memory** is implemented in `DRAM (Dynamic Random Access Memory)`.
- **Caches** use `SRAM (Static Random Access Memory)`.
> DRAM is less costly per bit than SRAM, although it is substantially slower.

> The price difference arises because DRAM uses significantly `less area per bit` of memory, and DRAMs thus have larger capacity for the same amount of silicon.

- **Secondary memory in Personal Mobile Devices (PMD)** uses the `nonvolatile memory (Flash Memory)`.
- **Secondary memory in Personal Computers and servers** uses the `nonvolatile memory (Magnetic Disk)`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/4HbufvzNiaSiPlnuSoVrxvC8IK9cgdWzB1-n4I8rzanNN3QzkqQBlsmZYsIapBpQmktIDLlsZRPW)

### SRAM Technology
- SRAMs are simply `integrated circuits` that are `memory arrays` with (usually) a `single access port` that can provide either a read or write. 
- SRAM have a **`fixed access time to any datum`**, though the read and write access times may differ.\
&nbsp;
 - SRAMs `do not need to refresh` and so the `access time` is very close to the `cycle time`.
 - SRAMs typically use `six to eight transistors per bit` to prevent this information from being disturbed when reading.
 - SRAM needs only `minimal power` to `retain the charge` in **`standby mode`**.

### DRAM technology
- In a SRAM, as long as power is applied, the value can be kept indefinitely.
- In a DRAM, the value kept in a cell is stored as a **`charge in a capacitor`**.
   - As DRAMs store the charge on a capacitor, it **`cannot be kept indefinitely`** and **`must periodically be refreshed`**. [This is why the memory structure is called dynamic, as opposed to the static storage in a SRAM cell].
   - To refresh the cell, we merely read its content and write it back.
   - The charge can be kept for several milliseconds.
   - If every bit had to be read out of the DRAM and then written back individually, we would constantly be refreshing the DRAM, leaving no time for accessing it.
- A `single transistor` is then used to access this stored charge, either to read the value or overwrite the charge stored there.
- Because DRAMs use only a `single transistor` per bit of storage, they are much `denser` and `cheaper` per bit than DRAM.

## 5.3 The Basics of Cache
>  In this section, we will begin to look at a very simple cache in which the processor requests are each `one word` and the blocks also consist of a `single word`.

- Before the request, the cache contains a collection of recent references <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X_1,&space;X_2,&space;X_3,&space;...,&space;X_{n-1}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X_1,&space;X_2,&space;X_3,&space;...,&space;X_{n-1}" title="\large X_1, X_2, X_3, ..., X_{n-1}" /></a> and the processor requests a word <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X_n" title="\large X_n" /></a> that is not in the cache.
- This request results in a **miss**, and the word <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;X_n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;X_n" title="\large X_n" /></a> is brought from memory into the cache.\
&nbsp;
- If each word can go in `exactly one place` in the cache, then it is straightforward to find the word if it is in the cache.
- The simplest way to assign a location in the cache for each word in memory is to assign the cache location based on the **`address of the word`** in memory.
- This cache structure is called **direct mapped**, since each memory location is mapped directly to exactly one location in the cache.
- Almost all direct-mapped cache use this mapping to find a block:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/T5jFxyuRoW84kllil_IGEJW0YRwQC0czSNgb_l-qkW6bsxtIU_m-OEPH5YIZduiWyEcjW7_3tcgq)\
&nbsp;
#### Example
- If the number of entries in the cache is a power of 2, then modulo can be computed simply by using the **`low-order`** <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;log_2(cache&space;size&space;in&space;blocks)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;log_2(cache&space;size&space;in&space;blocks)" title="\large log_2(cache size in blocks)" /></a> bits of the address.
- If the direct-mapped cache has eight words:
   1. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;1_{ten}&space;(00001)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;1_{ten}&space;(00001)" title="\large 1_{ten} (00001)" /></a> maps to location <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;1_{ten}&space;(001)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;1_{ten}&space;(001)" title="\large 1_{ten} (001)" /></a>.
   2. <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;29_{ten}&space;(11101)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;29_{ten}&space;(11101)" title="\large 29_{ten} (11101)" /></a> maps to location <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;5_{ten}&space;(101)" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;5_{ten}&space;(101)" title="\large 5_{ten} (101)" /></a>.\
&nbsp;
> Because each cache location can contain the content of a number of different memory locations, how do we know whether the data in the cache corresponds to a requested word?
 - We answer this question by adding a **set of tags** to the cache.
 - The tags contain the `address information` required to identify whether a word in the cache corresponds to the requested word.
 - The tag needs only to contain the upper `portion of the address`, corresponding to the bits that are not used as an index into the cache.\
&nbsp;
- We also need a way to recognize that a cache block does not have valid information.
  - For instance, when a `processor starts up`, the cache does not have good data, and the `tag fields will be meaningless`. 
   - Even after executing many instructions, some of the cache entries may still be empty.
  - Thus, we need to know that the **`tag should be ignored`** for such entries.
 - The most common method is to add a **valid bit** to indicate whether an entry contains a valid address.
 - If the bit is not set, there cannot be a match for this block.
 
![enter image description here](https://lh3.googleusercontent.com/0ZSmuhFrMwBp1sDuNKGubXOgZQreXRshdcbOjXm5CMgo4sgpSucGrWjmm0SMv0OejrCPx2jtYwqC)

### Accessing a Cache
- Below is a sequence of nine memory references to an empty eight-block cache, including the action for each reference.
- Since there are 8 blocks in the cache, the low-order three bits of an address give the block number:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/_9LqkVCV_er3qXpPdwtOtfH1ZpqbNr80tLJrO8Bg884MXc8bQtilS2Xuk2JNmkFCkOD_exYTZeL-)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/9Nlk-O-6Bn-Tl132P4rlVkwHNr0h9_ZmD2_ER-aqdhbuWsejWE8FFBX3j0kmKyTc_vKJbExAq06m)\
&nbsp;
 - On the eighth reference, we have conflicting demands for a block.
   - The word at address 18 (10010) should be brought into cache block 2 (010),.
   - Hence it must replace the word at address 26 (11010), which is already in cache block 2 (010).
   - This behavior allows the cache to take advantage of **`temporal locality`**: recently referenced words replace less recently referenced words.\
&nbsp;
> The index of a cache block, together with the tag contents of that block, uniquely specifies the memory address of the word contained in the cache block.

> Because the index field is used as an address to reference the cache, and because an **`n-bit field`** has <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^n" title="\large 2^n" /></a>  values, the total number of entries in a direct-mapped cache.\
&nbsp;
  - In the MIPS architecture, since words are aligned to `multiples of four bytes`, the `least significant two bits` of every address specify **`a byte`** within a word.
    - Hence, the least significant two bits are ignored when selecting a word in the block.

#### Another Example
- For the following situation,
   - 32-bit addresses.
   - A direct-mapped cache.
   - The cache size is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^n" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^n" title="\large 2^n" /></a> blocks, so *n* bits are used for the index.
   - The block size is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^m" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^m" title="\large 2^m" /></a> words , so *m* bits are used for the word within the block.
 - The total number of bits in a direct-mapped cache is:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/LsAfaQo_kbblDndKxNxcu-SInhocDyWk0PInvHZ1P9OFvaL-wlDL97jCPIDlGj6KCdFbK_gnsjBi)\
&nbsp;
 - Since the block size is <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^m" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^m" title="\large 2^m" /></a> words, and we need 1 bit for the valid field, the number of bits in such a cache is:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/sVsSvrKf1JFn8JEE-2DE0_N4zanu2HvnxhMSrg_wv8vLd1yIsD6-OdpyJI5t-HBqJl1n6YbaReYN)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/rQAhUYzUa0zWML7ELoNAi5se7yI7HqPcHfs1AIS3Rw-xO9ZyhCito8_L82Npp8lAvywkgwgL3zJE)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/S4udpEHcrPZn-0ZGa0UuOTJ6-G836mR2xFmEH0uD1J6IMRT6CWdN1apGv4lQBX7xCV5oS0mdus9v)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/j4qujbj50Qw9a5E-wRSRR02qDTA8qSRs_NitaNndF0L8z-Yd34rlT2JvcGEHSnvKWcXTJnO60mHM)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/J8IlBDhQjQMtwNbSeiSaOg50WcCpjxzMNyXPQ03FV7obQVrOQ9BC_mbRR-UljjXOVTL92cYoSEVZ)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/j9jX_nxpO8O9aD3X9yrp37UhRsxB3P9EchCaqLtA2W5Wz-lfyaMhLBmGgESycrjteCa7DbEQ4ELm)\
&nbsp;
 - `Larger` blocks exploit **`spatial locality`**.
 - Increasing the block size usually decreases the miss rate.
 - The miss rate may go up eventually if the block size becomes significant fraction of the cache size.
     - Because the `number of blocks` that can be held in the cache will become `small`, and there will be a `great deal of competition` for these blocks.
     - As a result, a block will be bumped out of the cache before many of its words are accessed.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/cyQJKE07Vr5kZu8B3RoimJjs0kvxVmE5sqQyuee3sqmEJmrByi2xBrWPGMTXc5C3a-JDWGEKkiks)


## 5.4 Measuring and Improving Cache Performance
1. One focuses on `reducing the miss rate` by `reducing the probability` that two different memory blocks will contend for the same cache location.
2. The second technique `reduces the miss penalty` by `adding an additional level to the hierarchy`.
     - This technique called ***multi-level caching***, first appeared in high-end computers selling for more than 100,00 in 1990.
     - Since then it has become common on personal mobile devices selling for a few hundred dollars.\
&nbsp;
- CPU time can be divided into 
   - The **`clock cycles`** that the CPU spends **`executing the program`**.
      - We assume that the costs of cache accesses that are `hits` part of the normal CPU execution cycles.
   - The **`clock cycles`** that the CPU spends **`waiting for the memory system`**.
      - The memory-stall clock cycles come primarily from cache `misses`. 
 
![enter image description here](https://lh3.googleusercontent.com/M_7J7-wqCl4Mqr8QAy5ODtorx-9o8V2Nza0KpnIzLhNqU1K7ST70EkA_uu_1GaEE05B51OnN6Jsq)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/MPps075Jqhc_FOOA8X-yBhZ_6ohlQQNzbva99QPslGK6XLktEBXF2bCRM4ZM9fdMsEHgmW_FhXwH)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/3C5Lmr0ssUIOD0Z_IiJUveDui2hak2Dfwtz9yejOD-tm7xcqI4bS62pBwdlxy6TYA_KBMcpZtbsi)\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/KV6l5lOO3CdVgUy68HjWmIe45VLaQCfS8UTniVo4QFvc1MFWxYgDyqk7yghabzgMLeiP-Wu08r5_)

### Handling Writes
> Suppose on a store instruction, we wrote the data into only the data cache (without changing main memory); then, after the write into the cache, memory would have a different value from that in the cache.
 - In such a case, the cache and memory are said to be ***inconsistent***.
 - The simplest way to keep the main memory and the cache consistent is always to write the data into **`both`** the memory and the cache: this scheme is called `write-through`.\
&nbsp;
 - The other key aspect of writes is what occurs on a `write miss`.
   1. We first fetch the words of the block from memory. 
   2. After the block is fetched and placed into the cache, we can overwrite the word that caused the miss into the cache block.
   3. We also write the word to main memory using the full address.\
&nbsp;
 - Although this design handles writes very simply, it would not provide very **good performance**.
    - With a `write-through scheme`, every write causes the data to be written to main memory.
   - These writes will take a long time, likely at least `100 processor clock cycles`, and could `slow down the processor` considerably.
      - For example, suppose 10% of the instructions are stores.\
 &nbsp;
  - One solution to this problem is top use a **write buffer**.
     - A write buffer stores the data while it is waiting to be written to memory.
     - After writing the data into the cache and into the write buffer, the processor can continue execution.
     - When a write into main memory completes, the entry in the write buffer is freed.
     - If the `write buffer is full` when the processor reaches a write, the processor must `stall` until there is an empty location in the write buffer.
       - Of course, if the rate at which the memory can complete writes is less than the rate at which the processor is generating writes, **`no amount of buffering can help`**, because writes are being generated faster than the memory system can accept them.\
&nbsp;
 - The `rate at which writes are generated` may also be ***less*** than the `rate at which the memory can accept them`, and yet stalls may still occur.
    - This can happen when the writes occur in ***bursts***.
    - To reduce the occurrence of such stalls, processors usually **`increase the depth of the write buffer`** beyond a **`single entry`**.
***
 - In most write-through cache organizations, the `read and write miss penalties` are the same (the time to fetch the block from memory).
 - If we assume that the `write buffer stalls are negligible`, we can combine the reads and writes by using a single miss rate and miss penalty:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/LqOeLKutxfeYVMIe46XYV_Suhv94Z7vUbDuMcE72jY9wbL0-v8Eez2ro7SZh2jG5fO6hFBuf-JQX)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/T4iEE0Bb-siQEwXcTCM5sN0lLDDCGIqd9n5qBam1TXlPdy3UMrrTeReqdqLcV1osw_t3Og-B7vFo)

### Calculating Cache Performance
![enter image description here](https://lh3.googleusercontent.com/xxMjbb12nigOWdoE9ZRARd3Wme6M_8MgJFr0U3IIMDl3k4JxgrCstw98fj-oYz1vZ2WGIxHYd_w2)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/28nXLPigINOZ9Lbo862NBjv_T53tRSY9F_tYtmmf1ZCBxWNQLwRa_bbhlOfHOMcv3ywrOPsSwN9T)\
&nbsp;
> What happens if the processor is made faster, but the memory system is not?
 - The amount of time spent on memory stalls will take up an increasing fraction of the execution time; **`Amdahl's Law reminds us of this fact`**.
 - Suppose that we speed the computer in the previous computer by reducing its CPI from `2 to 1` without `changing the clock rate`, which might be done with an `improved pipeline`.
   - The system with cache misses would then have a CPI of 1 + 3.44  = 4.44, and the system with perfect cache would be:\
  &nbsp;
![enter image description here](https://lh3.googleusercontent.com/I5YWkiQEdIgAtvZGxSWsaKw1A0LckUpxYdI2mybPT5O0T4S_O0rgEJGnfQ4rwTq-SQEAkKN9wwtU)\
&nbsp;
   - The amount of execution time spent on memory stalls would have risen from:\
   &nbsp;
   ![enter image description here](https://lh3.googleusercontent.com/4ruRbP6Sz7okTb6kI21PtbkVTjOaljgf8Ou_Bhg_bU3RO8ZCNzvfBSPw02dfDlVBZwluUNYWZMoM)\
&nbsp;
- Similarly, increasing the clock rate without changing the memory system also increases the performance lost due to cache misses.
