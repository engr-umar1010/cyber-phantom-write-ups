# OWASP Web Security Testing Guide (WSTG)

## 1. Introduction
**OWASP WSTG** stands for **Open Worldwide Application Security Project – Web Security Testing Guide**.

It is a comprehensive, open-source guide developed by OWASP to help security professionals, penetration testers, and developers assess the security of web applications and web services.

It provides structured testing techniques, procedures, and guidance for identifying potential security weaknesses in web applications.

**Primary Purpose:**
- Provide guidance for systematic web application security testing. 
- Help identify and assess web application vulnerabilities. 
- Establish consistent testing practices. 
- Improve web application security. 
- Support professional security assessments and reporting. 

## 2. Passive Testing and Active Testing
OWASP WSTG describes two broad approaches to web application testing: Passive Testing and Active Testing.

### 2.1 Passive Testing
**Passive Testing** involves exploring a web application like a normal user to understand its functionality, logic, structure, and behavior.

The tester observes the application without deliberately attempting to exploit vulnerabilities.

**Key Activities:**
- Explore application pages and functionality. 
- Understand application navigation and workflows. 
- Observe HTTP requests and responses. 
- Identify URLs and input parameters. 
- Observe cookies and HTTP headers. 
- Identify application access points. 
- Understand how the application handles user input. 

**Purpose:** Understand the application and identify areas that may require further security testing.

### 2.2 Active Testing
**Active Testing** involves performing specific security tests against the application to identify and validate potential vulnerabilities.

The tester uses appropriate testing techniques to assess different areas of web application security.

**Key Activities:**
- Test authentication mechanisms. 
- Examine authorization and access controls. 
- Assess session management. 
- Test input validation. 
- Investigate injection vulnerabilities. 
- Examine cryptographic implementations. 
- Assess business logic. 
- Test APIs and client-side components. 

**Purpose:** Identify and assess security weaknesses through structured testing.

**Important:** Testing must be conducted on authorized applications and within an agreed scope.

## 3. Twelve Web Application Security Testing Categories
In the WSTG v4.2 structure, active testing is divided into 12 main categories.

### 3.1 Information Gathering
Focuses on collecting information about the web application, its technologies, structure, and potential entry points.

**Examples:**
- Application discovery 
- Fingerprinting web servers 
- Identifying application technologies 
- Discovering application entry points 

### 3.2 Configuration and Deployment Management Testing
Focuses on identifying security weaknesses in server configurations, application deployment, and infrastructure settings.

**Examples:**
- Testing security configurations. 
- Checking unnecessary services. 
- Identifying exposed administrative interfaces. 
- Checking backup and temporary files. 

### 3.3 Identity Management Testing
Focuses on examining how an application manages user identities and accounts.

**Examples:**
- User registration testing. 
- Account provisioning. 
- Account enumeration. 
- User account management. 

### 3.4 Authentication Testing
Focuses on assessing how an application verifies user identities.

**Examples:**
- Testing login mechanisms. 
- Password policy assessment. 
- Account lockout testing. 
- Password reset functionality. 
- Multi-factor authentication assessment. 

### 3.5 Authorization Testing
Focuses on determining whether users can access only the resources and functions they are permitted to access.

**Examples:**
- Privilege escalation testing. 
- Horizontal access control testing. 
- Vertical access control testing. 
- Insecure Direct Object Reference (IDOR) testing. 

### 3.6 Session Management Testing
Focuses on examining how an application creates, maintains, and terminates user sessions.

**Examples:**
- Session token analysis. 
- Session expiration testing. 
- Session fixation testing. 
- Session hijacking risk assessment. 
- Cookie security testing. 

### 3.7 Input Validation Testing
Focuses on examining how an application accepts, validates, processes, and handles user input.

**Examples:**
- SQL Injection testing. 
- Cross-Site Scripting (XSS) testing. 
- Command Injection testing. 
- Input validation bypass testing. 

### 3.8 Error Handling
Focuses on examining how an application handles errors and exceptions.

**Examples:**
- Testing error messages. 
- Identifying information leakage. 
- Examining exception handling. 
- Assessing improper error handling. 

### 3.9 Testing for Weak Cryptography
Focuses on identifying weaknesses in the cryptographic mechanisms used by an application.

**Examples:**
- Weak encryption assessment. 
- Insecure cryptographic algorithms. 
- Improper key management. 
- Sensitive information transmitted through unencrypted channels. 

### 3.10 Business Logic Testing
Focuses on identifying security weaknesses in application workflows, business rules, and operational logic.

**Examples:**
- Workflow manipulation. 
- Payment process testing. 
- Transaction manipulation. 
- Business rule bypass testing. 

### 3.11 Client-Side Testing
Focuses on identifying security weaknesses in browser-side application components and client-side functionality.

**Examples:**
- DOM-based XSS testing. 
- JavaScript security assessment. 
- Cross-Origin Resource Sharing (CORS) testing. 
- Client-side resource manipulation. 
- Clickjacking testing. 

### 3.12 API Testing
Focuses on assessing the security of application programming interfaces (APIs).

**Examples:**
- API authentication testing. 
- API authorization testing. 
- Input validation testing. 
- Excessive data exposure assessment. 
- API access control testing. 
---
## Technique of Remembering the Order of 12 Web Application Security Testing Categories

**Mnemonic:** Invite Colleagues Ismail, Areeba And Sana In Event Conducted Beyond Cyber Attack

	I - Invite     -> Information Gathering
	C - Colleagues -> Configuration & Deployment Management
	I - Ismail     -> Identity Management
	A - Areeba     -> Authentication Testing
	A - And        -> Authorization Testing
	S - Sana       -> Session Management Testing
	I - In         -> Input Validation Testing
	E - Event      -> Error Handling
	C - Conducted  -> Cryptography
	B - Beyond     -> Business Logic Testing
	C - Cyber      -> Client-Side Testing
	A - Attack     -> API Testing


---
## 4. Summary of the Twelve Testing Categories

|No.|Category|Main Focus|
|---|---|---|
|1|Information Gathering|Application information and entry points|
|2|Configuration and Deployment Management|Server and application configuration|
|3|Identity Management|User identities and account management|
|4|Authentication|User identity verification|
|5|Authorization|Access control and permissions|
|6|Session Management|User sessions and session tokens|
|7|Input Validation|User input and injection vulnerabilities|
|8|Error Handling|Application errors and information leakage|
|9|Weak Cryptography|Cryptographic security|
|10|Business Logic|Application workflows and business rules|
|11|Client-Side Testing|Browser-side security|
|12|API Testing|API security|

## 5. Practical Example
Consider a company that hires a penetration tester to assess its web application.

The tester may use OWASP WSTG as a testing guide:
1. **Passive Testing:** Explore the application like a normal user and understand its functionality. 
2. **Information Gathering:** Identify application technologies, URLs, parameters, and entry points. 
3. **Authentication Testing:** Assess login and password reset mechanisms. 
4. **Authorization Testing:** Check whether users can access unauthorized resources. 
5. **Session Management Testing:** Examine session cookies and token handling. 
6. **Input Validation Testing:** Assess how the application handles user input. 
7. **API Testing:** Examine API authentication, authorization, and data handling. 
8. **Reporting:** Document findings, evidence, risks, and remediation recommendations. 

This is an illustrative workflow, not a mandatory fixed sequence.

## 6. Key Takeaway
OWASP WSTG is a practical guide for testing the security of web applications and web services.

It helps security professionals assess different areas of application security through structured testing techniques.

**Remember:**
- Passive Testing = Understand and explore the application. 
- Active Testing = Perform security tests to identify weaknesses. 
- 12 Categories = Different areas of web application security testing in WSTG v4.2. 

## 7. Version Information
This note follows **OWASP WSTG v4.2**, which contains the 12 testing categories covered in the course briefing.

OWASP is developing WSTG v5.0. The newer structure reorganizes the testing chapters, changes some category names, and introduces WebAssembly Testing.

When documenting practical work, always identify the WSTG version used so that test references remain clear.

## 8. Official References
1. [OWASP Web Security Testing Guide – Official Project](https://owasp.org/www-project-web-security-testing-guide/) 
2. [OWASP WSTG v4.2 – Web Application Security Testing](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/) 
3. [OWASP WSTG v4.2 – Introduction and Objectives](https://wstg.owasp.org/v4.2/4-Web_Application_Security_Testing/00-Introduction_and_Objectives/) 
4. [OWASP WSTG – Official GitHub Repository](https://github.com/OWASP/wstg) 

---

**Source:** MasaudSec Academy – Ethical Hacking Fundamentals 
**Topic:** OWASP Web Security Testing Guide (WSTG) 
**Reference Version:** 4.2