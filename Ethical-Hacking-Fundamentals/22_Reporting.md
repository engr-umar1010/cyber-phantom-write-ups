# Reporting in Penetration Testing

## 1. Introduction to Reporting
**Reporting** is the final phase of a penetration testing engagement in which the penetration tester or Red Team Operator documents and communicates the results of the security assessment to the client.

A penetration testing report consolidates relevant information gathered throughout the engagement, including:
- Pre-Engagement    
- Reconnaissance    
- Vulnerability Analysis    
- Exploitation    
- Post-Exploitation    
- Findings and supporting evidence    
- Risk assessment and remediation recommendations    

The primary purpose of reporting is to inform the client about identified security weaknesses, their technical impact, potential business consequences, and the actions required to address them.

A penetration test is not complete simply because vulnerabilities have been discovered. The findings must be communicated clearly so the client can understand and act on them.

---
## 2. Objectives of Reporting
The main objectives of penetration testing reporting include:  
- **Document Findings:** Record all identified vulnerabilities and security weaknesses.    
- **Explain Technical Impact:** Describe how vulnerabilities affect systems, applications, networks, or infrastructure.    
- **Demonstrate Evidence:** Provide sufficient evidence to support each finding.    
- **Assess Business Impact:** Explain potential financial, operational, legal, reputational, or physical consequences.    
- **Prioritize Risks:** Help the client understand which findings require urgent attention.    
- **Recommend Remediation:** Provide practical steps to fix or reduce identified risks.    
- **Support Decision-Making:** Help management and technical teams make informed security decisions.    
- **Maintain Accountability:** Create a record of the assessment scope, activities, results, and limitations.    
---
## 3. Importance of Professional Report Layout
The layout and presentation of a penetration testing report are important because they influence how effectively the client understands and uses the findings.

A technically accurate report can still be difficult to use if its structure and presentation are unprofessional.

A professional report should have:  
- Clear headings and subheadings.    
- Consistent formatting and typography.    
- Proper tables and visual elements.    
- Clear descriptions of technical findings.    
- Readable screenshots and evidence.    
- Well-organized risk ratings.    
- Executive summaries.    
- Practical remediation recommendations.    
- Proper references and appendices.    

### Why Report Presentation Matters
- It improves readability and understanding.    
- It makes technical information easier to follow.    
- It helps management identify major security risks.    
- It reflects the quality and professionalism of the assessment.    
- It improves communication between technical and non-technical stakeholders.    
- It makes findings easier to track and remediate.    

**Key Point:** A professional report must combine technical accuracy, clear communication, and a well-organized layout.

---
## 4. Standard Structure of a Penetration Testing Report

A professional penetration testing report can contain the following sections:  
1. Cover Page
2. Executive Summary
3. Scope & Methodology
4. Summary of Findings
5. Detailed Vulnerability Findings
6. Technical Evidence
7. Risk & Business Impact Assessment
8. CVE & CVSS Information
9. Remediation Recommendations
10. Conclusion
11. Appendices & References
---
## Description of the Sections of Penetration Testing Report

### 4.1 Cover Page
The cover page introduces the report and identifies the engagement.

It may include:  
- Report title.    
- Client or organization name.    
- Assessment date.    
- Report preparation date.    
- Security company or penetration tester name.    
- Report version.    
- Confidentiality classification.    
---
### 4.2 Executive Summary
The Executive Summary provides a high-level overview of the assessment for management and other non-technical stakeholders.

It should explain:
- Why the assessment was conducted.    
- What systems or applications were assessed.    
- The overall security posture observed.    
- The most significant findings.    
- The major business risks.    
- The most important remediation priorities.   

The Executive Summary should avoid excessive technical jargon.

---
### 4.3 Scope and Methodology
This section describes the boundaries and approach of the assessment.

It may include:
- In-scope assets.    
- Out-of-scope assets.    
- Assessment objectives.    
- Testing dates.    
- Testing methodology.    
- Tools and techniques used.    
- Relevant authorization and Rules of Engagement.    
- Testing limitations and exclusions.    
---
### 4.4 Summary of Findings
This section provides an overview of identified vulnerabilities.

A findings summary may include:

|Finding|Severity|Affected Asset|Status|
|---|---|---|---|
|SQL Injection|Critical|Web Application|Identified|
|Stored XSS|High|Web Application|Identified|
|Weak Authentication|Medium|Login Portal|Identified|
|Information Disclosure|Low|Web Server|Identified|

_These are illustrative examples, not actual assessment results._

---
### 4.5 Detailed Vulnerability Findings
Each vulnerability should have its own detailed section.

A standard vulnerability finding can include:

|Field|Description|
|---|---|
|Finding ID|Unique reference assigned to the finding.|
|Vulnerability Title|Clear name of the identified vulnerability.|
|Severity|Critical, High, Medium, Low, or Informational.|
|Affected Asset|System, application, IP address, URL, or service.|
|Description|Explanation of the vulnerability.|
|Technical Details|How the vulnerability occurs and its technical characteristics.|
|Evidence|Screenshots, logs, request/response samples, or other supporting proof.|
|CVE|Relevant CVE identifier, if applicable.|
|CVSS|Relevant CVSS version, score, and vector, where available.|
|Impact|Potential technical and business consequences.|
|Remediation|Recommended steps to address the vulnerability.|
|References|Relevant technical documentation and security advisories.|

---
### 4.6 Technical Evidence
Evidence supports the validity of reported findings.

Examples include:
- Screenshots.    
- Relevant application requests and responses.    
- Scan results.    
- Error messages.    
- Log entries.    
- Configuration details.    
- Sanitized proof-of-concept results.    

Evidence should be:
- Accurate and relevant.    
- Clear and readable.    
- Directly related to the reported finding.    
- Collected within the approved scope.    
- Free from unnecessary sensitive information.   

Never fabricate screenshots, scan results, or vulnerability evidence.

---
### 4.7 Risk and Business Impact Assessment
This section explains what could happen if a vulnerability is exploited.

Technical impact describes the effect on the system, while business impact describes the consequences for the organization.

**Examples of business impact:**
- Financial losses.    
- Exposure of confidential information.    
- Operational disruption.    
- Damage to organizational reputation.    
- Legal or regulatory consequences.    
- Unauthorized access to business resources.    
- Physical safety risks in relevant operational environments.    

**Example:**
A SQL Injection vulnerability may allow unauthorized database access.

Potential business consequences could include:
- Exposure of customer records.    
- Theft of confidential business information.    
- Financial losses.    
- Regulatory penalties.    
- Damage to customer trust.    

The report should explain realistic consequences based on the actual finding and available evidence rather than making unsupported claims.

---
### 4.8 CVE and CVSS Information
CVE and CVSS can help provide standardized vulnerability identification and severity information.

**CVE (Common Vulnerabilities and Exposures):**
- Provides identifiers for publicly disclosed vulnerabilities.    
- Helps security teams identify and research known vulnerabilities.    
- Can link a finding to relevant vendor advisories and technical references.    

**CVSS (Common Vulnerability Scoring System):**
- Provides a standardized technical severity score.    
- Uses a scale from 0.0 to 10.0.    
- Helps communicate and compare vulnerability severity.    

**Important considerations:**
- Not every penetration testing finding has an assigned CVE.    
- Do not invent or assign a CVE identifier to a custom finding.    
- CVSS should be reported with its version and supporting vector when available.    
- CVSS severity is not the same as complete organizational business risk.    
- Business context, asset criticality, exposure, and threat activity should also influence remediation priority.    
---
### 4.9 Remediation Recommendations
This section provides practical advice for fixing identified vulnerabilities.

Examples:

|Vulnerability|Recommended Remediation|
|---|---|
|SQL Injection|Use parameterized queries and secure database access controls.|
|Cross-Site Scripting|Apply context-aware output encoding and appropriate input handling.|
|Weak Authentication|Enforce strong authentication controls and MFA where appropriate.|
|Outdated Software|Apply security updates and supported software versions.|
|Excessive Privileges|Apply the principle of least privilege.|
|Information Disclosure|Restrict sensitive information exposure and review server configurations.|

Recommendations should be specific, technically correct, and realistic for the affected environment.

---
### 4.10 Conclusion

The conclusion summarizes:
- Overall assessment results.    
- Major security weaknesses.    
- Key risks.    
- Important remediation priorities.    
- Recommended next steps.    
---
### 4.11 Appendices and References

Additional information can be included in appendices, such as:
- Detailed scan outputs.    
- Testing methodology references.    
- Tool versions.    
- Supporting technical evidence.    
- Glossary of technical terms.    
- Relevant security advisories.    
- Additional documentation.    
---
## 5. Technical Impact vs Business Impact
Both technical and business impact are important parts of vulnerability reporting.

|Technical Impact|Business Impact|
|---|---|
|Unauthorized database access.|Exposure of customer or business information.|
|Remote code execution.|Potential system compromise and operational disruption.|
|Privilege escalation.|Unauthorized control over critical resources.|
|Denial of Service.|Service downtime and financial losses.|
|Sensitive information disclosure.|Privacy, legal, and reputational consequences.|
|Unauthorized access to industrial systems.|Potential disruption of physical operations or safety risks.|

**Key Principle:** Explain the technical weakness, but also communicate why it matters to the organization.

---
## 6. Risk Rating and Prioritization
Vulnerability findings should be prioritized to help clients decide which issues need attention first.

Common severity categories include:

|Severity|General Meaning|
|---|---|
|Critical|Extremely serious security impact requiring urgent attention.|
|High|Significant security impact requiring prompt remediation.|
|Medium|Moderate security impact requiring planned remediation.|
|Low|Limited security impact, but still worth addressing.|
|Informational|Security observation that may not represent a direct vulnerability.|

Risk prioritization should consider more than CVSS alone.

Relevant factors include:
- Technical severity.    
- Asset criticality.    
- Internet exposure.    
- Exploit availability.    
- Threat activity.    
- Business impact.    
- Existing security controls.    
---
## 7. Qualities of a Professional Penetration Testing Report

A high-quality report should be:
1. **Accurate:** Every finding must be supported by reliable evidence.    
2. **Clear:** Technical information must be understandable.    
3. **Concise:** Avoid unnecessary content and repetition.    
4. **Structured:** Use a consistent layout and logical sections.    
5. **Evidence-Based:** Support findings with relevant observations.    
6. **Actionable:** Provide practical remediation guidance.    
7. **Business-Oriented:** Explain organizational consequences.    
8. **Confidential:** Protect client information and sensitive evidence.    
9. **Reproducible:** Include enough detail for authorized teams to understand and verify findings.    
10. **Professional:** Maintain consistent formatting and presentation.    
---
## 8. Reporting Workflow

A simplified reporting workflow includes:
1. Collect findings from all assessment phases.    
2. Review and validate the findings.    
3. Remove duplicate or unsupported observations.    
4. Organize vulnerabilities by affected asset and severity.    
5. Document technical details and evidence.    
6. Identify relevant CVEs and CVSS information, where applicable.    
7. Assess technical and business impact.    
8. Develop remediation recommendations.    
9. Prepare the Executive Summary.    
10. Review the report for technical accuracy and presentation quality.    
11. Deliver the report securely to the authorized client.    
12. Support remediation validation and retesting when included in the engagement.    
---
## 9. Important Considerations

- A report should never contain fabricated findings or evidence.    
- Do not claim successful exploitation when only a potential vulnerability was identified.    
- Distinguish confirmed vulnerabilities from unverified observations.    
- Use CVE identifiers only when they genuinely apply.    
- Explain CVSS scores with the correct version and context.    
- Do not exaggerate financial, physical, or operational losses.    
- Protect confidential client information.    
- Provide remediation recommendations that address the actual root cause.    
- Include assessment limitations so the client understands what was and was not tested.    
---
## 10. Key Takeaways

- Reporting is the final communication and documentation phase of a penetration testing engagement.    
- It consolidates relevant results from all assessment phases.    
- A professional report combines technical details, evidence, risk assessment, and remediation guidance.    
- CVE helps identify publicly disclosed vulnerabilities.    
- CVSS helps communicate technical vulnerability severity.    
- Business impact explains the consequences for the organization.    
- A professional layout improves readability and reflects the quality of the assessment.    
- A useful report must help the client understand, prioritize, and remediate security weaknesses.   
---
## 11. Official References
1. **NIST SP 800-115 – Technical Guide to Information Security Testing and Assessment:**  
   [https://csrc.nist.gov/pubs/sp/800/115/final](https://csrc.nist.gov/pubs/sp/800/115/final)    
2. **PTES – Penetration Testing Execution Standard:**  
   [http://www.pentest-standard.org/](http://www.pentest-standard.org/)    
3. **OWASP Web Security Testing Guide:**  
   [https://owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/)    
4. **FIRST – Common Vulnerability Scoring System:**  
   [https://www.first.org/cvss/](https://www.first.org/cvss/)    
5. **CVE Program:**  
   [https://www.cve.org/](https://www.cve.org/)    
6. **National Vulnerability Database:**  
   [https://nvd.nist.gov/](https://nvd.nist.gov/)    
---
**— 🦅 CYBER PHANTOM**  
🧠 Learn | Build | Protect  
💻 Code | Secure | Defend  
☢️ Growth | Development | Empowerment