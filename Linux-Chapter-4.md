# Linux - Manipulating Files and Directories
 - Some of the tasks performed by these commands are more easily done by a `graphical file manager`.
 - The key is in **power** and **flexibility**.
 - While it is easy to perform simple file manipulations with a graphical file manager, complicated tasks can be easier with the command line programs.
> Scenario:
> 1. Copy all the HTML files from one directory to another.
> 2. But copy only files that do not exist in the destination directory.
> 3. Or are newer than the versions in the destination directory.

![enter image description here](https://lh3.googleusercontent.com/WKLmTMQcQemEJn1ZzfPnRf8XGaPLlNGOpEhwOVgS3HxGq5tdbdAze4iccx3J-VJhT4cvMZO2T88R)
### Wildcards
 - Because the shell uses filenames so much, it provides **special characters** to help you rapidly specify `group of filenames`.
 - These special characters are called **`wildcards`**.
 - Using wildcards (which is also known as **`globbing`**) allows you to select filenames based on **patterns of characters**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/QPiyR2ECa83_DYQnnCtMeN6BUVK6ZGhja0Z1ywIFqFi_YbIk5HWyzmOKw79FAh_CTpt5q3xIPyux)
\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/e3VDpSuwYgKhvJDIRgZoctGsfce4C3B05toJrjzeKCkZDFgRM35AXEKAfmGT98YuZr--yRiUgQBF)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/wix9xdcyXMpxOM5XEptDHj7wPYI4oxJLwcEiGc1FWqLVFJID8vBa3DH-hnRiFNWZITojys93kp2j)
\
&nbsp;
 - If you are coming from another Unix-like environment or have been reading other books on this subject, you may have encountered the `[a-z]` and `[A-Z]` character range notations.
 - These are traditional Unix notations and worked in older versions of Linux as well.
 - They can still work, but you have to be careful with them because they will not produce the expected results unless properly configured.
 - For now, you should **`avoid using them`** and use character classes instead.

## mkdir - Create directories
- The **mkdir** command is used to create directories.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/ufOaD3I_MNmXN9LrBTHhB-p9WT6u6MzF9DxhC2Q8FSbWNeGwQPved7H-WmV9O1OytyI__RcIFwSB)\
&nbsp;
 - Note that when three periods follow an argument in the description of a command, it means that the argument `can be repeated`.
1. Creating a single directory:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/I1g8JviOGNXzoqttQIXUHWNdR2RhepoRa58eIYOwcTbHUbzxFggBt5tudrEYmVxOwNX6PUZKA0io)
2. Creating multiple directories:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/OOw8mbZ1DnTMQ_d7hdLIDv_HS8zhWbZgjFlcwmZgxdaRFuNf6hp3cQNWqJowUyNhZPUF_nLYp9fh)

## cp - Copy Files and Directories
- The **cp** command copies file and directories.
1. Copies the single file ***item1*** to the single file ***item2*** or the single directory ***item1*** to the single directory ***item2***.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/N_UEnBHGybTAKB-kN2XMS--9cpKhfo53-aJu6BeV5pIiPMfzn4fb8unVrIITWOWWSdHDoLUzY1x8)\
&nbsp;
2. Copies the multiple items (either files or directories) into a directory.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/gQX85P8kHqypzgWmcGBKJCUsw56PZHJRKPstSYyR3BexVPadLr98CaeAt6CMgMTZ_0bA2ESFK-1X)

#### Useful Options and Examples
![enter image description here](https://lh3.googleusercontent.com/Kmm8Vb96Kwmc97r5hNeXC4q9a1PsbeDHz6-T7HWx-0pLzl7ZtnvnS38ZjfvrjMyRN-LAaLAc6JRo)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/RRxb2aYEz7Nf-4qj3UKQA4h76JC1ls98VtTQRVqNPTLYf2Bs1D0wW2725qCABopWakgbgoPVBR8V)

## mv - Move and Rename Files
- The mv command performs both file file moving and file renaming, depending on how it is used.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/5-hqHdnw_t_9FNzqIMdpLTt8GdvgXAuZqFKUgEjj3yznzePhnc6b_iuGVVAFe78EFoQ21y4ecF5J)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Xl2gfAzXNq_ghKNYqrPmQSoroWhxdJpRkpBqb0Bf3gunuH63VWEvuBTDuqWkJGZeSYPfqGxPZLLY)\
&nbsp;
#### Useful Options and Examples
![enter image description here](https://lh3.googleusercontent.com/Cx4xY8JO5OT6Yr_dftK82iFqNK5LypwKi18oZf7Ow86KHra-49SrU09kBdhpeAlh6sfxZAKK3gmH)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/Bcq5iwM0z5ahhxzsYWx-KzQsw_5hNS1nSDRMAeIKxHbmmmaUqs0CXHF10ZSrI3rreIpZlKMZmZoN)

## rm - Remove Files and Directories
![enter image description here](https://lh3.googleusercontent.com/VN8puJuQKn_d_TkRbGvsZMYBtmRCD17WWIzQWGYZCM_2VIYYBhAklkeGNsKov9X3FNDK0jy77lSB)\
where item is one or more files or directories.
#### Useful Options and Examples
![enter image description here](https://lh3.googleusercontent.com/RlV5Jgatn4gIZNjn2D6lTzCowSxJUipu2hzQwRdz-wGL7Jc9nu1KHhx7Rdd5TtGlsmkiIgNoNOch)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/2NELM0YmxX4X_dHsB8d1WY39R0tWvUfJMHiwpM5-SRF660i3wc0mT7ZPLleLJzuWrR8__HRhfDD6)

#### Be careful with rm
- Unix-like operating systems such as Linux do not have an **undelete command**.
- Be particularly careful with wildcards.
- Let's say you want to delete just the HTML files in a directory.
- To do this, you type the following: **rm \*.html**. 
- This is correct, but if you accidentally place a space between the * and .html, the rm command will delete all the files in the category and then complain that there is no file called .html.
- **Tip:** whenever you use wildcards with rm, test the wildcard first with **ls**. This will let you see the files that will be deleted. 
   - Then press the up to recall the command and replace ls with rm.