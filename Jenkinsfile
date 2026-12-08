
pipeline {
    agent any

    triggers {
        githubPush()
    }

    stages {
        stage('Test Backend') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'mysql-app',
                    usernameVariable: 'DB_USER',
                    passwordVariable: 'DB_PASSWORD'
                )]) {
                    dir('backend') {
                        sh '''
                            export SPRING_DATASOURCE_USERNAME="$DB_USER"
                            export SPRING_DATASOURCE_PASSWORD="$DB_PASSWORD"
                            mvn -B test
                        '''
                    }
                }
            }
        }

        stage('Package Backend') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'mysql-app',
                    usernameVariable: 'DB_USER',
                    passwordVariable: 'DB_PASSWORD'
                )]) {
                    dir('backend') {
                        sh '''
                            export SPRING_DATASOURCE_USERNAME="$DB_USER"
                            export SPRING_DATASOURCE_PASSWORD="$DB_PASSWORD"
                            mvn -B package -DskipTests
                        '''
                    }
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

