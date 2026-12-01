
# Networking Fundamentals for SOC Analysts

This document covers basic networking concepts and commands that are useful for SOC analysts.

## 1. What Is an IP Address?

An IP address is a unique logical address assigned to a device on a network.

There are two main versions:

- IPv4: Example: `192.168.1.10`
- IPv6: Example: `2001:db8::1`

## 2. Private and Public IP Addresses

### Private IP Addresses

Private IP addresses are used inside local networks.

Common private IPv4 ranges:

| Range | Address Space |
|---|---|
| Class A | `10.0.0.0/8` |
| Class B | `172.16.0.0/12` |
| Class C | `192.168.0.0/16` |

### Public IP Addresses

Public IP addresses are used for communication over the internet and are globally routable.

## 3. Common Network Protocols

| Protocol | Port | Description |
|---|---:|---|
| HTTP | 80 | Web communication |
| HTTPS | 443 | Encrypted web communication |
| DNS | 53 | Domain name resolution |
| SSH | 22 | Secure remote access |
| FTP | 21 | File transfer |
| SMTP | 25 | Email transmission |
| RDP | 3389 | Remote Desktop Protocol |
| DHCP | 67/68 | Automatic IP configuration |

Note: These are standard ports; services can also use non-standard ports.

## 4. Important Networking Concepts

### TCP
TCP is a connection-oriented protocol that provides reliable data delivery.

### UDP
UDP is a connectionless protocol with lower overhead and no built-in delivery guarantee.

### DNS
DNS translates domain names into IP addresses.

### DHCP
DHCP automatically assigns network configuration to devices.

### NAT
Network Address Translation allows multiple devices to share a public IP address.

### Default Gateway
A default gateway forwards traffic to destinations outside the local network.

## 5. Useful Linux Networking Commands

| Command | Description |
|---|---|
| `ip addr` | Display network interfaces |
| `ip route` | Display routing information |
| `ping -c 4 8.8.8.8` | Test connectivity |
| `ss -tuln` | Show listening ports |
| `traceroute example.com` | Display the network path to a destination |
| `dig example.com` | Query DNS records |
| `nslookup example.com` | Resolve domain names |
| `hostname -I` | Display local IP addresses |

## 6. Network Analysis with Wireshark

Wireshark is a network protocol analyzer used to capture and inspect network traffic.

SOC analysts use Wireshark to:

- Investigate suspicious network connections.
- Examine DNS requests.
- Analyze TCP communication.
- Identify unusual traffic patterns.
- Investigate possible data transfer anomalies.

Official website: https://www.wireshark.org/

## 7. What Should a SOC Analyst Look For?

During basic network investigations, analysts should pay attention to:

- Connections to unexpected external IP addresses.
- Unusual destination ports.
- Repeated connection attempts.
- Unexpected DNS queries.
- Unusual outbound traffic.
- Connections to unknown services.

## References

- Cloudflare Learning Center: https://www.cloudflare.com/learning/
- Wireshark Documentation: https://www.wireshark.org/docs/

---

**Author:** MJFarajy

**Project:** SOC-Analyst-Notes
