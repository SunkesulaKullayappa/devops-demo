pipeline {
    agent any
    environment {
        IMAGE = "<your-dockerhub-username>/devops-demo"
    }
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build Image') {
            steps { sh 'docker build -t $IMAGE:$BUILD_NUMBER -t $IMAGE:latest .' }
        }
        stage('Push Image') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                    sh '''
                      echo $PASS | docker login -u $USER --password-stdin
                      docker push $IMAGE:$BUILD_NUMBER
                      docker push $IMAGE:latest
                    '''
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                  docker rm -f demo || true
                  docker run -d --name demo -p 5000:5000 $IMAGE:latest
                '''
            }
        }
    }
}
