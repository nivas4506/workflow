# DevOps Pipeline Implementation Notes

This document serves as a technical record of the implementation details, design decisions, and execution steps for the DevOps Pipeline project. 

## 1. Java Application & Code Quality
- **Design Decision**: A simple Java application (`App.java`) was chosen to demonstrate code quality checks. 
- **Intentional Flaws (Resolved)**: 
  - Initially, intentional code duplication was added (two identical methods: `processOrder` and `processReturn`) to trigger SonarQube's duplication metrics. 
  - An intentional bug (`ArithmeticException: / by zero`) and unused variables were added to demonstrate SonarQube's bug detection.
- **Refactoring**: The duplication was subsequently resolved by extracting the logic into a single private method `executeOrderLogic()`. The arithmetic bug and unused variable were also fixed.
- **Tooling**: Maven was used (`pom.xml`) because it integrates seamlessly with the `sonar-maven-plugin`.

## 2. SonarQube Static Analysis
- **Design Decision**: A `docker-compose.yml` file was created to easily spin up a local instance of SonarQube (`sonarqube:lts-community`). This avoids the need for the user to install SonarQube directly on their host OS.
- **Configuration**: The Maven project was configured with `<sonar.projectKey>` and `<sonar.projectName>` properties to ensure the analysis maps correctly when pushed to the SonarQube server.

## 3. Docker Containerization
- **Design Decision**: A multi-stage `Dockerfile` was utilized to keep the final image size minimal and secure.
- **Build Stage**: Uses `eclipse-temurin:17-jdk-alpine` to compile the Java code and package the `.jar` using Maven.
- **Run Stage**: Uses `eclipse-temurin:17-jre-alpine` (Java Runtime Environment only) to execute the compiled `.jar`. 
- **Optimization**: A `.dockerignore` file was added to prevent the `target/` directory and IDE metadata from being sent to the Docker daemon.

## 4. Kubernetes Orchestration
- **Design Decision**: Minikube was targeted for local Kubernetes development.
- **Configuration**: A basic Pod configuration (`k8s/nginx-pod.yaml`) deploying an Nginx container was provided as a scaffold. This demonstrates the capability to deploy to a cluster using a declarative YAML file.

## 5. GitHub Actions CI/CD
- **Design Decision**: GitHub Actions was chosen for the CI/CD pipeline due to its native integration with GitHub repositories.
- **Workflow (`.github/workflows/ci.yml`)**: 
  - Triggers on `push` and `pull_request` to `main` and `develop` branches.
  - Automates checking out code, setting up JDK 17, and running Maven build and tests (`mvn clean test`).
  - Includes a placeholder step for SonarQube analysis, which requires setting up `SONAR_TOKEN` and `SONAR_HOST_URL` as GitHub Secrets for remote execution.

## 6. Gitflow & Version Control
- **Workflow Executed**:
  1. Initialized a Git repository and established a `main` and `develop` branch structure.
  2. Branched out into `feature/feature-a` and `feature/feature-b`.
  3. Introduced an intentional merge conflict by modifying the same lines in `README.md` across both feature branches.
  4. Attempted to merge both features into `develop`, which resulted in a conflict.
  5. Resolved the conflict manually by preserving the changes from both features and committed the merge.
