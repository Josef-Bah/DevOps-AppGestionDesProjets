pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    parameters {
        booleanParam(
            name: 'PUSH_IMAGES',
            defaultValue: false,
            description: 'Push built images to Docker Hub using the configured Jenkins credential'
        )
        string(
            name: 'DOCKERHUB_NAMESPACE',
            defaultValue: '',
            description: 'Docker Hub namespace, required only when PUSH_IMAGES is enabled'
        )
    }

    environment {
        COMPOSE_PROJECT_NAME = "gestion-ci-${BUILD_NUMBER}"
        BACKEND_IMAGE = 'devops-appgestiondesprojets-backend:local'
        FRONTEND_IMAGE = 'devops-appgestiondesprojets-frontend:local'
    }

    stages {
        stage('Validate Compose') {
            steps {
                sh 'docker compose config --quiet'
            }
        }

        stage('Backend tests') {
            steps {
                sh 'docker compose --profile ci run --build --rm backend-test'
            }
        }

        stage('Build Docker images') {
            steps {
                sh 'docker compose build backend frontend'
            }
        }

        stage('Push Docker images') {
            when {
                expression { params.PUSH_IMAGES }
            }
            steps {
                script {
                    if (!params.DOCKERHUB_NAMESPACE?.trim()) {
                        error('Set DOCKERHUB_NAMESPACE before enabling PUSH_IMAGES.')
                    }
                    withCredentials([usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )]) {
                        sh '''
                            set +x
                            printf '%s' "$DOCKERHUB_TOKEN" | docker login --username "$DOCKERHUB_USER" --password-stdin
                            trap 'docker logout' EXIT
                            docker tag "$BACKEND_IMAGE" "docker.io/$DOCKERHUB_NAMESPACE/appgestiondesprojets-backend:$BUILD_NUMBER"
                            docker tag "$FRONTEND_IMAGE" "docker.io/$DOCKERHUB_NAMESPACE/appgestiondesprojets-frontend:$BUILD_NUMBER"
                            docker push "docker.io/$DOCKERHUB_NAMESPACE/appgestiondesprojets-backend:$BUILD_NUMBER"
                            docker push "docker.io/$DOCKERHUB_NAMESPACE/appgestiondesprojets-frontend:$BUILD_NUMBER"
                            docker logout
                        '''
                    }
                }
            }
        }
    }

    post {
        always {
            sh 'docker compose down --volumes --remove-orphans'
        }
    }
}
