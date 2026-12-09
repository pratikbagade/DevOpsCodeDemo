pipeline {
    agent any

    tools {
        maven 'mymaven'
    }

    options {
        timestamps()
        timeout(time: 15, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        DOCKER_IMAGE = 'pratik584/gke-cicd-pipeline'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source checkout completed'
            }
        }

        stage('Build and Test') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
                sh 'mvn -B clean verify'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .'
                sh 'docker images'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-cred',
                        usernameVariable: 'DOCKERHUB_USER',
                        passwordVariable: 'DOCKERHUB_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login \
                            -u "$DOCKERHUB_USER" --password-stdin

                        docker push "$DOCKER_IMAGE:$BUILD_NUMBER"

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to GKE') {
            steps {
                sh '''
                    sed "s|image: .*|image: ${DOCKER_IMAGE}:${BUILD_NUMBER}|" deployment.yml \
                        | kubectl apply -n cicd-demo -f -

                    kubectl rollout status deployment/cicd-deployment \
                        -n cicd-demo --timeout=180s

                    kubectl get pods -n cicd-demo
                    kubectl get services -n cicd-demo
                '''
            }
        }
    }

    post {
        success {
            echo 'Build and Docker image creation successful!'
        }
        failure {
            echo 'Pipeline failed. Check console output.'
        }
        always {
            echo 'Pipeline execution finished.'
        }
    }
}
