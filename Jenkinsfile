pipeline {
    agent any

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT = '104360117424'
        ECR_REPO = 'takecare-app'
        IMAGE = '104360117424.dkr.ecr.ap-south-1.amazonaws.com/takecare-app'
        SKIP_PIPELINE = 'false'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Trigger') {
            steps {
                script {
                    def author = sh(
                        script: "git log -1 --format='%an'",
                        returnStdout: true
                    ).trim()

                    if (author == 'Jenkins') {
                        env.SKIP_PIPELINE = 'true'
                        echo 'Skipping Jenkins-generated manifest commit.'
                    }
                }
            }
        }

        stage('SAST - Bandit') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                sh '''
                docker run --rm \
                  -v "$WORKSPACE:/src" -w /src python:3.9-slim \
                  sh -c "pip install -q bandit && bandit -r . -x ./venv,./.git -f json -o bandit-report.json || true"
                '''
            }
        }

        stage('Dependency Scan - pip-audit') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                sh '''
                docker run --rm \
                  -v "$WORKSPACE:/src" -w /src python:3.9-slim \
                  sh -c "apt-get update -qq && apt-get install -y -qq pkg-config default-libmysqlclient-dev gcc > /dev/null && pip install -q pip-audit && pip-audit -r requirements.txt -f json -o dependency-report.json || true"
                '''
            }
        }

        stage('SonarQube Analysis') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                withCredentials([
                    string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')
                ]) {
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
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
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
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                sh 'docker build -t takecare-app:latest .'
            }
        }

        stage('Push to AWS ECR') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                withCredentials([
                    string(credentialsId: 'aws-access-key-id', variable: 'AWS_ACCESS_KEY_ID'),
                    string(credentialsId: 'aws-secret-access-key', variable: 'AWS_SECRET_ACCESS_KEY')
                ]) {
                    sh '''
                    export AWS_DEFAULT_REGION=$AWS_REGION

                    aws ecr get-login-password --region $AWS_REGION |
                      docker login --username AWS --password-stdin $AWS_ACCOUNT.dkr.ecr.$AWS_REGION.amazonaws.com

                    docker tag takecare-app:latest $IMAGE:$BUILD_NUMBER
                    docker tag takecare-app:latest $IMAGE:latest

                    docker push $IMAGE:$BUILD_NUMBER
                    docker push $IMAGE:latest
                    '''
                }
            }
        }

        stage('Update Kubernetes Manifest') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                sh '''
                sed -i "s|image: .*takecare-app:.*|image: $IMAGE:$BUILD_NUMBER|" k8s/deployment.yaml

                echo "Updated Kubernetes image:"
                grep 'image:' k8s/deployment.yaml
                '''
            }
        }

        stage('Push Manifest to GitHub') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                withCredentials([
                    string(credentialsId: 'github-token', variable: 'GITHUB_TOKEN')
                ]) {
                    sh '''
                    git config user.name "Jenkins"
                    git config user.email "jenkins@localhost"

                    git add k8s/deployment.yaml

                    if git diff --cached --quiet; then
                        echo "No manifest changes to commit."
                    else
                        git commit -m "Update TakeCare image to build $BUILD_NUMBER"

                        AUTH=$(printf 'x-access-token:%s' "$GITHUB_TOKEN" | base64 -w0)

                        git -c http.extraheader="AUTHORIZATION: basic $AUTH" \
                            push origin HEAD:main
                    fi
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
            echo 'TakeCare CI/CD pipeline completed successfully.'
        }

        failure {
            echo 'TakeCare pipeline failed. Check the stage logs.'
        }
    }
}
