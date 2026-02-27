pipeline {
    agent any

    tools {
        nodejs 'NodeJS-18'
    }

    stages {
        stage('Recuperer le code') {
            steps {
                checkout scm
            }
        }

        stage('Installer les dependances') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Build') {
            steps {
                sh 'npm run build'
            }
        }
    }

    post {
        success {
            echo 'Pipeline reussie !'
        }
        failure {
            echo 'Pipeline echouee !'
        }
    }
}
