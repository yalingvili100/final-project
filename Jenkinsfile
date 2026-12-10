pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/yalingvili100/final-project.git'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t yalingvili/flask-hello-world:v1 .'
            }
        }

        stage('Trivy Scan') {
            steps {
              sh 'docker pull aquasec/trivy:latest'
              sh 'docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image yalingvili/flask-hello-world:v1'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push yalingvili/flask-hello-world:v1'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'kubectl apply -f k8s/'
            }
        }
    }
}
