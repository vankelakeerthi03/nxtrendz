
pipeline {
    agent any

    environment {
        DOCKER_ID = 'keerthi0313'
        BACKEND   = 'keerthi0313/nxttrendz-backend'
        FRONTEND  = 'keerthi0313/nxttrendz-frontend'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/vankelakeerthi03/nxtrendz.git'
            }
        }

        stage('Build Backend') {
            steps {
                sh '/usr/bin/docker build -t $BACKEND:$BUILD_NUMBER ./backend'
            }
        }

        stage('Build Frontend') {
            steps {
                sh '/usr/bin/docker build -t $FRONTEND:$BUILD_NUMBER ./frontend'
            }
        }

        stage('Docker Hub Login') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nxttrendz_credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | /usr/bin/docker login \
                        -u "$DOCKER_USER" --password-stdin
                    '''
                }
            }
        }

        stage('Push Backend') {
            steps {
                sh '/usr/bin/docker push $BACKEND:$BUILD_NUMBER'
            }
        }

        stage('Push Frontend') {
            steps {
                sh '/usr/bin/docker push $FRONTEND:$BUILD_NUMBER'
            }
        }
    }

    post {
        always {
            echo 'Jenkins Pipeline Execution Completed'
        }

        success {
            echo 'Both Docker images pushed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
