
# OWASP Juice Shop – End-to-End QA Project

## Project Overview

This project demonstrates an end-to-end Quality Assurance lifecycle using the OWASP Juice Shop application.

The objective is to perform manual testing, API testing, UI automation, hybrid testing, AI-assisted QA and CI/CD integration.

## Application Under Test

- Application: OWASP Juice Shop
- Environment: Local Docker Container
- Application URL: http://localhost:3000
- Docker Image: bkimminich/juice-shop
- Image Tag: latest

## Technology Stack

- Java 21
- Selenium WebDriver 4
- TestNG
- Maven
- REST Assured
- Postman
- Newman
- Allure Reports
- Git and GitHub
- GitHub Actions
- ChatGPT for AI-assisted testing

## Testing Scope

1. Manual UI Testing
2. Manual API Testing
3. API Automation using REST Assured
4. UI Automation using Selenium
5. Hybrid End-to-End Testing
6. AI-Assisted Test Design and Defect Analysis
7. CI/CD Integration using GitHub Actions

## Repository Structure

```text
OWASP-Juice-Shop-End-to-End-QA/
├── .github/
│   └── workflows/
├── api-testing/
│   ├── newman/
│   ├── postman/
│   └── rest-assured/
├── docs/
│   ├── bug-reports/
│   ├── exploratory-testing/
│   ├── test-cases/
│   ├── test-plan/
│   └── traceability/
├── manual-testing/
│   └── execution-results/
├── reports/
│   ├── allure/
│   └── screenshots/
├── test-data/
├── ui-automation/
│   └── selenium/
├── .gitignore
└── README.md
```

## Environment Details

| Component | Version |
|---|---|
| Operating System | Windows 11 Home 26H2 |
| Docker | 29.9.3 |
| Java | OpenJDK 21.0.9 LTS |
| Maven | 3.9.16 |
| Chrome | 158.0.8127.108 |
| Git | 2.55.0.windows.3 |

## Project Status

Currently in progress – Week 1: Environment Setup and Manual Testing.

## Project Roadmap

- Week 1: Environment Setup and Manual Testing
- Week 2: API Testing and REST Assured Foundation
- Week 3: API Automation and Selenium Automation
- Week 4: Hybrid Testing, AI and CI/CD

## Important Note

OWASP Juice Shop is an intentionally vulnerable application. All testing activities are performed against a locally hosted instance for educational and portfolio purposes.
