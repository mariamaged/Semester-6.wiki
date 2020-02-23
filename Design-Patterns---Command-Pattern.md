# Design Patterns - Command Pattern
## Intent
- Encapsulate a `request` as an `object`, thereby letting you:
    - `Parameterize` clients with different requests.
    - Queue or log requests.
    - Support undoable operations.
    
## Also Know As
Action, Transaction

## Motivation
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
![enter image description here](https://lh3.googleusercontent.com/yLIcKSeVaO21shLp73BywtuRX0VSfT5nyeFlqDzoH_m3oiSqWRcMnoxdG_IDKsDFzlw-2lgK6i5-)\
&nbsp;
 - Sometimes a MenuItem needs to execute a ***sequence*** of commands.
    - For example, a MenuItem for `centering a page at normal size` could be constructed from a:
      - **`CenterDocumentCommand`** object.
      - **`NormalSizeCommand`** object.
 - Because it is common to string commands together in this way, we can define a **`MacroCommand`** to allow a MenuItem to execute an `open-ended number` of commands.
 - MacroCommand is a `concrete Command subclass` that simply executes a sequence of Commands.
 - MacroCommand has `no explicit receiver`, because the commands it sequences define their own receiver.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/u0cfU6L9RmSSX6CUvLx1asPVsddDUBtZEg6eVKSuLz9e1N5-0XzhIdPIMUZNsYf4a8uvjuHNPaWF)

## Applicability
- Use the Command pattern when you want to:
   - Parameterize objects by an action to perform, as MenuItem objects did above.
     - You can express such parameterization in a `procedural language` with a **callback** function, that is, a function that's registered somewhere to be called at a `later point`.
     - Commands are an object-oriented replacement for callbacks.
   - Specify, queue, and execute requests at different times.
     - A Command object can have a `lifetime independent` of the `original request`.
     -  If the receiver of a request can be represented in an `address space-independent way`, then you can transfer a command object for the request to a different process and fulfill the request there.
  - Support undo.
     - The Command's Execute operation can **store state for reversing its effect** in the command itself.
     - The Command interface must have an added `Unexecute operation` that `reverses the effects` of a previous call to Execute.
    - Execute commands are stored in a **history list**.
    - Unlimited-level undo and redo is achieved by traversing the list backwards and forwards calling Execute and UnExecute, respectively.
   - Support logging changes so that they can be reapplied in case of a `system crash`. 
       - By augmenting the Command interface with `load and store operations`, you can keep a `persistent log of changes`. 
       - Recovering from a crash involves reloading logged commands from disk and reexecuting them with the Execute operation.
  - Structure a system around **`high-level`** operations built on **`primitives`** operations. 
    - Such a structure is common in **information systems** that support **transactions**.
    - A transaction encapsulates a `set of changes to data`.
    - The Command pattern offers a way to model transactions.
    - Commands have a common interface, letting you invoke all transactions the same way.
    - The pattern also makes it easy to extend the system with `new transactions`.

## Structure
![enter image description here](https://lh3.googleusercontent.com/U8FeB3LTFqHEM2tWhdy3AbinKw4UcvA7LTRlDN69LV7NeQLALUkwkZY2wP70ZvtMmrN_dz6HUSUw)

## Participants
- **Command** 
  - Declares an interface for executing an operation.
 - **ConcreteCommand (PasteCommand, OpenCommand)**
    - Defines a binding between a receiver object and an action.
    - implements Execute by invoking the corresponding operation(s) on Receiver.
 - **Client (Application)**
    - Creates a ConcreteCommand object and sets its receiver.
 - **Invoker (MenuItem)**
   - Asks the command to carry out the request.
 - **Receiver (Document, Application)**
    - Knows how to perform the operations associated with carrying out a request.
    - Any class may serve as a receiver.
