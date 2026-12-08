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

        stage('Build Success') {
            steps {
                echo 'Maven Build Completed Successfully!'
            }
        }
    }
}
