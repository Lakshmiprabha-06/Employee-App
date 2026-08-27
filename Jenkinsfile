pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Lakshmiprabha-06/Employee-App.git'
            }
        }

        stage('Build with Maven') {
            steps {
                bat 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t employee-app .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker rm -f employee-container-new || exit 0'
                bat 'docker run --name employee-container-new employee-app'
            }
        }
    }
}