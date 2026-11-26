pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build') {
            steps {
                // Ensure Maven is installed and available on the Jenkins agent PATH.
                bat 'mvn clean package'
            }
        }
        stage('Archive JAR') {
            steps { archiveArtifacts artifacts: 'target/*.jar', fingerprint: true }
        }
    }
}
