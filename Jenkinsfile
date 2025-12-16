// Jenkinsfile
pipeline {
    agent any

    environment {
        // Docker Hub credentials stored in Jenkins Credentials (username/password)
        DOCKER_HUB_CREDENTIALS = credentials('docker-hub-creds')
        DOCKER_IMAGE_NAME = "zubair1khan/simple-webapp"
        KUBE_CONFIG = credentials('kubeconfig') // Jenkins credential with K8s config file
        NAMESPACE = "default"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/<your-github-repo>.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_IMAGE_NAME}:${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    docker.withRegistry('https://index.docker.io/v1/', 'docker-hub-creds') {
                        docker.image("${DOCKER_IMAGE_NAME}:${env.BUILD_NUMBER}").push()
                        docker.image("${DOCKER_IMAGE_NAME}:${env.BUILD_NUMBER}").push('latest')
                    }
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                script {
                    // Save kubeconfig to workspace
                    writeFile file: 'kubeconfig.yaml', text: "${KUBE_CONFIG}"
                    sh 'export KUBECONFIG=$WORKSPACE/kubeconfig.yaml'

                    // Apply PVC, Deployment, Service
                    sh 'kubectl apply -f pvc.yaml'
                    sh 'kubectl apply -f deployment.yaml'
                    sh 'kubectl apply -f service.yaml'

                    // Update image in deployment (rolling update)
                    sh "kubectl set image deployment/simple-webapp-deployment simple-webapp=${DOCKER_IMAGE_NAME}:${env.BUILD_NUMBER} -n ${NAMESPACE}"
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                script {
                    sh 'kubectl get pods -n ${NAMESPACE}'
                    sh 'kubectl get svc -n ${NAMESPACE}'
                }
            }
        }

        stage('Prometheus/Grafana Integration') {
            steps {
                echo 'Assuming Prometheus/Grafana already deployed, metrics should auto-collect if Flask app exposes /metrics'
            }
        }
    }

    post {
        success {
            echo 'Deployment pipeline completed successfully!'
        }
        failure {
            echo 'Deployment failed. Check logs!'
        }
    }
}
