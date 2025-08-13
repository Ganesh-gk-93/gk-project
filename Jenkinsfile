pipeline {
  agent any
  options { timestamps() }
  tools { maven 'maven-lts' }
  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build WAR') {
      steps { sh 'mvn -B -q clean package' }
      post { success { archiveArtifacts artifacts: 'target/*.war', fingerprint: true } }
    }
    stage('Deploy to Local Tomcat (Docker)') {
      steps {
        sh '''
          CONTAINER=tomcat-server
          docker ps --format "{{.Names}}" | grep -q "^$CONTAINER$"
          docker cp target/app.war $CONTAINER:/usr/local/tomcat/webapps/app.war
          docker exec $CONTAINER bash -lc "ls -l /usr/local/tomcat/webapps/ && sleep 2"
        '''
      }
    }
  }
  post {
    success {
      echo "Deployed: http://13.218.130.81:8081/app/"
    }
  }
}
