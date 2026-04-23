pipeline {
    agent any
    stages {
        stage('Clone') {
            steps {
                echo 'Cloning repository...'
            }
        }
        stage('Install') {
            steps {
                sh 'npm install'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
        stage('Build') {
            steps {
                echo 'Building app...'
            }
        }
        stage('Upload to S3') {
            steps {
                sh '''
                    zip -r app-artifact.zip . -x "*.git*"
                    aws s3 cp app-artifact.zip s3://jenkins-artifacts-iyanu/builds/app-artifact-${BUILD_NUMBER}.zip
                '''
            }
        }
    }
}