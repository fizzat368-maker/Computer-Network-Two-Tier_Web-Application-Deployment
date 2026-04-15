# Two-Tier Web Application Deployment

## Name: Fizza Tahir

---

## 🔹 Project Overview
This project demonstrates the design and deployment of a two-tier web application with a clear separation between frontend and backend components.

---

## 🔹 Part 1 – Application Development
- Frontend developed using HTML, CSS, and JavaScript  
- Example: Student Registration / Login Form  
- Backend database using MySQL / PostgreSQL / SQLite  
- Data stored and retrieved from the frontend  

---

## 🔹 Part 2 – Deployment on Virtual Machines

### VM1: Frontend Server
- Hosted using Apache / Nginx / Node.js  
- HTTPS enabled using SSL certificate  
- Accessible securely via browser  

### VM2: Backend Server
- Database server (MySQL/PostgreSQL)  
- Accepts connections only from frontend VM  

---

## 🔹 Firewall / WAF Configuration

### Frontend Server:
- Allow HTTPS (Port 443)
- Allow SSH (Port 22 - optional)
- Block all other traffic  

### Backend Server:
- Allow database port (e.g., 3306) only from frontend IP  
- Allow SSH (optional)  
- Deny all other traffic  

---

## 🔹 Part 3 – Docker Deployment

### Frontend Container:
- Served using Nginx  

### Backend Container:
- MySQL / PostgreSQL container  

### Networking:
- Custom Docker network created  
- Communication via service names  

### Optional:
- docker-compose used for orchestration  

---

## 🔹 Tools & Technologies
- HTML, CSS, JavaScript  
- MySQL / PostgreSQL  
- Virtual Machines  
- UFW Firewall  
- Docker  

---

## 🔹 Files Included
- Project Documentation (PDF)
