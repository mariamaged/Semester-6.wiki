# Software Engineering  - Design and Implementation
- Software design and implementation is the stage in the software engineering process at which an **`executable software system`** is developed.
 - Design and implementation are closely linked, and you should normally take **`implementation issues`** into account when developing a design.\
&nbsp;
 - Using the UML to document a design may be the right thing to do if you are programming in an object-oriented language such as **Java** or **C#**.
 - It is less useful if you are developing using a dynamically typed language like **Python**.
 - There is no point in using the UML if you are implementing your system by `configuring an off-the-shelf package`.\
 &nbsp;
>  One of the most important implementation decision that have to be made at an early stage of a software project is whether to build or buy the application software. 
 - For many types of application, it is now possible to buy off-the-shelf application systems that can be adapted and tailored to the users' requirements.
 - For example, if you want to implement a `medical records system`, you can buy a `package` that is `already used in hospitals`.
 - It is usually **cheaper** and **faster** to use this approach rather than developing a new system in a conventional programming language.

## 7.2 Design Patterns
- **Pattern:** is a description of the **problem** and the `essence` of its **solution**, so that the solution may be reused in `different setting`.
  - It is not a detailed specification.
  - You can think of it as a description of accumulated wisdom and experience.
  - A well-tried solution to a common problem.
  - Design patterns are usually associated with object-oriented design.
  - Published patterns often rely on object characteristics such as:
    - Inheritance.
    - Polymorphism.
    - To provide generality.
- However, the general principle of encapsulating experience in a pattern is one that is equally applicable to any kind of software design.
- For instance, you could have **configuration patterns** for `instantiating reusable application programs`.\
&nbsp;
- The Gang of Four defined the four essential elements of a design pattern in their book on patterns:
1. A `name` that is meaningful reference to the pattern.
2. A `description` of the `problem area` that explains when the pattern may be applied.
    - **Motivation:** a description of why the pattern is useful.
    - **Applicability:** a description of the situations in which the pattern may be used.
4. A solution `description` of the `parts` of the `design solution`, their `relationships` and their `responsibilities`.
    - This is not a **`concrete`** design description. 
    - It is a **`template`** for a design solution that can be **`instantiated in different ways`**. 
    - This is often expressed **` graphically`** and shows the relationships between the objects and object classes in the solution.
5. A statement of the consequences-the results and trade-offs-of applying the pattern.
