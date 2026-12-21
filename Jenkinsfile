



               
pipeline {
    agent any

    stages {

        stage('1. Checkout Code') {
            steps {
                checkout scm
                echo 'GitHub checkout successful'
            }
        }

        stage('2. Application Build & Test') {
            steps {
                bat '"C:\\Users\\Shrushti Patil\\AppData\\Local\\Python\\bin\\python.exe" --version'
                bat '"C:\\Users\\Shrushti Patil\\AppData\\Local\\Python\\bin\\python.exe" app.py'
                echo 'Python application executed successfully'
            }
        }

        stage('3. Build & Tag Docker Image') {
            steps {
                bat '"C:\\Users\\Shrushti Patil\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" --version'
                bat '"C:\\Users\\Shrushti Patil\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" build -t localhost:5000/abh-app:latest .'
                echo 'Docker image built successfully'
            }
        }

        stage('4. Push Image to Registry') {
            steps {
                bat '"C:\\Users\\Shrushti Patil\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin\\docker.exe" push localhost:5000/abh-app:latest'
                echo 'Docker image pushed successfully'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed! Check Console Output.'
        }
    }
}
