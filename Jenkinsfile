pipeline {
    agent any

    stages {
        stage('Environment') {
            steps {
                echo 'Checking Jenkins environment...'

                sh '''
                    echo "Current user:"
                    whoami

                    echo "Current directory:"
                    pwd

                    echo "Linux information:"
                    uname -a

                    echo "Files:"
                    ls -la
                '''
            }
        }

        stage('System Information') {
            steps {
                sh '''
                    echo "Java version:"
                    java -version

                    echo "Git version:"
                    git --version

                    echo "Docker version:"
                    docker --version

                    echo "Docker containers:"
                    docker ps
                '''
            }
        }
    }
}
