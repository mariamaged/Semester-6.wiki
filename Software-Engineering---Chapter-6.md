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

## 6.1 Architectural Design Decisions
![enter image description here](https://lh3.googleusercontent.com/u6LJL0EwRu7fLKecf42MGRJKK5qdGajpW2J4lP12fgpf2fwhRFrza5dlv7wyIFvKE9SYvZ6fg2TA)\
&nbsp;
> Although each software system is unique, systems in the **same application domain** often have similar architecture that reflect the fundamental aspects of the domain.\
 &nbsp;
 - **Application product lines:** are applications built around a **`core architecture`** with `variants` that specify specific customer requirements.
 - **Embedded systems and apps:** designed for personal computers and mobile devices do not have a distributed architecture for the system.
 
### Non-functional Requirements and Architectural Pattern Decision 
1. **Performance:** 
   - If performance is a critical requirement, the architecture should be designed to localize `critical operations` within a `small number of components`, with these components deployed on the `same computer` rather than distributed over the network. 
   - This may mean using a few relatively large components rather than small, finger-grain components. 
   - Using large components `reduces the number of component communications`, as most of the interactions between related system features take place within a component.
 2. **Security:**
    - If security is a critical requirement, a **`layered structure`** for the architecture should be used, with the most **critical assets** **protected** in the **innermost layers** and a high level of security validation applied to these layers.
 3. **Safety:** 
    - If safety is a critical requirement, the architecture should be designed so that **`safety-related operations`** are **`co-located`** in a single component or in a small number of components.
    - This reduces the **`cost`** and **`problems of safety validation`** and may make it possible to provide related protection systems that can `safely shut down the system in the event of failure`.
2. **Availability:** 
    - If availability is a critical requirement, the architecture should be designed to include **`redundant components`** so that is possible to replace and update components without stopping the system.
3. **Maintainability:**  
   - If maintainability is a critical requirement, the system architecture should be designed using `fine-grain`, `self-contained components` that may `readily be changed`. 
   - Producers of data should be separated from consumers.
   - Shared data structures should be avoided.

## Architectural Views
> 1. What views or perspectives are useful when designing or documenting a system's architecture?

> 2. What notations should be used for describing an architectural pattern?

 - It is impossible to represent all relevant information about a system's architecture, as a `graphical model` can only show **one** `view` or `perspective` of the system.
   - It might show:
     - How a system is decomposed into **modules**.
     - How run-time processes interact.
     - Different ways in which system components are distributed across a network.
    - Because all of these are useful at different times, for both design and documentation, you usually need to present multiple views of the software architecture.

#### 4+1 View Model of Software Architecture
![enter image description here](https://lh3.googleusercontent.com/0SW5p64Vai7DY4v88JwlwcXUmGWSiezuLmB-ZcReOPbb28GwD4Uz7NSu52PEvN4Vqxo9BRLD2BDc)\
&nbsp;
1. **A logical view:** which shows how the key abstractions in the system as objects or object classes.
   - It should be possible to relate the system requirements to entities in this logical view.
2. **A process view:** which shows how, at runtime, the system is composed of interacting processes.
    - This view is useful for making judgments about non-functional system characteristics such as **`performance`** and **`availability`**.
 3. **A development view:** which shows how the software is decomposed for development; that is, it shows the breakdown of the software into components that are implemented by a single developer or development team. 
    - This view is useful for **`software managers`** and **`programmers`**.
3. **A physical view:** which shows the system hardware and how software components are distributed across the processors in the systems.
     - This view is useful for **`systems engineers`** planning on system deployment.

## 6.3 Architectural Patterns
> You can think of an Architectural Pattern as a stylized, abstract description of good practice, which has been tried and tested in different systems and environments.
### Model View Controller Pattern
 - This pattern is the basis of interaction management in many web-based systems and is supported by many language frameworks.
 - The stylized pattern description includes:
   - **The pattern name.**
   - **A brief description.**
   - **A graphical model.**
   - **An example of the type of system where the pattern is used.**
   - **You should also include information about when the pattern is used and its advantages and disadvantages.**
 - Figure 6.5 shows the `conceptual view`.
 - Figure 6.6 shows the `run-time system architecture when this pattern is used for interaction management in a web-based system`.
 - The MVC pattern separates elements of a system, allowing them to change independently:
    - Adding a new view or changing an existing view can be done without any changes to the underlying data in the model.
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/Hbv_H5omRq3bBguk8c3I6aZLv0VCt3G2s44KXc5fo7hJYGv25gLeeqYVMH7XU2xIalITwykiRFFt)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/4OA24lKyzOf8MltffYvbhKrkkEuVDWzF91epvUcD0Bb0_PSGOGtc3uS_FRP-n5ZWlxYEgQkOAAOz)

### 6.3.1 Layered Architecture
![enter image description here](https://lh3.googleusercontent.com/mp0OA0F7uoVzmgXglT0yanBrmtBxd1bERn5Tui_uybuTVzRUtDZc7slYIHnKq9ZJGlKabjGEmlfo)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/2YpgXpOfKmmgtbCszgDTbIGFb6Hi22VGgWxmK1sJBzd1RnWMMcIvZmsrLDB2x8QccY-Fl-i7TknG)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/nulTULONus3WSwW042i9fULcSVp0r0DEy-5r8EwFAaAia7PrPc_yy3gY-4uGn3nadQAof8IlxsjU)
- The Layered Architectural pattern is another way of achieving separation and independence.
- Here, the system functionality is organized into separate layers, and each layer only relies on the facilities and services offered by the layer immediately beneath it.\
&nbsp;
 - This layered approach supports the **incremental development** of systems.
   - As a layer is developed, some of the services provided by that layer may be made available to users.\
 &nbsp;
  - The architecture is also **portable** and **changeable**.
    - If its interface is unchanged, a new layer with extended functionality can replace an existing layer without changing other parts of the system.
    - Furthermore, when layer interfaces change or new facilities is added to a layer, only the adjacent layer is affected.\
&nbsp;
 - As layered systems localize **machine dependencies**, this makes it easier to provide **`multi-platform implementations of an application system`**.
   - Only the machine dependent layers need to be re-implemented to take account of the facilities of a different operating system or database.

### 6.3.2 Repository Architecture 
![enter image description here](https://lh3.googleusercontent.com/38tBOIeidlzkcOczYLjkeUxmVoTT1vcmYXs-dwJT29UxNDOOmV22mJNsOkIUrytzPemKnBPBrDU2)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/oD--NQVumTMtdxjPb2KhdBq9Wj4kStTgfWEBZvAx27LUtIjbbCV_LOfcbYrYvaUlErhmgh5tXmgM)
> The layered architecture and MVC are examples of patterns where the view presented is the **conceptual organization** of a system.
- The repository pattern describes how a set of `interacting components can share data`.
- The majority of systems that use large amounts of data are organized around a `shared database or repository`.
- This model is therefore suited to applications in which **data is generated by one component and used by another**.
- Examples of this type of system include:
  1. Command and control systems.
  2. Management information systems.
  3. Computer Aided Design (CAD) systems.
  4. Interactive development environments for software.\
 &nbsp;
- In Figure 6.11, the repository in this case might be a **version-controlled environment** that keeps track of changes to software and allows rollback to earlier versions.\
&nbsp;
 - Components must operate around an agreed repository data model.
 - Inevitably, this a compromise between the specific needs of each tool, and it may be difficult or impossible to integrate new components if their data models do not fit the agreed schema.\
&nbsp;
 - In practice, it may be difficult to distribute the repository over a number of machines.
 - Although it is possible to distribute a logically centralized repository, this involves maintaining **multiple copies of data**.
   - Keeping these consistent and up to date adds **more overhead** to the system.\
 &nbsp;
  - In Figure 6.11, the repository is **`passive`** and **`control`** is the responsibility of the components using the repository.
  - An alternative approach, which has been derived for **`Artificial Intelligence (AI) systems`**, uses a **`"blackboard model"`** that triggers components when particular data become available.
    - Decisions about which tool is to be activated can only be made when the data has been analyzed.

### 6.3.3 Client-server Architecture
![enter image description here](https://lh3.googleusercontent.com/2nhz4RTRVXNa3HL3HP07bYgPXV-hn4NTdxYDM-OahNtL4ob0I5bymw4EiZO9JXX1mnSpa47flYOg)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/AhlZhfPyvk1ScjkMlBEo8WlGufzCQZ27WGemsNTjjTUsCn9BOvrjapljM5eSYv9EXsqe2qR-UrMj)
> The Repository pattern is concerned with the static structure of a system and does not show its **runtime organization**.

 - The Client-Server pattern illustrates a commonly used `runtime organization` for `distributed systems`.
 - A system that follows the Client-Server pattern is organized as a:
   - Set of services.
   - Associated servers.
   - Clients that access and use the services.\
&nbsp;
 - The major components of this model are:
1. A set of servers that offer services to other components.
      - Examples of servers include:
        - **Print servers** that offer printing services.
        - **File servers** that offer file management services.
        - **Compile servers** that offer programming languages compilation services.
2. A set of clients that call on the services offered by servers.
   - There will normally be several instances of a client program executing concurrently on different computers.
3. A network that allows the clients to access these services.
   - Client-Server systems are usually implemented as distributed systems, connected using Internet Protocols.\
 &nbsp;
  - Clients may have to know the names of the available servers and the services they provide.
  - However, servers do not need to know the identity of clients or how many clients are accessing their services.
  - Clients access the services provided by a server through **remote procedure calls** using a **request-reply protocol** (such as http), where a client makes a request to a server and waits until it receives a reply from that server.\
 &nbsp;
 - Figure 6.13 is a `multi-user`, `web-based` system for providing a `film and photography library`.
   - In this system, `several servers` manage and display the different types of media.
   - Video frames need to be `transmitted quickly` and `in synchrony` but at `relatively low resolution`.
   - They maybe compressed in a store, so the video server can handle video compression and decompression in different formats.
   - Still pictures, however, must be maintained at a `high resolution`, so it is appropriate to maintain them on a separate server.
   - The catalog must be able to deal with a `variety of queries` and provide `links` into the `web information system` that include data about the film and and video clips, and an `e-commerce system` that supports the sale of photographs, film and video clips.
   - The client program is simply an **integrated user interface**, constructed using a **web browser**, to access these services.
 - The most important advantage of the client-server model is that it is a distributed architecture.
    - Effective use can be made of networked systems with many different processors.
    - It is easy to add a new server and integrate it with the rest of the system.
    - Or to upgrade servers transparently without affecting other parts of the system.

### 6.3.4 Pipe and Filter Architecture
> The name "Pipe and Filer" comes from the original **Unix system** where it is possible to link processes using "pipes".
 - These passed a text stream from one process to another.
 - Systems that conform to this model can be implemented by `combining Unix commands`, using `pipes` and the `control facilities` of the Unix shell.
> The term "Filter" is used because a transformation "filters out the data" it can process from the input stream.

![enter image description here](https://lh3.googleusercontent.com/phX-q81isnBNxioFjxO1dwEmhX5hprHIvhVGj-Hcj75prP70EPaVZmKqnOPIAzt1I5aNy3JeuOps)
- This is a model of `run-time organization` of a system where `functional transformations` process their inputs and produce outputs.\
&nbsp;
- **Data flows** from one to another and is **transformed** as it moves through the **sequence**.
  - Each processing step is implemented as a transform.
  - **`Input data`** flows through these transforms until converted to **`output data`**.
  - The transformations may execute **`sequentially`** or **`in parallel`**.
  - The data can be processed by each transform **`item by item`** or **`in a single batch`**.\
 &nbsp;
- Pipe and filter systems are best suited to `batch processing systems` and `embedded systems` where there is a `limited user interaction`.

#### Example
![enter image description here](https://lh3.googleusercontent.com/7_aQMeglzDlPn1yOmyLck9AS0gqIKKSaX95VLl-epLyBG31ucnu38f29X-IvRmztEU9tkbPpyaHi)
 - An organization has issued invoices to customers.
 - Once a week, payments that have been made are reconciled with the invoice.
   - For those invoices that **have been paid**, a receipt is issued.
   - For those invoices that **have not been paid within the allowed payment time**, a remainder is issued.

### 6.4 Application Architectures
> Application systems are intended to meet a business or an organizational need.

> All business have much in common-they need to:
> - Hire people.
>  - Issue invoices.
>  - Keep accounts and so on.

> Businesses operating in the same `sector` use common-sector specific applications.

 - These commonalities have led to the development of software architectures that describe the structure and organization of particular types of software systems.
 - **Applications architectures** encapsulate the `principal characteristics` of a `class of systems`.
 - For example, in **real time systems**, there might be generic architectural models of different system types, such as:
   - Data collection systems.
   - Monitoring systems.
 - Although instances of these systems differ in detail, the common architectural structure can be **`reused`** when developing new systems of the same type.