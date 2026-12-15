# Enskill – E-Learning Platform

## 📌 Project Overview

**Enskill** is a web-based e-learning platform designed to provide users with an interactive and user-friendly learning experience. The platform features a personalized learning dashboard where users can access their enrolled courses, explore recommended courses, and navigate through different learning sections.

The project aims to create a simple and accessible platform that encourages continuous learning and skill development.

## ✨ Features

- **Landing Page:** A welcoming homepage introducing the platform and its learning objectives.
- **User Login:** A login interface for accessing the learning dashboard.
- **Guest Access:** Allows users to explore the dashboard without logging in.
- **Personalized Dashboard:** Displays a welcome message and learning-related content.
- **Continue Learning:** Displays enrolled courses along with their learning progress.
- **Course Recommendations:** Explore additional courses based on different learning categories.
- **Image Carousel:** Highlights featured learning programs through an automatic image slider.
- **Course Navigation:** Navigate to individual course pages from the dashboard.
- **Responsive UI:** User interface designed using Tailwind CSS.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Webpage structure |
| CSS3 | Styling |
| Tailwind CSS | UI design and responsive styling |
| JavaScript | Client-side functionality |
| Node.js | Backend runtime environment |
| Express.js | Server-side framework |
| Handlebars (HBS) | Dynamic HTML templating |
| Font Awesome | Icons |

## 📂 Project Structure

```text
athmathon/
│
├── bin/
│   └── www
│
├── public/
│   ├── images/
│   ├── javascripts/
│   │   └── script.js
│   └── stylesheets/
│       └── style.css
│
├── routes/
│   └── index.js
│
├── views/
│   ├── layouts/
│   │   └── layout.hbs
│   ├── partials/
│   │   └── header.hbs
│   ├── index.hbs
│   ├── login.hbs
│   ├── home.hbs
│   ├── courses.hbs
│   └── error.hbs
│
├── app.js
├── input.css
├── package.json
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have the following installed:

- [Node.js](https://nodejs.org/)
- npm (Node Package Manager)
- Git

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd athmathon
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Start the Application

```bash
npm start
```

### 5. Open in Browser

Visit:

```text
http://localhost:3000
```

The application should now be running locally.

## 🧭 Application Routes

| Route | Description |
|---|---|
| `/` | Landing page |
| `/login` | User login page |
| `/home` | Learning dashboard |
| `/course` | Course page |

## 🎯 Project Objective

The main objective of Enskill is to provide a centralized learning environment where users can discover educational content, monitor their learning progress, and explore opportunities to develop new skills.

The platform focuses on simplifying course discovery and providing an engaging dashboard experience.

## 🚀 Future Enhancements

- User registration and secure authentication.
- Database integration for storing user information.
- Dynamic course management.
- Video-based course learning.
- Interactive quizzes and assessments.
- Course enrollment and completion tracking.
- User profile management.
- Job and internship opportunities.
- Admin dashboard for managing courses and users.

## 👨‍💻 Contributors

Developed as a collaborative project.

---

**Enskill – From Beginner to Job-Ready.**
