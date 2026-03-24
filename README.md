# 🔐 Secure Cloud Identity & Storage Management System (AWS)
## 📌 Overview
This project implements a secure, scalable cloud storage system using AWS services. It provides user authentication, file upload/download functionality, version control, and automated backup with replication.
The system follows a modern cloud architecture with a decoupled frontend and backend deployed on AWS.

## 🏗️ Architecture
User → S3 Static Website (Frontend) → EC2 (Flask Backend API) → S3 Bucket (Storage)
- Frontend hosted on Amazon S3 (Static Website Hosting)
- Backend deployed on Amazon EC2 using Flask
- File storage handled by Amazon S3
- Communication via REST APIs
## 🚀 Features
- 🔐 Secure user authentication and access control  
- 📂 File upload and download functionality  
- 🕒 File versioning (V1, V2, ...) using S3 Versioning  
- ♻️ Backup and recovery using version history   
- 🔒 Server-side encryption (SSE-S3) for data protection  
- ☁️ Scalable cloud-based deployment  

## 🛠️ Tech Stack
- **Cloud:** AWS (S3, EC2, IAM)  
- **Backend:** Python (Flask), Boto3  
- **Frontend:** HTML, CSS, JavaScript  

## ⚙️ Implementation Details
### 1. S3 Buckets
- Created **Source Bucket** (main storage)
- Created **Destination Bucket** (replication)
- Enabled:
  - Versioning
  - Default Encryption (SSE-S3)
### 2. Versioning
- Each file stored with a unique Version ID
- Delete operation creates a **delete marker**
- Old versions can be restored
### 3. Replication
- Configured **Same-Region Replication**
- Automatic backup from source → destination bucket
### 4. EC2 Backend
- Deployed Flask API on EC2 instance
- Connected to S3 using Boto3
- Enabled HTTP access via security groups
### 5. IAM Security
- Attached IAM role to EC2
- Avoided hardcoding credentials
- Ensured secure access to S3
### 6. Web Application
- Login page (authentication)
- File upload interface
- Dashboard with file versions
- File download functionality

## 📸 Screenshots
- Login Page
<img width="460" height="361" alt="image" src="https://github.com/user-attachments/assets/2b80ae58-b286-45b2-b4f1-30d033c1615a" />

- File Upload Page
<img width="852" height="123" alt="image" src="https://github.com/user-attachments/assets/874656d2-760d-4416-ab1d-2de71d53b951" />
  
- Version Display
<img width="756" height="199" alt="image" src="https://github.com/user-attachments/assets/69a42f26-2b5f-46b5-b118-c70c1f791c9f" />

- S3 Buckets & Replication
<img width="763" height="199" alt="image" src="https://github.com/user-attachments/assets/41952118-0ca1-407d-ac96-9788e151dfb2" />
 

## 📄 Project Report
[View Full Report](#)  https://drive.google.com/file/d/17pmd0tfC_tWv5VPDTohCCJqnS-eUEvhz/view?usp=drive_link

## 📌 Key Learnings

- Hands-on experience with AWS cloud services  
- Understanding of IAM roles and secure access  
- Implementation of versioning and replication in S3  
- Deployment of scalable cloud applications  
- Integration of frontend, backend, and cloud storage  

## 👩‍💻 Author
Navya Goyal
