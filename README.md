# Toolshop QA – Cypress Testing Project

**Collaborative Quality Assurance Project | Manual Testing | Exploratory Testing | Cypress Automation | API Testing | Bug Reporting**

## 1. Project Overview

Toolshop QA is a collaborative Quality Assurance project focused on evaluating the functionality, reliability, and usability of the [Practice Software Testing – Toolshop](https://with-bugs.practicesoftwaretesting.com/) application.

The project combines manual testing, exploratory testing, end-to-end test automation with Cypress, API testing, and structured defect reporting. The team designs and executes test scenarios, automates selected workflows, investigates unexpected behavior, and documents test results and supporting evidence.

## 2. Project Objectives

- Design and execute manual test cases.
- Automate selected end-to-end workflows using Cypress.
- Validate application behavior through positive, negative, and boundary testing.
- Perform API testing and validate HTTP responses and response data.
- Conduct exploratory testing to investigate unexpected application behavior.
- Identify, document, and report reproducible software defects.
- Maintain reusable Cypress commands and test data fixtures.
- Collect execution evidence and maintain traceability between tests and defects.
- Coordinate project activities and documentation using GitHub, Trello, and Google Sheets.

## 3. Technologies and Tools

| Technology / Tool | Purpose |
|---|---|
| JavaScript | Test scripting |
| Node.js and npm | JavaScript runtime and package management |
| Cypress 16.2.1 | End-to-end test automation |
| Git | Version control |
| GitHub | Source code management and collaboration |
| Google Sheets | Test case matrix and execution tracking |
| Trello | Task management, exploratory testing records, bug tracking, and evidence |
| Cypress `cy.request()` | API testing |

## 4. Application Under Test

**Application:** Practice Software Testing – Toolshop  
**URL:** https://with-bugs.practicesoftwaretesting.com/

The application provides an online shopping environment used to test customer registration, authentication, product browsing, shopping cart behavior, checkout, contact functionality, and API operations.

## 5. Team and Responsibilities

This project is developed collaboratively by two contributors.

### Carlos Abel Cabanilla Tomala

**Email:** [carlos2002.cabanilla@gmail.com](mailto:carlos2002.cabanilla@gmail.com)  
**Role:** Integrante A

Responsibilities:
- 3.1 – Successful Purchase.
- 3.2 – Registration Validations.
- 3.7 – API Testing.
- Reusable Cypress login command and user fixture.
- Bug reporting and evidence collection for assigned testing areas.
- Exploratory testing and documentation.
- Project integration and README documentation.

### Melani Milenka Campero Medina

**Email:** [mel.campero.medina@gmail.com](mailto:mel.campero.medina@gmail.com)  
**Role:** Integrante B

Responsibilities:
- 3.3 – Contact Form.
- 3.4 – Login with Invalid Credentials.
- 3.5 – Product Search.
- 3.6 – Remove Product from Cart.
- Reusable Cypress add-to-cart command, where applicable, and contact form test data fixture.
- Bug reporting and evidence collection for assigned testing areas.

### Shared Responsibilities

Both contributors participate in:
- Test case matrix creation and review.
- Exploratory testing.
- Evidence collection.
- Cross-review of automated tests and documentation.
- Final project validation.

## 6. Testing Scope

The project covers seven main testing workflows:

| ID | Testing Workflow | Responsible |
|---|---|---|
| 3.1 | Successful Purchase | Carlos – Integrante A |
| 3.2 | Registration Validations | Carlos – Integrante A |
| 3.3 | Contact Form | Melani – Integrante B |
| 3.4 | Login with Invalid Credentials | Melani – Integrante B |
| 3.5 | Product Search | Melani – Integrante B |
| 3.6 | Remove Product from Cart | Melani – Integrante B |
| 3.7 | API Testing | Carlos – Integrante A |

Testing techniques applied include:
- Positive Testing
- Negative Testing
- Edge and Boundary Value Analysis
- Equivalence Partitioning
- Exploratory Testing
- End-to-End Testing
- API Testing

## 7. Automated Testing

Cypress is used to automate selected application workflows.

### Implemented Test Specifications

**Integrante A – Carlos**
- `purchase.cy.js`: Automates the successful purchase workflow, including product selection, shopping cart, login, billing information, payment, and order confirmation.
- `registration.cy.js`: Validates registration form behavior when submitting an empty form.
- `api.cy.js`: Tests product retrieval and user authentication through API requests.

**Integrante B – Melani**
- `contact.cy.js`: Tests contact form validation when submitting an empty form.

The repository also includes reusable Cypress support components:
- Custom login command: `cy.login(email, password)`.
- User fixture: `users.json`.
- Cypress support configuration: `e2e.js`.
- Cypress application configuration: `cypress.config.js`.

Test specifications developed on team branches are integrated through the repository workflow and are subject to review.

## 8. Manual Testing and Test Execution

Manual test cases and execution results are maintained in a shared Google Sheets matrix.

The matrix records:
- Test Case ID, assigned contributor, flow, and test scenario.
- Test type and preconditions.
- Test steps.
- Expected and actual results.
- Execution status.
- Evidence references and observations.

Execution statuses include PASS and FAIL, with pending work tracked separately where applicable.

## 9. Exploratory Testing

Exploratory testing is documented in the Trello board under the **Exploratory Testing Sessions** list.

Session records describe the objective, exploration charter, areas investigated, activities, findings, related test cases or bug reports, and evidence references.

The exploratory sessions assigned to Carlos cover:
- Billing Address input validation.
- Registration form input behavior.
- Checkout payment flow.

Exploratory testing records are maintained in Trello. Supporting screenshots and screen recordings are linked to the relevant Trello cards to avoid unnecessary duplication.

## 10. Bug Reporting and Evidence

Defects identified during manual, automated, and exploratory testing are documented in Trello.

Bug reports include, where applicable:
- Bug ID and title.
- Affected module.
- Description and preconditions.
- Steps to reproduce.
- Expected result.
- Actual result.
- Supporting screenshots or screen recordings.

The team uses evidence to support reproducibility and traceability between test execution and reported defects.

## 11. Project Structure

```text
toolshop-cypress-qa/
│
├── cypress/
│   ├── e2e/
│   │   ├── purchase.cy.js
│   │   ├── registration.cy.js
│   │   ├── api.cy.js
│   │   └── contact.cy.js
│   │
│   ├── fixtures/
│   │   └── users.json
│   │
│   └── support/
│       ├── commands.js
│       └── e2e.js
│
├── .gitignore
├── cypress.config.js
├── package.json
├── package-lock.json
└── README.md
```

The structure reflects the project files developed by the team. The files available in a given branch depend on the changes integrated into that branch.

## 12. Installation and Execution

### Prerequisites

- Node.js
- npm
- Git

### Clone the Repository

```bash
git clone https://github.com/carloscabani/toolshop-cypress-qa.git
```

### Navigate to the Project

```bash
cd toolshop-cypress-qa
```

### Install Dependencies

```bash
npm install
```

### Open Cypress Test Runner

```bash
npx cypress open
```

### Execute Tests in Headless Mode

```bash
npx cypress run
```

## 13. Project Resources

- **GitHub Repository:** https://github.com/carloscabani/toolshop-cypress-qa
- **Trello Board:** https://trello.com/b/eau7MO1X/toolshop-qa-cypress-testing
- **Google Sheets – Test Case Matrix:** https://docs.google.com/spreadsheets/d/1idZ4PbD6CCvZKIxzEk8C2WMvaSrZ8sz0BeVod3RhAzo/edit?gid=0#gid=0
- **Application Under Test:** https://with-bugs.practicesoftwaretesting.com/

## 14. Project Information

**Project:** Toolshop QA – Cypress Testing  
**Application:** Practice Software Testing – Toolshop  
**Contributors:** Carlos Abel Cabanilla Tomala and Melani Milenka Campero Medina  
**Focus:** Manual Testing | Exploratory Testing | Cypress Automation | API Testing | Bug Reporting  
**Repository:** carloscabani/toolshop-cypress-qa
