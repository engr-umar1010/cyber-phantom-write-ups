# MITRE ATT&CK Framework

## 1. What Is MITRE ATT&CK?
**MITRE ATT&CK** stands for **Adversarial Tactics, Techniques, and Common Knowledge**.

It is a globally accessible knowledge base and framework that documents the tactics and techniques used by cyber adversaries based on real-world observations.

It helps cybersecurity professionals understand how attackers operate, what they are trying to achieve, and how they perform different actions during cyberattacks.

MITRE ATT&CK provides a common language for describing adversary behaviour. It is used by cybersecurity teams, threat intelligence analysts, penetration testers, red teams, security researchers, and defensive security professionals.

**In simple words:**
MITRE ATT&CK is a knowledge base that explains how real-world attackers behave, what methods they use, and how defenders can detect, analyse, and respond to those activities.

### Why Was MITRE ATT&CK Developed?
MITRE started developing ATT&CK in 2013 to document common tactics, techniques, and procedures (TTPs) used by advanced persistent threats (APTs) against Windows enterprise networks.

The original purpose was to improve the understanding and detection of adversary behaviour by using endpoint telemetry and security analytics.

Over time, ATT&CK expanded to cover different operating systems, platforms, technologies, and environments.

### Why Is MITRE ATT&CK Important?
MITRE ATT&CK helps organizations and cybersecurity professionals:
- Understand real-world adversary behaviour.    
- Identify common attacker tactics and techniques.    
- Analyse cyberattacks and threat actor activities.    
- Improve threat intelligence and threat hunting.    
- Develop and improve security monitoring and detection.    
- Evaluate defensive security capabilities.    
- Plan and conduct threat-informed red team exercises.    
- Identify gaps in security controls and detection coverage.    
- Improve incident response and security operations.    
- Establish a common language between offensive and defensive security teams.    

---

## 2. Core Components of MITRE ATT&CK
MITRE ATT&CK is primarily organized around four fundamental concepts:
### 2.1 Tactics
**Tactics represent WHY an adversary performs an action.**

A tactic describes the adversary's tactical objective or goal during an operation.

It explains what the attacker is trying to achieve.

**Examples:**
- Initial Access: Getting into a target environment.    
- Execution: Running malicious code or commands.    
- Persistence: Maintaining access to a compromised system.    
- Credential Access: Obtaining usernames, passwords, or other credentials.    
- Exfiltration: Stealing data from a target environment.    

### 2.2 Techniques
**Techniques represent HOW an adversary achieves a tactical objective.**

A technique describes a specific method or behaviour used by an adversary to accomplish a goal.

**Examples:**
- Phishing: Using deceptive messages to obtain access or information.    
- Command and Scripting Interpreter: Executing commands or scripts through system interpreters.    
- Exploitation for Privilege Escalation: Exploiting a vulnerability to gain higher permissions.    
- OS Credential Dumping: Obtaining credentials from operating system storage.    

### 2.3 Sub-Techniques
**Sub-techniques provide more specific descriptions of techniques.**

They explain particular variations or implementations of a broader technique.

**Example:**
Technique: Phishing (T1566)
Possible sub-techniques include:
- Spearphishing Attachment (T1566.001)    
- Spearphishing Link (T1566.002)    
- Spearphishing via Service (T1566.003)    

Sub-techniques help analysts describe adversary behaviour with greater technical detail.

### 2.4 Procedures
**Procedures describe HOW a particular threat actor or adversary implements a technique or sub-technique in practice.**

They provide concrete examples of adversary activity.

For example:
- Technique: Phishing.    
- Sub-technique: Spearphishing Attachment.    
- Procedure: A threat actor sends a targeted email containing a malicious attachment to trick a victim into opening it.    

Procedures help connect ATT&CK techniques to observed real-world activity.

### Simple Difference

|Component|Main Question|Meaning|
|---|---|---|
|Tactics|WHY?|Adversary's objective|
|Techniques|HOW?|Method used to achieve the objective|
|Sub-techniques|WHICH SPECIFIC METHOD?|More detailed variation of a technique|
|Procedures|HOW WAS IT IMPLEMENTED?|Concrete real-world implementation|

---

## 3. MITRE ATT&CK Domains
MITRE ATT&CK is divided into three major domains.

### 3.1 ATT&CK for Enterprise
Enterprise ATT&CK covers adversary behaviour against enterprise IT environments, including:
- Windows    
- Linux    
- macOS    
- Cloud infrastructure    
- SaaS applications    
- Identity providers    
- Network devices    
- Containers    
- Office Suite    
- Virtualization platforms    

It is widely used for enterprise penetration testing, red teaming, threat intelligence, threat hunting, and defensive security.

### 3.2 ATT&CK for Mobile
Mobile ATT&CK documents adversary behaviour targeting mobile devices and platforms.

It focuses on threats involving mobile operating systems, applications, and related technologies.

Examples include:
- Mobile malware.    
- Malicious applications.    
- Credential theft.    
- Exploitation of mobile devices.    
- Mobile device surveillance.    
- Abuse of mobile operating system features.    

### 3.3 ATT&CK for ICS
ICS stands for **Industrial Control Systems**.

ICS ATT&CK documents adversary behaviour targeting industrial environments and operational technology (OT).

These environments may include:
- Industrial control systems.    
- Supervisory Control and Data Acquisition (SCADA).    
- Programmable Logic Controllers (PLCs).    
- Industrial networks.    
- Manufacturing systems.    
- Critical infrastructure.    

It helps security professionals understand threats that may affect industrial operations and physical processes.

---

## 4. MITRE ATT&CK Enterprise Tactics
The Enterprise ATT&CK Matrix organizes adversary behaviour into 15 tactics in version 20.1.

### 1. Reconnaissance
The adversary gathers information about the target to prepare for future operations.

Examples:
- Identifying target domains.    
- Gathering employee information.    
- Discovering public-facing systems.    
- Collecting network information.    

### 2. Resource Development
The adversary establishes or obtains resources needed to support an operation.

Examples:
- Acquiring infrastructure.    
- Creating accounts.    
- Developing malicious capabilities.    
- Obtaining tools and services.    

### 3. Initial Access
The adversary attempts to gain an initial foothold in the target environment.

Examples:
- Phishing.    
- Exploiting public-facing applications.    
- Using valid accounts.    
- Compromising supply chains.    

### 4. Execution
The adversary attempts to execute malicious code or commands on a system.

Examples:
- Command-line execution.    
- PowerShell execution.    
- Script execution.    
- User execution of malicious files.    

### 5. Persistence
The adversary attempts to maintain access to a compromised environment.

Examples:
- Creating accounts.    
- Modifying system configurations.    
- Establishing scheduled tasks.    
- Manipulating authentication mechanisms.    

### 6. Privilege Escalation
The adversary attempts to gain higher-level permissions within a system or environment.

Examples:
- Exploiting software vulnerabilities.    
- Abusing misconfigured permissions.    
- Manipulating access control mechanisms.    
- Abusing privileged accounts.    

### 7. Stealth
The adversary attempts to conceal malicious activity and avoid attracting attention.

Examples:
- Hiding malicious files.    
- Masquerading as legitimate activity.    
- Removing or modifying indicators.    
- Obfuscating malicious operations.    

### 8. Defense Impairment
The adversary attempts to disrupt, disable, or undermine security mechanisms, tools, and processes.

Examples:
- Disabling security tools.    
- Modifying security configurations.    
- Disrupting security monitoring.    
- Tampering with defensive systems.    

### 9. Credential Access
The adversary attempts to obtain account credentials or authentication information.

Examples:
- Credential dumping.    
- Keylogging.    
- Password cracking.    
- Stealing credentials from browsers or password stores.    

### 10. Discovery
The adversary attempts to understand the target environment and identify available resources.

Examples:
- System information discovery.    
- Network discovery.    
- Account discovery.    
- Process discovery.    
- File and directory discovery.    

### 11. Lateral Movement
The adversary attempts to move from one compromised system to another within an environment.

Examples:
- Using remote services.    
- Accessing network shares.    
- Using stolen credentials.    
- Moving between systems in a network.    

### 12. Collection
The adversary gathers information and data of interest from the target environment.

Examples:
- Collecting files.    
- Gathering emails.    
- Capturing screenshots.    
- Collecting data from local systems.    

### 13. Command and Control (C2)
The adversary communicates with compromised systems to control them remotely.

Examples:
- Communication over web protocols.    
- Using encrypted communication channels.    
- Communicating through compromised infrastructure.    
- Using remote access tools.    

### 14. Exfiltration
The adversary attempts to steal or transfer data from the target environment.

Examples:
- Transferring files over network connections.    
- Exfiltrating data through command-and-control channels.    
- Using cloud storage services.    
- Transferring data through alternative protocols.    

### 15. Impact
The adversary attempts to manipulate, interrupt, or destroy systems, services, or data.

Examples:
- Data destruction.    
- Data encryption for impact.    
- Service disruption.    
- Defacement.    
- Denial of service.    

**Important:** These tactics describe adversary objectives. They should not be treated as a mandatory sequence of attack steps. An adversary may skip tactics, repeat them, or perform activities in a different order.

---
## Technique of Remembering the Order of MITRE ATT&CK Enterprise Tactics

1. R - R - I - E:
   Rice Ready In Evening
   (Reconnaissance, Resource Development, Initial Access, Execution)

2. P - P - S - D:
   Pizza Pasta Sandwich Donut
   (Persistence, Privilege Escalation, Stealth, Defense Impairment)

3. C - D - L:
   Cold Drink Laao
   (Credential Access, Discovery, Lateral Movement)

4. C - C - E - I:
   Colleagues Come, Eat Instantly!
   (Collection, Command & Control, Exfiltration, Impact)

---
## 5. MITRE ATT&CK Matrix
The **MITRE ATT&CK Matrix** is a visual representation of adversary tactics and their associated techniques and sub-techniques.

It helps cybersecurity professionals understand and explore different methods used by attackers.

Each column represents a tactic, while the techniques listed beneath it describe different ways an adversary can achieve that objective.

The Enterprise Matrix contains the tactics relevant to enterprise environments.

### Purpose of the Matrix
- Visualize adversary behaviour.    
- Understand relationships between tactics and techniques.    
- Explore known attack methods.    
- Analyse threat actor activities.    
- Support threat hunting and detection engineering.    
- Plan threat emulation and red team exercises.    
- Identify gaps in defensive coverage.    

**Official Enterprise Matrix:**
[https://attack.mitre.org/matrices/enterprise/](https://attack.mitre.org/matrices/enterprise/)

---

## 6. Other Important ATT&CK Knowledge Base Objects
Apart from tactics, techniques, sub-techniques, and procedures, ATT&CK includes other important objects.

### 6.1 Groups
Groups represent known threat actor groups or clusters of adversary activity.

They help analysts understand the activities and techniques associated with particular threat actors.

### 6.2 Software
Software entries represent tools and malicious software used by adversaries.

Examples include:
- Malware.    
- Remote access tools.    
- Command-line utilities.    
- Exploitation tools.    
- Other software used during adversary operations.    

### 6.3 Campaigns
Campaigns represent collections of related adversary activities conducted over a period of time and associated with particular objectives or targets.

### 6.4 Mitigations
Mitigations describe security measures that organizations can implement to prevent or reduce the effectiveness of adversary techniques.

Examples include:
- Multi-factor authentication.    
- Network segmentation.    
- Restricting unnecessary privileges.    
- Application control.    
- Security awareness training.    
- Endpoint protection.    

### 6.5 Detection Strategies
Detection Strategies describe approaches for identifying adversary behaviour through available security telemetry and analytic methods.

They help defenders understand how to detect suspicious activities associated with ATT&CK techniques.

### 6.6 Analytics
Analytics describe specific detection logic or methods that can be used to identify adversary behaviour.

They can support the implementation of detection strategies in security monitoring systems.

### 6.7 Data Components
Data Components identify specific properties or values that are relevant to detecting a particular technique or sub-technique.

For example, process creation information can help identify suspicious command execution.

**Note:** ATT&CK's older Data Sources model was deprecated in version 18 (October 2025). Data Components remain part of the framework. Use current Detection Strategies, Analytics, and Data Components when studying modern ATT&CK content.

---

## 7. Practical Applications of MITRE ATT&CK
MITRE ATT&CK is used across several cybersecurity disciplines.

### 7.1 Offensive Security
Penetration testers and offensive security professionals use ATT&CK to:
- Understand common adversary techniques.    
- Study attack methods.    
- Develop threat-informed testing scenarios.    
- Map observed activities to known techniques.    
- Improve the structure of security assessments.    

### 7.2 Red Team Operations
Red teams use ATT&CK to:
- Plan adversary emulation exercises.    
- Simulate known threat actor behaviours.    
- Select relevant techniques for an exercise.    
- Evaluate organizational detection and response capabilities.    
- Measure defensive coverage.    

### 7.3 Defensive Security
Blue teams and SOC analysts use ATT&CK to:
- Understand attacker behaviour.    
- Improve security monitoring.    
- Identify suspicious activity.    
- Develop detection rules.    
- Improve incident response.    
- Identify gaps in defensive controls.    

### 7.4 Threat Intelligence
Threat intelligence analysts use ATT&CK to:
- Analyse threat actor reports.    
- Identify techniques used by known groups.    
- Map observed adversary activity.    
- Compare different threat actors.    
- Understand attack patterns and trends.    
- Support threat-informed security decisions.    

### 7.5 Digital Forensics and Incident Response (DFIR)
DFIR professionals can use ATT&CK to:
- Classify observed malicious activity.    
- Organize incident investigation findings.    
- Map forensic evidence to adversary techniques.    
- Reconstruct parts of an attack.    
- Improve incident reporting and threat analysis.    

---

## 8. Practical Example: Mapping a Cyberattack to MITRE ATT&CK

Consider a hypothetical attack against an organization.

An attacker sends a targeted email containing a malicious attachment. A victim opens the attachment, allowing malicious code to execute. The attacker then attempts to maintain access, obtain credentials, and collect sensitive information.

Possible ATT&CK mappings include:

|Attack Activity|ATT&CK Tactic|Example Technique|
|---|---|---|
|Sending a malicious attachment|Initial Access|Phishing: Spearphishing Attachment (T1566.001)|
|Victim opens a malicious file|Execution|User Execution: Malicious File (T1204.002)|
|Establishing continued access|Persistence|Depends on the observed method|
|Obtaining account credentials|Credential Access|Depends on the observed method|
|Gathering sensitive information|Collection|Depends on the observed method|

This example demonstrates how observed attack activities can be mapped to ATT&CK.

**Important:** These are illustrative mappings, not proof that every attack follows this sequence. A correct mapping requires evidence that supports the selected technique.

---

## 9. MITRE ATT&CK Tools and Resources

### 9.1 ATT&CK Navigator
ATT&CK Navigator is a web-based tool that helps users visualize and explore ATT&CK techniques.

It can be used to:
- Create ATT&CK layers.    
- Highlight selected techniques.    
- Compare technique coverage.    
- Support threat intelligence analysis.    
- Plan adversary emulation.    
- Identify potential defensive coverage gaps.    

Official website:
[https://mitre-attack.github.io/attack-navigator/](https://mitre-attack.github.io/attack-navigator/)

### 9.2 MITRE ATT&CK Website
The official website provides access to the knowledge base, matrices, tactics, techniques, groups, software, mitigations, and other resources.
[https://attack.mitre.org/](https://attack.mitre.org/)

### 9.3 ATT&CK Enterprise Matrix
Provides a visual overview of Enterprise tactics, techniques, and sub-techniques.
[https://attack.mitre.org/matrices/enterprise/](https://attack.mitre.org/matrices/enterprise/)

### 9.4 ATT&CK Techniques
Provides detailed information about known adversary techniques and sub-techniques.
[https://attack.mitre.org/techniques/enterprise/](https://attack.mitre.org/techniques/enterprise/)

### 9.5 ATT&CK Groups
Provides information about known threat actor groups and their associated activities.
[https://attack.mitre.org/groups/](https://attack.mitre.org/groups/)

### 9.6 ATT&CK Software
Provides information about software and tools associated with adversary activities.
[https://attack.mitre.org/software/](https://attack.mitre.org/software/)

### 9.7 ATT&CK Data and Tools
Provides downloadable ATT&CK datasets and resources for working with ATT&CK data.
[https://attack.mitre.org/resources/attack-data-and-tools/](https://attack.mitre.org/resources/attack-data-and-tools/)

---

## 10. Limitations and Important Considerations
Although MITRE ATT&CK is a valuable cybersecurity resource, it has limitations.
- It is not a complete list of every possible attack technique.    
- It does not guarantee that every documented technique will be used in an attack.    
- It is not a mandatory step-by-step attack lifecycle.    
- It does not automatically detect or prevent cyberattacks.    
- Mapping a technique does not prove that an organization is compromised.    
- It does not replace vulnerability assessments, penetration testing, incident response, or security risk management.    
- A technique's presence in ATT&CK does not automatically indicate its severity or risk to a particular organization.    
- ATT&CK content evolves as new adversary behaviours are observed and documented.    

**Best practice:** Always consider the organization's environment, available evidence, threat model, and security objectives when applying ATT&CK.

---

## 11. Difference Between NIST CSF, PTES, OWASP WSTG, and MITRE ATT&CK
These resources serve different purposes and can complement one another.

|Resource|Primary Purpose|
|---|---|
|NIST CSF 2.0|Cybersecurity risk management at the organizational level|
|PTES|Structured execution of penetration testing engagements|
|OWASP WSTG|Testing web application and web service security|
|MITRE ATT&CK|Understanding and categorizing real-world adversary behaviour|

### Simple Way to Remember
- **NIST CSF 2.0:** How should an organization manage cybersecurity risk?    
- **PTES:** How should a penetration test be conducted?    
- **OWASP WSTG:** How should a web application be security-tested?    
- **MITRE ATT&CK:** How do adversaries operate, and how can their behaviour be understood and detected?    

---

## 12. Key Takeaways
- MITRE ATT&CK stands for Adversarial Tactics, Techniques, and Common Knowledge.    
- It is a knowledge base of adversary behaviour based on real-world observations.    
- Tactics describe WHY an adversary performs an action.    
- Techniques describe HOW an adversary achieves an objective.    
- Sub-techniques provide more specific descriptions of techniques.    
- Procedures describe concrete implementations of adversary behaviour.    
- ATT&CK has three major domains: Enterprise, Mobile, and ICS.    
- The Enterprise Matrix organizes adversary behaviour into 15 tactics in version 20.1.    
- ATT&CK supports offensive security, defensive security, threat intelligence, red teaming, and incident response.    
- ATT&CK Navigator helps users visualize and analyse techniques.    
- ATT&CK is not a rigid attack sequence or a complete security solution.    

---

## 13. References and Further Reading
1. MITRE ATT&CK Official Website  
    [https://attack.mitre.org/](https://attack.mitre.org/)    
2. MITRE ATT&CK – Getting Started  
    [https://attack.mitre.org/resources/enterprise-introduction/](https://attack.mitre.org/resources/enterprise-introduction/)    
3. MITRE ATT&CK – Frequently Asked Questions  
    [https://attack.mitre.org/resources/faq/](https://attack.mitre.org/resources/faq/)    
4. MITRE ATT&CK – Enterprise Matrix  
    [https://attack.mitre.org/matrices/enterprise/](https://attack.mitre.org/matrices/enterprise/) 
5. MITRE ATT&CK – Enterprise Tactics  
    [https://attack.mitre.org/tactics/](https://attack.mitre.org/tactics/)    
6. MITRE ATT&CK – Enterprise Techniques  
    [https://attack.mitre.org/techniques/enterprise/](https://attack.mitre.org/techniques/enterprise/)    
7. MITRE ATT&CK – ATT&CK Navigator  
    [https://mitre-attack.github.io/attack-navigator/](https://mitre-attack.github.io/attack-navigator/)    
8. MITRE ATT&CK – Data and Tools  
    [https://attack.mitre.org/resources/attack-data-and-tools/](https://attack.mitre.org/resources/attack-data-and-tools/)    
9. MITRE ATT&CK – Version History  
    [https://attack.mitre.org/resources/versions/](https://attack.mitre.org/resources/versions/)    

---

**Note Information**
- **Topic:** MITRE ATT&CK Framework    
- **Course:** MasaudSec Academy – Ethical Hacking Fundamentals    
- **Class:** 03    
- **Category:** Cybersecurity Frameworks and Threat Intelligence    
- **Current reference version:** MITRE ATT&CK v20.1    
- **Note Type:** Theoretical Reference Note    
- **Publication Status:** Personal learning documentation – not a public write-up    

— 🦅 CYBER PHANTOM  
🧠 Learn | Build | Protect  
💻 Code | Secure | Defend  
☢️ Growth | Development | Empowerment