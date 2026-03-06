# 🚀 Django Fundamentals & Blog Application

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Django](https://img.shields.io/badge/django-%23092E20.svg?style=for-the-badge&logo=django&logoColor=white)
![HTML5](https://img.shields.io/badge/html5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/css3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)

## 📌 About The Project
This repository is a complete hands-on implementation of Core Django concepts. It covers everything from basic project setup and MVT (Model-View-Template) architecture to user authentication, Django forms, and finally building a fully functional dynamic **Blog Application**. 

This project serves as a comprehensive guide/reference for building scalable web applications using the Django web framework.

## 🛠️ Key Features & Concepts Implemented

### 1. Core Web Fundamentals
- **MVT Architecture:** Proper separation of Models, Views, and Templates.
- **URL Routing & Views:** Request/Response handling, Dynamic URLs with slugs.
- **Static Files:** Configuration and rendering of custom CSS files.
- **Templates & DTL:** Using Django Template Language (variables, filters, loops, conditional rendering).

### 2. User Authentication System
- Custom User Registration using `UserCreationForm`.
- Login & Logout functionality using Django's built-in `LoginView` and `LogoutView`.
- Password validation and secure session handling.

### 3. Forms & Data Handling
- **Standard Forms:** Built a Contact Us form with success/error message notifications.
- **ModelForms:** Built a Product creation system that directly interacts with the database to save new entries.

### 4. 📝 Blog Application (Mini-Project)
- Custom `Post` model with fields for Title, Slug, Author (ForeignKey to User), Content, Timestamps, and Status (Draft/Published).
- **Admin Panel Integration:** Customized the Django admin dashboard to manage posts, auto-populate slugs, and filter by status.
- **List View:** Displays all published blog posts ordered by date.
- **Detail View:** Dynamic URL routing (`/blog/<slug>/`) to view full post content.

---

## 💻 Tech Stack
* **Backend:** Python, Django 5.x
* **Frontend:** HTML5, Custom CSS
* **Database:** SQLite3 (Default Django DB)

---

## 🚀 Getting Started (Run Locally)

Follow these steps to set up the project on your local machine.

### Prerequisites
Make sure you have Python installed (preferably Python 3.8+).

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
