
pipeline {
    agent any

    stages {
        stage('Verify Repository') {
            steps {
                echo 'Starting Three-Tier Application CI/CD'

                sh 'pwd'
                sh 'ls -la'

                sh 'test -f backend/package.json'
                sh 'test -f frontend/package.json'

                echo 'Repository structure verified successfully!'
            }
        }
    }
}
