
pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'tusharbhendarkar30111999'
        BACKEND_IMAGE = 'tusharbhendarkar30111999/three-tier-backend'
        FRONTEND_IMAGE = 'tusharbhendarkar30111999/three-tier-frontend'
        AWS_REGION = 'ap-south-1'
        APP_INSTANCE = 'i-04da57fb27d295c22'
    }

    stages {
        stage('Verify Repository') {
            steps {
                echo 'Checking project structure'
                sh 'test -f backend/Dockerfile'
                sh 'test -f frontend/Dockerfile'
                sh 'echo Repository verified'
            }
        }

        stage('Build Backend Image') {
            steps {
                sh 'docker build -t three-tier-backend:v2 ./backend'
            }
        }

        stage('Build Frontend Image') {
            steps {
                sh 'docker build -t three-tier-frontend:v3 ./frontend'
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_TOKEN'
                )]) {
                    sh 'echo "$DOCKER_TOKEN" | docker login -u "$DOCKER_USER" --password-stdin'
                }
            }
        }

        stage('Tag and Push Images') {
            steps {
                sh '''
                    docker tag three-tier-backend:v2 ${BACKEND_IMAGE}:v2
                    docker tag three-tier-frontend:v3 ${FRONTEND_IMAGE}:v3
                    docker push ${BACKEND_IMAGE}:v2
                    docker push ${FRONTEND_IMAGE}:v3
                '''
            }
        }

        stage('Deploy to Application EC2') {
            steps {
                sh '''
                    COMMAND_ID=$(/usr/local/bin/aws ssm send-command \
                      --instance-ids "$APP_INSTANCE" \
                      --document-name AWS-RunShellScript \
                      --parameters '{"commands":["sudo docker pull tusharbhendarkar30111999/three-tier-backend:v2","sudo docker rm -f three-tier-backend-test || true","sudo docker run -d --name three-tier-backend-test --network three-tier-test-network --env-file /home/ssm-user/AWS-Based-Three-Tier-Web-Application-Deployment/backend/.env tusharbhendarkar30111999/three-tier-backend:v2","sudo docker pull tusharbhendarkar30111999/three-tier-frontend:v3","sudo docker rm -f three-tier-frontend-test || true","sudo docker run -d --name three-tier-frontend-test --network three-tier-test-network -p 8081:80 -v /home/ssm-user/three-tier-test-nginx.conf:/etc/nginx/conf.d/default.conf:ro tusharbhendarkar30111999/three-tier-frontend:v3"]}' \
                      --region "$AWS_REGION" \
                      --query 'Command.CommandId' \
                      --output text)

                    echo "SSM Command ID: $COMMAND_ID"

                    for i in $(seq 1 30); do
                      STATUS=$(/usr/local/bin/aws ssm get-command-invocation \
                        --command-id "$COMMAND_ID" \
                        --instance-id "$APP_INSTANCE" \
                        --region "$AWS_REGION" \
                        --query 'Status' --output text 2>/dev/null || true)

                      echo "Deployment status: $STATUS"

                      if [ "$STATUS" = "Success" ]; then
                        exit 0
                      fi

                      if [ "$STATUS" = "Failed" ] || [ "$STATUS" = "TimedOut" ] || [ "$STATUS" = "Cancelled" ]; then
                        /usr/local/bin/aws ssm get-command-invocation \
                          --command-id "$COMMAND_ID" \
                          --instance-id "$APP_INSTANCE" \
                          --region "$AWS_REGION" \
                          --no-cli-pager
                        exit 1
                      fi

                      sleep 5
                    done

                    echo "Deployment status check timed out"
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
