pipeline {
    agent any

    tools {
        nodejs 'Node_7.8.0'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Set Env Vars') {
            steps {
                script {
                    if (env.BRANCH_NAME == 'main') {
                        env.IMAGE_NAME = 'nodemain'
                        env.HOST_PORT  = '3000'
                        env.LOGO_FILE  = 'logo-main.svg'
                    } else if (env.BRANCH_NAME == 'dev') {
                        env.IMAGE_NAME = 'nodedev'
                        env.HOST_PORT  = '3001'
                        env.LOGO_FILE  = 'logo-dev.svg'
                    } else {
                        error "Pipeline підтримує тільки гілки main/dev"
                    }
                }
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
                sh "cp public/images/${LOGO_FILE} public/images/logo.svg"
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:v1.0 ."
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    RUNNING=$(docker ps -q)
                    if [ -n "$RUNNING" ]; then
                        docker stop $RUNNING
                    fi
                    ALL=$(docker ps -aq)
                    if [ -n "$ALL" ]; then
                        docker rm $ALL
                    fi
                    docker run -d --expose ${HOST_PORT} -p ${HOST_PORT}:3000 ${IMAGE_NAME}:v1.0
                '''
            }
        }
    }
}
