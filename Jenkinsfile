pipeline {
    agent { label 'docker' }

    options {
        ansiColor('xterm')
        timestamps()
    }

    environment {
        IMAGE_NAME = "domain-monitoring-backend"
        REGISTRY   = "thexDman"
        DOCKERHUB  = credentials('dockerhub-creds')
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Determine Version') {
            steps {
                script {
                    env.GIT_TAG = sh(
                        script: "git describe --tags --exact-match || true",
                        returnStdout: true
                    ).trim()

                    if (env.GIT_TAG) {
                        echo "Release build detected: ${env.GIT_TAG}"
                    } else {
                        echo "No git tag – CI build only"
                    }
                }
            }
        }

        stage('Build Image') {
            steps {
                sh """
                  docker build -t ${IMAGE_NAME}:ci .
                """
            }
        }

        stage('Run Backend Tests') {
            steps {
                sh """
                  docker run --rm ${IMAGE_NAME}:ci pytest
                """
            }
        }

        stage('Push Image') {
            when {
                expression { env.GIT_TAG?.startsWith("v") }
            }
            steps {
                sh """
                  echo ${DOCKERHUB_PSW} | docker login -u ${DOCKERHUB_USR} --password-stdin

                  docker tag ${IMAGE_NAME}:ci ${REGISTRY}/${IMAGE_NAME}:${GIT_TAG}
                  docker tag ${IMAGE_NAME}:ci ${REGISTRY}/${IMAGE_NAME}:latest

                  docker push ${REGISTRY}/${IMAGE_NAME}:${GIT_TAG}
                  docker push ${REGISTRY}/${IMAGE_NAME}:latest

                  docker logout
                """
            }
        }
    }

    post {
        always {
            sh "docker system prune -f || true"
        }
    }
}
