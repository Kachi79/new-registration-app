pipeline {
  agent { label 'Jenkins-Agent'}
  tools {
    jdk 'java17'
    maven 'maven3'
  }
  stages {
      stage("Clean UP Workspace"){
             steps {
             cleanWs()  
             }
        }
     stage("Checkout From SCM"){
            steps {
            git branch: 'main', credentialsId: 'Github-Token', url: 'https://github.com/Kachi79/registration-app.git' 
            }
        }
    stage("Build application"){
             steps {
                sh "mvn clean package"
              }  
           }
    stage("Test application"){
             steps {
                sh "mvn test"
              }  
           }
    stage("Sonarqube Analysis"){
             steps {
              withSonarQubeEnv('Sonar-Token') {
                sh "mvn sonar:sonar" 
                 }
              }  
           }
        }
    }


