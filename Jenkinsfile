
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                bat 'where python'
                bat 'python --version'
                bat 'python -m unittest discover -s tests -v'
            }
        }

        stage('Package') {
            steps {
                bat 'python scripts/pack.py'
            }
        }

        stage('Deploy local') {
            steps {
                bat 'python scripts/deploy_local.py'
            }
        }

        stage('Smoke') {
            steps {
                bat '''
                    python -c "import json; print(json.load(open('local-output.json'))['url_container'])" > url.txt
                    set /p URL=<url.txt
                    python scripts/smoke_retos.py "%URL%"
                '''
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: 'dist/function.zip', fingerprint: true
        }
    }
}
