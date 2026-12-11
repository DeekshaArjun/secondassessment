
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3'
    }

    stages {

        stage('Git Checkout') {
            steps {
                echo 'Fetching code from GitHub'
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                echo 'Compiling Java files'
                bat 'mvn clean compile'
            }
        }

        stage('JUnit Testing') {
            steps {
                echo 'Running JUnit test cases'
                bat 'mvn test'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Maven project'
                bat 'mvn package'
            }
        }

        
stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('SonarQube-Local') {
            bat '''
                mvn org.sonarsource.scanner.maven:sonar-maven-plugin:3.11.0.3922:sonar ^
                -Dsonar.projectKey=second-assessment ^
                -Dsonar.projectName=second-assessment
            '''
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
    }

    post {
        always {
            junit allowEmptyResults: true,
                  testResults: 'target/surefire-reports/*.xml'
        }

        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
