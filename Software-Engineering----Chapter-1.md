# Software Engineering - Chapter 1
> Software systems are abstract and intangible.
 - They are not **constrained** by the `properties of materials`, nor are they **governed** by `physical laws` or by `manufacturing processes`.
 - This simplifies software engineering, as there are `no natural limits` to the potential of software.
 - However, because of the lack of physical constraints, software systems can quickly:
    - Become extremely complex,
    - Difficult to understand,
    - Expensive to change.\
 &nbsp;
> There are many different types of software system, ranging from **simple embedded systems** to **complex, worldwide information systems**.

 - Many of the so-called software failures are a consequence of two factors:
   1. ***Increasing system complexity*** As new software engineering techniques help us to build larger, more complex systems, the demands change.
      - Systems have to be built and delivered more quickly; 
      - Larger, even more complex systems are required;
      - Systems have to have new capabilities that were previously thought to be impossible.
      - New software engineering techniques have to be developed to meet new the challenges of delivering more complex software.
   2. ***Failure to use software engineering methods*** It is fairly easy to write computer programs without using software engineering methods and techniques.
       - Many companies have drifted into software development as their products and services have evolved.
       - They do not use software engineering methods in their everyday work.
       - Consequently, their software is often more expensive and less reliable than it should be.

## 1.1 Professional Software Development
 - Professional software is intended for use by someone **apart from its developer** and that **teams** rather than individuals usually develop the software.
 - It is maintained and changed throughout its life.
 - Software is not just the programs themselves but also `associated` 
    - **Documentation**.
    - **Libraries**.
    - **Support web-sites**.
    - **Configuration data**.
  - A system may consist of:
     - **Several separate programs**.
     - **Configuration files** that used to set up these programs.
     - **System documentation**, which describes the structure of the system.
     - **User documentation**, which explains how to use the system.
     - **Websites** for users to download recent products.\
  &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/yKLuI-mHa_ceDdOh8TehKmCTG6Ps0Z67uZwBBD8AvRNj6romJYTvKhnc9X9vewB2ehrwPzDfZkmN)\
&nbsp;
 - Software engineers are concerned with developing software products, that is, software that can be *`sold`* to a customer.
 - There are two kinds of software product:
1. ***Generic products***
  - These are standalone systems that are produced by a development organization and sold on the open market to any customer who is able to buy them.
  - Examples of this type of product is include 
      - `Apps for mobile devices`,
     -  `Software for PCs such as databases, word processors, drawing packages and project management tools`.  
  - This kind of software also includes **"vertical"** applications designed for a specific market such as 
    - `Library information systems`, 
    - `Accounting systems`, 
    - `Systems for maintaining dental reocrds`. 

2. ***Customized (or bespoke) software*** 
 - These are the systems that are commissioned by and developed for a particular customer. 
 - A software contractor designs and implements the software especially for that customer.
 - Examples of this type of software include: 
   - `Control systems for electronic devices`, 
   - `Systems written to support a particular business process`,
   - `Air traffic control systems`.\
&nbsp;
 - The critical distinction between the types of software is that, in generic products, the organization that develops the software controls the **software specification**.
 - This means that if *if they run into development problems*, they can rethink what is to be developed.
 - For custom products, the specification is developed and controlled by the organization that is buying the software.

### 1.1.1 Software Engineering
1. ***Engineering discipline*** -->
     - Engineers make things work.
     - They apply theories, methods and tools where they are appropriate.
     - However, they use them selectively and always try to discover solutions to problems even when there are no applicable theories  and methods.
     - Engineers also recognize that they must work within `organizational` and `financial` constraints.
2. ***All aspects of software production*** --> 
   - Software engineering is not just concerned with the `technical processes` of software development.
   - It also includes activities such as `software project management`.
   - Development of `tools`,`methods`, and `theories` to support software development.\
 &nbsp;
 #### Software Process
 1. *Software Specification*, where customers and engineers define the software to be produced and the constraints on its operation.
 2. *Software development*, where the software is designed and programmed.
 3. *Software validation*, where the software is checked to ensure that it is what the customer requires.
 4. *Software evolution*, where the software is modified to reflect changing customer and market requirements.

#### Issues that Affect Software
1. *Heterogeneity* --> 
   - Increasingly, systems are required to operate as **distributed systems** across networks that include different types of computers and mobile devices.
   - As well as running on general-purpose computers, software may also execute on mobile phones and tablets.
   - You often have to integrate new software with **older legacy systems** written in **different programming languages**.
 2. *Business and social change* -->
      - Businesses and society are changing incredibly quickly as emerging economics develop and new technologies become available.
2. *Security and trust* -->
    - As software is intertwined with all aspects of our lives, it is essential that we can trust that software.
    - This is especially true about **remote software systems** accessed through a web-page or web service interface.
    - We have to make sure that **malicious users** cannot successfully attack our software and that **information security** is maintained.
3. *Scale* -->
   - Software has to developed across a very wide range of scales, from very **small embedded systems** in portable or wearable devices through to **internet-scale, cloud-based systems** that serve a global community.

### 1.1.2 Software Engineering Diversity
> Software engineering is a **systematic** approach to the production of software that takes into account `practical cost`, `schedule`, and `dependability issues`, as well as the `needs` of software customers and producers.

 - The specific methods, tools and techniques used depend on the organization developing the software, the type of software, and the people involved in the development process.\
&nbsp;
 - However, the **SEMAT** initiative proposes that there can be a fundamental `meta-process` that can be `instantiated` to create different kinds of process.
#### Types of Applicatioms
1. ***Stand-alone applications*** -->
   - These are application systems that run on personal computers or apps that run on mobile devices.
   - They include all necessary functionality and may not need to be connected to a network.
   - Examples of such applications are **office applications on a PC**, **CAD programs**, **photo manipulation software**, **travel apps**, **productivity apps**.

2. ***Interactive transaction-based application*** -->
   - These are applications that execute on a remote computer and that are accessed by users from their own computers, phones, or tablets.
   - Obviously, these include web applications such as **e-commerce applications** where you interact with a remote system to buy goods and services.
   - This class of application also includes 
     - **Business systems**, where a business provides access to its systems through a **`web browser`** or **`special-purpose client program`**.
     - **Cloud-based services**, such as mail and photo sharing.   
    - Interactive applications often incorporate a large `data store` that is `accessed` and `updated` in each `transaction`.

3. ***Embedded Control Systems*** -->
     - These are software control systems that control and manage **hardware devices**.
    - Numerically, there are probably more embedded systems than any other type of system.
    - Examples of embedded systems include:
      -  The software in a mobile (cell) phone.
      - Software that controls antilock braking in a car.
      - Software in a microwave oven to control the cooking process.
4. ***Batch Processing Systems*** -->
   - These are business systems that are designed to *`process data`* in *`large batches`*.
   - They process large numbers of individual inputs to create corresponding outputs.
   - Example of batch systems are:
     - Periodic billing systems, such as phone billing systems.
     - Salary payment systems.
 5. ***Entertainment systems*** -->
    - These are systems for personal use that are intended to entertain the user.
    - Most of these systems are games of one kind or another, which may run on special-purpose console hardware.
    - The quality of the user interaction offered is the most important distinguishing characteristic of entertainment systems.
6. ***Systems for modeling and simulation*** -->
  -  These are systems that are developed by scientists and engineers to model physical processes or situations, which include many separate, interacting objects.
  - These are often **computationally intensive** and require **high-performance** parallel systems for execution.
7. ***Data collection and analysis systems*** -->
   - Data collection systems are systems that collect data from their environment and send that data to other systems for processing.
   - The software may have to interact with **sensors** and often is installed in a hostile environment such as inside an engine or in a remote location.
   - "Big data" analysis may involve **cloud-based** systems carrying out statistical analysis and looking for relationships in the collected data.
8. ***System of systems*** -->
   - These are systems, used in enterprise and other large organizations, that are composed of a number of other software systems.
   - Some of these may be generic software products, such as an **ERP** system.
   - Other systems in the assembly may be specially written for that environment.\
 &nbsp;
  - Of course, the boundaries between these system types are `blurred`.
  - If you develop a game for a phone, you have to take into account the same constraints **(power, hardware interaction)** as the developers of the phone software.
  - Batch processing systems are often used in conjunction with web-based transaction systems.
     - For example, in a company, travel expense claims may be submitted through a web application but processed in a batch application for monthly payment.\
&nbsp;
> Each type of system requires specialized software engineering techniques because the software has **different characteristics**.
 - For example, an embedded control system in an automobile is `safety-critical` and is `burned` into `ROM (read only memory)` when `installed` in the vehicle.
 - It is therefore very expensive to change.
 - Such a system needs `extensive verification and validation` so that the chances of having to recall cars after sale to fix software problems are minimized.
 - User interaction is minimal (or perhaps nonexistent), so there is no need to use a development process that relies on **user interface prototyping**.\
&nbsp;
 - For an interactive web-based system or app, iterative development and delivery is the best approach, with the system being composed of `reusable components`.
 - However, such an approach may be impractical for system of systems, where detailed specifications of the `system interactions` have to be specified in advance so that each system can be separately developed.

#### Software Engineering Fundamentals
1. They should be developed using a `managed` and `understood` development process.
   - The organization developing the software should plan the development process and have a clear ideas of `what will be produced` and `when it will be completed`.
   - Of course, the specific process that you should use depends on the type of software that you are developing.
 2. **Dependability** and **performance** are important for all types of system.
    - Software should behave as expected, without failures, and should be available for use when required.
    - It should be **`safe`** in its operation and, as far as possible, should be **`secure`** against external attack.
    - The system should perform efficiently and should not waste resources.
3. Understanding and managing the software specification and requirements (what the software should do) are important.
   - You have to know what `different customers and users` of the system expect from it, and you have to `manage their expectations` so that a useful system can be delivered `within budget and to schedule`.
4. You should make effective use of **`existing resources`**.
   - This means that, where appropriate, you should reuse software that has been developed rather than write new software.

### 1.1.3 Internet Software Engineering
 - Around 2000, the web started to evolve, and more and more `functionality` was added to browsers.
 - This means that `web-based systems` could be developed where, instead of a `special purpose user interface`, these systems could be accessed using a web browser. 
 - Instead of writing software and deploying it to on users' PCs, the software was deployed on a **web server**.
 - This made it much cheaper to `change` and `upgrade` the software, as there was no need to install the software on every PC.
 - It also reduced costs, as user interface development is **`particularly expensive`**.\
&nbsp;
 - This has now become the standard approach to the delivery of web-based system products such as 
   - `Google Apps`, 
   - `Microsoft Office 365`, 
   - `Adobe Creative Suite`.
 - More and more software runs on `remote clouds` instead of `local servers` and is accessed over the internet.
  - **Computing Cloud:** a huge number of linked computer systems that is shared by many users.
  - Users do not buy software but pay according to how much the software is used or are given free access in return for watching adverts that are displayed on their screen.\
 &nbsp;
  - Before the web, 
      - Business applications were **monolithic** ---> single applications running on single computers or computer clusters.
     - Communication were local, within an organization.
 - Now,
    - Software is `highly distributed`, sometimes across the world.
    - Business applications are not written from scratch but involve extensive reuse of components and programs.\
&nbsp;
 - This change in software organization has had a major effect on software engineering for web-based systems:
   1. Software reuse has become the dominant approach for constructing web-based systems.
   2. It is now generally recognized that it is impractical to specify all the requirements for such systems in advance. Web-based systems are always developed and delivered **incrementally**.
   3. Software may be implemented using **service-oriented software engineering**, where the software components are stand-alone web services.
   4. Interface development technology such as **AJAX** and **HTML5** have emerged that support the creation of rich interfaces within a web browser.

## 1.2 Software Engineering Ethics
 - There are areas where standards of acceptable behavior are not bound by laws but by the more tenuous notion of professional responsibility.
1. ***Confidentiality*** -->
   - You should normally respect the confidentiality of your employers or clients regardless of whether or not a formal confidentiality agreement has been signed.
2. ***Competence*** -->
   - You should not misrepresent your level of competence. You should not knowingly accept work that is outside your competence.
3. ***Intellectual property right*** -->
   - You should be aware of local laws governing the use of intellectual property such as patents and copyrights. You should be careful to ensure that the intellectual property of employers and clients is protected.
4. ***Computer misuse*** -->
  - You should not use your technical skills to misuse other people's computers

## 1.3 Case Studies
1. **An embedded system**:
    - This is a system where the software controls some hardware device and is embedded in that device.
    - Issues in embedded systems typically include `physical size`, `responsiveness`, and `power management`.
    - *Example used*: software system to control an insulin pump for people who have diabetes.
2. **An information system**:
     - The primary purpose of this type of system is to `manage` and `provide access` to a `database of information`.
     - Issues in information systems involve `security`, `usability`, `privacy`, and `maintaining data integrity`.
     - *Example used*: medical records system.
  3. **A sensor-based data collection system**:
     - This is a system whose primary purposes are to collect data from a set of sensors and to process that data in some way.
     - The key requirements of such systems are `reliability`, even in hostile environmental conditions, and `maintainability`.
     - *Example used*: wilderness weather station.
 4. **A support environment**: 
    - This is an integrated collection of software tools that are used to support some kind of activity.
    - Programming environments, such as Eclipse.
    - *Example used*: digital learning environment that is used to support students' learning in schools.

### 1.3.1 An Insulin Pump Control System
 - An insulin pump is a **medical system** that stimulates the operation of the pancreas (an internal organ).
 - The software controlling this system is an embedded system that collects information from a sensor and controls a pump that delivers a controlled dose of insulin to a user.
#### Short Description on Disease and Treatment
 - Diabetes is a relatively common condition in which the human pancreas is unable to produce sufficient quantities of a hormone called `insulin`.
 - Insulin metabolizes sugar (glucose) in the blood.
 - The conventional treatment of diabetes involves regular injections of genetically engineered insulin.\
&nbsp;
 - Diabetics measure their blood sugar levels `periodically` using an external meter and then estimate the dose of insulin they should inject.
 - The problem is that the level of insulin required does not just depend on the blood glucose level but also on the `time` of the `last insulin` injection.
 - Irregular checking can lead to very low levels of blood glucose (if there is too much insulin) or very high levels of blood sugar (if there is too little insulin).

### Software
 - Advances in developing **miniaturized** sensors have meant that it is now possible to develop **automated** insulin delivery systems.
 - These systems monitor blood sugar levels and deliver an appropriate dose of insulin when required.
 - Insulin delivery systems like this one are now available and used by patients who find it difficult to control their insulin levels.
 - In future, it may be possible for diabetics to have such systems permanently attached to their bodies.
