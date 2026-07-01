# FastAPI Authentication API

A backend application built with **FastAPI**, **PostgreSQL**, and **Docker** that demonstrates user authentication using **JSON Web Tokens (JWT)**. The project provides a simple starting point for building secure REST APIs with a containerized development environment.

## Features

* User authentication with JWT
* FastAPI REST API
* PostgreSQL database integration
* Dockerized application setup
* Interactive API documentation with Swagger UI

## Tech Stack

* Python
* FastAPI
* PostgreSQL
* Docker & Docker Compose
* JWT Authentication

## Running the Project

### Requirements

* Docker
* Docker Compose

### Start the application

```bash
docker compose up --build
```

After the containers are running:

* API: http://localhost:8000
* Swagger Documentation: http://localhost:8000/docs
* pgAdmin: http://localhost:5050

## Authentication

Authenticate by sending a **POST** request to the `/token` endpoint with valid user credentials. The returned JWT can then be used to access protected endpoints.

## API Endpoints

Example endpoints included in the project:

* `POST /token`
* `GET /users`
* `POST /users`

## Development

The application uses environment variables stored in a `.env` file for database configuration and JWT settings.

To rebuild after making changes:

```bash
docker compose up --build
```

## Future Improvements

* Role-based authorization
* Refresh token support
* Automated testing with Pytest
* CI/CD pipeline integration
* Logging and monitoring
* Pagination and filtering for API endpoints
