# Pre-Engagement and Reconnaissance

## 1. Introduction
In cybersecurity, particularly penetration testing, understanding an asset before conducting security assessments is important.

Before testing a system, application, or network, a penetration tester needs to understand its purpose, functionality, business requirements, and technical environment.

Two important activities in this process are:
1. **Pre-Engagement:** Understanding the business logic and functionality of the asset, along with defining the requirements and boundaries of the security assessment. 
2. **Reconnaissance:** Gathering information about the asset's technical functionality, architecture, technologies, usage, and potential weaknesses. 

Both activities help penetration testers understand the target environment and prepare for an effective security assessment.

---

## 2. Pre-Engagement

### What Is Pre-Engagement?
Pre-Engagement is the initial phase of a penetration testing engagement in which the tester and the organization establish the requirements, objectives, scope, authorization, and boundaries of the assessment.

It also involves understanding the asset's business logic and functionality to determine how the asset operates and what it is intended to achieve.

**In simple words:**
Pre-Engagement is about understanding what the asset does, why it exists, how it supports the business, and what the penetration tester is authorized to assess.

### Main Focus of Pre-Engagement

**Business Logic and Functionality of the Asset**
During Pre-Engagement, the penetration tester should understand the asset from a business and operational perspective.

Important areas include:
- Purpose of the asset. 
- Business objectives. 
- Services and functions provided. 
- Intended users. 
- User roles and permissions. 
- Business workflows. 
- Business rules and restrictions. 
- Data processed, stored, or transmitted. 
- Critical business operations. 
- Dependencies and integrations. 
- Expected system behaviour. 

### 2.1 Understanding Business Logic
Business logic refers to the rules, processes, and conditions that control how an application or system operates to achieve its intended business purpose.

It defines how users interact with the system and how the system processes their requests.

**Example: E-commerce Application**
An e-commerce application may contain the following business rules:
- Customers must register or log in before accessing certain features. 
- Customers can add products to their shopping carts. 
- Orders must follow a defined checkout process. 
- Payments must be validated before an order is confirmed. 
- Customers should only access their own order information. 
- Refunds must follow the organization's refund policy. 
- Administrators have additional privileges to manage products and orders. 

Understanding these rules helps a penetration tester identify security requirements and areas where incorrect implementation could create vulnerabilities.

### 2.2 Understanding Asset Functionality
Asset functionality refers to the features, services, and operations provided by a system or application.

A penetration tester should understand how the asset works under normal conditions.

**Example: E-commerce Application**
Its functionality may include:
- User registration. 
- Authentication and login. 
- Password recovery. 
- Product browsing. 
- Product searching. 
- Shopping cart management. 
- Checkout and payment processing. 
- Order tracking. 
- Refund requests. 
- Administrator dashboard. 

Understanding these features helps the tester identify the application's important components and interactions.

---

## 3. Important Activities During Pre-Engagement
Pre-Engagement involves more than understanding business logic and functionality. It also establishes the formal requirements of a penetration testing engagement.

### 3.1 Defining Assessment Objectives
Determine what the organization wants to achieve through the penetration test.

Examples:
- Identify security vulnerabilities. 
- Evaluate application security. 
- Assess network security. 
- Validate security controls. 
- Identify weaknesses in authentication and authorization. 
- Evaluate the security of critical business functions. 

### 3.2 Defining Scope
Scope defines which assets and activities are included in the assessment.

Examples:
- Websites. 
- Web applications. 
- APIs. 
- Servers. 
- Network devices. 
- Cloud infrastructure. 
- Specific IP addresses and domains. 

It is equally important to identify out-of-scope assets that must not be tested.

### 3.3 Obtaining Authorization
Written authorization must be obtained before conducting security testing.

It establishes permission to assess the specified assets and protects both the organization and the testing team by defining the authorized activities.

### 3.4 Establishing Rules of Engagement
Rules of Engagement (RoE) define how the penetration test will be conducted.

They may include:
- Permitted testing activities. 
- Prohibited activities. 
- Testing schedule. 
- Testing methods. 
- Operational restrictions. 
- Emergency contacts. 
- Incident escalation procedures. 
- Communication requirements. 
- Evidence-handling requirements. 

### 3.5 Identifying Constraints and Risks
The tester should understand operational limitations and potential risks before testing.

Examples:
- Production environment restrictions. 
- Testing time limitations. 
- Availability requirements. 
- Restrictions on destructive testing. 
- Sensitive data handling. 
- Third-party service dependencies. 
- Potential service disruption. 

### 3.6 Establishing Communication and Reporting
The organization and testing team should establish:
- Primary points of contact. 
- Technical contacts. 
- Emergency contacts. 
- Reporting format. 
- Reporting schedule. 
- Vulnerability escalation procedures. 
- Final report delivery requirements. 

---

## 4. Reconnaissance

### What Is Reconnaissance?
Reconnaissance is the process of gathering information about a target asset to understand its technical environment, architecture, functionality, technologies, and potential security weaknesses.

It helps penetration testers develop an understanding of the target's technical structure before proceeding with deeper security testing.

**In simple words:**
Reconnaissance is about understanding how the asset is technically built, how it operates, what technologies it uses, and what information can be discovered about it.

### Main Focus of Reconnaissance
**Technical Functionality, Flaws, Architecture, and Usage of the Asset**

Important areas include:
- Technical functionality. 
- System architecture. 
- Network architecture. 
- Operating systems. 
- Web servers. 
- Application frameworks. 
- Programming languages. 
- Domains and subdomains. 
- DNS records. 
- Open ports and running services. 
- Application endpoints. 
- APIs and integrations. 
- Authentication mechanisms. 
- Technical configurations. 
- Exposed information. 
- Potential security weaknesses. 

### Example: E-commerce Application
During reconnaissance, a penetration tester may investigate:
- Domain and subdomain information. 
- Web server technologies. 
- Application frameworks. 
- Operating system information, where discoverable. 
- DNS records. 
- Exposed network services. 
- HTTP headers. 
- Cookies and session mechanisms. 
- Publicly accessible API endpoints. 
- Application architecture. 
- Technology integrations. 
- Potentially exposed information. 

Reconnaissance may involve passive and active information gathering, depending on the engagement scope and authorization.

**Important:** Identifying a potential weakness during reconnaissance does not automatically mean that the weakness has been validated. Validation generally requires further assessment.

---

## 5. Difference Between Pre-Engagement and Reconnaissance
Although both activities help a penetration tester understand the target, their purposes are different.

| Area          | Pre-Engagement                                                   | Reconnaissance                                           |
| ------------- | ---------------------------------------------------------------- | -------------------------------------------------------- |
| Main focus    | Business logic and functionality                                 | Technical functionality, flaws, architecture, and usage  |
| Perspective   | Business and operational                                         | Technical and security                                   |
| Main question | What does the asset do and why?                                  | How is the asset technically built and operated?         |
| Understanding | Business objectives, workflows, users, and rules                 | Technologies, infrastructure, services, and architecture |
| Purpose       | Establish engagement requirements and understand the asset       | Gather technical intelligence about the target           |
| Main outcome  | Defined objectives, scope, authorization, and assessment context | Technical information about the target environment       |

### Simple Way to Remember

**Pre-Engagement:** 
Understand the business purpose and functionality of the asset.

**Reconnaissance:** 
Understand the technical structure and behaviour of the asset.

---

## 6. Practical Example: Understanding an E-commerce Application
Consider an organization that wants a penetration test of its e-commerce website.
### Stage 1: Pre-Engagement
The penetration tester first understands the business and operational aspects of the application.

Questions to consider:
- What is the purpose of the website? 
- What services does it provide? 
- Who are its intended users? 
- What user roles exist? 
- How does customer registration work? 
- How does the purchasing process work? 
- How are payments processed? 
- What business rules control refunds? 
- Which functions are critical to business operations? 
- Which assets are included in the assessment scope? 

The tester also establishes authorization, objectives, rules of engagement, restrictions, and communication procedures.

### Stage 2: Reconnaissance
After the relevant authorization and scope have been established, the tester gathers technical information.

Questions to consider:
- What technologies does the website use? 
- What web server is running? 
- What domains and subdomains are associated with the target? 
- What application endpoints are exposed? 
- What APIs are available? 
- How does authentication work? 
- What technical architecture can be identified? 
- Are there potentially exposed services or configurations? 

### Result
Pre-Engagement provides an understanding of the business purpose, functionality, and assessment boundaries.

Reconnaissance provides technical information about the target environment.

Together, they help prepare for subsequent penetration testing activities.

---

## 7. Importance of Pre-Engagement in Penetration Testing
Pre-Engagement is important because it establishes the foundation of a penetration testing engagement.

Its benefits include:
- Clear understanding of business objectives. 
- Better understanding of asset functionality. 
- Proper identification of critical business operations. 
- Clearly defined assessment scope. 
- Formal authorization for testing. 
- Reduced risk of unintended disruption. 
- Clear testing boundaries. 
- Better communication between the client and testing team. 
- More effective assessment planning. 
- More relevant findings and recommendations. 

Without proper Pre-Engagement, a penetration tester may misunderstand the target, test unauthorized assets, disrupt business operations, or conduct an assessment that does not meet the organization's requirements.

---

## 8. Important Considerations
- Understand the asset before conducting technical testing. 
- Business functionality and technical functionality are related but different concepts. 
- Always establish written authorization before security testing. 
- Clearly define in-scope and out-of-scope assets. 
- Follow the agreed Rules of Engagement. 
- Avoid activities that could disrupt business operations unless explicitly authorized. 
- Protect sensitive information discovered during the engagement. 
- Reconnaissance activities must also follow the agreed scope and restrictions. 
- A suspected weakness is not necessarily a confirmed vulnerability. 

---

## 9. Key Takeaways
- Pre-Engagement is an important initial phase of a penetration testing engagement. 
- Its main focus in this class was understanding the business logic and functionality of the asset. 
- Business logic defines the rules and processes that control how an application operates. 
- Asset functionality describes the features and operations provided by the asset. 
- Pre-Engagement also establishes objectives, scope, authorization, Rules of Engagement, constraints, and communication procedures. 
- Reconnaissance focuses on technical functionality, architecture, flaws, and usage of the asset. 
- Reconnaissance gathers technical information about the target environment. 
- Pre-Engagement and Reconnaissance serve different but complementary purposes. 
- Both contribute to effective and properly authorized penetration testing. 

---

## 10. References and Further Reading
1. **Penetration Testing Execution Standard (PTES) – Pre-engagement Interactions** 
 [http://www.pentest-standard.org/index.php/Pre-engagement](http://www.pentest-standard.org/index.php/Pre-engagement) 
2. **NIST SP 800-115 – Technical Guide to Information Security Testing and Assessment** 
 [https://csrc.nist.gov/pubs/sp/800/115/final](https://csrc.nist.gov/pubs/sp/800/115/final) 
3. **OWASP Web Security Testing Guide (WSTG)** 
 [https://owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/) 
4. **OWASP Web Security Testing Guide – Information Gathering** 
 [https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/](https://owasp.org/www-project-web-security-testing-guide/latest/4-Web_Application_Security_Testing/01-Information_Gathering/) 

---

## Note Information
- **Topic:** Pre-Engagement and Reconnaissance 
- **Course:** MasaudSec Academy – Ethical Hacking Fundamentals 
- **Class:** 04 
- **Primary Focus:** Pre-Engagement 
- **Secondary Topic:** Reconnaissance 
- **Category:** Offensive Security / Penetration Testing 
- **Note Type:** Theoretical Reference Note 
- **Publication Status:** Personal learning documentation – not a public write-up 

---

— 🦅 CYBER PHANTOM 
🧠 Learn | Build | Protect 
💻 Code | Secure | Defend 
☢️ Growth | Development | Empowerment