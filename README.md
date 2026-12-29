# Contact List App · End-to-End Test Automation

![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Cucumber](https://img.shields.io/badge/Cucumber-23D96C?style=for-the-badge&logo=cucumber&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## 📋 Project Overview

End-to-end test automation project for a contact management web application, developed using **Playwright, TypeScript and Cucumber**, following Behaviour-Driven Development (BDD) principles.

The project focuses on validating authentication and contact management workflows through positive and negative test scenarios, automated browser interactions and assertions.

The implementation includes reusable step definitions, dynamic test data generation, HTML reporting, video recording and continuous integration with GitHub Actions.

### 🔗 Application Under Test

[Contact List Web Application](https://thinking-tester-contact-list.herokuapp.com/)

---

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Playwright | Browser automation and assertions |
| TypeScript | Test implementation |
| Cucumber.js | BDD test execution |
| Gherkin | Human-readable test scenarios |
| Node.js | JavaScript runtime environment |
| Git | Version control |
| GitHub Actions | Continuous integration |
| Cucumber HTML Reporter | Test execution reporting |

---

## 🧪 Test Coverage

The project contains two feature files covering five test cases, including a Scenario Outline with two examples.

### Authentication

| ID | Test Scenario | Expected Result |
|----|---------------|-----------------|
| TC01 | Login with valid credentials | Contact List heading is displayed |
| TC02 | Login with an incorrect password | Authentication error is displayed |
| TC03 | Login with empty credentials | Authentication error is displayed |

### Contact Management

| ID | Test Scenario | Expected Result |
|----|---------------|-----------------|
| TC04 | Create a contact using dynamically generated data | The new contact appears in the contact list |
| TC05 | Submit an empty contact form | Required field validation errors are displayed |

The contact creation scenario stores dynamically generated first and last names in the Cucumber scenario context. After submitting the form, the test verifies that the generated full name appears in the contact table.

### Testing Techniques

- Positive and Negative Testing
- End-to-End Testing
- Functional Testing
- Data-Driven Testing
- Behaviour-Driven Development (BDD)
- Input Validation Testing
- Dynamic Test Data Generation

---

## 🥒 BDD & Gherkin

Automated test scenarios are written in Gherkin to provide a readable representation of application behaviour and expected outcomes.

Example scenario from the project:

```gherkin
Scenario: Add user information with random data
    Given the user clicks on "Add a New Contact" button
    When the user fills the form with random first name, random last name
    And the user clicks on "Submit" button
    Then the user should see the new contact in the contact list
```

The implementation uses TypeScript step definitions to connect Gherkin scenarios with Playwright browser interactions and assertions.

- [Feature Files](src/features)
- [Step Definitions](src/steps)
- [Cucumber Hooks](src/support/hooks.ts)

---

## 📁 Project Structure

```text
e2e-playwright/
├── .github/
│   └── workflows/
│       └── main.yml
├── src/
│   ├── features/
│   │   ├── add_see_user_info.feature
│   │   └── login_user.feature
│   ├── steps/
│   │   ├── add_see_user_info_steps.ts
│   │   └── login_user_steps.ts
│   ├── support/
│   │   └── hooks.ts
│   └── reports/
│       └── generateReport.ts
├── cucumber.js
├── package.json
├── tsconfig.json
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

- [Node.js](https://nodejs.org/)
- [Git](https://git-scm.com/)
- npm
- [Visual Studio Code](https://code.visualstudio.com/) (optional)

The GitHub Actions workflow uses Node.js 20.

### 1. Clone the repository

```bash
git clone https://github.com/JoseQA81/e2e-playwright.git
```

### 2. Navigate to the project directory

```bash
cd e2e-playwright
```

### 3. Install dependencies

```bash
npm install
```

### 4. Install Playwright browsers

```bash
npx playwright install
```

---

## ▶️ Test Execution

### Validate scenario and step matching

```bash
npm test -- --dry-run
```

### Run desktop tests

```bash
npm run test:desktop
```

### Run mobile configuration

```bash
npm run test:mobile
```

### Run a specific scenario

```bash
npm test -- --name "Add user information with random data"
```

### Run scenarios by tag

Add the corresponding tag to a Gherkin scenario before execution.

```bash
npm test -- --tags "@smoke"
```

### Debug desktop tests

```bash
npm run debug:desktop
```

### Debug mobile configuration

```bash
npm run debug:mobile
```

### Debug a specific scenario

```bash
npm run debug:desktop -- --name "Login with username and password"
```

---

## 📊 Test Reporting

The project uses Cucumber HTML Reporter to generate visual test execution reports.

Generate the HTML report after executing the test suite:

```bash
npm run generate-report
```

### Generated Evidence

| Artifact | Location |
|----------|----------|
| JSON execution results | `src/reports/cucumber_report.json` |
| HTML execution report | `src/reports/cucumber_report.html` |
| Desktop video recordings | `src/videos/desktop/` |
| Mobile configuration recordings | `src/videos/mobile/` |

Each Cucumber execution writes to the same JSON report file. Generate or preserve the required report before starting another execution.

---

## 🔄 Continuous Integration

The project integrates GitHub Actions to automate test execution and collect test evidence.

### Workflow Triggers

- Push events to the `main` branch.
- Manual execution through `workflow_dispatch`.

### Pipeline Stages

1. Checkout repository.
2. Set up Node.js.
3. Install project dependencies.
4. Install Playwright browsers.
5. Execute automated tests.
6. Generate HTML reports.
7. Upload reports and video recordings.

The workflow contains separate desktop and mobile configuration jobs.

### CI Artifacts

| Environment | HTML Report | Video Recordings |
|-------------|-------------|------------------|
| Desktop | `desktop-report` | `videos-desktop` |
| Mobile configuration | `mobile-report` | `videos-mobile` |

The workflow attempts to generate and upload execution evidence even when a test fails.

- [GitHub Actions Workflow](.github/workflows/main.yml)
- [View Workflow Executions](https://github.com/JoseQA81/e2e-playwright/actions/workflows/main.yml)

---

## 🔐 Test Data & Environment Considerations

The automated tests interact with a publicly hosted application and require a valid test account.

- Use dedicated test accounts and disposable test data.
- Avoid committing personal credentials or sensitive information.
- Review generated reports and recordings before sharing them.
- Be aware that contact creation scenarios generate persistent application data.

---

## ⚠️ Known Limitations & Future Improvements

The following improvements have been identified for future iterations of the project.

- Review and validate the mobile device emulation configuration.
- Correct the case-sensitive Playwright device descriptor for Pixel 7.
- Externalise test credentials through environment variables.
- Implement automated test data cleanup.
- Extend functional coverage to additional contact management workflows.
- Improve test maintainability through reusable components and design patterns.
- Expand cross-browser testing coverage.

---

## 📚 Key Learning Outcomes

This project provided practical experience in:

- Designing maintainable automated test scenarios.
- Applying Behaviour-Driven Development principles.
- Translating Gherkin scenarios into TypeScript step definitions.
- Implementing browser automation with Playwright.
- Managing dynamic test data.
- Validating positive and negative application behaviour.
- Debugging automated test failures.
- Integrating automated tests into CI workflows.
- Generating test reports and execution evidence.

---

## 👨‍💻 Author

**José Andrés Lorca Gálvez**

QA Engineer | Manual, API & Test Automation | Agentic QA Engineering | ISTQB CTFL

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jos%C3%A9-andr%C3%A9s-lorca-g%C3%A1lvez-10183a286/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/JoseQA81)

---

*Continuous learning, critical thinking and continuous improvement.*
