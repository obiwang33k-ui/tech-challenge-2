pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Project Files') {
            steps {
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Validate Kubernetes Files') {
            steps {
                sh 'test -f eks-cluster.yaml'
                sh 'test -f wordpress-values.yaml'
                echo 'Kubernetes configuration files verified.'
            }
        }
    }

    post {
        success {
            echo 'Tech Challenge 2 pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline failed.'
        }
    }
}
