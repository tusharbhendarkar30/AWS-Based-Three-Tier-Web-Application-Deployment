
pipeline {
    agent any

    stages {
        stage('Verify Repository') {
            steps {
                echo 'Checking project structure'
                sh 'ls -la'
                sh 'test -f backend/package.json'
                sh 'test -f frontend/package.json'
            }
        }

        stage('Docker Version') {
            steps {
                sh 'docker --version'
                sh 'docker ps'
            }
        }

        stage('Docker Test') {
            steps {
                sh 'docker run --rm hello-world'
            }
        }
    }
}
