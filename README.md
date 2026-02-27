# CCL_LAB5
Cloud Computing Lab 5
# Assignment 2 – DynamoDB CRUD using Wagtail Bakery (EC2 Deployment)

## Student: Kirti  
## Course: Cloud Computing Lab  
## Database Used: AWS DynamoDB (NoSQL)  
## Deployment: AWS EC2  

---

# 📌 Project Overview

This project demonstrates complete **CRUD (Create, Read, Update, Delete)** operations using **AWS DynamoDB** integrated with a **Wagtail Bakery Django application** deployed on an EC2 instance.

This assignment follows the rule:
- Lab 4 used **RDS**
- Assignment 2 uses **DynamoDB (NoSQL)**

All DynamoDB access is performed securely using an **IAM Role attached to EC2** (no AWS keys stored in code).

---

# 🏗️ Architecture

Client (Postman / Browser)  
        ↓  
EC2 Instance (Django + Wagtail App)  
        ↓  
AWS DynamoDB  

---

# 🗄️ DynamoDB Table Details

- **Table Name:** lab5-dynamo-table  
- **Primary Key:** userId (String)

## Attributes Used (5 Datatypes Required)

| Attribute | Type | DynamoDB Type |
|------------|------|---------------|
| userId     | String | S |
| name       | String | S |
| age        | Number | N |
| isActive   | Boolean | BOOL |
| skills     | List | L |
| address    | Map | M |

✔ Requirement satisfied: 5 different DynamoDB datatypes used.

---

# ⚙️ Setup Instructions (EC2)

1. SSH into EC2:

```bash
ssh -i your-key.pem ubuntu@<EC2-Public-IP>
```

2. Activate virtual environment:

```bash
source venv/bin/activate
```

3. Install dependencies:

```bash
pip3 install -r requirements.txt
```

4. Run Django server:

```bash
python3 manage.py runserver 0.0.0.0:8000
```

Application runs on:

```
http://<EC2-Public-IP>:8000/
```

---

# 🔐 Security Configuration

- DynamoDB access via **IAM Role attached to EC2**
- No hardcoded AWS credentials
- Security Group allows inbound port 8000 for testing

---

# 🌐 API Endpoints

Base URL:

```
http://<EC2-Public-IP>:8000/dynamo/
```

---

# ✅ CRUD Operations

## 1️⃣ CREATE (POST)

URL:
```
/dynamo/create/
```

Body (JSON):

```json
{
  "userId": "101",
  "name": "Kirti",
  "age": 21,
  "isActive": true,
  "skills": ["AWS", "Python"],
  "address": {
    "city": "Mumbai",
    "pin": 401303
  }
}
```

Response:
```json
{"message": "User created successfully"}
```

---

## 2️⃣ READ (GET)

URL:
```
/dynamo/read/101/
```

Response:
```json
{
  "userId": "101",
  "name": "Kirti",
  "age": 21,
  "isActive": true,
  "skills": ["AWS", "Python"],
  "address": {
    "city": "Mumbai",
    "pin": 401303
  }
}
```

---

## 3️⃣ UPDATE (PUT)

URL:
```
/dynamo/update/101/
```

Body:

```json
{
  "age": 22,
  "skills": ["AWS", "Python", "Django"]
}
```

Response:
```json
{"message": "User updated successfully"}
```

---

## 4️⃣ DELETE (DELETE)

URL:
```
/dynamo/delete/101/
```

Response:
```json
{"message": "User deleted successfully"}
```

---

# 🧪 Testing

All CRUD operations were tested using **Postman**.

Evidence includes:
- Successful CREATE
- Successful READ
- Successful UPDATE
- Successful DELETE
- DynamoDB console showing table and items

---

# 📁 Repository Structure

```
bakerydemo/
├── bakerydemo/
├── dynamo_crud/
├── manage.py
├── requirements.txt
├── README.md
└── evidence/
    ├── create.png
    ├── read.png
    ├── update.png
    ├── delete.png
    └── dynamodb-table.png
```

---

# 📸 Evidence Included

- EC2 application running
- DynamoDB table deployed
- CRUD Postman screenshots
- Proof of 5 datatypes

---

# 🎯 Assignment Requirements Completed

✔ Opposite DB used (DynamoDB instead of RDS)  
✔ EC2 deployed application  
✔ All CRUD operations implemented  
✔ 5 DynamoDB datatypes used  
✔ IAM Role security implemented  
✔ Evidence captured  
✔ GitHub repository created  

---

# ✅ Conclusion

The application successfully demonstrates complete CRUD functionality using AWS DynamoDB integrated with a Django Wagtail application deployed on EC2. All assignment requirements have been fulfilled.
