# Requirements

##  Backlog
* Feed a bird : As a User I would like to feed birds
* Identify a bird : As a User I would like to identify what birds are living on my land

   ### Feed birds the appropriate amount 
   story points : 13

   ### Identify what birds 
   story points : 21

   ### MVP
   a database of different birds and what they eat that allows a user to input a name of the bird and the weight to receive the type of food as well as 
   the amount that should be dispensed

### Total story points  : 34


## todo:

* Make a database with local bird populations

* Make a database with types of food that the birds can eat 

* Link the data together using a bird as a input to receive type of food

* make a second value that determines amount that would be a multiplier based on size and bird species 

## Actor details
* User : a user is a broad term for every person who uses the app, admins are users and customers are users.
## Use Case Model
![Screenshot 2023-04-11 142531](https://user-images.githubusercontent.com/78034230/231268098-4593af31-080a-4316-8a84-938cd41d8545.png)

## Abuse Case Story
 * As a database attacker, I want to inject code into an input to alter data within the database in order to damage the reputation of the company.

## Abuse Case Model
![image](https://user-images.githubusercontent.com/78049195/229901024-f6f789be-22ce-449a-9d6d-707d83a82c53.png)

## Security Attacks

### Broken Access control 
* desc : Access control enforces policy such that users cannot act outside of their intended permissions. Failures typically lead to unauthorized information disclosure, modification, or destruction of all data or performing a business function outside the user's limits.  
* Ref : https://owasp.org/Top10/A01_2021-Broken_Access_Control/

### Cryptographic Failures
* desc : The first thing is to determine the protection needs of data in transit and at rest. For example, passwords, credit card numbers, health records, personal information, and business secrets require extra protection, mainly if that data falls under privacy laws, e.g., EU's General Data Protection Regulation (GDPR), or regulations, e.g., financial data protection such as PCI Data Security Standard (PCI DSS).
* Ref : https://owasp.org/Top10/A02_2021-Cryptographic_Failures/

### Injection
* desc : Hostile data is directly used or concatenated. The SQL or command contains the structure and malicious data in dynamic queries, commands, or stored procedures.
* Ref : https://owasp.org/Top10/A03_2021-Injection/

### Insecure Design
* desc : Insecure design is a broad category representing different weaknesses, expressed as “missing or ineffective control design.”
* Ref : https://owasp.org/Top10/A04_2021-Insecure_Design/

### Server-Side Request Forgery
* desc : SSRF flaws occur whenever a web application is fetching a remote resource without validating the user-supplied URL. It allows an attacker to coerce the application to send a crafted request to an unexpected destination, even when protected by a firewall, VPN, or another type of network access control list (ACL).
* Ref : https://owasp.org/Top10/A10_2021-Server-Side_Request_Forgery_%28SSRF%29/

# Technology Plan

**Mobile App**
* IOS: Tutorial
* Android: tutorial

***

**Application and Web Development**
* Java Script: Moderate
* React Native: Tutorial 

***

**Server**
* SQL: Small Scale  

***

# Technical Risk Severity


### Tech-R1
* Risk: Obtaining a database to train the feeder to accurately identify birds
* Mitigation: use small sample sizes to determine what works before training (new)
### Tech-R2
* Risk: Accurately determining the proper size and type of feed needed per bird species
* Mitigation: use pictures of the same bird species of different sizes, distances, and lighting when testing (new)
### Tech-R3
* Risk: Understanding how to store local data, organize it, and send it to a larger regional database for analysis 
* Mitigation: Hire an SQL consultant, and/or Open source AI and database(new)
## System architecture 
![image](https://user-images.githubusercontent.com/78049195/230170067-0950b25f-66d8-412d-8941-8185d8acaa09.png)
