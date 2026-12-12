# DevSecOps CI/CD Security Pipeline

![CI Pipeline](https://github.com/ajnaselman1/devsecops-cicd-pipeline/actions/workflows/ci.yml/badge.svg)
An automated DevSecOps pipeline that integrates security testing, vulnerability scanning, containerization, and continuous integration into the software development lifecycle.

## Project Overview

This project demonstrates how security can be integrated into a CI/CD pipeline using modern DevSecOps tools.

A lightweight Flask application is automatically tested, analyzed for security issues, containerized with Docker, and scanned for vulnerabilities using Trivy.

## Technologies Used

- **Python 3.12** – Application development
- **Flask** – Web application framework
- **Pytest** – Automated testing
- **Bandit** – Python security analysis
- **Docker** – Application containerization
- **Trivy** – Container vulnerability scanning
- **GitHub Actions** – CI/CD automation

## CI/CD Pipeline

The GitHub Actions workflow performs the following steps:

1. Checks out the source code.
2. Sets up Python.
3. Installs application and development dependencies.
4. Runs automated tests using Pytest.
5. Performs static security analysis using Bandit.
6. Builds the Docker image.
7. Scans the Docker image for HIGH and CRITICAL vulnerabilities using Trivy.

Unfixed vulnerabilities are ignored by Trivy, while vulnerabilities with available fixes remain subject to the pipeline's security threshold.

## Application Endpoints

| Endpoint | Description |
|---|---|
| `/` | Application information |
| `/health` | Health check |

## Run Locally

Clone the repository:

```bash
git clone https://github.com/ajnaselman1/devsecops-cicd-pipeline.git
cd devsecops-cicd-pipeline
```

Install dependencies:

```bash
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

Run tests:

```bash
python -m pytest -v
```

Run Bandit:

```bash
bandit -r app/
```

Build Docker image:

```bash
sudo docker build -t devsecops-app:latest .
```

Run the container:

```bash
sudo docker run -d -p 127.0.0.1:5000:5000 --name devsecops-container devsecops-app:latest
```

Check application health:

```bash
curl http://127.0.0.1:5000/health
```

## Security Features

- Automated Python security analysis.
- Automated unit testing.
- Docker image vulnerability scanning.
- CI/CD security integration.
- Security-focused build validation.

## Project Goals

- Demonstrate practical DevSecOps principles.
- Automate security checks within CI/CD.
- Improve application and container security.
- Build a reproducible security-focused deployment workflow.


