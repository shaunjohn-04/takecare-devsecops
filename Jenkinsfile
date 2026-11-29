pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT = '104360117424'
        ECR_REPO = 'takecare-app'
        IMAGE = '104360117424.dkr.ecr.ap-south-1.amazonaws.com/takecare-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('SAST - Bandit') {
            steps {
                sh '''
                docker run --rm \
                  -v "$WORKSPACE:/src" -w /src python:3.9-slim \
                  sh -c "pip install -q bandit && bandit -r . -x ./venv,./.git -f json -o bandit-report.json || true"
                '''
            }
        }

       stage('Dependency Scan - pip-audit') {
    steps {
        sh '''
        docker run --rm \
          -v "$WORKSPACE:/src" -w /src python:3.9-slim \
          sh -c "apt-get update -qq && apt-get install -y -qq pkg-config default-libmysqlclient-dev gcc > /dev/null && pip install -q pip-audit && pip-audit -r requirements.txt -f json -o dependency-report.json || true"
        '''
    }
}

        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                    docker run --rm --network host \
                      -e SONAR_HOST_URL=http://127.0.0.1:9000 \
                      -e SONAR_TOKEN="$SONAR_TOKEN" \
                      -v "$WORKSPACE:/usr/src" \
                      sonarsource/sonar-scanner-cli \
                      -Dsonar.projectKey=TakeCare \
                      -Dsonar.projectName=TakeCare \
                      -Dsonar.sources=. \
                      -Dsonar.exclusions=venv/**,**/__pycache__/**,**/migrations/**,**/*report*
                    '''
                }
            }
        }

        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                docker run --rm --network host \
                  -v "$WORKSPACE:/zap/wrk/:rw" \
                  ghcr.io/zaproxy/zaproxy:stable \
                  zap-baseline.py -t http://127.0.0.1:8000 \
                  -r takecare-zap-report.html \
                  -J takecare-zap-report.json -I
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t takecare-app:latest .'
            }
        }

        stage('Push to AWS ECR') {
            steps {
                withCredentials([
                    string(credentialsId: 'aws-access-key-id', variable: 'AWS_ACCESS_KEY_ID'),
                    string(credentialsId: 'aws-secret-access-key', variable: 'AWS_SECRET_ACCESS_KEY')
                ]) {
                    sh '''
                    export AWS_DEFAULT_REGION=$AWS_REGION
                    aws ecr get-login-password --region $AWS_REGION |
                      docker login --username AWS --password-stdin $AWS_ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com
                    docker tag takecare-app:latest $IMAGE:latest
                    docker push $IMAGE:latest
                    '''
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*report*', allowEmptyArchive: true
            sh 'docker image prune -f || true'
        }
        success {
            echo 'TakeCare pipeline completed successfully.'
        }
        failure {
            echo 'TakeCare pipeline failed. Check the stage logs.'
        }
    }
}
