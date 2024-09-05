pipeline {
  agent { label 'Jenkins-Agent'}
  tools {
    jdk 'java17'
    maven 'maven3'
  }
  environment {
    APP_NAME             = "register-app-pipeline"
    RELEASE              = "2.0.0"
    DOCKER_USER          = "kachi79"
    DOCKER_PASS          = 'dockerhub'
    IMAGE_NAME           = "${DOCKER_USER}" + "/" + "${APP_NAME}"
    IMAGE_TAG            = "${RELEASE}-${BUILD_NUMBER}"
    JENKINS_API_TOKEN 	 = credentials("JENKINS_API_TOKEN") 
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
              withSonarQubeEnv('sonar-server') {
                sh "mvn sonar:sonar" 
                 }
              }  
           }
    stage("Quality Gate"){
             steps {
                script {
                   waitForQualityGate abortPipeline: false, credentialsId: 'Sonar-Token'
                 }
              }  
           }
    stage("Build & Push Docker Image"){
             steps {
                script {
                    docker.withRegistry('',DOCKER_PASS) {
                        docker_image = docker.build "${IMAGE_NAME}"
                    }

                    docker.withRegistry('',DOCKER_PASS) {
                       docker_image.push("${IMAGE_TAG}")
                       docker_image.push('latest')
                    }
                }
              }  
           }
     stage("Trivy Scan") {
           steps {
               script {
	                sh ('docker run -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy image kachi79/register-app-pipeline:latest --no-progress --scanners vuln  --exit-code 0 --severity HIGH,CRITICAL --format table')
               }
           }
         }
     stage("CleanUp Artifacts"){
             steps {
                 script {
		      sh "docker rmi ${IMAGE_NAME}:${IMAGE_TAG}"
		      sh "docker rmi ${IMAGE_NAME}:latest"	 
		 }
              }  
           }
 stage("Trigger CD Pipeline") {
    steps {
        script {
            sh """
                curl -v -k --user Harris123:${JENKINS_API_TOKEN} -X POST \
                -H 'cache-control: no-cache' -H 'content-type: application/x-www-form-urlencoded' \
                --data 'IMAGE_TAG=${IMAGE_TAG}' \
                'http://ec2-35-177-90-208.eu-west-2.compute.amazonaws.com:8080/job/gitops-register-app-cd/buildWithParameters?token=gitops-token'
            """
        }
    }
}

  
    }  
  
 }

