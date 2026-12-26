pipeline {
    agent any
    tools { maven 'Maven3' }

    stages {
        stage('Build')   { steps { script { mvn('clean compile') } } }
        stage('Test')    { steps { script { mvn('test') } } }
        stage('Package') { steps { script { mvn('package -DskipTests') } } }
        stage('Run') {
            steps {
                script {
                    def cmd = 'java -jar target/jenkins-demo-1.0.jar'
                    if (isUnix()) { sh cmd } else { bat cmd }
                }
            }
        }
    }

    post {
        always  { junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml' }
        success { archiveArtifacts 'target/*.jar' }
    }
}

// works on Windows and Linux/macOS
def mvn(String goals) {
    if (isUnix()) { sh "mvn -B ${goals}" } else { bat "mvn -B ${goals}" }
}
