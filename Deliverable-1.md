# 1. Introduction
## 1.1. Purpose
The main objective of this project is to develop a software solution called QTA (Quicker Ticket Assistant) to address the medical device company's critical need to efficiently record and manage technical support calls received from their customers. Currently, the company lacks a centralized system to document and track these interactions, resulting in inefficiencies and loss of valuable information.

QTA will be a web application designed to automate and streamline the process of managing technical support calls. Its goal is to allow technical support staff to easily create electronic tickets for each incoming call. Each ticket will include all call details, such as customer information, problem description, categorization, priority and current status.
## 1.2. Scope
QTA (Quicker Ticket Assitant) is a request management system. This web-based system will log and manage calls received by the technical support line of a medical device company. 

The main objective of this product is to establish an order and record in the flow of calls received by the company so that it can offer its services in an agile and effective way. The development of this system can provide great benefits, such as improved customer service, greater operational efficiency, time and resource savings, follow-up on specific cases, and a useful history for future reference.
## 1.3. Product Overview
### 1.3.1. Product Perspective
The QTA (Quicker Ticket Assistant) software is a stand-alone application designed specifically for the efficient management of technical support calls in the medical device company. Although the QTA software is a stand-alone product, it interfaces with other elements within the company's larger technical support system.

* System Interfaces:
The QTA software interfaces with enterprise call logging systems and databases to receive information about technical support calls. In addition, it integrates reporting functionality with data analysis systems to provide valuable trend and efficiency information.

* User Interfaces:
The users of the QTA software are the members of the technical support team. The user interface provides the ability to log and manage calls, update ticket statuses.

* Hardware Interfaces:
While QTA is primarily a web application, it could interact with network-related hardware and servers on which it runs.

* Software Interfaces:
QTA software communicates with enterprise databases to store and retrieve call and ticket information.

* Communications Interfaces:
QTA software requires connectivity to the company's internal network to access relevant systems and databases. In addition, users access the application through web browsers, which implies the need for an Internet connection.

* Memory:
The QTA software uses memory to temporarily store user data and details of support calls in process. However, it does not require large amounts of memory, as it relies on accessing data stored in external databases.

* Operations:
QTA software allows users to log calls, generate tickets, update statuses and assign resolutions. The main operations involve ticket management and analytics generation.

* Site Adequacy Requirements:
The QTA application is accessible through web browsers, which means that users must have access to the company's internal network. In addition, the user interface must be compatible with different devices and browsers to ensure usability in various environments.
### 1.3.2 Product Functions
The main functions of the system are

**Call Logging:**
Allows users to enter details of technical support calls, including customer information, problem description and category.

**Ticket creation:**
Automate the creation of electronic tickets from recorded call information. Assign unique tracking numbers to each ticket.

**Ticket management:**
Provide an interface for support agents to view, update and track the progress of assigned tickets. Change the status of tickets and add follow-up notes.

System conditions and restrictions are:

**Secure access:** Access to the system will be protected to ensure information security.

**Browser compatibility:** The system shall be compatible with a variety of web browsers.

**Scalability:** The system shall be able to handle an increasing volume of support calls without reducing performance.

**Availability:** The system shall be available for use during service hours.
### 1.3.3 User Characteristics
The intended users of the product are members of the technical support team of a medical equipment company. These users have technical knowledge and experience in troubleshooting problems related to the company's medical products. Specific characteristics of these users include:

**Technical expertise:** Technical support team users have experience in diagnosing and resolving technical problems in medical devices.

**Technical expertise:** Familiarity with medical and technical support terminology, enabling them to understand and appropriately address reported problems.

**Technology proficiency:** Highly skilled in the use of computer applications and technical tools.

**High workload:** They manage a heavy workload and need to be efficient in handling multiple support tickets.

It should be noted that the customers of the medical equipment company use the application indirectly as they provide the information and the tickets generated are directed to them.
### 1.3.4 Limitations
There are several limitations and considerations that need to be taken into account when developing the QTA application:


**Quality Requirements:** Reliability and availability are critical to the success of the application. Users rely on the application being available at all times and for the data to be accurate and consistent.

**Criticality of the Request:** Since the system is used to manage technical support calls, any failure in the application could impact the team's ability to timely address customer issues.

**Security and Protection**: The application will contain sensitive information about customers and technical issues. Strong security measures need to be in place to protect the data from unauthorized access.

**Physical/Mental Considerations:** Users in the technical support team might experience high workloads and periods of stress. The application should be designed in a way that is user-friendly and reduces the possibility of human errors.

**Limitations Due to Control Functions:**

1. **Device Integration:** The software may face limitations in compatibility with certain hardware types, which could restrict its ability to communicate with external devices and systems.

2. **Scalability:** There is a possibility that the software might not handle large volumes of data or devices simultaneously, limiting its ability to scale according to future demands.

3. **Real-time Updates:** Latency constraints due to network or performance issues could limit the software's ability to provide real-time updates and immediate responses.

4. **Platform Compatibility:** Limitations in compatibility with different platforms, such as operating systems or mobile devices, could restrict the software's accessibility and usability across diverse environments.

5. **Regulations and Standards:** The need to comply with specific regulations could limit the software's flexibility and necessitate adaptations to meet safety regulations and industry standards.
## 1.4. Definitions
**QTA:** This is the name of the product is being developed and it means Quicker Ticket Assistant
# 2. References
The QTA (Quicker Ticket Assistant) software is intended to address a number of problems currently faced by Quidel Ortho regarding the management of technical support calls. These issues are described in detail below:  

  

**Lack of Centralization and Consistency in Documentation:** The absence of a centralized system for documenting calls makes it difficult to identify trends, make informed decisions, and efficiently resolve recurring issues.  

  

**Inefficient Ticket Creation:** Manual data entry for ticket creation consumes valuable support agent time. This manual process is not only prone to errors, but also slows down responsiveness to customers, which affects customer satisfaction and prolongs resolution times.  

  

**Ticket Tracking Difficulty:** Manually tracking tickets and their current status is a cumbersome process. Support agents must search and update information in multiple locations, which increases the likelihood of errors and delays in problem resolution.  

  

**Loss of Valuable Information:** The lack of a centralized management system usually results in the occasional loss of important information about customer problems and the solutions provided. This not only compromises the quality of service, but also impedes the ability to analyze and learn from past incidents.  

  

**Need for Fast and Effective Resolution:** In the medical device arena, speed and efficiency in problem resolution are critical. Unresolved or delayed problems can have a negative impact on patient health and customer confidence in the company's products.  

  

QTA software aims to address these issues by automating and significantly improving the support ticket management process. By centralizing documentation, streamlining ticket creation and tracking, and providing a complete view of support interactions, the software is expected to solve these challenges and lead to an overall improvement in efficiency, service quality and customer satisfaction.  

Some types of software that may be relevant when developing the project proposed in this paper are:  

  

**Zendesk:** This is a popular ticket management software that is widely used for customer support. It provides functionality for logging, managing and tracking support tickets. It could serve as a reference for ticket creation and ticket management functions.  

  

**Jira Service Management:** An IT service management and customer support solution that enables ticket creation, tracking and resolution. Could provide examples of how to efficiently manage tickets and their tracking.  

***Support Call Log Entry Form:*** [Text].

**Customer Name:** [Text]
Contact Number:** [Phone Number] **Problem Description: [Descriptive Text] **Problem Description: [Descriptive Text] **Support Call Log Entry Form
Problem Description:** [Descriptive Text] **Problem Category:** [Drop down list] **Problem Category:** [Drop down list
**Problem Category:** [Drop-down list with options such as "Hardware", "Software", "Network", etc.] **Priority:** [Drop-down list with options such as "Hardware", "Software", "Network", etc.]
**Priority:** [Drop down list with options like "High", "Medium", "Low"]
**Date and Time of the Call:** [Date and Time] [Date and Time] [Date and Time] [Date and Time] [Date and Time] [Date and Time] [Date and Time
Additional Information:** [Free field for additional notes] **Outbound Format for Ticket Creation


***Electronic Ticket Creation Output Format:*** [Free field for additional notes] ***Ticket #: TS-2023-001

**Ticket #:** TS-2023-001
**Creation Date:** August 14, 2023.
**Customer:** Customer Name
**Category:** Hardware
**Priority:** High
**Status:** Pending
**Description of Problem:** Detailed description of the problem provided by the customer.
**Notes:** Additional information provided by the support agent.

Translated with www.DeepL.com/Translator (free version)

 

**Special Packaging and Fulfillment Instructions for QTA (Quicker Ticket Assistant)**  

  

**Authentication and Authorization:** QTA must implement a robust authentication system and user roles to ensure that only authorized users have access to specific functions and data.  

  

***Export and Legal Compliance:*** 

**Local and International Regulatory Compliance:** Prior to any implementation in new environments or jurisdictions, a review should be conducted to ensure that the software complies with relevant local and international regulations in terms of data privacy, cyber security and export.  

  

***Initial Configuration and Loading:*** 

**Database:** Prior to implementation, a suitable database must be configured to store ticket information and customer information. A configuration guide will be provided to establish the necessary tables and relationships.  

  

**Server Configuration:** It must be ensured that the servers on which QTA will be installed meet the operating system and hardware requirements. Detailed installation and configuration instructions will be provided in a separate document.  

  

***Access Restrictions:*** 

**Roles and Permissions:** The system must allow the assignment of specific roles and permissions for different users. Administrators must be able to configure and manage these roles according to defined access policies. 

# 3. Specific Requirements
## 3.1. External Interfaces
## 3.2. Functions
## 3.3. Usability Requirements
## 3.4. Performance Requirements
## 3.5. Logical Database Requirements
## 3.6. Design Constrains