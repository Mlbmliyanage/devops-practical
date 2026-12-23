# DevOps Practical – Flask CI/CD Pipeline

## Project Overview

This project demonstrates the implementation of a DevOps
workflow using a Python Flask web application, automated
testing, version control, continuous integration,
containerization, Kubernetes orchestration, and continuous
deployment to the cloud.

## Technologies Used

- Python 3.12
- Flask
- PyTest
- Git and GitHub
- GitHub Actions
- Docker
- Kubernetes
- Render
- Visual Studio Code

## Project Structure

```text
devops-practical/
├── .github/
│   └── workflows/
│       └── ci.yml
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
├── .dockerignore
├── .gitignore
├── Dockerfile
├── app.py
├── requirements.txt
├── test_app.py
└── README.md
```

## Phase 1 – Local Development and Version Control

A Flask web application was developed using Python.
Automated tests were implemented using PyTest.
The source code was managed using Git and GitHub.

### Run the Application Locally

```bash
pip install -r requirements.txt
python app.py
```

### Run Automated Tests

```bash
python -m pytest
```

## Phase 2 – Continuous Integration

GitHub Actions was configured to automatically install
dependencies and execute automated tests when changes
were pushed to the repository.

The CI pipeline successfully passed the automated tests.

## Phase 3 – Docker Containerization

The Flask application was containerized using Docker.
A Dockerfile and .dockerignore file were created to
provide a consistent application environment.

## Phase 4 – Kubernetes Orchestration

Kubernetes deployment and service configuration files
were created to manage and expose the Flask application.

The following Kubernetes capabilities were demonstrated:

- Application deployment
- Service configuration
- Horizontal scaling to four replicas
- Automatic pod replacement and self-healing

### Verify Kubernetes Resources

```bash
kubectl get pods
kubectl get deployments
kubectl get services
```

### Scale the Deployment

```bash
kubectl scale deployment flask-deployment --replicas=4
```

## Phase 5 – Continuous Deployment

The GitHub repository was connected to Render for
automatic cloud deployment.

The application was initially deployed as Version 1.
The source code and automated test were then updated
to Version 2 and pushed to GitHub.

GitHub Actions successfully executed the automated tests,
and Render automatically deployed the updated application.

## Live Application

https://devops-practical-32bq.onrender.com

### Current Application Output

```text
Hello, DevOps World! V2
```

## GitHub Repository

https://github.com/Mlbmliyanage/devops-practical

## Project Outcomes

- Successful automated testing
- Successful continuous integration
- Docker containerization
- Kubernetes deployment and scaling
- Kubernetes self-healing
- Successful cloud deployment
- Automatic deployment of application updates

## Conclusion

This practical demonstrates the DevOps lifecycle through
source control, automated testing, continuous integration,
containerization, container orchestration, and continuous
deployment.

## Author

M.L.B.M. Liyanage

BSc (Hons) in Software Engineering

NSBM Green University