pipeline {
    agent any

    tools {
        maven 'M2_HOME'
    }

    environment {
        DOCKER_IMAGE = "gambour1920/studentmang-app"
    }

    stages {
        stage('1 : Recuperation du code') {
            steps {
                git branch: 'back',
                    url: 'https://github.com/Benalimohamed/devops.git'
            }
        }

        stage('2 : Build et Test') {
            steps {
                sh 'mvn clean test-compile compile'
            }
        }

        stage('3 : Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('4 : Build Image Docker') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:latest ."
            }
        }

        stage('5 : Push vers Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push ${DOCKER_IMAGE}:latest"
                }
            }
        }
    }
}
