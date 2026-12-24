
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

                    echo "Project files:"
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

        stage('Project Structure') {
            steps {
                sh '''
                    echo "Project files:"
                    find . -maxdepth 2 -type f | sort
                '''
            }
        }
    }
}
