
pipeline {
    agent {
        label 'ubuntu && docker'
    }

    environment {
    IMAGE_NAME = 'veereshharihar/flask-blog'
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

	stage('Push to Docker Hub') {
    steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-credentials',
            usernameVariable: 'DOCKERHUB_USERNAME',
            passwordVariable: 'DOCKERHUB_PASSWORD'
        )]) {
            sh '''
                set +x

                echo "$DOCKERHUB_PASSWORD" | docker login \
                    -u "$DOCKERHUB_USERNAME" \
                    --password-stdin

                docker tag ${IMAGE_NAME}:${BUILD_NUMBER} ${IMAGE_NAME}:latest

                docker push ${IMAGE_NAME}:${BUILD_NUMBER}
                docker push ${IMAGE_NAME}:latest

                docker logout
            '''
        }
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

