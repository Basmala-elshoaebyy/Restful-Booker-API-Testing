# Restful Booker API Testing Project

## Project Overview

This project is an API Quality Assurance (QA) testing portfolio built around the [Restful Booker API](https://restful-booker.herokuapp.com/apidoc/index.html).

The purpose of this project is to demonstrate practical API testing skills using Postman, including functional testing, negative testing, authentication, filtering, performance testing, concurrency testing, test documentation, and CI automation.

The project follows a structured testing approach: understand the API documentation, design test scenarios, execute requests, validate responses, investigate unexpected behavior, document observations, and automate repeatable tests.

## Project Objectives

- Validate API endpoints and their expected behavior.
- Verify CRUD operations and booking workflows.
- Test authentication and authorization behavior.
- Perform positive and negative testing.
- Validate request and response structures.
- Test booking search and date-filtering behavior.
- Measure API response times and throughput.
- Explore concurrent update and update-versus-delete scenarios.
- Document test cases, execution results, and observations.
- Automate functional test execution using GitHub Actions.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Postman | API request creation and functional testing |
| Postman CLI | Command-line collection execution |
| Git | Version control |
| GitHub | Source code hosting and project documentation |
| GitHub Actions | Continuous Integration (CI) |
| HTML Reports | Test execution evidence |
| JSON | Collection and environment configuration |

## API Under Test

**API:** Restful Booker

**Base URL:** `https://restful-booker.herokuapp.com`

**Documentation:** [Restful Booker API Documentation](https://restful-booker.herokuapp.com/apidoc/index.html)

The API provides booking-related endpoints and supports operations such as creating, retrieving, updating, partially updating, and deleting bookings.

## Testing Scope

### 1. Functional Testing

Functional testing validates whether API endpoints behave according to their documented contracts.

Areas covered include:

- Health-check endpoint.
- Authentication and token generation.
- Retrieve booking IDs.
- Retrieve booking details.
- Create a booking.
- Update a booking using PUT.
- Partially update a booking using PATCH.
- Delete a booking.
- Validate response status codes.
- Validate response body fields and data types.
- Verify booking data after modification.

### 2. Negative Testing

Negative scenarios are used to examine how the API handles invalid or unexpected inputs.

Examples include:

- Invalid authentication credentials.
- Missing or incorrect authorization.
- Invalid booking identifiers.
- Missing required fields.
- Invalid request data.
- Unsupported HTTP methods.
- Invalid date inputs and boundary conditions.

Expected behavior is evaluated against the available API documentation and observed API responses.

### 3. Authentication and Authorization

Authentication testing includes:

- Token generation.
- Valid authentication.
- Invalid credentials.
- Basic Authentication.
- Cookie-based authentication.
- Unauthorized update attempts.
- Verification that rejected updates do not modify booking data.

### 4. Filtering and Search

Filtering scenarios include:

- Search by first name.
- Search by last name.
- Search by check-in date.
- Search by check-out date.
- Combined date filters.
- Date boundary conditions.
- Search behavior involving exact and case-sensitive name values.

### 5. Performance Testing

Performance testing was conducted using Postman's Performance Runner and CLI.

The test scenarios explored include:

- Baseline performance.
- Concurrent read requests.
- Concurrent update requests.
- Concurrent update-versus-delete behavior.
- Request throughput.
- Average response time.
- Response-time percentiles.
- Error percentage and test failure rate.

Performance results are retained as execution evidence. Results are interpreted alongside the actual request failures and test configuration; a completed run does not automatically indicate a successful performance test.

**Important:** The public Restful Booker demo API is shared infrastructure. Heavy stress, spike, and prolonged load tests should only be conducted against systems where testing is authorized.

## Test Documentation and Findings

The project includes test cases, execution results, and observations.

Observations are distinguished from confirmed defects. An undocumented behavior or unexpected response is not automatically classified as a bug. Further investigation and comparison with the documented contract are required before raising a defect.

Documentation covers:

- Test scenario and test case descriptions.
- Expected and actual results.
- Pass/fail status.
- Observations and documentation gaps.
- Performance execution evidence.



## Running the Functional Tests Locally

### Prerequisites

- Install [Postman](https://www.postman.com/).
- Install [Postman CLI](https://learning.postman.com/docs/postman-cli/postman-cli-quickstart/).
- Clone this repository.
- Use a valid local environment containing the variables required by the collection.

### Clone the repository

```bash
git clone https://github.com/Basmala-elshoaebyy/Restful-Booker-API-Testing.git
cd Restful-Booker-API-Testing
```


## Continuous Integration with GitHub Actions

This project uses GitHub Actions to automate functional API test execution.

The workflow is located at:

```text
.github/workflows/api-tests.yml
```

The workflow is configured to run when:

- Changes are pushed to the `main` branch.
- A pull request targets the `main` branch.
- The workflow is manually triggered.

The pipeline checks out the repository, executes the local Postman collection, and uploads the generated HTML report as a workflow artifact.

### Viewing CI Results

1. Open the repository on GitHub.
2. Select the **Actions** tab.
3. Open the latest workflow run.
4. Review the execution logs.
5. Download the generated report from the **Artifacts** section.

## Security and Environment Management

Sensitive values must never be committed to the repository.

The repository should contain only sanitized environment examples.

The following information must remain private:

- Postman API keys.
- Authentication tokens.
- Passwords.
- Private environment files.
- Other credentials and secrets.

GitHub Actions Secrets should be used whenever the automated workflow requires credentials.

## Conclusion

This project demonstrates a practical API testing workflow, from test planning and functional validation to performance investigation, reporting, version control, and CI automation.

It is intended to showcase practical API QA skills and the ability to organize, execute, document, and automate API testing activities.

---

**Author:** Basmala Elshoaebyy  
**Project:** Restful Booker API Testing Portfolio  
**Repository:** [GitHub – Restful Booker API Testing](https://github.com/Basmala-elshoaebyy/Restful-Booker-API-Testing)
