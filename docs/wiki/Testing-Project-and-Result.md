# Testing our project

## Frontend

```
git clone -b main https://github.com/pengpal/moodment.git fortest

cd fortest/front-end

yarn
```

### Unit Testing

- Run Unit Testing

```
yarn jest:unit:run
```

- Run Code Coverage

```
yarn jest:unit:cov
```

### Integration Testing

- Run Integration  Testing

1. รันคำสั่งใน terminal

```
yarn cypress:run
```

2. กดเลือกไฟล์ `integration.spec.js` แล้วรอจนโปรแกรมรันเสร็จ

3. ctrl + c เพื่อปิดการ run ใน terminal

- Run Code coverage

```
yarn cypress:cov
```

### Component Testing

- Run Component Testing

1. รันคำสั่งใน terminal

```
yarn cypress:run
```

2. กดเลือกไฟล์ `component.spec.js` แล้วรอจนโปรแกรมรันเสร็จ

3. ctrl + c เพื่อปิดการ run ใน terminal

- Run Code coverage

```
yarn cypress:cov
```

### End-to-End Testing

- Run End-to-End Testing

1. รันคำสั่งใน terminal

```
yarn cypress:run
```

2. กดเลือกไฟล์ `e2e.spec.js` แล้วรอจนโปรแกรมรันเสร็จ

3. ctrl + c เพื่อปิดการ run ใน terminal

- Run Code coverage

```
yarn cypress:cov
```

## Backend

```
git clone -b main https://github.com/pengpal/moodment.git fortest

cd fortest/back-end

yarn
```

### Unit Testing

1. รันคำสั่งใน terminal

```
yarn run test:cov
```

### Integration Testing

1. แก้ไขไฟล์ `.env` ใน `back-end/.env` บรรทัดที่ 8 เพื่อเปลี่ยน database สำหรับ run integration test

```
POSTGRES_DATABASE=test_moodment
```

2. รันคำสั่งใน terminal

```
yarn run test:integration:cov
```

### Component Testing

1. แก้ไขไฟล์ `.env` ใน `back-end/.env` บรรทัดที่ 8 เพื่อเปลี่ยน database

```
POSTGRES_DATABASE=dev_moodment
```

2. รันคำสั่งใน terminal

```
yarn run test:component:cov
```

### End-to-End Testing

1. ตรวจสอบไฟล์ `.env` ใน `back-end/.env` บรรทัดที่ 8 ต้องเป็นตามนี้

```
POSTGRES_DATABASE=dev_moodment
```

2. รันคำสั่งใน terminal

```
yarn run test:e2e:cov
```

# Testing Result

## Frontend

### Unit Testing

<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56270434/156904638-8e436bf4-f2bb-492e-b44e-3182ffe8e5bc.PNG" width="700">
</p>
<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56270434/156904649-568dd3de-952c-4a47-84f2-f175066eefcc.PNG" width="700">
</p>

### Integration Testing

![integration test](https://user-images.githubusercontent.com/56312650/156933340-234bbb99-12c1-4fdf-aa47-a77161e7c610.gif)
<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/27803084/156933443-d9841858-71a2-480d-a45e-fe7854153ee8.png" width="700">
</p>

<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/27803084/156933474-076af59f-cfda-4cfc-b7f9-1ec8ee12316b.png" width="700">
</p>

<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56312650/156932945-51b6ef4a-6b4e-4b8f-98e3-7b4404fbccf2.PNG" width="700">
</p>

### Component Testing

![component test](https://user-images.githubusercontent.com/56312673/156900398-619d6cfa-a64b-4b3b-be82-51de22421608.gif)

<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56312673/156925148-39759883-0faa-4cf7-b52d-a064635bb0e4.PNG" width="700">
</p>

<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56312673/156925169-fc039a18-c1d3-4661-93e7-39918d4432e8.PNG" width="700">
</p>

<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56312673/156900157-a00de767-df23-45d9-8298-a6dc5716e06e.PNG" width="700">
</p>

### End-to-End Testing
![End-to-End test](https://user-images.githubusercontent.com/56312650/156932209-4c3970c4-2bea-4d23-80e7-645182a61738.gif)
<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56313629/156900848-b33342e4-c673-4121-b2c1-e0d4b6e3525b.PNG" width="700">
</p>
<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56313629/156900847-6218c421-09ef-40c5-be3e-a91ad749cbd1.PNG" width="700">
</p>
<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56313629/156900882-f38dec91-4cd9-462f-a208-0996397fe408.PNG" width="700">
</p>

## Backend

### Unit Testing

<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56312650/156895678-6a6cb0d6-709e-4e3c-b11c-343819801638.PNG" >
</p>

### Integration Testing

<p align="center">

</p>

### Component Testing

<p align="center">
<img alt=""  src="https://user-images.githubusercontent.com/56312650/156895828-99915f76-c4c9-4a81-9342-8ac74edb540d.PNG" >
</p>

### End-to-End Testing

<p align="center">

</p>


