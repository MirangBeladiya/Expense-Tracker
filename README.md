#  💰 Expense Tracker
<p align="center"> <img src="https://img.shields.io/badge/Frontend-Thymeleaf-blue?style=for-the-badge&logo=thymeleaf" /> <img src="https://img.shields.io/badge/Backend-SpringBoot-brightgreen?style=for-the-badge&logo=springboot" /> <img src="https://img.shields.io/badge/Database-MySQL-green?style=for-the-badge&logo=mysql" /> <img src="https://img.shields.io/badge/Status-%20Developed-success?style=for-the-badge&logo=progress" /> <img src="https://img.shields.io/badge/License-MIT-purple?style=for-the-badge" /> </p>

A smart and intuitive platform to manage your daily income, expenses, and financial health.

---

### 🚀 Overview

Expense Tracker is a full-stack web application designed to help users efficiently manage and monitor their financial transactions.

It allows users to:

💵 Record income and expenses

🧾 View detailed reports

✏️ Update or delete past transactions

📊 Track daily, weekly, and monthly spending trends

--

### 🏠 Home Page Preview

<details> <summary><strong>📘 Key Features</strong> (click to expand)</summary>

💡 Core Functionalities

➕ Add Transactions – Easily log your income and expenses

✏️ Edit & Delete – Modify or remove existing transactions

📅 Reports – View transactions filtered by date, week, or month

📊 Expense Summary – Visual overview of spending and income

📱 Responsive UI – Mobile-friendly Bootstrap interface

🔍 Transaction History – Search and sort your entries quickly

</details>

--

### ⚙️ Tech Stack

| Layer         | Technologies Used                                  |
|---------------|----------------------------------------------------|
| 🖼️ Frontend    | Thymeleaf, HTML5, CSS3, Bootstrap 5               |
| ⚙️ Backend     | Java, Spring Boot, Spring MVC, Spring Data JPA    |
| 🛢️ Database    | MySQL / PostgreSQL                                |
| 🧪 Tools       | Maven,Postman, Git, IntelliJ IDEA, VS Code        |

---
<details> <summary><strong>📥 Installation Guide</strong> (click to expand)</summary>

🧰 Prerequisites

☕ Java 11 or higher

🧱 Maven

🖥️ IDE (IntelliJ IDEA, Eclipse, or VS Code)

🗄️ MySQL installed and running


### 🔧 Steps to Run the Project

1️⃣ Clone the Repository

git clone https://github.com/richard9004/Expense-Tracker.git
cd Expense-Tracker


2️⃣ Configure the Database

Edit application.properties file:

spring.datasource.url=jdbc:mysql://localhost:3306/expense_tracker
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update


3️⃣ Build the Project

mvn clean install


4️⃣ Run the Application

mvn spring-boot:run


The app will be available at: http://localhost:8080

</details>

---

### 💻 How to Use

Once the application is up and running:

➕ Add a new transaction (income or expense).

✏️ Edit/Delete any transaction as needed.

📆 View reports by daily, weekly, or monthly filters.

📈 Analyze spending patterns through summaries and statistics.

--

### 📊 Dashboard Highlights

Feature	Description

💰 Income Tracking	Keep records of your earnings

💸 Expense Management	Track and categorize expenses

📅 Date Filters	Analyze by day, week, or month

📈 Reports	Visual insights into your spending

🧾 Transaction List	Full CRUD functionality

📄 License

This project is licensed under the MIT License © 2025

“Track your spending, control your future.”

--

### 🤝 Contributions

We welcome all contributions — ideas, documentation, or code improvements.

To contribute:

Fork this repository

Create a feature branch

Commit & push your changes

Submit a Pull Request

Let’s build financial awareness together! 🚀
