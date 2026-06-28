pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timestamps()
    }

    stages {

        stage('Environment Check') {
            steps {
                sh '''
                echo "=== User ==="
                whoami

                echo "=== Workspace ==="
                ls -la /workspace

                echo "=== Java ==="
                java -version

                echo "=== Docker ==="
                docker version
                '''
            }
        }

        stage('Maven Build') {
            steps {
                sh '''
                chmod +x mvnw
                ./mvnw clean package -DskipTests
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                docker build -t spring-app:jenkins .
                docker images | grep spring-app
                '''
            }
        }
       stage('Deploy') {
           when {
           branch 'main'
           }

    steps {
        sh '/workspace/scripts/deploy-spring.sh'
    }
}
    }

    post {
        success {
            echo 'Build completed successfully!'
        }

        failure {
            echo 'Build failed!'
        }
    }
}
