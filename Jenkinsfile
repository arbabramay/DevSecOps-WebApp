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
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        docker run --rm \
                          --network devsecops-lab_default \
                          -e SONAR_HOST_URL=http://sonarqube:9000 \
                          -e SONAR_TOKEN="$SONAR_TOKEN" \
                          -v "$WORKSPACE:/usr/src" \
                          sonarsource/sonar-scanner-cli:latest
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    timeout(time: 5, unit: 'MINUTES') {
                        sh '''
                            set -eu
                            CE_TASK_ID=$(sed -n 's/^ceTaskId=//p' .scannerwork/report-task.txt)
                            test -n "$CE_TASK_ID"

                            while true; do
                                CE_RESPONSE=$(curl -fsS -u "$SONAR_TOKEN:" "http://sonarqube:9000/api/ce/task?id=$CE_TASK_ID")
                                CE_STATUS=$(printf '%s' "$CE_RESPONSE" | grep -o '"status":"[^"]*"' | head -1 | cut -d'"' -f4)
                                if [ "$CE_STATUS" = "SUCCESS" ]; then
                                    ANALYSIS_ID=$(printf '%s' "$CE_RESPONSE" | sed -n 's/.*"analysisId":"\([^"]*\)".*/\1/p')
                                    break
                                fi
                                if [ "$CE_STATUS" = "FAILED" ] || [ "$CE_STATUS" = "CANCELED" ]; then
                                    echo "SonarQube background task: $CE_STATUS"
                                    exit 1
                                fi
                                sleep 3
                            done

                            GATE_RESPONSE=$(curl -fsS -u "$SONAR_TOKEN:" "http://sonarqube:9000/api/qualitygates/project_status?analysisId=$ANALYSIS_ID")
                            GATE_STATUS=$(printf '%s' "$GATE_RESPONSE" | grep -o '"status":"[^"]*"' | head -1 | cut -d'"' -f4)
                            echo "SonarQube Quality Gate: $GATE_STATUS"
                            test "$GATE_STATUS" = "OK"
                        '''
                    }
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
