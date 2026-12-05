pipeline {
    agent any

    environment {
        // -------------------------------------------------------
        // CHANGE THIS to your Docker Hub username
        // -------------------------------------------------------
        DOCKER_HUB             = 'rajdeep20'
        DOCKER_CREDENTIALS_ID  = '025f33cd-98cf-4a9c-be93-1fc40e131820'   // Jenkins credential ID (set token in Jenkins Credentials, not here)
        KUBECONFIG_CREDENTIALS_ID = 'k8s-kubeconfig'       // Jenkins credential ID

        // Image tag: use build number for traceability
        IMG_TAG = "${env.BUILD_NUMBER}"
    }

    stages {

        // -------------------------------------------------------
        // 1. Pull code from Git
        // -------------------------------------------------------
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        // -------------------------------------------------------
        // 2. Build all 4 Docker images in parallel
        // -------------------------------------------------------
        stage('Build Docker Images') {
            parallel {
                stage('auth-service') {
                    steps {
                        sh """
                            docker build \
                              -t ${DOCKER_HUB}/auth-service:${IMG_TAG} \
                              -t ${DOCKER_HUB}/auth-service:latest \
                              ./authService
                        """
                    }
                }
                stage('user-service') {
                    steps {
                        sh """
                            docker build \
                              -t ${DOCKER_HUB}/user-service:${IMG_TAG} \
                              -t ${DOCKER_HUB}/user-service:latest \
                              ./userService
                        """
                    }
                }
                stage('expense-service') {
                    steps {
                        sh """
                            docker build \
                              -t ${DOCKER_HUB}/expense-service:${IMG_TAG} \
                              -t ${DOCKER_HUB}/expense-service:latest \
                              ./expenseService
                        """
                    }
                }
                stage('ds-service') {
                    steps {
                        sh """
                            docker build \
                              -t ${DOCKER_HUB}/ds-service:${IMG_TAG} \
                              -t ${DOCKER_HUB}/ds-service:latest \
                              ./dsService
                        """
                    }
                }
            }
        }

        // -------------------------------------------------------
        // 3. Push all images to Docker Hub
        // -------------------------------------------------------
        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKER_CREDENTIALS_ID}",
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh """
                        echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_HUB}/auth-service:${IMG_TAG}
                        docker push ${DOCKER_HUB}/auth-service:latest

                        docker push ${DOCKER_HUB}/user-service:${IMG_TAG}
                        docker push ${DOCKER_HUB}/user-service:latest

                        docker push ${DOCKER_HUB}/expense-service:${IMG_TAG}
                        docker push ${DOCKER_HUB}/expense-service:latest

                        docker push ${DOCKER_HUB}/ds-service:${IMG_TAG}
                        docker push ${DOCKER_HUB}/ds-service:latest
                    """
                }
            }
        }

        // -------------------------------------------------------
        // 4. Deploy to Kubernetes
        // -------------------------------------------------------
        stage('Deploy to Kubernetes') {
            steps {
                withKubeConfig([credentialsId: "${KUBECONFIG_CREDENTIALS_ID}"]) {
                    sh """
                        # --- Apply all manifests (idempotent) ---
                        kubectl apply -f k8s/01-zookeeper-kafka.yaml
                        kubectl apply -f k8s/02-mysql.yaml

                        # --- Wait for infra to be ready before services ---
                        kubectl rollout status deployment/zookeeper -n getgreen --timeout=120s
                        kubectl rollout status deployment/kafka -n getgreen --timeout=180s
                        kubectl rollout status deployment/mysql -n getgreen --timeout=180s

                        # --- Apply microservices & Kong ---
                        kubectl apply -f k8s/03-microservices.yaml
                        kubectl apply -f k8s/04-kong.yaml

                        # --- Rolling update: pin to this build's image tag ---
                        kubectl set image deployment/auth-service    auth-service=${DOCKER_HUB}/auth-service:${IMG_TAG}       -n getgreen
                        kubectl set image deployment/user-service    user-service=${DOCKER_HUB}/user-service:${IMG_TAG}       -n getgreen
                        kubectl set image deployment/expense-service expense-service=${DOCKER_HUB}/expense-service:${IMG_TAG} -n getgreen
                        kubectl set image deployment/ds-service      ds-service=${DOCKER_HUB}/ds-service:${IMG_TAG}           -n getgreen

                        # --- Wait for rollouts to complete ---
                        kubectl rollout status deployment/auth-service    -n getgreen --timeout=180s
                        kubectl rollout status deployment/user-service    -n getgreen --timeout=180s
                        kubectl rollout status deployment/expense-service -n getgreen --timeout=180s
                        kubectl rollout status deployment/ds-service      -n getgreen --timeout=180s
                        kubectl rollout status deployment/kong            -n getgreen --timeout=120s

                        echo "===== All pods ====="
                        kubectl get pods -n getgreen
                        echo "===== Services ====="
                        kubectl get svc  -n getgreen
                    """
                }
            }
        }
    }

    // -------------------------------------------------------
    // Post-build notifications
    // -------------------------------------------------------
    post {
        success {
            echo """
            ✅ Deployment successful!
               API Gateway: http://localhost:8000
               Kong Admin:  http://localhost:8001
               Build tag:   ${IMG_TAG}
            """
        }
        failure {
            echo "❌ Pipeline failed. Check the console output above for errors."
        }
        always {
            // Clean up dangling Docker images on the Jenkins agent
            sh "docker image prune -f || true"
        }
    }
}
