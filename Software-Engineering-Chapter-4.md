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

- A user requirement concerned with security, such as a statement limiting `access to authorized users`, may appear to be a non-functional requirement.
   - However, when developed in more detail, this requirement may generate other requirements that are clearly functional, such as the need to include user authentication facilities in the system. 