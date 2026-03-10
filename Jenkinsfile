pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'JDK21'
    }

    environment {
        PATH = "/opt/anaconda3/bin:/usr/local/bin:${env.PATH}"
        DOCKER_IMAGE = 'calculator_fx_db'
        DOCKER_TAG = 'latest'
        DB_NAME = 'calc_data'
        DB_USER = 'root'
        DB_PASSWORD = 'Test12'
        DOCKER_COMPOSE_PROJECT = 'calculator'  // matches your docker-compose project name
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
                echo 'Starting MariaDB in Docker...'
                sh '''
                # Start the db service
                docker-compose up -d db

                # Wait until DB is ready
                echo "Waiting for MariaDB to be ready..."
                until docker exec $(docker-compose ps -q db) mysqladmin ping -u $DB_USER -p$DB_PASSWORD --silent; do
                    sleep 2
                done

                # Initialize DB schema
                docker exec -i $(docker-compose ps -q db) \
                    mysql -u $DB_USER -p$DB_PASSWORD < init.sql
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Building project...'
                sh 'mvn clean compile'
            }
        }

        stage('Code Coverage Report') {
            steps {
                echo 'Generating JaCoCo report...'
                sh 'mvn jacoco:report'
            }
            post {
                always {
                    jacoco(
                            execPattern: 'target/jacoco.exec',
                            classPattern: 'target/classes',
                            sourcePattern: 'src/main/java'
                    )
                }
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging application...'
                sh 'mvn package -DskipTests'
            }
        }

        stage('Archive Artifact') {
            steps {
                echo 'Archiving JAR file...'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh "docker build --platform linux/amd64 -t ${DOCKER_IMAGE}:${DOCKER_TAG} ."
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}