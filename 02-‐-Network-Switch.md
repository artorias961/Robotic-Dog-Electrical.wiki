# Network Switch

A **network switch** connects devices on a local area network (LAN) and forwards Ethernet frames between them. Unlike a basic network hub, which repeats traffic to all connected devices, a switch learns **Media Access Control (MAC) addresses** and uses them to forward known-unicast frames toward their intended destination.

A switch can offer dedicated, full-duplex connections, allow multiple conversations to occur at once, and reduce unnecessary traffic on individual ports. Most conventional Ethernet switches perform forwarding primarily at **Layer 2 (Data Link)** of the OSI model.

> **Note:** For the Robotic Dog Research Project, a network switch could establish communication between the main Linux computer and the four Teensy 4.1 microcontrollers responsible for controlling the robotic dog's legs.

**Wiki references:**
- [Network switch — Wikipedia](https://en.wikipedia.org/wiki/Network_switch)
- [Local area network — Wikipedia](https://en.wikipedia.org/wiki/Local_area_network)

---

## Shared Bus vs. Non-Blocking Fabric

A switch needs an internal path, or **switching fabric**, to move frames from an incoming port to an outgoing port. The fabric's architecture affects how many transfers the switch can handle simultaneously.

### Shared Bus

A **shared-bus architecture** uses one common internal data path for traffic moving between ports. Multiple transfers must share the available bus bandwidth, so the switch must coordinate access to that path.

For example, if several input ports attempt to send data at once, their transfers may have to take turns on the shared internal bus. This can increase queueing and delay when the bus reaches its capacity.

**Advantages:**
- Relatively straightforward internal design.
- Can be cost-effective for low-throughput systems.
- May be adequate when simultaneous traffic is limited.

**Disadvantages:**
- Internal bandwidth is shared across ports.
- Bus contention can occur during simultaneous transmissions.
- Throughput and latency may degrade under heavy load.

### Non-Blocking Fabric

A **non-blocking switching fabric** is designed to handle multiple independent transfers at the same time without the internal fabric becoming the bottleneck. A **crossbar** is one possible implementation; other designs can use shared memory or more complex internal interconnections.

A non-blocking switch should have enough internal forwarding capacity for its supported port speeds. However, if several input ports send traffic to the **same** output port faster than that output can transmit, packets still need to be queued or dropped. Non-blocking does not mean unlimited bandwidth or guaranteed real-time delivery.

**Advantages:**
- Supports multiple concurrent port-to-port transfers.
- Avoids a single shared-bus bottleneck when correctly sized.
- Can provide more consistent performance under simultaneous traffic.

**Disadvantages:**
- May use more complex hardware.
- Power consumption and cost can be higher, depending on implementation.
- Output-port congestion and queueing can still occur.

### Comparison

| Feature | Shared Bus | Non-Blocking Fabric |
| --- | --- | --- |
| Internal data path | Common path shared by multiple ports | Fabric supports concurrent paths/transfers |
| Simultaneous traffic | Limited by shared-bus capacity | Designed to sustain concurrent transfers at supported rates |
| Contention | Can occur on the internal bus | Internal contention is minimized; output contention remains possible |
| Complexity | Often simpler | Potentially more complex |
| Main trade-off | Simplicity and cost | Aggregate throughput and concurrency |

> **Design note — Robotic Dog:** Each switch port needs an independent, full-duplex communication path rather than competing for a single shared internal bus. The preferred switch should have a non-blocking fabric with enough aggregate capacity for simultaneous traffic. A dedicated port connection does **not** require a physically separate internal bus for every port, and a shared destination port can still become congested.

**Wiki references:**
- [Switched fabric — Wikipedia](https://en.wikipedia.org/wiki/Switched_fabric)
- [Crossbar switch — Wikipedia](https://en.wikipedia.org/wiki/Crossbar_switch)
- [Full-duplex communication — Wikipedia](https://en.wikipedia.org/wiki/Duplex_(telecommunications))

---

## Protocol Types

A **network protocol** is a set of rules for exchanging information between devices. Protocols may define addressing, message formats, error handling, delivery behavior, or how software interprets received data.

Different protocols work at different network layers. A typical Layer 2 Ethernet switch forwards frames using MAC addresses; **UDP and TCP are transport protocols used by the connected devices**, not alternative switching modes.

**Wiki references:**
- [Communication protocol — Wikipedia](https://en.wikipedia.org/wiki/Communication_protocol)
- [Transport layer — Wikipedia](https://en.wikipedia.org/wiki/Transport_layer)

### UDP

**User Datagram Protocol (UDP)** is a **connectionless, message-oriented** transport protocol. An application sends a datagram without first establishing a connection. UDP does not guarantee delivery, ordering, or protection against duplicates, and it does not automatically retransmit lost datagrams.

**Example:** A device sends a new sensor measurement every 10 ms. If one datagram is lost, the next measurement may be more useful than waiting to recover the older one. The application decides how to detect missing or stale data.

**Pros:**
- Small header and low protocol overhead.
- No connection handshake before sending data.
- Preserves individual message boundaries.
- Useful when timely, recent updates matter more than recovering old messages.
- Supports unicast and, where the network permits, multicast or broadcast.

**Cons:**
- No built-in delivery or ordering guarantees.
- No automatic retransmission or acknowledgments.
- No built-in congestion control.
- Applications must handle packet loss, duplication, reordering, timeouts, and any required safety checks.

**Important:** UDP's low overhead does not make it deterministic; packet latency and delivery time can still vary.

**Wiki and specification references:**
- [User Datagram Protocol — Wikipedia](https://en.wikipedia.org/wiki/User_Datagram_Protocol)
- [RFC 768 — User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)

### TCP

**Transmission Control Protocol (TCP)** is a **connection-oriented, reliable, ordered byte-stream** transport protocol. It uses sequence numbers, acknowledgments, retransmissions, flow control, and congestion control to transfer data between applications.

**Example:** A device transfers a configuration file. If some data is lost in transit, TCP can retransmit the missing bytes so the receiver obtains an ordered stream. The application must still define file boundaries and validate the contents.

**Pros:**
- Reliable, ordered delivery while the connection remains functional.
- Automatically detects and retransmits missing data.
- Includes flow control and congestion control.
- Widely supported by networking libraries and operating systems.

**Cons:**
- Requires connection establishment.
- Uses more protocol machinery than UDP.
- Retransmissions can add variable latency.
- Missing data can delay delivery of later data (**head-of-line blocking**).
- Provides a byte stream, so the application must define its own message boundaries.

**Important:** TCP improves delivery reliability but does not guarantee that a message will arrive before a specific deadline or survive a permanent connection failure.

**Wiki and specification references:**
- [Transmission Control Protocol — Wikipedia](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)
- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293)

### Other Types of Protocols

UDP and TCP belong to a larger collection of networking protocols and technologies. The diagram groups common examples by purpose; these are **not all interchangeable alternatives**. Some run above UDP or TCP, while CAN and EtherCAT use different networking approaches from ordinary switched Ethernet.

```mermaid
flowchart TD
    A["Networking Protocols and Technologies"]
    A --> B["Link / Ethernet"]
    A --> C["Network / Addressing"]
    A --> D["Transport"]
    A --> E["Application / Middleware"]
    A --> F["Other Industrial Networks"]

    B --> B1["Ethernet"]
    B --> B2["VLAN"]
    B --> B3["Time-Sensitive Networking (TSN)"]

    C --> C1["IPv4 / IPv6"]
    C --> C2["ICMP"]
    C --> C3["ARP / Neighbor Discovery"]

    D --> D1["UDP"]
    D --> D2["TCP"]
    D --> D3["SCTP / DCCP"]
    D --> D4["QUIC (runs over UDP)"]

    E --> E1["HTTP / WebSocket"]
    E --> E2["MQTT"]
    E --> E3["DDS / RTPS"]
    E --> E4["DNS / DHCP"]
    E --> E5["Precision Time Protocol (PTP)"]

    F --> F1["CAN / CAN FD"]
    F --> F2["EtherCAT"]
```

**Wiki references:**
- [Internet protocol suite — Wikipedia](https://en.wikipedia.org/wiki/Internet_protocol_suite)
- [QUIC — Wikipedia](https://en.wikipedia.org/wiki/QUIC)
- [Time-Sensitive Networking — Wikipedia](https://en.wikipedia.org/wiki/Time-Sensitive_Networking)
- [Controller Area Network (CAN bus) — Wikipedia](https://en.wikipedia.org/wiki/CAN_bus)
- [EtherCAT — Wikipedia](https://en.wikipedia.org/wiki/EtherCAT)

---

## Layers

A **network layer** represents one group of communication responsibilities. Separating communication into layers makes a system easier to design, standardize, understand, and troubleshoot because each layer can focus on a particular function.

The **Open Systems Interconnection (OSI) model** describes **seven layers**, from the physical transmission of bits to the services used by applications. Data is conceptually passed down through the layers when sent and up through the layers when received.

![The seven OSI layers, from Application (7) through Physical (1)](https://upload.wikimedia.org/wikipedia/commons/a/a3/OSI_Model.jpg)

*Image: [OSI Model.jpg — Wikimedia Commons](https://commons.wikimedia.org/wiki/File:OSI_Model.jpg), by Ardika6879 ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)). The image shows all seven OSI layers.*

### Why Are Layers Important?

Layers help separate responsibilities, promote interoperability, and isolate faults. For example, a damaged cable is primarily a Physical Layer problem, incorrect Ethernet frame forwarding is a Data Link Layer problem, and an incorrect IP route is a Network Layer problem.

The OSI model is a **conceptual reference model**. Real Internet networking commonly uses the **TCP/IP protocol suite**, which does not map its functions into seven separate layers in exactly the same way.

**Wiki references:**
- [OSI model — Wikipedia](https://en.wikipedia.org/wiki/OSI_model)
- [Internet protocol suite — Wikipedia](https://en.wikipedia.org/wiki/Internet_protocol_suite)

### Layer 1 — Physical Layer

The **Physical Layer** defines how raw bits travel through a physical medium. It covers signal characteristics, connectors, cabling, transceivers, and the electrical, optical, or radio methods used to represent bits.

**Examples:** Ethernet physical transceivers, copper cabling, fiber-optic links, and link signaling.

**Wiki reference:** [Physical layer — Wikipedia](https://en.wikipedia.org/wiki/Physical_layer)

### Layer 2 — Data Link Layer

The **Data Link Layer** handles communication over a local link. It organizes data into frames, uses hardware-related addresses such as Ethernet MAC addresses, and detects certain transmission errors. Conventional Ethernet switches primarily forward traffic at this layer.

**Examples:** Ethernet frames, MAC addressing, switches, and VLANs.

**Wiki reference:** [Data link layer — Wikipedia](https://en.wikipedia.org/wiki/Data_link_layer)

### Layer 3 — Network Layer

The **Network Layer** provides logical addressing and packet forwarding across interconnected networks. Routers examine network-layer information to choose where packets should travel next.

**Examples:** IPv4, IPv6, IP routing, and ICMP.

**Wiki reference:** [Network layer — Wikipedia](https://en.wikipedia.org/wiki/Network_layer)

### Layer 4 — Transport Layer

The **Transport Layer** provides end-to-end communication services between applications. Depending on the protocol, it may offer delivery reliability, ordering, flow control, congestion control, or lightweight datagram delivery. Port numbers commonly identify the receiving application.

**Examples:** UDP, TCP, SCTP, and DCCP.

**Wiki reference:** [Transport layer — Wikipedia](https://en.wikipedia.org/wiki/Transport_layer)

### Layer 5 — Session Layer

The **Session Layer** describes the organization and management of ongoing exchanges between applications. Its functions can include starting, maintaining, coordinating, and ending a logical communication session. In TCP/IP systems, these responsibilities are often implemented within applications or libraries rather than a distinct network layer.

**Examples:** Session establishment, session state tracking, and reconnection coordination.

**Wiki reference:** [Session layer — Wikipedia](https://en.wikipedia.org/wiki/Session_layer)

### Layer 6 — Presentation Layer

The **Presentation Layer** describes how communicated data is represented so that different systems can interpret it consistently. It includes concepts such as encoding, serialization, compression, and encryption. In modern TCP/IP software, these functions are often handled by application libraries.

**Examples:** Text encodings, binary serialization formats, compression formats, and data representation conversions.

**Wiki reference:** [Presentation layer — Wikipedia](https://en.wikipedia.org/wiki/Presentation_layer)

### Layer 7 — Application Layer

The **Application Layer** provides network services and message conventions directly used by software applications. It defines the meanings of application-level requests, responses, and exchanged information.

**Examples:** HTTP, DNS, MQTT, and custom application protocols.

**Wiki reference:** [Application layer — Wikipedia](https://en.wikipedia.org/wiki/Application_layer)






## For the Robotic Dog

For the Robotic Dog Research Project, the network will use a **non-blocking switching fabric** and **UDP** for communication between the main Linux computer and the four Teensy 4.1 microcontrollers.

A non-blocking switching fabric is preferred because it supports simultaneous transfers between different ports without unnecessary internal bandwidth contention.

Although **TCP** provides reliable, ordered data delivery, **UDP is preferred for time-sensitive communication** because it has lower protocol overhead and does not delay newer messages while retransmitting older ones. UDP does not inherently guarantee lower latency or on-time delivery, however; network congestion and software processing still matter.

To strengthen UDP communication, the Teensy microcontrollers and main computer can implement additional mechanisms:

- **Checksum or CRC:** Detect corrupted message contents. UDP already includes a checksum, but an application-level CRC may provide additional integrity checks.
- **Sequence numbers:** Detect missing, duplicate, or out-of-order packets.
- **Acknowledgments (ACKs):** Confirm receipt of selected critical commands when necessary.
- **Watchdog timers and timeouts:** Detect missing updates and transition to a defined safe state.
- **Timestamps:** Identify stale commands and measurements.

These measures improve error detection and failure handling, but they do not make UDP delivery guaranteed. TCP remains an option for configuration, diagnostics, logs, and other transfers where complete, ordered delivery matters more than receiving the newest update promptly.

> **Warning:** A non-blocking fabric does not mean unlimited bandwidth. If multiple devices send more traffic to one destination than its output port can transmit, packets can accumulate in buffers, causing latency, jitter, and eventually packet loss.

### Concerns about Switches

A major concern when selecting a switch is **output-port oversubscription**: multiple input ports collectively send traffic toward a destination port faster than that destination port can forward it.

Consider a five-port Ethernet switch where **every port is rated for 1 Gbps (1,000 Mbps)**. Ports 1–4 each send **400 Mbps** to a computer connected to Port 5.

```mermaid
flowchart LR
    P1["Port 1<br/>1 Gbps link<br/>400 Mbps sent"]
    P2["Port 2<br/>1 Gbps link<br/>400 Mbps sent"]
    P3["Port 3<br/>1 Gbps link<br/>400 Mbps sent"]
    P4["Port 4<br/>1 Gbps link<br/>400 Mbps sent"]

    S["Non-blocking<br/>switching fabric"]
    Q["Port 5<br/>output queue / buffer"]
    P5["Port 5<br/>1 Gbps link<br/>up to 1,000 Mbps forwarded"]
    PC["Main computer"]

    P1 -->|400 Mbps| S
    P2 -->|400 Mbps| S
    P3 -->|400 Mbps| S
    P4 -->|400 Mbps| S

    S -->|1,600 Mbps offered| Q
    Q -->|Up to 1,000 Mbps| P5
    P5 --> PC
```

**Total traffic offered to Port 5:**

$$
4 \times 400 = 1{,}600\text{ Mbps}
$$

**Port 5 maximum link rate:**

$$
1\text{ Gbps} = 1{,}000\text{ Mbps}
$$

**Excess offered traffic:**

$$
1{,}600 - 1{,}000 = 600\text{ Mbps}
$$

Even with a non-blocking switching fabric, **Port 5 becomes a bottleneck**. The internal fabric may be able to transfer the incoming frames, but a single 1 Gbps destination port cannot transmit 1,600 Mbps at once.

#### What Happens to Data That Cannot Be Transferred Immediately?

1. **Buffering:** The switch temporarily queues frames waiting for Port 5.
2. **Increased latency and jitter:** Queued frames take longer to reach the computer, and their delivery times become less consistent.
3. **Buffer overflow:** If traffic continues to arrive faster than Port 5 can send it, the queue eventually fills.
4. **Packet loss:** When no buffer space is available, the switch typically discards additional frames, depending on its queue-management behavior.

The **600 Mbps** figure is the *sustained excess arrival rate*, not necessarily an immediate loss rate. A brief burst can be absorbed by available buffering. If all four sources continuously transmit at 400 Mbps, however, no finite buffer can store the excess indefinitely. Actual useful throughput is also somewhat lower than the nominal 1 Gbps link rate because of Ethernet framing and other overhead.

#### How Does This Affect UDP and TCP?

| Behavior | UDP | TCP |
|---|---|---|
| Lost packets | Not automatically retransmitted | Missing data is retransmitted while the connection remains operational |
| Packet ordering | Not guaranteed | Ordered byte stream |
| Congestion control | Not provided by UDP itself | Built into TCP |
| Effect of switch congestion | Datagram loss and variable delay | Retransmissions, reduced sending rates, and variable delay |
| Time-sensitive updates | Application can ignore old updates and use the newest valid ones | Earlier missing data may hold up newer data |

With **UDP**, packets dropped by the switch are not recovered automatically. The receiving application must detect missing updates and decide how to respond.

With **TCP**, lost bytes are retransmitted, but the extra traffic and waiting time do not increase Port 5's physical capacity.

#### Important Switch Specifications

- **Switching capacity:** Total traffic the internal fabric can handle.
- **Port speed:** Maximum link rate at each port.
- **Buffer capacity:** Temporary storage available during bursts or congestion.
- **Packet forwarding rate:** Number of frames the switch can process per second.
- **Latency:** Delay through the switch.
- **Jitter:** Variation in packet delivery delay.

> **Note:** The 400 Mbps-per-port example is hypothetical. A Teensy 4.1's built-in Ethernet controller supports a **100 Mbps** link, so four Teensy 4.1 boards using that interface cannot each send 400 Mbps. Their four links have a combined **400 Mbps nominal link-rate ceiling** before protocol overhead. The example demonstrates an output-port bottleneck, not the expected traffic rate of the robotic dog.

**References:**

- [Wikipedia — Network Switch](https://en.wikipedia.org/wiki/Network_switch)
- [Wikipedia — Network Congestion](https://en.wikipedia.org/wiki/Network_congestion)
- [Wikipedia — Packet Loss](https://en.wikipedia.org/wiki/Packet_loss)
- [Wikipedia — User Datagram Protocol](https://en.wikipedia.org/wiki/User_Datagram_Protocol)
- [Wikipedia — Transmission Control Protocol](https://en.wikipedia.org/wiki/Transmission_Control_Protocol)
- [PJRC — Teensy 4.1](https://www.pjrc.com/store/teensy41.html)
