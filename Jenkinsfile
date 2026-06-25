pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/preetishelligeri/docker_demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t web-image-app .'
            }
        }

        stage('Run docker container') {
            steps {
                bat 'docker run -d -p 8090:80 web-image-app'
            }
        }
    }
}