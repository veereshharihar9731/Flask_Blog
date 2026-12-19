
pipeline {
    agent {
        label 'ubuntu && docker'
    }

    environment {
        IMAGE_NAME = 'flask-blog'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'

                git branch: 'main',
                    url: 'https://github.com/veereshharihar9731/Flask_Blog.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Test Docker Image') {
            steps {
                echo 'Verifying Docker image'

                sh 'docker image inspect ${IMAGE_NAME}:${BUILD_NUMBER}'
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Deploying Flask Blog using Docker Compose'

                sh '''
                    docker compose down
                    docker compose up -d --build
                '''
            }
        }
    }

    post {
        success {
            echo 'Flask Blog pipeline completed successfully!'
        }

        failure {
            echo 'Flask Blog pipeline failed. Check console output.'
        }
    }
}

