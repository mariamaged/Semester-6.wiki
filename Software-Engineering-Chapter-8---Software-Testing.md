# Software Engineering - Software Testing
> Testing is intended to `show` that a program `does` what it is `intended` to do and to `discover program defects` before it is put into use.
> > When you test software, you **execute** a **program** using **artificial data**.\
> You check the **results** of the test run for:
> - Errors.
> - Anomalies.
> - Information about the program's non-functional attributes.
- When you test software, you are trying to do two things:
1. Demonstrate to the developer and the customer that the software meets its requirements.
   - For <u>custom software</u>, this means that there should be *`at least one test`* for *`every requirement`* in the requirements document.
   - For <u>generic software</u>, it means that there should be *`tests for all`* of the *`system features`* that will be included in the **product release**.
      - You may also test combinations of features to check for unwanted interactions between them.
2. Find input or input sequences where the behavior of the software is **`incorrect`**, **`undesirable`**, or **`does not conform to its specification`**.
   - These are caused by defects (bugs) in the software.
   - When you test a software to find defects, you are trying to root out undesirable system behavior such as:
      - System crashes.
      - Unwanted interactions with other systems.
      - Incorrect computations.
      - Data corruption.