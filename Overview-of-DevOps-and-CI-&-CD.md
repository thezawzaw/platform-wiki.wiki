This page describes overview and basics of DevOps, CI/CD automation, and how we can automate deployments using the CI/CD tools.

## Overview of DevOps

<img alt="devops-overview" src="https://assets.techrepublic.com/uploads/2023/03/Figure.B.DevOps.jpeg" />

DevOps a set of practices, cultural mindset, and tools that integrate and automate software development (Dev) and IT operations (Ops) teams.

### Core Concepts

DevOps aims to automate and streamline the processes between the teams so they can build, test, and release software faster and more reliably. And emphasizes shared ownership, collaboration, and continuous improvement throughout the entire application lifecycle

Key ideas include:

 - **Automation**: Automating as much of the software delivery process as possible (e.g., building, testing, deploying).

 - **Continuous Everything**: Embracing Continuous Integration (CI), Continuous Delivery (CD), and Continuous Deployment.

- **Monitoring and Logging**: Implementing robust systems to track application and infrastructure performance in real-time.

 - **Infrastructure as Code (IaC)**: Managing and provisioning infrastructure through code (like configuration files) rather than manual processes.

- **Collaboration**: Fostering a culture where Dev and Ops work together throughout the entire product lifecycle.

### The DevOps Lifecycle

 - **Plan**: Project requirements and feedback are gathered to define and prioritize.

 - **Code**: Developers write and commit code to the Git repository.

 - **Build**:	The code is compiled, and the application is packaged (often into a container image like Docker).

 - **Test**:	Automated tests (unit, integration, end-to-end) run against the built artifact.
 
 - **Release**:	The artifact is prepared for deployment.
 
 - **Deploy**:	The application is automatically pushed to the target environment (e.g., production servers, cloud).

 - **Operate**:	The application runs, and the infrastructure is managed.
 
  - **Monitor**:	Performance, user behavior, and system health are continuously tracked.

## Introduction to CI and CD
<img width="1177" height="500" alt="cicd-introduction" src="https://github.com/user-attachments/assets/a7de6f63-ca62-4e92-838a-ee9c059533dc" />

### Continuous Integration (CI)

**Continuous Integration (CI)** is a software development practice where developers frequently push their code changes into a central Git repository and each change triggers an automated **build** and **test** process.

For example,
when a developer pushes code changes into the Git repository, CI automatially triggers building and testing the app.

Key Steps in CI:

 - **Commit**: Developers push code changes to a Git repository.

 - **Build**: The CI server pulls the code, compiles it, and creates a artifact (For example; an executable file, a Docker container image).

 - **Test**: Automated tests like unit tests and static code analysis.
 

### Continuous Delivery and Deployment (CD)
 
**Continuous Delivery (CD)** is the practice of ensuring that the software, which has successfully passed the CI stage, is always in a deployable state. All code changes are automatically built, tested, and deployed to the staging environment.

> **Key Point**
The deployment to the production environment is a **manual step**, usually triggered by an operations team member. This allows for a final manual quality gate, acceptance testing, or a business decision on the release timing.


**Continuous Deployment (CD)** extends Continuous Delivery by automatically deploying every change that successfully passes all automated tests directly into the production environment without human intervention.

> **Key Point**
There is **no manual gate** between the final staging environment and production.

## CI/CD Tools
![cicd-tools](https://github.com/user-attachments/assets/22999cc8-ff03-4db2-93c8-3428719d83d7)

<p style="text-align:center;">Photo Credit to ByteByteGo</p>

## Manual vs CI/CD Automation

<img width="707" height="637" alt="manul-vs-cicd-automation" src="https://github.com/user-attachments/assets/0b60d6d9-9adb-4d4d-81a0-4ca3d79b5acc" />

### Manual
In a manual way, the developer needs to build and test the app manually. And then, the system admin or engineer needs to configure and deploy the app to the server manually.

### CI/CD Automation

In the CI/CD automation way,

- When a developer pushes code changes into the central Git repository, it automatically triggers the CI pipeline to build the app and run the unit tests or integration tests.

- And after the CI pipeline has passed, it automatically triggers the CD pipeline to deploy the app to the server. 

## Demo: Fully Automated CI/CD Pipeline using GitLab CI and Argo CD
<img width="959" height="544" alt="k8s-gitops-cicd" src="https://github.com/user-attachments/assets/0835a564-184c-407a-916f-65c3f0a19411" />

Documentation: [https://gitlab.com/zawzaw.me/k8s-gitops-airnav-dev/-/blob/main/docs/README.md](https://gitlab.com/zawzaw.me/k8s-gitops-airnav-dev/-/blob/main/docs/README.md)
