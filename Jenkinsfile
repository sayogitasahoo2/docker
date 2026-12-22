pipeline {
  agent any

HEAD
  environment {
    GIT_REPO_URL  = 'https://github.com/sayogitasahoo2/docker.git'
    GIT_BRANCH    = 'main'
    // Example Artifact Registry: '<REGION>-docker.pkg.dev/<GCP_PROJECT_ID>/<REPO>/my-app'
    IMAGE_REPO    = 'docker.io/sayogitasahoo2/my-app'
    K8S_NAMESPACE = 'jenkins-deploy'
    DEPLOYMENT    = 'my-app'
    CONTAINER     = 'my-app'
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: "${env.GIT_BRANCH}",
            url: "${env.GIT_REPO_URL}",
            credentialsId: 'git-creds' // Remove this line if the repo is public
      }
    }

    stage('Build & Push Image') {

  options {
    disableConcurrentBuilds()
    timestamps()
  }

  environment {
    GIT_REPO_URL  = 'https://github.com/sayogitasahoo2/docker.git'
    GIT_BRANCH    = 'main'
    // Docker Hub: 'docker.io/sayogitasahoo2/python-app'
    // JFrog Artifactory: '<HOST>/<DOCKER_REPO>/python-app'
    // Google Artifact Registry: '<REGION>-docker.pkg.dev/<GCP_PROJECT_ID>/<REPO>/python-app'
    IMAGE_REPO    = 'docker.io/sayogitasahoo2/python-app'
    K8S_NAMESPACE = 'jenkins-deploy'
    DEPLOYMENT    = 'python-app'
    CONTAINER     = 'python-app'
    // Optional: set if pulling Python packages from a private Artifactory PyPI repo
    // PIP_INDEX_URL = 'https://pypi.org/simple'
  }

  stages {
    stage('Build & Push Python Image') {
 7dbdef2 (adding files)
      steps {
        script {
          def shortSha = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
          env.IMAGE_TAG = "${env.IMAGE_REPO}:${BUILD_NUMBER}-${shortSha}"
        }
        withCredentials([usernamePassword(
          credentialsId: 'registry-creds',
          usernameVariable: 'REG_USER',
          passwordVariable: 'REG_PASS'
        )]) {
          sh '''
 HEAD
            echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin
            docker build -t "$IMAGE_TAG" .

            REGISTRY_HOST="${IMAGE_REPO%%/*}"
            echo "$REG_PASS" | docker login "$REGISTRY_HOST" -u "$REG_USER" --password-stdin
            docker build --pull -t "$IMAGE_TAG" .
 7dbdef2 (adding files)
            docker push "$IMAGE_TAG"
          '''
        }
      }
    }

HEAD
    stage('Deploy to GKE') {

    stage('Deploy Python App to GKE') {
 7dbdef2 (adding files)
      steps {
        withCredentials([file(credentialsId: 'gke-kubeconfig', variable: 'KUBECONFIG')]) {
          sh '''
            kubectl config current-context
            kubectl apply -f k8s/deployment.yaml -n "$K8S_NAMESPACE"
            kubectl set image "deployment/${DEPLOYMENT}" "${CONTAINER}=${IMAGE_TAG}" -n "$K8S_NAMESPACE"
            kubectl rollout status "deployment/${DEPLOYMENT}" -n "$K8S_NAMESPACE" --timeout=180s
            kubectl get pods,svc -n "$K8S_NAMESPACE"
          '''
        }
      }
    }
  }

  post {
    always {
 HEAD
      sh 'docker logout || true'

      sh '''
        REGISTRY_HOST="${IMAGE_REPO%%/*}"
        docker logout "$REGISTRY_HOST" || true
      '''
 7dbdef2 (adding files)
    }
  }
}