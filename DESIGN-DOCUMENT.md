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

## **GENERAL SYSTEM DESCRIPTION**
### **CONTEXT**

1.1 SYSTEM CONTEXT
The IE Bank Account Management System allows users to manage their bank accounts through a web interface, using a Model-View-Controller architecture. It is made of a frontend, backend (IE Bank API), and a database (IE Bank Database - Azure Database for PostgreSQL).

The IE Bank Website is what allows users to access and interact with the web application. The backend is the controller, which handles all the requests from the front end. When the bank user takes an action which will then make an http request, the backend will call the API and perform the action in the database. In there, the data is stored for the sustem and the structure of the data, and updated by the backend to perform the proper request. This works together to make the web application work, through actions taken, updated models and updates views to reflect the changes.

1.2 INFRASTRUCTURE ARCHITECTURE DESIGN 


<img width="1430" alt="Screenshot 2024-10-14 at 23 06 51" src="https://github.com/user-attachments/assets/4df7b890-6238-4117-9d9c-f59a9f65addd">


1.3 ENVIRONMENT DESIGN

The app will be deployed to both development and UAT (user acceptance testing). The application is deployed to the development environment if the code is pushed on any branch, where we build the project first, and then run tests to ensure that the code is working. The project is deployed to the UAT environment when a pull request is made to merge into main, where we also build the project and run tests to ensure that the code is working. The UAT is used for end-user testing to ensure that the application meets the requirements before deployment. Both environment have their separate deployment of frontend, backend, and database. The frontend is deployed to an Azure App Service, the backend is deployed to an Azure App Service, and the database is deployed to an Azure Database for PostgreSQL. These resource also deploy with a Linux plan, which is a virtual machine that runs the operating system and the application. Both deployment are automated through Github actions through workflows where runner jobs are performed accordingly. 


1.4 RELEASE

The DEV is to be deployed first, preferably in the infra-be-fe sequence, followed by the UAT in the same order. The difference between the branches is that the DEV is deployed when a code is pushed to any branch, where the UAT is deployed when a pull request is made and merged into main branch. However the UAT is used for testing prior to production deployment. 


## **FUNCTIONAL REQUIREMENTS** 

**1. Home Page**
The home page should have links to the other pages and welcomes the user, allowing them to view their accounts.

**2. Create Account**
Users can open the web app and click on the "Create Account" button followed by a) Name b) Currency c) Country 
Source of Input: Manual data entry (name, currency, and country).
Validation: Name must be non-empty, valid currency, and country selected from a predefined list.
Output: Account created with confirmation and account number displayed.
Processing: Validate input fields, create account in the backend, store details in the database.

**3. All Account**
Frontend can retrieve a list of all accounts, account details such as account number, status, country
Source of Input: Internal system data (retrieved from the backend).
Validation: User must be authenticated to view accounts.
Output: List of all user accounts displayed in a table format.

**4. Account by ID**
Users can retrieve the details of account using the account number
Source of Input: Manual data entry (account number).
Validation: Check if the account exists and the user has permission to access it.
Output: Account details displayed or an error message if invalid.


**5. Currency Field Management**
Users can view which currencies each account supports on the webpage.
Source of input: System data backend
Validation: Check currency is valid
Output: System data from backend

**6. View Account Balance**
The system display the current balance of the user's bank account
Source of Input: Internal system data (retrieved from the backend).
Validation: Ensure the user is logged in and owns the account.
Output: Display current balance of the selected account.

**7. Account Status**
The user can check if their account is active or not
Source of Input: Internal system data (retrieved from the backend).
Validation: Ensure the user is authorized to view account status.
Output: Display account status (active/inactive).

**8. Delete**
The user can delete their account through their ID
Source of Input: Manual data entry (account ID).
Validation: Verify the account exists and that the user has permission to delete it.
Output: Account deletion confirmation or error message

**9. Name Change**
The user can update their account name
Source of Input: Manual data entry (new account name).
Validation: Ensure the new name is valid (non-empty).
Output: Success message or error message if validation fails.

**10. Backend Output**
When a get method is sent to the API it should respond with a JSON file listing all accounts and their details.
Source of Input: Internal system request.
Validation: Ensure API authentication.
Output: JSON response with all account details.

**11. Backend Unit Testing**
The backend functions should be tested independently
Source of Input: Automated testing scripts.
Validation: Ensure all backend methods return expected outputs for given inputs.
Output: Pass/fail status for each unit test.

**12. Functional Testing Backend**
The API routes should be tested to ensure that they are working
Source of Input: Automated testing scripts.
Validation: API routes must return the correct status and data.
Output: Pass/fail status for each route test

**13. Frontend Output**
The web app should be populated with the added bank accounts in real time
Source of Input: REST API events from the backend.
Validation: Ensure data matches the latest account state in the database.
Output: Real-time updates displayed on the user interface.

**14. Infrastructure Output**
The database should be able to store the account details, and the details should be retrieved
Source of Input: Backend API calls.
Validation: Ensure data integrity and availability.
Output: Data stored and retrieved from the database.

**15. Branch Security**
The main branch should have a branch protection rule that requires a pull request to merge into main
Source of Input: GitHub branch protection settings.
Validation: Pull requests must be reviewed and approved before merging.
Output: Only approved changes can be merged

**16. Automated Build and Testing BE**
Backend tested when it is built before we deploy to any environment
Source of Input: CI/CD pipeline triggers (e.g., code push).
Validation: All backend tests must pass before deployment.
Output: Pass/fail status for backend builds

**17. Automated Build and Testing FE**
Frontend tested when it is built before we deploy to any environment
Source of Input: CI/CD  
Validation: All frontend tests must pass before deployment.
Output: Pass/fail status for frontend builds

**18. Web Service Automation**
The resources in Azure should be provisioned when the project is deployed using the infrastructure as code files inside the infra
Source of Input: Infrastructure-as-code files.
Validation: Verify resources are deployed according to configuration.
Output: Provisioned resources

**19. DEV**
The development environment should be deployed automatically when code is pushed to any branch.
Source of Input: CI/CD pipeline triggers.
Validation: Check if code push initiates the deployment.
Output: Development environment is up-to-date

**20. UAT**
The UAT environment should be deployed automatically when a pull request is made to merge into main.
ource of Input: CI/CD pipeline triggers.
Validation: Ensure successful deployment to UAT environment.
Output: UAT environment is updated with the latest code



Requirements Traceability Matrix (RTM)
Purpose: This matrix will track each of the functional requirements against its corresponding implementation in the system, ensuring that all business needs are met and that testing covers each feature.
Columns:
Requirement ID (e.g., FR1, FR2…)
Description of Requirement
Source (e.g., business stakeholder)
Test Cases
Status (e.g., Implemented, Tested, Pending)

| **Req. ID** | **Requirement**                | **Source**              | **Test Case**                                              | **Status**  |
|-------------|---------------------------------|-------------------------|------------------------------------------------------------|-------------|
| FR1         | Home Page                      | Business      | Home page loads with links and welcome message              | Pending     |
| FR2         | Create Account                 | Business     | User can create account with name, currency, country         | Pending     |
| FR3         | All Accounts                   | Business     | All user accounts are listed with details                   | Pending     |
| FR4         | Account by ID                  | Business     | User can retrieve account details by account number          | Pending     |
| FR5         | Currency Field Management       | Business     | User can view supported currencies for accounts              | Pending     |
| FR6         | View Account Balance            | Business     | Account balance is displayed correctly                      | Pending     |
| FR7         | Account Status                 | Business     | Account status (active/inactive) is displayed                | Pending     |
| FR8         | Delete Account                 | Business     | User can delete account using account ID                    | Pending     |
| FR9         | Name Change                    | Business     | User can update account name                                | Pending     |
| FR10        | Backend Output                 | API Development Team     | JSON response contains all account details                  | Pending     |
| FR11        | Backend Unit Testing           | API Development Team     | Backend functions are tested independently                  | Pending     |
| FR12        | Functional Testing Backend      | API Development Team     | API routes are tested and functional                        | Pending     |
| FR13        | Frontend Output                | Business     | Frontend shows real-time updates                | Pending     |
| FR14        | Infrastructure Output          | Database Team            | Account details are stored and retrieved        | Pending     |
| FR15        | Branch Security                | DevOps Team              | Main branch has protection rules                   | Pending     |
| FR16        | Automated Build and Testing (BE)| DevOps Team              | Backend is tested during build                | Pending     |
| FR17        | Automated Build and Testing (FE)| DevOps Team              | Frontend is tested during build               | Pending     |
| FR18        | Web Service Automation (Azure)  | DevOps Team              | Azure resources are provisioned using IaC                   | Pending     |
| FR19        | DEV Environment Deployment      | DevOps Team              | Development environment is deployed           | Pending     |
| FR20        | UAT Environment Deployment      | DevOps Team              | UAT environment is deployed                   | Pending     |


## **NON FUNCTIONAL REQUIREMENT**
### **SECURITY**

Set up Azure App Service to require HTTPS and use SSL certificates, blocking any unsecured HTTP connections between the frontend and backend. Configure firewall rules for Azure Database for PostgreSQL to limit access to specific IP addresses, strengthening network security. Integrate Azure Active Directory with Azure Database for PostgreSQL to control user authentication and authorization, allowing only authorized users to access and modify the database. Leverage Azure Environment Variables to securely manage sensitive information like database connection strings, API keys, and credentials used by Azure App Service. Activate Azure App Service’s security features, including Web Application Firewall (WAF) and Azure AD authentication, to safeguard the application from common web vulnerabilities and ensure secure user access.

### **AVAILABILITY AND RELIABILITY**
Azure Application Insights should be set up to provide continuous monitoring of Azure App Services and Database for PostgreSQL, allowing for early detection of issues in building, deployment, or runtime processes. Configure Azure Monitor alerts to notify the support team of any problems with GitHub Actions, Azure App Services, or Azure Database for PostgreSQL. Azure App Services must be equipped with auto-scaling rules to ensure fast response times and efficient traffic handling during spikes. To improve performance and minimize failures, Azure Database for PostgreSQL should be configured with read replicas. Use Azure App Service deployment slots to implement blue-green deployments, reducing downtime during updates. Regular load testing should be performed using Azure Load Testing service to confirm the system’s ability to handle high traffic volumes, with a focus on the performance of both Azure App Services and Azure Database for PostgreSQL. Finally, Azure Advisor recommendations should be reviewed and applied regularly to optimize the performance and reliability of the infrastructure

### **RECOVERABILITY** 
Azure App Services and Azure Database for PostgreSQL should be easily accessible and automatically provisioned using Resource Manager templates of the infrastructure repository.
The backend (Azure App Service) should be capable of being rebuilt in a new App Service Plan if the current one becomes unavailable.
The frontend (also hosted on Azure App Service) should be able to be redeployed to a new instance if the current one fails.
The UAT environment's App Services and PostgreSQL database should be able to be reconstructed if the development environment is down.
The Azure Database for PostgreSQL should have point-in-time restore enabled, allowing for database recovery in case of data corruption or accidental deletion.
Azure App Service deployment slots should be utilized to enable quick rollbacks if a new deployment causes issues.
All Azure resources (App Services and PostgreSQL database) must be deployable automatically using GitHub Actions, leveraging Azure CLI or Azure PowerShell commands to ensure quick recovery and minimal manual intervention

### **BUSINESS CONTINUITY** 
Data redundancy should be implemented by storing a copy of the PostgreSQL database in multiple regional data centers for backup. Redundant systems, including load balancers and failover servers, must be used to reroute traffic during system failures. Regular disaster recovery drills should be conducted to test the recovery plan and ensure personnel readiness. A clear communication plan must inform users of service status, issues, and recovery timelines during disasters. SLAs with defined uptime and recovery objectives should be established to set expectations and maintain user trust.

### **COST** 
Azure PostgreSQL Flexible Server: Burstable, Standard_B1ms (1 vCore, 2 GiB memory, 640 max IOPS), with an estimated cost of approximately €25-30 per month per environment. To reduce costs, we can consider Azure Reserved Instances for 1-year or 3-year commitments.

Azure App Service Plan for Linux: Basic Service Plan, B1 (1 vCore, 1.75 GiB memory), with an estimated cost of approximately €13-15 per month per environment. Additionally, leveraging Azure Dev/Test pricing for non-production environments can help reduce costs.

Azure Application Insights: Free for the first 5 GB of data ingested per month, with an estimated cost of €0 assuming we stay within the free tier.

To further optimize costs, we can implement auto-scaling for the App Service to avoid over-provisioning during periods of low demand. Utilizing Azure's cost management features to set up cost alerts and budget tools will help monitor and manage any unexpected spending. Reviewing and optimizing data retention for logs and metrics will also minimize storage costs. If we exceed the free tier in Application Insights, we can implement API request batching or adjust polling intervals to reduce API calls. Additionally, exploring pricing differences between Azure regions might yield further savings.

Estimated Total Cost per environment (Production or UAT) is €38-45 per month, bringing the total for both environments to €76-90 per month

### **SYSTEM MAINTENANCE**

1. Regular software updates: Schedule routine updates to apply security patches and performance enhancements, ensuring minimal disruption to user access.
1. Monitoring system: Set up a system to monitor performance metrics, error logs, and overall system health, allowing for quick identification and resolution of issues.
1. User support: Offer customer support through a dedicated help desk or ticketing system to promptly handle inquiries and technical issues.
1. Documentation: Keep system architecture, APIs, and user procedures well-documented and regularly updated to assist both developers and users.
1. Disaster recovery plan: Implement a disaster recovery and incident response plan that outlines procedures to restore services and safeguard data during outages or failures.


## **SOFTWARE MODELING**

# Data Flow Diagram

## Actors
- **User**: Interacts with the system to create, delete, or edit accounts.

## Processes
- **Create Account Process**: Manages the creation, deletion, and editing of accounts.

## Flow of Data
1. **User**: Initiates the action (Create Account, Delete Account, Edit Account).
    - Sends the request to the **Account Management System**.
    - Receives a **Success/Failure** response from the system.
  
2. **Account Management System**: 
    - Handles user requests for account management.
    - Sends **Account Data** to the **Database**.
    - Processes include:
        - **Enter Account Name & Currency** for creating an account.
        - **Select Account** for managing an existing account.
        - **Select Account & New Value** to edit an account.
    
3. **Database**:
    - Stores and processes account data.
    - Provides feedback on account actions such as:
        - **Account Created**
        - **Account Deleted**
        - **Account Edited**
  
### data flow diagram
<img width="1063" alt="Screenshot 2024-10-14 at 21 51 43" src="https://github.com/user-attachments/assets/b668ec56-3291-4ac7-a35a-5aa58e6b3be8">

### relationship 
<img width="474" alt="Screenshot 2024-10-14 at 21 58 39" src="https://github.com/user-attachments/assets/c7bf9d5e-2862-4a2e-a7d3-ba44936c7633">

### use case
<img width="1104" alt="Screenshot 2024-10-14 at 22 01 13" src="https://github.com/user-attachments/assets/99b03441-3525-407b-bc9a-440807675496">


## **SQA**

### Testing Approach

Our approach to testing the IE Bank Account Management System involves multiple layers to ensure coverage:

- **Unit Testing**: We use `pytest` to test individual components in isolation, particularly focusing on the `Account` model.
- **Functional Testing**: Automated tests are employed to validate the correct behavior of API endpoints and their responses.
- **Integration Testing**: We test the interactions between different components, such as the API and the database, to ensure smooth communication.
- **User Acceptance Testing (UAT)**: Real users will interact with the system in a production-like environment to verify usability and functionality.

Key testing activities include:

- Developing and maintaining automated test suites.
- Running continuous integration tests on each code push.
- Regularly conducting manual testing sessions.
- Periodically performing security and performance testing.

We leverage the following tools for testing:

- `pytest` for unit and functional tests.
- GitHub Actions for continuous integration and automated test execution.
- Bruno for API testing and documentation.

## Tests to be Performed

Our test suite is divided into the following categories:

- **Unit Tests**:
  - `test_create_account`: Confirms that the `Account` model is instantiated correctly.

- **Functional Tests**:
  - Basic endpoint tests (root and `/skull`).
  - Account management tests (GET, POST, PUT, DELETE operations).
  - Error handling tests (404 and 500 errors).

## Detailed Test Explanations

- **Functional Testing**: We implement a comprehensive set of automated tests to ensure core functionality is working as expected:
  - **Basic Endpoint Tests**: Validate that the root (`/`) and `/skull` endpoints return the correct status codes and content.
  - **Account Management Tests**:
    - `GET /accounts`: Ensures the endpoint returns a `200 OK` status.
    - `POST /accounts`: Verifies that creating an account with valid data returns a `200 OK` status and the correct account details.
    - `GET /accounts/:id`: Tests that retrieving a specific account works properly.
    - `PUT /accounts/:id`: Verifies account update functionality.
    - `DELETE /accounts/:id`: Confirms that accounts can be deleted and are removed from the list.
  - **Error Handling Tests**:
    - Test for `404` errors on non-existent paths.
    - Verify `500` errors when performing operations on non-existent accounts.
    - Check for `500` errors when creating accounts with missing required fields.

- **Unit Testing**: These tests ensure the proper functionality of individual components, focusing on the `Account` model:
  - `test_create_account` checks that:
    - All fields (`name`, `currency`, `country`) are initialized.
    - An `account_number` is generated.
    - The initial balance is set to zero.
    - The status defaults to "Active".

- **User Acceptance Testing (UAT)**: 
  - In this phase, real users will interact with the application in an environment that mimics production.
  - Users will perform actions such as creating accounts and conducting transactions.
































