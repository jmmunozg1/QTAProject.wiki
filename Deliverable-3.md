# 1. Architecture & Data 
## 1.1. Deployment Diagram
[![Deployment-diagram.png](https://i.postimg.cc/T1rXPxWn/Deployment-diagram.png)](https://postimg.cc/y3YGfwjN)
## 1.2. Component Diagram 
[![Component-diagram-1-copia.png](https://i.postimg.cc/02P6sQgk/Component-diagram-1-copia.png)](https://postimg.cc/grtcyGkQ)
## 1.3. Data Model
[![Database-Diagram.jpg](https://i.postimg.cc/XXMyB8mC/Database-Diagram.jpg)](https://postimg.cc/CnNKWjFh)
### **Data dictionary**
**Table: User**
* **user_id**: (Type: INTEGER, Primary key)
* **userName**: (Type: VARCHAR(50))
* **password**: (Type: VARCHAR(50))

**Table: Customer**
* **customer_id**: (Type: INTEGER, Primary key)
* **user_id**: (Type: INTEGER, Foreign key from 'User')
* **customerName**: (Type: VARCHAR(50))
* **contactNumber**: (Type: INTEGER)
* **emailAdress**: (Type: VARCHAR(30))
* **place**: (Type: VARCHAR(50))

**Table: SupportAgent**
* **supportAgent_id**: (Type: INTEGER, Primary key)
* **user_id**: (Type: INTEGER, Foreign key from 'User')

**Table: supportCall**
* **call_id**: (Type: INTEGER, Primary key)
* **customerName**: (Type: VARCHAR(50), Foreign key from 'Customer')
* **supportAgent_id**: (Type: INTEGER, Foreign key from 'supportAgent')
* **callDate**: (Type: DATE)
* **callHour**: (Type: INTEGER)
* **elapsedTime**: (Type: INTEGER)
* **problemDescription**: (Type: VARCHAR(100))
* **ticket_id**: (Type: INTEGER, Foreign key from 'Ticket')

**Table: Ticket**
* **ticket_id**: (Type:INTEGER, Primary key)
* ** ticket_number**: (Type: VARCHAR(20))
* **creationDate**: (Type: DATE)
* **priority**: (Type: VARCHAR(20))
* **Discussion**: (Type: VARCHAR(50))
* **supportAgent_id**: (Type: INTEGER, Foreign key from 'supportAgent')
* **customer_id**: (Type: INTEGER, Foreign key from 'Customer')
* **state**: (Type: VARCHAR(15))
* **source**: (Type: VARCHAR(15))
* **equipment**: (Type: VARCHAR(15))
* **1st-follow-up**: (Type: VARCHAR(100))
* **2st-follow-up**: (Type: VARCHAR(100))
* **3st-follow-up**: (Type: VARCHAR(100))

**Relations**:
* A **user** can be a **customer** or a **support agent**
* A **customer** can make **many calls**, therefore **many tickets** can be assigned to him.
* A **support agent** can handle **many calls** and therefore create **many tickets**.
* **One ticket** can have **many support calls**, due to the three follow-ups.

**Restrictions**:
* The ticket priority can only take values from a predefined list (e.g. Urgent, Very Important, Important and Regular).
* The ticket status can only take values from a drop-down list (New, In Progress, Completed).
* Ticket follow-ups can only be completed if the ticket has been previously created.
* The elapsed time takes values from a stopwatch.

# 2. Corporate image
[![sloganqta.png](https://i.postimg.cc/vHC9kqXy/sloganqta.png)](https://postimg.cc/VdBdbF3Z)
* **Why this logo?:**
The QTA Logo Is A Green Heart With A Heartbeat Behind It. The Heart Represents The Care And Attention Given To Patients, While The Heartbeat Represents The Efficiency And Effectiveness Of The System. The Logo Is A Symbol Of Hope And Optimism, And Represents The Belief That QTA Can Help Improve Healthcare And The Quality Of Life For Patients.
* **Why this Slogan?:**
The Slogan "Do More, Wait Less" Encapsulates The Essence Of Our Request Management System, QTA. With QTA, Users Can Accomplish A Greater Number Of Tasks In Less Time, Boosting Productivity And Efficiency. Furthermore, The Wait Time For Responses Is Significantly Reduced, Providing A More Agile And Satisfying Experience For Users.
# 3. Video
[Deliveravle 3 - QTA Project](https://youtu.be/Q8rPLB2UKGE?si=gI0ezEGPOxOSa-9f)
# 4. Project Management
## 4.1. Backlog
[Backlog QTA Project](https://github.com/users/jmmunozg1/projects/3)
* In this link you will find the Backlog of our project with updated tasks and responsibles, also acceptance criteria were included for each selected, In progress and done tasks.
## 4.2. Weekly Meetings
[Meetings](https://github.com/jmmunozg1/QTAProject/wiki/Meetings)
* In this link you can access the team meetings. The last three meetings indicate what has been developed for this sprint.
## 4.3. Retrospective
* **What should we continue to do?**:
 We should continue to meet every week to discuss the functionalities that we will develop, and it is also important to gather information from the internet or other sources, such as the monitors or directly with the teacher.
* **What should we start doing?**:
 We should start developing everything related to data analytics oriented to our project. On the other hand, we should define whether to implement the database inside or outside the server.
* **What should we stop doing?**:
 We should stop procrastinating on the most important functions of our project.
# 5. Sprint Review
The sprint review is made during class time