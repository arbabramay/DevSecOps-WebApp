pipeline {
    agent any

    environment {
        IMAGE_NAME = 'student-task-manager'
        CONTAINER_NAME = 'student-task-manager'
        HOST_PORT = '8082'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Required Files') {
            steps {
                sh '''
                    set -eu
                    for file in index.html style.css script.js Dockerfile nginx.conf sonar-project.properties; do
                        test -s "$file" || { echo "ERROR: Missing or empty required file: $file"; exit 1; }
                    done
                    grep -q '<title>Student Task Manager</title>' index.html
                    grep -q '<h1 id="app-title">Student Task Manager</h1>' index.html
                    echo 'Required files and application name validated successfully.'
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool name: 'SonarScanner', type: 'hudson.plugins.sonar.SonarRunnerInstallation'
                    withSonarQubeEnv('SonarQube') {
                        withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                            sh "\"${scannerHome}/bin/sonar-scanner\" -Dsonar.token=\"\$SONAR_TOKEN\""
                        }
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build --pull -t "$IMAGE_NAME:$BUILD_NUMBER" -t "$IMAGE_NAME:latest" .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f "$CONTAINER_NAME" 2>/dev/null || true
                    docker run -d --name "$CONTAINER_NAME" --restart unless-stopped -p "$HOST_PORT:80" "$IMAGE_NAME:$BUILD_NUMBER"
                    sleep 3
                    docker inspect --format='{{json .State.Health.Status}}' "$CONTAINER_NAME"
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment successful: http://localhost:8082'
        }
        failure {
            echo 'Pipeline stopped. Deployment was not performed after a failed stage or Quality Gate.'
        }
    }
}
