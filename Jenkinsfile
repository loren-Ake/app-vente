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

        stage('Deploiement') {
            steps {
                sh 'cp -r dist/app-vente/* /deploy/'
            }
        }
    }

    post {
        success {
            echo 'Pipeline reussie et application deployee !'
        }
        failure {
            echo 'Pipeline echouee !'
        }
    }
}
