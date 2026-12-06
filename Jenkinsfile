pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/LuisTRS/ci-jenkins-docker.git'
            }
        }

        stage('Build (Container Isolado)') {
            steps {
                bat 'docker compose -f docker-compose.build.yml up --abort-on-container-exit --exit-code-from app-build'
            }
            post {
                always {
                    bat 'docker compose -f docker-compose.build.yml down'
                }
            }
        }

        stage('Testes (Container Isolado)') {
            steps {
                bat 'docker compose -f docker-compose.test.yml up --abort-on-container-exit --exit-code-from app-test'
            }
            post {
                always {
                    bat 'docker compose -f docker-compose.test.yml down'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
    }
}