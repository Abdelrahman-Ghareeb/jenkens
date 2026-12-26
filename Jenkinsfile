pipeline {
    agent any
    tools { maven 'mvnn' }
     environment {
             JAVA_HOME = '/usr/lib/jvm/java-17-openjdk-amd64'
             PATH = "${JAVA_HOME}/bin:${env.PATH}"
         }

         stages {
             stage('Check Java') {
                 steps { sh 'mvn -version' }
             }
             stage('Build') {
                 steps { sh 'mvn -B clean compile' }
             }
             stage('Test') {
                 steps { sh 'mvn -B test' }
             }
             stage('Package') {
                 steps { sh 'mvn -B package -DskipTests' }
             }
             stage('Run') {
                 steps { sh 'java -jar target/jenkins-demo-1.0.jar' }
             }
         }

         post {
             always {
                 junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
             }
             success {
                 archiveArtifacts 'target/*.jar'
             }
         }
     }