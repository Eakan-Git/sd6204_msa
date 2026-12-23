// Part 1: CI + CD from Jenkins. Jenkins EC2 authenticates to ECR/EKS through its IAM role, no stored keys.
// Images are tagged with the app commit SHA (GIT_COMMIT, set by the "Pipeline script from SCM" checkout).
pipeline {
  agent any

  options { disableConcurrentBuilds() } // an older build must not deploy over a newer one

  environment {
    AWS_REGION = 'ap-southeast-1'
    APP_SHA    = "${sh(script: 'git rev-parse HEAD', returnStdout: true).trim()}"
    REGISTRY   = "${sh(script: 'aws sts get-caller-identity --query Account --output text', returnStdout: true).trim()}.dkr.ecr.ap-southeast-1.amazonaws.com"
    CLUSTER    = 'sd6204'
    INFRA_REPO = 'https://github.com/Eakan-Git/sd6204_aws_infrastructure.git'
    NAMESPACE  = 'msa-jenkins'
  }

  triggers { githubPush() }

  stages {
    stage('Build') {
      steps {
        sh '''
          # Image Updater picks the newest build time; a cached build would keep its old one
          export SOURCE_DATE_EPOCH=$(git log -1 --format=%ct)
          docker build --build-arg SOURCE_DATE_EPOCH -t $REGISTRY/frontend:$APP_SHA frontend
          docker build --build-arg SOURCE_DATE_EPOCH -t $REGISTRY/backend:$APP_SHA  backend
        '''
      }
    }

    stage('Push to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $REGISTRY
          docker push $REGISTRY/frontend:$APP_SHA
          docker push $REGISTRY/backend:$APP_SHA
        '''
      }
    }

    stage('Deploy to EKS') {
      steps {
        dir('infra') {
          deleteDir()
          checkout poll: false, changelog: false, scm: [
            $class: 'GitSCM',
            branches: [[name: '*/main']],
            userRemoteConfigs: [[url: env.INFRA_REPO]]
          ]
        }
        sh '''
          # The overlay keeps a placeholder registry; use the account this Jenkins host runs in
          sed -i "s|newName: .*/|newName: $REGISTRY/|; s/newTag: .*/newTag: $APP_SHA/" infra/k8s/overlays/$NAMESPACE/kustomization.yaml

          aws eks update-kubeconfig --region $AWS_REGION --name $CLUSTER
          kubectl apply -k infra/k8s/cluster
          kubectl apply -k infra/k8s/overlays/$NAMESPACE
          for app in mongo backend frontend; do
            kubectl -n $NAMESPACE rollout status deployment/$app --timeout=5m
          done
          kubectl -n $NAMESPACE wait --for=jsonpath='{.status.phase}'=Bound pvc/mongo-data --timeout=1m
        '''
        sh '''
          set +x
          echo "Jenkins deployed app release $APP_SHA from infrastructure commit $(git -C infra rev-parse HEAD)"
          kubectl -n $NAMESPACE get deployments -o wide
          kubectl -n $NAMESPACE get pods,pvc,svc
        '''
      }
    }
  }

  post {
    always { sh 'docker image prune -f' } // keep the 30 GB disk from filling up
  }
}
