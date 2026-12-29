# CVE & CVSS

## 1. Common Vulnerabilities and Exposures (CVE)
**CVE** stands for **Common Vulnerabilities and Exposures**. It is a publicly accessible catalogue of known, publicly disclosed cybersecurity vulnerabilities. Each CVE entry is assigned a unique identifier known as a **CVE ID**.

When a security advisory refers to a CVE, it identifies a specific publicly disclosed vulnerability.

### Purpose of CVE
CVE provides a common identification system that helps cybersecurity professionals, vendors, researchers, and organizations:
- Identify and refer to the same vulnerability consistently.    
- Share vulnerability information across different security platforms.    
- Coordinate vulnerability research and remediation.    
- Track vulnerabilities mentioned in vendor security advisories.    
- Support vulnerability management and prioritization.    

### CVE ID Format
A CVE identifier follows this format:
`CVE-YEAR-NUMBER`

|Component|Description|
|---|---|
|CVE|Identifies the CVE system|
|YEAR|Year associated with the CVE ID|
|NUMBER|Unique numeric identifier|

**Example:**
`CVE-2017-0144`

This CVE is associated with the Windows SMBv1 vulnerability commonly known as **EternalBlue**.

**Important:** EternalBlue is the name commonly used for the exploit associated with this vulnerability. CVE-2017-0144 is its formal vulnerability identifier. It is also important to distinguish the CVE from the broader MS17-010 security update, which addressed multiple related vulnerabilities.

---
## 2. Common Vulnerability Scoring System (CVSS)
**CVSS** stands for **Common Vulnerability Scoring System**. It is an open, standardized framework used to assess and communicate the severity of cybersecurity vulnerabilities.

CVSS provides a numerical score ranging from **0.0 to 10.0**, helping security professionals compare vulnerability severity using a consistent and repeatable approach.

### Purpose of CVSS
CVSS helps cybersecurity professionals:
- Measure the technical severity of vulnerabilities.    
- Compare vulnerabilities across different products and vendors.    
- Prioritize vulnerabilities for investigation and remediation.    
- Communicate vulnerability severity in a standardized format.    
- Support vulnerability management decisions.    

CVSS is designed to be vendor-neutral and repeatable.

### CVSS Severity Levels
CVSS scores are grouped into five severity levels:

|CVSS Base Score|Severity Level|
|---|---|
|0.0|None|
|0.1 – 3.9|Low|
|4.0 – 6.9|Medium|
|7.0 – 8.9|High|
|9.0 – 10.0|Critical|

### Understanding the Severity Levels
- **None:** No severity is assigned based on the CVSS score.    
- **Low:** The vulnerability has relatively low technical severity.    
- **Medium:** The vulnerability has moderate technical severity.    
- **High:** The vulnerability has significant technical severity.    
- **Critical:** The vulnerability has very high technical severity.    

### CVSS Metrics
CVSS evaluates vulnerabilities using different groups of metrics. The metric structure depends on the CVSS version.

**CVSS v3.1:**
- Base Metrics    
- Temporal Metrics    
- Environmental Metrics    

**CVSS v4.0:**
- Base Metrics    
- Threat Metrics    
- Environmental Metrics    
- Supplemental Metrics    

The Base Score represents the intrinsic technical severity of a vulnerability. Other metrics can provide additional context.

---
## 3. Difference Between CVE and CVSS

|CVE|CVSS|
|---|---|
|Common Vulnerabilities and Exposures|Common Vulnerability Scoring System|
|Identifies publicly disclosed vulnerabilities.|Measures and communicates vulnerability severity.|
|Assigns a unique identifier to a vulnerability.|Produces a numerical score from 0.0 to 10.0.|
|Helps professionals refer to the same vulnerability.|Helps professionals compare and prioritize vulnerabilities.|
|Example: CVE-2017-0144|Example: A CVSS Base Score of 9.8|

**In simple terms:**
- **CVE = What vulnerability are we talking about?**    
- **CVSS = How technically severe is that vulnerability?**    

---
## 4. Relationship Between CVE and CVSS
CVE and CVSS work together in vulnerability management.
1. A security vulnerability is identified and publicly disclosed.    
2. The vulnerability may receive a unique CVE ID.    
3. Security researchers or organizations assess its severity using CVSS.    
4. The CVSS score helps communicate its technical severity.    
5. Security teams use this information, along with their own environment and business context, to prioritize remediation.    

**Example:**
- CVE ID: `CVE-2017-0144`    
- Common Name: EternalBlue    
- CVSS: A severity score can be found in the relevant vulnerability records.    
- Purpose: The CVE identifies the vulnerability, while CVSS communicates its technical severity.    

---
## 5. Important Technical Considerations
- A CVE ID does not automatically mean that a particular system is vulnerable. The affected product, version, configuration, and other conditions must be checked.    
- CVSS measures technical severity; it does not provide a complete assessment of business risk.    
- A vulnerability with a Critical CVSS score may not always be the highest operational priority in every environment.    
- Asset exposure, exploit availability, business impact, compensating controls, and threat activity should also be considered.    
- CVSS scores may differ between versions or assessments. Always check which CVSS version and metric details are being reported.    
---
## 6. Key Takeaways
- CVE stands for Common Vulnerabilities and Exposures.    
- A CVE ID is a unique identifier for a publicly disclosed vulnerability.    
- CVSS stands for Common Vulnerability Scoring System.    
- CVSS provides a standardized vulnerability severity score from 0.0 to 10.0.    
- CVE identifies a vulnerability; CVSS helps measure its technical severity.    
- Both are important resources for vulnerability analysis, assessment, and management.    
---
## 7. Official References
1. **CVE Program:**  
   [https://www.cve.org/](https://www.cve.org/)    
2. **CVE Resources and Support:**  
   [https://www.cve.org/ResourcesSupport](https://www.cve.org/ResourcesSupport)    
3. **FIRST – Common Vulnerability Scoring System:**  
   [https://www.first.org/cvss/](https://www.first.org/cvss/)    
4. **CVSS v3.1 Specification:**  
   [https://www.first.org/cvss/v3.1/specification-document](https://www.first.org/cvss/v3.1/specification-document)    
5. **CVSS v4.0 Specification:**  
   [https://www.first.org/cvss/v4.0/specification-document](https://www.first.org/cvss/v4.0/specification-document)    
6. **National Vulnerability Database (NVD):**  
   [https://nvd.nist.gov/](https://nvd.nist.gov/)    
7. **Microsoft Security Bulletin MS17-010:**  
   [https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2017/ms17-010)    

---
**— 🦅 CYBER PHANTOM**  
🧠 Learn | Build | Protect  
💻 Code | Secure | Defend  
☢️ Growth | Development | Empowerment