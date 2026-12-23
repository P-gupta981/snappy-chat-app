pipeline {
    agent any

    environment {
        FRONTEND_IMAGE = 'chat-app-frontend'
        BACKEND_IMAGE  = 'chat-app-backend'

        DEPLOY_HOST = 'credentials('deployment-host')'
        DEPLOY_USER = 'ubuntu'
        DEPLOY_DIR  = '/home/ubuntu/chat-app'

        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Images') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS'
                    )
                ]) {
                    sh '''
                        docker build --pull \
                          -t $DH_USER/$FRONTEND_IMAGE:$IMAGE_TAG \
                          ./public

                        docker build --pull \
                          -t $DH_USER/$BACKEND_IMAGE:$IMAGE_TAG \
                          ./server
                    '''
                }
            }
        }

        stage('Security Scan') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS'
                    )
                ]) {
                    sh '''
                        trivy image --exit-code 0 \
                          --severity HIGH,CRITICAL \
                          $DH_USER/$FRONTEND_IMAGE:$IMAGE_TAG

                        trivy image --exit-code 0 \
                          --severity HIGH,CRITICAL \
                          $DH_USER/$BACKEND_IMAGE:$IMAGE_TAG
                    '''
                }
            }
        }

        stage('Push to DockerHub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DH_PASS" | docker login \
                          -u "$DH_USER" --password-stdin

                        docker push $DH_USER/$FRONTEND_IMAGE:$IMAGE_TAG
                        docker push $DH_USER/$BACKEND_IMAGE:$IMAGE_TAG

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy on Remote EC2') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DH_USER',
                        passwordVariable: 'DH_PASS'
                    )
                ]) {
                    sshagent(credentials: ['deploy-ssh-key']) {
                        sh '''
                            printf '%s\\n' "$DH_PASS" | ssh \
                              "$DEPLOY_USER@$DEPLOY_HOST" \
                              "docker login -u '$DH_USER' --password-stdin &&
                               cd '$DEPLOY_DIR' &&
                               export DOCKERHUB_USER='$DH_USER' &&
                               export IMAGE_TAG='$IMAGE_TAG' &&
                               docker compose pull &&
                               docker compose up -d --remove-orphans &&
                               docker compose ps"
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            sh '''
                docker logout || true
                docker image prune -f || true
            '''
        }

        success {
            echo "Deployment successful. Build: ${BUILD_NUMBER}"
        }

        failure {
            echo 'Pipeline failed. Check Jenkins console output.'
        }
    }
}
