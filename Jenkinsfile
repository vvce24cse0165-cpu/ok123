
pipeline {
    agent any

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
                echo 'GitHub code downloaded successfully'
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat 'python --version'
                bat 'python app.py'
                echo 'Python application executed successfully'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat 'docker build -t localhost:5000/abh-app:latest .'
                echo 'Docker image built successfully'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat 'docker push localhost:5000/abh-app:latest'
                echo 'Docker image pushed successfully'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
