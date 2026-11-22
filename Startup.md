# Cisco 1 Class Notes

This is my first document stored in Git.

**[All Packet Tracer labs](Packet-Tracer/README.md)** · **[Class Documents](Class-Documents/README.md)**

**[Comprehensive study guide](Comprehensive-Study-Guide.md)** · **[Hands-on switch command reference](Switch-Configuration-Commands.md)**

## Modules

| Module | Open directly |
| --- | --- |
| [1 · Networking Today](Module-1.md) | [Review questions](Module-1.md#review-questions) · [Slides](Module-1.md#presentation-slides) |
| [2 · Basic Switch and End-Device Configurations](Module-2.md) | [CLI shortcuts](Module-2.md#cli-shortcut-reference) · [Configure switch access and security](Packet-Tracer/Configure-Switch-Access-and-Security.md) |
| [3 · Network Models and Rules](Module-3.md) | [Full study guide](Class-Documents/Module-3-Protocols-and-Models-Study-Guide.md) · [Slides](Module-3.md#presentation-slides) · [Configure IP addresses and test connectivity](Packet-Tracer/Configure-IP-Addresses-and-Test-Connectivity.md) |
| [4 · Physical Layer](Module-4.md) | [Summary](Module-4.md) · [Study guide](Class-Documents/Module-4-Physical-Layer-Study-Guide.md) · [RJ-45 wiring diagram](RJ-45-Cabling.md) |
| [5.1 · Binary Number System](Modules-5-1-and-6.md#51-binary-number-system) | [Summary](Modules-5-1-and-6.md#51-binary-number-system) · [Study guide](Class-Documents/Modules-5-1-and-6-Study-Guide.md#a-study-guide-questions) |
| [6 · Data Link Layer](Modules-5-1-and-6.md#61-purpose-of-the-data-link-layer) | [Summary](Modules-5-1-and-6.md#61-purpose-of-the-data-link-layer) · [Study guide](Class-Documents/Modules-5-1-and-6-Study-Guide.md#a-study-guide-questions) |
| [5.2 and 7 · Switching Unit Part 2](Modules-5-2-and-7.md) | [Slides](Modules-5-2-and-7.md#presentation-slides) · [Expanded learning reference](Modules-5-2-and-7.md#expanded-learning-reference--modules-52-and-7) · [Original study guide](Class-Documents/Module-5-2-and-7-Study-Guide-Original.docx) |
| [8 · Network Layer](#module-8--network-layer) | [Study guide](#study-guide-questions) · [Reflection](#reflection) |

## Module 8 · Network Layer

### Study Guide Questions

**A.1 Explain the 3 basic characteristics of the Internet Protocol (IP).**

- **Connectionless** — IP sends packets without establishing a connection first.
- **Best effort** — IP does not guarantee packet delivery.
- **Media independent** — IP works over copper, fiber, wireless, and other network media.

**A.2 Define the significant IPv4 header fields.**

| Field | Purpose |
| --- | --- |
| Version | The 4-bit value `0100` identifies IPv4. |
| Differentiated Services | The 8-bit field contains six DSCP bits for traffic classification and two ECN bits for congestion notification. |
| Time to Live (TTL) | Each forwarding router reduces TTL by one. At zero the router drops the packet and typically sends ICMP Time Exceeded to the source. |
| Protocol | Identifies the payload protocol, such as ICMP (`1`), TCP (`6`), or UDP (`17`). |
| Header Checksum | Detects errors in the IPv4 header. Routers recalculate it after changing TTL. |
| Source IPv4 address | The 32-bit unicast address of the sender. |
| Destination IPv4 address | The 32-bit unicast, multicast, or broadcast address of the destination. |

**A.3 Explain the 3 major issues with IPv4.**

- **Address depletion** — IPv4 has a limited supply of public addresses.
- **Reduced end-to-end connectivity** — NAT lets multiple hosts share a public address but hides their individual internal addresses, which can complicate direct connections.
- **Greater network complexity** — NAT adds translation and state, which can make networks harder to troubleshoot.

**A.4 In your own words, explain what IPv6 is.**

IPv6 (Internet Protocol version 6) is a newer version of the Internet Protocol that allows devices to communicate over a network. It was created because IPv4 was running out of available IP addresses. IPv6 uses 128-bit addresses instead of IPv4's 32-bit addresses, which means it can support a much larger number of devices. It also improves how networks handle addressing and routing, helping the internet continue to grow as more devices connect.

**A.5 Explain the 3 destinations a host can forward data to.**

- **Itself** — Use the loopback address, `127.0.0.1` for IPv4 or `::1` for IPv6, to test the local TCP/IP stack.
- **Local host** — Send directly to another host on the same network.
- **Remote host** — Send the packet to the default gateway for forwarding to another network.

**A.6 Module 8 changes the definition of "default gateway" for us a little bit. What new information is added to our understanding of how we identify a default gateway?**

Module 8 explains that a default gateway is not always identified by an IPv4 address. With IPv6, devices can use the router's link-local IPv6 address as their default gateway. This address allows devices to communicate with the router on their local network so they can send information to other networks. We also learned that devices can automatically discover their default gateway through Router Advertisement messages instead of always having to configure it manually.

**A.7 Take your best shot at this one, it's not the reading. What 3 things make up a device's IP Configurations? (Hint: think of the Windows TCP/IP settings screen)**

The three main things that make up a device's IP configuration are: 1. IP Address - Identifies the device on the network. 2. Subnet Mask - Determines which part of the IP address identifies the network and which part identifies the device. 3. Default Gateway - The router address that allows the device to communicate with other networks, including the internet.

**A.8 Which address does a router use to make routing decisions?**

Destination IP address

**A.9 How does the router use its routing table to make packet forwarding decisions?**

A router looks at the packet's destination IP address and compares it to the networks listed in its routing table. It chooses the most specific matching route to determine where to send the packet next. If it can't find a matching route, it uses a default route if one is available. Otherwise, it drops the packet.

**A.10 What type of route entries make up a router's routing table?**

A router's routing table is made up of three main types of routes: 1. Directly Connected Routes - Networks that are connected directly to the router's interfaces. 2. Remote Routes - Networks that the router learns about through static routes or dynamic routing protocols. 3. Default Route - A route the router uses when it doesn't have a more specific route to the destination network.

**A.11 Please explain the difference between a Static Route and a Dynamic Route?**

A static route is manually configured by a network administrator and stays the same unless someone changes it. A dynamic route is automatically learned and updated by routers using routing protocols. Static routes are useful for smaller, simpler networks, while dynamic routes are better for larger networks because they can automatically adjust when the network changes.

**A.12 What type of route sources could you expect to find in a router's routing table?**

A router's routing table can contain routes from directly connected networks, static routes, and dynamic routing protocols. Directly connected routes come from networks attached to the router, static routes are manually configured by an administrator, and dynamic routes are learned automatically through routing protocols like OSPF, RIP, or EIGRP.

### Reflection

**B.1 What is one thing that you learned from module 8?**

One thing I learned from Module 8 is how routers use routing tables to determine where to send data. I learned that routers look at the destination IP address and use the routing table to find the best path for the packet. I also learned that routes can be configured manually or learned automatically through routing protocols.

**B.2 What do you think the most important thing from this module was?**

I think the most important thing from Module 8 was understanding how routers use routing tables to direct traffic between networks. Without proper routing, devices wouldn't be able to communicate with devices on other networks or access the internet. Understanding how routers choose the best path for data is important for setting up and troubleshooting networks.

## `no ip domain-lookup`

[Open the command guide](No-IP-Domain-Lookup.md)

## Things I Learned

- Git tracks changes to files.
- GitHub stores my repository online.
- **SSH keys** keep my account secure.
