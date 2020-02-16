# Networks - Network Hardware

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
 - In these systems, every computer has a `radio modem` and an `antenna` that it uses to `communicate with other computers`.
 - In  most cases, each computer talks to a device called **AP (Access Point)**, **wireless router**, or **base station** that:
    - Relays packets between the wireless computers.
    - Relays packets between them and the internet.
 - However, if other computers are close enough, they can communicate with each other in a `peer-to-peer configuration`.
 - There is a standard for wireless LANs called **IEEE 802.11, popularly known as WiFi**.\
&nbsp;
![enter image description here](https://lh3.googleusercontent.com/V8MBf_Xn7HfJiWhKVGjh8BivKPYlxjZoJE0s8_3xm-Tk0o8hOpWVy6BxruO02TWntrCooIWeNkMA)\
&nbsp;
 - <u>**Wired LANs**</u> use a range of different transmission technologies.
 - Most of them use `copper wires`, but some use `optical fibres`.
 - LANs are `restricted in size`, which means that the `worst-case transmission time` is *bounded* and *known in advance*.
 - Compared to wireless networks, wired LANs exceed them in all `dimensions of performance`.\
 &nbsp;
  - The topology of many wired LANs is built from point-to-point links.
  - **Topology of switched ethernet:** each computer speaks the Ethernet protocol and connects to a box called a **switch** with a point-to-point link.
  - A switch has multiple **ports**, each of which can connect to one computer.
  - The job of the switch is to `relay packets` between `computers that are attached to it`, using the `address` in each packet to determine `which computer` to send it to.\
 &nbsp;
  - It is also possible to divide one large physical LAN into two smaller *logical* LANs.
  > For example the `engineering` and `finance` departments of a company might have computers on the same physical LAN because they are in the same wing of the building.
  >  - But it may be easier to manage the system if engineering and finance logically each had its own **Virtual LAN** or **VLAN**.
  >   - In this design, each port is tagged with a **"color"**.
  >    - `Green` for `engineering`.
  >    - `Red` for `finance`.
  >    - The switch then forwards packets so that computers attached to the green ports are `separated` from the computers attached to the red ports.
  >     - **Broadcast packets** sent on a red port, for example, will not be received on a green port, just as though they were two different LANs.

## Wide Area Networks
- A **Wide Area Network (WAN)** spans a large geographical area, often a:
   - Country.
   - Continent.
> We will begin our discussion with wired WANs, using the example of a company with branch offices in different cities.
 - Each of these offices contains computers/hosts intended for running user (i.e., application) programs.
 - The rest of the network that connects these hosts is then called **communication subnet/subnet**.
 - The job of the subnet is to carry messages `from host to host`, just as the telephone system carries words from `speaker` to `listener`.
 - In most WANs, the subnet consists of two distinct components: 
    - Transmission lines.
    - Switching elements.\
&nbsp;
#### Difference 1
 - Usually in a WAN, the hosts and subnet are owned and operated by different people.
    - In this example, the employees might be responsible for their own computers, while the company's IT department is in charge of the rest of the rest of the network.
    - Separation of the `pure communication ` aspects of the network (the subnet) from the `application aspects` (the hosts) greatly simplifies the overall network design. 
#### Difference 2
 - Routers will usually connect different kind of **networking technology**.
 - The networks inside the offices may be `switched Ethernet`, for example, while the long-distance transmission lines may be `SONET links`.
#### Difference 3
 > A final difference is what is in what is connected to the subnet.
 - This could be:
   - Individual computers.
   - Entire LANs. This is how larger networks are built from smaller ones.