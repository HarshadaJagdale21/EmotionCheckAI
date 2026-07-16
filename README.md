# 😊 Emotion Check AI

A serverless AWS-based Emotion Detection web application that captures a person's photo using the device camera, uploads it to Amazon S3, detects facial emotions using Amazon Rekognition, stores the results in Amazon DynamoDB, and displays the happiest person.

---

## 🚀 Features

- 📷 Capture photo using webcam
- 😊 Detect emotions using Amazon Rekognition
- ☁️ Upload images to Amazon S3
- 📊 Store emotion data in DynamoDB
- 📋 Display all emotion records
- 🏆 Show the happiest person
- ⚡ Serverless architecture using AWS Lambda & API Gateway
- 🌐 Responsive web interface

---

## 🛠 Technologies Used

- HTML5
- CSS3
- JavaScript
- AWS Lambda
- Amazon API Gateway
- Amazon S3
- Amazon Rekognition
- Amazon DynamoDB
- CloudWatch

---

## 🏗 Architecture

Website
↓
API Gateway
↓
Upload Lambda
↓
Amazon S3
↓
S3 Trigger
↓
Process Emotion Lambda
↓
Amazon Rekognition
↓
Amazon DynamoDB
↓
GetEmotionData Lambda
↓
Website

---

## 📂 Project Structure

```
EmotionCheckProject/
│── index.html
│── style.css
│── script.js
│── README.md
```

---

## ⚙️ Setup

1. Clone the repository

```bash
git clone https://github.com/HarshadaJagdale21/EmotionCheckAI.git
```

2. Open the project in VS Code.

3. Run using Live Server.

4. Configure your AWS API Gateway URLs in `script.js`.

---

## 📸 Demo

- Capture Photo
- Upload Image
- Detect Emotion
- Store in DynamoDB
- Display Results
- Show Happiest Person

---

## 👩‍💻 Author

**Harshada Jagdale**

GitHub: https://github.com/HarshadaJagdale21