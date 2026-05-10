pipeline {
    agent any

    stages {
        stage('Clone') {
            steps {
               git 'https://github.com/shreyas-poojar/CI-CD-NODE-APP.git'
            }
        }
        stage('install dependencies') {
            steps {
                bat "npm install"
            }
        }
        stage('Run application') {
            steps {
                bat 'node app.js'
            }
        }
        stage('Run tests') {
            steps {
                bat 'npm test'
            }
        }
        stage('build docker image') {
             steps {
                bat 'docker build -t ci-cd-node-app .'
            }
        }
        stage('run docker container') {
             steps {
                bat 'docker run -d -p 3000:3000 ci-cd-node-app'
            }
        }
    }
}