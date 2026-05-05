
# 🔐 Auth & User Management API

A secure and scalable authentication system built using FastAPI.
This project implements real-world backend practices like JWT-based authentication, password hashing, and async database handling.

---

## 🚀 Overview

This API provides core authentication features required in modern applications:

* User registration & login
* Secure password hashing
* JWT-based authentication
* Async database operations using PostgreSQL
* Clean project structure for scalability

---

## 🧱 Tech Stack

* **FastAPI** — high-performance async backend framework
* **PostgreSQL** — relational database
* **SQLAlchemy (Async)** — ORM for database interaction
* **JWT (python-jose)** — authentication mechanism
* **Passlib (bcrypt)** — password hashing
* **Uvicorn** — ASGI server

---

## 📁 Project Structure

```
auth_api/
│
├── app/
│   ├── main.py
│   ├── core/
│   │   ├── config.py
│   │   └── security.py
│   ├── db/
│   │   ├── base.py
│   │   └── session.py
│   ├── models/
│   │   └── user.py
│   ├── schemas/
│   │   └── user.py
│   ├── api/
│   │   └── auth.py
│   └── services/
│       └── auth_service.py
│
├── requirements.txt
└── .env
```

---

## ⚙️ Setup Instructions

### 1. Clone the repository

```bash
git clone <your-repo-link>
cd auth_api
```

---

### 2. Create virtual environment

```bash
python -m venv venv
venv\Scripts\activate   # Windows
```

---

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

If `requirements.txt` is not created yet:

```bash
pip install fastapi uvicorn sqlalchemy asyncpg passlib[bcrypt] python-jose python-dotenv email-validator
```

---

### 4. Configure environment variables

Create a `.env` file:

```
DATABASE_URL=postgresql+asyncpg://postgres:password@localhost/authdb
SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=15
```

---

### 5. Run the server

```bash
python -m uvicorn app.main:app --reload
```

---

## 📌 API Endpoints

### 🔹 Register User

```
POST /auth/register
```

Request:

```json
{
  "email": "test@gmail.com",
  "password": "123456"
}
```

---

### 🔹 Login User

```
POST /auth/login
```

Response:

```json
{
  "access_token": "your_jwt_token"
}
```

---

## 🧪 Testing the API

Open Swagger UI:

👉 [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

You can test all endpoints directly from the browser.

---

## 🔐 Authentication Flow

1. User registers with email & password
2. Password is hashed using bcrypt
3. User logs in
4. Server verifies credentials
5. JWT access token is generated and returned

---

## ⚠️ Current Limitations

* No refresh token mechanism (planned)
* No role-based access control yet
* No rate limiting
* No OAuth integration

---

## 🔮 Upcoming Features

* Refresh token rotation with Redis
* Role-Based Access Control (RBAC)
* OAuth2 (Google & GitHub login)
* Rate limiting & brute-force protection
* Docker-based deployment

---

## 💡 Key Learnings

* Building secure authentication systems
* Working with async FastAPI and SQLAlchemy
* JWT token generation and validation
* Structuring production-ready backend projects

---

## 📄 License

This project is open-source and available under the MIT License.

---
