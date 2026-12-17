
pipeline {
    agent any

    environment {
        DOCKER_HOST = 'tcp://host.docker.internal:2375'
        KUBECONFIG = '/var/jenkins_home/.kube/config'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java application'
                sh 'mvn clean compile'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging Spring Boot application'
                sh 'mvn package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh '''
                    docker build \
                    -t java-app:${BUILD_NUMBER} \
                    -t java-app:latest .
                '''
            }
        }

        stage('Transfer Image to Minikube') {
            steps {
                echo 'Exporting and importing Docker image'

                sh '''
                    IMAGE="java-app:${BUILD_NUMBER}"
                    ARCHIVE="${WORKSPACE}/java-app-${BUILD_NUMBER}.tar"

                    docker save "$IMAGE" -o "$ARCHIVE"

                    docker cp "$ARCHIVE" \
                    minikube:/tmp/java-app-${BUILD_NUMBER}.tar

                    docker exec minikube \
                    ctr -n k8s.io images import \
                    /tmp/java-app-${BUILD_NUMBER}.tar

                    docker exec minikube \
                    rm -f /tmp/java-app-${BUILD_NUMBER}.tar

                    rm -f "$ARCHIVE"
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                echo 'Deploying application to Kubernetes'

                sh '''
                    kubectl set image deployment/java-app \
                    java-app=java-app:${BUILD_NUMBER}

                    kubectl apply -f k8s/service.yaml
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Verifying Kubernetes deployment'

                sh '''
                    kubectl rollout status deployment/java-app \
                    --timeout=180s

                    kubectl get deployments
                    kubectl get pods
                    kubectl get services
                '''
            }
        }
    }
}
