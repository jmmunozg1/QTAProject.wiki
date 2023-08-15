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
**QTA:** This is the name of the product is being developed and it means Quicker Ticket Assistant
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
## 3.2. Functions
1. El software debe permitir a los usuarios registrar nuevas llamadas de soporte técnico con información detallada, como el nombre del cliente y la descripción del problema.
2. El sistema debe generar automáticamente un número de seguimiento único para cada llamada registrada.
3. Los agentes de soporte técnico deben poder acceder a una lista de tickets asignados a ellos junto con su estado actual.
4. El software debe permitir a los usuarios actualizar el estado de los tickets, incluyendo opciones como "En Progreso", "Resuelto" y "Pendiente".
5. Los usuarios autorizados deben poder asignar y reasignar tickets a diferentes miembros del equipo de soporte.
6. El sistema debe permitir a los agentes agregar notas y soluciones implementadas en cada ticket para su futura referencia.
7. Los usuarios deben poder buscar y filtrar tickets por categoría, estado, número de seguimiento y otros criterios relevantes.
8. El software debe generar informes periódicos que muestren métricas clave, como el tiempo promedio de resolución y la carga de trabajo del equipo.
9. Se debe proporcionar una función de exportación para permitir a los usuarios descargar informes en formatos compatibles, como CSV, JSON, etc.
10. El sistema debe enviar notificaciones automáticas a los usuarios cuando se les asigne un nuevo ticket o cuando haya actualizaciones en los tickets existentes.
11. Los agentes deben poder crear y utilizar plantillas de respuestas predefinidas para agilizar la comunicación con los clientes.
12. El software debe proporcionar una interfaz intuitiva que permita a los usuarios ver y actualizar la información del cliente asociada con cada ticket.
13. Los usuarios deben poder editar los detalles de un ticket después de haber sido creado, siempre que estén autorizados.
14. El sistema debe rastrear y mostrar un historial de cambios y actualizaciones realizados en cada ticket para fines de auditoría.
15. Los usuarios deben poder acceder a la aplicación a través de navegadores web en dispositivos móviles, garantizando una experiencia de usuario consistente.
16. El software debe tener un proceso de recuperación de contraseña seguro para permitir a los usuarios restablecer sus contraseñas en caso de olvido.
17. Los administradores deben poder gestionar cuentas de usuarios, asignar roles y permisos, y desactivar cuentas según sea necesario.
18. El sistema debe funcionar en diferentes navegadores web populares, garantizando la accesibilidad desde diversas plataformas.
19. El software debe tener la capacidad de priorizar automáticamente los tickets en función de la categoría y la urgencia del problema.
20. El sistema debe permitir a los usuarios adjuntar archivos relevantes, como capturas de pantalla o documentos, al registrar una llamada de soporte técnico para proporcionar información adicional sobre el problema.
## 3.3. Usability Requirements
## 3.4. Performance Requirements
## 3.5. Logical Database Requirements
## 3.6. Design Constrains