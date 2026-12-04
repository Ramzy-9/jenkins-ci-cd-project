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
                sh 'docker build -t web-dev-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop web-dev-app || true
                docker rm web-dev-app || true

                docker run -d \
                    --name web-dev-app \
                    -p 8081:80 \
                    web-dev-app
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
}pipeline {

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
                docker stop web-dev-app || true
                docker rm web-dev-app || true

                docker run -d \
                    --name web-dev-app \
                    -p 8081:80 \
                    web-dev-app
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
