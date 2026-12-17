# Lab 4 – Network Expansion & DHCP Troubleshooting

## Overview

Expanded the existing Cisco Packet Tracer network by adding a third department (IT) using VLAN 30. Configured switch ports, router subinterfaces, 802.1Q trunking, and DHCP to provide automatic IP addressing.

## Network Configuration

- Administration – VLAN 10
- Operations – VLAN 20
- IT – VLAN 30
- IT Network: 192.168.30.0/24
- IT Gateway: 192.168.30.1
- IT Printer: 192.168.30.10
- DHCP clients: 192.168.30.11+

## Commands & Configuration

### 1. Create VLAN 30

```cisco
vlan 30
name IT
```

Creates and names the IT department VLAN.

### 2. Assign Switch Ports

```cisco
interface range fa0/7-9
switchport mode access
switchport access vlan 30
```

Assigns switch ports Fa0/7–Fa0/9 to VLAN 30.

### 3. Configure Trunking

```cisco
interface gigabitEthernet 0/1
switchport mode trunk
switchport trunk allowed vlan 10,20,30
```

Allows all three department VLANs to communicate with the router over the trunk.

### 4. Configure Router Subinterface

```cisco
interface gigabitEthernet 0/0.30
encapsulation dot1Q 30
ip address 192.168.30.1 255.255.255.0
```

Creates the VLAN 30 gateway and associates the subinterface with VLAN 30 using 802.1Q tagging.

### 5. Configure DHCP

```cisco
ip dhcp excluded-address 192.168.30.1 192.168.30.10

ip dhcp pool IT
network 192.168.30.0 255.255.255.0
default-router 192.168.30.1
dns-server 8.8.8.8
```

Creates a DHCP pool for IT and reserves addresses for the gateway and printer.

## Troubleshooting – DHCP Failure

PC1 initially failed to obtain an IP address through DHCP.

**Issue 1: Missing 802.1Q Encapsulation**

The router subinterface was missing its VLAN encapsulation configuration.

Resolution:

```cisco
encapsulation dot1Q 30
```

This associates the router subinterface with VLAN 30.

**Issue 2: VLAN 30 Missing From Trunk**

The switch trunk was only allowing VLANs 10 and 20.

Identified using:

```cisco
show interfaces trunk
```

Resolution:

```cisco
switchport trunk allowed vlan 10,20,30
```

This allowed VLAN 30 traffic to pass between the switch and router.

**Verification:**

```cisco
show vlan brief
show interfaces trunk
show ip interface brief
show ip dhcp pool
show ip dhcp binding
```

PC1 successfully obtained a DHCP address after correcting the configuration.

## Skills Learned

VLAN configuration, 802.1Q trunking, DHCP, router-on-a-stick, inter-VLAN routing, Cisco IOS commands, and Layer 2/Layer 3 network troubleshooting.
