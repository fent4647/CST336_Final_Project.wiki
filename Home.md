# Welcome to the CST336_Final_Project wiki!

# Vision Document

Vision Statement

Project Name: 
Sunday School System: allows parents to sign in & out their children and administrators to log & view children in the system.

Members: 
Maritza Abzun, Mitchell Thane Fenton, Cesar Galvan, Dale Garcia

Milestones:
Sign In Children - database records information
Sign Out Children - finds child and records action
Working User Interface - forms are being recorded

Project: 
We will be developing a web project that will assist administrators for a sunday school system. This will automate a manual system that allows parents to sign in their children to their church’s sunday school. The system will also help save and pull children information.

The system will monitor first time visitors. When they are a first time visitor, the system will take in vital information such as an emergency contact, food allergies, and special instructions. This information will be stored for administration records.

When an existing member of the sunday school is checked in, special instructions such as food allergies will be notified to the administrator. A log entry of when the child is checked in will be time stamped. The parent will then be given a confirmation code. That confirmation code will then will be needed for a child to be picked up from the sunday school for safety purposes. When a child is picked up, the system will record the time.  

The system will also give administrators features to look at previous log entries for past events, tracking children, other query searching and smaller features.

Technologies/Skills: 
Programming - php, javascript
MarkUp - CSS, HTML 
SQL Database
Heroku
Communication
GitHub

User Profiles:
Parent
The parent may have little technical background in using a keyboard and laptop.
They are responsible for entering valid information
They are to deliver data to the website to be stored for administrative purposes.
Invalid Information from the parent may cause problems

Administrator
An administrator will have minimal technology information and is knowledgeable of the system.
The administrator is responsible in keeping the system organized and to track parent information.
The administrator delivers valid information for the system to organize.
If the administrator does not know the system it will arise in invalid information.

Alternatives
An alternative to this system is to use the manual method. Administrators may have a spreadsheet or a sign in clipboard to monitor and record client needs. The downfall to these alternatives if the storing of data and monitoring old records. A manual system is open to more mistakes due to human error.

User Environment:
The system will work with about 25 to 45 parents. A parent will have about one to two minutes to enter and interact with the system. There will always be one administrator per system use/cycle. The administrator will work with the system for about two hours. The platform in use today is a manual process written on a clipboard. There are no other applications to integrate with.

Product Position Statement
For Sunday Schools Administrators
Who automate their new and old records
The system is a web product
That stores records into a database and takes care of manual records
Unlike pen and paper that need to be filed
Our product knows the system of the client and creates a user friendly interface for clients to create a more readable system for the administrator.

Summary of Capabilities
	Customer Benefit			Supporting Features
	Prompted Sign in			Parent Sign In
	Admin Control			        Admin Dashboard
	Record History			        Admin History
	Confirmation Number		        Admin Check Out
	Client Information			Child Contact Information

Features:
Ability to Sign In & Out Children
Determine a New Member in the System
Store Parent & Children Information
Validate & Log Administration Use
Enable Administrators to Search & View Children Currently in the System
Enable Administrators to View and Search Entry History

User Stories

Parent
As a parent, I want to be able to have an additional parent on file for my child so that all parents are accommodated.
As a parent, I want to be alerted when additional information is needed so that all emergency information is on file.
As a parent, I want to ensure my child for the day so that administrator know he or she is in the system.
As a parent, I want to have a confirmation number so that I can ensure my child is enrolled for the day.
As a parent, I want to know the terms and conditions so that I can abide by the rules.
As a parent, I want to sign up my child as a visitor.
As a parent, I want to enroll my child in the system so that I can be easily contacted.

Administrator
As an administrator, I want to be able to view special instructions for children enrolled so that it can notify the administrator.
As an administrator, I want to be able to view food allergies for enrolled children for their safety.
As an administrator, I want to be able to view a child’s information.
As an administrator, I want to be able to manually sign out a child in case a confirmation code is lost.
As an administrator, I want to be able to sign out a child using a confirmation code so that I can identify the correct child.
As an administrator, I want to see all the children in the system.
As an administrator, I want to view all current children enrolled.
As an administrator, I  want to assign a child to a confirmation code so that the code identifies the child and parent.

User Manual
At the welcome screen, their is an administration log in. The administrator creates a session for his or her use and for the parents.
They are then taken to the main menu where they can chose the role of a parent or administrator.
The parent path asks for the parents information. That information will let the system know if they are a returning member. It will retreive the child in relation to that parent. The parent then selects the children it wishes to enter. If the parent would like to add more children, there is an option to add more children and guests. The new children’s information will then be gathered.
When the parent is done with the forms, it will then direct them to a confirmation code screen. The administrator will then give the parent a confirmation code that should be entered either by the administrator or parent.
They will then be redirected the main menu.

The administrator path will ask for an administrator’s login credentials for a second time.
The screen will then be redirected to the main administrator dashboard.
The dashboard displays all current children enrolled.
In the chart of children, the children’s information will be displayed.
The administrator has a navigator that provides links to different actions.
They can select history, check out, or sign out.
The history displays all records of children in the system.
The checkout allows the administrator to select a child to be entered out of the system.
The sign out redirects the screen to the main menu as well as logs out the administrator from the admin dashboard.


Conclusion:
Develop a system that will help automate a manually written sunday school system. The system should meet the criteria and provide the functionality of the client. The system will benefit administration work and safety of children. 




# Mock Up
[MockUp Image](https://drive.google.com/file/d/0B3jC9b9iu4OOVFZ1T2pXcGxqYTJpWXpZd1lWbUFjekt2V3ZN/view?usp=sharing)

# Testing
Black Box Testing

# UML
[UML Diagrams](https://drive.google.com/file/d/0B3jC9b9iu4OOa1VGSFVkekVfNUk/view?usp=sharing)

# Planning
Pivotal Tracker was used to manage the collaborative planning and assignment tasks for this project.
Tasks and User Stories were created by the project manager for the client needs. They were then scored on difficulty and implementation. Group Members were then assigned a task who then reported by. The task were approved by the configuration manager.

# Configuration Manager
Thane Fenton took the role of configuration manager. Being the lead engineer, he knew what the project was capable of being integrated properly. All changes needed approval before pushing to the main branch.

# Automated Build Process and CI
Heroku was used to build the application using build scripts. When a github push was deployed, Heroku was then called to build the application. This took care of the continuous integration(CI). As members integrated their branches to the master, Heroku and Github took care of it. 

				
