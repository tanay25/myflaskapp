pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/tanay25/myflaskapp.git'
            }
        }
        stage('Build') {
            steps {
                echo 'Building...'
                sh 'docker build -t my-flask-app .'
            }
        }
       
        stage('Run Container') {
            steps {
                sh 'docker run -d -p 5000:5000 --name my-flask-app'
            }
        }
    }
}