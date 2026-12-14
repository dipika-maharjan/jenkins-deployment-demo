
pipeline {
    agent {
        label 'docker-demo'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Downloading project from GitHub...'

                git branch: 'main',
                    url: 'https://github.com/dipika-maharjan/jenkins-deployment-demo.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Preparing website files...'

                sh '''
                    test -f index.html
                    mkdir -p build
                    cp index.html build/
                '''
            }
        }

        stage('Test') {
            steps {
                echo 'Checking website files...'

                sh '''
                    test -s build/index.html
                    echo "Website test passed!"
                '''
            }
        }

        stage('Archive') {
            steps {
                echo 'Saving build artifact...'

                archiveArtifacts artifacts: 'build/**',
                                 fingerprint: true
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website...'

                sh '''
                    mkdir -p /home/dipika/jenkins-demo-deploy
                    cp -r build/. /home/dipika/jenkins-demo-deploy/
                    echo "Deployment completed!"
                '''
            }
        }
    }
}

