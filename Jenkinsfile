
pipeline {
    agent any

    stages {

        stage('Docker Hub Login') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    bat '''
                        @echo off
                        powershell -NoProfile -NonInteractive -Command "$env:DOCKERHUB_TOKEN | docker login --username $env:DOCKERHUB_USERNAME --password-stdin"
                    '''
                }
            }
        }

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
