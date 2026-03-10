pipeline {
    agent any

    tools {
        maven 'Maven3'   // Make sure Jenkins has Maven configured
        jdk 'JDK21'      // Make sure Jenkins has JDK21 configured
    }

    environment {
        DOCKER_IMAGE = 'suph03/sum-product_fx'
        DOCKER_TAG   = 'latest'
        DB_NAME      = 'calc_data'
        DB_USER      = 'root'
        DB_PASSWORD  = 'swp123'
        DB_HOST = 'localhost'
        DB_PORT      = '3306'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

        stage('Setup Database') {
            steps {
                echo 'Creating database schema...'
                withCredentials([string(credentialsId: 'DB_PASSWORD', variable: 'DB_PASSWORD')]) {
                    sh """
                        mysql -h ${DB_HOST} -P ${DB_PORT} -u ${DB_USER} -p$DB_PASSWORD < init.sql
                    """
                }
            }
        }

        stage('Build & Package') {
            steps {
                echo 'Building project with Maven...'
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Archive Artifact') {
            steps {
                echo 'Archiving JAR artifact...'
                archiveArtifacts artifacts: 'target/sum-product_fx-1.0-SNAPSHOT.jar', fingerprint: true
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh "docker build --platform linux/amd64 -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
            }
        }

        stage('Push Docker Image') {
            steps {
                echo 'Pushing Docker image to Docker Hub...'
                withDockerRegistry([credentialsId: 'docker-hub-credentials', url: '']) {
                    sh "docker push ${DOCKER_IMAGE}:${DOCKER_TAG}"
                }
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline completed successfully!'
        }

        failure {
            echo '❌ Pipeline failed!'
        }
    }
}