# Networks - Network Hardware
>  There are two types of transmission technology that are in widespread use: 
    1. **Broadcast links**.
    2. **Point-to-point links**.
### Point-to-point links
   - Connect individual pairs of machines.
   - To go from the source to the destination on a network made up of point-to-point links, short messages, called **`packets`** in certain contexts, may have to first visit `one or more intermediate machines`.
   - Often `multiple routes`, of `different lengths`, are possible, so finding `good ones` is important in point-to-point networks. 
   - Point-to-point transmission with **exactly one sender** and **exactly one receiver** is sometimes called **unicasting**.
   
### Broadcast network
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
- When a packet with this code is transmitted, it is received and processed by every machine on the network.
- This mode of operation is called **broadcasting**.
- Some broadcast systems also support transmission to a subset of the machines, which is known as **multicasting**.

> An alternative criterion for classifying networks is by `scale`.

![enter image description here](https://lh3.googleusercontent.com/BCNXzgZ7-FEKpIeEZv4W8jBZQvvaRVrBNNIEzcCUpx3zRrjdP_ErvuQViP3yoHsyWo07uLWsKCxD)

## Personal Area Networks
- Let devices communicate over the range of a person.
- A common example is a `wireless network` that connects a `computer` with its `peripherals`.
- Without using wireless, this connection must be done with `cables`.
- Some companies get together to design a short-range wireless network called **Bluetooth**.\
&nbsp;
 - In its simplest form, Bluetooth networks use the **`master-slave paradigm`**.
 - The system unit (PC) is normally the `master` talking to mouse, keyboard, etc as `slaves`.
 - It tells them:
    1. What addresses to use.
    2. When they can broadcast.
    3. How long they can transmit.
    4. What frequencies they can use.\
 &nbsp;
 ![enter image description here](https://lh3.googleusercontent.com/CWrb-P1LYz7trZcePD_n8UXAtT-AyYb16T8PYQhiyi6zYZf8x47SLS9WNnp9zX0y4pa1m_L8vbkK)

## Local Area Networks
- A LAN is a **`privately owned`** network that operates `within and nearby` a `single building` like a:
   - Home.
   - Office.
   - Factory.
- LANs are widely used to connect `personal computers` and `consumer electronics` to let them (1) `share resources (e.g., printers)` and (2) `exchange information`.
- When LANs are used by **companies**, they are called **enterprise networks**.\
&nbsp;
 - <U>**Wireless LANs**</u> are very popular these days where it is `too much trouble to install cables`.
 - In these systems, every computer has a `radio modem` and an `antenna` that it uses to communicate with other computers.
 - In  most cases, each computer talks to a device called **AP (Access Point)**, **wireless router**, or **base station** that:
    - Relays packets between the wireless computers.
    - Relays packets between them and the internet.
 - However, if other computers are close enough, they can communicate with each other in a `peer-to-peer configuration`.
 - There is a standard for wireless LANs called **IEEE 802.11, popularly known as WiFi**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/V8MBf_Xn7HfJiWhKVGjh8BivKPYlxjZoJE0s8_3xm-Tk0o8hOpWVy6BxruO02TWntrCooIWeNkMA)\
&nbsp;
 - <u>**Wired LANs**</u> use a range of different transmission technologies.
 - Most of them use copper wires, but some use optical fibres.
 - LANs are restricted in size, which means that the worst-case transmission time is bounded and known in advance.
 - Compared to wireless networks, wired LANs exceed them in all dimensions of performance.\
 &nbsp;
  - The topology of many wired LANs is built from point-to-point links.
  - **Topology of switched ethernet:** each computer speaks the Ethernet protocol and connects to a box called a **switch** with a point-to-point link.
  - A switch has multiple **ports**, each of which can connect to one computer.