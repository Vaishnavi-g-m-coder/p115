pipeline {
agent any

environment {
DOCKER_IMAGE = 'vaishnavigm04/demobook'
DOCKER_CREDENTIALS = 'DockerHub_credentials'
}

stages {

stage('Checkout') {
steps {
git branch: 'main',
url:'https://github.com/Vaishnavi-g-m-coder/p115.git'
}
}

stage('Build Application') {
steps {
echo 'Building the application...'
bat 'dir'
}
}

stage('Build Docker Image') {
steps {
bat 'docker build -t %DOCKER_IMAGE%:latest .'
}
}

stage('Push Docker Image') {
steps {
withCredentials([
usernamePassword(
credentialsId: 'DockerHub_credentials',
usernameVariable: 'DOCKER_USER',
passwordVariable: 'DOCKER_PASS'
)
]) {
bat 'docker login -u %DOCKER_USER% -p
%DOCKER_PASS%'
bat 'docker push %DOCKER_IMAGE%:latest'
bat 'docker logout'

}
}
}
}

post {
success {
echo 'Pipeline executed successfully!'
}

failure {
echo 'Pipeline execution failed!'
}
}
}
