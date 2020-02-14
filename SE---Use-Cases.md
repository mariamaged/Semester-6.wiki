# SE - Use Case Model (Chapter 6)
## 6.2 Use Cases and Adding Value
- **Actor:** something with behavior.
   - Person (identified by role).
   - Computer system.
   - Organization (e.g., cashier).
 - **Scenario/use case instance:** a specific sequence of actions and interactions between actors and the system being discussed.
 - **Use case:** a collection of related success and failure scenarios that describe **`actors`** using a **`system`** to support a **`goal`**.
#### Casual Format Use Case Example

    Handle Retuerns
 - <u> Main Success Scenario:</u> A customer arrives at a checkout with items to return. The cashier uses the POS system to record each returned item ....
 - <u>Alternate Scenarios:</u>
    - If the credit authorization is rejected, inform the customer and ask for an alternate payment method.
    - If the item identifier is not found in the system, notify the Cashier and suggest manual entry of the identifier code (perhaps it is corrupted).
    - If the system detects failure to communicate with the external tax calculator system, ...

## 6.4 Use Cases and Functional Requirements
- Use cases are requirements.
- Some think of requirements only as "the system shall do..." function or feature lists.
- Not so, and a key idea of use cases is to (usually) reduce the importance or use of `detailed older-style feature lists` and rather, write use cases for the **functional requirements**.

## 6.5 Use Case Types and Formats

    Black Box Use Cases and System Responsibilities
 - During requirements analysis avoid making "how" decisions, and specify the external behavior for the system, as a black box.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/0nU4x4AIyNFe1IGPWYLpLOSUaGK12UeUEsSnktDvagP0-Ia5J5o1oSsie50lbBDcFZy3NKA3_dg5)
#### *Formality Types*
- **Brief** - terse one-paragraph summary, usually of the **`main success scenario`**. 
   - The prior *Process Sale* example was brief.
- **Casual**-informal paragraph format. Multiple paragraphs that cover various scenarios. 
    - The prior *Handle Returns* example was casual.
 - **Fully dressed**- the most elaborate. All steps and variations are written in detail, and there are **`supporting sections`**, such as `preconditions` and `success guarantees`.
## 6.6 Fully Dressed Example: Process Sale
#### Use Case UC1: Process Sale
- **Primary actor:** Cashier.
- **Stakeholders and Interests:** 
   - <u>Cashier:</u> Wants accurate, fast entry, and no payment errors, as cash drawer short ages are deducted from his/her salary.
   - <u>Salesperson:</u> Wants sales commissions updated.
   - <u>Customer:</u> Wants purchase and fast service with minimal effort. Wants proof of purchase to support returns.
   - <u>Company:</u> Wants to accurately record transactions and satisfy customer interests.\
   Wants to ensure that Payment Authorization Service payment receivables are recorded. Wants some fault tolerance to allow sales capture even if server components are unavailable. Wants automatic and fast update of accounting and inventory.
  - <u>Payment Authorization Service:</u> Wants to receive digital authorization requests in the correct format and protocol. Wants to accurately account for their payables to the store.
 - **Preconditions:** Cashier is identified and authenticated.
 - **Success Guarantees (Postconditions):** 
    - Sale is saved. 
    - Tax is correctly calculated. 
    - Accounting and inventory are updated.
    - Commissions are recorded.
    - Receipt is generated.
    - Payment authorization approvals are recorded.