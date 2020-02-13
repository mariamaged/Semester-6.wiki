# Software Engineering - Requirements Engineering
> The requirements of a system are the `descriptions` of the `services` that a system should provide and the `constraints on its operations`.

 - The term ***requirement*** is not used consistently in the software industry.
   - In some cases, a requirement is simply a `high-level`, `abstract` `statement` of a service that a system should provide or a constraint on the system.
   -  At the other extreme, it is a `detailed`, `formal` `definition` of a system function.\
 &nbsp;
 - ***User requirements:*** statements in a `natural language` plus `diagrams` of what services the system is expected to provide to system users and the constraints under which it must operate.
    - The user requirements may vary from `broad statements` of the system **features** required to `detailed, precise descriptions` of the system **functionality**.
- ***System requirements:*** are more **detailed**3 descriptions of the software system's **functions**, **services**, and **operational constraints**.
  - The system requirements `document` (sometimes called `functional specification`) should define exactly what is to be implemented.\
  &nbsp;
![enter image description here](https://lh3.googleusercontent.com/e0mt85PR3uvnWVb3j_ILs5N9Xsd9T1MvWjhrStZzD2zx2KhygWW5gbFIUqikrlh3B92kl1JvIvzc)  
  
 > You need to write requirements at different levels of detail because different `types of readers` use them in different ways.

 - The readers of the **user requirements** are not usually concerned with how the system will be implemented and may be `managers` who are not interested in the detailed facilities of the system.
 - The readers of the **system requirements** need to know more precisely what the system will do:
   - Because they are concerned with how it will support the business processes .
   - Because they are involved in the system implementation.\
  &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/QFsb36vi1TcHZyZHUBWTdHwo2a_5djbmXU6I9JsIHEUojeciZo628mLfbXA2nbLMp6-Vk02tF1cs) 


### Different Types of Users
> As well as `users`, many other people have some kind of interest in the system.
- **System stakeholders:** include anyone who is affected by the system in some way and so anyone who has legitimate interest in it.
  - System stakeholders range from `end-users of a system` through `managers` to `external stakeholders` such as **regulators** who certify the acceptability of the system.

### System Stakeholders for the Mentcare System
1. Patients whose information is recorded in the system and relatives of these patients.
2. Doctors who are responsible for assessing and treating patients.
3. Nurses who coordinate the consultations with doctors and administer some treatments.
4. `Medical receptionists` who manage patients' information.
5. `IT staff` who are responsible for installing and maintaining the system.
6. A `medical ethics manager` who must ensure that the system meets current ethical guidelines for patient care.
7. `Health care managers` who obtain management information from the system.
8. `Medical records staff` who are responsible for ensuring that system information can be maintained and preserved, and that record keeping procedures have been properly implemented.

## 4.1 Functional and Non-functional Requirements
1. ***Functional requirements:*** These are statements of services the system should provide.
   - How the system should react to particular inputs.
   - How the system should behave in particular situations.
   - In some cases, the functional requirements may also explicitly state what the system should not do.
2. ***Non-functional requirements:*** These are constraints on the services or functions offered by the system.
   - They include `timing constraints`, `constrains on the development process`, and constraints `imposed by standards`.
   - Non-functional requirements often apply to the system as a **whole** rather than individual system features or services.

> In reality, the distinction between different types of requirements is not as clear cut as these simple definitions suggest.

- A user requirement concerned with security, such as a statement `limiting access to authorized users`, may appear to be a non-functional requirement.
   - However, when developed in more detail, this requirement may generate other requirements that are clearly functional, such as the need to include `user authentication facilities` in the system. 

### 4.1.1 Functional Requirements
- These requirements depend on:
   - The type of software being developed.
   - The expected users of the system.
   - The general approach taken by the organization when writing requirements.
#### Examples for Mentcare System
1. A user shall be able to search the appointment lists for all clinics.
2. The system shall generate each day, for each clinic, a list of patients who are expected to attend appointments on that day.
3. Each staff member using the system shall be uniquely identified by his or her eight-digit employee number.

#### Few Notes on the Examples
- These requirements show that functional requirements may be written at different levels of detail [contrast requirements 1 and 3].\
&nbsp;
- **`Imprecision`** in the requirements specification can lead to **disputes** between customers and software developers.
- For example, the first Mentcare system requirement in the above list states that a user shall be to search the appointments lists for all clinics.
  - The rationale for this requirement is that patients with mental health problems are sometimes confused.
  - They may have one appointment at one clinic but actually go to a different clinic.
  - If they have an appointment, they will be recorded as having attended, regardless of the clinic.\
  &nbsp;
  - **A medical staff member** specifying a search requirement may expect "search" to mean that, given a `patient name`, the system looks for that name in `all appointments at all clinics`.\
  &nbsp;
   - **System developers** may interpret the requirement so that is easier to implement.
   - Their search function may require the user to `choose a clinic` and then carry out the search for `all patients who attended that clinic`.
   - This involves more user input and so takes longer to complete the search.\
&nbsp;
 - **Completeness:** means that all services and information required by the user should be defined.
 - **Consistency:** means that all requirements should not be contradictory.
 - Large systems have many stakeholders, with different `backgrounds` and `expectations`.
    - Stakeholders are likely to have different-and often inconsistent-needs.
    - These inconsistencies may not be obvious when the requirements are originally specified, and the inconsistent requirements may only be discovered after **`deeper analysis`** or during **`system development`**.

### 4.1.2 Non-functional Requirements
- They may relate to **emergent system properties** such as:
   - Reliability.
   - Response time.
   - Memory use.
 - Alternatively, they may define **constraints** on the **system implementation**, such as:
    - The capabilities of I/O devices.
    - The data representations used in interfaces with other systems.
  - Nonfunctional requirements arise through **user needs** because of:
     - Budget constraints.
     - Organizational policies.
     - The need for inter-operability with other software or hardware systems.
     - External factors, such as **`safety regulations`** or **`privacy legislation`**.
  - Types of non-functional constraints:
  1. ***Product requirements:*** These requirements specify or constrain the runtime behavior of the software.
     - Performance requirements for how fast the system must execute.
     - How much memory it requires.
     - Reliability requirements that set out the acceptable failure rate.
     - Security requirements.
     - Usability requirements.
   2. ***Organizational requirements:*** These requirements are broad system requirements derived from policies and procedures in the customer's and developer's organizations.
      - `Operational process requirements` that define how the system will be used (for example, the authentication process).
      - `Development process requirements` that specify the programming language.
      - The `development environment or process standards` to be used.
      - `Environmental requirements` that specify the operating environment of the system.
   3. ***External requirements:*** This broad heading covers all requirements that are derived from factors external to the system and its development process.
      - `Regulatory requirements` that set out what must be done for the system to be approved for use by a regulator.
      - `Legislative requirements` that must be followed to ensure that the system operates within the law.
      - `Ethical requirements` that ensure that the system will be acceptable to its users and the general public.\
 &nbsp;
![enter image description here](https://lh3.googleusercontent.com/bw_JuqNcCMLjfkncz7qWUf6W5P4-sX1C871itdnnJIraJrY5P8DAGovsPw26vGVNgwf3EtV5TI5-)\
 &nbsp;
  - Non-functional requirements are often more **`critical`** than individual functional requirements.
     - System users can usually find ways to work around a system function that doesn't really meet their needs.
     - However, failing to meet a non-functional requirement can mean the whole system is `unusable`.
     - **Aircraft system:** if it does not meed its `reliability requirements`, it will not be certified as `safe for operation`.
     - **Embedded control system:** if it fails to meet its `performance requirements`, the `control functions` will not operate correctly.\
 &nbsp;
  - The implementation of these requirements may be spread throughout the system:
     1. Non-functional requirements may affect the overall `architecture` of a system rather than individual components.
        - For example, to ensure that performance requirements are met in an embedded system, you may have to organize the system `to minimize communications between components`.
     2. An individual non-functional requirement, such as security requirement, may generate `several, related functional requirements` that define `new system services` that re required if the non-functional requirement is to be implemented. 

#### Examples for Mentcare System
![enter image description here](https://lh3.googleusercontent.com/FCQsKHP-J9EqioBhzFLXudjaAxn37myQBx9WJqVvfzbSTeZ1cLMRsvXadOXzyTdWEzVn9t4s_5Go)

#### Few Notes on the Examples 
 - Whenever possible, you should write non-functional requirements **quantitatively** so that they can be **objectively** tested.
 - You can measure these characteristics when the system is being tested to check whether or not the system has met its non-functional requirements.\
 &nbsp;
 - In practice, customers for a system often find it difficult to translate their goals into measurable requirements.
 - For some goals, such as **maintainability**, there are `no simple metrics` that can be used.\
&nbsp;
 - In other cases, even when quantitative specification is possible, customers may not be able to `relate` their needs to these specifications.
 - The don't understand what some number defining the reliability (for example) means in their `everyday experience with computers`.\
&nbsp;
 - Furthermore, the **cost** of objectively verifying measurable, non-functional requirements can be **very high**, and the  customers paying for the system may not think the costs are **justified**.\
&nbsp;
 - Non-functional requirements often conflict with and interact with other functional or non-functional requirement.
 - For example, the identification requirement requires a **card reader** to be installed with each computer that connect to the system.
 - However, there may be another requirement that requests **mobile access** to the system from doctors' or nurses' tablets or mobiles.
 - These are not normally equipped with card readers so, in these circumstances, some **`alternative identification method`** may have to be supported.
##### Metrics
![enter image description here](https://lh3.googleusercontent.com/NpdtnhO-Q7kILvkxhRljt0f5_8BqzeYaQ392nBrQkzBr8T5Hsb5FVHbKGW14xpM32mK1COMEK0hX)

## 4.2 Requirements Engineering Processes
![enter image description here](https://lh3.googleusercontent.com/o331gqJv5Ik5P2y0PUq-4XdvX8FzygsuBPHQ-YaQ7IrLVNI_whc4x993sIoBaJ9aijLOuvyjgs3v)\
&nbsp;
- The amount of **time** and **effort** devoted to each **activity** in an `iteration` depends on:
     - The the stage of the overall process.
     - The type of system being developed.
     - The budget that is available.
 - **Early in the process**, most effort will be spent on understanding `high-level business and functional requirements, and the user requirements for the system`.
 - **Later in the process**, in the outer rings of the spiral, more effort will be devoted to eliciting and understanding the `non-functional requirements and more detailed system requirements`.\
&nbsp;
 - Agile development can be used instead of `prototyping` so that the requirements and the system implementations are developed together.\
&nbsp;
 - In virtually all systems, requirements change.
     - The people involved develop a better understanding of what they want the software do.
     - The organization buying the system changes.
     - Modifications are made to the system's hardware, software, and organizational environment.

## 4.3 Requirements Elicitation
- During requirements engineering, `software engineers` work with `stakeholders` to find out about the:   
   - Application domain.
   - Work activities.
   - Services and system features that the stakeholders want.
   - The required performance of the system.
   - Hardware constraints.
 - Eliciting and understanding understanding requirements from system stakeholders is a difficult process:
    1. Stakeholders often don't know what they want from a computer system except in the most `general terms`; they may find it hard to `articulate` what they want the system to do; they make `unrealistic demands` because they don't know `what is and what is not feasible`.
    2. Stakeholders in a system naturally express requirements in their own terms and with implicit knowledge of their own work. Requirements engineers, without experience in the **customer's domain**, may not understand these requirements.
    3. Different stakeholders, with diverse requirements, may express their requirements in different ways. Requirements engineers have to discover all **potential sources of requirements** and discover **commonalities** and **conflicts**.
    4. Political factors may influence the requirements of a system. Managers may demand certain system requirements because these will allow them to increase their influence in the organization.
    5. The economic and business **`environment`** in which the analysis takes place is **`dynamic`**. It inevitably changes during the analysis process. The importance of particular requirements may change. New requirements may emerge from new stakeholders who were not originally consulted.
 - Each organization will have its own version or `instantiation` of this general model, depending on local factors:
    - The expertise of the staff.
    - The type of system being developed.
    - The standards used.\
&nbsp;
 - The process activities are:
 1. *Requirements discovery and understanding*.
    - This is the process of interacting with stakeholders of the system to discover requirements.
    - **Domain requirements** from stakeholders and **documentation** are also discovered during this stage.
2. *Requirements classification and organization*.
   - This activity takes the **`unstructured collection`** of requirements.
   - Groups **`related`** requirements.
   - Organizes them into **`coherent clusters`**.
3. *Requirements prioritization and negotiation*. 
    - Inevitably, when multiple stakeholders are involved, requirements will conflict.
    - This activity is concerned with prioritizing requirements and finding and resolving requirements conflicts through negotiation.
  4. *Requirements documentation*.
     - The requirements are documented and input into the next round of the spiral.
     - An **`early draft`** of the software requirements documents may be produced at this stage.

### 4.3.1 Requirements Elicitation Techniques
- Two fundamental techniques:
  1. Interviewing, or talking to people about what they do.
  2. Observation or ethnography, where you watch doing their job to see what **artifacts** they use, how they use them, and so on.
#### 4.3.1.1 Interviewing
1. **Closed interviews**, where the stakeholder answers a pre-defined set of questions.
2. **Open interviews**. The requirements engineering team explores a range of issues with system stakeholders and hence develops a better understanding of their needs.\
&nbsp;
 - Eliciting domain knowledge through interviews can be difficult:
    1. All application specialists use **jargon** specific to their area of work.
    2. Some domain knowledge is so familiar to stakeholders that they either find it difficult to explain or they think it is so fundamental that it isn't worth mentioning.
       - For example, for a librarian, it goes without saying, that `all acquisitions are catalogued before they are added to the library`.
       - However, this may not be obvious to the interviewer, and so it isn't taken into consideration in the requirements.\
 &nbsp;
 - To be an effective interviewer, you should bear two things in mind:
   1. You should be `open-minded`, `avoid-preconceived ideas about the system` and `willing to listen to the stakeholders`.
      - If the stakeholder comes up with surprising requirements, then you should be willing to change your mind about the system.
   2. You should prompt the interviewee to get discussions going by using a `spring-board question` or a `requirements proposal`, or by `working together on a prototype system`. They find it much easier to talk in a **defined context** rather than in **general terms**.

#### 4.3.1.2 Ethnography
- An **analyst** immerses himself or herself in the `working environment` where the system will be used.
- The day-to-day work is observed, and notes are made of the **actual tasks** in which participants are involved.
- The value of ethnography is that it helps discover `implicit` system requirements that reflect the actual ways that people work, rather than formal processes defined by the organization.\
&nbsp;
 - `Ethnography is particularly effective for discovering two types of requirements`:
 1. Requirements derived from the way in which people actually work, rather than the way in which business process definitions say they ought to work.
   - <u>Example</u>:
   -  **Air traffic controllers** may switch off a conflict alert system that detects aircraft with intersecting flight paths, even though normal control procedures specify that it should be used.
     - **The conflict alert system** is sensitive and issues audible warnings even when planes are far apart.
     - Controllers may find these distracting and prefer to use other strategies to ensure that planes are not on conflicting flight paths.
 2. Requirements derived from **`cooperation and awareness of other people's activities`**.
 - <u>Example</u>:
 - **Air traffic controllers** may use an awareness of other controllers' work to predict the number of aircraft that will be entering their sector.
 - They then modify their control strategies depending on that predicted workload.
 - Therefore, an automated ATC system should allow controllers in a sector to have `some visibility of the work in adjacent sectors`.\
&nbsp;
##### Advantages and Disadvantages
 - Ethnography is helpful to understand existing systems, but this understanding does not always help with innovation.
 - **Innovation** is particularly relevant for new product development.\
&nbsp;
 - Ethnographic studies can reveal critical process details that are often missed by other requirements elicitation techniques.
 - However, because of its focus on the **`end user`**, this approach is not effective for discovering **`broader organizational or domain requirements`** or for suggestion innovation.

### 4.3.2 Stories and Scenarios
> They are a `description` of how the system can be used for a `particular task`.

 - They describe:
    - What people do.
    - What information they use and produce.
    - What systems they may use in the process.
  - **Stories:** are written as `narrative text` and present a high-level description of system use.
  - **Scenarios:** are usually structured with specific information collected such as `inputs` and `outputs`.

#### Example Story for iLearn System
![enter image description here](https://lh3.googleusercontent.com/dV0_IqqYujkOOA5FOhhRl12NZoT0MlWTBCyp8EpSad9nurouFatdBq46gWJ50Aqo3X1S6ItGqJLB)

#### Example Scenario for iLearn System
![enter image description here](https://lh3.googleusercontent.com/yk4UzRQYA6BGR0yBNqoT91kj5r-nmWPCBj2Gkk5ey9ab7Syo_doK46KnhzI9MyCWV2FK0D53lfUj)\
&nbsp;
 - A scenario starts with an `outline` of the `interaction`.
 - During the **`elicitation process`**, **`details are added`** to create a **`complete description`** of that interaction.
 - At its most general, a scenario may include:
1. A description of what the system and users expect when the scenario starts.
2. A description of the normal flow of events in the scenario.
3. A description of what can go wrong and how resulting problems can be handled.
4. Information about other activities that might be going on at the same time.
5. A description of the system state when the scenario ends.

## 4.4 Requirements Specification
 - Requirements specification is the process of writing down the user and system requirements in a **requirements document**.
 - Ideally, the user and system requirements are:
    - Clear.
    - Unambiguous.
    - Easy to understand.
    - Complete.
    - Consistent.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/2ETIAeTqPPJTPDpEb9xGPN1BBxCcIFMMsSbjGe2tG2tfcLzKRFOjqvxdkuWAJ3lvmkvHNZSuL-nM)\
 &nbsp;
  - Ideally, the system requirements should only describe the `external behavior` of the system and its `operational constraints`.
  - They should not be concerned with how the system should be **`designed`** and **`implemented`**.
  - However, it is neither possible to exclude all design information:
    1. You may have to design an initial architecture of the system to help structure requirements specification.
    2. In most cases, systems must interoperate with existing systems which constrain the design and impose requirements on the new system.
    3. The use of a specific architecture to satisfy non-functional requirements, such as N-version programming to achieve reliability, maybe necessary. An external regulator who needs to clarify that the system is safe may specify that an architectural design that has been already certified should be used.

### 4.4.1 Natural Language Specification
- It is `expressive`, `intuitive`, and `univesal`.
- It is also potentially `vague` and `ambiguous`, and its interpretation `depends on the background of the reader`.
- As a result, there have been many proposals for alternative ways to write requirements.\
&nbsp;
 - To minimize misunderstandings when natural language requirements:
1. Invent a **standard format** and ensure that all requirement definitions adhere to that format. Standardizing this format makes `omission` less unlikely and requirements easier to check. I suggest that, wherever possible, you should write the requirement in **one or two sentences** of natural language.
 2. Use language consistently to distinguish between mandatory and desirable requirement. 
    - **Mandatory** requirements are requirements that the system must support and are usually written using `"shall"`.
    - **Desirable** requirements are not essential and are written using `"should"`.
2. Use text highlighting (bold, italic, or color) to pick out key parts of the requirement.
3. Do not assume that readers understand technical, software engineering language. It is easier for words such as "architecture" and "module" to be misunderstood. Whenever possible, you should avoid use of `jargon`, `abbreviations` and `acronyms`.
4. Whenever possible, you should try to associate a rationale with each user requirement. The **rationale** should explain `why` the requirement has been included and `who` proposed the requirement, so that you know whom to `consult` if the requirement changed.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/rBJeaLCsW7HYEBLpZRSXX6a1poX3UxtEqX-MiwWeiQYtHUZMv8vIqObQHE2XiJG0a66bKPvNBJd4)

### 4.4.2 Structured Specifications
- The approach maintains most of the **expressiveness** and **understandability** of natural language but ensures that some **uniformity** is imposed on the specification.
- Structured language `notations` use `templates` to specify system requirements.
- The specification may use `programming language constructs` to show `alternatives` and `iteration` , and may highlight key elements using `shading` or `different fonts`.\
&nbsp;
 - You define one or more standard templates for requirements and represent these templates as `structured forms`.
 - The specification maybe structured around:
   -  The objects manipulated by the system.
   - The functions performed by the system.
   - The events processed by the system.
- The following information should be included:
  1. A description of the function or entity being specified.
  2. A description of its inputs and the origin of these inputs.
  3. A description of its outputs and destination of these outputs.
  4. Information about the information needed for the computation or other entities in the system that are required.
  5. A description of the action to be taken.
  6. If a functional approach is taken, a **`precondition`** setting out what must be true before the function is called, and a **`postcondition`** specifying what is true after the function is called.
  7. A description of the side effects (if any) of the operation.
 - **Tables** and **graphical models** can show:
    - How computations proceed.
    - How users interact with the system.
    - How the system state changes.
    - How sequences of actions are performed.
    - Tables are particularly useful when there are a number of possible alternative situations and you need to describe the action to be taken for each of these.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/IjHiGFSDMmvAR4ERRTmChsRoviNJThj9GEdPLDBrp-8IXau999CF8xV80fzLkrdCJ_tXwVSbpX09)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/cn5NtYE0gXwCvF-0l2sWcETYo3cx_zTKB00pqIx1kAg2lhShLhcpxmQdtb17n-KVpIKpXoOkAs1p)

### 4.4.3 Use Cases
![enter image description here](https://lh3.googleusercontent.com/ZUsyLhR24Wv9sH7UnO0gMpd3MIKy_1fK-JWKKZPWscCxQtIIWwPdJNXMaVVP7Uo2FdBFh_IyL_VH)
> Use cases are a way of describing **Interactions between users and a system** using a `graphical model` and `structured text`.

 - In their simplest form, a use case identifies the `actors involved` in an interaction and names the `type of interaction`.
 - Actors in the process, who maybe human or other systems, are represented as **stick figures**.
 - Each class of interaction is represented as a **named ellipse**.
 - Lines link the actors with the interaction.
 - Optionally, arrowheads may be added to lines to show how the interaction is initiated.\
&nbsp;
 - You then add `additional information` describing the interaction with the system.
 - The additional information may be a `textual description` or more `graphical models such as the UML sequence or state charts`.
 - A brief description of the Setup Consultation use case:\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/4KsFF1m3SdSxpUepRsbqzwhColJHUvgpCX6fDZpOzq4VOE3QnGevVQSo0EX9-u59duaDKdwntgwo)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/vOuRKcUOZPSMrUjvaWpJiH086xVXCh_T5Zm0fPpHoBX2wB0vMsyT6YaaItSQ1ZicRNBoIBEpN4s7)

### 4.4.4 The software requirements document
> Debate `for detailed SRS (Software Requirements Specification)`:
 - Essential when systems are outsourced for development.
 - When different teams develop different parts of the system.
 - When a detailed analysis of the requirements is mandatory.
> Debate `against detailed SRS (Software Requirements Specification)` and `for agile incremental requirements`.
 - Requirements change so rapidly that a requirements document is out of date as soon as it is written, so the effort is largely wasted.
 - Rather than a formal document, agile approaches often collect user requirements incrementally and write these on `cards` or `whiteboards` as `short user stories`.
 - The user then prioritizes these stories for implementation in the next increment of the system.
 - For `business systems` where requirements are `unstable`, this approach is a good one.
 - However, it is easy to forget the requirements that apply to the system as a whole when focusing on the functional requirements for the next system release.
 #### Users of SRS
 ![enter image description here](https://lh3.googleusercontent.com/4WX9wVOSeeOycVxLPmFbOdobQw9obpC_MNZHoXQ3Mr94mOvUw_aPN6LhhKHtcdMaB-wRJMCLfbjj)\
 &nbsp; ![enter image description here](https://lh3.googleusercontent.com/lduZFobylcrwJ02F5IoYdLksqvQa6Z0wMD7wPGdxM7acyFFf5XBtinlP2gp2_5ZPTRphmklXZFiA)
