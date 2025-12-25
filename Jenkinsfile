pipeline {
  agent any
  stages {
    stage('Checkout') {
      steps {
        echo "Building branch: ${env.BRANCH_NAME}"
      }
    }

    stage('HTML Validation') {
      steps {
        sh 'ls -la'
        sh 'grep -i "<html>" *.html'
      }
    }
  }
}