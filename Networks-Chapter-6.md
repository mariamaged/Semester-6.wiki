# Networks - Wireless and Mobile Network
### 6.3.1 The 802.11 Architecure
> The fundamental block of the 802.11 architecture is the **basic service set (BSS)**.
 - A BSS contains:
    - One or more wireless stations.
    - Access Point/ Base Station.
  - In a typical home network, there is one AP and one router (`typically integrated together as a unit`).\
&nbsp;
 - As with Ethernet devices, each 802.11 wireless station has a 6-byte MAC address that is stored in the firmware of the station's adapter.
 - Each AP also has a **MAC address** `for its wireless interface`.
### 6.3.2 The 802.11 MAC protocol
- Once a **`wireless station`** is **`associated`** with an **`AP`**, it can start sending and receiving data frames to and from the **`access point`**.
- But because multiple stations may want to transmit data frames at the same time over the same channel, a **multiple access protocol** is needed to control the transmissions.
> **Station:** either a wireless station or an AP.

> Because of the huge success of Ethernet and its random  access protocol, the designer of 802.11 chose a random access protocol for 802.11 wireless LANs.

    CSMA/CD for Ethernet vs CSMA/CA for 802.11
 - Instead of using collision detection, 802.11 uses `collision-avoidance techniques`.
 - Because of the **`relatively high bit error rates`** of **`wireless channels`**, 802.11 (unlike Ethernet) uses a Link-Layer `acknowledgement/ retransmission (ARQ) scheme`.
 - There are two important reasons why the 802.11 MAC protocol ***does*** not implement collision detection:
    1. The ability to detect collision requires the ability to send  (the station's own signal) and receive (to determine whether another station is also transmitting) at the same time. 
       - Because the `strength` of the **received signal** is typically very `small` compared to the `strength` of the **transmitted signal** at the 802.11 adapter, it is costly to build `hardware` that can detect a collision.
    2. More importantly, even if the adapter could transmit and listen at the same time (and presumably abort transmission when it senses a busy channel), the adapter would still not be able to detect `all collisions`, due to `hidden terminal problem and fading`.
 - Because 802.11 wireless LANs do not use collision detection, once a station begins to transmit a frame, *`it transmits the frame in its entirety`*.

#### Link-Layer Acknowledgment Scheme
> When a station in a wireless LAN sends a frame, the frame `may not reach the destination intact`.

 - When the destination station receives a frame that **`passes the CRC`**, it waits for a **`short period of time`** known as the **Short Inter-frame Spacing (SIFS)** and then sends back an **acknowledgment frame**.
 - If the transmitting station does not receive an acknowledgement within a given amount of time, it assumes that an error has occurred and retransmits the frame, using the CSMA/CA protocol to access the channel.
 - If an acknowledgement is not received after `some fixed number of retransmissions`, the transmitting station gives up and discards the frame.

#### CSMA/CA Protocol
1. If `initially` the station senses the channel `idle`, it transmits its frame after a `short period of time` known as the **Distributed Inter-frame Spacing (DIFS)**.
2. Otherwise, the station chooses a **random backoff value** using **binary exponential backoff** and counts down this value when the channel is sensed idle. While the channel is sensed busy, the counter value remain zero.
3. When the counter reaches zero, the station transmits the entire frame and then waits for an acknowledgement.
4. If an acknowledgement is received, the transmitting station knows that its frame has been correctly received at the destination station.
    -  If the station has another frame to send, it begins the CSMA/CA protocol at step 2. 
    - If the acknowledgement is not received, the transmitting station reenters the backoff phase in step 2, with the random value chosen from a `larger interval`.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/P4bjfDjd0qocN2RTS2kC8Ak-VOEegVclwhCAeUvjkknnfGSF736_7di2vfZDh80ppbiwo9TTkDR9)
***

    Scenario to show the difference between the CSMA/CD and CSMA/CA approach
>- Let's consider a scenario in which two stations each have a data frame to transmit, but neither station transmits immediately because `each senses that a third station is already transmitting`.
- With Ethernet CSMA/CD, the two stations would each transmit as sson as they detect that the third station has finished transmitting.
  - This would cause a **collision**.
  - It isn't serious issue in CSMA/CD, since both stations would abort their transmissions and thus avoid the useless transmissions of the remainder of their frames.
  - In 802.11, however, the situation is quite different.
  - Because 802.11 does not detect a collision and abort transmission, a frame suffering a collision will be transmitted in its entirety.
  - In 802.11, if the two stations sense the channel busy, they both immediately enter random backoff, hopefully choosing different backoff values.
  - If these values are `indeed different`, once the channel becomes idle, one of the two stations will begin transmitting before the other, and (if the two stations are not hidden from each other) the (1) `"losing station"` wil hear the `"winning station"`'s signal, (2) freeze its counter, (3) `and refrain from transmitting until the winning station has completed its transmission.`

#### Dealing with Hidden Terminals (RTS and CTS)
![enter image description here](https://lh3.googleusercontent.com/jt5u_jwpaO0p-oew9W1C3Z6aXMbzJp9rtGB12016I61qLLMA6dzXP7TajxDjYxtmUTiZqrzELkgt)
- Both wireless stations are within range of the the AP (whose coverage is shown as a shaded circle).
- Both have associated with the AP.
- However, due to **`fading`**, the signal ranges of wireless stations are limited to the interiors of the shaded circles.
   - Thus, each of the wireless stations is hidden from the other, although neither is hidden from the AP.\
&nbsp;
> Suppose that Station H1 is transmitting a frame and halfway through H1's transmission, Station H2 wants to send a frame to the AP.

 - H2, not hearing the transmission from H1, will first wait a DIFS interval and then transmit the frame, resulting in a **collision**.
 - The channel will therefore be wasted during the entire period of H1's transmission as well as during H2's transmission.\
 &nbsp;
  - In order to avoid this problem, the IEEE 802.11 protocol allows a **`station`** to use a short **Request to Send (RTS)** control frame and a short **Clear to Send (CTS)** control frame to *reserve* access to the channel.\
 &nbsp;
1. When a sender wants to send a DATA frame, it can first send an `RTS frame`  --> to the `AP`.
   - Indicating the `total time required` to transmit the (1) `DATA frame` and (2) `ACK frame`.
2. When the AP receives the RTS frame, it responds by `broadcasting` a `CTS frame`.
3. This CTS frame serves two purposes:  
   - It gives the sender explicit permission to send.
   - It instructs the other stations not send for the reserved duration.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/D_sb52j2zBLHSv93d8PW_FqBHGrctwzn8iaG8CfndqoWTnDHuVGF_sRuMHM1uVWUBYh8j8HaONsM)