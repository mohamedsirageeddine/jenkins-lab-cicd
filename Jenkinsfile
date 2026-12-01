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
        stage('Test Matrix') {
            parallel {
                stage('Python 3.10') {
                    agent {
                        docker { image 'python:3.10'; reuseNode true }
                    }
                    steps {
                        sh 'python -m venv .venv310'
                        sh '.venv310/bin/pip install -r requirements.txt'
                        sh '.venv310/bin/pytest test_app.py -q -p no:cacheprovider'
                    }
                }
                stage('Python 3.11') {
                    agent {
                        docker { image 'python:3.11'; reuseNode true }
                    }
                    steps {
                        sh 'python -m venv .venv311'
                        sh '.venv311/bin/pip install -r requirements.txt'
                        sh '.venv311/bin/pytest test_app.py -q -p no:cacheprovider'
                    }
                }
                stage('Python 3.12') {
                    agent {
                        docker { image 'python:3.12'; reuseNode true }
                    }
                    steps {
                        sh 'python -m venv .venv312'
                        sh '.venv312/bin/pip install -r requirements.txt'
                        sh '.venv312/bin/pytest test_app.py -q -p no:cacheprovider'
                    }
                }
            }
        }
        stage('Runner-job') {
            agent { label 'ubuntu' }
            steps {
                echo "Cette tâche s'exécute sur le runner self-hosted"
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
