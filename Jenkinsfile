pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Maven Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t aws-k8s-demo:latest .'
            }
        }

        stage('Build Success') {
            steps {
                echo 'Maven and Docker Build Completed Successfully!'
            }
        }
    }
}
