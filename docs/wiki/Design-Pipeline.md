![Design Pipeline](https://user-images.githubusercontent.com/56312650/159173105-33e5e3e2-3082-4d8f-8081-1f807f3281a3.jpg)
# Frontend
![Design Pipeline for frontend](https://user-images.githubusercontent.com/56312650/159173156-a7816af6-a6b8-46e4-b8c1-1af3083025df.jpg)
## Pull Code
```
stage('Pull code') {
            steps {
                git branch: 'main', url: 'https://github.com/pengpal/moodment.git'
            }
        }
```
> Stage 1 Pull Code มาจาก Branch main ของโปรเจค

## Download dependency
```
stage('Download dependency') {
            steps {
                dir('./front-end'){
                    sh 'yarn install'
                }
            }
        }
```
> stage 2 ทำการดาวน์โหลดและติดตั้ง Dependency ต่าง ๆ ของตัวโปรเจค 

## Run Unit Test
```
stage('Run Unit Test') {
            steps {
                dir('./front-end'){
                    sh 'yarn jest:unit:run'
                }
            }
        }
```
> stage 3 ทดสอบในรูปแบบของ Unit test โดยใช้คำสั่ง `yarn jest:unit:run`

## Run Component Test
```
stage('Run Component Test') {
            steps {
                dir('./front-end'){
                    sh 'yarn cypress:component:run'
                }
            }
        }
```
> stage 4 ทดสอบในรูปแบบของ Component test โดยใช้คำสั่ง `yarn cypress:component:run`

## Build
```
stage('Build') {
            steps {
                dir('./front-end'){
                    script{
                        echo "Step: deploy"
                    }
                }
            }
        }
```
> stage 5 ทำการ Build

## Push
```
stage('Push') {
            steps {
                script{
                    echo "Step: deploy"
                }
            }
        }
```
> stage 6 ทำการ Push

## Deploy
```
stage('Deploy') {
            steps {
                script {
                        echo "Step: deploy"
                }
            }
        }
```
> stage 7 ทำการ Deploy

## test frontend
```
stage('Test Frontend') {
            steps {
                sh "curl https://moodment.ourweus.space/"
            }
        }
```
> stage 8 ทดสอบ test frontend ของโปรเจค

## Run E2E test
```
stage('Run E2E Test') {
            steps {
                dir('./front-end'){
                    sh 'cypress:e2e:cov:cobertura'
                }
            }
            post {
                always {
                  step([$class: 'CoberturaPublisher', coberturaReportFile: 'back-end/coverage/cobertura-coverage.xml'])
                }
            }
        }
```
> stage 9 ทดสอบในรูปแบบของ E2E test โดยใช้คำสั่ง `cypress:e2e:cov:cobertura`

## Declarative: Post Actions
```
 post{
        success{
            notifyLINE("succeed")
        }
        failure{
            notifyLINE("failure")
        }
    }
```
> stage 10 แจ้งเตือน line notify ให้กับสมาชิกในทีม

# Backend
![Design Pipeline for backend](https://user-images.githubusercontent.com/56312650/159167928-2cf6cb88-fd3f-4c2e-a51c-2edf35075837.jpg)
## Pull Code
```
 stage('Pull code') {
            steps {
                git branch: 'main', url: 'https://github.com/pengpal/moodment.git'
            }
```
> Stage 1 Pull Code มาจาก Branch main ของโปรเจค

## Download dependency
```
stage('Download dependency') {

           stage('Download dependency') {
            steps {
                dir('./back-end'){
                    sh 'yarn install'
                }
            }
        }
```
> stage 2 ทำการดาวน์โหลดและติดตั้ง Dependency ต่าง ๆ ของตัวโปรเจค 

## Run unit test
```
stage('Run unit test') {
            steps {
                dir('./back-end'){
                    sh 'yarn run test:cov'
                }
            }

        }
```
> stage 3 ทดสอบในรูปแบบของ unit test โดยใช้คำสั่ง `yarn run test:cov`

## Run component test
```
stage('Run component test') {
            steps {
                dir('./back-end'){
                    sh 'POSTGRES_DATABASE=dev_moodment yarn run test:component'
                }
            }
        }
```
> stage 4 ทดสอบในรูปแบบของ component test โดยใช้คำสั่ง `POSTGRES_DATABASE=dev_moodment yarn run test:component`

## Build
```
stage('Build') {
            steps {
                dir('./back-end'){
                    script{
                        echo "Step: deploy"
                        // dockerImage = docker.build("ghcr.io/pengpal/moodment/back-end:latest")
                    }
                }
            }
        }
```
> stage 5 ทำการ Build

## Push
```
stage('Push') {
            steps {
                script{
                    echo "Step: deploy"
                    // docker.withRegistry('https://ghcr.io', 'github-registry') {
                    //     dockerImage.push("latest")
                    // }
                }
            }
        }
```
> stage 6 ทำการ Push

## Deploy
```
stage('Deploy') {
            steps {
                script {
                        echo "Step: deploy"
                        // sshagent(credentials: ['ssh-mood-ment']) {
                        // sh '''
                        //     [ -d ~/.ssh ] || mkdir ~/.ssh && chmod 0700 ~/.ssh
                        //     ssh-keyscan -H server.example.com >> ~/.ssh/known_hosts
                        //     ssh root@server.example.com 'cd ./deployments/ && sh ./setup.sh latest'
                        // '''
                        // }
                }
            }
        }
```
> stage 7 ทำการ deploy

## Test Backend	
```
stage('Test Backend') {
            steps {
                sh "curl http://localhost:8080/"
            }
        }
```
> stage 8 ทดสอบ Test Backend ของโปรเจค

## E2E test
```
stage('E2E') {
            steps {
                dir('./back-end'){
                    sh 'POSTGRES_DATABASE=postgres yarn run test:e2e:cov'
                }
            }
            post {
                always {
                  step([$class: 'CoberturaPublisher', coberturaReportFile: 'back-end/coverage/cobertura-coverage.xml'])
                }
            }
        }
```
> stage 9 ทดสอบในรูปแบบของ E2E test โดยใช้คำสั่ง `POSTGRES_DATABASE=postgres yarn run test:e2e:cov`

## Declarative: Post Actions
```
post{
        success{
            notifyLINE("succeed")
        }
        failure{
            notifyLINE("failure")
        }
```
> stage 10 แจ้งเตือน line notify ให้กับสมาชิกในทีม



## Moodment Pipeline
### Frontend
```
pipeline {
    agent any

    stages {
        stage('Pull code') {
            steps {
                git branch: 'feature/test-frontend', url: 'https://github.com/pengpal/moodment.git'
            }
        }
        stage('Download dependency') {
            steps {
                dir('./front-end'){
                    sh 'yarn install'
                }
            }
        }
        stage('Run Unit Test') {
            steps {
                dir('./front-end'){
                    sh 'yarn jest:unit:run'
                }
            }
        }
        stage('Run Component Test') {
            environment {
                // we will be recording test results and video on Cypress dashboard
                // to record we need to set an environment variable
                // we can load the record key variable from credentials store
                // see https://jenkins.io/doc/book/using/using-credentials/
                CYPRESS_RECORD_KEY = "da09cc7d-4833-4572-b488-95b519d08712"
            }
            steps {
                dir('./front-end'){
                    sh 'apt-get install libgtk2.0-0 libgtk-3-0 libgbm-dev libnotify-dev libgconf-2-4 libnss3 libxss1 libasound2 libxtst6 xauth xvfb -y'
                    sh 'yarn cypress:component:run'
                }
            }
        }
        stage('Build') {
            steps {
                dir('./front-end'){
                    script{
                        echo "Step: deploy"
                    }
                }
            }
        }
        stage('Push') {
            steps {
                script{
                    echo "Step: deploy"
                }
            }
        }
        // ssh-mood-ment
        stage('Deploy') {
            steps {
                script {
                        echo "Step: deploy"
                }
            }
        }
        stage('Run E2E Test') {
            steps {
                dir('./front-end'){
                    sh 'yarn cypress:e2e:run'
                }
            }
        }
    }
    post{
        success{
            notifyLINE("succeed")
        }
        failure{
            notifyLINE("failure")
        }
    }
}
```

### Backend

```
pipeline {
    agent any

    stages {
        stage('Pull code') {
            steps {
                git branch: 'main', url: 'https://github.com/pengpal/moodment.git'
            }
        }
        stage('Download dependency') {
            steps {
                dir('./back-end'){
                    sh 'yarn install'
                }
            }
        }
        stage('Run unit test') {
            steps {
                dir('./back-end'){
                    sh 'yarn run test'
                }
            }

        }
        stage('Run component test') {
            steps {
                dir('./back-end'){
                    sh 'POSTGRES_DATABASE=dev_moodment yarn run test:component'
                }
            }
        }
        stage('Build') {
            steps {
                dir('./back-end'){
                    script{
                        echo "Step: deploy"
                        // dockerImage = docker.build("ghcr.io/pengpal/moodment/back-end:latest")
                    }
                }
            }
        }
        stage('Push') {
            steps {
                script{
                    echo "Step: deploy"
                    // docker.withRegistry('https://ghcr.io', 'github-registry') {
                    //     dockerImage.push("latest")
                    // }
                }
            }
        }
        // ssh-mood-ment
        stage('Deploy') {
            steps {
                script {
                        echo "Step: deploy"
                        // sshagent(credentials: ['ssh-mood-ment']) {
                        // sh '''
                        //     [ -d ~/.ssh ] || mkdir ~/.ssh && chmod 0700 ~/.ssh
                        //     ssh-keyscan -H server.example.com >> ~/.ssh/known_hosts
                        //     ssh root@server.example.com 'cd ./deployments/ && sh ./setup.sh latest'
                        // '''
                        // }
                }
            }
        }
        stage('Test Backend') {
            steps {
                sh "curl http://localhost:8080/"
            }
        }
        stage('E2E') {
            steps {
                dir('./back-end'){
                    sh 'POSTGRES_DATABASE=postgres yarn run test:e2e:cov'
                }
            }
            post {
                always {
                  step([$class: 'CoberturaPublisher', coberturaReportFile: 'back-end/coverage/cobertura-coverage.xml'])
                }
            }
        }
    }
    post{
        success{
            notifyLINE("succeed")
        }
        failure{
            notifyLINE("failure")
        }
    }
}
```