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




# GITLAB PROJECTS

<html>
<body>
<!--StartFragment--><h2 data-start="125" data-end="146">📘 Project Summary</h2>
<h3 data-start="148" data-end="174">📌 Name: <code data-start="161" data-end="174">spring_test</code></h3>
<p data-start="176" data-end="369">This repository contains a <strong data-start="203" data-end="230">Spring Boot application</strong> intended for experimentation or learning purposes. It provides a foundational backend Java project setup, likely focused on demonstrating:</p>
<ul data-start="371" data-end="506">
<li data-start="371" data-end="409">
<p data-start="373" data-end="409">REST API structure using Spring Boot</p>
</li>
<li data-start="410" data-end="460">
<p data-start="412" data-end="460">Basic application logic and package organization</p>
</li>
<li data-start="461" data-end="506">
<p data-start="463" data-end="506">Java-based microservice-style project setup</p>
</li>
</ul>
<hr data-start="508" data-end="511">
<h2 data-start="513" data-end="553">📁 Repository Structure (Main Branch)</h2>
<div class="_tableContainer_16hzy_1"><div tabindex="-1" class="_tableWrapper_16hzy_14 group flex w-fit flex-col-reverse">
Path | Description
-- | --
src/main/java/ | Core Java source code for the Spring Boot application
src/main/resources/ | Application resources like application.properties
pom.xml | Maven configuration file defining dependencies and build setup
.gitignore | Lists files/folders to be ignored by Git
README.md | (Currently missing — recommended to add a short project intro here)

<div class="sticky end-(--thread-content-margin) h-0 self-end select-none"><div class="absolute end-0 flex items-end"><span class="" data-state="closed"><button class="bg-token-bg-primary hover:bg-token-bg-tertiary text-token-text-secondary my-1 rounded-sm p-1 transition-opacity group-[:not(:hover):not(:focus-within)]:pointer-events-none group-[:not(:hover):not(:focus-within)]:opacity-0"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span></div></div></div></div>
<hr data-start="1272" data-end="1275">
<h2 data-start="1277" data-end="1301">🛠️ Technologies Used</h2>
<ul data-start="1303" data-end="1530">
<li data-start="1303" data-end="1384">
<p data-start="1305" data-end="1384"><strong data-start="1305" data-end="1320">Spring Boot</strong> – Java-based framework for building REST APIs and microservices</p>
</li>
<li data-start="1385" data-end="1445">
<p data-start="1387" data-end="1445"><strong data-start="1387" data-end="1396">Maven</strong> – For build automation and dependency management</p>
</li>
<li data-start="1446" data-end="1530">
<p data-start="1448" data-end="1530"><strong data-start="1448" data-end="1460">Java 11+</strong> – (Based on typical Spring Boot setups, unless overridden in pom.xml)</p>
</li>
</ul>
<hr data-start="1532" data-end="1535">
<h2 data-start="1537" data-end="1564">🚀 Possible Improvements</h2>
<ol data-start="1566" data-end="1875">
<li data-start="1566" data-end="1662">
<p data-start="1569" data-end="1662"><strong data-start="1569" data-end="1588">Add a README.md</strong> – Describe what the app does, how to run it locally, and expected output.</p>
</li>
<li data-start="1663" data-end="1753">
<p data-start="1666" data-end="1753"><strong data-start="1666" data-end="1688">Add .gitlab-ci.yml</strong> – To set up GitLab CI/CD for building/testing/deploying the app.</p>
</li>
<li data-start="1754" data-end="1816">
<p data-start="1757" data-end="1816"><strong data-start="1757" data-end="1787">Add unit/integration tests</strong> – To validate functionality.</p>
</li>
<li data-start="1817" data-end="1875">
<p data-start="1820" data-end="1875"><strong data-start="1820" data-end="1842">Include Dockerfile</strong> – For containerized deployments.</p>
</li>
</ol>
<hr data-start="1877" data-end="1880">
<h2 data-start="1882" data-end="1900">🔗 Project Link</h2>
<p data-start="1902" data-end="1987">🔗 <a data-start="1905" data-end="1987" rel="noopener" target="_new" class="" href="https://gitlab.com/nikikkit/spring_test">https://gitlab.com/nikikkit/spring_test</a></p><!--EndFragment-->
</body>
</html>



