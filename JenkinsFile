pipeline {
	agent any
	
	stages {

	    stage('checkout')
		steps {
		    echo 'Source code checkout completed'
		}
	    }

	    stage('Verify Environment') {
		steps {
		   sh 'java -version
		   sh 'git --version'
		   sh 'mvn -version'
		}
	      }

	      stage('Build') {
		   steps {
			sh 'mvn clean compile'
                    }
  		}
		
		stage('Test') {
		      steps {
			  sh 'mvn test'
		   }
                 }
		 
		 stage('Packege') {
			steps {
			    sh 'mvn package -DskipTests'
                  	}
                  }
              }

	      post {
		success 'Ci pipleline completed successfully!'
		}

		failure {
		      echo 'CI Pipelin failed check logd.'
		}

		always {
                     echo 'Pipeline execution finished.'
		}
	      }
	    }
	
