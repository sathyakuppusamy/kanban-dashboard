
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REPO = '388033185081.dkr.ecr.ap-south-1.amazonaws.com/kanban-dashboard'
        CONTAINER_NAME = 'kanban-dashboard'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url:'https://github.com/sathyakuppusamy/kanban-dashboard.git'
            }
        }

        stage('Build Application') {
            steps {
                sh '''
                    npm ci
                    npm run build
                '''
            }
        }

        stage('Docker Build') {
            steps {
                script {
                    env.IMAGE_TAG = "build-${BUILD_NUMBER}-${GIT_COMMIT.take(7)}"
                    env.FULL_IMAGE = "${ECR_REPO}:${IMAGE_TAG}"
                }

                sh '''
                    docker build -t "$FULL_IMAGE" .
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    aws ecr get-login-password \
                      --region "$AWS_REGION" |
                    docker login \
                      --username AWS \
                      --password-stdin \
                      "$(echo "$ECR_REPO" | cut -d/ -f1)"

                    docker push "$FULL_IMAGE"
                '''
            }
        }

stage('Deploy to EC2') {
    steps {
        sh '''#!/bin/bash
            set -Eeuo pipefail

            OLD="${CONTAINER_NAME}-previous-${BUILD_NUMBER}"

            rollback() {
                echo "Deployment failed. Starting rollback."

                trap - ERR

                docker rm -f "$CONTAINER_NAME" 2>/dev/null || true

                if docker container inspect "$OLD" >/dev/null 2>&1; then
                    docker start "$OLD" || true
                    docker rename "$OLD" "$CONTAINER_NAME" || true
                fi
            }

            # Activate rollback if any command fails
            trap rollback ERR

            # Preserve the currently running version
            if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                docker rename "$CONTAINER_NAME" "$OLD"
                docker stop "$OLD"
            fi

            # Start the new application
            docker run -d \
              --name "$CONTAINER_NAME" \
              --restart unless-stopped \
              --memory=512m \
              --cpus=1.0 \
              -p 80:80 \
              "$FULL_IMAGE"

            # Wait for the application to respond
            READY=false

            for i in $(seq 1 30); do
                if curl -fsS --max-time 3 http://127.0.0.1/ >/dev/null; then
                    READY=true
                    break
                fi

                sleep 2
            done

            # Fail deployment if HTTP validation fails
            if [ "$READY" != true ]; then
                echo "Application did not become ready."
                false
            fi

            # Final HTTP validation
            curl -f --max-time 5 http://127.0.0.1/

            # Deployment succeeded; disable rollback
            trap - ERR

            # Remove previous version
            docker rm -f "$OLD" 2>/dev/null || true

            echo "Deployment successful!"
        '''
    }
}
        stage('Final Validation') {
            steps {
                sh '''
                    docker ps
                    docker inspect "$CONTAINER_NAME" \
                      --format '{{.State.Health.Status}}'

                    curl -f http://127.0.0.1/
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output and deployment logs.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}


