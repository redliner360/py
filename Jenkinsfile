pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "redliner240/py"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/redliner360/py.git'
            }
        }

        // ✅ LOGIN FIRST
        stage('Docker Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-hub-credm',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    bat "docker login -u %USER% -p %PASS%"
                }
            }
        }

        // ✅ THEN BUILD
        stage('Build Image') {
            steps {
                bat "docker build -t redliner240/ullas:latest ."
            }
        }

        // ✅ THEN PUSH
        stage('Push Image') {
            steps {
                bat "docker push redliner240/ullas:latest"
            }
        }
    }
}