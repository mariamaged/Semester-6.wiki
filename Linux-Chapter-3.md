# Linux - Exploring the System
## More fun with ls
1. Besides the current working directory, we can specify the directory to list:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/90Zk1yfus7tfxRUFmirDCs71SIGyVIihh-OM8ve6xtNrtpkCieVMNOZ0yUXxySUL74ttu7omowk9)

2. We can even specify multiple directories.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/6MBSWssXUKH989WWaqHOLXRV4OfcahAxSh0WgU9oCda3sAwy59wErBkb5Oa2XydBCVDJkxzXzOio)
3. We can also change the format of the output to reveal more details.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Y23X8dsG7weTcNJJAd1HiCWwkHIBCgWTMc-EcPWLBGjc1zFEbF4_291S-JEHZ3lvRXV7BByvdtdz)

### Options and Arguments
![enter image description here](https://lh3.googleusercontent.com/PvDx5HLlwI2d1M06izClg7_A7vmPs1qkAS1UzcNIc04VC593BOGY5tTQ29A408hH5qyPoj_8iy7c)\
&nbsp;
 - Commands are often followed by `one or more` **options** that modify their behaviour.
    - Most commands use options, which consist of a **`single character`** preceded by a **`dash`**.
    - Many commands, however, including from the GNU project, also support *long options*, consisting of a **`word`** preceded by **`two dashes`**.
    - Also, many commands allow multiple short options to be `strung together`.
    - Command options, like filenames in Linux, are `case sensitive`.
 - Commands are often followed by `one or more` **arguments** which are the items upon which the command acts.

1. This ls command is given two options, which are the -l option to produce long format output, and the -t option to `sort` the file by `the file's modification time`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Hzsad9vWk4sdZ1RvvTg1YnTliLg2ILSzgqhI5qNDAVQDFwD9JuALrvvoQ1KydNtFj5ENIBu6wELS)

2. We'll add the long option --reverse to reverse the order of the sort.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/_FA6k3NRt7ujEICMmeRZmsmX0KcmJfn3ELCiuswzvcpSjXlBbwrJgYGX-qCoVp_S_Rqjtt_sTELm)

#### List of Popular Options
![enter image description here](https://lh3.googleusercontent.com/fPKeYyxe1kvaSMaky0bFmjfzOv-eezyaaYnddwa9XttFN8atzi3FzJkV8BbEUc8v0o4GzFM9P4-z)

#### Long Listing Fields
![enter image description here](https://lh3.googleusercontent.com/_7EdopvDeaLjppw_xwHpe3d8nHnMhfAY7ya9Im307VdI1bz8OwXhA3FLnRZ_V4soZRc25YTXofbY)

### Determining a File's Type with file
- Filenames in Linux are not required to reflect a file's contents.
- While a filename like **picture.jpg** would normally be expected to contain a JPEG-compressed image, it is not required in Linux.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/wa45LEzwIMj0jtCG7BNTPEHE6VK14JaUqFHQbfVDAQFX3XYHMs0lmzWgNX3GipdOs3IscMXqsKQY)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/skZYKR3DaoTvTGyS4SbP6DuIM4KO9kAKRbMmOG3qu_OrbbYnn_w7E2y6BEMPCNSP1YIYIG-6KUho)

### Viewing File Contents with less
- The less command is a program to view text files.
> Many of the files that contain **system setting settings** (called `configuration files`) are stored in this format, and being able to read them gives us an insight about how the system works.

#### What is Text?
- **ASCII (American Standard Code for Information Interchange)** is a simple `encoding scheme` that was first on `Teletype machines` to map `keyboard characters to numbers`.
- Text is a simple one-to-one mapping of characters to numbers.
- Plain ASCII text files contain only the characters themselves and a few rudimentary **`control codes`** such as **tabs**, **carriage returns**, and **line feeds**.

### less commands
![enter image description here](https://lh3.googleusercontent.com/BhY_I2mf0qYuxABrAYuO3p6HSjzwv3-abmO_cgL8E9gWV2kqaPL1YEL9Rst-j5vs5DflnJECyeS1)

## Taking a Guided Tour
![enter image description here](https://lh3.googleusercontent.com/_BjRMKo0D5aLedEuGxdopg_XEF6_qXT5uGnMgcDJVsdyWfRd40-axFuoej_Hdp2QgBoTUu-IaB39)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/0A35B7bmkHeC0aQucpTdQaGeH20TiwZw1mrsQ2Eb30UuNMgn-3Usud7weCrz9sF40xOqNFRIIwjO)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/J7xBDGFCNYLMgDEpEA1AWlzrlobBaI5xrrH89L75vfB4SWydnc8LwcndZ3YrphPSNSYifY_tOKaf)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/_H3a7MKgI-7p5HSD90YxNKwc1-o9LKYW0xUGyTVtHWewa3Sl3Ybaj8a30THGp_mHqGvHHd4m_G5t)

### Symbolic Links
![enter image description here](https://lh3.googleusercontent.com/8ViTK1xMpMlHladSnnfz9iRiWP9fGMYt88WhciBe_bSbC0hLb1-Iwd-jz5BCpjOLE7yoYKsbw71f)
- Also known as **soft link** or **symlink**.
- In most Unix like systems, it is possible to have a file referenced by multiple names.
> Scenario:
> 1. Suppose that we install version 2.6 of "foo" which has the filename "foo-2.6".
> 2. And then create a symbolic link simply called "foo" that points to "foo-2.6".
> 3. This means that when a program opens the file "foo", it is actually opening the file "foo-2.6".
> 4. When it is time to upgrade to "foo-2.7", we just add the file to our system, delete the symbolic link "foo", and create a new one that points to the new version.
> 5. Not only does this solve the problem of the **version upgrade**, it also allows us to keep **both versions on our machine**. 
> 6. Imagine that "foo-2.7" has a `bug`, and we need to revert to the old version.
> 7. Again, we can just delete the symbolic link pointing to the new version and create a new symbolic link that points to the old version.