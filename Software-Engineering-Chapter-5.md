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

### 5.2.2 Sequence Diagrams
> A sequence diagram shows the sequence of interactions that take place during a particular use or use case instance.
1. The `object` and `actors` involved are listed along the top of the diagram, with a `dotted line drawn vertically` from these .
2. `Annonated arrows` indicate interactions between objects.
3. `The rectangle on the dotted line` indicates the `lifeline` of the object concerned. You read the sequence of interaction from top to bottom.
4. `The annotations on the arrows` indicate the calls to the objects, their parameters, and the return values.
5. `A box named alt` is used with the conditions in square brackets, with alternative interaction options separated by a dotted line.

#### Example 1
![enter image description here](https://lh3.googleusercontent.com/S9Oaoehagbm8HSC1K4RujDxP3pgf9TW-g_5vRbGgqJyFd4aC0UEtQ4akteJWPnaUmuYkfyu8ok0F)

#### Description
1. The medical receptionist triggers the `ViewInfo method` in an **`instance P`** of the **PatientInfo class**, supplying the patient's identifier, PID to identify the required information. P is a user interface object, which is displayed as a `form` showing patient information.
2. The instance P calls the database to return the information required, supplying the receptionist's identifier to allow security checking.
3. The database checks with an authorization system that the receptionist is authorized for this action.
4. If *`authorized`*, the patient information is returned and is displayed on a form on the user's screen. If *`authorization fails`*, then an error message is returned. The box denoted by "alt" in the top-left corner is a choice box indicating that one of the contained interactions will be executed. The condition that selects the choice is shown in square box.

#### Example 2
![enter image description here](https://lh3.googleusercontent.com/jljQwRuFuojA9wohaf6SfVbA5oDZ7K80SY6XOHXBzEqmsnG9gNtGCeReMmrfC2sktTvSniiqxdK4)

#### Description
1. The receptionist logs on to the PRS.
2. Two options are available (as shown in the "alt" box). These allow:
   - The direct transfer of updated patient information in the Mentcare database to the PRS.
   - The direct transfer of summary health data from the Mentcare database to the PRS.
3. In each case, the receptionist 's permissions are checked using the authorization system.
4. Personal information may be transferred directly from the user interface object to the PRS. Alternatively, a summary record may be created from the database, and that record is then transferred.
5. On completion of the transfer, the PRS issues a status message and the user logs off.

## 5.3 Structural Modeling
> Structural models of software display the organization of a system in terms of components that make up the system and their relationships.
 - Structural models may be:
   - **Static models**, which show the organization of the system design.
   - **Dynamic models**, which show the organization of the system when it is executing.
 - You create structural models of the system when you discussing and designing the `system architecture`.

### 5.3.1 Class Diagrams 
> Class diagrams are used when developing an **object-oriented system model** to show the **classes** in the system and the **associations** between these classes.

![enter image description here](https://lh3.googleusercontent.com/fDu5tGFmDi_oP3cYumALEmFGZYkeDrfyS7wDHXNvz9_JeE7pgjhxcNFeGKoJAP-tWE_Bqmszb6PN)\
&nbsp;
 - You can name associations to give an indication of the type of relationship that exists.
 - In Figure 5.8 each end of the association is annotated with a 1, meaning that there is a **`1:1 relationship`** between objects of this class.  
   - That is, each patient has exactly one patient record, and each record maintains information about exactly one patient.
 - In Figure 5.9, other multiplicities are shown.
     - You can define that an **`exact number of objects are involved (e.g., 1..4)`**, or by using a *, indicate that there are an **`indefinite`** number of objects involved in the association.
     - For example, the (1..*) multiplicity on Figure 5.9 on the relationship between `Patient` and `Condition` shows that a patient may suffer from several conditions and that the same condition may be associated with several patients.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/4FPOUjHPU3CRnzaz_em02Kxt2jiuFUIGibq19fDTjA7eVOVlYAXWH9r8027PbG0bSGuMzmFrtFG6)\
&nbsp;
 - At this level of detail, class diagrams look like **semantic data models**.
    - Semantic data models are used in database design.
    - The show the data entities, their associated attributes, and the relations between these entities.
    - You can think of `entities` as `simplified object classes`.
    - You can think of `attributes` as `object class attributes`.
    - You can think of `relations` as `named associated between object classes`.
  - In the UML, you show attributes and operations by extending a simple rectangle that represents a class.
     1. The name of the object class in the `top section`.
     2. The class attributes are in the `middle section`. This includes the `attibute names` and, optionally, `their types`. 
     3. The operations (called methods in Java and other OO programming languages) associated with the object class are in the `lower section` of the section.

### 5.3.2 Generalization
> **Generalization** is an everyday technique that we use to manage complexity.
 - Rather than learn about the detailed characteristics of everything that we experience, we learn about `general classes` (animals, cars, houses,etc.) and learn the characteristics of these classes.
 - `General statements` apply to all `class members`; for example, all rodents have teeth for gnawing.\
 &nbsp;
***
       Good Design Practice
  - If changes are proposed, then you do not have to look at all classes in the system to see if they are affected by the change.
  - You can make the change at the most general level.
  - In object-oriented languages, such as Java, generalization is implemented using the **`class inheritence mechanisms`** built into the language.
***
![enter image description here](https://lh3.googleusercontent.com/L7lAnfzIlutCd-NsbFUxhZbLdxWau-XZV1Ff6uail1Y91KtC8qOKq59LnxL8onepfqODYu3slpN0)\
&nbsp;
 - The generalization is shown as **arrowheads pointing up to the most general class**.
 - In a generalization, the attributes and operations associated with higher-level classes are `also associated` with the lower-level classes.
 - The lower-level classes are subclasses that `inherit` the `attributes` and `operations` from their superclasses.
 - These lower-level classes then add more specific attributes and operations.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/cZh2Yuii83COGHbsh-AdxfUafy8zWaF15nPNlq3jG1wAHV-y-2kEsEl25PPK3_8uLCflK94Wx7qo)

### 5.3.3 Agregation
> Objects in real world are often made up of different parts. 
 - For example, a `study pack` for a course may be composed of a:
    - Book.
    - PowerPoint Slides.
    - Quizzes.
    - Recommendations for further reading.
 - The UML provides a special type of association between classes called aggregation, which means that one object (the whole) is composed of other objects (the parts).
 - To define aggregation, a **diamond shape** is added to the link next to the class that represents the whole.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/bylIiUONX1tJDaPvMeFtDGf5mCNl2dvG7PhvWajLgLKYkBR4GXcLLvNYlE2xz3XPrUWmxeBKZXYV)\
&nbsp;
 - Figure 5.13 shows that a patient record is an aggregate of Patient and an indefinite number of consultations.
 - That is, the record maintains personal patient information as well as an individual record for each consultation with a doctor.

## 5.4 Behavioral Models
> Behavioral models are models of the `dynamic behavior` of a system as it `executes`.
 - This shows `what happens or what is supposed to happen` when a system responds to a stimulus from its environment.
 - **These stimuli** may be either `data` or `events`:
1. Data becomes available that has to be processed by the system. The availability of the data triggers the processing.
2. An event happens that triggers system processing. Events may have associated data, although this is not always the case.
***

    Driven by data
 - **Many business systems** are **`data-processing systems`** that are primarily driven by data. 
 - They are controlled by the data input to the system, with relatively little external event processing.
 - For example, a phone billing system will accept information about calls made by a customer, calculate the costs of these calls, and generate a bill for that customer.
***

    Driven by events
 - **`Real-time systems`** are usually event-driven, with limited data processing. 
 - For example, a landline phone switching system responds to events such as "handset activated" by generating a dial tone, pressing keys on handset by capturing the phone number, and so on.

### 5.4.1 Data-driven Modeling
- Data-driven models show the `sequence of actions involved in processing` **input data** and generating an **associated output**.
- They can be used during the analysis of requirements as they show end-to-end processing in a system.
- Data Flow Diagrams (DFD) can be represented in the UML as `activity diagrams`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/YkYzcVIwDKdii1nkuF-9ZdUOOfk9440GHYCALZwDm7yt0x4v8Glwoz-YgsibvtziOhjRzio66l45)\
&nbsp;
 - An alternative way of showing the sequence of processing in a system is to use UML sequence diagrams.
 - If you draw these so that the messages are only sent from `left to right`, then they show the sequential data processing in the system.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/RVIs5PO6Y8tIdzm_rsbr1Mju6WkuSs2GzQwkhFcw_WJAvSQF-U9xA9qrafI1HbbQs2ehp3qHOw5u)

### 5.4.2 Event-driven Modeling
- It is based on the assumption that a system has a `finite number of states` and that events (stimuli) may cause a `transition` from one state to another.
- For example, a system controlling a valve may move from a state "Valve open" to "Valve close" when an operator command (the stimulus) is received.
#### Oven Example
![enter image description here](https://lh3.googleusercontent.com/j5jOhYC_fn5U4L3zkUu7yx7VitDkZrPYaAramQFfVhCrlxb8y4HS-KOgSyT76gsqI4smissq0Mfn)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/hFE86D_Q1tLaqhqjbYXa_SsAKbaViTGeY6VFy_uw9nT_7B9L1_poJMShuQZbPR7oTEPftJ_t1GMU)
 - This simple oven has:
    - A switch to select full or half power.
    - A numeric keypad to input the cooking time.
    - A Start/Stop button.
    - An alphanumeric display.
  - I have assumed that the sequence of actions in using a miocrowave is as follows:
    1. Select the power level (either half power or full power).
    2. Input the cooking time using a numeric keypad.
    3. Press **Start** and the food is cooked for the given time.
 - For safety reasons, the oven should not operate when the door is open, and, on completion of cooking, a buzzer is sounded.
 - The oven has a simple display that is used to display `various alerts and warning messages`.\
&nbsp;
 - In UML state diagrams, `rounded rectangles` represent `system states`.
 - They may include a `brief description` (following "do") of the `actions` taken in that state.
 - The labeled arrows represent stimuli that force a transition from one state to another. 
 - You can indicate start and end states using filled circles, as in activity diagrams.\
&nbsp;
 - The problem with state-based modeling is that the number of possible states increases rapidly.
    - For large systems, therefore, you need to hide detail in the models.
    - One way to do this is by using the notation of a **"superstate"** that encapsulates a number of separate states.
    - This superstate looks like a single state on high-level model but is then **`expanded`** to show more detail on a separate diagram.\
 &nbsp;
  > The **Operation** superstate includes a number of sub-states.
  - It shows that an operation starts with a `status check` and that if any problems are discovered an alarm is indicated and operation is deactivated.
  - Cooking involves running the microwave generator for the specific time.
  - On completion, a buzzer is sounded.
  - If the door is opened during the operation, the system moves to the disabled state.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/5LvCHxbZM3CAL-7In0uFHcGHmfrfVeLz0qr0o4dlkbeQPmRtikxh1830gynker81wrUn2Hy4cPQ_)

### 5.4.3 Model-driven Engineering
- Model-driven development is an approach to software development `whereby models rather than programs` are the `principal outputs` of the development process.
- The programs that execute on hardware/software platform are `generated automatically` from the models.
       
## 5.5 Model-driven Architecture
- The MDA method recommends that three types of abstract system model should be produced:
1. A *computation independent model (CIM)*. CIMS model the important domain abstractions used in a system and so are sometimes called **`domain models`**. 
    - You may develop several different CIMs, reflecting different views of the system. 
   - For example, there may be a **security** CIM in which you identify important security abstractions such as an `asset`, and a `role` and a `patient record CIM`, in which you describe abstractions such as patients and consultations.
2. A *platform-independent model (PIM)*. PIMs model the `operation` of the system without reference to its `implementation`.
   - A PIM is usually described using UML models that show the `static system structure` and `how it responds to external and internal events`.
3. *Platform-specific models (PSM)*. PSMs are transformations of the platform-independent model with a separate PSM for each **application platform**.
   - In principle, there maybe layers of PSM, with each layer adding some platform-specific detail.
   - So, the first level PSM could be middle-ware specific but database-independent.
   - When a specific database has been chosen, a database-specific PSM can be generated.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/VeAtP3_DkQsH74k8SW9YvcIEbPwQPcmlZ9ZSJkRPRLC50Z2pFJTpPpaHlvKBYfj-O2HgZBxzXUPk)
***
    Advantages of MDE
 - Proponents of MDE argue that this raises the level of abstraction in software engineering so that engineers no longer have to be concerned with **programming language details** or the **specifics of execution platforms**.
    - This reduces the likelihood of errors.
    - Speeds up the design and implementation process.
    - Allows for the creation of reusable, platform-independent application models.
 - By using `powerful tools`, `system implementations` can be generated for `different platforms` from the `same model`.
 - Therefore, to adapt the system to some new platform technology, you write a **model translator** for that platform.
 - When this is available, all platform-independent models can then be rapidly re-hosted on the new platform.
***

    Translation of high-level CIM model to PIM model.
 - Remains a research problem.
 - For production systems, use intervention is normally required.
 - A particularly difficult for automated model transformation is the need to link the concepts used in different CIMs.
 - For example, the concept of a role in security that includes role-driven access control may have to be mapped onto the concept of a staff member in hospital CIM.
 - Only a person who understands both security and the hospital environment can make this mapping.

****

    Translation from PIM to PSM
 - Simpler technical problem.
 - `Commercial tools` and `open-source tools` are available that provide translators from PIMs to common platforms such as **Java** and **J2EE**.
 - They use an extensive library of platform-specific rules and patterns to convert from PIM to a PSM.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/soQE0bEoXNWYVucqDug7TH-r6J9MhA5twD5-FymyNU63j_uTjkTp0JsIGTPfiWwoTKzAcq75Khi_)
