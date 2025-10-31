pipeline {
    agent any
    
    environment {
        AWS_REGION = 'us-east-1'
        ECR_REPO = '608968273436.dkr.ecr.us-east-1.amazonaws.com/hr-ai'
        CLUSTER_NAME = 'hr-ai-cluster'
        SERVICE_NAME = 'hr-ai-service'
        TASK_FAMILY = 'hr-ai'
    }
    
    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        
        stage('Build and Push Docker Image') {
            steps {
                script {
                    try {
                        // Login to ECR
                        sh """
                            aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REPO}
                        """
                        
                        // Build image
                        sh """
                            docker build -t ${ECR_REPO}:${BUILD_NUMBER} .
                            docker tag ${ECR_REPO}:${BUILD_NUMBER} ${ECR_REPO}:latest
                        """
                        
                        // Push image to ECR
                        sh """
                            docker push ${ECR_REPO}:${BUILD_NUMBER}
                            docker push ${ECR_REPO}:latest
                        """
                    } catch (Exception e) {
                        error "Failed to build/push Docker image: ${e.message}"
                    }
                }
            }
        }
        
        stage('Update Task Definition') {
            steps {
                script {
                    try {
                        // Update image in task definition
                        def taskDef = readJSON file: 'task-definition.json'
                        taskDef.containerDefinitions[0].image = "${ECR_REPO}:${BUILD_NUMBER}"
                        writeJSON file: 'task-definition.json', json: taskDef
                        
                        // Register new task definition
                        sh """
                            aws ecs register-task-definition \
                                --family ${TASK_FAMILY} \
                                --cli-input-json file://task-definition.json \
                                --region ${AWS_REGION}
                        """
                    } catch (Exception e) {
                        error "Failed to update task definition: ${e.message}"
                    }
                }
            }
        }
        
        stage('Deploy to ECS') {
            steps {
                script {
                    try {
                        // Update ECS service with new task definition
                        sh """
                            aws ecs update-service \
                                --cluster ${CLUSTER_NAME} \
                                --service ${SERVICE_NAME} \
                                --task-definition ${TASK_FAMILY} \
                                --region ${AWS_REGION} \
                                --force-new-deployment
                        """
                        
                        // Wait for service to stabilize
                        sh """
                            aws ecs wait services-stable \
                                --cluster ${CLUSTER_NAME} \
                                --services ${SERVICE_NAME} \
                                --region ${AWS_REGION}
                        """
                    } catch (Exception e) {
                        error "Failed to deploy to ECS: ${e.message}"
                    }
                }
            }
        }
    }
    
    post {
        success {
            echo "Deployment completed successfully!"
        }
        failure {
            echo "Deployment failed!"
        }
        always {
            // Clean up Docker images
            sh """
                docker rmi ${ECR_REPO}:${BUILD_NUMBER} || true
                docker rmi ${ECR_REPO}:latest || true
            """
        }
    }
}