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
    - Similar to transport layer reliable delivery service, a link-layer reliable delivery service can be achieved with **`acknowledgments`** and **`retransmits`**.
    - A link-layer reliable delivery service is often used for links that are prone to **`high error rate`**, such as **`wireless links`**, with the goal of correcting an error **`locally`**-on the link where the error occurs-rather than forcing an **`end-to-end retransmission`**.
  - *Error detection service*.
     - The link-layer hardware in a receiving node can incorrectly decide that a bit in a frame is `zero` when it was transmitted as a `one`.
     - Such bit errors are introduced by by `signal attentuation` and `electromagnetic noise`.
     - Because there is no need to forward a datagram that has no errors, many link-layer protocols provide a mechanism to detect such bit errors.
     - This is done by having the **transmitting node** include `error-detection bits in the frame`, and have the **receiving node** perform an `error check`.

### 5.1.2 Where is the Link Layer Implemented?
> For the most part, the link layer is implemented in a **network adapter/ network interface card (NIC)**.
 - At the heart of the network adapter is the `link-layer controller`, usually a `single, special-purpose chip` that implements many of the `link-layer services`.
 - Until the late 1990s, most network adapters were  `physically separate cards` but increasingly, networks adapters are being integrated onto the host's **motherboard**.
 - The **software components** of the link layer implement higher-level link-layer functionality such as:
    1. Assembling link-layer addressing information.
    2. Activating the controller hardware.
  - On the receiving side, link-layer software:
     1. Responds to controller interrupts (e.g., due to the receipt of one or more frames).
     2. Handling error conditions.
     3. Passing a datagram up to the network layer.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/9rkvdRWjRLImL5PbuJVvX0-M3VDGoTIbG-m0_xL6rFtiKU05CHYT85Qow7R0E0KQrfDeIPcc4qdL)

## 5.3 Multiple Access Links and Protocols
>  There are two types of transmission technology that are in widespread use: 
    1. **Broadcast links**.
    2. **Point-to-point links**.
#### Point-to-point links
   - Connect individual pairs of machines.
   - To go from the source to the destination on a network made up of point-to-point links, short messages, called **`packets`** in certain contexts, may have to first visit `one or more intermediate machines`.
   - Often `multiple routes`, of `different lengths`, are possible, so finding `good ones` is important in point-to-point networks. 
   - Point-to-point transmission with **exactly one sender** and **exactly one receiver** is sometimes called **unicasting**.
   
#### Broadcast network
- The `communication channel` is `shared` by all machines on the network.
- Packets sent by any machine are received by all the others.
- An `address field` within each packet specifies the `intended recipient`.\
&nbsp;
- Upon receiving a packet, a machine checks the address field.
- **`If the packet is intended for the receiving machine`**, the machine processes the packet.
- **`If the packet is intended for some other machine`**, it is just ignored.\
&nbsp;
- **A wireless network** is an common example of a broadcast network, with communication shared over a `coverage region` that depends on the (1) `wireless channel` and the (2) `transmitting machine`. \
&nbsp;
-  Broadcast systems usually also allow the possibility of addressing a packet to ***all destinations*** by using a **`special code`** in the address field.
- When a packet with this code is transmitted, it is `received and processed` by every machine on the network.
- This mode of operation is called **broadcasting**.
- Some broadcast systems also support transmission to a subset of the machines, which is known as **multicasting**.\
&nbsp;
 - Because all nodes are capable of transmitting frames, more than two nodes can transmit frames at the same time.
 - When this happens, all of the nodes receive multiple frames at the `same time`.
 - Typically, when there is a **collision**, none of the receiving nodes can make any sense of any of the frames that were transmitted.
 - In a sense, the signals of the colliding frames becomes `inextricably tangled together`.
 - Thus, all the frames involved in the collision are `lost`, and the broadcast channel is wasted during the collision interval.\
&nbsp;
 - A multiple access protocol for a broadcast channel of rate ***R*** bits per second should have the following desirable properties:
 1. When only one node has data to send, that node has a throughput of **R** bits per second.
 2. When ***M*** nodes have data to send, each of these nodes has a throughput of ***R/M*** bit per second. This does not necessarily imply that each of the ***M*** nodes always have an `instantaneous rate` of ***R/M*** bits per second, but rather that each node should have an `average rate` of ***R/M*** bits per second over some suitably defined interval of time.
 3. The protocol is **decentralized**; that is, there is no `master node` that represents a `single point of failure` for the network.
 4. The protocol is simple, so that is  inexpensive to implement.