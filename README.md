# Web Development Internship Portfolio 🚀

Welcome to my internship repository! This project tracks my weekly progress, assignments, and milestones completed during my web development internship. Over the course of 8 weeks, I transitioned from core frontend concepts and raw SQL to building full-stack MVC applications using PHP and Laravel.

## 🛠️ Tech Stack & Tools
* **Frontend:** HTML, CSS, JavaScript
* **Backend:** PHP (Core), Laravel Framework
* **Database:** MySQL, Eloquent ORM
* **Architecture:** MVC (Model-View-Controller)

---

## 📅 Weekly Task Tracker

| Week | Task | Project / Topic |
|---|---|---|
| **01** | Task 01 | Profile Card |
| **01** | Task 02 | Student Registration Form |
| **01** | Task 03 | Student CRUD System |
| **01** | Task 04 | Student CRUD Enhancement |
| **02** | Task 05 | User Directory |
| **02** | Task 06 | Weather Dashboard |
| **03** | Task 08 | SQL Database Basics |
| **03** | Task 09 | SQL Database Operations |
| **03** | Task 10 | SQL JOIN Operations |
| **04** | Task 11 & 12 | Student Management System (PHP + MySQL CRUD) |
| **04** | Task 13 | Library Book Issue System |
| **05** | Task 14 | Library Book Issue System Enhancement |
| **05** | Task 15 | Basics of Laravel & MVC Architecture |
| **05** | Task 16 | Profile Page |
| **06** | Task 17 | Laravel Database Connection and Eloquent ORM queries |
| **06** | Task 18 | Student Registration & CRUD |
| **07** | Task 19 | Student Course & Fee Management System |
| **07** | Task 20 | Student Course & Fee Management System Enhancement |
| **08** | Task 21 | Hospital Appointment Management System |

---

## 🚀 How to Run the Projects Locally

Since this repository contains both raw PHP and Laravel projects, follow the instructions below depending on the specific task.

### Prerequisites
* [XAMPP](https://www.apachefriends.org/) or equivalent for running Apache and MySQL.
* [Composer](https://getcomposer.org/) (Required for Week 05 onwards).

### For Core PHP Projects (Weeks 1-4)
1. Clone the repository to your local machine.
2. Move the project folder into your `htdocs` directory (if using XAMPP).
3. Start the **Apache** and **MySQL** services.
4. Import the provided `.sql` database file via phpMyAdmin.
5. Navigate to `http://localhost/your-repo-name/task-folder` in your browser.

### For Laravel Projects (Weeks 5-8)
1. Navigate into the specific Laravel task directory via your terminal.
2. Run `composer install` to install dependencies.
3. Copy the `.env.example` file and rename it to `.env`. Update your database credentials.
4. Run `php artisan key:generate` to generate the application key.
5. Run `php artisan migrate` to set up the database tables.
6. Start the local development server using `php artisan serve`.
7. Access the application at `http://127.0.0.1:8000`.
