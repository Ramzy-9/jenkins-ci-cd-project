pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests...'
                sh 'test -f index.html'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-web-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop devops-web-app || true
                docker rm devops-web-app || true

                docker run -d \
                    --name devops-web-app \
                    -p 8081:80 \
                   devops-web-app
                '''
            }
        }

    }

    post {

        success {
            echo 'Deployment successful!'
        }

        failure {
            echo 'Deployment failed!'
        }

    }
}
