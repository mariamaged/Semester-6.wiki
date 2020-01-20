# Linux - Navigation
## Understanding the File System Tree
> Like Windows, a Unix-like operating system such as Linux organizes its files in what is called a ***hierarchical directory structure***. 
 - The first directory in the file system is called the **root directory**.
   - The root directory contains files and sub-directories, which contain more files and sub-directories, and so on.\
&nbsp;
 - Note that unlike Windows, which has a `separate file system tree` for each `storage device`, Unix-like systems such as Linux always have a `single file system tree`, regardless of how many drivers or storage devices are attached to the computer.
    - Storage devices are **attached to** (or more correctly **mounted**) at various points on the tree according to the whims of the *system administrator*, the person (or people) responsible for the maintenance of the system.\
&nbsp;
### PWD - The Current Working Directory
- The directory we are standing in is called the **working directory**.
- To display the current working directory, we use the **pwd (print working directory)** command:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/QPgdB0E87MOCRdMXWp8v89FJjySsJeuowu4jRSGbw9C6GEJAnJCSRVteqe62tJ563y-YOojUGDoV)
 - When we first log in to our system (or start a terminal emulator session), our current working directory is our **home directory**.
 - Each user account is given their own home directory, and it is the only place a regular user is allowed to write files.

### LS - Listing the Contents of a Directory
  - To list the files and directories in the current working directory, we use the **ls command**.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/cWq_jRCjB2fxFfewGDib82ih_CleOxoF9Ffz1gsxFVDnqZtyLN3cuijI3RtY82G7O_4YKwluOF7o)

### CD - Changing the Current Working Directory
 - To do this, type **cd** followed by by the **`pathname`** of the desired working directory. 
   - A pathname is the route we take along the branches of the tree to get to the directory we want.
#### Absolute Pathnames
- An absolute pathname begins with the root directory and follows the tree branch by branch until the path to the desired directory is completed.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/UA2TYLzg-tqHQN9Fc_3sNabyJUz7G9_EsMaBd4OBpff9UYORq-PX7Y8s1GRKtSuVzjOTX7kdc1sf)

#### Relative Pathnames
- A relative pathname starts from the working directory, and not the root directory.

1. Changing working directory to parent directory:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/ydmL_U7DMe63ZRKs-EOdUKUnjrfBiazGuH_lKoRNfNYXj2nTRYYHc9X3b_om78ZfaAB3SXt0Rj8G)

2. Changing from working directory to another directory in its subtree.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/UqbNkNnWCtWgZYuVAZUgCcqwwLNnSt_vRg7cS0fv-doshsJnQ2JtuvW_kmB0a4QzS9LCB1bg4X9k)
 - Note that in almost all cases, we can omit the **./** part because it is implied.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/UXwbAARTBTwFCG1yIIUCMBj40B8OuIAqXEChn5S9-g3yXg4HQHMVnmhHXOtjFYjVxEOHwmTOf56p)

## Important Facts About Filenames
- File names that begin with a `period character` are `hidden`.
  - This means that **ls** will not list them unless you say **ls -a**.
 - File names and commands in Linux, like Unix, are `case sensitive`.
   - The filenames **File1** and **file1** are not the same.
 - Linux has no concept of a **"file extension"** like some other operating systems.
   - The contents or purpose of a file is determined by other means. 

## Some Helpful Shortcuts
![enter image description here](https://lh3.googleusercontent.com/DDmUvVt67Hcp8Re4KdBQQt2UKasniHO0LKnkuGBmx1zuLXpwtFDHJEBHITvxV3a-NgcQEugM539W)