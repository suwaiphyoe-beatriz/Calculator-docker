pipeline {
    agent any

    tools {
        maven 'Maven3'
        jdk 'JDK21'
    }

    environment {
        // Add MySQL/MariaDB to PATH if needed
        PATH = "/opt/anaconda3/bin:/usr/local/bin:${env.PATH}"

        DOCKER_IMAGE = 'calculator_fx_db'
        DOCKER_TAG = 'latest'
        DB_NAME = 'calc_data'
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
                dir('MusicCoursePlatform') {
                    withCredentials([string(credentialsId: 'DB_PASSWORD', variable: 'DB_PASSWORD')]) {
                        sh '''
                            /opt/anaconda3/bin/mysql -u root -p$DB_PASSWORD < database/schema.sql
                        '''
                    }
                }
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
                archiveArtifacts artifacts: 'target/*.jar',
                        fingerprint: true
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