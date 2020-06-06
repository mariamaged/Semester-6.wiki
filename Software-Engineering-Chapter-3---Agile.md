# Software Engineering - Agile Software Development
> Business now operate in a global, rapidly changing environment.

> They have to respond to:
>  - New opportunities and markets.
>  - Changing economic conditions.
>  - The emergence of competing products and services.

> Software is part of almost all business operations, so `new` software has to be developed `quickly` to take advantage of new opportunities and to respond to competitive pressure.

> **Rapid** software **development** and **delivery** is therefore the most critical requirement for most business systems.

> In fact, business may be willing to trade off **software quality** and compromise on requirements if they can deploy essential new software quickly.

- Because these business operate in changing environment, it is practically impossible to derive a `complete set` of `stable software requirements`.
  - Requirements change because customers find it impossible to predict:
    -  How a system will affect working practices.
    - How it will interact with other systems.
    - What user operations should be automated.
   - It may only be after a system has been delivered and users gain experience with it that that the real requirements become clear.\
&nbsp;
 - **Plan-driven software development process** that completely `specify the requirements` and then `design`, `build`, and `test` a system are not geared to rapid software development.
    - As the `requirements change` or `requirements problems are discovered`, the system design or implementation has to be `reworked` and `retested`.
    - As a consequence, a conventional **waterfall** or **specification-based software development process** is usually a **`lengthy one`**, and the final software is delivered to the customer long after it was originally specified.
    - For some types of software, such as **safety-critical control systems**, where a **complete analysis** of the system is essential, this plan-driven approach is the right one.
    - However, in a fast-moving business environment, it can cause real problems. By the time the software is available for use, the original reason for its procurement may have changed so radically that the software is effectively useless.

#### Agile Methods Characteristics
1. The processes of specification, design and implementation are `interleaved`.
   - There is `no detailed system specification`, and `design documentation is minimized` or generated automatically by the programming environment to implement the system.
   - The **user requirements document** is an **outline definition** of the most **important characteristics** of the system.
2. The system is developed in a series of `increments`.
    - End-users and other system stakeholders are involved in specifying and evaluating each increment.
    - They may propose changes to the software and new requirements that should be implemented in a later version of the system.
3. Extensive tool support is used to support the development process.
    - Tools that may be used include:
       - Automated testing tools.
       - Tools to support configuration management.
       - System integration and tools to automate user interface production.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/7EXWgnWq6Sz9etrFs_FCzNfzXBKc1LWsxPpaN7MmwvNbjWz9GCAeynq8iKtguY12Cm4pjciwNHEb)
> Agile methods are incremental development methods in which the increments are small, and typically, new releases of the system are created and made available to customers every `two or three weeks`.

- They involve customers in the development process to get `rapid feedback` on changing requirements.
- They minimize documentation by using `informal communications` rather than `formal meetings` with `written documents`.\
&nbsp;
- Agile approaches to software development consider **design** and **implementation** to be the central activities in the software process.
- They incorporate other activities, such as `requirements elicitation` and `testing`, into design and implementation.
- By contrast, a plan-driven approach to software engineering `identifies separate stages` in the software process with outputs associated with each stage.
- Agile developers may decide that an iteration should not produce new code but rather should produce `system models` and `documentation`.

## 3.2 Agile Development Techniques
- The agile manifesto values and principles:
    1. **<u>Incremental development</u>** is supported through `small`,`frequent` `releases` of the system. 
        - Requirements are based on **`simple customer stories or scenarios`** that are used as a basis for deciding what functionality should be included in a system increment.
   2. **<u>Customer involvement</u>** is supported through the `continuous engagement` of the `customer` in the `development team`.
        - The customer representative takes part in the development and is responsible for **`defining acceptance tests`** for the system.
   3. **<u>People</u>**, not process, are supported through (1) **`pair programming`**, (2) **`collective ownership`** of the system code, and (3) **`sustainable development process`** that does not involve excessively long working hours.
   4. **<u>Change<u>** is embraced through regular system releases to customers, test-first development, refactoring to avoid code degeneration, and continuous integration of new functionality.
   5. **<u>Maintaining simplicity</u>** is supported by constant refactoring that improves code quality and by using simple designs that do not unnecessarily anticipate future changes to the system.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/gITduszk-mK1k-9lQO4fdV0qgwWwO0Q4Fxe5P1PRlcrx_OV2x6JBKztBdiFGYuSnfp0zbbGS9GLG)

### 3.2.1 User Stories
- They integrate requirements elicitation with development.
  - As far as possible, the system customer works closely with the development team and discusses user stories with other team members.
  - Together, they develop a **"story card"** that briefly describes a story that encapsulates the user needs.
  - The development team then aims to implement that scenario in a future release if the software.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/XxsTKZhuq4wVonvZ8x-8YDTDZgTuSQHaOldsqzwTkgGQvMRtmJTbYH9JRqTdrjCuCoR0KuIkT8mq)

- User stories may be used in planning system iterations.
   - Once the story cards have been developed, 
      - The development team breaks these down into tasks.
      - And estimates the ***efforts*** and ***resources*** required for implementing each task.
   - This usually involves discussions with the customer to refine the requirements.
      - The customer then ***prioritizes*** the stories for implementation, choosing these stories that can be used immediately to deliver ***useful business support***.
      - The intention is to identify useful functionality that can be implemented in about two weeks, when the next release of the system is made available to the customer.
      - Of course, as requirements change, the ***unimplemented stories*** change or may be discarded.

### 3.2.2 Refactoring
> A fundamental precept of traditional software engineering is that `you should design for change`.
> > That is, you should anticipate future changes to the software and design it so that these changes can be easily implemented.

- A fundamental problem of incremental development is that **`local changes`** tend to degrade the software structure.
   - Consequently, further changes to the software become harder and harder to implement.
   - Essentially, the development proceeds by finding **workarounds** to problems, with the result that:
      - **`Code is often duplicated`**.
      - **`Parts of the software are reused in inappropriate ways`**.
- **Refactoring** improves the system structure and readability and so avoids the structural deterioration that naturally occurs when software is changed.\
&nbsp;
- Examples of refactoring include:
  - The reorganization of a class hierarchy to remove duplicate code.
  - The tidying up and renaming of attributes and methods.
  - The replacement of similar code sections, with calls to methods defined in a program library.
> Programming development environments usually include tools for refactoring.
> > These simplify the process of finding dependencies between code sections and making global code modifications.

### 3.2.3 Test-first Development
- Extreme programming developed a new approach to program testing to address the difficulties of testing without a specification.
  - Testing is **`automated`** and is **`central`** to the development process, and development cannot proceed until all tests have been successfully executed.
  - The key features of testing in XP are:
     - Test-first development.
     - Incremental test development from scenarios.
     - User involvement in the test development and validation.
     - The use of automated testing frameworks.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/O-FMJvq0WtVdh8YvKzdJSJLexSvVgzQd_YbRnSRqmIHSARcmql9TbSxv9Ww7bnuFpHJaQ1PRqpmC)
- Test-first development requires there to be a clear relationship between system requirements and the code implementing the corresponding requirements.
   - In XP, this relationship is clear because the story cards representing the requirements are broken down into tasks and the tasks are the **principal unit of implementation**.
- In test-first development, the task implementers have to thoroughly understand the specification so that they can write tests for the system.
   - This means that ***ambiguities*** and ***omissions*** in the specification have to be clarified before implementation begins.
- **<u>Acceptance testing</u>** is the process whereby the system is tested using customer data to check that it meets the customer's real needs.
- **<u>Test Automation:</u>** is essential for test-first development.
    - Tests are written as ***executable components*** before the task is implemented.
    - These testing components should:
       -  Be `stand-alone`.
       - Simulate the submission of input to be tested.
       - Check that the result meets the output specification.
    - **An automated test framework** is a system that makes it easy to write executable tests and submit a set of tests for execution. (i.e., JUNit).\
&nbsp;
- There are problems in ensuring that ***test coverage*** is complete:
   1. Programmers prefer programming to testing, and sometimes they take shortcuts when writing tests. 
      - For example, they may write incomplete tests that do not check for all possible exceptions that may occur.
   2. Some tests can be very difficult to write incrementally.  
      - For example, in a complex user interface, it is often difficult to write unit tests for the code that implemented the "display logic" and workflow between screens.

### 3.2.4 Pair Programming
- Pair programming has a number of advantages:
   1. It supports the idea of ***collective ownership*** and responsibility for the system.
      - This reflects Weinberg's idea of egoless programming where the system is owned by the team as a whole and individuals are not held responsible for problems with the code.
      - Instead, the team has ***collective responsibility*** for resolving these problems.
    2. It acts as an <u>informal review process</u> because each line of code is looked by at least two people.
        - ***Code inspections and reviews*** are effective in discovering a high percentage of software errors.
        - However, they are time-consuming to organize and and, typically, introduce delays into the development process.
        - Pair programming is a less formal process that probably doesn't find as many errors as code inspections.
        - However, it is cheaper and easier to organize than formal program inspections.
   2. It encourages <u>refactoring</u> to improve the software structure.  
***

    Impact on Students
- Pairs discuss the software before development and so probably have fewer false starts and less rework.
- Furthermore, the number of errors avoided by the informal inspection is such that less time is spent repairing bugs discovered during the testing process.
***

    Impact on Experts
- They found that there was a significant loss of productivity compared with two programmers working alone.
- There we some quality benefits, but these did not fully compensate for the pair-programming overhead.

## 3.3 Agile Project Management
- Like every other professional software development process, agile development has to be managed so that the best use is made of the time and resources available to the team.
> To address this issue, the Scrum agile method was developed to provide a framework for organizing agile projects and, to some extent at least, provide `external visibility` of what is going on.

- Scrum is an agile method insofar as it follows the principles from the agile manifesto.
- It focuses on providing a ***framework*** for ***agile project organization***, and it `does not mandate` the use of specific development practices such as pair-programming and test-first development.
    - This means that it can be more easily integrated with existing practice in a company. \
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/GlK0LXcwp60KK7FoBVGvkc8hejStaHH47nzGERSbnc5Mb6JIpj1XLFDSnxajeVxdr1zzky2qgChb)
#### Product Backlog
- The starting point for the Scrum sprint cycle is the product backlog.
   - The list of items such as `product features`, `requirements`, and `engineering improvement` that have to be worked on by the Scrum team.
   - The initial version of the product backlog may be derived a `requirements document`, `a list of user stories`, or `other description` of the software to be developed.
- While the majority of entries in the product backlog are concerned with the implementation of system features, other activities may be also included. 
    - Sometimes, when planning an iteration, <u>questions</u> that cannot be answered easily come to light and additional work is required to explore possible solutions.
    - The team may carry out some **prototyping or trial development** to understand the problem and solution.
- There may also be backlog items to design the <u>system architecture</u> or to develop <u>system documentation</u>. \
&nbsp;
- The product backlog may be specified at **`varying levels of detail`**, and it is the responsibility of the **`Product Owner`** to ensure that the level of detail is appropriate for the work to be done.
- For example, a backlog item could be a:
   - Complete user story.
   - Instruction such as "Refactor user interface code".\
 &nbsp;
 - Each **sprint cycle** lasts a fixed length of time, which is usually between 2 and 4 weeks.
    - Sprints are <u>`never extended`</u> to take account of unfinished work.
    - Items are returned to the product backlog if these cannot be completed within the allocated time for the sprint.\
&nbsp;
- During the sprint, the team holds **short daily meetings (Scrums)** to review progress and, where necessary, to re-prioritize work.
    - All team members:
       - Share information.
       - Describe their progress since the last meeting.
       - Bring up problems that have arisen.
       - State what is planned for the following day.
   - Thus, everyone on the team knows what is going on, and if problems arise, can re-plan short term work to cope with them.
      - Everyone participates in this short-term planning; there is no top-down direction from the **ScrumMaster**.

> The daily interactions among Scrum teams may be coordinated using a **`Scrum board`**.
> > This is an office whiteboard that includes information and post-it notes about the `sprint backlog`, `work done`, `unavailability of staff`, and so on.
> - This is a **shared resource** for the whole team, and anyone can change or move items on the board.
> - It means that any team member can, at a glance, see what others are doing and what work remains to be done.
- At the end of each sprint, there is a **review meeting** which involves the whole team.
   1. The team reviews the way they have worked and reflects on how things could have been done better.
   2. It provides **input on the product and the product state** for the product backlog review that precedes the next sprint.\
&nbsp;
- ScrumMasters may:
  - Report on progress to senior management.
  - Are involved in longer-term planning and project budgeting.
  - Be involved in project administration (agreeing on  holidays for staff, liaising with HR).
  - Hardware and software purchases.\
&nbsp;
- In various Scrum success stories, the things that user like about the Scrum method are:
   1. The product is broken down into a set of manageable and understandable chunks that stakeholders can relate to.
   2. Unstable requirements do not hold up progress.
   3. The whole team has visibility of everything, and consequently team communication and morale are improved.
   4. Customers see on-time delivery of increments and gain feedback on how the product works. They are not faced with last-minute surprises when a team announces that software will not be delivered as expected.
   5. Trust between customers and developers is established, and a positive culture is created in which everyone expects the project to succeed.
***

    Summary 
![enter image description here](https://lh3.googleusercontent.com/FlQK4peIDH9NGDC_Gly61yjdZgz3yn0csZJ2Yua3I1xydl8SCmF4fEqoooKGLmQTNQQFyrUDFRca)
