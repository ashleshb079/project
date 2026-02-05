pipeline {
    agent any

    stages {

        stage('Clone Repo') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/ashleshb079/project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t fproject:latest .'
            }
        }

        stage('Run Docker Container') {
            steps {
                sh '''
                docker rm -f fproject || true
                docker run -d --name fproject-container -p 8082:80 fproject:latest
                '''
            }
        }
    }
}
