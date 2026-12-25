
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
        stage('Check Dependencies') {
            steps {
                sh '''
                    echo "Checking dependency files..."
                    find . -maxdepth 3 -type f \\( \
                        -name "requirements.txt" -o \
                        -name "pyproject.toml" -o \
                        -name "Pipfile" -o \
                        -name "Dockerfile" \
                    \\) -print

                    echo "Python version:"
                    python3 --version
                '''
            }
        }
        stage('Check Django Configuration') {
            steps {
                sh '''
                    echo "Checking Django imports..."

                    grep -R "^import\\|^from" \
                        student_site_vuln vulnapp \
                        --include="*.py"

                    echo "Checking Django settings..."

                    grep -n "INSTALLED_APPS\\|DATABASES\\|DEBUG\\|SECRET_KEY" \
                        student_site_vuln/settings.py
    
                    echo "Checking manage.py..."

                    cat manage.py
                '''
            }
        }
        stage('Inspect Django Settings') {
            steps {
                sh '''
                    echo "===== Django settings ====="

                    sed -E "s/^SECRET_KEY.*/SECRET_KEY = '<hidden>'/" \
                        student_site_vuln/settings.py

                    echo "===== README ====="
                    cat README.md

                    echo "===== Django tests ====="
                    cat vulnapp/tests.py
                '''
            }
        }
        stage('Install Dependencies') {
            steps {
                sh '''
                    echo "Python version:"
                    python3 --version

                    echo "Creating virtual environment..."
                    python3 -m venv .venv

                    echo "Installing dependencies..."
                    .venv/bin/python -m pip install -r requirements.txt

                    echo "Installed packages:"
                    .venv/bin/python -m pip list
                '''
            }
        }
        
        stage('Django System Check') {
            steps {
                sh '''
                    .venv/bin/python manage.py check
                '''
            }
        }

        stage('Django Tests') {
            steps {
                sh '''
                    .venv/bin/python manage.py test
                '''
            }
        }
        
        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t vuln-django:latest .
            '''
            }
        }
        
        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        set +x
        
                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin
        
                        docker tag vuln-django:latest \
                            lionkk020204/vuln-django:latest
        
                        docker tag vuln-django:latest \
                            lionkk020204/vuln-django:build-${BUILD_NUMBER}
        
                        docker push lionkk020204/vuln-django:latest
        
                        docker push lionkk020204/vuln-django:build-${BUILD_NUMBER}
        
                        docker logout
                    '''
                }
            }
        }

        
        stage('Docker Deploy') {
            steps {
                sh '''
                    IMAGE="lionkk020204/vuln-django:build-${BUILD_NUMBER}"
        
                    echo "Pulling image from Docker Hub..."
                    docker pull "$IMAGE"
        
                    echo "Removing old container..."
                    docker rm -f vuln-django-app || true
        
                    echo "Starting new container with persistent volume..."
                    docker run -d \
                        --name vuln-django-app \
                        --restart unless-stopped \
                        -p 127.0.0.1:8000:8000 \
                        -v vuln-django-data:/app/data \
                        -e DJANGO_DB_PATH=/app/data/db.sqlite3 \
                        "$IMAGE"
        
                    echo "Running migrations..."
                    docker exec vuln-django-app python manage.py migrate
        
                    echo "Checking database..."
                    docker exec vuln-django-app ls -lh /app/data/db.sqlite3
        
                    echo "Checking container..."
                    docker ps
                '''
            }
        }

    }
}
