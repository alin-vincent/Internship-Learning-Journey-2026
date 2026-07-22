# Web Development Internship Portfolio 🚀

Welcome to my internship repository! This project tracks my weekly progress, assignments, and milestones completed during my web development internship. Over the course of 8 weeks, I transitioned from core frontend concepts and raw SQL to building full-stack MVC applications using PHP and Laravel.

## 🛠️ Tech Stack & Tools
* **Frontend:** HTML, CSS, JavaScript (Vanilla)
* **Backend:** PHP (Core), Laravel Framework
* **Database:** MySQL, Eloquent ORM
* **Architecture:** MVC (Model-View-Controller)

---

## 📅 Weekly Task Tracker

### Week 01: Core UI & Basic Operations
* **Task 01:** Profile Card – *Designed a responsive profile component.*
* **Task 02:** Student Registration Form – *Built the UI and validation for student data entry.*
* **Task 03:** Student CRUD System – *Implemented basic Create, Read, Update, and Delete operations.*
* **Task 04:** Student CRUD Enhancement – *Refined the CRUD system with better validation and UI feedback.*

### Week 02: API & Data Display
* **Task 05:** User Directory – *Developed a searchable and filterable directory of users.*
* **Task 06:** Weather Dashboard – *Integrated weather data to display current conditions.*

### Week 03: Database Fundamentals
* **Task 08:** SQL Database Basics – *Designed schemas and set up database tables.*
* **Task 09:** SQL Database Operations – *Wrote core insert, select, update, and delete queries.*
* **Task 10:** SQL JOIN Operations – *Combined data from multiple tables using inner and outer joins.*

### Week 04: Full-Stack PHP Applications
* **Task 11 & 12:** Student Management System – *Built a complete backend using core PHP and MySQL CRUD.*
* **Task 13:** Library Book Issue System – *Engineered a system to track book availability and assignments.*

### Week 05: Introduction to Laravel & MVC
* **Task 14:** Library Book Issue System Enhancement – *Added advanced features and optimizations.*
* **Task 15:** Laravel Basics – *Explored Laravel routing, controllers, and MVC architecture.*
* **Task 16:** Profile Page – *Built a dynamic profile page using Laravel Blade templates.*

### Week 06: Advanced Laravel & Eloquent
* **Task 17:** Database Connection & Eloquent ORM – *Configured Laravel database environments and wrote ORM queries.*
* **Task 18:** Student Registration & CRUD (Laravel) – *Rebuilt the week 1/4 student systems utilizing Laravel's Eloquent and routing.*

### Week 07: Complex System Engineering
* **Task 19:** Student Course & Fee Management System – *Developed relational data structures to link students, courses, and payments.*
* **Task 20:** Student Course & Fee Management System Enhancement – *Polished system logic and reporting capabilities.*

### Week 08: Capstone Application
* **Task 21:** Hospital Appointment Management System – *Designed a comprehensive booking system handling patients, doctors, and time slots.*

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
4. Import the provided `.sql` database file (usually found in the root of the task folder) via phpMyAdmin.
5. Navigate to `http://localhost/your-repo-name/task-folder` in your browser.

### For Laravel Projects (Weeks 5-8)
1. Navigate into the specific Laravel task directory via your terminal.
2. Run `composer install` to install dependencies.
3. Copy the `.env.example` file and rename it to `.env`. Update your database credentials inside this file.
4. Run `php artisan key:generate` to generate the application key.
5. Run `php artisan migrate` to set up the database tables.
6. Start the local development server using `php artisan serve`.
7. Access the application at `http://127.0.0.1:8000`.

---
*Documenting my journey from basic scripting to building scalable MVC web applications.*
