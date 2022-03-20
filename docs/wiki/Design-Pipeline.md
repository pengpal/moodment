![Design Pipeline](https://user-images.githubusercontent.com/56312673/159147034-57e19419-fd49-4198-90da-d71b1dae820f.jpg)
# Frontend
![Design Pipeline for frontend](https://user-images.githubusercontent.com/56312673/159147058-c52e4496-4421-49a0-b90d-590a28d42b16.jpg)
## Pull Code
```
stage('Pull code') {
            steps {
                git branch: 'feature/test-frontend', url: 'https://github.com/pengpal/moodment.git'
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
> stage 3 ทดสอบในรูปแบบของ Unit test 

## Run Component Test
```

```
> stage 4 ทดสอบในรูปแบบของ Component test 

## Build
```

```
> stage 5 ทำการ Build

## Push
```

```
> stage 5 ทำการ Push

## deploy
```

```
> stage 6 ทำการ deploy

## test frontend
```

```
> stage 5 ทดสอบ test frontend ของโปรเจค

## Run E2E test
```

```
> stage 6 ทดสอบในรูปแบบของ E2E test

## Noti
```

```
> stage 7 สรุปผลของการทำงานทั้งหมด และแจ้งเตือนให้กับสมาชิกในทีม

# Backend
![Design Pipeline for backend](https://user-images.githubusercontent.com/56312673/159147111-774f7d38-0afd-4e4b-ba00-63817803cbb5.jpg)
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

            steps {
                sh 'cd back-end && yarn install'
            }
```
> stage 2 ทำการดาวน์โหลดและติดตั้ง Dependency ต่าง ๆ ของตัวโปรเจค 

## Run unit test
```
stage('Run unit test') {
            steps {
                sh 'cd back-end && yarn run test'
            }
```
> stage 3 ทดสอบในรูปแบบของ unit test 

## Run component test
```
stage('Run component test') {
            steps {
                sh 'cd back-end && yarn run test:component'
            }
```
> stage 4 ทดสอบในรูปแบบของ component test 

## Build
```

```
> stage 5 ทำการ Build

## Push
```

```
> stage 6 ทำการ Push

## deploy
```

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
                    sh 'POSTGRES_DATABASE=postgres yarn run test:e2e'
                }
            }
        }
```
> stage 9 ทดสอบในรูปแบบของ E2E test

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
