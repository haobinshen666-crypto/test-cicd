pipeline {
    agent any

    environment {
        APP_NAME = "jenkins-demo-app"
        APP_PORT = "5002"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${APP_NAME}:latest .'
            }
        }

        stage('Stop Old Container') {
            steps {
                sh 'docker rm -f ${APP_NAME} || true'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker run -d \
                  --name ${APP_NAME} \
                  -p ${APP_PORT}:5000 \
                  ${APP_NAME}:latest
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline finished successfully'
        }
        failure {
            echo 'Pipeline failed'
        }
        always {
            sh 'docker ps -a || true'
        }
    }
}
