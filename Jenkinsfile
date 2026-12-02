pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Student Portal'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Student Portal'
            }
        }
    }
}
