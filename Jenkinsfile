pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t robot-demo .'
            }
        }

        stage('Run Robot Tests') {
            steps {
                bat 'docker run robot-demo'
            }
        }
    }
}