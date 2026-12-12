# Pre-Engagement in Penetration Testing

## 1. What Is Pre-Engagement?
**Pre-Engagement** is the initial phase of a penetration testing engagement in which the penetration tester and the organization establish the requirements, objectives, scope, authorization, rules, and boundaries of the security assessment.

It also involves understanding the asset's business logic and functionality to determine its purpose, how it operates, and how it supports the organization's business activities.

Before conducting technical security testing, the tester needs to understand what the organization wants to assess, which assets are involved, what activities are permitted, and what limitations must be followed.

**In simple words:**
Pre-Engagement is about understanding the business purpose and functionality of an asset, defining what needs to be tested, obtaining permission, and establishing the conditions under which the penetration test will be conducted.

### Why Is Pre-Engagement Important?
Pre-Engagement provides a clear foundation for a penetration testing engagement.

It helps penetration testers:
- Understand the asset's business purpose.    
- Understand its functionality and workflows.    
- Identify critical business operations.    
- Understand the organization's security objectives.    
- Define assessment scope and boundaries.    
- Obtain proper authorization.    
- Establish testing rules and restrictions.    
- Identify operational risks.    
- Plan testing activities.    
- Maintain clear communication with the organization.    

---

## 2. Main Focus of Pre-Engagement

### Business Logic and Functionality of the Asset
The primary focus of Pre-Engagement in this class was understanding the business logic and functionality of the asset.

Before testing an asset, a penetration tester should understand its purpose, intended behaviour, business rules, and operational requirements.

This understanding helps the tester identify important components and determine which areas may require security assessment.

### 2.1 Understanding Business Logic
**Business logic** refers to the rules, conditions, and processes that control how an application or system operates to achieve its intended business objectives.

It defines how the system processes user requests, applies business rules, and produces expected results.

Business logic determines what users can do, what conditions must be satisfied, and how different operations are handled.

**Example: E-commerce Application**
An e-commerce application may have the following business rules:
- Customers must register or log in to access certain features.    
- Customers can add products to their shopping carts.    
- Orders must follow a defined checkout process.    
- Payments must be validated before orders are confirmed.    
- Customers should only access their own order information.    
- Refund requests must follow the organization's refund policy.    
- Administrators have additional permissions to manage products and orders.    

Understanding these rules helps a penetration tester identify security requirements and areas where incorrect implementation could introduce vulnerabilities.

### 2.2 Understanding Asset Functionality
**Asset functionality** refers to the features, services, and operations provided by a system, application, or other technology asset.

A penetration tester should understand how the asset operates under normal conditions and how users interact with it.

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

Understanding these functions helps the tester identify important application components, user interactions, and business workflows.

### 2.3 Understanding the Relationship Between Business Logic and Functionality
Business logic and functionality are closely related, but they are not the same.

|Business Logic|Functionality|
|---|---|
|Defines the rules and conditions of the system.|Defines the features and operations provided by the system.|
|Explains how operations should behave.|Explains what users can do.|
|Focuses on business requirements and processes.|Focuses on application features and behaviour.|
|Example: Only authorized customers can access their own orders.|Example: Customers can view their order history.|

**Simple example:**
- Functionality: A customer can request a refund.    
- Business logic: A refund is permitted only when the order meets the organization's refund conditions.    

Understanding both helps identify possible business logic and access-control weaknesses.

---

## 3. Understanding the Asset During Pre-Engagement
An asset is a system, application, network, device, service, or other resource that has value to an organization.

During Pre-Engagement, the tester should understand the asset from a business and operational perspective.

Important areas include:
### 3.1 Asset Purpose
Understand why the asset exists and what business problem it solves.

Questions:
- What is the asset?    
- Why does the organization use it?    
- What business objectives does it support?    
- What services does it provide?    

### 3.2 Intended Users
Identify the individuals or groups who interact with the asset.

Examples:
- Customers.    
- Employees.    
- Administrators.    
- Managers.    
- External service providers.    

### 3.3 User Roles and Permissions
Understand the different roles and their expected access levels.

Examples:
- Guest user.    
- Registered customer.    
- Employee.    
- Administrator.    
- Super administrator.    

### 3.4 Business Workflows
Understand the processes through which users perform different operations.

Examples:
- Registration and account creation.    
- Login and authentication.    
- Product purchasing.    
- Payment processing.    
- Order management.    
- Refund processing.    

### 3.5 Data and Information
Understand the types of information processed, stored, or transmitted by the asset.

Examples:
- Personal information.    
- Customer records.    
- Payment-related information.    
- Business documents.    
- Account credentials.    
- Transaction records.    

### 3.6 Critical Business Operations
Identify the functions that are important to the organization's operations.

Examples:
- Payment processing.    
- Customer account management.    
- Financial transactions.    
- Order processing.    
- Business data management.    

These areas help the tester understand which functions may have a greater business impact if compromised.

---

## 4. Important Activities During Pre-Engagement
Pre-Engagement involves more than understanding business logic and functionality. It also establishes the formal requirements and boundaries of a penetration testing engagement.

### 4.1 Understanding Client Requirements
The tester should understand what the organization expects from the security assessment.

Questions:
- Why does the organization require a penetration test?    
- What security concerns does it have?    
- Which assets need assessment?    
- What are the expected outcomes?    
- Are there specific compliance or security requirements?    

### 4.2 Defining Assessment Objectives
Assessment objectives describe what the penetration test is intended to achieve.

Examples:
- Identify security vulnerabilities.    
- Assess web application security.    
- Evaluate network security.    
- Assess authentication and authorization mechanisms.    
- Identify weaknesses in business logic.    
- Evaluate the effectiveness of selected security controls.    

Objectives should be clear and aligned with the organization's security requirements.

### 4.3 Defining Scope
**Scope** defines the assets, systems, activities, and boundaries included in the penetration testing engagement.

Examples of in-scope assets:
- Websites.    
- Web applications.    
- APIs.    
- Servers.    
- Network devices.    
- Cloud infrastructure.    
- Specific IP addresses and domains.    

It is equally important to identify out-of-scope assets that must not be tested.

Scope should clearly define:
- Authorized target assets.    
- In-scope domains and IP addresses.    
- Included applications and services.    
- Excluded systems.    
- Permitted testing activities.    
- Testing limitations.    

### 4.4 Obtaining Authorization
Written authorization must be obtained before conducting security testing.

Authorization establishes that the tester has permission to assess the specified assets and perform the agreed testing activities.

Important considerations:
- Identify the authorized organization or asset owner.    
- Obtain written permission.    
- Clearly document authorized assets.    
- Define permitted testing activities.    
- Obtain required third-party permissions when applicable.    
- Retain evidence of authorization.    

**Important:** Permission from an organization does not automatically authorize testing systems owned or controlled by unrelated third parties.

### 4.5 Establishing Rules of Engagement (RoE)
**Rules of Engagement (RoE)** define how the penetration test will be conducted.

They establish the operational rules, restrictions, and procedures that the testing team must follow.

Typical elements include:
- Permitted testing activities.    
- Prohibited testing activities.    
- Testing schedule.    
- Testing methods.    
- Operational restrictions.    
- Emergency contacts.    
- Communication procedures.    
- Incident escalation procedures.    
- Evidence-handling requirements.    
- Conditions for pausing or stopping testing.    

The RoE helps prevent misunderstandings and reduces the risk of unintended disruption.

### 4.6 Identifying Constraints and Risks
The tester should understand operational limitations and potential risks before testing begins.

Examples:
- Production environment restrictions.    
- Testing time limitations.    
- System availability requirements.    
- Restrictions on destructive testing.    
- Sensitive data handling requirements.    
- Third-party service dependencies.    
- Potential service disruption.    
- Legal and regulatory requirements.    

### 4.7 Establishing Communication Procedures
Clear communication between the organization and the testing team is essential.

Important details include:
- Primary point of contact.    
- Technical point of contact.    
- Emergency contact.    
- Reporting procedures.    
- Vulnerability escalation procedures.    
- Incident notification process.    
- Testing status updates.    

### 4.8 Planning the Assessment
Assessment planning establishes how the penetration test will be organized and performed.

It may include:
- Assessment methodology.    
- Testing approach.    
- Required resources.    
- Testing tools.    
- Team responsibilities.    
- Assessment timeline.    
- Testing environment.    
- Deliverables.    
- Reporting requirements.    

---

## 5. Important Documents in Pre-Engagement
Several documents may be prepared or agreed upon before a penetration testing engagement.

### 5.1 Statement of Work (SOW)
A **Statement of Work (SOW)** describes the agreed services and work to be performed during the engagement.

It may include:
- Project objectives.    
- Scope of work.    
- Deliverables.    
- Timeline.    
- Responsibilities.    
- Commercial terms.    
- Acceptance criteria.    

### 5.2 Authorization Letter
An authorization letter provides formal permission to conduct the agreed security assessment.

It should identify the relevant organization, authorized testing party, assets, and permitted activities.

### 5.3 Rules of Engagement (RoE)
The RoE document defines the operational boundaries and conditions under which testing is permitted.

### 5.4 Assessment Plan
An assessment plan describes the planned testing activities and related requirements.

It may include:
- Assessment scope.    
- Testing approach.    
- Authorized personnel.    
- Assessment schedule.    
- Testing logistics.    
- Data handling procedures.    
- Incident handling procedures.    

### 5.5 Non-Disclosure Agreement (NDA)
A **Non-Disclosure Agreement (NDA)** establishes confidentiality obligations for information shared during an engagement.

It may cover:
- Sensitive business information.    
- Customer information.    
- Technical documentation.    
- Security findings.    
- Assessment evidence.    
- Internal organizational information.    

**Note:** These documents serve different purposes. Their exact names, formats, and legal requirements depend on the engagement and applicable agreements.

---

## 6. Practical Example: Pre-Engagement for an E-commerce Application

Consider an organization that wants a penetration test of its e-commerce website.

### Step 1: Understand the Business Purpose
The tester identifies that the website provides online shopping services.

Its main business operations include:
- Customer registration.    
- Product browsing.    
- Shopping cart management.    
- Payment processing.    
- Order tracking.    
- Refund management.    

### Step 2: Understand Business Logic
The tester studies the rules controlling the application.

Examples:
- Customers should access only their own accounts.    
- Payments must be validated before orders are confirmed.    
- Customers must follow the defined refund policy.    
- Administrators have additional privileges.    
- Orders must follow the approved purchasing workflow.    

### Step 3: Understand Asset Functionality
The tester identifies the available application features.

Examples:
- Login page.    
- Registration page.    
- Password reset.    
- Product search.    
- Shopping cart.    
- Checkout page.    
- Payment interface.    
- Customer dashboard.    
- Administrator dashboard.    

### Step 4: Define Assessment Objectives
The organization wants to assess:
- Authentication security.    
- Authorization controls.    
- Business logic security.    
- Input validation.    
- API security.    
- Sensitive data exposure.    

### Step 5: Define Scope
The parties agree on:
- Which website and APIs are included.    
- Which environments are authorized.    
- Which systems are excluded.    
- Which testing activities are permitted.    

### Step 6: Obtain Authorization
The organization provides written permission for the agreed assessment.

### Step 7: Establish Rules of Engagement
The parties agree on:
- Testing schedule.    
- Permitted techniques.    
- Prohibited activities.    
- Emergency contacts.    
- Incident escalation procedures.    
- Data handling requirements.    

### Step 8: Plan the Assessment
The testing team prepares its approach, assigns responsibilities, confirms resources, and establishes reporting requirements.

**Result:**
The penetration tester has a clear understanding of the asset's business purpose, functionality, assessment objectives, authorization, scope, and operational boundaries.

This provides a proper foundation for subsequent testing activities.

---

## 7. Difference Between Pre-Engagement and Reconnaissance
Pre-Engagement and Reconnaissance are related but serve different purposes.

|Area|Pre-Engagement|Reconnaissance|
|---|---|---|
|Main focus|Business logic and functionality|Technical functionality, flaws, architecture, and usage|
|Perspective|Business and operational|Technical and security|
|Main question|What does the asset do and why?|How is the asset technically built and operated?|
|Understanding|Business objectives, workflows, users, and rules|Technologies, infrastructure, services, and architecture|
|Purpose|Establish engagement requirements and assessment boundaries|Gather technical intelligence about the target|
|Main outcome|Defined objectives, scope, authorization, and assessment context|Technical information about the target environment|

### Simple Way to Remember

**Pre-Engagement:**
Understand the business purpose and functionality of the asset, establish assessment requirements, and define testing boundaries.

**Reconnaissance:**
Understand the technical structure, technologies, architecture, and behavior of the asset.

**Important distinction:** Pre-Engagement establishes the conditions under which testing may occur. Reconnaissance gathers information about the authorized target. Reconnaissance is not permission to test or exploit an asset.

---

## 8. Importance of Pre-Engagement in Penetration Testing
Pre-Engagement is essential because it establishes the foundation of a professional penetration testing engagement.

Its benefits include:
- Clear understanding of business objectives.    
- Better understanding of asset functionality.    
- Identification of critical business operations.    
- Proper assessment planning.    
- Clearly defined scope and boundaries.    
- Formal authorization for testing.    
- Reduced risk of unintended disruption.    
- Better coordination between the client and testing team.    
- Protection of sensitive information.    
- Clear testing expectations.    
- More relevant findings and recommendations.    
- Better quality assessment reports.    

Without proper Pre-Engagement, a penetration tester may misunderstand the target, test unauthorized assets, disrupt business operations, or deliver an assessment that does not meet the organization's requirements.

---

## 9. Common Mistakes to Avoid
- Starting technical testing without written authorization.    
- Assuming that permission to test one asset includes related third-party systems.    
- Defining scope only through verbal communication.    
- Ignoring out-of-scope assets.    
- Failing to understand important business workflows.    
- Ignoring user roles and access requirements.    
- Conducting destructive testing without explicit permission.    
- Ignoring production environment risks.    
- Failing to establish emergency contacts.    
- Collecting or retaining sensitive information without proper handling procedures.    
- Continuing testing when the activity exceeds the agreed scope.    
- Treating a suspected weakness as a confirmed vulnerability without validation.    

---

## 10. Key Takeaways
- Pre-Engagement is an important initial phase of a penetration testing engagement.    
- Its primary focus in Class 04 was understanding the business logic and functionality of the asset.    
- Business logic defines the rules and processes controlling how an application operates.    
- Asset functionality describes the features and operations provided by the asset.    
- Understanding user roles, workflows, and critical business operations helps identify important security requirements.    
- Pre-Engagement also establishes objectives, scope, authorization, Rules of Engagement, constraints, and communication procedures.    
- Written authorization is essential before conducting security testing.    
- Scope defines what can and cannot be tested.    
- Rules of Engagement establish the operational boundaries of the assessment.    
- Assessment planning helps organize the testing activities.    
- Pre-Engagement and Reconnaissance have different but complementary purposes.    
- Proper Pre-Engagement helps ensure that penetration testing is authorized, controlled, and aligned with business objectives.    

---

## 11. References and Further Reading

### 1. Penetration Testing Execution Standard (PTES)
Official PTES website:
[http://www.pentest-standard.org/](http://www.pentest-standard.org/)
Pre-Engagement Interactions:
[http://www.pentest-standard.org/index.php/Pre-engagement](http://www.pentest-standard.org/index.php/Pre-engagement)

### 2. NIST SP 800-115
**Technical Guide to Information Security Testing and Assessment**
Provides guidance on planning and conducting technical security assessments, developing assessment plans, defining testing boundaries, and establishing Rules of Engagement.
[https://csrc.nist.gov/pubs/sp/800/115/final](https://csrc.nist.gov/pubs/sp/800/115/final)

### 3. NIST SP 800-115 – Assessment Plan Development
Provides guidance on documenting assessment activities, scope, authorized systems, permitted testing, logistics, data handling, and incident procedures.
[https://nvlpubs.nist.gov/nistpubs/Legacy/SP/NISTspecialpublication800-115.pdf](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/NISTspecialpublication800-115.pdf)

### 4. OWASP Web Security Testing Guide (WSTG)
Provides guidance for assessing web application and web service security.
[https://owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/)

---

## Note Information
- **Topic:** Pre-Engagement    
- **Course:** MasaudSec Academy – Ethical Hacking Fundamentals    
- **Class:** 05    
- **Primary Focus:** Business Logic and Functionality of the Asset    
- **Category:** Offensive Security / Penetration Testing    
- **Note Type:** Theoretical Reference Note    
- **Publication Status:** Personal Learning Documentation – Not a Public Write-up    

---

— 🦅 CYBER PHANTOM  
🧠 Learn | Build | Protect  
💻 Code | Secure | Defend  
☢️ Growth | Development | Empowerment