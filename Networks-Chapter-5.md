# Networks - Data Link Layer
## 5.1 Introduction to the Link Layer
 - **Node:** a device that runs a link-layer protocol.
   - Host.
   - Switch.
   - Router.
   - Access Point.
 - **Link:** communication channels that connect adjacent nodes along the communication path.
    - In order for a datagram to be transferred from source host to destination host, it must be moved over each of the *individual links* in the `end-to-end path`.
    - Over a given link, a transmitting node encapsulates the datagram in a **link-layer frame** and transmits the frame into the link.
***   
    Analogy
 - Consider a travel agent who is planning a trip for a tourist traveling from `Princeton, New Jersey` to `Lausanne, Switzerland`.
 - The travel agent decides that is most convenient for the tourist to take:
    1. A **`limousine`** from `Princeton` to `JFK airport`.
    2. A **`plane`** from JFK airport to `Geneva's airport`.
    3. A **`train`** from `Geneva's airport` to `Lausanne's train station`.
- Each of the three segments of the trip is "direct" between two "adjacent" locations.
1. The **tourist** is a **datagram**.
2. Each **transportation segment** is a **link**.
3. The **transportation mode** is a **link-layer protocol**.
4. The **travel agent** is the **a routing protocol**.

### 5.1.1 The Services Provided by the Link Layer
 - *Framing*. 
   - Almost all link-layer protocols encapsulate each network-layer datagram within a link-layer frame before transmission over the link.
   - The structure of the frame is specified by the link-layer protocol.
 - *Link access*.
    - A `medium access control (MAC)` protocol specifies the `rules` by which a frame is transmitted into the link.
    - For `point-to-point links` that have a single sender at one end of the link and a single receiver at the other end, the MAC protocol is simple- the sender can send a frame whenever the link is `idle`.
    - The more interesting case is when multiple nodes share a `single broadcast link`-the so-called **multiple access problem**.
 - *Reliable deliver*.
    - When a link-layer protocol provides reliable delivery service, it guarantees to move each network-layer datagram `across the link without error`.
    - Similar to transport layer reliable delivery service, a link-layer reliable delivery can be achieved with **`acknowledgments`** and **`retransmits`**.
    - A link-layer reliable delivery service is often used for links that are prone to **`high error rate`**, such as **`wireless links`**, with the goal of correcting an error **`locally`**-on the link where the error occurs-rather than forcing an end-to-end retransmission.
  - *Error detection service*.
     - The link-layer hardware in a receiving node can incorrectly decide that a bit in a frame is `zero` when it was transmitted as a `one`