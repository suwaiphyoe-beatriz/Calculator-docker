pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    environment {
        PATH = "/usr/local/bin:/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin:${env.PATH}"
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
                sh '''
                    export PATH=/usr/local/bin:/opt/homebrew/bin:$PATH
                    docker build -t suph03/sum-product-fx:latest .
                '''
            }
        }

        stage('Start Database') {
            steps {
                echo '🗄️ Starting MariaDB container...'
                sh '''
                    export PATH=/usr/local/bin:/opt/homebrew/bin:$PATH
                    # Remove old container if exists, then start fresh
                    docker rm -f calculator-db || true
                    docker compose up -d db
                    sleep 20
                '''
            }
        }

        stage('Verify Database') {
            steps {
                echo '✅ Verifying database and table...'
                sh '''
                    export PATH=/usr/local/bin:/opt/homebrew/bin:$PATH
                    docker exec calculator-db \
                        mariadb -u root -pswp123 calc_data \
                        -e "SHOW TABLES; SELECT * FROM calc_results;"
                '''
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