
pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'nourelhouda383/devops-backend'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Nourelhoudabenali/DevOps-AppGestionDesProjets.git'
            }
        }

        stage('Build') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw'
                    sh './mvnw clean package -DskipTests'
                }
            }
        }

        stage('Tests') {
            steps {
                dir('backend') {
                    withCredentials([string(
                        credentialsId: 'mysql-password',
                        variable: 'DB_PASSWORD'
                    )]) {
                        withEnv([
                            'DB_URL=jdbc:mysql://127.0.0.1:3306/devops_db',
                            'DB_USERNAME=devops'
                        ]) {
                            sh './mvnw test'
                        }
                    }
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh '''
                            ./mvnw sonar:sonar \
                            -Dsonar.projectKey=DevOps-AppGestionDesProjets \
                            -Dsonar.projectName=DevOps-AppGestionDesProjets
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build') {
            steps {
                dir('backend') {
                    sh 'docker build -t $DOCKER_IMAGE:1.0 .'
                }
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASSWORD'
                )]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $DOCKER_IMAGE:1.0
                        docker logout
                    '''
                }
            }
        }
    }
}
