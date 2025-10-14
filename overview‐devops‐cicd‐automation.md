# Overview of DevOps and CI/CD Automation

This page describes overview and basics of DevOps, CI/CD automation, and how we can automate deployments using the CI/CD tools.

## Overview of DevOps

![overview-devops](https://miro.medium.com/v2/resize:fit:1400/1*JN1goL5bECwdU0JiaxBt-w.jpeg)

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

## Continuous Integration (CI)

**Continuous Integration (CI)** is a software development practice where developers frequently push their code changes into a central Git repository and each change triggers an automated **build** and **test** process.

For example,
when a developer pushes code changes into the Git repository, CI automatially triggers building and testing the app.

Key Steps in CI:

 - **Commit**: Developers push code changes to a Git repository.

 - **Build**: The CI server pulls the code, compiles it, and creates a artifact (For example; an executable file, a Docker container image).

 - **Test**: Automated tests like unit tests and static code analysis.
 

## Continuous Delivery and Deployment (CD)
 
**Continuous Delivery (CD)** is the practice of ensuring that the software, which has successfully passed the CI stage, is always in a deployable state. All code changes are automatically built, tested, and deployed to the staging environment.

> **Key Point**
The deployment to the production environment is a **manual step**, usually triggered by an operations team member. This allows for a final manual quality gate, acceptance testing, or a business decision on the release timing.


**Continuous Deployment (CD)** extends Continuous Delivery by automatically deploying every change that successfully passes all automated tests directly into the production environment without human intervention.

> **Key Point**
There is **no manual gate** between the final staging environment and production.

## Manual vs CI/CD Automation

<img width="707" height="637" alt="manul-vs-cicd-automation" src="https://github.com/user-attachments/assets/0b60d6d9-9adb-4d4d-81a0-4ca3d79b5acc" />
