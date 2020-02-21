# Design Patterns - Command Pattern
## Intent
- Encapsulate a `request` as an `object`, thereby letting you:
    - `Parameterize` clients with different requests.
    - Queue or log requests.
    - Support undoable operations.
## Also Know As
Action, Transaction

##         Motivation
- Sometimes it is necessary to issue `requests to objects` without knowing anything about the:
   - Operation being requested.
   - Or the receiver of the request.
-  For example, user interface toolkits include objects like **`buttons`** and **`menus`** that carry out a request in response to **`user input`**.
- But the toolkit can't implement the request explicitly in the button or menu, because only applications that use the toolkit `know what should be done on which object`.
   - As toolkit designers we have no way of knowing the receiver of the request or the operations that will carry it out.\
&nbsp;
- The Command pattern lets toolkit objects make requests of unspecified application objects by turning the request itself into an object.
    - **`The object can be stored and moved around like other objects`**.
> They key to this pattern is an **abstract Command class**, which declares an **interface** for executing operations.
- In the simplest form, this interface includes an **abstract Execute operation**.
- **Concrete Command subclasses** specify a receiver-action pair by storing the `receiver` as an **instance variable** and by implementing Execute to invoke the request.
- The receiver has the `knowledge required` to `carry out the request`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/PNsTBWBzBSEPL1GNPJpgFDd-QXEmid42oQM-JuesZFxIaJ2qdkKrL1p0LwB-joUNeAWuLKLWZQ2H)\
&nbsp;
 - Menus can be implemented easily with Command objects. 
 - Each `choice` in a `Menu` is an `instance` of a `MenuItem Class`.
 - An `Application class` creates these menus and their menu items along with the rest of the user interface.
 - The `Application class` also keeps track of `Document objects` that a user has opened.\
&nbsp;
 - The application configures each MenuItem with an instance of a **concrete Command class**.
 - When the user selects a MenuItem, the MenuItem calls Execute on its command, and Execute carries out the operation.
 - MenuItems **`do not know`** which subclass of Command they use.
 - Command subclasses `store` the `receiver` of the request and invoke one or more operations on the receiver.\
 &nbsp;
 #### PasteCommand Example
 - PasteCommand supports pasting text from the `clipboard` --> `Document`.
 - PasteCommand' `receiver` is the Document object it is supplied upon instantiation.
 - The Execute operation invokes Paste on the receiving Document.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/bJr-cEmSai3yknUQkwfJdYU8_xEYIAc18Lw8iDOIPdGjWC96kx2lArbT3migatr0jXCLv8RRpO0A)

#### OpenCommand Example
1. Prompts the user for a document name,
2. Creates a corresponding Document object.
3. Adds the document to the receiving application.
4. Opens the document.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/yLIcKSeVaO21shLp73BywtuRX0VSfT5nyeFlqDzoH_m3oiSqWRcMnoxdG_IDKsDFzlw-2lgK6i5-)