# TCP/IP Networking – Practical Reference

## 1. Networking Fundamentals

A computer network is a group of interconnected devices that communicate and exchange data using standardized protocols.

### Key Networking Concepts

| Concept | Description |
|---|---|
| IP Address | Identifies a device logically on a network. |
| MAC Address | Identifies a network interface at Layer 2. |
| Port | Identifies a specific service or application endpoint. |
| Protocol | Defines communication rules between devices. |
| Packet | A unit of data transmitted at the network layer. |
| Frame | A unit of data transmitted at the data link layer. |
| Bandwidth | Maximum data transfer capacity. |
| Latency | Time required for data to travel between endpoints. |
| Throughput | Actual rate of successful data transfer. |

### Network Communication Example

When a user opens a website:

1. The browser requests the website's domain.
2. DNS resolves the domain into an IP address.
3. The device determines how to reach the destination.
4. Data is transmitted using TCP or UDP, depending on the application.
5. IP handles logical addressing and routing.
6. Ethernet or Wi-Fi handles local network transmission.

---

## 2. OSI Model & TCP/IP Model

### OSI Model

| Layer | Name | Main Function | Examples |
|---|---|---|---|
| 7 | Application | Application-level network services | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation and encryption | TLS, encoding |
| 5 | Session | Session management | Session control |
| 4 | Transport | End-to-end communication | TCP, UDP |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, ICMP |
| 2 | Data Link | Local network communication | Ethernet, ARP, VLAN |
| 1 | Physical | Physical transmission | Cables, radio signals |

### TCP/IP Model

| Layer | Protocol Examples |
|---|---|
| Application | HTTP, HTTPS, DNS, SSH, DHCP |
| Transport | TCP, UDP |
| Internet | IPv4, IPv6, ICMP |
| Network Access | Ethernet, Wi-Fi |

### Encapsulation

Data passes through several layers before transmission.

- Application: Data
- Transport: Segment (TCP) or Datagram (UDP)
- Internet: Packet
- Network Access: Frame

At the destination, decapsulation reverses this process.

**Security Relevance:** Understanding these layers helps identify where network problems and security incidents occur.

---

## 3. IP Addressing & Subnetting

An IP address is a logical identifier assigned to a network interface.

### IPv4

IPv4 uses 32-bit addresses.

Example:

`192.168.1.10`

### IPv4 Address Classes

Traditional address classes:

| Class | Range | Default Mask |
|---|---|---|
| A | 1.0.0.0 – 126.255.255.255 | /8 |
| B | 128.0.0.0 – 191.255.255.255 | /16 |
| C | 192.0.0.0 – 223.255.255.255 | /24 |

Modern networks use CIDR instead of relying on traditional address classes.

### Private IPv4 Address Ranges

| Range | CIDR |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

### Important IP Concepts

- Public IP: Routable on the public Internet.
- Private IP: Used inside private networks.
- Static IP: Manually configured or reserved.
- Dynamic IP: Assigned automatically.
- Subnet Mask: Defines the network and host portions.
- CIDR: Represents the network prefix length.
- Default Gateway: Router used to reach other networks.
- Loopback: 127.0.0.1 (IPv4).
- APIPA: 169.254.0.0/16.
- IPv6: Uses 128-bit addresses.

### Example

`192.168.1.10/24`

- Network: 192.168.1.0
- Subnet Mask: 255.255.255.0
- Broadcast: 192.168.1.255
- Usable Host Range: 192.168.1.1 – 192.168.1.254

---

## 4. MAC Address & ARP

### MAC Address

A MAC address is a Layer 2 identifier associated with a network interface.

Example:

`00:1A:2B:3C:4D:5E`

### ARP (Address Resolution Protocol)

ARP resolves an IPv4 address into a MAC address on the local network.

Basic process:

1. A device checks its ARP cache.
2. If the destination MAC is unknown, it broadcasts an ARP request.
3. The device owning the requested IP sends an ARP reply.
4. The sender stores the mapping in its ARP cache.

### Security Relevance

ARP is important when investigating:

- Unexpected ARP changes.
- Duplicate IP addresses.
- Suspicious ARP traffic.
- Potential ARP spoofing or poisoning.

Useful commands:

Windows:
```powershell
arp -a
```

Linux:
```bash
ip neigh
```

---

## 5. TCP Protocol

TCP (Transmission Control Protocol) is a connection-oriented transport protocol.

### Main Characteristics

- Reliable delivery.
- Connection-oriented communication.
- Ordered data transmission.
- Error detection.
- Flow control.
- Congestion control.
- Retransmission of lost data.

### TCP Three-Way Handshake

TCP establishes a connection using three steps:

1. SYN: Client requests a connection.
2. SYN-ACK: Server acknowledges and responds.
3. ACK: Client confirms the connection.

### TCP Connection Termination

TCP normally uses FIN and ACK exchanges to close a connection gracefully.

### Important TCP Flags

| Flag | Meaning |
|---|---|
| SYN | Initiates a connection |
| ACK | Acknowledges received data |
| FIN | Requests connection termination |
| RST | Resets a connection |
| PSH | Requests prompt delivery to the application |
| URG | Indicates urgent data |

**SOC Relevance:** TCP flags and connection patterns can help identify unusual network behavior and investigate connectivity incidents.

---

## 6. UDP Protocol

UDP (User Datagram Protocol) is a connectionless transport protocol.

### Main Characteristics

- No connection establishment.
- No built-in delivery guarantee.
- No built-in retransmission.
- Low protocol overhead.
- Supports broadcast and multicast applications where appropriate.

### Common Uses

- DNS queries.
- DHCP.
- VoIP.
- Real-time streaming.
- NTP.

---

## 7. TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Built-in | No built-in delivery guarantee |
| Ordering | Yes | No |
| Handshake | Yes | No |
| Retransmission | Yes | No |
| Overhead | Higher | Lower |
| Common Uses | HTTPS, SSH, SMTP | DNS, DHCP, NTP |

---

## 8. Common Network Protocols & Ports

| Protocol | Port | Transport | Purpose |
|---|---:|---|---|
| FTP | 20, 21 | TCP | File Transfer |
| SSH | 22 | TCP | Secure Remote Access |
| Telnet | 23 | TCP | Remote Terminal |
| SMTP | 25 | TCP | Email Transmission |
| DNS | 53 | TCP/UDP | Domain Resolution |
| DHCP | 67, 68 | UDP | Dynamic IP Assignment |
| TFTP | 69 | UDP | Simple File Transfer |
| HTTP | 80 | TCP | Web Communication |
| Kerberos | 88 | TCP/UDP | Authentication |
| POP3 | 110 | TCP | Email Retrieval |
| NTP | 123 | UDP | Time Synchronization |
| IMAP | 143 | TCP | Email Access |
| SNMP | 161, 162 | UDP | Network Management |
| LDAP | 389 | TCP/UDP | Directory Services |
| HTTPS | 443 | TCP | Encrypted Web Communication |
| SMB | 445 | TCP | File Sharing |
| SMTPS | 465 | TCP | Secure Email Submission |
| Syslog | 514 | UDP | Log Transmission |
| LDAPS | 636 | TCP | Secure LDAP |
| FTPS | 990 | TCP | Secure FTP |
| IMAPS | 993 | TCP | Secure IMAP |
| POP3S | 995 | TCP | Secure POP3 |
| OpenVPN | 1194 | UDP/TCP | VPN |
| MSSQL | 1433 | TCP | Microsoft SQL Server |
| RDP | 3389 | TCP/UDP | Remote Desktop |
| MySQL | 3306 | TCP | Database Communication |
| PostgreSQL | 5432 | TCP | Database Communication |
| WinRM | 5985, 5986 | TCP | Windows Remote Management |
| Elasticsearch | 9200 | TCP | REST API |
| Prometheus | 9090 | TCP | Monitoring |

**Important:** Ports are conventional defaults. Actual services may use different ports, and seeing a port does not prove which application is running.

---

## 9. DNS (Domain Name System)

DNS translates domain names into IP addresses.

Example:

`google.com → IP Address`

### Common DNS Record Types

| Record | Purpose |
|---|---|
| A | Maps a hostname to an IPv4 address |
| AAAA | Maps a hostname to an IPv6 address |
| CNAME | Creates a canonical alias |
| MX | Specifies mail servers |
| NS | Identifies authoritative name servers |
| TXT | Stores text information |
| PTR | Reverse DNS lookup |
| SOA | Contains zone authority information |

### DNS Resolution Process

1. Client requests a domain.
2. Resolver checks available caches.
3. Resolver performs additional queries if necessary.
4. The result is returned to the client.
5. Client connects to the destination IP.

### Useful Commands

Windows:
```powershell
nslookup example.com
ipconfig /displaydns
```

Linux:
```bash
dig example.com
dig example.com MX
host example.com
```

### Security Relevance

DNS investigations can help identify:

- Suspicious domain lookups.
- Unexpected DNS requests.
- DNS tunneling indicators.
- Connections to suspicious domains.
- Unusual DNS query patterns.

---

## 10. DHCP (Dynamic Host Configuration Protocol)

DHCP automatically assigns network configuration to clients.

### DORA Process

1. Discover: Client searches for a DHCP server.
2. Offer: Server offers an IP configuration.
3. Request: Client requests the offered configuration.
4. Acknowledge: Server confirms the assignment.

### DHCP Typically Provides

- IP Address.
- Subnet Mask.
- Default Gateway.
- DNS Servers.
- Lease Duration.

---

## 11. ICMP (Internet Control Message Protocol)

ICMP is used for network diagnostics and error reporting.

### Common Uses

- Connectivity testing.
- Destination unreachable messages.
- Time exceeded messages.
- Path diagnostics.

### Useful Commands

```powershell
ping 8.8.8.8
tracert example.com
```

Linux:

```bash
ping -c 4 8.8.8.8
traceroute example.com
```

**Security Relevance:** ICMP traffic can help investigate connectivity problems and unusual network activity. Not all ICMP traffic is malicious.

---

## 12. Routing & NAT

### Routing

Routing determines how packets travel between different networks.

Important concepts:

- Routing Table.
- Default Route.
- Static Routing.
- Dynamic Routing.
- Next Hop.
- Routing Protocols.

### Common Routing Protocols

| Protocol | Purpose |
|---|---|
| RIP | Distance-vector routing |
| OSPF | Link-state routing |
| BGP | Inter-domain routing |
| EIGRP | Advanced distance-vector routing |

### NAT (Network Address Translation)

NAT translates IP addresses between networks.

Common types:

- Static NAT.
- Dynamic NAT.
- PAT (Port Address Translation).

**Security Relevance:** NAT affects network visibility and connection tracing. NAT is not a replacement for a firewall.

---

## 13. Network Segmentation & VLANs

Network segmentation divides a network into smaller logical or physical sections.

### VLAN

A VLAN creates a logical Layer 2 network.

Benefits:

- Isolation.
- Reduced broadcast domains.
- Better network organization.
- Improved security boundaries.

### Common Concepts

- Access Port.
- Trunk Port.
- VLAN ID.
- 802.1Q.
- Inter-VLAN Routing.
- Network Segmentation.

**Security Relevance:** Segmentation limits unnecessary communication between systems and can reduce the impact of compromised devices.

---

## 14. Network Security Fundamentals

### Important Security Concepts

| Concept | Description |
|---|---|
| Firewall | Controls network traffic using security rules. |
| IDS | Detects suspicious network activity. |
| IPS | Detects and can block suspicious traffic. |
| VPN | Creates a protected communication tunnel. |
| TLS | Protects data in transit. |
| ACL | Controls traffic based on defined rules. |
| Proxy | Acts as an intermediary for network requests. |
| Network Segmentation | Separates network environments. |
| Zero Trust | Requires continuous verification and explicit access control. |

### Common Network Threats

- ARP Spoofing.
- DNS Spoofing.
- IP Spoofing.
- SYN Flooding.
- Man-in-the-Middle.
- DNS Tunneling.
- Port Scanning.
- Denial of Service (DoS).

### Defensive Measures

- Apply firewall rules.
- Monitor network traffic.
- Use secure protocols.
- Disable unnecessary services.
- Implement network segmentation.
- Monitor DNS activity.
- Maintain accurate network inventories.
- Review firewall and network logs.

---

## 15. Essential Networking Commands

### Windows PowerShell / CMD

| Command | Purpose |
|---|---|
| `ipconfig` | Display IP configuration |
| `ipconfig /all` | Display detailed configuration |
| `ipconfig /flushdns` | Clear DNS resolver cache |
| `ipconfig /displaydns` | Display DNS cache |
| `ping` | Test connectivity |
| `tracert` | Trace network path |
| `nslookup` | Query DNS |
| `arp -a` | Display ARP cache |
| `route print` | Display routing table |
| `netstat -ano` | Display network connections and PIDs |
| `Get-NetIPConfiguration` | Display IP configuration |
| `Get-NetTCPConnection` | Display TCP connections |
| `Get-NetRoute` | Display routing information |
| `Test-NetConnection` | Test connectivity to a host and port |
| `Get-DnsClientCache` | Display DNS cache |

### Linux

| Command | Purpose |
|---|---|
| `ip addr` | Display IP addresses |
| `ip link` | Display interfaces |
| `ip route` | Display routing table |
| `ip neigh` | Display neighbor cache |
| `ping` | Test connectivity |
| `traceroute` | Trace network path |
| `ss -tulnp` | Display listening sockets |
| `ss -ant` | Display TCP connections |
| `dig` | Perform DNS queries |
| `nslookup` | Query DNS |
| `curl -I` | Inspect HTTP response headers |
| `tcpdump` | Capture network traffic |
| `hostname -I` | Display IP addresses |

---

## 16. Packet Analysis

Packet analysis is the process of inspecting network traffic to understand communication between devices.

### Important Tools

- Wireshark.
- TShark.
- tcpdump.

### Useful Wireshark Display Filters

| Filter | Purpose |
|---|---|
| `ip.addr == 192.168.1.10` | Traffic involving an IP |
| `ip.src == 192.168.1.10` | Traffic from a source IP |
| `ip.dst == 192.168.1.10` | Traffic to a destination IP |
| `tcp` | TCP traffic |
| `udp` | UDP traffic |
| `dns` | DNS traffic |
| `http` | HTTP traffic |
| `tls` | TLS traffic |
| `icmp` | ICMP traffic |
| `tcp.port == 443` | TCP traffic using port 443 |
| `tcp.flags.syn == 1` | TCP packets with SYN set |
| `tcp.flags.reset == 1` | TCP packets with RST set |
| `dns.qry.name` | DNS query name field |

### Useful tcpdump Commands

```bash
sudo tcpdump -i eth0
sudo tcpdump -i eth0 -n
sudo tcpdump -i eth0 port 53
sudo tcpdump -i eth0 host 192.168.1.10
sudo tcpdump -i eth0 -w capture.pcap
sudo tcpdump -r capture.pcap
```

---

## 17. Networking in SOC Operations

Networking knowledge is essential for Security Operations Center analysts.

### What Should a SOC Analyst Understand?

1. Source IP and destination IP.
2. Source port and destination port.
3. Protocol identification.
4. Connection direction.
5. DNS queries.
6. Unusual outbound connections.
7. Unexpected listening services.
8. Firewall allow and deny events.
9. Network traffic anomalies.
10. Communication between internal and external systems.

### Important Investigation Questions

- Which device initiated the connection?
- What is the destination IP?
- Which port was accessed?
- Which protocol was used?
- Was the connection allowed or blocked?
- Is the destination expected?
- Does the activity match normal behavior?
- Are there related endpoint or authentication events?

### Important SOC Tools

| Tool | Role |
|---|---|
| Wireshark | Packet analysis |
| Zeek | Network security monitoring |
| Suricata | Network IDS/IPS |
| Snort | Network intrusion detection |
| Splunk | Log analysis and SIEM |
| Wazuh | Security monitoring |
| Elastic Stack | Log collection and analysis |

---

## 18. Troubleshooting Methodology

When a network connection fails, investigate systematically.

### Recommended Workflow

**Step 1 – Check Network Configuration**

```powershell
ipconfig /all
```

**Step 2 – Test Local Connectivity**

```powershell
ping 127.0.0.1
```

**Step 3 – Check Default Gateway**

```powershell
ping 192.168.1.1
```

**Step 4 – Test External IP Connectivity**

```powershell
ping 8.8.8.8
```

**Step 5 – Test DNS Resolution**

```powershell
nslookup example.com
```

**Step 6 – Check Routing**

```powershell
route print
tracert example.com
```

**Step 7 – Check Specific Ports**

```powershell
Test-NetConnection example.com -Port 443
```

Note: A failed ping does not necessarily mean a service is unavailable. ICMP may be filtered.

---

## 19. Practical Scenarios

### Scenario 1 – DNS Resolution Failure

**Situation:** A user can access a website using its IP address but not its domain name.

Investigate:

- DNS server configuration.
- DNS resolution.
- DNS cache.
- DNS connectivity.

Useful commands:

```powershell
ipconfig /all
nslookup example.com
ipconfig /flushdns
```

### Scenario 2 – Unexpected Outbound Connection

**Situation:** An endpoint communicates with an unfamiliar external IP.

Investigate:

- Source IP.
- Destination IP.
- Destination port.
- Protocol.
- Connection timestamp.
- Process responsible for the connection.
- Related firewall and endpoint logs.

### Scenario 3 – Service Not Accessible

**Situation:** A server is reachable, but its web application is unavailable.

Investigate:

- Service status.
- Listening ports.
- Firewall rules.
- Application logs.
- Network connectivity.

Useful commands:

```powershell
Test-NetConnection 192.168.1.20 -Port 443
netstat -ano
```

### Scenario 4 – Suspicious DNS Activity

**Situation:** An endpoint generates unusual DNS queries.

Investigate:

- Query frequency.
- Domain characteristics.
- DNS record types.
- Destination DNS resolver.
- Related endpoint activity.
- Historical DNS patterns.

---

## 20. Quick Reference

### Essential Concepts to Remember

- IP = Logical addressing.
- MAC = Layer 2 interface identifier.
- ARP = IPv4-to-MAC resolution on a local network.
- TCP = Reliable, connection-oriented transport.
- UDP = Connectionless transport.
- DNS = Domain name resolution.
- DHCP = Automatic network configuration.
- ICMP = Network diagnostics and error reporting.
- NAT = Address translation.
- VLAN = Logical Layer 2 segmentation.
- Firewall = Traffic access control.
- IDS = Intrusion detection.
- IPS = Intrusion prevention.
- VPN = Protected network tunnel.
- TLS = Transport encryption.

### Recommended Learning Priorities

1. Understand TCP/IP and OSI models.
2. Master IPv4 addressing and subnetting.
3. Understand TCP, UDP and common ports.
4. Learn DNS, DHCP, ARP and ICMP.
5. Practice routing and VLAN concepts.
6. Become comfortable with Windows and Linux networking commands.
7. Analyze packets using Wireshark.
8. Understand network logs from a SOC perspective.

---

## References

- [RFC 791 – Internet Protocol](https://www.rfc-editor.org/rfc/rfc791)
- [RFC 793 – Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc793)
- [RFC 768 – User Datagram Protocol](https://www.rfc-editor.org/rfc/rfc768)
- [RFC 826 – Address Resolution Protocol](https://www.rfc-editor.org/rfc/rfc826)
- [RFC 1035 – Domain Names](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 2131 – DHCP](https://www.rfc-editor.org/rfc/rfc2131)
- [Wireshark Documentation](https://www.wireshark.org/docs/)
- [Cloudflare Learning Center](https://www.cloudflare.com/learning/)
- [Cisco Networking Resources](https://www.cisco.com/)

---

**Purpose:** This document serves as a practical networking reference for cybersecurity, SOC operations, network troubleshooting, and infrastructure security.
