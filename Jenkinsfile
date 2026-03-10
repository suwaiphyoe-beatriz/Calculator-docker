pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    environment {
        DOCKER = '/usr/local/bin/docker'
    }

    stages {

        stage('Checkout') {
            steps {
                echo '📥 Checking out source code...'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo '🔨 Building with Maven...'
                sh 'mvn clean compile -q'
            }
        }

        stage('Test') {
            steps {
                echo '🧪 Running unit tests...'
                sh 'mvn test'
            }
        }

        stage('Package') {
            steps {
                echo '📦 Packaging JAR...'
                sh 'mvn package -DskipTests -q'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo '🐳 Building Docker image...'
                sh '/usr/local/bin/docker build -t suph03/sum-product-fx:latest .'
            }
        }

        stage('Start Database') {
            steps {
                echo '🗄️ Starting MariaDB container...'
                sh '/usr/local/bin/docker compose up -d db'
                echo 'Waiting for database to be ready...'
                sh 'sleep 20'
            }
        }

        stage('Verify Database') {
            steps {
                echo '✅ Verifying database and table...'
                sh """
                    /usr/local/bin/docker exec calculator-db \
                        mariadb -u root -pswp123 calc_data \
                        -e "SHOW TABLES; SELECT * FROM calc_results;"
                """
            }
        }
    }

    post {
        success {
            echo '✅ Pipeline completed successfully!'
        }
        failure {
            echo '❌ Pipeline failed — check the logs above.'
        }
    }
}