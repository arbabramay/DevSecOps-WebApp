# Student Task Manager

A responsive JavaScript web application that lets students add, complete, and delete tasks. Tasks are saved in browser local storage.

## Run locally with Docker

```bash
docker build -t student-task-manager .
docker run -d --name student-task-manager -p 8082:80 student-task-manager
```

Open <http://localhost:8082>.

## DevSecOps pipeline

The `Jenkinsfile` implements the required gated delivery flow:

1. Check out the public GitHub repository.
2. Validate the required files and application name.
3. Run SonarQube static analysis.
4. wait for the SonarQube Quality Gate.
5. Build the Docker image only when the gate passes.
6. Deploy the container on port `8082`.

If the Quality Gate fails, `abortPipeline: true` stops the pipeline before the Docker build and deployment stages.

## Required Jenkins configuration

- SonarQube server name: `SonarQube`
- SonarScanner installation name: `SonarScanner`
- Secret text credential ID: `sonar-token`
- SonarQube webhook URL: `http://jenkins:8080/sonarqube-webhook/`
- Jenkins agent must have Docker CLI access and permission to use the Docker Engine.

## SonarQube result explanation

The Quality Gate summarizes reliability, security, maintainability, duplication, and test coverage conditions. A passing gate means the configured conditions have been met. Any reported issue should be reviewed in **SonarQube → Project → Issues**, corrected in the source code, committed, and analyzed again. Deployment is intentionally blocked until the gate returns `OK`.
