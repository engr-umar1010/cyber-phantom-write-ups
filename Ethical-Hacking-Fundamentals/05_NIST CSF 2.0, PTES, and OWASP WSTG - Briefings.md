# Cybersecurity Testing Methodologies – Briefing & Overview

## Introduction: Methodologies of Engagement
When organizations hire cybersecurity companies or security professionals to conduct security testing engagements, they use established frameworks, standards, and testing guides to perform the work in a structured and professional manner.

These resources provide guidance for planning, conducting, assessing, and reporting cybersecurity activities.

### Three Important Methodologies
1. **NIST CSF 2.0:** Cybersecurity risk management at the organizational level. 
2. **PTES:** A structured approach to conducting penetration testing engagements. 
3. **OWASP WSTG:** A guide for testing the security of web applications and web services. 

### Why Are These Methodologies Used?
They help organizations and security professionals to:
- Follow structured and consistent testing approaches. 
- Define objectives, scope, and testing requirements. 
- Improve security testing coverage. 
- Identify and assess security weaknesses. 
- Maintain professional testing practices. 
- Prepare clear and structured reports. 
- Improve communication and cooperation between organizations. 
- Make security assessment results easier to understand and compare. 

---
## 1. NIST Cybersecurity Framework (CSF) 2.0

### What Is NIST CSF 2.0?
**NIST CSF 2.0** is a cybersecurity risk management framework developed by the National Institute of Standards and Technology (NIST).

It helps organizations of different sizes and types understand, assess, manage, and reduce their cybersecurity risks.

It provides six core functions:
### Six Core Functions

|Function|Code|Description|
|---|---|---|
|Govern|GV|Establish and oversee the organization's cybersecurity risk management strategy, policies, and responsibilities.|
|Identify|ID|Understand organizational assets, systems, risks, and vulnerabilities.|
|Protect|PR|Implement safeguards to protect systems, information, and assets.|
|Detect|DE|Identify potential cybersecurity threats and security incidents.|
|Respond|RS|Take appropriate action to contain and manage cybersecurity incidents.|
|Recover|RC|Restore affected systems, services, and operations after an incident.|

### Purpose
NIST CSF 2.0 focuses on managing cybersecurity risks across an entire organization, whether it is a startup, small business, or large enterprise.

**Important:** These six functions are not six sequential steps. They are designed to work together continuously as part of an organization's cybersecurity risk management activities.

**Official Resource:** 
[https://www.nist.gov/cyberframework](https://www.nist.gov/cyberframework)

---
## 2. Penetration Testing Execution Standard (PTES)

### What Is PTES?
**PTES** stands for Penetration Testing Execution Standard.

It is a structured penetration testing standard developed by information security practitioners to provide a consistent approach to conducting penetration testing engagements.

It covers the process from initial client discussions and engagement planning to testing, post-exploitation activities, and final reporting.

### Seven Main Phases

|Phase|Description|
|---|---|
|1. Pre-engagement Interactions|Discuss requirements with the client and define objectives, scope, authorization, and rules of engagement.|
|2. Intelligence Gathering|Collect information about the target environment.|
|3. Threat Modeling|Identify important assets, potential threats, and possible attack scenarios.|
|4. Vulnerability Analysis|Identify and investigate potential security weaknesses.|
|5. Exploitation|Validate vulnerabilities through authorized exploitation.|
|6. Post Exploitation|Assess the impact of successful exploitation within the agreed scope.|
|7. Reporting|Document findings, evidence, risks, and remediation recommendations.|

### Purpose
PTES helps penetration testers conduct engagements in a structured and consistent manner.

It provides a common approach to testing and reporting, making the results easier for clients and other security professionals to understand.

**Official Resource:** 
[https://www.pentest-standard.org/](https://www.pentest-standard.org/)

---
## 3. OWASP Web Security Testing Guide (WSTG)

### What Is OWASP WSTG?
**OWASP WSTG** stands for Open Worldwide Application Security Project Web Security Testing Guide.

It is a comprehensive security testing guide developed by OWASP to help security professionals assess web applications and web services.

It provides testing guidance for different areas of web application security.

### Passive Testing
During passive testing, a tester explores the application as a normal user to understand its functionality, logic, and behavior.

The tester may observe:
- Application navigation and functionality. 
- HTTP requests and responses. 
- URLs and parameters. 
- Cookies and HTTP headers. 
- Available application features and access points. 
- Technologies and application components. 

The objective is to understand the application and identify areas that may require further testing.

### Active Testing
During active testing, a tester performs specific security tests to identify and validate potential vulnerabilities.

In the OWASP WSTG v4.2 structure, active testing is divided into 12 categories:

### 12 Web Application Security Testing Categories

|No.|Testing Category|Description|
|---|---|---|
|1|Information Gathering|Identify application entry points, technologies, and available information.|
|2|Configuration and Deployment Management Testing|Assess server configuration, deployment, and security settings.|
|3|Identity Management Testing|Examine how user identities and accounts are managed.|
|4|Authentication Testing|Test login mechanisms and user identity verification.|
|5|Authorization Testing|Check whether users can access only the resources and functions they are permitted to use.|
|6|Session Management Testing|Assess how application sessions are created, maintained, and terminated.|
|7|Input Validation Testing|Examine how applications handle and validate user input.|
|8|Error Handling|Assess how applications handle errors and exceptions.|
|9|Testing for Weak Cryptography|Identify weaknesses in cryptographic implementations and protection mechanisms.|
|10|Business Logic Testing|Examine application workflows and business rules for security weaknesses.|
|11|Client-Side Testing|Assess security issues in browser-side application components.|
|12|API Testing|Evaluate the security of application programming interfaces.|

### Purpose
OWASP WSTG provides practical guidance to web application penetration testers and security professionals.

It helps them assess web applications systematically instead of relying on random testing techniques.

**Official Resource:** 
[https://owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/)

---

## 5. Comparison of the Three Methodologies

|Resource|Main Focus|Primary Purpose|
|---|---|---|
|NIST CSF 2.0|Organizational cybersecurity|Manage cybersecurity risks across an organization.|
|PTES|Penetration testing|Structure penetration testing engagements.|
|OWASP WSTG|Web application security|Guide systematic web application security testing.|

### Simple Way to Remember
- **NIST CSF 2.0 = Organization Security** 
- **PTES = Penetration Testing** 
- **OWASP WSTG = Web Application Testing** 

### How They Can Work Together
An organization may use NIST CSF 2.0 to manage its overall cybersecurity risks, PTES to structure a penetration testing engagement, and OWASP WSTG to guide the detailed testing of its web applications.

These resources serve different purposes and can complement one another.

---

## 6. Important Notes
1. NIST CSF 2.0 is a cybersecurity risk management framework, not a step-by-step penetration testing methodology. 
2. PTES provides seven main phases for conducting penetration testing engagements. 
3. OWASP WSTG provides detailed guidance for testing web applications and web services. 
4. Authorization and an agreed testing scope are essential before conducting security tests. 
5. These resources are guides and frameworks, not guarantees that every vulnerability will be discovered. 

---
## 7. References
1. [NIST – Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework) 
2. [NIST – CSF 2.0 Frequently Asked Questions](https://www.nist.gov/cyberframework/faqs) 
3. [PTES – Penetration Testing Execution Standard](https://www.pentest-standard.org/) 
4. [OWASP – Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/) 
5. [OWASP WSTG v4.2 – Web Application Security Testing](https://owasp.org/www-project-web-security-testing-guide/v42/4-Web_Application_Security_Testing/) 

---
![[01_What Is Cybersecurity and Why It Matters-1797603101160.webp]]<div align="left">

— 🦅 CYBER PHANTOM <br>
🧠 Learn | Build | Protect <br>
💻 Code | Secure | Defend <br>
☢️ Growth | Development | Empowerment

</div>
