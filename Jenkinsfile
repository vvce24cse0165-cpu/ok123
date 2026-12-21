

pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\Shrushti Patil\\AppData\\Local\\Python\\bin\\python.exe'
        DOCKER = 'C:\\Users\\Shrushti Patil\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe'
        IMAGE = 'localhost:5000/abh-app:latest'
    }

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
                echo 'GitHub checkout successful'
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"%PYTHON%" --version'
                bat '"%PYTHON%" app.py'
                echo 'Application executed successfully'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '"%DOCKER%" build -t %IMAGE% .'
                echo 'Docker image built successfully'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat '"%DOCKER%" push %IMAGE%'
                echo 'Image pushed successfully'
            }
        }

        stage('5. Verify Docker Image') {
            steps {
                bat '"%DOCKER%" pull %IMAGE%'
                echo 'Docker image verified successfully'
            }
        }
    }

    post {
        success {
            echo 'Congratulations! All pipeline stages completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
