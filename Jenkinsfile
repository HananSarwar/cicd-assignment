
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Package') {
            steps {
                echo 'Building Docker image'
                powershell 'wsl docker build -t cicd-assignment .'
            }
        }

      stage('Start Staging') {
    steps {
        echo 'Removing old containers'
        powershell '''
            wsl docker rm -f cicd-web selenium-browser 2>$null
            wsl docker compose up -d web selenium
        '''
    }
}

        stage('Test') {
            steps {
                echo 'Running Selenium test cases'
                powershell 'wsl docker compose run --rm test-agent'
            }
        }

        stage('Publish Results') {
            steps {
                junit 'tests/target/surefire-reports/*.xml'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website'
                powershell '''
                    wsl docker rm -f cicd-production 2>$null
                    wsl docker run -d -p 8083:80 --name cicd-production cicd-assignment
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution finished'
        }
    }
}
