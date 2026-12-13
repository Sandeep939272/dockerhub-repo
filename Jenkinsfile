pipeline {
    agent any

    stages {
        stage('Pull Docker Image') {
            steps {
                bat 'docker pull hello-world'
            }
        }

        stage('Verify Image') {
            steps {
                bat 'docker image inspect hello-world'
            }
        }
    }
}