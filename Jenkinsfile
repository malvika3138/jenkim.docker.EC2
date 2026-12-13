
pipeline {
    agent any

    environment {
        EC2_HOST = '3.111.174.85'
    }

    stages {

        // Stage 1: Get application code from GitHub
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        // Stage 2: Generate Dockerfile automatically
        stage('Generate Dockerfile') {
            steps {
                writeFile file: 'Dockerfile',
                    text: '''FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
'''
            }
        }

        // Stage 3: Build Docker image and push to Docker Hub
        stage('Build and Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS'
                    )
                ]) {
                    bat '''
                    @echo off

                    powershell -NoProfile -Command "$env:DH_PASS | docker login -u $env:DH_USER --password-stdin"

                    docker build -t %DH_USER%/ec2-demo:latest .

                    docker push %DH_USER%/ec2-demo:latest

                    docker logout
                    '''
                }
            }
        }

        // Stage 4: Deploy application on AWS EC2
        stage('Deploy on EC2') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS'
                    ),
                    file(
                        credentialsId: 'ec2-private-key',
                        variable: 'SSH_KEY'
                    )
                ]) {
                    bat '''
                    @echo off

                    set "PATH=C:\\Program Files\\Git\\usr\\bin;%PATH%"

                    ssh -i "%SSH_KEY%" -o StrictHostKeyChecking=accept-new ubuntu@%EC2_HOST% "docker pull %DH_USER%/ec2-demo:latest && (docker rm -f ec2-demo || true) && docker run -d --name ec2-demo --restart unless-stopped -p 80:80 %DH_USER%/ec2-demo:latest"
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Application successfully deployed on AWS EC2!'
            echo 'Open http://3.111.174.85 in your browser.'
        }

        failure {
            echo 'Deployment failed. Check Jenkins Console Output.'
        }
    }
}
