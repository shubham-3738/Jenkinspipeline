pipeline {
    agent any

    stages {
        stage('Start') {
            steps {
                echo 'Starting Jenkins Pipeline!'
            }
        }

        stage('Git') {
            steps {
                git 'https://github.com/shubham-3738/Jenkinspipeline.git'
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
}
