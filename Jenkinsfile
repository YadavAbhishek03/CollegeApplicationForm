pipeline {
    agent any

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        IMAGE_NAME = 'collegeapplicationform_backend'
        REGISTRY = 'abhiyadav260'
        TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout Repository') {
            steps {
                checkout scm
            }
        }

        stage('Validate Source Code') {
            steps {
                sh '''
                    docker run --rm \
                    -v "$WORKSPACE:/app:ro" \
                    -w /app \
                    node:24-alpine \
                    node --check server.js
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t "$REGISTRY/$IMAGE_NAME:$TAG" .
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'docker-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x

                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" --password-stdin

                        docker push "$REGISTRY/$IMAGE_NAME:$TAG"
                    '''
                }
            }
        }

        stage('Deploy Application') {
            steps {
                withCredentials([
                    string(credentialsId: 'db-host', variable: 'DB_HOST'),
                    string(credentialsId: 'db-user', variable: 'DB_USER'),
                    string(credentialsId: 'db-password', variable: 'DB_PASSWORD'),
                    string(credentialsId: 'db-name', variable: 'DB_NAME')
                ]) {
                    sh '''
                        set +x

                        docker compose -p college-app pull
                        docker compose -p college-app up -d
                        docker compose -p college-app ps
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    curl --fail \
                    --retry 10 \
                    --retry-delay 5 \
                    --retry-connrefused \
                    --max-time 10 \
                    http://localhost:5000/
                '''
            }
        }
    }

    post {
        success {
            echo 'Deployment successful!'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            sh 'docker logout || true'
        }
    }
}
