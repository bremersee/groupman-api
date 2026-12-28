pipeline {
  agent {
    label 'jdk21 && maven'
  }
  environment {
    BRANCH_NAME = "${GIT_BRANCH.split("/").size() > 1 ? GIT_BRANCH.split("/")[1] : GIT_BRANCH}"
    TEST = true
    DEPLOY = true
    PUBLISH_TS = true
    SITE = true
    CLEAN = true
  }
  tools {
    jdk 'jdk21'
    maven 'm3'
  }
  options {
    buildDiscarder(logRotator(numToKeepStr: '8', artifactNumToKeepStr: '8'))
  }
  stages {
    stage('Tools') {
      steps {
        sh 'java -version'
        sh 'mvn -B --version'
      }
    }
    stage('Build') {
      when {
        environment name: 'TEST', value: 'true'
      }
      steps {
        sh '''
          PROFILE=snapshot
          if [ "$BRANCH_NAME" = "main" ]; then
            PROFILE=latest
          fi
          mvn -B -P build-system,\$PROFILE clean package
        '''
      }
    }
    stage('Deploy') {
      when {
        allOf {
          environment name: 'DEPLOY', value: 'true'
          anyOf {
            branch 'develop'
            branch 'main'
          }
        }
      }
      steps {
        withCredentials([
          usernamePassword(
            credentialsId: 'maven-gpg-key',
            usernameVariable: 'MAVEN_GPG_KEYNAME',
            passwordVariable: 'MAVEN_GPG_PASSPHRASE')
        ]) {
          sh '''
            PROFILE=snapshot
            if [ "$BRANCH_NAME" = "main" ]; then
              PROFILE=latest
            fi
            mvn -B -P build-system,sign,\$PROFILE -DskipTests clean deploy
          '''
        }
      }
    }
    stage('Publish TS') {
      when {
        allOf {
          environment name: 'PUBLISH_TS', value: 'true'
          anyOf {
            branch 'develop'
            branch 'main'
          }
        }
      }
      steps {
        sh '''
          PROFILE=snapshot
          if [ "$BRANCH_NAME" = "main" ]; then
            PROFILE=latest
          fi
          mvn -B -P build-system,\$PROFILE -DskipTests clean package
        '''
        withNPM(npmrcConfig: 'bremersee-npmrc', path: 'groupman-api-typescript/target/typescript-angular') {
          dir('groupman-api-typescript/target/typescript-angular') {
            sh '''
              TAG=snapshot
              if [ "$BRANCH_NAME" = "main" ]; then
                TAG=latest
              fi
              echo \$TAG
              npm install
              npm publish --tag \$TAG
            '''
          }
        }
        withNPM(npmrcConfig: 'bremersee-npmrc', path: 'groupman-api-typescript/target/typescript-axios') {
          dir('groupman-api-typescript/target/typescript-axios') {
            sh '''
              TAG=snapshot
              if [ "$BRANCH_NAME" = "main" ]; then
                TAG=latest
              fi
              echo \$TAG
              npm install
              npm publish --tag \$TAG
            '''
          }
        }
      }
    }
    stage('Site') {
      when {
        allOf {
          environment name: 'SITE', value: 'true'
          anyOf {
            branch 'develop'
            branch 'main'
          }
        }
      }
      steps {
        sh '''
          PROFILE=snapshot
          if [ "$BRANCH_NAME" = "main" ]; then
            PROFILE=latest
          fi
          mvn -B -P build-system,gh-pages-site,\$PROFILE clean site site:stage
          git clone -b gh-pages git@github.com:bremersee/groupman-api.git target/gh-pages
          rm -rf target/*-SNAPSHOT
          cp -rf target/staging/* target/gh-pages
          git -C target/gh-pages add .
          git -C target/gh-pages commit -m "Maven site"
          git -C target/gh-pages push
          rm -rf target/gh-pages
        '''
      }
    }
    stage('Clean') {
      when {
        environment name: 'CLEAN', value: 'true'
      }
      steps {
        sh 'mvn -B clean'
      }
    }
  }
}