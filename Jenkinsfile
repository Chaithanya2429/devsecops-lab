pipeline {
    agent any
    environment {
        IMAGE_NAME = "devsecops-demo-app"
        CONTAINER_NAME = "demo-web-container"
    }
    stages {
        stage('1. Checkout Code') {
            steps {
                checkout scm
            }
        }
        stage('2. Build Docker Image') {
            steps {
                bat "docker build -t %IMAGE_NAME%:latest ."
            }
        }
        stage('3. Security Scan (Trivy)') {
            steps {
                bat "docker run --rm -v //var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image --severity CRITICAL --exit-code 1 %IMAGE_NAME%:latest"
            }
        }
        stage('4. Deploy Container') {
            steps {
                bat """
                    docker stop %CONTAINER_NAME% 2>nul || exit /b 0
                    docker rm %CONTAINER_NAME% 2>nul || exit /b 0
                    docker run -d --name %CONTAINER_NAME% -p 8085:80 %IMAGE_NAME%:latest
                """
            }
        }
    }
    post {
        success {
            withCredentials([string(credentialsId: 'discord-webhook', variable: 'DISCORD_URL')]) {
                bat 'curl -H "Content-Type: application/json" -d "{\\"content\\": \\" **BUILD PASSED:** Pipeline #%BUILD_NUMBER% deployed successfully!\\"}" "%DISCORD_URL%"'
            }
        }
        failure {
            withCredentials([string(credentialsId: 'discord-webhook', variable: 'DISCORD_URL')]) {
                bat 'curl -H "Content-Type: application/json" -d "{\\"content\\": \\" **BUILD FAILED:** Pipeline #%BUILD_NUMBER% stopped! Check Jenkins logs.\\"}" "%DISCORD_URL%"'
            }
        }
    }
}
