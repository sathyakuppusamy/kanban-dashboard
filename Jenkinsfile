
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
                sh '''
                    set -eu

                    OLD="${CONTAINER_NAME}-previous-${BUILD_NUMBER}"

                    # Preserve the existing container
                    if docker container inspect "$CONTAINER_NAME" >/dev/null 2>&1; then
                        docker rename "$CONTAINER_NAME" "$OLD"
                        docker stop "$OLD"
                    fi

                    # Restore the old container if deployment fails
                    rollback() {
                        echo "Deployment failed. Starting rollback."

                        docker rm -f "$CONTAINER_NAME" 2>/dev/null || true

                        if docker container inspect "$OLD" >/dev/null 2>&1; then
                            docker start "$OLD"
                            docker rename "$OLD" "$CONTAINER_NAME"
                        fi
                    }

                    trap rollback ERR

                    # Start new version with resource limits
                    docker run -d \
                      --name "$CONTAINER_NAME" \
                      --restart unless-stopped \
                      --memory=512m \
                      --cpus=1.0 \
                      -p 80:8080 \
                      "$FULL_IMAGE"

                    # Wait for Docker health check
                    for i in $(seq 1 30); do
                        STATUS=$(docker inspect \
                          --format '{{.State.Health.Status}}' \
                          "$CONTAINER_NAME" 2>/dev/null || echo starting)

                        if [ "$STATUS" = "healthy" ]; then
                            break
                        fi

                        if [ "$STATUS" = "unhealthy" ]; then
                            echo "Container health check failed"
                            false
                        fi

                        sleep 2
                    done

                    test "$STATUS" = "healthy"

                    # Verify actual HTTP response
                    curl -f --max-time 5 http://127.0.0.1/

                    # Deployment passed; remove old version
                    trap - ERR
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


