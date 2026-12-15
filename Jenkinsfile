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
}pipeline {
    agent any

    tools {
        nodejs 'node'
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
                        env.LOGO_FILE  = 'src/logo-main.svg'
                    } else if (env.BRANCH_NAME == 'dev') {
                        env.IMAGE_NAME = 'nodedev'
                        env.HOST_PORT  = '3001'
                        env.LOGO_FILE  = 'src/logo-dev.svg'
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
                sh "cp ${LOGO_FILE} src/logo.svg"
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
