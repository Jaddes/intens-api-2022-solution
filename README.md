# Intens API 2022 DevOps Solution

This project contains Dockerized Spring Boot API, GitHub Actions CI/CD workflows, GHCR image publishing, and local Docker deployment instructions.

## Overview

The application is a Java 8 Spring Boot API created for the Intens API DevOps assignment. It exposes a root endpoint:

```text
GET /
```

Expected response:

```text
Intens Praksa 2022!
```

The application port is configured through the `PORT` environment variable:

```properties
server.port=${PORT}
```

## Technologies

- Java 8
- Spring Boot 2.6.4
- Maven Wrapper
- Docker
- GitHub Actions
- GitHub Container Registry

## Project Structure

```text
.
├── .github/workflows/
│   ├── docker-publish.yml
│   └── pr-tests.yml
├── src/
├── Dockerfile
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

## Run Locally With Java

Set the required `PORT` environment variable and start the API.

PowerShell:

```powershell
$env:PORT=8080
.\mvnw.cmd spring-boot:run
```

Open:

```text
http://localhost:8080/
```

Or test with:

```powershell
curl http://localhost:8080/
```

Expected response:

```text
Intens Praksa 2022!
```

## Run Tests

The tests also require the `PORT` environment variable because the Spring context reads `server.port=${PORT}`.

PowerShell:

```powershell
$env:PORT=8080
.\mvnw.cmd test
```

Linux/macOS:

```bash
PORT=8080 ./mvnw test
```

## Build Docker Image Locally

Build the Spring Boot jar first:

```powershell
$env:PORT=8080
.\mvnw.cmd clean package
```

Build the Docker image:

```powershell
docker build -t intens-api-2022 .
```

## Run Docker Container Locally

```powershell
docker run --rm -e PORT=8080 -p 8080:8080 intens-api-2022
```

Verify:

```powershell
curl http://localhost:8080/
```

Expected response:

```text
Intens Praksa 2022!
```

## CI Workflow

The PR test workflow is defined in:

```text
.github/workflows/pr-tests.yml
```

It runs automatically for pull requests targeting `master`.

Workflow steps:

1. Checkout repository
2. Set up Java 8
3. Set `PORT=8080`
4. Run Maven tests with `./mvnw test`

## CD Workflow

The Docker publish workflow is defined in:

```text
.github/workflows/docker-publish.yml
```

It runs automatically on every push to `master`.

Workflow steps:

1. Checkout repository
2. Set up Java 8
3. Set `PORT=8080`
4. Build the application with `./mvnw clean package`
5. Log in to GitHub Container Registry
6. Build Docker image
7. Push Docker image to GHCR

Repository workflow permissions must allow package publishing:

```text
Settings -> Actions -> General -> Workflow permissions -> Read and write permissions
```

## GHCR Image

Published image:

```text
ghcr.io/jaddes/intens-api-2022-solution:latest
```

Pull the image:

```powershell
docker pull ghcr.io/jaddes/intens-api-2022-solution:latest
```

Run the published image:

```powershell
docker run --rm -e PORT=8080 -p 8080:8080 ghcr.io/jaddes/intens-api-2022-solution:latest
```

If the image cannot be pulled by reviewers, make the package public in GitHub:

```text
GitHub repository -> Packages -> intens-api-2022-solution -> Package settings -> Change visibility -> Public
```

## Local Deployment

Deployment is prepared with Docker running locally. The deployed API URL is:

```text
http://localhost:8080/
```

This satisfies the assignment option that allows deployment using Docker locally.
