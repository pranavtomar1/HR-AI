pipeline {
    agent any
    
    environment {
        AWS_REGION = 'us-east-1'
        ECR_REPO = '608968273436.dkr.ecr.us-east-1.amazonaws.com/hr-ai'
        CLUSTER_NAME = 'hr-ai-cluster'
        SERVICE_NAME = 'hr-ai-service'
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
                    // Login to ECR
                    sh "aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REPO}"
                    
                    // Build image
                    def appImage = docker.build("${ECR_REPO}:${BUILD_NUMBER}")
                    
                    // Push image to ECR
                    appImage.push()
                    appImage.push('latest')
                }
            }
        }
        
        stage('Deploy to ECS') {
            steps {
                script {
                    // Update ECS task definition
                    sh """
                        aws ecs register-task-definition \
                            --family hr-ai-task \
                            --cli-input-json file://task-definition.json \
                            --region ${AWS_REGION}
                    """
                    
                    // Update ECS service
                    sh """
                        aws ecs update-service \
                            --cluster ${CLUSTER_NAME} \
                            --service ${SERVICE_NAME} \
                            --task-definition hr-ai-task \
                            --region ${AWS_REGION} \
                            --force-new-deployment
                    """
                }
            }
        }
    }
    
    post {
        always {
            // Clean up Docker images
            sh "docker rmi ${ECR_REPO}:${BUILD_NUMBER}"
            sh "docker rmi ${ECR_REPO}:latest"
        }
    }
}