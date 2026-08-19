# Linux & Networking Basics

## Objective

The objective of this practical session was to understand basic Linux system information, network interfaces, IPv4 addressing, routing, ARP/neighbour information, and gateway connectivity.

## Environment

* Kali Linux
* VMware
* Network Interface: `eth0`

## Commands Practiced

```bash
whoami
hostname
uname -a
pwd
ls -la
ip addr
ip -4 addr
ip route
ip neigh
ping -c 4 192.168.21.2
```

---

## 1. System Identification

### Commands

```bash
whoami
hostname
uname -a
pwd
ls -la
```

### Purpose

These commands were used to identify the current user, hostname, Linux kernel/system information, current working directory, and directory contents.

### Evidence

<img width="653" height="252" alt="01-system-information" src="https://github.com/user-attachments/assets/aa51c72c-d0c4-41fe-a296-2f99dc4d55b9" />


---

## 2. IPv4 Address & Network Interface

### Command

```bash
ip -4 addr
```

### Key Observations

Main network interface:

```text
eth0
```

IPv4 address:

```text
192.168.21.129/24
```

Loopback interface:

```text
127.0.0.1/8
```

Docker virtual interface:

```text
172.17.0.1/16
```

The `/24` prefix corresponds to the subnet mask:

```text
255.255.255.0
```

### Evidence

<img width="656" height="282" alt="02-ip-address png" src="https://github.com/user-attachments/assets/ea689d36-4878-465a-b528-55810f90458c" />


---

## 3. Routing & Default Gateway

### Command

```bash
ip route
```

### Key Observations

Default gateway:

```text
192.168.21.2
```

Local network:

```text
192.168.21.0/24
```

Main interface:

```text
eth0
```

### Evidence

<img width="670" height="118" alt="03-routing-table png" src="https://github.com/user-attachments/assets/ac4f20b9-ad11-46b0-922c-33b77f360b84" />


---

## 4. ARP / Network Neighbours

### Command

```bash
ip neigh
```

### Key Observations

The neighbour table showed known local devices along with their MAC addresses.

Gateway entry:

```text
192.168.21.2
```

Gateway MAC address observed:

```text
00:50:56:f3:32:d4
```

Another local neighbour:

```text
192.168.21.254
```

### Evidence

<img width="496" height="98" alt="04-arp-neighbors" src="https://github.com/user-attachments/assets/c5b918f4-f72e-4e8f-ab8a-ed115cc9b461" />


---

## 5. Gateway Connectivity

### Command

```bash
ping -c 4 192.168.21.2
```

### Result

```text
4 packets transmitted
4 received
0% packet loss
```

The default gateway was successfully reachable.

The test used ICMP echo requests and replies to verify network connectivity.

### Evidence

<img width="506" height="211" alt="05-gateway-ping" src="https://github.com/user-attachments/assets/d40e27bc-02c3-49a8-93b2-e66eb9d51e16" />


---

## What I Learned

* How to identify basic Linux system information.
* How to identify network interfaces.
* How to identify an IPv4 address.
* What a `/24` network prefix means.
* How to identify a default gateway.
* How to read the Linux routing table.
* How to view ARP/neighbour information.
* How IP addresses are associated with MAC addresses on the local network.
* How `ping` uses ICMP to test connectivity.
* The difference between a local network, default gateway, and external network.

## Practical Takeaway

A penetration tester needs to understand the network before performing enumeration or exploitation. Identifying the local IP, subnet, gateway, interfaces, and neighbouring devices is part of building that foundation.

## Next Topic

DNS, TCP/UDP, ports, and practical network troubleshooting.
