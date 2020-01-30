# Software Engineering - Architectural Design
> Architectural design is concerned with understanding how a software system `should be organized` and `designing the overall structure of that system`.

> It is the **critical link** between `design` and `requirements engineering`, as it identifies the **`main structural components`** in a system and the **`relationships between them`**.

 - In agile processes, it is generally accepted that an early stage of an agile development process should focus on designing an overall system architecture.

### General Example
> Abstract model of the architecture for a packaging robot system.

> This robotic system can pack different types of objects.

![enter image description here](https://lh3.googleusercontent.com/UeSjEi9sfpzEpGca_JGK-_vpUNa5yAEUQHW_yTwMtNk3n9arPd8_AwSzekIEJJ7F8eY-qs1NG-Hi)

 - It uses a **vision component**:
    - To pick out objects on a conveyor.
    - Identify the type of object.
    - Select the right kind of packaging.
  - The system then moves objects from the delivery conveyor to be packaged.
     - It places packaged objects on another conveyor.

### Two Levels of Abstractions
1. *Architecture in the small* is concerned with the architecture of `individual programs`.
    - At this level, we are concerned with the way that an individual program is `decomposed into components`.
 2. *Architecture in the large* is concerned with the architecture of `complex enterprise systems` that include `other systems`, `programs`, and `program components`.
     - These enterprise systems may be distributed over different computers, which may be owned and managed by different companies.

### Architectural Design Advantages
- Software architecture is important because it affects the:
   - **Performance**.
   - **Distributability**.
   - **Maintainability**.\
  &nbsp;
 - **`Individual components`** implement the **`functional system requirements`**.
 - The dominant influence on the **`non-functional system requirements`** is the **`system's architecture`**.\
 &nbsp;
 - Explicitly designing and documenting software architecture has three advantages:
    1. <u>*Stakeholder communication*</u> The architecture is a high-level representation of the system that may be used as a focus for discussion by a range of different stakeholders.
    2. <u>*System analysis*</u> Making the system architecture explicit at an early stage in the system development requires some analysis.
        - Architectural design decisions have a profound effect on whether or not the system can meet critical requirements such as `performance`, `reliability`, and `maintainability`.
    3. <u>*Large-scale reuse*</u> An architectural model is a compact, manageable description of how a system is organized and how the components interoperate. The system architecture is often the same for systems with similar requirements and so can support large-scale software reuse.

### Description
> System architectures are often modeled informally using `block diagrams`.

 - Each **`box`** in the diagram indicates a component.
 - **`Boxes withing boxes`** indicate that the component has been decomposed to sub-components.
 - **`Arrows`** mean that data and or control signals are passed from component to component in the direction of the arrow.\
 &nbsp;
> In spite of their widespread use, these informal block diagrams may be poor architecture representations, as they show neither (1) `the type of relationships` among system components nor (2) `the component's externally visible properties`.

  - There are two ways in which an architectural model of a program is used:
 1. *As a way of encouraging discussions about the system design* A high-level architectural view of a system is useful for communication with `system stake-holders` and `project planning` because **it is not cluttered with detail**. 
       - Stake-holders can relate to it and understand an abstract view of the system. They can discuss the system as a whole without being confused by detail. 
       - The architectural model identifies the key components that are to be developed so that managers can start `assigning people to plan the development of these systems`.
2. *As a way of documenting an architecture that has been designed* The aim here is to produce a `complete` system model that shows the **different components** in a system, their **interfaces** and their **connections**.
   - The argument for such a model is that such a detailed architectural description makes it easier to understand and evolve the system.