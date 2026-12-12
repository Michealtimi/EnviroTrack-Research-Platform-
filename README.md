# EnviroTrack — Environmental Data Research Platform

An environmental data platform with a **NestJS and TypeScript backend** for collecting, managing and reporting air-quality observations.

The backend supports environmental data ingestion, external data synchronisation, validation, storage and reporting through REST APIs.

## Technology Stack

| Category | Technologies |
|---|---|
| Language | TypeScript |
| Backend framework | NestJS, Node.js |
| Database | PostgreSQL |
| ORM | Prisma |
| External integration | OpenAQ API |
| Data ingestion | CSV processing |
| API | REST |
| Testing | Jest |
| Security | API-key-protected write operations |
| Development | Git, Docker |

## Architecture Overview

The backend is organised around environmental data management and reporting.

Its main responsibilities include:

- Managing monitoring stations.
- Receiving and processing environmental data.
- Importing observations from CSV files.
- Synchronising observations with the OpenAQ API.
- Validating and storing incoming data.
- Providing reporting and data-summary endpoints.

NestJS provides the application structure, while PostgreSQL stores the platform's relational data.

Prisma is used for database access and schema management.

## Core Backend Functionality

### 1. Environmental Data Ingestion

The application supports CSV-based ingestion of environmental observations.

The ingestion workflow involves:

- Receiving environmental data.
- Validating incoming records.
- Normalising data before persistence.
- Associating observations with monitoring stations.
- Storing accepted records in PostgreSQL.

Input validation helps prevent malformed data from entering the application's data layer.

### 2. OpenAQ API Integration

The backend integrates with the OpenAQ API to retrieve external air-quality observations.

The integration supports the platform's external data synchronisation functionality.

External API integrations need to account for:

- Unavailable external services.
- Request failures and timeouts.
- Unexpected response formats.
- Invalid or incomplete records.
- Repeated synchronisation attempts.

The integration is structured to keep external data retrieval separate from the platform's internal data management responsibilities.

### 3. Database and Data Management

PostgreSQL provides relational storage for environmental monitoring data.

Prisma manages database access and schema definitions.

The data layer includes entities for monitoring stations, air-quality observations and synchronisation records.

Database design considerations include:

- Relationships between monitoring stations and observations.
- Data validation before persistence.
- Appropriate database constraints.
- Query efficiency for reporting.
- Consistency during data ingestion and synchronisation.

### 4. API Security

The backend includes API-key-protected write operations and rate-limiting functionality.

These controls help restrict access to sensitive operations and reduce unwanted request volume.

Incoming requests are validated before application processing.

### 5. Reporting and Data Access

The platform exposes API functionality for retrieving environmental observations and generating data summaries.

The reporting layer makes stored observations available for further analysis and environmental research.

## Database Architecture

The application uses PostgreSQL with Prisma ORM.

The Prisma schema defines the platform's relational data models and database relationships.

Database migrations are used to manage schema changes.

For database-level guarantees such as uniqueness and duplicate prevention, refer to the actual constraints defined in `prisma/schema.prisma`.

## API and Integration Design

The backend follows a REST-oriented approach.

Its responsibilities are separated into application functionality for:

- Environmental data management.
- Monitoring station management.
- CSV ingestion.
- External data synchronisation.
- Reporting and data summaries.

API request validation and consistent error handling are important parts of the application design.

## Testing

The project includes automated tests using Jest.

Testing is important for verifying:

- Data validation.
- API behaviour.
- Environmental data processing.
- External integration handling.
- Error conditions.

See the repository's test files and CI workflow for the implemented test coverage.

## Running Locally

Clone the repository:

```bash
git clone https://github.com/Michealtimi/EnviroTrack-Research-Platform-.git
cd EnviroTrack-Research-Platform-
```

Install dependencies:

```bash
npm install
```

Configure the required environment variables using the project's environment example file.

Configure PostgreSQL and the external API settings required by the application.

Run Prisma generation and database migrations using the scripts defined in `package.json`.

Start the NestJS development server using the configured development script.

Refer to the environment example and project configuration for the exact variables and commands.

## Engineering Considerations

This project demonstrates backend engineering concerns around:

- External API integration.
- Data ingestion and validation.
- Relational database design.
- PostgreSQL-backed application development.
- ORM-based schema management.
- API security and rate limiting.
- Reporting endpoints.
- Automated testing.
- Handling unreliable external dependencies.

## Project Status

EnviroTrack is an ongoing environmental data research and software project.

The repository contains the application source code, database schema, API implementation and testing configuration.

For the exact implementation status of individual features, refer to the source code, tests, Prisma schema and CI workflow.

## Author

**Micheal Agunbiade**

Backend Engineer | Node.js · NestJS · TypeScript · PostgreSQL

- GitHub: https://github.com/Michealtimi
