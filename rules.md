# UI Testing Rules and Guidelines (TypeScript)

This document outlines the rules and best practices for writing and maintaining UI tests in this project using TypeScript. Adhering to these guidelines ensures test reliability, maintainability, and consistency across the codebase.

## General Principles

- Reliability: Tests should be stable and consistently pass when the tested functionality is working correctly.
- Maintainability: Tests should be easy to understand, modify, and extend.
- Performance: Optimize tests to run efficiently and avoid unnecessary delays.
- Readability: Write clear and concise test code.

## TypeScript Usage

- Strict Typing: Utilize TypeScript's static typing capabilities to define clear interfaces for page objects, test data, and component props.
- Type Safety: Avoid the `any` type where possible and ensure proper type assertions when necessary.
- Interfaces for Page Objects: Define interfaces for page objects to enforce structure and improve code completion.

## Test Writing Guidelines

- Descriptive Test Names: Use clear and descriptive names for test suites and individual tests.
- Arrange-Act-Assert (AAA): Structure tests using the AAA pattern for clarity.
- Page Object Model: Implement the Page Object Model (POM) for interacting with UI elements.
- Assertions: Use robust and specific assertions provided by the chosen testing framework (e.g., Playwright, Cypress).
- Error Handling: Implement appropriate error handling and retry mechanisms for flaky tests.
- Test Data Management: Handle test data effectively, either through fixtures, external files, or programmatic generation. Store a variable value from one test step and use it later across multiple tests (e.g. CRUD actions for Test Cases test)

## Code Implementation Guidelines

- Use early returns whenever possible to make the code more readable.
- Use descriptive variable and function names.

## Naming Conventions

- Use camelCase for variable and function names.
- Use PascalCase for class names and interface names.
- Use camelCase for interface members.
- Use PascalCase for type names and enum names.

## Test File Structure and Naming

- Create a separate class file for each unique page of application where the except for the locator, leave them in a separate folder
- Locators (All CSS selectors, XPath, and other element locators) should be defined as readonly properties within the page object class, not directly within test files
- Create an abstract BasePage class to hold methods and properties that are common to multiple pages (e.g., navigation, waiting for elements). Other page object classes can then extend this base class.
- Create a baseLocator class to hold locators that are common to multiple pages. Other page object classes can then extend this base class.

Structure should be organized as following example:
```
├── pages/
│   ├── BasePage.ts
│   ├── LoginPage.ts
│   └── DashboardPage.ts
├── locators/
│   └── baseLocators.ts
│   └── loginLocators.ts
│   └── dashboardLocators.ts
├── tests/
│   └── login.spec.ts
│   └── dashboard.spec.ts
├──test-plan/
│   └── login-test-plan.md
│   └── test-case-test-plan.md
└── playwright.config.ts
```

## Locators

- Define a locator hierarchy (prefer semantic locators over CSS/XPath; allow CSS/XPath only as a fallback).

## Reporting 

- Generate report when tests are executed
- store the report in the root of the project

## Definition of Done

- No linting warnings or errors
- Successful build with no errors or warnings
- All tests passing with no warnings or errors
- 100% test coverage for ALL files