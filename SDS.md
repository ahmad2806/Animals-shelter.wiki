# Introduction Document Goals
This document will describe in detail the software architecture and design of the project.In this document we will describe the structure of the various classes.This document will provide several views of the system design to facilitate communication and understanding of the system. we will intends to capture and pass on the significant architectural and design decisions made for this project.

# Main Goals
1. Planning the system correctly and efficiently.
1. Preparation of neat code divided into organized structures.
1. Checking the correctness of the software design.
1. Preparing an orderly structure so that we can write a neat code divided into organized structures.
1. To set an anchor for the readiness of our functional application.
1. Check the correctness of the structure.
# Main Product Features & Capabilities
||Main Capability|Capability Description|Risks Level|
|---|-------|----|-----|
|1|Register to the system|The Admin need to be able to register new accounts to the system with certain permission|High|
|2|Login to the system|all the users including the admin must login to the system  |High|
|3|specify the permission for each user |The admin can add or remove a permission for the new or exist user|low|
|4|Add/remove volunteer|The admin or the volunteer manager can add or remove volunteer from the database|medium|
|5|add/remove/edit donor/adopter|the same as the volunteer the user who can access can do several things|medium|
|6|advanced search|every user can search based on a certain filters|Low|
|7|create new event |each model has an event feature and the users who can access to this model can add new event|medium|
|8| reminder |a reminder notification for coming soon events | medium|
# Related Documentation
[Risks Management.](https://github.com/ahmad2806/Animals-shelter/wiki/Risks-Management#risks-management)

[User manual.](https://github.com/ahmad2806/Animals-shelter/wiki/User-Manual)
# UML Modeling
* Deployment Diagrams
 ![Deployment Diagrams](https://i.imgur.com/0PsoOJE.png)
 ##  This diagram describes the connection between the front-end and the back-end. 
when the user want to add new data to the program the web browser sends http request to the server about that changes, and the changes sent to the MongoDB from the server by the API that we will build using node.js 

***

* Crc Cards
![Crc Cards](https://image.ibb.co/kfjMWc/crc_cards_Page_1.jpg)
## These cards describe some of our important classes and the collaboration between them.
this helped us to understand the relations between classes that we think will help us building the app 

***

* Class Diagram
![Class Diagram](https://i.imgur.com/ToeMZtM.png)
## This class diagram describe how the classes are connected to each other what functions and attributes each one of them has 

***

* Add volunteer Sequence Diagram 
![Add volunteer Sequence Diagram ](https://image.ibb.co/gD4ORc/add_sequenc.jpg)
## In this sequence we describe one of our main function that needed in the app, and that to add new volunteer.
when the manager connect to the app by login to the system, if he has permissions to add new volunteers he can simple fill the required fields and push them to the MongoDB 
# Persistence
* After creating the application(project) by using Angular the information or data that will be needed to save in database will be stored in a list of objects.
* by installing the Express in VS-Code and Node.js we will create the API and create a webserver that serving the API and create a service.js
* We will be using the MongoDB Node.js driver to connect from Node.js to MongoDB database.
* We will be using the MongoDB client to connect to MongoDB database and insert the details to a collection.
# Non-functional Requirements
The design suggested in this document is related to the following non-functional requirements:
* Login connection will not take more than 7 Seconds (the list of system users is not more that 10 user so it it won't take time to check if the input is right or not ,and the connection to the database not going to take more 2 seconds (we checked that))
* Only The admin can create a new users.(there going to be a window for the admin only to add new users)
* Product usage language in Hebrew.
* every user can enter to a certain models based on the permission the admin gave. (will do that by showing the user what the admin the model that the admin gave permission for and hide  all the rest )
# Initial Test Planing
we will check the application every time we change or add methods
* opening the website from different browsers and different screens sizes to make sure that the design is working good
* access as the admin user checking that all the features are working correct
* make a new user from the admin and check the features they have according to the permissions that the admin gave them
* making sure that the data is saved in the database as original without changing anything
* checking the reminder and the notifications are working correct for all events type