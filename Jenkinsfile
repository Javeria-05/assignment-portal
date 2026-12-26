pipeline {
    agent any

    options {
        disableConcurrentBuilds()
    }

    triggers {
        githubPush()
    }

    environment {
        IMAGE_TAG = "${BUILD_NUMBER}"
        IMAGE = "assignment-portal:${BUILD_NUMBER}"
        DOCKER_TEST = "portal-docker-test-${BUILD_NUMBER}"
        COMPOSE_TEST = "portal-compose-test-${BUILD_NUMBER}"
    }

    stages {
        stage('Docker Info') {
            steps {
                sh 'docker version'
                sh 'docker compose version'
            }
        }

        stage('Build') {
            steps {
                sh 'rm -rf reports && mkdir -p reports'
                sh 'docker build -t $IMAGE .'
            }
        }

        stage('Test with Docker') {
            steps {
                sh 'docker run --name $DOCKER_TEST $IMAGE python -m pytest -v --junitxml=/tmp/docker-tests.xml'
            }
            post {
                always {
                    sh 'docker cp $DOCKER_TEST:/tmp/docker-tests.xml reports/ || true'
                    sh 'docker rm -f $DOCKER_TEST || true'
                }
            }
        }

        stage('Test with Compose') {
            steps {
                sh 'docker compose run -T --name $COMPOSE_TEST tests python -m pytest -v --junitxml=/tmp/compose-tests.xml'
            }
            post {
                always {
                    sh 'docker cp $COMPOSE_TEST:/tmp/compose-tests.xml reports/ || true'
                    sh 'docker rm -f $COMPOSE_TEST || true'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh 'docker compose up -d --no-build portal'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker compose up -d --no-build --wait --wait-timeout 120 portal'
                sh 'curl -fsS --retry 5 --retry-connrefused -o /dev/null -w "HTTP %{http_code}" http://host.docker.internal:5000/'
            }
        }
    }

    post {
        always {
            junit allowEmptyResults: true, testResults: 'reports/*.xml'
        }
    }
}