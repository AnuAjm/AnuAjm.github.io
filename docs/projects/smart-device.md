# Smart Industrial Monitoring Platform

## Project Overview

**Project type:** Independent Docs-as-Code portfolio project  
**Documentation platform:** MkDocs Material  
**API specification:** OpenAPI 3.0.3  
**Version control:** Git and GitHub

The Smart Industrial Monitoring Platform is a fictional project developed to demonstrate a structured, maintainable documentation approach for an industrial software application.

The project brings together product documentation, developer documentation, API specifications, and automated documentation quality checks.

## Project Objectives

The project demonstrates how documentation can be organized, maintained, and validated using a Docs-as-Code workflow.

Key objectives include:

- Establishing a structured documentation architecture.
- Creating user-focused product and developer documentation.
- Defining API operations using an OpenAPI specification.
- Applying automated documentation quality checks.
- Managing documentation changes through Git and GitHub.
- Integrating quality checks into a GitHub Actions workflow.

## Documentation Architecture

The documentation is organized into the following areas:

| Documentation area | Purpose |
|---|---|
| Product documentation | Introduces the platform and its capabilities |
| Developer documentation | Provides technical information for developers |
| API documentation | Describes API operations, parameters, authentication, and schemas |
| Industrial documentation | Organizes industrial domain-related content |

## API Documentation

The project includes an OpenAPI 3.0.3 specification for the Smart Industrial Monitoring Platform API.

Documented operations include:

- `GET /devices` — Retrieves registered industrial devices.
- `GET /devices/{deviceId}` — Retrieves details for a specific device.
- `GET /devices/{deviceId}/measurements` — Retrieves measurement records.

The specification also defines Bearer JWT authentication, request parameters, response structures, and data schemas.

## Documentation Quality Assurance

A Python-based quality-check script was developed to identify common documentation issues.

The checks include:

- Broken local links
- Broken external links
- Missing required headings
- Terminology inconsistencies
- Measurement-formatting issues
- Safety-message issues
- Duplicate headings

## Continuous Integration

GitHub Actions is used to run documentation quality checks as part of the repository workflow.

The workflow supports automated checks when changes are submitted through a pull request to the master branch. A manual workflow trigger is also available.

This helps identify documentation issues before changes are merged.

## Quality Check Results

The latest recorded documentation QA report showed:

| Check | Result |
|---|---:|
| Markdown files scanned | 11 |
| Links checked | 7 |
| Broken local links | 0 |
| Broken external links | 0 |
| Missing required headings | 0 |
| Terminology issues | 0 |
| Measurement-formatting issues | 0 |
| Safety-message issues | 0 |
| Duplicate heading issues | 0 |

**Result:** All documentation QA checks passed in the recorded run.

## Skills Demonstrated

- Technical documentation planning and structuring
- Information architecture
- API documentation
- OpenAPI specification
- Markdown authoring
- MkDocs Material
- Git and GitHub
- Python-based documentation QA
- GitHub Actions
- Documentation lifecycle and quality management

## Project Repository

[View Smart Device Docs on GitHub](https://github.com/AnuAjm/Smart-device-docs)

## Project Scope

This is an independent portfolio project using a fictional industrial monitoring platform. It demonstrates hands-on Docs-as-Code and developer documentation work and is separate from professional client assignments.