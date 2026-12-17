pipeline {
    agent any
    tools { maven 'M3' }
    stages {
        stage('Build') {
            steps {
                bat 'mvn -B clean package'
            }
        }
    }
    post {
        success {
            slackSend channel: '#jenkins', color: 'good', message: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
        failure {
            slackSend channel: '#jenkins', color: 'danger', message: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}"
        }
    }
}
