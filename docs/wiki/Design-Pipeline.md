![Design Pipeline](https://user-images.githubusercontent.com/56312650/159173105-33e5e3e2-3082-4d8f-8081-1f807f3281a3.jpg)
# Frontend
![Design Pipeline for frontend](https://user-images.githubusercontent.com/56312650/159173156-a7816af6-a6b8-46e4-b8c1-1af3083025df.jpg)
## Pull Code
```
stage('Pull code') {
            steps {
                checkout scm
            }
        }
```
> Stage 1 Pull Code 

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
stage('Run unit test and Generate unit test report') {
            steps {
                dir('./front-end') {
                    sh 'yarn run jest:unit:cov'
                    
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage/lcov-report",
                        reportFiles: "index.html",
                        reportName: 'Unit Test Coverage Report'
                    ]

                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Unit Test Report'
                    ]
                }
            }
        }
```
> stage 3 ทดสอบในรูปแบบของ Unit test โดยใช้คำสั่ง `yarn run jest:unit:cov` และทำ Unit Test Coverage Report กับ Unit Test Report

## Run Component Test
```
stage('Run component test and Generate component test report') {
            steps {
                dir('./front-end'){
                    // echo 'Step: Component Test'
                    sh 'yarn run jest:component:cov'
        
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'Component Test Coverage Report'
                    ]

                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Component Test Report'
                    ]
                }
            }
        }
```
> stage 4 ทดสอบในรูปแบบของ Component test โดยใช้คำสั่ง `yarn run jest:component:cov` และทำ Component Test Coverage Report กับ Component Test Report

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

## Run E2E test
```
 stage('Run E2E test and Generate E2E test report') {
            steps {
                dir('./front-end'){
                    // echo "Step: E2E Test"
                    sh 'mkdir -p ./.nyc_output'
                    sh 'yarn cover:e2e'
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'E2E Test Coverage Report'
                    ]
                    //     publishHTML target: [
                    //     allowMissing: false,
                    //     alwaysLinkToLastBuild: false,
                    //     keepAll: true,
                    //     reportDir: "./cypress/reports/html",
                    //     reportFiles: "index.html",
                    //     reportName: 'E2E Test Report'
                    // ]
                }
            }
        }
    }
```
> stage 8 ทดสอบในรูปแบบของ E2E test โดยใช้คำสั่ง `yarn cover:e2e` และทำ E2E Test Coverage Report

## Notification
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
> stage 9 แจ้งเตือน line notify ให้กับสมาชิกในทีม

# Backend
![Design Pipeline for backend](https://user-images.githubusercontent.com/56312650/159167928-2cf6cb88-fd3f-4c2e-a51c-2edf35075837.jpg)
## Pull Code
```
stage('Pull code') {
            steps {
                checkout scm
            }
        }
```
> Stage 1 Pull Code

## Download dependency
```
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
stage('Run unit test and Generate unit test report') {
            steps {
                dir('./back-end') {
                    sh 'yarn run test:cov'
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'Unit Test Coverage Report'
                    ]

                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Unit Test Report'
                    ]
                }
            }
        }
```
> stage 3 ทดสอบในรูปแบบของ unit test โดยใช้คำสั่ง `yarn run test:cov` และทำ Unit Test Coverage Report กับ Unit Test Report

## Run component test
```
stage('Run component test and Generate component test report') {
            steps {
                dir('./back-end') {
                    sh 'yarn run test:component:cov'
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'Component Test Coverage Report'
                    ]

                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Component Test Report'
                    ]
                }
            }
        }
```
> stage 4 ทดสอบในรูปแบบของ component test โดยใช้คำสั่ง `yarn run test:component:cov` และทำ Component Test Coverage Report กับ Component Test Report

## Build
```
stage('Build') {
            steps {
                dir('./back-end') {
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
stage('Run E2E test and Generate E2E test report') {
            steps {
                dir('./back-end') {
                    sh 'yarn run test:e2e:cov'
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'E2E Test Coverage Report'
                    ]
                     publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'E2E Test Report'
                    ]
                }
            }
        }
    }
```
> stage 9 ทดสอบในรูปแบบของ E2E test โดยใช้คำสั่ง `yarn run test:e2e:cov` และทำ E2E Test Coverage Report กับ E2E Test Report

## Notification
```
post {
        success {
            notifyLINE("succeed")
        }
        failure {
            notifyLINE("failure")
        }
    }
```
> stage 10 แจ้งเตือน line notify ให้กับสมาชิกในทีม



## Moodment Pipeline
### Frontend
[Jenkinsfile for Frontend](https://github.com/pengpal/moodment/blob/main/front-end/Jenkinsfile)
```
def notifyLINE(status) {
    withCredentials([string(credentialsId: 'line-notify-token-14', variable: 'TOKEN')]) { 
       def token = TOKEN
       def jobName = env.JOB_NAME
       def buildNo = env.BUILD_NUMBER
       
       def url = 'https://notify-api.line.me/api/notify'
       def message = "${jobName} Build #${buildNo} ${status} \r\n"
       sh "curl ${url} -H 'Authorization: Bearer ${token}' -F 'message=${message}'"
    }
}

pipeline {
    agent any
    options {
        ansiColor('xterm')
    }
    stages {
        stage('Pull code') {
            steps {
                checkout scm
            }
        }
        stage('Download dependency') {
            steps {
                dir('./front-end'){
                    sh 'yarn install'
                }
            }
        }
        stage('Run unit test and Generate unit test report') {
            steps {
                dir('./front-end') {
                    sh 'yarn run jest:unit:cov'
                    
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage/lcov-report",
                        reportFiles: "index.html",
                        reportName: 'Unit Test Coverage Report'
                    ]

                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Unit Test Report'
                    ]
                }
            }
        }
        stage('Run component test and Generate component test report') {
            steps {
                dir('./front-end'){
                    // echo 'Step: Component Test'
                    sh 'yarn run jest:component:cov'
        
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'Component Test Coverage Report'
                    ]

                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Component Test Report'
                    ]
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
        stage('Deploy') {
            steps {
                script {
                    echo "Step: deploy"
                }
            }
        }
        stage('Run E2E test and Generate E2E test report') {
            steps {
                dir('./front-end'){
                    // echo "Step: E2E Test"
                    sh 'mkdir -p ./.nyc_output'
                    sh 'yarn cover:e2e'
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'E2E Test Coverage Report'
                    ]
                    //     publishHTML target: [
                    //     allowMissing: false,
                    //     alwaysLinkToLastBuild: false,
                    //     keepAll: true,
                    //     reportDir: "./cypress/reports/html",
                    //     reportFiles: "index.html",
                    //     reportName: 'E2E Test Report'
                    // ]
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
[Jenkinsfile for Backend](https://github.com/pengpal/moodment/blob/main/back-end/Jenkinsfile)

```
def notifyLINE(status) {
    withCredentials([string(credentialsId: 'line-notify-token-14', variable: 'TOKEN')]) { 
       def token = TOKEN
       def jobName = env.JOB_NAME
       def buildNo = env.BUILD_NUMBER
       
       def url = 'https://notify-api.line.me/api/notify'
       def message = "${jobName} Build #${buildNo} ${status} \r\n"
       sh "curl ${url} -H 'Authorization: Bearer ${token}' -F 'message=${message}'"
    }
}

pipeline {
    agent any
    options {
        ansiColor('xterm')
    }
    stages {
        stage('Pull code') {
            steps {
                checkout scm
            }
        }
        stage('Download dependency') {
            steps {
                dir('./back-end'){
                    sh 'yarn install'
                }
            }
        }
        stage('Run unit test and Generate unit test report') {
            steps {
                dir('./back-end') {
                    sh 'yarn run test:cov'
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'Unit Test Coverage Report'
                    ]

                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Unit Test Report'
                    ]
                }
            }
        }
        stage('Run component test and Generate component test report') {
            steps {
                dir('./back-end') {
                    sh 'yarn run test:component:cov'
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'Component Test Coverage Report'
                    ]

                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'Component Test Report'
                    ]
                }
            }
        }
        stage('Build') {
            steps {
                dir('./back-end') {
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
        stage('Run E2E test and Generate E2E test report') {
            steps {
                dir('./back-end') {
                    sh 'yarn run test:e2e:cov'
                    publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: './coverage/lcov-report',
                        reportFiles: 'index.html',
                        reportName: 'E2E Test Coverage Report'
                    ]
                     publishHTML target: [
                        allowMissing: false,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: "./coverage",
                        reportFiles: "report.html",
                        reportName: 'E2E Test Report'
                    ]
                }
            }
        }
    }
    post {
        success {
            notifyLINE("succeed")
        }
        failure {
            notifyLINE("failure")
        }
    }
}
```