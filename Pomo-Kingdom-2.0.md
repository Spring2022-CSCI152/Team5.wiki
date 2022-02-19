_The Pomodoro technique is a productivity technique used to break up focused work into timed intervals. 
<br /> Pomo Kingdom aims to reward these focused intervals with commonly found RPG game elements._
## 1. Introduction
### 1.1 Purpose:
Pomo Kingdom 2.0 is a timer that combines the Pomodoro technique with RPG elements to make focused learning more fun and interactive. The purpose of this wiki is to function as an information document of requirements in the development of Pomo Kingdom. The requirements later described in the wiki help create priorities and act as milestones during the development of the software.
### 1.2 Scope:
The Pomo Kingdom will be a web application to help users manage their tasks and encourage the user to work with the time they have rather than against it. In addition, the user will be able to access real-time reports showing how much time they have spent working on each task/subject, the amounts of tasks completed, and the total hours of task working for each day and month. Users will also be able to add one another to their friend's lists to track each other's progress. The web applications will be aesthetic and easy-to-use to inspire users to focus and complete their tasks.
 
List of Key Features:

* Pomodoro Timer with the ability to change the time for intervals and the current task
* Account login that saves user progress
* User gains experience and levels up as they use the timer more
* User gains items to match their progression
* Database that stores all of this data (account info, items gained, etc.)
* Having the front-end for the web app

##  2. Description

### 2.1 Project Architecture
This project follows the client-server architecture model. The three main components of this project are the web application, client, the server, and the database.

### 2.3 Server
A single server will be used to run webpage clients. This server will provide an API which allows both front-ends to access the database for the creation, retrieval, updating, and deletion of data. The API will do most of the heavy lifting required to format the data properly, such as password encryption/decryption, organizing the data into the proper fields, and formatting the entire user object on the creation of a user. With this server API, the client will be able to make simple requests to access the database which can make fairly intricate changes or retrieval of the stored data.