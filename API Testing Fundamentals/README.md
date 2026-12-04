# API Testing & CRUD Operations Practice

This repository documents my hands-on practice with RESTful API testing and authentication flows using Postman. 

To simulate a real-world testing environment, I generated a custom backend API using AI (`bolt.new`) featuring user authentication and standard resource modules. This allowed me to test CRUD operations, inspect HTTP fundamentals, and explore AI-assisted test automation.

---

## 🎯 Objectives & Concepts Covered

* **Custom API Setup:** Generated mock endpoints for user registration, login, and core resource management to practice against a live environment.
* **CRUD Operations:** Executed and verified standard HTTP methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
* **Authentication & Authorization:** Implemented and tested multiple auth mechanisms:
  * Basic Auth
  * Bearer Tokens
  * JSON Web Tokens (JWT)
* **HTTP Fundamentals:** Analyzed request/response headers, payload structures, and HTTP status codes (`200 OK`, `201 Created`, `400 Bad Request`, `401 Unauthorized`, `404 Not Found`, etc.).
* **AI-Assisted Test Scripting:** Generated automated validation scripts for response times, status codes, and body assertions using **Postman Postbot** and external AI tools rather than writing JavaScript from scratch.

---

## 🛠️ Tech Stack & Tools

* **API Client:** Postman
* **Test Automation:** Postman Postbot / AI Chatbots


---

## 📸 Screenshots & Execution Proof



### 1. Authentication (Register & Login / Token Generation)
### 2. GET Request (Retrieving Data)
### 3. POST Request (Creating Records)
### 4. PUT / PATCH Request (Updating Records)
### 5. DELETE Request & Status Code Validation
### 6. Postbot / AI-Generated Test Scripts

---

## 📝 Key Takeaways

* Gained practical experience troubleshooting `401` and `403` errors by properly configuring `Authorization` headers and passing dynamic JWT tokens between requests.
* Understood the practical difference between `PUT` (full resource replacement) and `PATCH` (partial resource updates).
* Learned how to leverage AI tools like Postbot to rapidly build test assertions and validate API responses without deep JavaScript knowledge.
