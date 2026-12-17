# BeautyShop.pl — QA Testing Project

## About the Project

This project presents a QA testing process for the registration functionality of the BeautyShop.pl website.

The project was created as a portfolio example and includes manual testing.

The main goal was to verify whether the registration form works correctly for valid and invalid user input and to identify defects affecting the registration process.

## Testing Scope

The testing scope included:

* user registration with valid data
* email validation
* password validation
* password confirmation
* required field validation
* whitespace-only input
* Polish characters
* registration with an already registered email address
* terms and conditions acceptance

## Manual Testing

Manual testing was performed using:

* **Operating System:** Windows 11 Home
* **Browser:** Google Chrome
* **Test Management:** Jira with Zephyr

The manual testing documentation includes:

* test case design and management in Zephyr
* test execution and result tracking in Zephyr
* defect reporting and documentation in Jira

### Test Cases and Execution Results

The complete set of test cases and their execution results is available here:

`manual-testing/test-cases-and-execution-result-jira.pdf`

### Bug Reports

Identified defects are documented in separate bug reports:

* `manual-testing/bug-reports/bug-report-01.pdf`
* `manual-testing/bug-reports/bug-report-02.pdf`

## Defects Found

During testing, defects related to password validation and required fields were identified.

One of the documented issues concerns the validation of the password confirmation field. The field validates whether both password values are identical, but does not independently verify whether the main password meets the required validation rules.

The same behavior affects empty and whitespace-only input in the password confirmation field.

## Testing Activities & Techniques 

* Test Case Design
* Functional Testing
* Negative Testing
* Boundary/Validation Testing
* Bug Reporting

## Project Structure

```text
beautyshop-manual-qa/
│
├── README.md
│
├── manual-testing/
   ├── test-cases-and-execution-result-jira.pdf
   └── bug-reports/
       ├── bug-report-01.pdf
       └── bug-report-02.pdf


```

## Author

**Nikprzed**

QA Manual Testing Portfolio Project
