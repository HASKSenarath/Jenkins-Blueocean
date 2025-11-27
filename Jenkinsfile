pipeline {
  agent any
  stages {
    stage('Compile') {
      steps {
        echo 'Compiling'
        sh 'date'
      }
    }

    stage('Testing/ Print') {
      steps {
        echo 'Testing'
      }
    }

    stage('Deploy') {
      steps {
        echo 'Deploying'
      }
    }

  }
  environment {
    AUTHOR = 'Sapumal'
  }
}