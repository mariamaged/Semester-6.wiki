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