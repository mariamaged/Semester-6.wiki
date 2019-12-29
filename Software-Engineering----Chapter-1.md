# Software Engineering - Chapter 1
> Software systems are abstract and intangible.
 - They are not constrained by the `properties of materials`, nor are they governed by `physical laws` or by `manufacturing processes`.
 - This simplifies software engineering, as there are no natural limits to the potential of software.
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
  - Examples of this type of product is include `apps for mobile devices`, `software for PCs such as databases, word processors, drawing packages and project management tools`.  
  - This kind of software also includes **"vertical"** applications designed for a specific market such as `library information systems`, `accounting systems`, or `systems for maintaining dental reocrds`. 

2. ***Customized (or bespoke) software*** 
 - These are the systems that are commissioned by and developed for a particular customer. 
 - A software contractor designs and implements the software especially for that customer.
 - Examples of this type of software include `control systems for electronic devices`, `systems written to support a particular business process`, and `air traffic control systems`.\
&nbsp;
 - The critical distinction between the types of software is that, in general products, the organization that develops the software controls the **software specification**.
 - This means that if *if they run into development problems*, they can rethink what is to be developed.
 - For custom products, the specification is developed and controlled by the organization that is buying the software.

### 1.1.1 Software Engineering
1. ***Engineering discipline*** -->
     - Engineers make things work.
     - The apply theories, methods and tools where they are appropriate.
     - However, they use them selectively and always try to discover solutions to problems even when there are no applicable theories theories and methods.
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