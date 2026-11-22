# Cisco 1 Comprehensive Study Guide

[Class notes and slides](Startup.md) · [Hands-on switch command reference](Switch-Configuration-Commands.md)

This living guide covers Modules 1–8, including both number-system sections. Add future modules to the index and give each one its own section.

| Module | Study topics |
| --- | --- |
| [1. Networking Today](#1-networking-today) | Devices, media, network types, reliability, and security |
| [2. Basic Switch and End-Device Configuration](#2-basic-switch-and-end-device-configuration) | IOS, management addresses, saving, and testing |
| [3. Protocols and Models](#3-protocols-and-models) | Standards, OSI, TCP/IP, encapsulation, and delivery |
| [4. Physical Layer](#4-physical-layer) | Signaling, cabling, wireless, and performance |
| [5. Number Systems](#5-number-systems) | Binary, decimal, and hexadecimal |
| [6. Data Link Layer](#6-data-link-layer) | Framing, topology, access methods, and MAC addressing |
| [7. Ethernet Switching](#7-ethernet-switching) | MAC tables, forwarding, flooding, and duplex |
| [8. Network Layer](#8-network-layer) | IPv4, IPv6, gateways, and routing |
| [Quick review](#quick-review) | Cross-module practice and answer key |

## 1. Networking Today

- **End devices** are traffic sources and destinations, such as PCs, phones, printers, and servers. **Intermediary devices** connect hosts and networks. Switches forward local frames, routers forward between networks, and access points connect wireless clients to the LAN.
- **Network media** carry signals. Copper uses electricity, fiber uses light, and wireless uses radio.
- **Physical topology** describes how equipment and links are arranged. **Logical topology** describes how traffic moves.
- A **PAN** covers devices around one person, a **LAN** serves a local site, a **MAN** spans a metropolitan area, and a **WAN** links networks across larger areas. The internet interconnects networks globally. An intranet serves internal users, and an extranet provides controlled access to external partners.
- **Fault tolerance** uses redundancy to keep service available after a failure. **Scalability** allows growth. **Quality of service (QoS)** prioritizes delay-sensitive traffic when links are congested.
- **Confidentiality** protects access to information, **integrity** protects it from unauthorized change, and **availability** keeps systems and data usable. Phishing, malware, stolen credentials, and denial-of-service attacks can threaten those goals. BYOD lets users connect personal devices and increases the need for access controls and device policies.

[Module 1 notes and slides](Module-1.md)

## 2. Basic Switch and End-Device Configuration

| IOS prompt | Mode and use |
| --- | --- |
| `Switch>` | User EXEC for basic checks. Enter `enable`. |
| `Switch#` | Privileged EXEC for verification and saving. Enter `configure terminal`. |
| `Switch(config)#` | Global configuration for device-wide settings. |
| `Switch(config-line)#` | Line configuration for console or remote terminal settings. |
| `Switch(config-if)#` | Interface configuration for ports and switch virtual interfaces. |

- **Console** provides direct local access, including before an IP address is configured. **SSH** encrypts remote sessions. **Telnet** sends session data in plaintext.
- Use `?` to see valid commands and arguments, Tab to complete a unique command, the up arrow to recall commands, `exit` to leave the current configuration level, and `end` or Ctrl+Z to return to privileged EXEC.
- Give devices descriptive hostnames using letters, digits, and hyphens, starting with a letter and ending with a letter or digit. Use strong, unique passwords. A console password with `login` controls console entry, and `enable secret` protects privileged EXEC.
- **Running configuration** lives in RAM and takes effect as you make changes. **Startup configuration** is the saved copy loaded at boot. Save with `copy running-config startup-config`.
- On a Layer 2 switch, the management IP goes on an **SVI**, such as `interface vlan 1` in the class lab. The subnet mask identifies the network. The switch needs a gateway for management traffic to remote networks.
- In Packet Tracer, S1 uses `192.168.1.253/24`, S2 uses `192.168.1.254/24`, PC1 uses `192.168.1.1/24`, and PC2 uses `192.168.1.2/24`. Verify switch settings with `show ip interface brief` and Windows settings with `ipconfig`. Use `ping` to test reachability. If an SVI stays down, check that its VLAN has an active Layer 2 port.

[Module 2 notes](Module-2.md) · [Switch access lab](Packet-Tracer/Configure-Switch-Access-and-Security.md) · [Connectivity lab](Packet-Tracer/Configure-IP-Addresses-and-Test-Connectivity.md) · [Switch commands](Switch-Configuration-Commands.md)

## 3. Protocols and Models

Devices must agree on how messages are encoded, formatted, addressed, timed, and delivered. Encoding represents the message in a form the receiver can interpret. Encapsulation adds layer-specific information, such as IP addresses and a data-link header and trailer. The receiver removes that information during decapsulation. Segmentation lets flows share a link and allows reliable transports to retransmit a missing segment.

**Open standards** enable interoperability across vendors. **Proprietary protocols** are controlled by a vendor or owner. Layered models organize responsibilities and make troubleshooting easier because each layer has a defined job.

| OSI layer | Job | TCP/IP layer | Data unit |
| --- | --- | --- | --- |
| 7. Application | Network services used by applications | Application | Data |
| 6. Presentation | Data format, encryption, and compression | Application | Data |
| 5. Session | Establishes and manages conversations | Application | Data |
| 4. Transport | Process-to-process delivery using ports | Transport | TCP segment or UDP datagram |
| 3. Network | Logical addressing and routing | Internet | Packet |
| 2. Data Link | Framing and delivery on the local link | Network Access | Frame |
| 1. Physical | Sends signals over the medium | Network Access | Bits |

- **Unicast** goes to one destination, **multicast** to members of a group, and **broadcast** to devices in the local broadcast domain.
- For a local IPv4 destination, the sender uses ARP to learn the destination host’s MAC address. For a remote IPv4 destination, it resolves the default gateway’s MAC address. IPv6 uses Neighbor Discovery for local address resolution.
- In normal routing, the destination IP remains the final host’s IP while routers create new frames on each outgoing link. NAT can change IP addresses.

[Module 3 notes and slides](Module-3.md) · [Module 3 questions](Class-Documents/Module-3-Protocols-and-Models-Study-Guide.md)

## 4. Physical Layer

The physical layer transmits bits using a medium. **Encoding** maps bits to a pattern. **Signaling** represents that pattern as electrical, optical, or radio changes. A NIC connects a host to the medium.

| Medium | Typical use and trade-offs |
| --- | --- |
| UTP | Common copper Ethernet for local links. Twists reduce crosstalk. Many Ethernet copper channels are limited to 100 m. |
| Shielded twisted pair | Helps in electrically noisy areas when connectors and grounding are compatible. |
| Coaxial | Shielded copper used for cable internet and RF connections. |
| Multimode fiber | Common for shorter optical links within buildings or data centers. |
| Single-mode fiber | Common for longer optical links between buildings or across a campus. |
| Wireless | Supports mobility. Range, obstacles, interference, and a shared channel affect performance. |

- **EMI/RFI** are external interference. **Crosstalk** is interference between nearby signal paths. **Attenuation** is weakening of a signal over distance. Optical signals are immune to electrical interference.
- Straight-through Ethernet uses the same wiring standard at both ends. A traditional crossover uses T568A on one end and T568B on the other. Auto-MDIX can detect and adjust for the connection. A rollover cable is used for compatible console connections.
- T568A pin order is white/green, green, white/orange, blue, white/blue, orange, white/brown, brown. T568B swaps the green and orange pairs.
- SC, ST, and LC are fiber connector types. SFP is a transceiver form factor used for compatible switch or router ports.
- Wi‑Fi is IEEE 802.11 and uses collision avoidance. Bluetooth commonly connects short-range personal devices. Zigbee is used for low-power sensors. WiMAX is a wireless broadband technology.
- **Bandwidth** is link capacity. **Throughput** is the actual transfer rate. **Goodput** is the useful application-data rate after overhead and retransmissions. Link rates normally use decimal units, such as 1 Gbps = 1,000 Mbps.

[Module 4 notes](Module-4.md) · [RJ-45 wiring diagrams](RJ-45-Cabling.md)

## 5. Number Systems

### 5.1 Binary

An IPv4 address contains 32 bits in four 8-bit octets. From left to right, an octet’s weights are **128, 64, 32, 16, 8, 4, 2, 1**. Add the weights under the ones to convert to decimal. To convert decimal to binary, subtract the largest available weight that fits, mark it with a one, and continue.

- `10011010₂ = 128 + 16 + 8 + 2 = 154₁₀`
- `123₁₀ = 64 + 32 + 16 + 8 + 2 + 1 = 01111011₂`

### 5.2 Hexadecimal

One hex digit represents four bits. The digits run from 0–9 and then A–F for decimal 10–15. Group binary digits in fours from the right to convert to hex, padding the left with zeros if needed. MAC addresses and IPv6 addresses both use hex notation.

| Binary | Decimal | Hex |
| --- | ---: | --- |
| `00001010` | 10 | `0A` |
| `01111011` | 123 | `7B` |
| `10011010` | 154 | `9A` |
| `11111111` | 255 | `FF` |

[Binary notes](Modules-5-1-and-6.md#51-binary-number-system) · [Hexadecimal notes and slides](Modules-5-2-and-7.md#hexadecimal-and-binary)

## 6. Data Link Layer

- Layer 2 encapsulates network-layer packets into frames for delivery over a link. **LLC** identifies or interfaces with upper-layer protocols. **MAC** handles frame addressing and access to the medium.
- A frame has a **header** with control and addressing information, a **payload** containing the encapsulated data, and a **trailer** with the frame check sequence (FCS) for error detection.
- LANs commonly use star or extended-star physical topologies. WANs can use point-to-point, hub-and-spoke, or mesh arrangements. Physical layout and logical forwarding are separate properties.
- **Half duplex** lets devices transmit in one direction at a time. **Full duplex** allows both directions simultaneously. Legacy shared half-duplex Ethernet uses CSMA/CD. Wi‑Fi uses CSMA/CA to reduce the chance of collisions.
- MAC addresses identify interfaces on the local data link. When a router forwards a packet across another Ethernet link, it builds a new frame with MAC addresses for that link.

[Module 6 notes](Modules-5-1-and-6.md#61-purpose-of-the-data-link-layer)

## 7. Ethernet Switching

An Ethernet MAC address is 48 bits, often shown as 12 hex digits. `FF:FF:FF:FF:FF:FF` is the Ethernet broadcast address. The Ethernet header includes destination MAC, source MAC, and a Type/Length field. The trailer carries the FCS. Ethernet frames are typically 64–1518 bytes without a VLAN tag, counting from the destination address through the FCS.

| Frame or event | Switch action |
| --- | --- |
| Arriving frame | Learn or refresh the **source** MAC on the incoming port in that VLAN. |
| Known unicast | Look up the **destination** MAC and forward out the learned port. |
| Destination learned on incoming port | Filter the frame. |
| Unknown unicast or broadcast | Flood through other eligible ports in the same VLAN. |
| Multicast | Forward according to multicast handling. Snooping can limit delivery to relevant ports. |
| Inactive dynamic entry | Age it out after the configured period. |

**Store-and-forward** receives the entire frame and checks its FCS before forwarding. **Cut-through** can start forwarding after reading enough of the header, reducing latency. Fragment-free cut-through waits for the first 64 bytes. Match speed and duplex settings across a link. Auto-MDIX allows compatible interfaces to adapt to straight-through or crossover wiring.

[Switching Unit Part 2 notes, slides, and practice](Modules-5-2-and-7.md)

## 8. Network Layer

IP is **connectionless**, provides **best-effort delivery**, and is **media independent**. IPv4 uses 32-bit addresses. Its public address shortage led to widespread NAT, which lets hosts share public addresses but complicates direct end-to-end connectivity and troubleshooting. IPv6 uses 128-bit addresses and has a simpler fixed base header.

| IPv4 header field | Purpose |
| --- | --- |
| Version | Identifies the packet as IPv4. |
| Differentiated Services | DSCP classifies traffic. ECN can signal congestion. |
| Time to Live | Each forwarding router decrements TTL. At zero the packet is dropped. IPv6 calls the corresponding field Hop Limit. |
| Protocol | Identifies the payload protocol, such as ICMP, TCP, or UDP. |
| Header Checksum | Detects errors in the IPv4 header and is updated after TTL changes. |
| Source and Destination | Identify the sending and receiving IP endpoints. |

A host can send to **itself** using loopback (`127.0.0.1` or `::1`), to a **local host** directly, or to a **remote host** through its default gateway. The basic IPv4 settings are the IP address, subnet mask, and default gateway. In IPv6, hosts can learn the gateway via Router Advertisements and use the router’s link-local address as the next hop.

Routers look at the **destination IP** and select the **longest matching prefix**. A specific route wins over a broader one. If no specific route matches, the router uses a default route when present and otherwise drops the packet.

| Route or source | Meaning |
| --- | --- |
| Connected (`C`) | Network attached to an operational router interface. |
| Local (`L`) | Host route for the router’s own interface address. |
| Remote static (`S`) | Manually configured path to a remote network. |
| Remote dynamic | Learned from a routing protocol, such as OSPF (`O`), EIGRP (`D`), or RIP (`R`). |
| Default | Least-specific route, `0.0.0.0/0` for IPv4 or `::/0` for IPv6. It can be configured statically or learned dynamically. |

[Module 8 study questions and reflections](Startup.md#module-8--network-layer)

## Quick Review

1. The switch works now but loses its settings after reboot. Which command was likely skipped?
2. A frame arrives on port 1 with an unknown unicast destination. What does the switch learn, and where does it send the frame?
3. PC1 sends a packet to a remote server. What destination IP and destination MAC appear on the first Ethernet frame?
4. Convert `10101100` to decimal and hexadecimal.
5. A router has `192.168.1.0/24`, `192.168.0.0/16`, and a default route. Which route matches `192.168.1.50` best?
6. All PCs can ping local hosts but none can reach remote networks. Which client setting should you verify first?

<details>
<summary>Answer key</summary>

1. `copy running-config startup-config`.
2. It learns the source MAC on port 1 and floods the frame through the other eligible ports in the same VLAN.
3. The destination IP is the remote server’s IP. The first frame’s destination MAC belongs to the local default gateway.
4. `172` and `AC`.
5. `192.168.1.0/24` because it has the longest matching prefix.
6. Check the default gateway address and whether the PCs can reach it.

</details>
