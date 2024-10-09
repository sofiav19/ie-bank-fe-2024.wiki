# Introduction
**TODO:** Provide a Product Description.
Documentation of the current bank account management system and its improvement.
This system will allow our workers to create, delete, edit accounts.
Furthermore, the system will be deployed on Azure. And will include a User Acceptance Testing (UAT) environment so we can test before deploying. 
This is needed because 

Guidelines:
- Describe why the software (or upgrade) is being developed.
- List the most important features and capabilities.
- What is the software project intended to accomplish (objectives)?
  
This section should also summarize the decision to develop software of a particular type. For some software types, certain sections are not applicable.

# Assumptions and Constraints

## Assumptions
**TODO:** Provide a list of assumptions that are made in the design of the software.

Assumptions are statements about future situations, beyond the control of the project, whose outcome influences the success of a project. Identify basic assumptions upon which the specific software requirements depend, such that if the assumptions change, the requirements also change.

Examples of assumptions:
- Availability of a hardware/software platform
- Developments in technology
- Availability of personnel
- Availability of specific equipment


## Constraints
**TODO:** Provide a list of constraints that are imposed on the design of the software.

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
![image](https://github.com/user-attachments/assets/5e21ac5e-a38e-428f-b210-bc717413c892)


Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

### Reference Links:
- [Basic web application](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app)
- [Scalable web and mobile applications using Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql)
- [Azure Well-Architected Framework perspective on Azure App Service (Web Apps)](https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps)
- [Azure Database for PostgreSQL Overview](https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview)

## Environments Design
**TODO:** Describe the environments the proposed system requires: local development environment, cloud development environment, and user acceptance test environment.
![image](https://github.com/user-attachments/assets/08dee4e7-14d0-4e8f-97e6-9365637b19c9)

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

## Requirements Traceability Matrix
A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.

# Non-Functional Requirements

## Security
**TODO:** Describe 5 non-functional requirements for application system security controls applied for each environment.

Reference links:
- [Azure App Service Security](https://learn.microsoft.com/en-us/azure/app-service/overview-security)

## Availability and Reliability
**TODO:** Describe 5 non-functional requirements for system availability and reliability.

Reference links:
- [Azure Reliability Overview](https://learn.microsoft.com/en-us/azure/reliability/overview)

## Recoverability
**TODO:** Describe 5 non-functional requirements for system recoverability.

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