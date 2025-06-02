Welcome to the project-info wiki!

🚀 Web & DevOps Projects
1. [MealPlanner](https://github.com/nikitaks97/MealPlanner)
Stack: React, Node.js, Express, Docker, GitHub Actions, EC2

DevOps: CI/CD with GitHub Actions, Docker Compose deployment, health checks, SonarQube.

Function: Web app for organizing meals, recipes, and shopping lists.

2. [shopping-website](https://github.com/nikitaks97/shopping-website)
Stack: .NET 8, SQLite, Docker, AWS EKS

DevOps: GitHub Actions, SonarCloud, Docker Hub, Kubernetes deployment with Prometheus monitoring.

Function: E-commerce platform with end-to-end DevOps automation.

3. [inventoryapp](https://github.com/nikitaks97/inventoryapp)
Stack: Node.js, Express.js, EJS, Docker, Kubernetes

DevOps: GitHub Actions with testing, SonarCloud gates, automated deployments.

Function: Inventory management system with containerized infrastructure.

4. [healthcare-medicure-app](https://github.com/nikitaks97/healthcare-medicure-app)
Stack: Java, Spring Boot, Jenkins, Docker, Terraform, Helm, GKE

DevOps: Jenkins pipeline, GKE via Terraform, Helm deployments, Prometheus-Grafana stack.

Function: Hospital management app for doctors and patient scheduling.

5. [VacationDestinations](https://github.com/nikitaks97/VacationDestinations)
Stack: HTML (static)

DevOps: Likely frontend-only demo or static hosting.

Function: Showcases travel destinations.

6. [BlueberryBlog](https://github.com/nikitaks97/BlueberryBlog)
Stack: Python (likely Flask or Django)

DevOps: Potential backend deployment or Docker setup.

Function: Personal blogging platform.

7. [nodejs-app](https://github.com/nikitaks97/nodejs-app)
Stack: Node.js

DevOps: Likely includes containerization or basic CI.

Function: Backend service or demo app.

📦 Other Repositories (Template / Learning)
[js-code-repo-template-](https://github.com/nikitaks97/js-code-repo-template-) – JavaScript boilerplate.

[my-website-python](https://github.com/nikitaks97/my-website-python) – Basic website using HTML & Python.

[my-maven-repo](https://github.com/nikitaks97/my-maven-repo) – Java Maven project.

[nikitaks97](https://github.com/nikitaks97/nikitaks97) – Possibly a personal config or profile repo.


**# SOME PRACTICE PROJECTS FROM AZURE DEVOPS AND GITLAB:**


 practice_project
📁 Project Type: Git Repository + CI/CD Pipeline
🔗 Project URL: https://dev.azure.com/nikitaks997/practice_project

📝 Project Summary
The practice_project serves as a hands-on DevOps learning environment where you're experimenting with Git-based source control and Azure DevOps Pipelines. This is a great sandbox project for practicing key concepts in DevOps automation and CI/CD.


🔧 practice_project
A public DevOps learning project showcasing:

✅ Git-based source control

🔄 CI/CD pipeline using Azure Pipelines (View Pipeline)

☸️ Kubernetes deployment via [kubernetes_deploy.yml](https://dev.azure.com/nikitaks997/practice_project/_git/practice_project?path=/kubernetes_deploy.yml)

📂 Highlights:
Public project — no login required to view code or pipelines

CI/CD Automation — Pipeline builds and tests your code automatically

Kubernetes Ready — Deployments to Kubernetes clusters using YAML

☸️ About kubernetes_deploy.yml
This file defines a Kubernetes Deployment manifest, which:

Deploys a containerized application to a Kubernetes cluster

Specifies image, replicas, labels, and pod specs

Can be applied with kubectl apply -f kubernetes_deploy.yml

Used in CI/CD to automate application rollout in Kubernetes environments (e.g., AKS)

📊 sonarqube_pipeline.yml
🔗 View File

This pipeline is used to integrate SonarQube, a powerful static code analysis tool, into your CI/CD workflow.

What it does:
Analyzes your source code for bugs, code smells, vulnerabilities, and maintainability

Publishes a report to a connected SonarQube server

Ensures code quality checks are part of your build process

Typical steps in the pipeline:
Checkout code

Configure SonarQube scanner

Run analysis (SonarQubePrepare, Build, SonarQubeAnalyze, PublishQualityGateResult)

Optionally fail build if quality gate fails

🌍 [Terraform Project](https://dev.azure.com/nikitaks997/Terraform/)
This project demonstrates the use of Terraform for Infrastructure as Code (IaC) in Azure DevOps. It automates the provisioning of cloud infrastructure using version-controlled configuration files.

📂 Repository Overview
Repo Name: Terraform

Branches Found:

main (primary working branch)

dev (likely used for testing or staging Terraform changes)

⚙️ What It Does
Uses Terraform scripts to define and provision Azure resources like:

Resource groups

Virtual networks

VMs, storage, etc.

Likely integrates with Azure DevOps Pipelines to:

Initialize Terraform

Plan infrastructure changes

Apply them automatically or after approval

🔗 Project URL
🔗 https://dev.azure.com/nikitaks997/Terraform/


🧪 [GitHub Practice Project](https://dev.azure.com/nikitaks997/github_practice)
This project demonstrates how to integrate GitHub repositories with Azure DevOps for building CI/CD workflows. It includes two repositories and an active pipeline setup to automate GitHub-based workflows.

📁 Repositories
1. github_connect
Contains files like sonar.yml — a SonarQube integration pipeline

Used to test GitHub integration with Azure DevOps Pipelines

Likely linked with a GitHub repo for external source trigger

Notable File:
sonar.yml: Defines a pipeline to run SonarQube analysis on code pushed from GitHub

2. repo2
Contains sample files and a pipeline.yml file

Designed to explore how Azure DevOps can run pipelines on GitHub repositories

Notable File:
pipeline.yml: May define a simple build/test pipeline triggered by GitHub commits or pull requests

🔄 Pipelines
🔗 View Pipelines

Pipelines exist for running YAML-defined workflows from the above repos

Configured to trigger builds/tests when GitHub repos are updated

Demonstrates real-world CI/CD workflows with code quality checks

🔧 Key Learning Goals
Azure DevOps <--> GitHub integration

Triggering builds on GitHub events (push, PR)

Running SonarQube analysis on GitHub-hosted code

Testing multi-repo DevOps project structure

🔗 Project URL
https://dev.azure.com/nikitaks997/github_practice

