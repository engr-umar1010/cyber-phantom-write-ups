# Nmap (Network Mapper) – Basic Commands and Scan Techniques

## 1. Introduction to Nmap
Nmap (Network Mapper) is an open-source tool used for network discovery, exploration, and security auditing.

It helps security professionals gather information about network-connected devices and systems, including:
- Active hosts. 
- Open, closed, and filtered ports. 
- Running network services. 
- Service names and versions. 
- Operating systems and possible versions. 
- Network filtering and firewall behavior. 

Nmap supports different scanning techniques, allowing security professionals to examine network services and understand the exposed attack surface.

**Official Website:** [https://nmap.org/](https://nmap.org/)  
**Official Documentation:** [https://nmap.org/book/man.html](https://nmap.org/book/man.html)  

---
## 2. Basic Commands and Flags

### 2.1 Check Nmap Version
Displays the installed Nmap version and related build information.
```
nmap --version
```

**Purpose:** Verify the installed Nmap version.

### 2.2 Open Nmap Manual Page
Displays the manual page containing Nmap commands, options, and usage details.
```
man nmap
```

**Purpose:** Learn about Nmap options and their usage directly from its manual.

### 2.3 Verbosity Levels
Verbosity controls how much information Nmap displays while a scan is running.
```
nmap -v <TARGET>
nmap -vv <TARGET>
nmap -v3 <TARGET>
```

| Option | Description                    |
| ------ | ------------------------------ |
| `-v`   | Increases output verbosity.    |
| `-vv`  | Provides more detailed output. |
| `-v3`  | Sets verbosity to level 3.     |

**Important:** In the lecture notation `-v1|2|3`, the vertical bar represents alternatives. It is not typed literally. Nmap supports verbosity levels through `-v` and an optional numeric level.

### 2.4 Basic Scan with Verbosity
```
nmap -v <TARGET>
```

```
nmap -vv <TARGET>
```

```
nmap -v3 <TARGET>
```

**Purpose:** Display progressively more scan information.

### 2.5 Service Version Detection
```
nmap -sV <TARGET>
```

**Purpose:** Attempts to identify services and their versions running on discovered ports.

Example information:
- Service name. 
- Application name. 
- Version details. 
- Additional service identification information.
 
### 2.6 Scan a Specific Port
```
nmap -p <PORT_NUMBER> <TARGET>
```

**Purpose:** Scans a particular port on the target.

Example:
```
nmap -p 80 <TARGET>
```

This checks port 80 on the specified target.

---
## 3. Nmap Scan Techniques
Nmap provides several port-scanning techniques. This lesson covers six important techniques.

### 3.1 TCP SYN Scan (`-sS`)

**Command:**
```
nmap -sS <TARGET>
```

**Full Name:** TCP SYN Scan

**Description:**
TCP SYN Scan is commonly called a half-open scan or stealth scan. It sends TCP SYN packets to target ports and analyses the responses without completing the normal TCP three-way handshake.

**Purpose:**
- Identify open TCP ports. 
- Determine port states. 
- Reduce the amount of connection establishment compared with a TCP Connect Scan.
 
**Technical Notes:**
- SYN/ACK generally indicates an open port. 
- RST generally indicates a closed port. 
- No response or certain ICMP errors may indicate a filtered port. 
- Usually requires raw-packet privileges.
---
### 3.2 TCP Connect Scan (`-sT`)

**Command:**
```
nmap -sT <TARGET>
```

**Full Name:** TCP Connect Scan

**Description:**
TCP Connect Scan uses the operating system's `connect()` system call to establish a normal TCP connection with the target port.

It completes the TCP three-way handshake when the port is open.

**Purpose:**
- Identify open TCP ports. 
- Scan systems where raw-packet scanning privileges are unavailable.
 
**Technical Notes:**
- Usually easier to detect and log than a SYN Scan. 
- Does not require raw-packet privileges. 
- Can create fully established connections with target services.
---
### 3.3 UDP Scan (`-sU`)

**Command:**
```
nmap -sU <TARGET>
```

**Full Name:** UDP Scan

**Description:**
UDP Scan checks UDP ports to determine whether services are accessible through the User Datagram Protocol.

Unlike TCP, UDP does not establish a connection using a three-way handshake.

**Purpose:**
- Identify open UDP ports. 
- Discover UDP-based services. 
- Examine UDP network exposure. 

**Technical Notes:**
- A UDP response generally indicates an open port. 
- An ICMP Port Unreachable response generally indicates a closed port. 
- No response often results in an `open|filtered` classification. 
- UDP scanning can be slow because of response timeouts and rate limiting. 
---
### 3.4 TCP ACK Scan (`-sA`)

**Command:**
```
nmap -sA <TARGET>
```

**Full Name:** TCP ACK Scan

**Description:**
TCP ACK Scan sends TCP packets with the ACK flag set to examine how network devices and firewalls handle the packets.

**Purpose:**
- Help identify firewall filtering rules. 
- Examine whether ports are filtered or unfiltered. 
- Study network filtering behaviour. 

**Technical Notes:**
This scan does not directly determine whether a port is open or closed.

Common results:

|Response|Port State|
|---|---|
|RST response|Unfiltered|
|No response or certain ICMP errors|Filtered|

---
### 3.5 TCP Window Scan (`-sW`)

**Command:**
```
nmap -sW <TARGET>
```

**Full Name:** TCP Window Scan

**Description:**
TCP Window Scan is similar to TCP ACK Scan but examines the TCP Window field in returned RST packets.

Some operating systems use different TCP window sizes for open and closed ports.

**Purpose:**
- Help distinguish open and closed ports on certain systems. 
- Examine network filtering behaviour.
 
**Technical Notes:**
- Results depend on the target operating system and its TCP implementation. 
- Many modern systems do not provide useful window-size differences. 
- Results can be unreliable. 
---
### 3.6 TCP Maimon Scan (`-sM`)

**Command:**
```
nmap -sM <TARGET>
```

**Full Name:** TCP Maimon Scan

**Description:**
TCP Maimon Scan sends TCP FIN/ACK probes to target ports and analyses their responses.

It is based on historical differences in how certain operating systems respond to these packets.

**Purpose:**
- Examine TCP port responses. 
- Identify possible differences in port behaviour on some systems.
 
**Technical Notes:**
- Its behaviour depends on the target TCP/IP implementation. 
- It may not provide useful results against modern systems. 
- It is a specialized scanning technique rather than a general-purpose replacement for SYN or Connect scans.
 ---
## 4. Comparison of Nmap Scan Techniques

|Scan Technique|Command|Main Purpose|
|---|---|---|
|TCP SYN Scan|`-sS`|Identify TCP port states using SYN probes.|
|TCP Connect Scan|`-sT`|Identify TCP port states using full connections.|
|UDP Scan|`-sU`|Examine UDP ports and services.|
|TCP ACK Scan|`-sA`|Examine firewall filtering behaviour.|
|TCP Window Scan|`-sW`|Examine TCP window responses and filtering.|
|TCP Maimon Scan|`-sM`|Examine responses to FIN/ACK probes.|
### Important Technical Distinction
Not all six techniques have the same purpose.
- **SYN and Connect Scans:** Commonly used to identify TCP port states. 
- **UDP Scan:** Used to examine UDP port states. 
- **ACK Scan:** Primarily examines firewall filtering behaviour. 
- **Window Scan:** Uses TCP window response differences to examine port behaviour. 
- **Maimon Scan:** Uses FIN/ACK probes to examine TCP responses. 

An ACK Scan result of `unfiltered` does not mean that the port is open.

---
## 5. Important Nmap Port States
Nmap commonly reports six port states:

|State|Meaning|
|---|---|
|`open`|An application is accepting connections or packets on the port.|
|`closed`|The port is accessible, but no application is listening on it.|
|`filtered`|Nmap cannot determine whether the port is open because packet filtering prevents a clear result.|
|`unfiltered`|The port is accessible to the probe, but its open or closed state is not determined.|
|`open|filtered`|Nmap cannot determine whether the port is open or filtered.|
|`closed|filtered`|Nmap cannot determine whether the port is closed or filtered. This state is used by the IP ID idle scan.|

Understanding port states is essential when analysing Nmap scan results.

---
## 6. Authorization and Safe Usage
Nmap sends network traffic to target systems. Before scanning:
- Obtain permission from the asset owner. 
- Confirm the target is within the authorized scope. 
- Follow the Rules of Engagement (RoE). 
- Avoid disruptive scanning against production systems. 
- Use isolated lab machines for learning and experimentation.
---
## 7. Key Takeaways

1. Nmap stands for Network Mapper. 
2. Nmap is an open-source tool for network exploration and security auditing. 
3. `nmap --version` checks the installed version. 
4. `man nmap` opens the Nmap manual. 
5. `-v`, `-vv`, and `-v3` control verbosity. 
6. `-sV` attempts service and version detection. 
7. `-p` specifies the port to scan. 
8. `-sS` performs a TCP SYN Scan. 
9. `-sT` performs a TCP Connect Scan. 
10. `-sU` performs a UDP Scan. 
11. `-sA` performs a TCP ACK Scan. 
12. `-sW` performs a TCP Window Scan. 
13. `-sM` performs a TCP Maimon Scan. 
14. ACK, Window, and Maimon scans have different purposes and limitations from ordinary port-discovery scans.
---
## 8. References

- Nmap Official Website:  
  [https://nmap.org/](https://nmap.org/)  
- Nmap Reference Guide:  
  [https://nmap.org/book/man.html](https://nmap.org/book/man.html)  
- Nmap Port Scanning Techniques:  
  [https://nmap.org/book/man-port-scanning-techniques.html](https://nmap.org/book/man-port-scanning-techniques.html)  
- Nmap Port States:  
  [https://nmap.org/book/man-port-scanning-basics.html](https://nmap.org/book/man-port-scanning-basics.html)  
- Nmap Service and Version Detection:  
  [https://nmap.org/book/man-version-detection.html](https://nmap.org/book/man-version-detection.html)  
 
---
— 🦅 CYBER PHANTOM  
🧠 Learn | Build | Protect  
💻 Code | Secure | Defend  
☢️ Growth | Development | Empowerment