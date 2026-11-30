# Cisco IOS Switch and Router Configuration Commands

Replace values in `<angle brackets>` with the values given in the task. Type commands without the IOS prompt.

## 1. Basic setup and console access

Start at `Switch>` on each switch.

```text
enable
configure terminal
hostname <switch-name>
no ip domain-lookup
enable secret <privileged-password>
line console 0
password <console-password>
login
exit
service password-encryption
banner motd #Authorized access only.#
end
```

- Use the exact banner text if one is provided. The `#` characters mark the beginning and end of the message.
- If the lab explicitly asks for the legacy password as well, enter `enable password <legacy-password>` at `(config)#`. When both are set, IOS uses `enable secret` for privileged EXEC access.
- If IOS rejects `no ip domain-lookup`, use `no ip domain lookup` at `(config)#`.

## 2. Assign the switch management IP address

Start at the privileged EXEC prompt, such as `S1#`. Use the VLAN, IP address, and subnet mask specified in the task.

```text
configure terminal
interface vlan <vlan-id>
ip address <switch-ip> <subnet-mask>
no shutdown
end
```

For the class connectivity lab, the management interface is VLAN 1.

| Switch | Interface command | Address command |
| --- | --- | --- |
| S1 | `interface vlan 1` | `ip address 192.168.1.253 255.255.255.0` |
| S2 | `interface vlan 1` | `ip address 192.168.1.254 255.255.255.0` |

### Set the switch default gateway

On a Layer 2 switch, use the IP address of the router interface on the same VLAN and subnet as the switch's management IP. The switch uses this gateway for its own management traffic to remote networks, such as replies to a Telnet session from another subnet.

Start at the privileged EXEC prompt, such as `S1#`.

```text
configure terminal
ip default-gateway <router-interface-ip>
end
show running-config
ping <router-interface-ip>
copy running-config startup-config
```

In the running configuration, confirm the `ip default-gateway` line. The ping checks that the router is reachable on the local subnet. To verify the gateway is forwarding management traffic, also ping a known reachable IP on another subnet when your lab provides one. Press Enter to accept the default filename when saving.

**Example:** If S1 and S2 use `192.168.1.253/24` and `192.168.1.254/24` and the router interface on VLAN 1 is `192.168.1.1/24`, enter `ip default-gateway 192.168.1.1` on both switches. This is a separate example from the connectivity lab where PC1 already uses `192.168.1.1`.

## 3. Verify, test, and save

Run these commands from the `#` prompt.

| Command | What to check |
| --- | --- |
| `show running-config` | Active hostname, passwords, banner, and interface settings |
| `show ip interface brief` | Management IP and interface status. Look for `up/up` on the management VLAN. |
| `show interfaces vlan <vlan-id>` | Detailed status for the management interface |
| `show vlan brief` | VLANs and access-port assignments |
| `show mac address-table` | MAC addresses the switch learned after traffic passes |
| `ping <destination-ip>` | IP connectivity to a PC or the other switch |
| `copy running-config startup-config` | Save the current configuration. Press Enter to accept the default destination filename. |
| `show startup-config` | Confirm the saved settings in NVRAM |

From S1, use `ping 192.168.1.254` to test S2 in the class lab. If the first ping loses a packet, retry after ARP has had time to resolve. If the VLAN interface stays down, check that the VLAN exists and has at least one active Layer 2 port carrying it.

From the console, `exit` at the `#` prompt ends the session. Reopen it to test the console password, then enter `enable` to test the privileged password.

## IOS prompt and shortcut reference

| Prompt or shortcut | Use |
| --- | --- |
| `Switch>` | User EXEC. Enter `enable` to reach privileged EXEC. |
| `Switch#` | Privileged EXEC. Enter `configure terminal` to make changes. |
| `Switch(config)#` | Global configuration. Set hostname, passwords, banner, and gateway here. |
| `Switch(config-line)#` | Line configuration. Set the console `password` and `login` here. |
| `Switch(config-if)#` | Interface configuration. Set the management IP and enter `no shutdown` here. |
| `exit` | Go back one level from a configuration prompt. |
| `end` or Ctrl+Z | Return to privileged EXEC from configuration mode. |
| `?` | Show valid commands or arguments at the current prompt. |
| `conf t`, `show run`, `copy run start` | Short forms for configuring, reviewing, and saving. |

## 4. Router setup and Telnet access over VTY

Start from the router console. Use the interface, IP address, mask, and credentials assigned in your lab. VTY lines are the virtual terminal lines used for remote CLI sessions.

### Configure the router and its LAN interface

```text
enable
configure terminal
hostname R1
no ip domain-lookup
enable secret <privileged-password>
line console 0
password <console-password>
login
exit
service password-encryption
banner motd #Authorized access only.#
interface <lan-interface>
description LAN connection
ip address <router-ip> <subnet-mask>
no shutdown
exit
```

Use `show ip interface brief` to identify interface names, such as `GigabitEthernet0/0` or `GigabitEthernet0/0/0`. Repeat the interface commands for each routed port the lab requires. Set the PC's default gateway to the address of the router interface on its LAN.

### Enable Telnet on the VTY lines

Continue from `R1(config)#`. The same commands also work on a switch.

```text
line vty 0 4
password <vty-password>
login
transport input telnet
end
```

- `password` sets the VTY password; `login` requires it when connecting.
- `transport input telnet` permits Telnet connections.
- Use `line vty ?` to check the supported range. If lines 5–15 exist, configure them the same way if required by the lab.
- Telnet uses TCP port 23 and sends traffic without encryption. Use it for the classroom lab.

### Verify Telnet and save

On the router or switch:

```text
show ip interface brief
show running-config
copy running-config startup-config
```

From a Packet Tracer PC's Command Prompt:

```text
ping <device-ip>
telnet <device-ip>
```

Use the router interface IP or switch management VLAN IP. Enter the VTY password when prompted, then use `enable` and the privileged password to enter privileged EXEC mode. Use `exit` to disconnect.

## 5. Complete router configuration example

Replace all placeholders with the assigned lab values.

```text
enable
configure terminal
hostname R1
no ip domain-lookup
enable secret <privileged-password>
line console 0
password <console-password>
login
exit
line vty 0 4
password <vty-password>
login
transport input telnet
exit
service password-encryption
banner motd #Authorized access only.#
interface <lan-interface>
ip address <router-ip> <subnet-mask>
no shutdown
end
show ip interface brief
copy running-config startup-config
```
