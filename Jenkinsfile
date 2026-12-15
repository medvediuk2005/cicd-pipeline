pipeline {
    agent any

    tools {
        nodejs 'node'
    }

    environment {
        IMAGE_NAME = "${env.BRANCH_NAME == 'main' ? 'nodemain' : 'nodedev'}"
        HOST_PORT  = "${env.BRANCH_NAME == 'main' ? '3000' : '3001'}"
        LOGO_FILE  = "${env.BRANCH_NAME == 'main' ? 'src/logo-main.svg' : 'src/logo-dev.svg'}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Replace Logo') {
            steps {
                sh 'cp ${LOGO_FILE} src/logo.svg'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:v1.0 .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker stop ${IMAGE_NAME} || true
                    docker rm ${IMAGE_NAME} || true
                    docker run -d --name ${IMAGE_NAME} --expose ${HOST_PORT} -p ${HOST_PORT}:3000 ${IMAGE_NAME}:v1.0
                '''
            }
        }
    }
}
