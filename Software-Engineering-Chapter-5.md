# Software Engineering  - System Modeling
- You may develop models of both the existing system and the system to be developed:
   1. Models of the existing system are used during requirements engineering. They help clarify what the existing system does, and they can be used to focus a stakeholder discussion on its **strengths** and **weaknesses**.
   2. Models of the new system are used during requirements engineering to help explain the proposed requirements to other system stakeholders. Engineers use these models to **`discuss design proposals`** and to **`document the system`** for implementation. If you use a model-driven engineering process, you can generate a complete or partial system implementation from system models.

> **Model:** is an abstraction of the system being studied rather than an `alternative` representation of the system.
- **Abstraction:** deliberately simplifies a system design and picks out the most salient characteristics.
- **Representation:** should maintain all the information about the entity being represented.\
&nbsp;
 - You may develop different models to represent the system from different perspectives:
    1. `External perspective`, where you model the context or environment of the system.
    2. `Interactive perspective`, where you model the interactions between a system and its environment, or between the components of a system.
    3. `Structural perspective`, where you model the organization of a system or the structure of the data processed by the system.
    4. `Behavioral perspective`, where you model the dynamic behavior of the system and how it responds to events.\
 &nbsp;
 - There are three ways in which graphical models are commonly used:
 1. As a way to stimulate and focus discussion about an existing or proposed system. The purpose of the model is to stimulate and focus discussion among the software engineers involved in developing the system. The models may be **`incomplete`**, and they may use the modeling notation **`informally`**. This is how models are used in **`agile modeling`**.
 2. As a way of documenting an existing system. When models are used as documentation, they `do have to be complete`, as you may only  need to use models to document some parts of the system. However, these models have to be `correct`-they should use the notation correctly and be an accurate description of the system.
 3. As a detailed system description that can be used to generate a system implementation.  Where models are used as a part of a model-based development process, the system models have to be both `complete` and `correct`. They are used as a basis of for generating the source code, and you therefore have to be very careful not to confuse similar symbols.
#### *UML Diagram Types (for object-oriented modeling)*
1. *Activity diagrams*, which show the activities involved in the process or in data processing.
2. *Use case diagrams*, which show the interactions between a system and its environement.
3. *Sequence diagrams*, which show the interactions between actors and the system and between system components.
4. *Class diagrams*, which shows the object classes in the system and the associations between these classes.
5. *State diagrams*, which show how the system reacts to internal and external events.

## 5.1 Context Modeling
- At an `early stage` of the system specification, you should decide on the **system boundaries**.
  - What is and what is not part of the system being developed.
  - You may decide that `automated support` for some business processes should be implemented in the software being developed.
  - But that other processes should be `manual` or supported by `different systems`.
  - You should look at possible `overlaps in functionality` with existing systems and decide where `new functionality` should be implemented.
  - These decisions should be made early in the process to limit the system **`costs`** and the **`time`** needed for understanding the system requirements and design.
- <u> Example:</u> 
   - `Mentcare patient information system`.
   - Intended to manage information about patients attending mental health clinics and the treatments that have been prescribed.\
   &nbsp;
   - <u>Decision 1</u>: You have to decide whether the system should focus **exclusively** on collecting information about consultations (`using other systems to collect personal information about patients`).
   - <u>Decision 2</u>: Or whether it should also collect personal patient information.\
   &nbsp;
   - **Advantage for decision 1:** you avoid duplicating data.
   - **Disadvantage for decision 2:** using other systems may make it slower to access information, and if these systems are unavailable, then it may be impossible to use the Mentcare system.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/49E09wJWzPu1izZ4gdKW1n_SgfOtS9gO5Zj6LBCcGzmvODnAnXtS_KKh5W-LRlkVCZEdN26rwvdY)

#### Context Models
- Context models normally show that the environment includes several other automated systems.
- However, they do not show the `types of relationships` between the systems in the environment and the system that is being specified.
- External systems might (1)`produce data for` or (2)`consume data from` the system.
- They might (3)`share data with` the system, or they might (4)`be connected directly`, through a network or not connected at all.
- They might be (5)`physically co-located` or (6)`located in separate buildings`.\
&nbsp;
> UML activity diagrams may be used to show the business processes in which systems are used.

![enter image description here](https://lh3.googleusercontent.com/bFJx5RqzCmnMo9-FSurE1ZnX7wE_qUiyG9-qhmWwHqKFOdC86VlgYFSSPpZWIJ7HiEurBqe5Tgsa)\
&nbsp;
 - **Start of process:** indicated by a filled circle.
 - **End of process:** indicated by a filled circle inside another circle.
 - **Activities:** indicated by rectangles with round corners and represent the specific sub-processes that must be carried out.
 - **Flow of work:** are represented by arrows from one activity to another.
   - Arrows may be annotated with guards (in square brackets) that specify when the flow is followed.
 - **Activity coordination:** indicated by a solid bar.
   - When the flow from more than one activity leads to a solid bar, then all of these activities must be complete before progress is possible.
   - When the flow from a solid bar leads to a number of activities, these may be executed in parallel.
   - Therefore, in Figure 5.2, the activities to `inform social care` and the `patient's next of kin`, as well as to `update the detention register`, may be **concurrent**.

## 5.2 Interaction Modeling
> All systems involve interaction of some kind.

 1. **User interaction, which involves user inputs and outputs**.
 2. **Interaction between the software system being developed and other systems in its environment**.
 3. **Interaction between the components of a software system**.
- `User interaction` modeling is important as it helps to identify user requirements.
- `System-to-system interaction` modeling highlights the communication problems that may arise.
- `Components interaction` modeling helps us understand if a proposed system structure is likely to deliver the required system performance and dependability.\
&nbsp;
 - Two approaches to interaction modeling:
 1. `Use case modeling`, which is mostly used to model interactions between a system and external agents (human users or other systems).
 2. `Sequence diagrams`, which are used to model interactions between system components, although external agents may also be included.

### 5.2.1 Use Case Modeling
- A use case can be taken as a `simple description` of what a user `expects` from a system in that interaction.
- Each use case represents a `discrete task` that involves `external interaction` with a system.
- In its simplest form, a use case is shown as an **ellipse**, with the actors involved in the use case represented as **stick figures**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/vW443iHqLB58KKLEjJkJyNXYmbHYzeNY3CiM08D39ZnLJheDdBwK3Au5mLTi-fC8_gg67u01ycPk)\
&nbsp;
 - Use case diagrams give a simple overview of an interaction, and you need to add more detail for complete interaction description.
 - This can be a **`textual description`**, a **`structured description`** in a table, or a **`sequence diagram`**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/c5WG48LafC3KEbebO7uD-h31ZwYspr5UmPuLaDgS09tjUUqoNvlh26WQd0VuJZwVBKI6MGzHykU-)\
&nbsp;
- **Composite** use case diagrams show a number of different use cases.
-  Sometimes, it is possible to include all possible interactions within a system in a single composite use case diagram. 
- However, this may be impossible because of the number of use cases.
- In such cases, you may develop several diagrams, each of which shows `related` use cases.
  - For example, Figure 5.5 shows all of the use cases in the Mentcare system in which the actor "Medical Receptionist" is involved.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/e5ueBiO2BTRK2_opd1rgs9RWdtvqoPeYUa9yX18S-523Zybk_u-jr1fIvrv9LdcmRWqCLHFiWQCt) 