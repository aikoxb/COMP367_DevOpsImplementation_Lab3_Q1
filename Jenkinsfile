pipeline {
    agent any

    tools {
        maven 'Maven-3.9.12'
    }

    environment {
        DOCKER_IMAGE_NAME = 'aikoxb/comp367-webapp:lab3'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Build Maven Project') {
            steps {
                echo 'Cleaning and packaging Maven project...'
                dir('comp367-webapp') {
                    bat 'mvn clean package'
                }
            }
        }

        stage('Docker Login') {
            steps {
                echo 'Logging in to Docker Hub...'
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat 'echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin'
                }
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image...'
                dir('comp367-webapp') {
                    bat 'docker build -t %DOCKER_IMAGE_NAME% .'
                }
            }
        }

        stage('Docker Push') {
            steps {
                echo 'Pushing Docker image...'
                bat 'docker push %DOCKER_IMAGE_NAME%'
            }
        }
    }
}