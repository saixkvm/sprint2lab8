pipeline{
	agent any
	tools {
		maven 'Maven3'
	}
	stages {
		stage('Checkout') {
			steps {
				checkout scm
			}
		}
		stage('Build') {
			steps {
				docker build -t team-skeleton:${BUILD_NUMBER} .
			}
		}
		stage('Test') {
			steps{
				sh 'mvn -B test'
			}
			post {
				always {
					junit 'target/test-reports/*.xml'
				}
			}
		}
	}
		
}
