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
  }
}

