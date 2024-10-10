# Introduction
**TODO:** Provide a Product Description.
The bank account management system for IE Bank Corp is being developed for the easy management of our customers bank accounts. 
The system allows users to create, delete, update, display and search for accounts and it is secured and monitorized on Azure.

This new upgrade from the IT team will focus on adding some new website features such as adding the country field for each bank account, ensuring better categorization and reporting, and having a home page to ensure a more smooth experience. The system will also have Unit and Functional Tests, ensure a good version control management, enable Azure Application Insights for monitoring and Deploy the User Acceptance Testing (UAT) environment 

The primary objective of this project is to build a robust, scalable, and secure bank account management system that simplifies the management of customer data respecting regulations. We aim for a better performance and better experience for users and administrators.

This development effort also addresses existing technical debt, ensuring that the application meets modern standards for security, testing, and deployment, while enabling continuous integration and delivery pipelines to facilitate faster updates and maintenance.

Guidelines:
- Describe why the software (or upgrade) is being developed.
- List the most important features and capabilities.
- What is the software project intended to accomplish (objectives)?
  
This section should also summarize the decision to develop software of a particular type. For some software types, certain sections are not applicable.

# Assumptions and Constraints

## Assumptions
**TODO:** Provide a list of assumptions that are made in the design of the software.
- The current version of the bank account management system is operational and accessible for development and testing.
- Azure services are provisioned or can be easily set up to monitor the application.
- The development team will have access to GitHub and are familiar with using GitHub flow as the branch-based workflow strategy.
- There will be a testing framework in place to develop unit tests and functional tests for the backend API code.

Assumptions are statements about future situations, beyond the control of the project, whose outcome influences the success of a project. Identify basic assumptions upon which the specific software requirements depend, such that if the assumptions change, the requirements also change.

Examples of assumptions:
- Availability of a hardware/software platform
- Developments in technology
- Availability of personnel
- Availability of specific equipment


## Constraints
**TODO:** Provide a list of constraints that are imposed on the design of the software.
-  The timeline for deploying the new functionality, completing tests, and addressing technical debt is tight, with a specific deadline for releasing the application into UAT.
- The backend is coded in python using flask, this might limit the development of better f eatures from other programming languages and frameworks.
Impact: The choice of tools and frameworks for building features and ensuring compatibility is limited to Python and Flask, potentially ruling out other technologies that might otherwise offer more optimal solutions.
- The current system's architecture is poorly documented, which may slow down development and testing due to limited knowledge transfer from the previous developer.
- The project must follow the organization’s standard tools and workflows, including GitHub Flow for version control, PostgreSQL for the database, and Azure for cloud hosting and monitoring
-The system must comply with internal IE Bank Corp policies on data management, security, and auditing. Additionally, it must follow external regulations such as GDPR, CCPA, and local banking laws. Which limits how data can be treated. 

Constraints are conditions outside the control of the project that limit the design alternatives. These may include:
- Standards (including hardware and software) imposed on the solution
- Schedule
- Budget
- Preferred Software Programming Language(s)
- Required Development Tools
- Handling of Security Requirements (if any)
- Potential Risks
- Policy and Regulation

# General System Description

## System Context
**TODO:** Describe the functions of each component and identify the respective interfaces (frontend, backend, database).
Backend: he backend is responsible for handling business logic, including the addition of the "country" field to account data. It processes API requests from the frontend, manages bank account operations, and interacts with the database. The backend also logs events and system behaviors for monitoring and debugging.
Interface: Exposes RESTful endpoints that are consumed by the frontend. It also interacts with the database for storing and retrieving bank account data.

## Infrastructure Architecture Design
**TODO:** Draw a diagram that depicts the infrastructure architecture design of the system for each environment.
![image](https://github.com/user-attachments/assets/28c812da-a8a7-482f-b661-a4ced032ca6c)

We have 3 github repositories, one for the front-end 'ie-bank-fe-2024', one for the back-end 'ie-bank-be-2024', and one for the infrastructure on Azure 'ie-bank-infra-2024, all 3 are integrated with azure via github as secrets (AZURE_CREDENTIALS) to allow authentication and deployement.

Inside the azure subcription, we have 3 resource groups: BCSAI2024-DEVOPS-STUDENTS-A-DEV which contains development resources, BCSAI2024-DEVOPS-STUDENTS-A-UAT which contains UAT resources and BCSAI2024-DEVOPS-STUDENTS-A-PROD which contains production resources. 

In the azure app service plan we have both app services for the front end and back end to host our website on the 3 environments (dev, uat and prod). We will be using a Basic Plan B1 for both development and production. On the backend, the file that contains the flask app is denoted with the variable FLASK_APP, FLASK_DEBUG controls if debugging is enabled or not, and DBHOST, DBNAME, DBPASS, and DBUSER poinst to the database connection details.

The postgreSQL Server is the PostgreSQL server that manages the Postgre Database to store the data for the application. On development, svitroica-dbsrv-dev is the server name and svitorica-db-dev the name of the database. On UAT, svitroica-dbsrv-uat is the server name and svitorica-db-uat the name of the database. On Production,svitroica-dbsrv is the server name and svitorica-db the name of the database. The SKU is Standard_B1ms, it has 32GB of storage and basic backup, up to 7 days of retention, with geo-redundant backups disabled and no redundancy in case of failure

The application insights svitorica-ai monitors the performance of the application and gathers diagnosis data on the production environment.

On Entra ID, IE Instituto de Empresa S.L. manages identities and access. It’s integrated with the infrastructure to authenticate users and assign roles like Owner and Reader.
The Service Principal BCSAI-DEVOPS-PROFESSORS-SP gives the deployment pipeline access to Azure resources securely.
The group called BCSAI-DEVOPS-PROFESSORS is assigned specific roles and access levels to the infrastructure components.

Both frontend and backend enforce HTTPS

Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

### Reference Links:
- [Basic web application](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app)
- [Scalable web and mobile applications using Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql)
- [Azure Well-Architected Framework perspective on Azure App Service (Web Apps)](https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps)
- [Azure Database for PostgreSQL Overview](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview)

## Environments Design
**TODO:** Describe the environments the proposed system requires: local development environment, cloud development environment, and user acceptance test environment.
We have 3 system environments:
The local development environment is where the developers develop their code, debug it and test it with local databases. Each developer can work from their local system, using an IDE, pushing changes to a shared respository and running Flask/Node.js locally to simulate the backend and the front end. After, they will push their changes to shared environments.

The cloud development environment is also a production environment but in the cloud. It allows developers to integrate and test the code with shared resources, as this is what the production environment does. Here the azure service hosts the frontend and backend, the database PostgreSQL is hosted on the cloud. The environment variables will be NonProd. It is integrated with Github, as when local changes are pushed, these are automatically deployed to the cloud development environment.

The user acceptance test environment is where the developers test if the application runs correctly, simulating a production environment to test all the features before the final public release. It is able to track errors to identify any issues the application might have.It will mimic the production service plan. The front end and back end are deployed with a production configuration, and the database follows the structure of the production one, but with test data.

Describe the purpose of each environment and the components they consist of.

# Release Strategy
**TODO:** Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.

# Functional Requirements
**TODO:** Describe 20 functional requirements. These should describe high-level business functions performed by the system. Each requirement should be uniquely numbered and identified for traceability.
Examples:
- Describe engineering algorithms and business rules.
- Describe sources of inputs (manual data entry, read files, etc.).
- Describe the range of input validity and validation.
- Describe any processing requirements (e.g., validity checks, sequence of operations, error handling).
- Describe the outputs required (e.g., report formats, plotting).

Business Rules:
Account Creation: In the /accounts (POST) route, the system creates a new account using the provided name, currency, and country. It generates a random account number and sets default values for fields like balance and status.
Account Retrieval: The /accounts (GET) route fetches all accounts, while /accounts/<int:id> (GET) retrieves a specific account by its ID.
Account Update: In the /accounts/<int:id> (PUT) route, the system allows updating the name of an account based on its ID.
Account Deletion: The /accounts/<int:id> (DELETE) route handles deleting an account by its ID.

Input validity and validation:
1. The variable id must be an integer and is the primary key of the Account table. It must be unique, ensuring that no two accounts have the same id. This value is auto-generated by the database, so it does not require user input and will automatically increment with each new account creation.
2. The variable name must be a non-null string that can be up to 32 characters in length. It is required for every account and cannot be left empty or null. This field stores the account holder's name and must conform to this length constraint to ensure consistency across account records.
3.The variable account_number must be a non-null string exactly 20 characters long. It is automatically generated using random digits when a new account is created, meaning that user input is not required for this field. Additionally, the account number must be unique to avoid duplication across different accounts in the system.
4. The variable balance must be a floating-point number that represents the amount of money in the account. It must be non-negative, meaning the balance cannot be less than 0.0. The balance field cannot be null or empty and defaults to 0.0 when a new account is created, ensuring every account starts with an initial balance of zero.
5. The variable currency must be a non-null string and is restricted to exactly one character, representing the currency symbol (such as €, $, or £). The currency field is required for every account and defaults to the euro symbol (€) if not explicitly provided. It cannot be left empty or null.
6. The variable status must be a non-null string that is at most 10 characters long. It represents the current status of the account, such as "Active" or "Inactive," and defaults to "Active" when a new account is created. This field is required and must not be empty or null.
7. The variable created_at must be a non-null datetime object that stores the timestamp of when the account was created. It is automatically generated using the current UTC time (datetime.utcnow) and does not require user input. This field is required for all accounts and cannot be empty or null.
8. The variable country must be a non-null string of exactly 2 characters, representing the country code of the account in accordance with the ISO 3166-1 alpha-2 standard (e.g., "US" for the United States or "GB" for the United Kingdom). It is required for every account and cannot be empty or null.


## Requirements Traceability Matrix
A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.

# Non-Functional Requirements

## Security
**TODO:** Describe 5 non-functional requirements for application system security controls applied for each environment.
Secrets github

Reference links:
- [Azure App Service Security](https://learn.microsoft.com/en-us/azure/app-service/overview-security)

## Availability and Reliability
**TODO:** Describe 5 non-functional requirements for system availability and reliability.
System Uptime: the system ensures an uptime of 99.9% or higher in the production environment, ensuring the application is available to users for most of the time. This ensures customer trust and operational efficiency.

Automatic Failover and Redundancy: The system must have an automatic failover mechanism in place, ensuring that if one service or server instance fails, another instance immediately takes over without affecting the availability of the system. Redundancy must be implemented for critical services such as databases and web services. This will be ensured by azure availability zones

Scalable Infrastructure: The system must be able to scale up or down automatically based on the load. This ensures high availability under varying loads without manual intervention so preventing downtime due to resource exhaustion.
Reference: [Azure Auto-Scaling](https://learn.microsoft.com/en-us/azure/monitor/autoscale/autoscale-get-started)

Reference links:
- [Azure Reliability Overview](https://learn.microsoft.com/en-us/azure/reliability/overview)

## Recoverability
**TODO:** Describe 5 non-functional requirements for system recoverability.
Regular Backup and Recovery Plan: The system must perform regular backups of critical data (e.g., daily backups for databases) and ensure a recovery plan is in place. Data recovery should be possible within a maximum of 15 minutes to restore functionality in the event of data loss or system failure. Regular backups ensure that data loss is minimal and that the system can be restored quickly in the event of a failure or disaster.

The system must implement data replication across multiple geographic locations to ensure near-real-time synchronization of live data with minimal data loss in the event of a failure. The replication should provide geo-redundant storage (GRS), ensuring that data is replicated to a secondary region, maintaining availability in case of a regional outage

Recovery time objective: the system must be able to be able to recover from a disaster in 1 hour. 

Recovery point objective: the system must be able to in lose data only 15 minutes within the last backup.

Disaster Recovery Testing: The system must do regular disaster recovery drills and tests at least once every six months. These tests should simulate various failure scenarios (e.g., server crash, regional outage) to verify that the disaster recovery procedures work as expected and that recovery goals (RTO and RPO) are met.

Reference links:
- [Disaster Recovery Overview](https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview)

## Business Continuity
**TODO:** Describe 5 non-functional requirements for business continuity.

Reference links:
- [Business Continuity Management Program](https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program)

## Cost Management
**TODO:** Describe 5 non-functional requirements for cost management.

Reference links:
- [Manage Cloud Costs](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs)

## System Maintenance and Support
**TODO:** Describe 5 non-functional requirements for system maintenance and support.

Reference links:
- [Azure Monitor Overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview)

# Software Modelling

## Use Case and Sequential Model
**TODO:** Add at least 3 use case and sequence diagram/s and explain each use case.

### Example Use Case: Register User
| Use Case Name  | Register User |
| -------------- | ------------- |
| **Summary**    | A new user must register to get personalized or restricted information. |
| **Basic Flow** | 1. User indicates they want to register. 2. System requests a username and password. 3. User enters the information. 4. System checks for duplicates. 5. System requests additional info (name, address, etc.). 6. System registers user. |
| **Alternative Flows** | If username duplicates, go back to step 2. |
| **Postconditions** | The user can now access the system. |

## Entity Relationship Diagram
**TODO:** Add an entity relationship diagram that represents the data model of the system.

## Data Flow Diagram
**TODO:** Add a data flow diagram that represents the data flow of the system.

# Software Quality Assurance (SQA) Requirements

## Test Plan
**TODO:** The following Test Plan sections contain a project-specific description of testing for this project.

- **Testing Approach:** A general overview of the testing plan.
- **Tests to be Performed:** Detailed explanation of the tests, including links to each test and its results.