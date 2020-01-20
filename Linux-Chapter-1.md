# Linux - What is the Shell?
> Almost all Linux distributions supply a shell program from the GNU project called **bash** (`bourne-again shell`), a reference to the fact that bash is an enhancement replacement for **sh**, the original Unix shell program.

## Making Your First Keystrokes
1. After launching the terminal emulator: a **shell prompt** appears whenever the shell is ready to accept input.
   - While it may vary in appearance depending on the distribution, it will typically include your (1) **`username@machinename`**, followed by the (2) **`current working directory`** and a (3) **`dollar sign`**.
   - If the last character of the prompt is a **`hash mark`** rather than a dollar sign, the terminal session has **superuser (administrative) privileges**.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/x-l7WSV3-3UDG4qYDtjtpsm4XpElwXtVfDYSwbs_qgzdN9KXkaf9vpyQNMMi8M9DCCOBJH5_eHUI)

2. Enter some gibberish at the prompt:\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/Jdm6D1R9FZCqySPsedwDU1spXIZ-AGsZ1VNbqbh3H9S6Jfex9ODl3eqqW9RUhBG33YlTGb1tknky)

3. Because this command makes no sense, the shell tell us to so and gives us another chance.\
&nbsp;

![enter image description here](https://lh3.googleusercontent.com/pmul9W0hUQZjGiNnXRquJmkyiFNsKmfZRdGS-Q_2iJaCaUxC07urK961fNGii1JtknnUuxzqEVTP)

## Command History
 - If we press up the up arrow, we will see that the previous command entered, *kaekfjaeifj*, reappears after the prompt.
 - Most Linux distributions remember the last `1,000 commands` by default.

### Try Some Commands
1. **date**: displays the current date and time.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/QU0CsrM6DUtnhts4JsHiBYgJRJopXFedOTMsy6f9l14ODijKkroflx4_6zmYKg99wyqRBOY_7A1Y)
2. **cal**: displays the calendar of the current month.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/AGb-EVKH_K7Tx6FxtCGcTAfSeq0WLZpJemhddzyqZqFJN6x4nuhnr5gXk46GzPeeQOlJnEb9QbeM)
3. **df**: to see the current amount of free space on our disk drives.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/pEyhVA_vt1L8B0SQYkLRH8sUqz2jn_MIRGUkalJ_PjFNpldf8hRGpn9sM32vJzC8o9nWO8a1eFLZ)

## Ending a Terminal Session
- We can end a terminal session by:
   1. Closing the terminal emulator window.
   2. By entering the exit command at the shell prompt.
   3. By pressing `CTRL+D`.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/0T90cO8KM5k-dM_n0OaXhE06TSrFdpSi4SF83m5NJeewu1Ws6vvggq0gCPCUqdtCCzoTNXCGPzs7)