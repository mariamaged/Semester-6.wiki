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
 - Thus, all the frames involved in the collision are `lost`, and the broadcast channel is `wasted` during the collision interval.\
&nbsp;
 - A multiple access protocol for a broadcast channel of rate ***R*** bits per second should have the following desirable properties:
 1. When only one node has data to send, that node has a throughput of **R** bits per second.
 2. When ***M*** nodes have data to send, each of these nodes has a throughput of ***R/M*** bits per second. 
    - This does not necessarily imply that each of the ***M*** nodes always have an `instantaneous rate` of ***R/M*** bits per second.
    - But rather that each node should have an `average rate` of ***R/M*** bits per second over some suitably defined interval of time.
 4. The protocol is **decentralized**; that is, there is `no master node` that represents a `single point of failure` for the network.
 5. The protocol is `simple`, so that is `inexpensive` to implement.

### 5.3.1 Channel Partitioning Protocols
![enter image description here](https://lh3.googleusercontent.com/RpIFtjrTtdhqIFUwmNf8HrDLm_RAEWwOvNhn5ERjcYjqVocJCkTfMCddG6TVdsnNaKZKCcvvNPeG)
#### TDM (Time Division Multiplexing)
> Suppose that the channel support *N* nodes and that the transmission rate of the channel is *R* bits per second.
 - TDM divides the channel into **time frames** and further divides each time frame into **N** time slots.
 - Each time slot is then assigned to one of the **N** nodes.
 - Whenever a node has a packet to send, it transmits the packet's data during its assigned time slot in the resolving TDM frame.
 - Typically, slot sizes are chosen so that a single packet can be transmitted during a slot time.
***
    Advantages 
  - It eliminates collisions and is perfectly fair.
  - Each node gets a dedicated transmission rate of *R/N* bps during each frame time.
***

    Drawbacks
  - A node is limited to an average of *R/N* bits per second even when it is the only node with packets to send.
  - A node must always wait for its turn in the transmission sequence-again, even when it is the only node with a frame to send.

#### FDM (Frequency Division Multiplexing)
 - FDM divides the *R* bps channel into different frequencies (each with bandwidth of *R/N*) and assigns each frequency to one of the *N* nodes.
 - FDM shares both the advantages and drawbacks of TDM.
 - It avoids collision and divides the bandwidth fairly among the *N* nodes.
 - However, FDM also shares a principal disadvantage with TDM- a node is limited to a bandwidth of *R/N*, even when it is the only node with packets to send.

#### CDMA (Code Division Multiple Access)
- CDMA assigns a different ***code*** to each node.
- Each node then uses its unique code to `encode the data bits` it sends.
- If the codes are chosen carefully, CDMA networks have the wonderful property that ***different nodes*** can transmit ***simultaneously*** and yet have their respective receivers correctly receive a sender's encoded data bits in spite of interfering transmission by other nodes.

## 5.4 Switched Local Area Networks
![enter image description here](https://lh3.googleusercontent.com/NO2JzYtd_HVbC-p4dG2q0qyi2zT8_X9kYkhTqE7YqI27h8g14OZH9LT3khjQaYxk8sd4we2kJEfO)\
&nbsp;
 - Switches operate at the link-layer.
    - They switch link-layer frames (rather than network-layer datagrams).
    - Don't recognize network-layer addresses.
    - Don't use **`routing algorithms`** like **`RIP`** or **`OSPF`** to determine paths through the network of layer-2 switches.

### 5.4.1 Link-Layer Addressing and ARP
- Hosts and routers have link-layer addresses.
#### MAC addresses
- In truth, it is not hosts and routers that have link-layer addresses but rather their `adapters` that have link-layer addresses.
- A host or router with multiple network interfaces will thus have **multiple** `link-layer addresses` associated with it, just as it would have **multiple** `IP addresses`.\
&nbsp;
 - It is important to note, however, that link-layer switches do not have link-layer addresses associated with their `interfaces` that connect to hosts and routers.
 - This is because the job of the link-layer switch is to carry datagrams between hosts and routers.
 - A switch does this job **`transparently`**, that is, without the host or router having to explicitly address the frame to the intervening switch.\
 &nbsp;
 - A link-layer address is variously called a **LAN address/ physical address/ MAC address**.
 - For most LANs (Ethernet and 802.11 wireless LANs), the MAC address is `6 bytes long`, giving <a href="https://www.codecogs.com/eqnedit.php?latex=\inline&space;\large&space;2^{48}" target="_blank"><img src="https://latex.codecogs.com/svg.latex?\inline&space;\large&space;2^{48}" title="\large 2^{48}" /></a> possible MAC addresses.
 - These 6 bytes addresses are typically expressed in `hexadecimal notation`, with **`each byte`** of the address expressed as a `pair of hexadecimal numbers`.
 - Although MAC addresses were designed to be permanent, it is now possible to change an adapter's MAC address via `software`.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/Lb6FpvIJVlsi22tfsH7GV8sSRZnFfJPcowIP_-a_ULkyJLNjkafKRvQWW1uhHDWbgE33HgVuITkl)\
 &nbsp;
 - When an adapter wants to send a send a frame to some destination adapter, the sending adapter inserts the `destination adapter's MAC address` into the frame and then sends the frame into the LAN.
 - A switch occasionally broadcasts an incoming frame onto all of its interfaces.
 - Thus, an adapter may receive a frame that isn't addressed to it.
 - Thus, when an adapter receives a frame, it will check to see whether the destination MAC address in the frame matches its own MAC address.
 - **`If there is a match`**, the adapter extracts the enclosed datagram and passes the datagram up the protocol stack.
 - **`If there isn't a match`**, the adapter discards the frame, without passing the network-layer datagram up.\
&nbsp;
 - However, sometimes a sending adapter *does* want all the other adapters on the LAN to receive and *process* the frame it is about to send.
 - In this case, the sending adapter inserts a special **MAC broadcast address/ string of consecutive 1s/ FF-FF-FF-FF** into the destination address field of the frame.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/9WZi6yawpLjOx-m-0YmV4f91KAbU1AwPnVd-L5X38xEee3060LAXo0qqlF1KW70QVLT9LWYSzdmo)

#### Address Resolution Protocol
> Because there are both network-layer addresses and link-layer addresses, there is a need to translate between them.

> For the internet, this is the job of the **Address Resolution Protocol (ARP)**.
 - Assume that the switch broadcasts all frames; that is, whenever a switch receives a frame on one interface, it forwards the frame on all of its other interfaces.
 - Suppose that the host with IP address `222.222.222.220` wants to send an IP datagram to host `222.222.222.222`.
 - In this example, both the source and destination are the **`same subnet`**.\
 &nbsp;
  - **`An ARP module`** in the sending host takes any IP address on the same LAN as input, and returns the correct MAC address.
  - ARP resolves IP addresses only for hosts and router interfaces on the **`same subnet`**.\
&nbsp;
 - Each host and router has an **ARP table** in its **memory**, which contains mapping of IP addresses to MAC addresses.
 - The ARP table also contains a **time-to-live (TTL) value**, which indicates when each mapping will be `deleted from the table`.
 - Note that a table does not necessarily contain an entry for every host and router on the subnet.
    - Some may have never been entered.
    - Others may have expired.
 - A typical expiration time for an entry is `20 minutes` from when an entry is placed in an ARP table.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/mRW2CI29VoI81CSAIj7qviVoYr8osI9W4PhKIdNBw71sH1k8DVsCOnYtAPTtYlSa9YrPLxij4oOE)\
&nbsp;
> What happens if the ARP table doesn't currently have an entry for the destination.

 - In this case, the sender uses the **ARP protocol** to resolve the address.
    1. First, the sender constructs a special packet called an **ARP packet**.
    2. An ARP packet has several fields, including the `sending and receiving IP and MAC addresses`.
    3. Both ARP `query` and `response` packets have the `same format`.
    4. The purpose of the query is to query all the other hosts and routers on the subnet to determine the MAC address corresponding to the IP that is being resolved.
    5. 222.222.222.220 passes an ARP query packet to the adapter along with an indication that the adapter should send the packet to the MAC broadcast address, namely FF-FF-FF-FF-FF-FF.
    6. Each of these ARP modules checks to see if its IP address matches the destination IP address in the ARP packet.
    7. The one with a match sends back to the querying host a response ARP packet with the desired mapping.
    8. The querying host 222.222.222.220 can then update its ARP table and send its IP datagram, encapsulated in a data-link layer frame whose destination MAC is that of the host or router responding to the earlier ARP query.

#### Sending a Datagram off the Subnet
![enter image description here](https://lh3.googleusercontent.com/oVhOc1LYVPd-XOAWQ-RGcc29IUql8kiKBs3AX4YOppqi2ZpTFtO2TkJZWqmfCJFsXYdnlTcd1OPD)\
&nbsp;
 - Suppose that host 111.111.111.111 wants to send an IP datagram to host 222.222.222.222.
 - In order for the datagram to go from 111.111.111.111 to a host on Subnet 2, the datagram must first be sent to the router interface 111.1111.111.110 which is the IP address of the **`first hop router`** on the path to the final destination.
 - Thus, the appropriate MAC address for the frame is the address of the adapter for router interface 111.111.111.110, namely, **`E6-E9-00-17-BB-4B`**.
 - The sending host acquires the MAC address for router interface 111.111.111.110 using **ARP**.
 - The router now has to determine the correct interface on which the datagram is to be forwarded.
 - This is done by consulting a **`forwarding table`** in the router.
 - The forwarding tells the router that the datagram is to be forwarded via router interface 222.222.222.220.
 - This interface then passes the datagram to its adapter, which encapsulates the datagram in a new frame and sends the frame in Subnet 2.
 - This time, using ARP, the destination MAC address of the frame is indeed the MAC address of the ultimate destination.

### 5.4.2 Ethernet
> Since its invention in mid-1970, Ethernet has continued to evolve and grow and has held on to its dominant position.

> Switched Ethernet was also introduced in the early 1990s, which further increased its effective data rates.

> Finally, because Ethernet has been so popular, Ethernet hardware (in particular, adapters and switches) has been a commodity and is remarkably cheap.
 - **Bus topology:** Ethernet with a bus topology is a broadcast LAN-all transmitted frames travel to and are processed by **all** adapter connected to the bus.
 - **Hub-based star topology:** the hosts (and routers) are directly connected to a hub with **`twister-pair copper wire`**.
    - A **hub** is a physical-layer device that acts on `individual bits` rather than frames.
    - When a bit, representing zero or a one, arrives from one interface, the hub simply (1)`recreates the bit`, (2) `boosts its energy strength`, and (3) `transmits the bit onto all the other interfaces`.
    - Thus, Ethernet with a hub-based star topology is also a broadcast LAN-whenever a hub receives a bit from one of its interfaces, it sends a `copy` out on all of its interfaces at the same time.
    - In particular, if a hub receives frames from two different interfaces at the same time, a **collision occurs** and the nodes that created the frames must retransmit.

#### Ethernet Frame Structure

