# Highway Interoperability System

## Project Overview

This project is a full-stack software solution developed for the Software Engineering course at the National Technical University of Athens (NTUA). It addresses the challenge of Toll Interoperability, enabling the management of crossing data, financial settlement (clearing) between highway operators, and statistical data analysis.

The system consists of a RESTful API, a Command Line Interface (CLI) for administration, and a Web Dashboard for stakeholders.

## System Architecture

The codebase is organized into the following modules:

* **back-end/**: REST API built with Node.js and Express. Handles data persistence (MySQL) and business logic.
* **front-end/**: Web-based user interface for visualizing toll statistics and operator debts.
* **cli-client/**: Command-line tool for system administration and data management.
* **db_scripts/**: SQL files for database schema creation and initial data seeding.
* **documentation/**: UML diagrams and Software Requirements Specification (SRS).

## Prerequisites

* Node.js (v18 or later recommended)
* MySQL Server

## Installation and Execution

### 1. Database Setup

Ensure your MySQL instance is running. Execute the scripts found in `back-end/db_scripts/` to initialize the schema and load the default dataset.

### 2. Start the Backend Server

Navigate to the backend directory and start the service:

`cd back-end`
`npm install`
`node server.js`

The server will initialize on port **9115** by default.

### 3. Access the Web Dashboard

Once the server is running, the web application is accessible via browser at:
http://localhost:9115/

### 4. Run the CLI Tool

The Command Line Interface is located in the `cli-client` directory.

`cd cli-client`
`npm install`

You can run the executable directly (Git Bash/Linux):
`./se2436 [command]`

Or using node:
`node se2436 [command]`

## Demo Credentials

The following user accounts are pre-configured in the database for demonstration and testing purposes:

| Role | Username | Password | Access Level |
| --- | --- | --- | --- |
| **Operational User** | `alexlam` | `pass1@aodos` | View interactive maps and toll usage |
| **Administrator** | `admin` | `admin1234!` | System management, data reset, health checks |
| **Data Analyst** | `rapto` | `marmitasports` | View statistics from the data of all operators |

## API Documentation

The REST API documentation conforms to the OpenAPI 3.0 standard.

* **Postman Collection:** Available in `back-end/api_documentation/`
* **Swagger/OpenAPI:** See `swagger_doc.json`

## License

This project was created for academic purposes.
