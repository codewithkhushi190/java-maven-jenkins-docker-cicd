pipeline {
    agent any

    tools {
        maven 'Maven'
    }

    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t khushi-java-app .'
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker run --rm khushi-java-app'
            }
        }
    }
}
