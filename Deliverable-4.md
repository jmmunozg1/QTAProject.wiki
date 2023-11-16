# 1. Project requirements
| Requirement identifier | Requirement | Developed (Yes/No) |
| :------------: | ------------ | :------------: |
|FR01|**Creation of tickets:** The system shall allow users to create tickets with detailed information, such as customer name, problem description, date, priority, status and category.|Yes|
|FR02|**Identifier assignment:** The system shall automatically generate a unique tracking number for each ticket.|Yes|
|FR03|**Status update:** The system shall allow users to update the status of tickets, including options such as "In progress", "Resolved" and "Pending".|Yes|
|FR04|**Ticket editing:** The system shall allow the user to edit the details of a ticket already created.|Yes|
|FR05|**Ticket template:** The user should be able to use pre-defined response templates to streamline communication with customers.|Yes|
|FR06|**Category and priority display:** The system shall have the ability to display tickets according to ticket category and priority.|Yes|
|FR07|**Search and filtering:** The user should be able to search and filter tickets by category, status, tracking number and priority.|Yes|
|FR08|**Export reports:** If the "Export Report" function is implemented, the system shall allow the user to download reports in supported formats, such as CSV.|Yes|
|FR09|**Timer:** After the user creates a ticket, the system must assign a counter to the ticket.|Yes|
|FR10|**History:** The system shall be able to track and display a history of changes and updates made to each ticket.|No|
|FR11|**Ticket assignment and reassignment:** If the user is authorized, the system must allow the user to assign and reassign tickets to different members of the support team.|Yes|
|FR12|**Notifications:** The system should send automatic notifications to users when a new ticket is assigned to them or when there are updates to existing tickets.|No|
|FR13|**Tickets assigned:** The user shall be able to access a list of assigned tickets.|Yes|
|FR14|**Solutions history:** The system should allow users to add notes and implemented solutions to each ticket for future reference.|Yes|
|FR15|**Accessibility:** The user shall be able to access the application through different web browsers, such as Google Chrome, Microsoft Edge and Firefox.|Yes|
|FR16|**Reset password:** In case the user has forgotten his/her password, the system must allow the user to reset it.|No|
|FR17|**Administrator permissions:** The system must allow administrators to manage user accounts, assign roles and permissions, and disable accounts as needed.|Yes|
|FR18|**Statistics generation:** If a statistics section is included, the system should be able to generate periodic reports showing metrics such as average resolution time and team workload.|Yes|
|FR19|**Communication channels:** The system could have the ability to connect to communication tools, such as e-mail or live chat.|No|
|FR20|**Import files:** The system should allow users to attach relevant files, such as screenshots or documents.|No|
|FR21|**Log in:**The application must have an authentication form.|Yes|

# 2. Poster
[![Poster-medicamentos-para-donar-ilustrado-azul.png](https://i.postimg.cc/dVnp0nsP/Poster-medicamentos-para-donar-ilustrado-azul.png)](https://postimg.cc/mPz8XY18)
# 3. System design
## 3.1. Logic view
[![Diagrama-en-blanco.png](https://i.postimg.cc/dQ6qps9D/Diagrama-en-blanco.png)](https://postimg.cc/fk3n0hph)
## 3.2. Data model
[![Database-Diagram.jpg](https://i.postimg.cc/XXMyB8mC/Database-Diagram.jpg)](https://postimg.cc/CnNKWjFh)
## 3.3. Implementation view
[![Component-diagram-1-copia.png](https://i.postimg.cc/02P6sQgk/Component-diagram-1-copia.png)](https://postimg.cc/grtcyGkQ)
## 3.4. Deployment view
[![Deployment-diagram.png](https://i.postimg.cc/T1rXPxWn/Deployment-diagram.png)](https://postimg.cc/y3YGfwjN)
# 4. Usability analysis
|Obervation|Possible improvement action|Improvement implementation (Yes/No)|
|----------|---------------------------|:-----------------------------------:|
|Users manually enter the id of each ticket|Generate the id of each ticket automatically|Yes|
|When a ticket is created there is no record of the user who created it|Once the ticket is created, the name of the user who created it will be saved|Yes|
|The user has to enter the priority and status of the ticket|Create drop-down lists for ticket priority and status with default options|Yes|
|The priority of the tickets is confusing and cannot be correctly differentiated|Define three priorities (High, Medium, Low) and differentiate by color (Red, Yellow, Green)|Yes|
|When registering or editing a ticket, the user does not have a button to undo this action|In each of these templates place a cancel button that redirects users to the main screen|Yes|

# 5. Future
Below is a list of functionalities that could be developed in the future for the application:
| Requirements  | 
| ------------ |
|**Task automation:** The system will have the ability to automatically update the status and priority of a ticket.|
|**Comment and evaluation system:** The application will allow users, specifically customers, to rate and comment on the resolution of their requests.|
|**Automatic escalation:** The application shall automatically identify and escalate high priority or long pending tickets.|
|**Event Calendar:** The application will allow users to schedule events and reminders related to tickets.|
|**Ticket tracking and response times:** The system must allow users (Customers) to know the current status of their ticket.|
|**Communication channels:** The system could have the ability to connect to communication tools, such as e-mail or live chat.|



# 6. Repository
[QTA Repository](https://github.com/jmmunozg1/QTAProject)
In this link you will find QTA Repository with each commit and README File.
# 7. Video
[Video - Deliverable 4 QTA Project](https://youtu.be/hpdULgfvcGk?si=fca8vgTkWW0FZHBU)
# 8. Project management 
## 8.1. Backlog
[QTA Backlog](https://github.com/users/jmmunozg1/projects/3)
## 8.2. Weekly meetings
[QTA Meetings](https://github.com/jmmunozg1/QTAProject/wiki/Meetings)
* From meeting number eight onwards it is indicated what has been developed for this sprint. 
## 8.3. Retrospective
* **What should we continue to do?**:
 We should continue to look for information on the Internet or from other sources, such as the teacher or people who are familiar with our software. On the other hand, we should continue working on the project, since from our point of view, it has a lot of potential.
* **What should we start doing?**:
 We should start to have a concrete vision of what we want for the future of this project, whether we will continue working on it or not. In addition, it is essential to take into account all constructive opinions of potential users to improve our aplication.
* **What should we stop doing?**:
We should stop procrastinating with project development and be more orderly with project documentation.
# 9. Sprint review
Review is made during class time.