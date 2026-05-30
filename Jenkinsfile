@Library('devops-library') _

pipeline {

    agent any

    stages {

        stage('Build') {

            steps {

                buildDocker("sample-app")
            }
        }

        stage('Deploy') {

            steps {

                deployToK8s("default")
            }
        }
    }

    post {

        success {

            notifySlack(
                "Deployment Successful"
            )
        }
    }
}
