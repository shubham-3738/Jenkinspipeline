
pipeline {
    agent any

    stages {
        stage('Start') {
            steps {
                echo 'Starting Jenkins Pipeline!'
            }
        }

        stage('Git Checkout') {
            steps {
                echo 'Repository already checked out by Jenkins!'
                sh 'git branch --show-current'
                sh 'git log -1 --oneline'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the project...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deployment stage completed!'
            }
        }
    }

    post {
        success {
            echo 'PIPELINE EXECUTED SUCCESSFULLY!'
        }
        failure {
            echo 'PIPELINE FAILED!'
        }
    }
}
