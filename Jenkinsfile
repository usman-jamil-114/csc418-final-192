pipeline {
    agent any

    environment {
        APP_NAME = 'shopcalc-192'
        APP_PORT = '8192'
        REG_NO   = 'FA23-BSE-192'
        IMAGE    = "shopcalc-192:${BUILD_NUMBER}"
    }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds(abortPrevious: true)
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -B clean compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn -B test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Package') {
            steps {
                sh 'mvn -B -DskipTests package'
                archiveArtifacts artifacts: 'target/shopcalc.jar', fingerprint: true
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE .'
            }
        }

        stage('Approval') {
            options {
                timeout(time: 10, unit: 'MINUTES')
            }
            steps {
                input message: "Deploy build #${BUILD_NUMBER} to port 8192?", ok: 'Deploy'
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f $APP_NAME || true
                    docker run -d --name $APP_NAME --restart unless-stopped \
                      -p $APP_PORT:8080 -e REG_NO=$REG_NO $IMAGE
                '''
            }
        }

        stage('Smoke Test') {
            steps {
                sh '''
                    check() {
                        actual=$(curl -fsS --retry 10 --retry-delay 2 --retry-all-errors "http://localhost:$APP_PORT/score?x=$1")
                        echo "score($1): expected $2, got $actual"
                        [ "$actual" = "$2" ]
                    }
                    check 5 35
                    check 12 70
                '''
            }
        }
    }

    post {
        success {
            echo "SUCCESS: ${IMAGE} is live on port ${APP_PORT} and the smoke test passed"
        }
        failure {
            echo "FAILED: build #${BUILD_NUMBER} did not pass. Open the red stage and read its log"
        }
        aborted {
            echo "ABORTED: build #${BUILD_NUMBER} was rejected or timed out"
        }
        always {
            sh 'docker image prune -af || true'
        }
    }
}
