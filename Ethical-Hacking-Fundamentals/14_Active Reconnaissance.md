# Active Reconnaissance

## 1. Introduction to Active Reconnaissance
Active Reconnaissance is the process of gathering information about a target asset by directly interacting with it or its exposed services and infrastructure.

Unlike Passive Reconnaissance, which relies on existing information from third-party sources, Active Reconnaissance involves sending requests, probes, or packets to the target to collect technical information.

It helps penetration testers understand the target's:
- Network structure and exposed hosts. 
- Open, closed, and filtered ports. 
- Running services and their versions. 
- Operating systems and possible versions. 
- Network protocols and configurations. 
- Web technologies and application behaviour. 
- Possible security weaknesses and exposed services.
 

**Main purpose:** To obtain technical information about an asset through direct interaction and improve the understanding of its attack surface.

---
## 2. Common Active Reconnaissance Techniques
Active Reconnaissance includes several techniques:

|Technique|Purpose|
|---|---|
|Port Scanning|Identifies open, closed, and filtered network ports.|
|Service Enumeration|Collects information about services running on discovered ports.|
|DNS Enumeration|Queries DNS records to gather information about domains and infrastructure.|
|Host Discovery|Identifies active hosts on a network.|
|OS Detection|Attempts to identify the operating system running on a target.|
|Fuzzing|Sends unexpected, malformed, or varied inputs to identify unexpected application behaviour and potential weaknesses.|
|Web Technology Detection|Identifies web servers, frameworks, content management systems, and other technologies.|
|Traceroute|Helps identify the network path between the scanning system and a destination.|

These techniques help build a technical picture of the target before deeper security testing.

---
## 3. Active Reconnaissance and Accuracy
Active Reconnaissance can provide more direct and current observations because it interacts with the target rather than relying only on previously collected information.

However, it is not automatically more accurate than Passive Reconnaissance.

**Important distinctions:**
- Passive Reconnaissance may contain outdated, incomplete, or inaccurate information. 
- Active Reconnaissance may be affected by firewalls, filtering, rate limits, network conditions, and misleading service responses. 
- Both approaches can produce false positives and incomplete results. 
- Combining passive information with carefully controlled active testing can improve the overall assessment.
 
**Key point:** Active Reconnaissance helps verify and expand information, but findings should still be validated.

---
## 4. Introduction to Nmap
**Nmap** stands for **Network Mapper**.

Nmap is an open-source tool used for network exploration and security auditing. It was designed to scan large networks quickly, but it also works effectively against individual hosts.

Nmap sends specially crafted network packets and analyses the responses to gather information about target systems.

It is one of the most widely used tools in network discovery and Active Reconnaissance.

**Official website:** [https://nmap.org/](https://nmap.org/)  
**Official documentation:** [https://nmap.org/book/man.html](https://nmap.org/book/man.html)  
**Official reference guide:** [https://nmap.org/book/man.html](https://nmap.org/book/man.html)  

### 4.1 What Can Nmap Do?
Nmap can help identify:
1. **Active Hosts:** Determines which hosts are available on a network. 
2. **Open Ports:** Identifies ports accepting connections or responding to probes. 
3. **Network Services:** Detects services running on discovered ports. 
4. **Service Versions:** Attempts to identify application names and version details. 
5. **Operating Systems:** Attempts to identify operating systems and versions through OS fingerprinting. 
6. **Packet Filters and Firewalls:** Helps identify filtering behaviour and certain firewall characteristics. 
7. **Network Information:** Provides additional information about hosts, ports, and network responses.
 
### 4.2 Common Nmap Capabilities

|Capability|Description|
|---|---|
|Host Discovery|Finds active systems on a network.|
|Port Scanning|Checks ports to determine their states.|
|Service Detection|Identifies services running on open ports.|
|Version Detection|Attempts to identify service versions.|
|OS Detection|Attempts to identify the target operating system.|
|Network Mapping|Helps build an overview of network hosts and exposed services.|
|NSE Scripts|Uses the Nmap Scripting Engine to automate supported network discovery and security checks.|

### 4.3 Basic Nmap Syntax

General command structure:
```
nmap [Scan Type] [Options] <Target>
```

Examples of basic commands:

**Scan a single host:**
```
nmap <target-ip>
```

**Scan a specific port:**
```
nmap -p 80 <target-ip>
```

**Detect service versions:**
```
nmap -sV <target-ip>
```

**Attempt OS detection:**
```
nmap -O <target-ip>
```

**Perform a service and OS detection scan:**
```
nmap -A <target-ip>
```

These commands are introductory examples. Their use must remain within the authorized scope of an assessment.

---
## 5. Active Reconnaissance Tools
Nmap is the primary tool used in active reconnaissance. Other tools that can support Active Reconnaissance include:

|Tool|Main Purpose|
|---|---|
|Nmap|Host discovery, port scanning, service detection, and OS detection.|
|Netcat|Network connections and basic service interaction.|
|WhatWeb|Identifies technologies used by websites.|
|Wappalyzer|Identifies website technologies.|
|dig|Queries DNS records.|
|nslookup|Performs DNS queries.|
|curl|Sends HTTP requests and inspects responses.|
|traceroute|Helps identify the network path to a destination.|

The tools are not interchangeable; each has a different purpose and provides different types of information.

---
## 6. Active vs. Passive Reconnaissance

|Aspect|Passive Reconnaissance|Active Reconnaissance|
|---|---|---|
|Interaction|Uses existing information without directly probing the target.|Interacts with the target or its exposed services.|
|Information Source|Public records, search engines, third-party datasets, and other sources.|Responses to requests, probes, and scans.|
|Target Visibility|Usually less visible to the target.|More likely to be detected or logged.|
|Information|May be outdated or incomplete.|Can provide direct and current observations.|
|Common Tools|Shodan, Censys, Google search, GHDB, OSINT Framework.|Nmap, Netcat, WhatWeb, dig, curl.|
|Main Risk|Exposure or misuse of collected information.|Unauthorized interaction, service disruption, or detection.|

**Key distinction:**
- Passive Reconnaissance: Collect information from existing sources. 
- Active Reconnaissance: Interact with the target to collect technical information. 

Both methods complement each other during a penetration test.

---
## 7. Authorization and Safety
Active Reconnaissance involves interaction with target systems. Therefore, authorization and scope must be established before conducting scans or other tests.

Important rules:
- Obtain explicit permission before testing. 
- Scan only authorized IP addresses, domains, and systems. 
- Follow the agreed Rules of Engagement (RoE). 
- Respect rate limits and operational restrictions. 
- Avoid unnecessary traffic or disruptive scan options. 
- Do not treat an exposed service as permission to exploit it. 
- Keep scan results and evidence within the authorized assessment. 

For learning and practice, use isolated and authorized lab environments.

---
## 8. Key Takeaways

- Active Reconnaissance involves interacting with a target to gather technical information. 
- Common techniques include port scanning, enumeration, DNS queries, host discovery, and fuzzing. 
- Active Reconnaissance can provide direct observations, but its results are not automatically accurate. 
- Nmap stands for Network Mapper. 
- Nmap is an open-source tool for network exploration and security auditing. 
- Nmap can identify hosts, ports, services, service versions, operating systems, and filtering behaviour. 
- Nmap is useful for both individual-host scans and large-network exploration. 
- Active Reconnaissance must always remain within authorized scope.
 
---
## 9. References
1. Nmap Official Website:  
   [https://nmap.org/](https://nmap.org/)  
2. Nmap Reference Guide:  
   [https://nmap.org/book/man.html](https://nmap.org/book/man.html)  
3. Nmap Network Scanning Book:  
   [https://nmap.org/book/](https://nmap.org/book/)  
4. PTES — Intelligence Gathering:  
   [http://www.pentest-standard.org/index.php/Intelligence_Gathering](http://www.pentest-standard.org/index.php/Intelligence_Gathering)  
5. OWASP Web Security Testing Guide:  
   [https://owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/)  
 
---
— 🦅 CYBER PHANTOM  
🧠 Learn | Build | Protect  
💻 Code | Secure | Defend  
☢️ Growth | Development | Empowerment