# Feathered Oasis Inception Model
 
## Requirements Model

### Product Users 
* Landlord: A person who owns land and wishes to increase the quality of the land by using a bird feeder 
* Bird Enthusiast: A person who likes birds and would like to use a bird feeder for their own enjoyment
* Conservationist: A person who is concerned about the health of the environment
* Concerned User: A person who uses the product 
* Concerned Admin: A person who is an authorized user who can edit what images the machine learning uses for bird identification 
### Backlog

* As a Landlord, I would like to identify what birds are living on my land
* As a Bird Enthusiast, I would like to feed birds
* As a Conservationist, I would like to track bird populations in the area
* As a Bird Enthusiast, I would like to see local birds being fed by the feeder
* As a Bird Enthusiast, I would like to keep bird populations healthy
* As a Conservationist, I would like to accurately dispense the accurate amount of food
* As a concerned User, I would like to make sure my gps location is not leaked
* As a concerned User, I would like to not have my user data leaked
* As a concerned Admin, I would like to make sure that any data uploaded to the regional database is secure.


### Use case Diagram
The following diagram shows how different users will use the application that links to the smart bird feeder

<img width="367" alt="image" src="https://user-images.githubusercontent.com/78034230/221983824-52a62dd7-50ca-498f-ab20-da44b173ed5b.png">


## Technology Plan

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

**Experience Rating Scale**
* None: No experience using technology
* Tutorial: Have worked through tutorials on the technology or have used the technology in a class
* Small Scale: Have completed a project for a class using the technology or completed a small program on your own to learn the technology.
* Moderate: Have used the technology in more that one class or have used in some job.
* Extensive: Have used the technology extensively on a job.

## Business Goals
* Bus-Mkt : create a market for smart bird feeders
* Bus-Val: providing data on the local bird population
* Bus-Usrs: provide an avenue to feed, identify and track birds.

## Risk Analysis
(added all)
## Business Risks
Bus-R-1: Breech in data security leaking gps, and picture data
 * Likelihood: M
 * Impact: H
 * Severity: M

Bus-R-2: increasing the population size of multiple bird species to a unsustainable amount 
 * Likelihood: L
 * Impact: M
 * Severity: L

Bus-R-3: Unforeseen loss in power in the system 
 * Likelihood: M
 * Impact: H
 * Severity: M

**Technical Risk Severity**


Tech-R1: Obtaining a database to train the feeder to accurately identify birds
 * Bus-Mkt: H
 * Bus-Val: H
 * Bus-Usrs: H

Tech-R2: Accurately determining the proper size and type of feed needed per bird species
 * Bus-Mkt: M
 * Bus-Val: L
 * Bus-Usrs: M

Tech-R3: Understanding how to store local data, organize it, in a way we are able to make a accurate reading based on the size of the region (new)
 * Bus-Mkt: L
 * Bus-Val: M
 * Bus-Usrs: M

## Risk Mitigation Plan
### Tech-R1
* Risk: Obtaining a database to train the feeder to accurately identify birds
* Mitigation: use small sample sizes to determine what works before training (new)
### Tech-R2
* Risk: Accurately determining the proper size and type of feed needed per bird species
* Mitigation: use pictures of the same bird species of different sizes, distanceses, and lighting when testing (new)
### Tech-R3
* Risk: Understanding how to store local data, organize it, and send it to a larger regional database for analysis 
* Mitigation: Hire an SQL consultant, and/or Open source AI and database(new)

## Effort Estimate

### Nominal Effort Calculations

Screen: Track Local birds | Complexity: Medium | Obj:5
***
Screen: Feed Local birds | Complexity: Simple | Obj:1
***
Screen: Identify Local birds | Complexity: Simple | Obj:2
***
Screen: Watch Birds Be Feed| Complexity: Simple | Obj:1
***
Screen: Pull data From local database | Complexity: Difficult | Obj:8
***
Screen: Review data Sent by databases | Complexity: Medium | Obj:5
## Components
AI       10 * 3 | Obj: 30
Database 5  * 3 | Obj: 15
Server   7  * 2 | Obj: 14
***
Total : 81

### Effort Estimate
PROD = Low 
we are not familiar with most of the technology we need to complete this project but we are familiar in the languages needed to accomplish the task/  
effort = (81*(1-0/100))/7 = 11.57 Person Months 

## Initial Architecture
<img width="596" alt="image" src="https://user-images.githubusercontent.com/78034230/221981764-666f735e-4c05-4bf7-9aaa-73dcf0c519c2.png">
