
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'anil-demo-app'
        IMAGE_TAG = 'latest'
        REGISTRY = 'localhost:5000'
        PYTHON = 'C:\\Users\\STUDENT\\AppData\\Local\\Programs\\Python\\Python313\\python.exe'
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
                bat 'dir'
                echo 'Python verification successful'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
                bat 'docker tag %IMAGE_NAME%:%IMAGE_TAG% %REGISTRY%/%IMAGE_NAME%:%IMAGE_TAG%'
                echo 'Docker image built and tagged'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat 'docker push %REGISTRY%/%IMAGE_NAME%:%IMAGE_TAG%'
                echo 'Image pushed successfully'
            }
        }

        stage('5. Verify Docker Image') {
            steps {
                bat 'docker images'
                bat 'curl http://localhost:5000/v2/_catalog'
                echo 'Docker registry verification completed'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
