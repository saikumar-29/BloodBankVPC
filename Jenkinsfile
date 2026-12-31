pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/saikumar-29/BloodBankVPC.git'
            }
        }

        stage('CQA') {
            steps {
                script {
                    def scannerHome = tool 'mysonar'

                    withSonarQubeEnv('mysonar') {
                        sh "${scannerHome}/bin/sonar-scanner -Dsonar.projectKey=K8s -Dsonar.sources=."
                    }
                }
            }
        }
        stage ("Quality Gates") {
            steps {
                waitForQualityGate abortPipeline: true, credentialsId: 'Sonar'
            }
        }
        stage ("docker build") {
            steps {
                sh 'aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 046843663027.dkr.ecr.us-east-1.amazonaws.com'
                sh 'docker build -t 046843663027.dkr.ecr.us-east-1.amazonaws.com/bank:appimage .'
                sh 'docker build -t 046843663027.dkr.ecr.us-east-1.amazonaws.com/bank:dbimage database'
            }
        }
        stage ("Push") {
            steps {
                sh 'docker push 046843663027.dkr.ecr.us-east-1.amazonaws.com/bank:appimage'
                sh 'docker push 046843663027.dkr.ecr.us-east-1.amazonaws.com/bank:dbimage'
            }
        }
    }
}
