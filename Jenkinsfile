pipeline {
    agent any
    
    
    // Use tools Name configured in Jenkins
    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
    DOCKER_REPO = 'dradityacr/calculator-jenkins'
}


    stages {
        stage('SCM Synchronization') {
            steps {
                echo '📥 Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo '🔍 Checking Maven project layout rules...'
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo '⚙️ Compiling class layers and verifying test logic stability...'
                bat 'mvn clean package'
            }
            post {
                always {
                    echo '📊 Publishing Unit Test trends to Jenkins Dashboard...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
  

    stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis'
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar'
                }
            }
        }

    stage('Docker Image Build') {
    steps {
        echo 'Building Docker Image...'
        bat 'docker build -t %DOCKER_REPO%:%BUILD_NUMBER% .'
    }
}
 
stage('Docker Image Tag') {
    steps {
        echo 'Tagging Docker Image...'
        bat 'docker tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest'
    }
}
 
stage('Push to Docker Hub') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'dockerhub-credentials',
                usernameVariable: 'DOCKER_USERNAME',
                passwordVariable: 'DOCKER_PASSWORD'
            )
        ]) {
            bat '''
                echo %DOCKER_PASSWORD% | docker login -u %DOCKER_USERNAME% --password-stdin
                docker push %DOCKER_REPO%:%BUILD_NUMBER%
                docker push %DOCKER_REPO%:latest
                docker logout
            '''
        }
    }
}

    }

    post {
        success {
            echo 'Build and SonarQube analysis completed!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }

}
