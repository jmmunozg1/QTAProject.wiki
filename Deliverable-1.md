# 1. Introduction
## 1.1. Purpose
The main objective of this project is to develop a software product that addresses the critical need of the medical device company "Quidel Ortho" to efficiently record and manage technical support calls received from its customers. Currently, the company lacks a system to document and track these interactions, resulting in inefficiencies and the loss of valuable information. QTA will be a web application designed to automate and streamline the process of managing technical support calls. Our goal is to improve and accelerate customer service through a request management system. 
## 1.2. Scope
QTA is a request management system. This web-based system will register and manage the calls received by the technical support line of a medical products company. What we want to achieve with this product is to establish an order and record in the flow of calls received by the company so that it can offer its services in an agile and efficient way. The development of this system can provide great benefits, such as improved customer service, greater operational efficiency, time and resource savings, tracking of specific cases and a useful history for future consultations.
# 1.3. Product Overview
### 1.3.1. Product perspective:
QTA software is a stand-alone application designed specifically for the effective management of support calls in the medical device enterprise. Although QTA software is a stand-alone product, it interfaces with other elements of the company's broader help desk system.

* **System interfaces:** 
QTA software interfaces with the company's call logging systems and databases to receive information about support calls. 

* **User interfaces:**
The users of the QTA software are the help desk team members. The user interface allows calls to be logged and managed and ticket status to be updated.

* **Hardware interfaces:** 
Although QTA is primarily a web application, it could interact with the hardware related to the network and servers on which it runs.

* **Software interfaces:** 
QTA software communicates with enterprise databases to store and retrieve call and ticket information.

* **Communications interfaces:** 
QTA software requires connectivity to the company's internal network to access relevant systems and databases. In addition, users access the application through web browsers, which implies the need for an Internet connection.

* **Memory:** 
QTA software uses memory to temporarily store user data and details of ongoing support calls. However, it does not require large amounts of memory, as it relies on accessing data stored in external databases.

* **Operations:** 
QTA software allows users to log calls, generate tickets, update statuses and assign resolutions.

* **Site suitability requirements:** 
The QTA application is accessible through web browsers, which means that users must have access to the company's internal network. In addition, the user interface must be cross-browser compatible to ensure usability in a variety of environments.
### 1.3.2 Product Functions
The main functions of the system are:

* **Call Logging:**
Allows users to enter details of technical support calls, including customer information, problem description and category.

* **Ticket creation:**
Automate the creation of electronic tickets from recorded call information. Assign unique tracking numbers to each ticket.

* **Ticket management:**
Provide an interface for support agents to view, update and track the progress of assigned tickets. Change the status of tickets and add follow-up notes.

System conditions and restrictions are:

* **Secure access:** Access to the system will be protected to ensure information security.

* **Browser compatibility:** The system shall be compatible with a variety of web browsers.

* **Scalability:** The system shall be able to handle an increasing volume of support calls without reducing performance.

* **Availability:** The system shall be available for use during service hours.
### 1.3.3 User Characteristics
The intended users of the product are members of the company's technical support team, which is comprised of call center agents, support engineers and supervisors. These users have technical knowledge and experience in troubleshooting problems related to the company's medical products. Specific characteristics of these users include:

* **Technical Expertise:** 
Technical support team users have experience in diagnosing and resolving technical problems in medical products.

* **Technology proficiency:** 
Highly proficient in the use of computer applications and technical tools.

* **High workload:** 
They manage a heavy workload and must be efficient in managing multiple support tickets.

It should be noted that the company's customers use the application indirectly, as they provide the information and the generated tickets are directed to them.
### 1.3.4 Limitations
There are several constraints and considerations to take into account when developing this product:

* **Quality requirements:**
Reliability and availability are critical to the success of the application. Users rely on the application to be available at all times and for the data to be accurate and consistent.

* **Criticality of the application:** 
Since the system is used to handle technical support calls, any failure in the application could affect the team's ability to resolve customer issues in a timely manner.

* **Safety and security:** 
The application will contain confidential customer and technical problem information. Strict security measures must be taken to protect the data from unauthorized access.

* **Physical and mental considerations:** 
Technical support team users may experience heavy workloads and periods of stress. The application should be designed to be easy to use and reduce the possibility of human error.

Limitations due to **control functions**:

* **Device integration:** 
The software may have compatibility limitations with certain types of hardware, which could restrict its ability to communicate with external devices and systems.

* **Scalability:** 
There is a possibility that the software may not be able to handle large volumes of data or devices simultaneously, limiting its ability to scale with future demands.

* **Real-time updates:** 
Latency constraints due to network or performance issues could limit the software's ability to provide real-time updates and immediate responses.

* **Regulations and standards:** 
The need to comply with specific regulations could limit the flexibility of the software and require adaptations to meet security regulations and industry standards.
## 1.4. Definitions
* **QTA:** This is the name of the product is being developed and it means Quicker Ticket Assistant
* **WebSocket:** is a technology that makes it possible to open an interactive communication session between the user's browser and a server.

# 2. References
Samples of inputs and outputs formats:

Support Call Log Input Form:

* **Customer Name:** 
[Text]
* **Contact Number:** 
[Phone Number]
* **Problem Description:** 
[Descriptive Text]
* **Problem Category:** 
[Drop-down list with options such as "Hardware", "Software", "Network", etc.]
* **Priority:** 
[Drop down list with options such as "High", "Medium", "Low"]
* **Status:**
[Drop down list with options such as "New", "Pending", "Completed"]
* **Date and Time of the Call:** 
[Date and Time]
* **Additional Information:** 
[Free field for additional notes]

Electronic Ticket Creation Output Format:

* **Ticket #:** 
TS-2023-001
* **Date of Creation:** 
August 14, 2023
* **Customer:** 
Customer Name
* **Description:** 
Detailed description of the problem provided by the customer.
* **Category:** 
Hardware
* **Priority:** 
High
* **Status:** 
Pending
* **Notes:** 
Additional information provided by the support agent.

It is important to mention some software products that are related to our objective, because they provide background and support information to the readers:

* **Zendesk:** This is a popular ticket management software that is widely used for customer support. It provides functionality for logging, managing and tracking support tickets. It could serve as a reference for ticket creation and ticket management functions.

* **Jira Service Management:** An IT service management and customer support solution that enables ticket creation, tracking and resolution. Could provide examples of how to efficiently manage tickets and their tracking.

The QTA software is intended to solve a number of problems currently faced by the company "Quidel Ortho" in relation to the management of technical assistance calls. These problems are described in detail below:

* **Lack of documentation:** 
The absence of a centralized system for documenting calls makes it difficult to identify trends, make informed decisions and efficiently resolve recurring issues.

* **Inefficient ticket creation:** 
Manual data entry for ticket creation consumes valuable support agent time. This manual process is not only error-prone, but also slows down responsiveness to customers, affecting customer satisfaction and prolonging resolution times.

* **Ticket tracking difficulty:** 
Manually tracking tickets and their current status is a cumbersome process. Support agents must search for and update information, which increases the likelihood of errors and delays in problem resolution.

* **Loss of valuable information:** 
The lack of a centralized management system often results in the occasional loss of important information about customer problems and solutions provided. This not only compromises the quality of service, but also prevents analysis and learning from past incidents.

* **Need for fast and efficient resolution:** 
In the medical device arena, speed and efficiency in problem resolution are critical. Unresolved or delayed issues can negatively impact patient health and customer confidence in the company's products.

* **Disorganization in request management:** 
The absence of a management system could lead to disorder in prioritizing and resolving problems. 

Special Packaging and Fulfillment Instructions for QTA:  

***Export and Legal Compliance:*** 

**Local and International Regulatory Compliance:** Prior to any implementation in new environments or jurisdictions, a review should be conducted to ensure that the software complies with relevant local and international regulations in terms of data privacy, cyber security and export.  

***Initial Configuration and Loading:*** 

* **Database:** Prior to implementation, a suitable database must be configured to store ticket information and customer information. A configuration guide will be provided to establish the necessary tables and relationships.  

* **Server Configuration:** It must be ensured that the servers on which QTA will be installed meet the operating system and hardware requirements. Detailed installation and configuration instructions will be provided in a separate document.  

***Access Restrictions:*** 

* **Roles and Permissions:** The system must allow the assignment of specific roles and permissions for different users. Administrators must be able to configure and manage these roles according to defined access policies. 

# 3. Specific Requirements
## 3.1. External Interfaces
The system could be integrated with external real-time communication interfaces, such as the WebSocket API. 
## 3.2. Functions
**FR01 - Creation of tickets:** 
The system shall allow users to create tickets with detailed information, such as customer name, problem description, date, priority, status and category.

**FR02 - Identifier assignment:** 
The system shall automatically generate a unique tracking number for each ticket.

**FR03 - Status update:** 
The system shall allow users to update the status of tickets, including options such as "In progress", "Resolved" and "Pending".

**FR04 - Ticket editing:** 
The system shall allow the user to edit the details of a ticket already created.

**FR05 - Ticket template:** 
The user should be able to use pre-defined response templates to streamline communication with customers

**FR06 - Category and priority display:** 
The system shall have the ability to display tickets according to ticket category and priority.

**FR07 - Search and filtering:** 
The user should be able to search and filter tickets by category, status, tracking number and priority.

**FR08 - Export reports:** 
If the "Export Report" function is implemented, the system shall allow the user to download reports in supported formats, such as CSV or JSON.

**FR09 - Timer:** 
After the user creates a ticket, the system must assign a counter to the ticket that changes color according to the elapsed time.

**FR10 - History:** 
The system shall be able to track and display a history of changes and updates made to each ticket.

**FR11 - Ticket assignment and reassignment:** 
If the user is authorized, the system must allow the user to assign and reassign tickets to different members of the support team.

**FR12 - Notifications:** 
The system should send automatic notifications to users when a new ticket is assigned to them or when there are updates to existing tickets.

**FR13 - Tickets assigned:** 
The user shall be able to access a list of assigned tickets.

**FR14 - Solutions history:** 
The system should allow users to add notes and implemented solutions to each ticket for future reference.

**FR15 - Accessibility:** 
The user shall be able to access the application through different web browsers, such as Google Chrome, Microsoft Edge and Firefox.

**FR16 - Reset password:** 
In case the user has forgotten his/her password, the system must allow the user to reset it.

**FR17 - Administrator permissions:** 
The system must allow administrators to manage user accounts, assign roles and permissions, and disable accounts as needed.

**FR18 - Statistics generation:** 
If a statistics section is included, the system should be able to generate periodic reports showing metrics such as average resolution time and team workload.

**FR19 - Communication channels:**
The system could have the ability to connect to communication tools, such as e-mail or live chat. 

**FR20 - Import files:** 
The system should allow users to attach relevant files, such as screenshots or documents.
## 3.3. Usability Requirements
**UR01 - Efficient Access to Functions:** The system must allow users to access any function in no more than three clicks, ensuring fast and efficient navigation at all times.

**UR02 - Clear and Understandable Labels:** Interface options and actions should be clearly labelled and easily understandable to users, avoiding ambiguous technical terms.

**UR03 - Immediate Visual Feedback:** The system should provide immediate visual feedback after users perform an action, such as confirmation that a ticket has been updated.

**UR04 - Screen Adaptability:** The interface must be responsive and adaptable to different screen sizes, ensuring that users have a consistent experience on devices of different dimensions.

**UR05 - Visual Interface Consistency:** The system interface must follow a consistent design and visual style across all screens and elements, ensuring a uniform and recognisable user experience at all times.
## 3.4. Performance Requirements

**Static Performance Requirements:**

**PR01 - Concurrent Terminal Capacity:** 
The system must be able to support a minimum of ten terminals concurrently.

**PR02 - Concurrent User Capacity:** 
The system must be able to handle a minimum of fifty concurrent users.

**PR03 - Database Capacity for Records:**
 The system must be able to handle a database with up to 1000 call records and support tickets.

**Dynamic performance requirements:**

**PR04 - Peak Hours Transaction Performance:**
 The system must be able to process at least 40 transactions (ticket creation and update) per minute during peak demand hours.

**PR05 - Maximum Load Call and Ticket Management:** 
Under peak load conditions, the system must be able to handle at least 100 support calls and generate tickets in one hour.

## 3.5. Logical Database Requirements
**Types of information used by the different functions:**

**LDR01 - Support Call Details Storage:** 
Details of support calls, including customer name, contact number, problem description and problem category, should be stored in the database.

**Frequency of use:**

**LDR02 - Support Call Entry Frequency:** 
Support call details should be entered into the database each time a customer places a call.
Access capabilities:

**LDR03 - Administrator Access Capability:** 
Users with "Administrator" roles must have full access to all system functions and data.

**LDR04 - Support Agent Access Restrictions:** 
Users with "Support Agent" roles should only be able to view and update requests assigned to them.

**Data entities and their relationships:**

**LDR05 - Ticket-Customer Entity Relationship:** 
The "Ticket" entity must be related to the "Customer" entity to maintain a record of each customer's support requests.

**LDR06 - Support Agent-Tickets Entity Relationship:** 
The "Support Agent" entity must be related to the "Tickets" entity to assign tickets to specific agents and track their activity.

**Integrity constraints:**

**LDR07 - Mandatory Field Integrity:** 
Mandatory fields, such as customer name and problem description, must not be empty when entering a new support call in the database.

**LDR08 - Ticket Status Constraint:**
 Ticket statuses can only be "New", "In Progress", "Completed" or "Pending", and values other than these are not allowed.

**Data retention requirements:**

**LDR09 - Support Call and Ticket Data Retention:** 
Support call and ticket records must be retained in the database for at least 2 years to meet possible regulatory requirements.

**LDR10 - User Activity and Ticket Change Record Retention:** 
Records of user activity and changes made to tickets must be retained in case of future problems.


## 3.6. Design Constrains
**DC01 - Server and Application Development with Django and Python:**
 Server creation and application development must be implemented with Django and Python.

**DC02 - Compliance with Medical Data Regulations:** 
Since sensitive medical and personal data will be handled, the system must comply with regulations such as HIPAA or other privacy and medical data security regulations.

**DC03 - Inclusion of IA for Data Analytics:** 
The system must include artificial intelligence for data analytics.
# 4. Video
[Link](https://youtu.be/wMtK4Y4zLz4)