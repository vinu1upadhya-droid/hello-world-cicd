pipeline {

    agent any

    stages {

        stage('Build') {
            steps {
                sh '''
                rm -f hello-world.war
                jar -cvf hello-world.war *
                '''
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                scp hello-world.war testuser@tomcat:/opt/tomcat/webapps/
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                curl -I http://tomcat:8080/hello-world
                '''
            }
        }
    }
}
