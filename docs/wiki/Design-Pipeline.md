![Design Pipeline](https://user-images.githubusercontent.com/56312673/159147034-57e19419-fd49-4198-90da-d71b1dae820f.jpg)
# Frontend
![Design Pipeline for frontend](https://user-images.githubusercontent.com/56312673/159147058-c52e4496-4421-49a0-b90d-590a28d42b16.jpg)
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
                    bat 'yarn install'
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
                    bat 'yarn jest:unit:run'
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
                    bat 'yarn cypress:component:run'
                }
            }
        }
```
> stage 4 ทดสอบในรูปแบบของ Component test โดยใช้คำสั่ง `yarn cypress:component:run`

## Build
```

```
> stage 5 ทำการ Build

## Push
```

```
> stage 6 ทำการ Push

## Deploy
```

```
> stage 7 ทำการ Deploy

## test frontend
```

```
> stage 8 ทดสอบ test frontend ของโปรเจค

## Run E2E test
```
 stage('Run E2E Test') {
            steps {
                dir('./front-end'){
                    bat 'yarn cypress:e2e:run'
                }
            }
        }
```
> stage 9 ทดสอบในรูปแบบของ E2E test โดยใช้คำสั่ง `yarn cypress:e2e:run`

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
> stage 10 แจ้งเตือนให้กับสมาชิกในทีม

# Backend
![Design Pipeline for backend](https://user-images.githubusercontent.com/56312650/159165829-897e2b34-0d4f-4430-b0a6-9ea09ff75618.jpg)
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
                    sh 'yarn run test:component:cov'
                }
            }
        }
```
> stage 4 ทดสอบในรูปแบบของ component test โดยใช้คำสั่ง `yarn run test:component:cov`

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
> stage 10 
