// Test du workflow
pipeline {
    agent any
    environment {
        PIP_CACHE_DIR = "${WORKSPACE}/.cache/pip"
    }
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
    }
    stages {
        stage('Build') {
            steps {
                echo 'Compilation du code Python...'
                sh 'python3 -m compileall app.py'
                echo "Utilisateur Jenkins = ${env.BUILD_USER_ID ?: 'inconnu'}"
                echo "Branche = ${env.BRANCH_NAME}"
                echo "Commit = ${env.GIT_COMMIT?.take(8)}"
                echo 'Build terminé.'
            }
        }
        stage('Lint') {
            steps {
                echo 'Vérification du style avec flake8...'
                sh 'python3 -m venv .venv'
                sh '.venv/bin/pip install flake8'
                sh '.venv/bin/flake8 app.py test_app.py --max-line-length=100'
            }
        }
        stage('Test') {
            steps {
                sh 'python3 -m venv .venv'
                sh '.venv/bin/pip install -r requirements.txt --cache-dir $PIP_CACHE_DIR'
                sh '.venv/bin/pytest test_app.py -v --junitxml=report.xml --cov=app --cov-report=term'
            }
            post {
                always {
                    junit 'report.xml'
                    archiveArtifacts artifacts: 'report.xml, .coverage', fingerprint: true
                }
            }
        }
        stage('Deploy') {
            when {
                anyOf {
                    branch 'main'
                    changeRequest()
                }
            }
            steps {
                input message: 'Déployer en production ?', ok: 'Déployer'
                echo "Déploiement depuis la branche ${env.BRANCH_NAME}..."
                echo 'Déploiement simulé terminé.'
            }
        }
    }
    post {
        success {
            echo 'Pipeline terminée avec succès !'
        }
        failure {
            echo 'La pipeline a échoué.'
        }
        always {
            cleanWs()
        }
    }
}
