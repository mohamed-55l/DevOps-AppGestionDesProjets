pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test Backend') {
            steps {
                dir('backend') {
                    sh 'mvn -B test'
                }
            }
        }

        stage('Package Backend') {
            steps {
                dir('backend') {
                    sh 'mvn -B package -DskipTests'
                }
            }
        }
    }

    post {
        always {
            junit 'backend/target/surefire-reports/*.xml'
        }

        success {
            archiveArtifacts artifacts: 'backend/target/*.jar',
                             fingerprint: true
        }
    }
}
