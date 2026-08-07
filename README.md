# Nexforge-AI-Powered-Developer-Workspace-(ongoing)-
# 🚀 NexForge

> An AI-assisted full-stack developer workspace that combines project management, code editing, and intelligent code assistance into a single platform.

![License](https://img.shields.io/badge/license-MIT-blue)
![Status](https://img.shields.io/badge/status-In%20Development-orange)
![React](https://img.shields.io/badge/React-19-blue)
![Node.js](https://img.shields.io/badge/Node.js-Express-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-blue)
![Gemini API](https://img.shields.io/badge/AI-Gemini-orange)

---

# 📖 Overview

Developers frequently switch between multiple tools while coding:

- IDEs for writing code
- Documentation for learning APIs
- AI assistants for debugging
- Project management tools for organizing work

This constant context switching interrupts productivity and learning.

**NexForge** is designed to bring these workflows together into a single web application where developers can:

- Manage projects
- Write and organize code
- Receive AI-powered explanations
- Review code quality
- Learn while building

The objective is to simplify the development workflow while helping developers understand code rather than simply generating it.

---

# 🎯 Problem Statement

Developers—especially students and beginners—often struggle with:

- Constantly switching between coding tools
- Understanding unfamiliar code
- Identifying logical mistakes
- Organizing multiple development projects
- Receiving contextual guidance while coding

These interruptions reduce productivity and make learning less efficient.

NexForge addresses these challenges by integrating project management, AI-assisted code understanding, and development workflows into one platform.

---

# ✨ Features

## Authentication

- Secure user registration
- Login & logout
- JWT authentication
- Password hashing
- Protected routes

---

## Project Management

- Create projects
- Edit projects
- Delete projects
- Organize project files
- Manage folders

---

## File Workspace

- Browser-based code editor
- Syntax highlighting
- Auto-save
- File explorer
- Multiple language support

---

## AI Assistant

Powered by **Google Gemini API**

Capabilities include:

- Code explanation
- Bug detection
- Code review
- Optimization suggestions
- Algorithm complexity explanation
- Beginner-friendly learning assistance

---

## Dashboard

- Project statistics
- Recent projects
- Activity tracking
- User profile

---

# 🏗️ System Architecture

```
                Frontend (React + TypeScript)
                           │
                           │ REST APIs
                           ▼
               Backend (Node.js + Express)
                           │
      ┌────────────────────┴────────────────────┐
      │                                         │
      ▼                                         ▼
 PostgreSQL Database                    Google Gemini API
```

---

# 🛠️ Tech Stack

## Frontend

- React.js
- TypeScript
- Tailwind CSS
- React Router
- Axios

---

## Backend

- Node.js
- Express.js
- JWT Authentication
- bcrypt
- Prisma ORM

---

## Database

- PostgreSQL

---

## AI

- Google Gemini API

---

## Tools

- Git
- GitHub
- VS Code
- Postman

---

# 📂 Project Structure

```
NexForge
│
├── client
│   ├── src
│   ├── components
│   ├── pages
│   ├── hooks
│   ├── services
│   └── assets
│
├── server
│   ├── controllers
│   ├── routes
│   ├── middleware
│   ├── prisma
│   ├── services
│   ├── utils
│   └── config
│
├── README.md
└── package.json
```

---

# 🚀 Planned Workflow

```
User Login
      │
      ▼
Dashboard
      │
      ▼
Open Project
      │
      ▼
Create/Edit Files
      │
      ▼
Ask AI
      │
      ▼
Receive Explanation
      │
      ▼
Improve Code
```

---

# 🔒 Security

- JWT Authentication
- Password Hashing (bcrypt)
- Protected API Routes
- Input Validation
- Error Handling
- Environment Variables

---

# 📈 Future Enhancements

- AI Chat
- GitHub Integration
- Dark/Light Theme
- Collaborative Editing
- Real-time Collaboration
- AI-generated Documentation
- AI Test Case Generator
- Deployment Support
- Docker
- CI/CD Pipeline

---

# 🎯 Learning Objectives

This project is being built to strengthen practical knowledge of:

- Full-stack Development
- REST API Design
- Authentication
- Database Design
- AI Integration
- Clean Architecture
- Software Engineering Best Practices

---

# 📸 Screenshots

Coming Soon

---

# ⚙️ Installation

Clone the repository

```bash
git clone https://github.com/RitikaSaha14/nexforge.git
```

Move into the project

```bash
cd nexforge
```

Install dependencies

```bash
npm install
```

Start frontend

```bash
cd client
npm run dev
```

Start backend

```bash
cd server
npm run dev
```

---

# 🌱 Project Status

🚧 Currently under active development.

Core modules are being implemented incrementally following modern software engineering practices.

---

# 🤝 Contributing

Contributions, ideas, and suggestions are welcome.

Feel free to fork the repository and open a Pull Request.

---

# 👩‍💻 Author

**Ritika Saha**

GitHub:
https://github.com/RitikaSaha14

LinkedIn:
https://linkedin.com/in/ritika-saha-b87975202

---

# ⭐ If you found this project interesting

Please consider giving it a ⭐ on GitHub.
