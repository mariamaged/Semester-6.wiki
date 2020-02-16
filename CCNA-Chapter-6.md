# CCNA - Using the Command Line
> CISCO refers to a switch's physical connectors as either ***interfaces*** or ***ports*** with an `interface type` and `interface number`.

![enter image description here](https://lh3.googleusercontent.com/jILuDlUrylXUevkuvge06uQ_FUDmNjhkhjEsg-5yjp8ziC8tMi8kgdWfVdJZAloBZCehf_91Lgjt)
 - The interface type, as used in commands on the switch, is either:
    - **Ethernet/ 10 Mbps**.
    - **Fast Ethernet/ 100 Mbps**.
    - **Gigabit Ethernet/ 1000 Mbps**.
    - **So on for faster speeds**.
  - For Ethernet interfaces that support running at multiple speeds, the permanent name for the interface refers to the `fastest supported speed`.
  - For example, a 10/100/1000 interface (that is, an interface that runs at 10 Mbps, 100 Mbps, or 1000 Mbps) would be called `Gigbit Ethernet` no matter what speed is currently in use.\
&nbsp;
 - To uniquely number each interface, some Catalyst switches use a `two-digit interface number x/y`, while others have a `three-digit interface number x/y/z`.

### Accessing the Cisco IOS CLI
> Like any other piece of computer hardware, Cisco switches need some kind of `operating system software`.

> Cisco calls this OS the **Internetwork Operating System (IOS)**.
 - Cisco IOS software for Catalyst switches `implements and controls logic and functions` performed by a Cisco switch.\
 &nbsp;
 - Besides controlling the switch's performance and behavior, Cisco IOS also defines an `interface` for humans called the `CLI (Command Line Interface)`.
 - The Cisco IOS CLI allows the user to use a `terminal emulation program`, which accepts text entered by a user.
 - When the user presses Enter, the terminal emulator sends that text to the switch.
 - The switch processes the text as if it is a command, does what the command says, and sends text back to the terminal emulator.\
&nbsp; 
 - The switch CLI can be accessed through three popular methods:
    - **The console**.
    - **Telnet**.
    - **Secure Shell (SSH)**.
  - Two of these methods **`(Telnet and SSH)`** use the **`IP network`** in which the switch **`resides`** to reach the switch.
  - The **`console`** is a **`physical port`** built specifically to allow access to the CLI.
  - Console access requires both a **`physical connection`** between a PC (or other user device) and the switch's console port, as well as some **`software`** on the PC.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/3eSa2368sp7k91VMihhThgTF90U3wHd1BhJcSE5YPiphqr1YZmpAOeaRCZpWjS6THaNNG7Cbr38V)

#### Cabling the Console Connection
- The physical console connection uses three main components:
   - The physical console port on the switch.
   - A cable that works with the console.
   - Serial ports.
 - After the PC is physically connected to the console port, a **terminal emulator software package** must be `installed` and `configured` on the PC.
 - The emulator must be configured to use the PC's serial port to match the settings on the `switch's console port settings`.
 - The default console port settings on a switch are as follows:
    - 9600 bits/second.
    - No hardware flow control.
    - 8-bit ASCII.
    - No parity bits.
    - 1 stop bit.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/jZhWx7lnlLVzNBmGLkFW2owRgaCBLb7rwEZBuNQxxfkW3su1bDZHWIIxJJvPsrLuNif77G2jPeMP)

#### Accessing the CLI with Telnet/SSH
 - Telnet is a **TCP-based application** that uses a well-know port number `23`.
 - ***Telnet client:*** the device that sits in front of the user, accepts keyboard input and sends those commands to the ***Telnet server***.
 - The Telnet server accepts the text, interprets the text as a command, and replies back.\
&nbsp;
 - SSH encrypts the contents of all messages.
 - SSH is a **TCP-based application** that uses a well-known port number `22`.

## User and Enable (Privileged) Modes
- **`User EXEC mode/user mode`** allows the user to look around but not break anything.
- **`Privileged EXEC mode/privileged mode/enable mode`** refers to the fact that powerful (or privileged) commands can be executed there.
   - For example, you can use the **reload** command, which tells the switch to `reinitialize` or `reboot` Cisco IOS, only from the enable mode.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/RPw0gMwtji0EhrqANgFfmXUVDxqZaaFVb-QRzmOOyAIJLxMoV-YNpCGvc9-QdxGk6P7yleLhnfWA)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/vpwTXSLlinVyJGsyOO2I2sUgyhD3k1a_mq5hZQEykkoyXsXw5gsmuKXXq36GXkcfEeyVWIyJoLjy)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/eTqDaSiosOU4yH5g26ZWQfHJaxMv8ZF6zjGdQQaykXgjXns-q39Lg_h2Jbb9NXccYczoEsZgi-QM)\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/At0ZQHPbPNEPIqgUryPGt88LZq6Wk-TSIo9bjZq0volt_i42_4GtA8pZ9W_hpcEJLtraIET_Pf3j)

### Passsword Security for CLI Access from the Console
- By default, the console requires no password at all.
- And no password to reach enable mode for users that happened to connect from the console.\
&nbsp;
 - The output of the `EXEC command` **show running-config** is shown below.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/CeQmnzoLCtjzKGFY2xDrDP4MlBLLh0dwrCld4pMRwNWLyhBaVfMF2ST7AlwO-xYcQartJ-CJ3x9x)\
&nbsp;
1. **hostname Certskills1** sets the hostname to Certskills1.
   - That's why the command prompt begins with the hostname of the switch.
> Note that the lines with a `!` in them are `comment lines`.
2. **enable secret love** configuration command defines the password that all users must use to reach enable mode.
3. **line console 0**.
   - The first line is the command that identifies the console, basically meaning "these next commands apply to the console only". 
   - The **login** command tells IOS to perform `simple password checking` (at the console). Remember, by default, the switch does not ask for a password for `console users`.
   - **password faith** command defines the password the console user must type when prompted.