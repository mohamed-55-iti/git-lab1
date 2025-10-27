pipeline {
    agent any

    environment {
        IMAGE_NAME = "nodejs-docker-app"
        CONTAINER_NAME = "nodejs-app-container"
        PORT = "3000"
    }

    stages {
        stage('Checkout') {
            steps {
                echo '📦 Checking out source code...'
                git branch: 'main', url: 'https://github.com/mohamed-55-iti/git-lab1.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo '🐳 Building Docker image...'
                script {
                    sh "docker build -t ${IMAGE_NAME}:latest ."
                }
            }
        }

        stage('Run Container') {
            steps {
                echo '🚀 Running Docker container...'
                script {
                    // Remove old container if running
                    sh """
                    if [ \$(docker ps -aq -f name=${CONTAINER_NAME}) ]; then
                        docker stop ${CONTAINER_NAME} || true
                        docker rm ${CONTAINER_NAME} || true
                    fi
                    """

                    // Run new container
                    sh "docker run -d -p ${PORT}:3000 --name ${CONTAINER_NAME} ${IMAGE_NAME}:latest"
                }
            }
        }
    }

    post {
        success {
            echo "✅ Deployment complete! App is running on port ${PORT}"
            sh "docker ps"
        }
        failure {
            echo "❌ Pipeline failed. Check console output for details."
        }
    }
}
