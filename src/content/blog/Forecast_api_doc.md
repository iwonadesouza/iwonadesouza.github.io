---
title: "Building Developer-Focused Documentation for the Open-Meteo Forecast API"
description: "A technical writing case study covering API research, response validation, developer tutorials, and a docs-as-code publishing workflow."
pubDate: 2026-12-09
---

# Building Developer-Focused Documentation for the Open-Meteo Forecast API

## Project overview

For this independent portfolio project, I researched and documented the [Open-Meteo Forecast API](https://open-meteo.com/en/docs).

The goal was to create a practical documentation resource that helps developers understand the API, make requests, interpret responses, and troubleshoot common errors.

Rather than relying solely on the published API reference, I explored the API directly, tested different request parameters, examined response structures, and validated the examples used in the documentation.

The project also gave me an opportunity to demonstrate a complete docs-as-code workflow, from research and content development to automated builds and deployment.

**Project type:** Independent technical writing portfolio project  
**API:** Open-Meteo Forecast API  
**Documentation tools:** Markdown, MkDocs, Material for MkDocs  
**Research and testing:** Python and cURL  
**Version control and publishing:** Git, GitHub, GitHub Actions, GitHub Pages

## 1. Researching and exploring the API

I began by reviewing the available Open-Meteo API documentation and identifying the information a developer would need to make a successful forecast request.

I then tested the API directly using Python and cURL to understand its behavior and verify the published information.

The research focused on:

- The forecast endpoint and its request parameters.
- Supported hourly weather variables.
- Forecast periods and timezone options.
- Temperature unit configuration.
- Response structure and variable-specific units.
- Multiple-location requests.
- Error responses and invalid parameter handling.

### Testing successful requests

I tested requests using the forecast endpoint:

`https://api.open-meteo.com/v1/forecast`

The tests covered weather variables including temperature, relative humidity, and precipitation.

I also explored how the API handled different configurations, including UTC and automatic timezone selection, Fahrenheit temperature units, and multiple locations.

For example, a three-day forecast request returned 72 hourly records for each requested variable.

### Investigating response behavior

I examined the JSON responses to identify the top-level fields, location metadata, hourly units, timestamps, and weather data arrays.

One important observation was that the coordinates returned by the API could differ slightly from the requested coordinates. This helped establish that the response documentation should explain returned coordinates rather than imply that they always exactly match the request.

I also tested single-location and multiple-location requests, which returned different response structures: a JSON object for one location and an array of objects for multiple locations.

## 2. Validating errors and edge cases

A useful API guide needs to explain not only successful requests but also what happens when requests are invalid or incomplete.

I deliberately tested incorrect parameter values and boundary conditions to observe the API's error handling.

The tests included:

- Latitude and longitude values outside their supported ranges.
- Mismatched numbers of latitude and longitude values.
- Unsupported hourly variable names.
- An invalid temperature unit.
- A forecast period outside the supported range.
- Requests that omitted the hourly parameter.
- Requests that returned empty hourly arrays.

These tests helped me document HTTP 400 responses, explain common request mistakes, and identify cases where an otherwise successful response might not contain the expected hourly data.

I recorded the observations in a research test log so that the documentation could be traced back to actual API behavior.

## 3. Developing the documentation

After completing the initial research, I organized the content around common developer tasks and questions.

The documentation was structured into the following sections:

| Documentation page | Purpose |
|---|---|
| Overview | Introduces the API and documentation scope. |
| Getting started | Helps developers make their first request. |
| API reference | Describes the endpoint and request parameters. |
| Response reference | Explains response fields, units, and data structures. |
| Python tutorial | Demonstrates how to call and process the API using Python. |
| cURL tutorial | Shows how to make requests from the command line. |
| Errors and troubleshooting | Explains common errors and how to resolve them. |
| Usage and licensing | Provides relevant usage and licensing information. |

I aimed to make the content task-oriented, with practical examples and explanations that help developers understand not just what to enter, but why particular parameters and response fields matter.

## 4. Testing the documentation examples

I treated the code examples as part of the documentation deliverable, not as illustrative snippets that could be left untested.

I used Python scripts to validate the API requests and the Python tutorial workflow. I also tested the cURL examples in PowerShell.

The Python tests verified successful requests, multiple-location responses, hourly record counts, and handling of an invalid forecast period.

The cURL tests checked that the documented command-line examples could be executed successfully in the target shell environment.

This validation helped ensure that the tutorials reflected actual API behavior and that developers could reproduce the examples.

## 5. Building and publishing with docs-as-code

I used MkDocs with the Material theme to build the documentation site from Markdown files.

The project was maintained in GitHub, with Git used for version control and change tracking.

I also configured a GitHub Actions workflow to automate the documentation build and deployment.

The workflow:

1. Checks out the repository.
2. Sets up the Python environment.
3. Installs the documentation dependencies.
4. Builds the site using strict mode.
5. Deploys the generated documentation to GitHub Pages.

The strict build helped catch documentation issues before publication. I also reviewed the generated site to verify navigation, internal links, and code formatting.

## 6. Final deliverable

The completed project is a published, multi-page API documentation site with practical tutorials, reference material, and troubleshooting guidance.

**Explore the documentation:**

[Open the Open-Meteo Forecast API Documentation](https://iwonadesouza.github.io/Open-Meteo-Forecast-API-Documentation/)

**View the source repository:**

[Open the GitHub repository](https://github.com/iwonadesouza/Open-Meteo-Forecast-API-Documentation)

## 7. What I learned

This project reinforced the importance of approaching API documentation as both a technical research activity and a user-focused writing exercise.

Some of the key lessons were:

- **Validate before documenting:** Testing requests directly helps identify behavior that may not be obvious from a reference page.
- **Document edge cases:** Error responses and unusual response structures are important parts of a useful developer experience.
- **Make examples reproducible:** Code samples should be tested in the environments developers are likely to use.
- **Organize around developer tasks:** Clear information architecture helps developers move from their first request to more advanced usage.
- **Treat documentation as a deliverable:** Version control, automated builds, and deployment checks help maintain documentation quality.

The project brought together API research, technical writing, code-example validation, information architecture, and documentation publishing in one end-to-end workflow.