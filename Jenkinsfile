pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    sh 'docker build -t devops-demo-app .'
                }
            }
        }

        stage('Run Container') {
            steps {
                script {
                    sh 'docker stop devops-container || true'
                    sh 'docker rm devops-container || true'
                    sh 'docker run -d -p 3000:3000 --name devops-container devops-demo-app'
                }
            }
        }
    }
}
