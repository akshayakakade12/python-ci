pipeline {
    agent any

    stages {
        stage('Install Python & Dependencies') {
            steps {
                sh 'python --version'
                sh 'pip install -r requirements.txt'
            }
        }

        stage('Run Python Tests') {
            steps {
                sh 'pytest'
            }
        }
    }

    post {
        success {
            echo 'Python tests passed 🐍'
        }
        failure {
            echo 'Python tests failed 💀'
        }
    }
}
