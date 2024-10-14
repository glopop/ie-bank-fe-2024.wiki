## **INTRODUCTION**
### **PRODUCT DESCRIPTION**
1.1 PURPOSE 

The IE Bank Corp's Account Management System is being enhanced to accommodate new business needs and improve the overall quality of the software. This is made to extend the web application with additional features, as well as correct certain technical debts. This would make the system more reliable and scalable. Overall, this upgrade aims to improve the user experience, and can streamline the bank management process. The software, before enhancement, did not take into account the country, did not test enough and all http methods, and did not have safety with regards to the codes and their protection.

1.2 FEATURES AND CAPABILITIES

* Home Page: A user-friendly home page will be presented when users access the root URL of the web application. This page will serve as a welcome to the user, guiding users to the main functionalities such as viewing, creating, updating, and managing bank accounts.

* Country Field: The ability to add a new field, Country, to the existing bank account. Users will be able to submit the country information when creating a new account, ensuring data collection for better account management.

* Back-End API: The backend will be extended to accommodate this new field. The API will allow users to create, read, update, and delete accounts, now with country as part of the request.

* Testing and Monitoring: This is divided into unit and functional testing. There will be tests added to ensure the robust of the backend api, as well as azure insights to monitor the performance and provide usage patterns.


1.3 OBJECTIVE

1. To enhance the user interface by providing a home page and improve data handling by introducing the Country field into the bank accounts.
2. To ensure the system's reliability and maintainability by addressing the technical debt, implementing tests, and monitoring the application
3. To deploy a User Acceptance Testing (UAT) environment that closely mirrors the production environment, ensuring that any changes or new features can be tested before release.
4. To adopt the GitHub Flow workflow for efficient and structured software development.

1.4 WHY?

This software development is part of a strategic decision by IE Bank Corp to improve its digital infrastructure. By introducing these features, the bank aims to enhance the customer experience, comply with regulatory requirements through retaining country information and improve the efficiency of the bank's online account management system. The decision to implement GitHub Flow for branching and using Azure for monitoring aligns with safe, and innovative practices and ensures that the bank's IT infrastructure remains scalable and secure over time. 


## **ASSUMPTION AND CONSTRAINTS**
### **ASSUMPTIONS**
1.1 BASICS

We are in the position to assume the proper functionement, development and accessibility of the software for the bank system. Additionally, we are assuming the people in charge know Github and its workflow strategy, as well as mergings for the UAT deployment. We are assuming IE Bank Corp. will remain stable and accessible, which will help us make it scalable and maintain its usage. We are assuming the existing code does not have errors that will hinder our progress. We should assume there are no dependcy errors, and that libraries are supported. As to the team working on this, we assume they are qualified and available during the project timeline.

It is important to note that we assume the team has enough funds and appropriate subscription to maintain this project.

### **CONSTRAINTS**
1.2 BASICS

* The front end must be done through Vue.js
* The back end must be done through Flask
* The test database is SQLite
* The production database is PostgreSQL
* Github and Git must be used to store the code and deploy

The hardware used and the UAT environment include:
* Azure PostgreSQL Flexible server: Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max iops)
* Azure App Service Plan for Linux: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory)

Additionally (taking into account it must be done by October 14 2024)
* The project has to be budget friendly
* The budget may affect the amount of work that the infrastructure can handle
* The system must comply with banking industry regulations and security standards, including data privacy laws of customer data


