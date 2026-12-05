
pipeline {
    agent any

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

        stage('Verify Docker Images') {
            steps {
                sh 'docker images'
            }
        }
    }
}
