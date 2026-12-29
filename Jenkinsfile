pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    parameters {
        string(
            name: 'REGISTRY_URL',
            defaultValue: 'docker.io',
            description: 'Private Docker registry host, without https://'
        )
        string(
            name: 'REGISTRY_NAMESPACE',
            defaultValue: '',
            description: 'Registry namespace or project containing the private backend-app repository'
        )
    }

    environment {
        COMPOSE_PROJECT_NAME = "gestion-ci-${BUILD_NUMBER}"
        BACKEND_IMAGE = 'backend-app:latest'
        COMPOSE_BACKEND_IMAGE = 'devops-appgestiondesprojets-backend:local'
        DEPLOY_NETWORK = 'atelier4-cd-network'
        DEPLOY_PORT = '8082'
        MYSQL_DATABASE = 'test_db'
        MYSQL_USER = 'app'
        MYSQL_PASSWORD = 'dev-app-change-me'
        MYSQL_ROOT_PASSWORD = 'dev-root-change-me'
    }

    stages {
        stage('Validate Compose') {
            steps {
                sh 'docker compose config --quiet'
            }
        }

        stage('Validate registry settings') {
            steps {
                script {
                    def registry = params.REGISTRY_URL?.trim()
                    def namespace = params.REGISTRY_NAMESPACE?.trim()
                    if (!registry || !(registry ==~ /[A-Za-z0-9.-]+(?::[0-9]{1,5})?/)) {
                        error('Set REGISTRY_URL to a registry host, without a URL scheme.')
                    }
                    if (!namespace || !(namespace ==~ /[A-Za-z0-9][A-Za-z0-9._-]*(\/[A-Za-z0-9][A-Za-z0-9._-]*)*/)) {
                        error('Set REGISTRY_NAMESPACE to a valid registry namespace or project path.')
                    }
                    env.REGISTRY_URL = registry
                    env.PUBLISHED_IMAGE = "${registry}/${namespace}/backend-app:latest"
                }
            }
        }

        stage('Backend tests') {
            steps {
                sh 'docker compose --profile ci run --build --rm backend-test'
            }
        }

        stage('Build Docker images') {
            steps {
                sh 'docker build --tag "$BACKEND_IMAGE" --tag "$COMPOSE_BACKEND_IMAGE" ./backend'
                sh 'docker compose build frontend'
            }
        }

        stage('Push backend image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'REGISTRY_USER',
                    passwordVariable: 'REGISTRY_TOKEN'
                )]) {
                    sh '''
                        set +x
                        set -eu
                        printf '%s' "$REGISTRY_TOKEN" | docker login "$REGISTRY_URL" --username "$REGISTRY_USER" --password-stdin
                        trap 'docker logout "$REGISTRY_URL"' EXIT
                        docker tag "$BACKEND_IMAGE" "$PUBLISHED_IMAGE"
                        docker push "$PUBLISHED_IMAGE"
                        docker logout "$REGISTRY_URL"
                        trap - EXIT
                    '''
                }
            }
        }

        stage('Deploy MySQL') {
            steps {
                sh '''
                    set +x
                    set -eu
                    if ! docker network inspect "$DEPLOY_NETWORK" >/dev/null 2>&1; then
                        docker network create "$DEPLOY_NETWORK"
                    fi

                    if docker container inspect mysql >/dev/null 2>&1; then
                        owner="$(docker inspect --format '{{ index .Config.Labels "org.devops.atelier" }}' mysql)"
                        if [ "$owner" != "atelier4-cd" ]; then
                            echo "Refusing to reuse unmanaged container named mysql." >&2
                            exit 1
                        fi
                        if [ "$(docker inspect --format '{{.State.Running}}' mysql)" != "true" ]; then
                            docker start mysql
                        fi
                    else
                        docker run --detach \
                            --name mysql \
                            --label org.devops.atelier=atelier4-cd \
                            --network "$DEPLOY_NETWORK" \
                            --network-alias mysql \
                            --restart unless-stopped \
                            --env MYSQL_DATABASE="$MYSQL_DATABASE" \
                            --env MYSQL_USER="$MYSQL_USER" \
                            --env MYSQL_PASSWORD="$MYSQL_PASSWORD" \
                            --env MYSQL_ROOT_PASSWORD="$MYSQL_ROOT_PASSWORD" \
                            --volume atelier4-mysql-data:/var/lib/mysql \
                            --health-cmd='mysqladmin ping --host=127.0.0.1 --user=root --password="$MYSQL_ROOT_PASSWORD" --silent' \
                            --health-interval=5s \
                            --health-timeout=5s \
                            --health-retries=20 \
                            --health-start-period=20s \
                            mysql:8.4
                    fi

                    if ! docker network inspect --format '{{range .Containers}}{{.Name}} {{end}}' "$DEPLOY_NETWORK" | grep -qw mysql; then
                        docker network connect --alias mysql "$DEPLOY_NETWORK" mysql
                    fi

                    for attempt in $(seq 1 120); do
                        status="$(docker inspect --format '{{.State.Health.Status}}' mysql)"
                        if [ "$status" = "healthy" ]; then
                            break
                        fi
                        if [ "$status" = "unhealthy" ]; then
                            docker logs mysql
                            exit 1
                        fi
                        sleep 2
                    done
                    if [ "$(docker inspect --format '{{.State.Health.Status}}' mysql)" != "healthy" ]; then
                        docker logs mysql
                        echo "MySQL did not become healthy before the timeout." >&2
                        exit 1
                    fi
                '''
            }
        }

        stage('Deploy backend-app') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'REGISTRY_USER',
                    passwordVariable: 'REGISTRY_TOKEN'
                )]) {
                    sh '''
                        set +x
                        set -eu
                        printf '%s' "$REGISTRY_TOKEN" | docker login "$REGISTRY_URL" --username "$REGISTRY_USER" --password-stdin
                        trap 'docker logout "$REGISTRY_URL"' EXIT
                        docker pull "$PUBLISHED_IMAGE"
                        docker tag "$PUBLISHED_IMAGE" "$BACKEND_IMAGE"

                        if docker container inspect backend-app >/dev/null 2>&1; then
                            owner="$(docker inspect --format '{{ index .Config.Labels "org.devops.atelier" }}' backend-app)"
                            if [ "$owner" != "atelier4-cd" ]; then
                                echo "Refusing to replace unmanaged container named backend-app." >&2
                                exit 1
                            fi
                            docker rm --force backend-app
                        fi

                        docker run --detach \
                            --name backend-app \
                            --label org.devops.atelier=atelier4-cd \
                            --network "$DEPLOY_NETWORK" \
                            --restart unless-stopped \
                            --publish "127.0.0.1:${DEPLOY_PORT}:8080" \
                            --env SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/${MYSQL_DATABASE}?createDatabaseIfNotExist=true" \
                            --env SPRING_DATASOURCE_USERNAME="$MYSQL_USER" \
                            --env SPRING_DATASOURCE_PASSWORD="$MYSQL_PASSWORD" \
                            "$BACKEND_IMAGE"
                        docker logout "$REGISTRY_URL"
                        trap - EXIT
                    '''
                }
            }
        }

        stage('Verify deployment') {
            steps {
                sh '''
                    set -eu
                    for attempt in $(seq 1 120); do
                        status="$(docker inspect --format '{{.State.Health.Status}}' backend-app)"
                        if [ "$status" = "healthy" ]; then
                            break
                        fi
                        if [ "$status" = "unhealthy" ]; then
                            docker logs backend-app
                            exit 1
                        fi
                        sleep 2
                    done
                    if [ "$(docker inspect --format '{{.State.Health.Status}}' backend-app)" != "healthy" ]; then
                        docker logs backend-app
                        echo "backend-app did not become healthy before the timeout." >&2
                        exit 1
                    fi
                    docker ps
                    docker logs backend-app
                    curl --fail --silent --show-error "http://127.0.0.1:${DEPLOY_PORT}/entreprise/all"
                '''
            }
        }
    }

    post {
        always {
            sh 'docker compose down --volumes --remove-orphans'
        }
    }
}
