
pipeline {
    agent any

    environment {
        DOCKERHUB_USER = 'tusharbhendarkar30111999'
        BACKEND_IMAGE = 'tusharbhendarkar30111999/three-tier-backend'
        FRONTEND_IMAGE = 'tusharbhendarkar30111999/three-tier-frontend'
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
    }

    post {
        always {
            sh 'docker logout || true'
        }
    }
}
