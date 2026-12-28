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

        stage('3 : SonarQube') {
            steps {
                withSonarQubeEnv('mvn org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar') {
                    sh 'mvn sonar:sonar'
                }
            }
        }

        stage('4 : Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('5 : Package') {
            steps {
                sh 'mvn package -DskipTests'
            }
        }

        stage('6 : Build Image Docker') {
            steps {
                sh "docker build -t ${DOCKER_IMAGE}:latest ."
            }
        }

        stage('7 : Push vers Docker Hub') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    sh "docker push ${DOCKER_IMAGE}:latest"
                }
            }
        }

        stage('8 : Deploiement') {
            steps {
                sh '''
                    docker network create student-net 2>/dev/null || true
                    if ! docker ps -a --format '{{.Names}}' | grep -q '^mysql-student$'; then
                        docker run -d --name mysql-student --network student-net -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db -p 3306:3306 mysql:8.0
                    else
                        docker start mysql-student || true
                    fi
                    until docker exec mysql-student mysqladmin ping -h localhost -uroot -proot --silent; do
                        sleep 3
                    done
                    docker rm -f studentmang-container 2>/dev/null || true
                    docker run -d --name studentmang-container --network student-net --restart unless-stopped -p 8085:8080 -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql-student:3306/test_db -e SPRING_DATASOURCE_USERNAME=root -e SPRING_DATASOURCE_PASSWORD=root ${DOCKER_IMAGE}:latest
                '''
            }
        }
    }
}
