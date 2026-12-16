pipeline {
  agent any                          // run on any available machine
  triggers { pollSCM('H/2 * * * *') }          //makes jenkins check github every two minutes
  environment {
    IMAGE = 'muhammadimranfarooqi/devops'
  }
  stages {
    stage('Build') {                 // create the image
      steps {
        sh 'docker build -t $IMAGE:$BUILD_NUMBER .'
      }
    }
    stage('Test') {                  // run test.sh inside the image
      steps {
        sh 'docker run --rm $IMAGE:$BUILD_NUMBER sh test.sh'
      }
    }
    stage('Push') {                  // upload to Docker Hub
      steps {
        withCredentials([usernamePassword(
            credentialsId: 'dockerhub-creds',
            usernameVariable: 'DH_USER',
            passwordVariable: 'DH_TOKEN')]) {
          sh 'echo "$DH_TOKEN" | docker login -u "$DH_USER" --password-stdin'
          sh 'docker push $IMAGE:$BUILD_NUMBER'
          sh 'docker tag $IMAGE:$BUILD_NUMBER $IMAGE:latest'
          sh 'docker push $IMAGE:latest'
        }
      }
    }
  }
  post {
    always { sh 'docker logout' }    // runs even if a stage fails
  }
}
