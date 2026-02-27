# Serverless Notes API ☁️📝

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![DynamoDB](https://img.shields.io/badge/Amazon%20DynamoDB-4053D6?style=for-the-badge&logo=Amazon%20DynamoDB&logoColor=white)

A fully serverless, highly scalable backend application for creating and retrieving notes. This project demonstrates a decoupled architecture, leveraging fully managed AWS services to eliminate server maintenance and ensure high availability.

## 🏗️ Architecture & Tech Stack

This project replaces a traditional Express.js/MongoDB backend with a 100% serverless AWS architecture.

* **API Gateway:** Acts as the entry point, routing HTTP requests (GET, POST) securely to the backend logic.
* **AWS Lambda (Node.js 20.x):** Contains the business logic, executing only when triggered by an API request (Compute-on-demand).
* **Amazon DynamoDB:** A fully managed NoSQL database providing single-digit millisecond performance for storing and retrieving note data.
* **Frontend:** A decoupled HTML/Vanilla JS client demonstrating seamless API integration and asynchronous data fetching.

## ✨ Features
* **Zero Infrastructure Management:** No servers to provision, patch, or scale.
* **Event-Driven Compute:** Lambda functions scale automatically from zero to thousands of concurrent requests.
* **CORS Enabled:** The API is configured to securely accept requests from external web clients.
* **Asynchronous Integration:** The frontend uses modern `async/await` syntax to interact with the REST API.

## 🚀 Deployment Guide

To deploy this architecture in your own AWS environment:

### 1. Database Setup (DynamoDB)
* Create a new DynamoDB table named `NotesData`.
* Set the Partition Key to `id` (String).

### 2. Compute Setup (AWS Lambda)
* Create a new Node.js 20.x Lambda function named `NotesBackend`.
* Attach the `AmazonDynamoDBFullAccess` IAM policy to the function's execution role.
* Deploy the provided `index.mjs` code.

### 3. API Setup (API Gateway)
* Create a REST API named `NotesAPI`.
* Create a `/notes` resource.
* Create an `ANY` method with **Lambda Proxy Integration** enabled, pointing to your `NotesBackend` function.
* Deploy the API to a stage (e.g., `dev`) to generate the Invoke URL.

## 💻 Local Testing (Frontend)

1. Clone this repository.
2. Open the `test.html` file in your code editor.
3. Replace the `API_URL` variable with your unique API Gateway Invoke URL:
   ```javascript
   ```
   const API_URL = 'https://YOUR_API_[ID.execute-api.REGION.amazonaws.com/dev/notes](https://ID.execute-api.REGION.amazonaws.com/dev/notes)';
