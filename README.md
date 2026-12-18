# DevOps Practical

[![CI Pipeline](https://github.com/chaniru-weerasuriya/Devops-Practical/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/chaniru-weerasuriya/Devops-Practical/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)

A university DevOps practical demonstrating the development, automated testing, continuous integration, containerization and Kubernetes deployment configuration of a small Python web application.

## Overview

The application exposes a single HTTP endpoint using Flask. Its deliberately simple functionality makes it suitable for learning the DevOps workflow around an application rather than focusing on complex business logic.

- Implement a minimal Flask HTTP endpoint.
- Validate its HTTP response using Pytest.
- Automatically run tests on pushes to the main branch with GitHub Actions.
- Package the application using a Dockerfile.
- Define Kubernetes Deployment and Service resources.

## Implementation Status

| Component | Status |
| --- | --- |
| Flask application | Implemented |
| Endpoint regression test | Implemented |
| GitHub Actions continuous integration | Configured; latest run passed at the time of documentation |
| Docker containerization | Dockerfile configured; build and runtime not independently verified for this README |
| Kubernetes Deployment and Service | Manifests configured; actual cluster deployment not verified |
| Continuous deployment | Not implemented in the current CI workflow |

[View the verified successful CI run](https://github.com/chaniru-weerasuriya/Devops-Practical/actions/runs/44790829962).

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Python | Application runtime (Python 3.9 in the existing lab configuration) |
| Flask 3.0.0 | HTTP application framework |
| Pytest 7.4.0 | Automated test framework |
| GitHub Actions | Continuous integration |
| Docker | Application containerization |
| Kubernetes | Deployment and service configuration |

## Architecture and Workflow

```mermaid
flowchart LR
    A[Push to main] --> B[GitHub Actions]
    B --> C[Install Python dependencies]
    C --> D[Run Pytest]
    E[Flask application] --> F[Dockerfile]
    F -. Manual image build and publishing .-> G[Container image]
    G -. Planned cluster deployment .-> H[Kubernetes Deployment]
    H --> I[Kubernetes Service]
```

The automated pipeline currently runs tests only. Container image builds, publication and Kubernetes deployment are separate activities; they are not automated by the existing workflow.

## Repository Structure

```text
Devops-Practical/
├── .github/
│   └── workflows/
│       └── ci.yml
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── .dockerignore
├── .gitignore
├── app.py
├── Dockerfile
├── requirements.txt
├── test_app.py
└── README.md
```

## Getting Started

### Prerequisites

- Git
- Python with pip (the existing lab CI and Docker configuration use Python 3.9)
- Docker Desktop or Docker Engine for container execution
- A test Kubernetes cluster and kubectl only if experimenting with the deployment manifests

### Run locally

The following commands are suitable for Windows PowerShell.

```powershell
git clone https://github.com/chaniru-weerasuriya/Devops-Practical.git
Set-Location Devops-Practical
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe app.py
```

Open <http://localhost:5000>.

Expected HTTP Response:

```text
Hello, DevOps World! V1
```

Stop the application with Ctrl+C when finished.

### Run Automated Tests

From the repository root:

```powershell
.\.venv\Scripts\python.exe -m pytest
```

The test in `test_app.py` checks that the root endpoint returns HTTP 200 and the expected response text.

### Build and Run with Docker

```powershell
docker build -t devops-practical:local .
docker run --rm --name devops-practical -p 127.0.0.1:5000:5000 devops-practical:local
```

Visit <http://localhost:5000> to check the containerized application. Stop the container with Ctrl+C.

These commands are provided as reproduction steps; a fresh Docker build was not independently executed when preparing this documentation.

## Continuous Integration

The workflow in [`.github/workflows/ci.yml`](.github/workflows/ci.yml) runs automatically when code is pushed to `main`.

1. Check out the repository.
2. Set up Python 3.9.
3. Install dependencies from `requirements.txt`.
4. Run Pytest.

Workflow results are available in the [Actions tab](https://github.com/chaniru-weerasuriya/Devops-Practical/actions).

## Kubernetes Configuration

| Resource | Configuration |
| --- | --- |
| [Deployment](k8s/deployment.yaml) | Two desired replicas; container port 5000 |
| [Service](k8s/service.yaml) | NodePort service; service port 80; target port 5000 |

The Deployment currently references `chaniruweerasuriya/flask-app:v1`. Before testing the manifests, verify that the image exists and is accessible to the selected test cluster, or build and publish an appropriate image and update the reference.

**Deployment status:** The Kubernetes manifests were created as part of the lab, but cluster deployment and service accessibility have not been verified.

## Learning Outcomes

- Connecting a Python application to an automated testing workflow.
- Using GitHub Actions to run tests on code changes.
- Writing a Dockerfile to package an application.
- Understanding Kubernetes Deployments, replicas and Services.
- Distinguishing continuous integration from continuous delivery and deployment.

## Limitations and Future Improvements

This repository is an academic learning project, not a production service.

- Modernize the Python runtime and review dependency versions.
- Add more tests, a health endpoint and container health checks.
- Extend CI to validate container builds.
- Verify deployment in an isolated Kubernetes environment.
- Add image publishing and deployment automation when appropriate.
- Introduce resource limits, readiness and liveness probes, and production security controls.

## Project Background

Developed as a university DevOps practical exercise by Chaniru Weerasuriya to strengthen hands-on experience with application testing, CI, Docker and Kubernetes configuration.
