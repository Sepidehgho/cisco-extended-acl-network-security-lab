# cisco-extended-acl-network-security-lab
Cisco Packet Tracer lab demonstrating network traffic filtering with Extended Access Control Lists (ACLs), HTTP/HTTPS access restrictions, DNS resolution, and inter-subnet communication.
# Cisco Extended ACL Network Security Lab

## Project Overview

This project demonstrates the implementation of **Extended Access Control Lists (ACLs)** in a Cisco network using Cisco Packet Tracer.

The network is divided into three subnets containing internal web servers, end-user PCs, and external services. A Cisco router provides inter-subnet connectivity and acts as the central point for traffic filtering.

The primary objective is to understand how Extended ACLs can restrict access based on:

- Source IP address
- Destination IP address
- Protocol (TCP, UDP, ICMP)
- TCP destination ports (HTTP and HTTPS)
- Direction of traffic (inbound and outbound)

The lab also demonstrates DNS resolution and the importance of ACL placement.

## Network Topology

The network contains:

- 1 Cisco Router (R1)
- 3 Switches
- 4 Internal Web Servers
- 3 Client PCs
- 1 DNS Server
- 2 External Web Servers

### Network Diagram

_Add the Packet Tracer topology screenshot here._

![Network Topology](images/network-topology.png)

## IP Addressing Scheme

### Router R1

| Interface | IP Address | Connected Network |
|---|---|---|
| GigabitEthernet0/0 | 10.1.1.1/24 | Internal Web Servers |
| GigabitEthernet0/1 | 10.1.2.1/24 | Internal PCs |
| GigabitEthernet0/2 | 8.8.8.1/24 | External Services |

### Internal Web Servers

| Device | IP Address |
|---|---|
| Web Server 1 | 10.1.1.100 |
| Web Server 2 | 10.1.1.101 |
| Web Server 3 | 10.1.1.102 |
| Web Server 4 | 10.1.1.103 |

Default gateway: `10.1.1.1`

### Internal PCs

| Device | IP Address |
|---|---|
| PC1 | 10.1.2.101 |
| PC2 | 10.1.2.102 |
| PC3 | 10.1.2.103 |

Default gateway: `10.1.2.1`

DNS server: `8.8.8.8`

### External Services

| Device | IP Address | Function |
|---|---|---|
| DNS Server | 8.8.8.8 | Domain name resolution |
| Cisco.com Server | 8.8.8.9 | HTTP Web Server |
| Facebook.com Server | 8.8.8.10 | HTTP Web Server |

Default gateway: `8.8.8.1`

## Lab Objectives

### Part 1: Internal Traffic Filtering — ACL 100

Implement an Extended ACL to meet the following security requirements:

1. PC1 (`10.1.2.101`) can access Web Servers 1 and 2 using HTTP and HTTPS.
2. PC1 cannot access Web Servers 3 and 4.
3. PC2 and PC3 cannot access any server in the internal server subnet.
4. Internal PCs are permitted to communicate with other networks.
5. Apply the ACL at the most appropriate interface and direction.

### Part 2: External Traffic Filtering — ACL 101

The second part of the exercise introduces additional requirements:

1. External devices can access internal Web Servers 1 and 2 using HTTP and HTTPS.
2. External devices cannot access the internal PC subnet.
3. DNS resolution and permitted external browsing must continue to function.

This section requires careful consideration of return traffic because Extended ACLs are stateless.

## Extended ACL Configuration

### Example: ACL 100

The following example implements the intended internal access restrictions from the exercise.

```cisco
enable
configure terminal

ip access-list extended 100
 permit tcp host 10.1.2.101 10.1.1.100 0.0.0.1 eq 80
 permit tcp host 10.1.2.101 10.1.1.100 0.0.0.1 eq 443
 deny ip 10.1.2.0 0.0.0.255 10.1.1.0 0.0.0.255
 permit ip 10.1.2.0 0.0.0.255 any
exit

interface gigabitEthernet0/1
 ip access-group 100 in
exit

end
```

**Why use `0.0.0.1`?**

The wildcard mask `0.0.0.1`, together with the destination address `10.1.1.100`, matches two addresses:

- `10.1.1.100` — Web Server 1
- `10.1.1.101` — Web Server 2

This makes it possible to permit access to both servers with one ACE per destination port.

### Explanation of ACL Rules

| Rule | Purpose |
|---|---|
| Permit TCP port 80 | Allow PC1 HTTP access to Web Servers 1 and 2 |
| Permit TCP port 443 | Allow PC1 HTTPS access to Web Servers 1 and 2 |
| Deny internal server subnet | Block other communication from PCs to internal web servers |
| Permit other destinations | Allow PC traffic to other networks |

ACL entries are evaluated in sequential order, and the first matching rule determines the action.

An implicit `deny ip any any` exists at the end of every ACL.

### Why Apply ACL 100 Inbound on Gi0/1?

Extended ACLs are generally placed close to the source of the traffic.

Because the restricted traffic originates from the internal PC subnet, applying ACL 100 inbound on `GigabitEthernet0/1` blocks unauthorized traffic as it enters the router.

## DNS Configuration

The DNS Server uses the following records:

| Domain | Record Type | IP Address |
|---|---|---|
| cisco.com | A | 8.8.8.9 |
| facebook.com | A | 8.8.8.10 |

DNS resolves domain names to IP addresses, allowing PCs to access web services through hostnames rather than numeric IP addresses.

Unlike DHCP broadcast traffic, ordinary DNS requests are sent directly to the configured DNS server and do not require DHCP relay.

## Testing and Verification

### Verify Router Interfaces

```cisco
show ip interface brief
```

All three router interfaces should be operational (`up/up`).

### Verify ACL Configuration

```cisco
show access-lists
show ip interface gigabitEthernet0/1
```

### Verify DNS Resolution

From a PC:

```text
nslookup cisco.com
nslookup facebook.com
```

Expected DNS results:

```text
cisco.com   -> 8.8.8.9
facebook.com -> 8.8.8.10
```

### Internal Access Test Matrix

The following table defines the expected behavior after implementing the intended ACL 100.

| Source | Destination | Protocol | Expected |
|---|---|---|---|
| PC1 | Web Server 1 | HTTP | Allowed |
| PC1 | Web Server 2 | HTTP | Allowed |
| PC1 | Web Server 1 | HTTPS | Allowed |
| PC1 | Web Server 2 | HTTPS | Allowed |
| PC1 | Web Server 3 | HTTP | Blocked |
| PC1 | Web Server 4 | HTTP | Blocked |
| PC2 | Internal Web Servers | HTTP | Blocked |
| PC3 | Internal Web Servers | HTTP | Blocked |
| PC1 | Cisco.com | HTTP | Allowed |
| PC2 | Facebook.com | HTTP | Allowed |

**Note:** HTTPS testing requires the HTTPS service to be enabled and supported on the destination server.

The table represents expected results, not a record of completed tests.

## Important Networking Concepts

### Standard vs Extended ACL

A Standard ACL primarily filters traffic using the source IP address.

An Extended ACL can filter traffic using source and destination IP addresses, protocols, and TCP/UDP port numbers.

### ACL Direction

- **Inbound:** Packets are filtered as they enter a router interface.
- **Outbound:** Packets are filtered before leaving a router interface.

### Implicit Deny

All ACLs end with an implicit deny statement. Required traffic must be explicitly permitted.

### Stateless Filtering

Traditional Cisco ACLs do not automatically track connections.

Return traffic must also be considered when designing ACLs that filter communication in both directions.

## Skills Demonstrated

- Cisco IOS CLI configuration
- IPv4 addressing and subnetting
- Inter-subnet routing
- Extended ACL implementation
- Wildcard mask calculations
- TCP port-based filtering
- ACL placement and direction
- DNS configuration and troubleshooting
- Network access verification
- Security policy validation

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS
- IPv4
- Extended Access Control Lists
- TCP/IP
- DNS
- HTTP / HTTPS

## Conclusion

This lab explores how Extended ACLs can enforce network security policies by controlling which users can access specific internal services.

It highlights the importance of ACL rule order, correct wildcard masks, interface placement, and the handling of return traffic.

The project provides practical experience with traffic filtering and troubleshooting in a multi-subnet Cisco network.

## Project Files

- `extended-acl-lab.pkt` — Cisco Packet Tracer project file
- `images/network-topology.png` — Network topology screenshot
- `README.md` — Project documentation

## Learning Reference

This lab is based on a CCNA ACL practice scenario from the Maktabkhooneh training course and was recreated in Cisco Packet Tracer for hands-on learning.
