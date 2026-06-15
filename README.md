# Adaptive Study OS

A full-stack productivity and coding analytics platform designed to help students improve study consistency, track coding practice, and manage learning activities from a single application.

## Overview

Adaptive Study OS enables users to:

- Track LeetCode submissions in real time.
- Monitor coding consistency and submission history.
- Manage study tasks and daily goals.
- Analyze productivity patterns and learning progress.
- Access centralized learning insights through a mobile dashboard.

## Features

### Real-Time LeetCode Tracking
- Chrome Extension for automatic submission tracking.
- Dynamic DOM monitoring and event-driven detection.
- Real-time synchronization with the backend.

### Productivity Analytics
- Coding consistency tracking.
- Submission history and problem-solving insights.
- Productivity trends and learning analytics.

### Study Management
- Create and manage study tasks.
- Daily planning and progress monitoring.
- Centralized dashboard for learning activities.

### Cloud Synchronization
- Event-driven backend architecture.
- Real-time data synchronization across devices.

## System Architecture

```text
Chrome Extension
        ↓
Spring Boot REST APIs
        ↓
      MySQL
        ↓
React Native Mobile App
```

## Technology Stack

### Backend
- Java
- Spring Boot
- REST APIs
- JPA/Hibernate

### Frontend
- React Native
- JavaScript

### Database
- MySQL

### Browser Extension
- Chrome Extension (Manifest V3)

### Tools and Platforms
- Git
- GitHub
- Docker
- Railway
- Postman

## Project Structure

```text
Mini-Project
│
├── backend/
│   └── Spring Boot Application
│
├── frontend/
│   └── React Native Application
│
└── extension/
    └── Chrome Extension
```

## Installation

### Clone the Repository

```bash
git clone https://github.com/arunachalam6281/Mini-Project.git
cd Mini-Project
```

## Backend Setup

```bash
cd backend
mvn clean install
mvn spring-boot:run
```

The backend runs on:

```text
http://localhost:8080
```

## Frontend Setup

```bash
cd frontend/ToDoApp
npm install
npx expo start
```

## Chrome Extension Setup

1. Open Google Chrome.
2. Navigate to:

```text
chrome://extensions/
```

3. Enable **Developer Mode**.
4. Click **Load unpacked**.
5. Select the `extension` folder.

## Screenshots

Include screenshots of:

- Dashboard
- Study Tasks
- Productivity Analytics
- Chrome Extension
- Mobile Application

Example:

```markdown
![Dashboard](images/dashboard.png)
```

## Key Highlights

- Full-Stack Application Development
- Event-Driven Architecture
- Real-Time Activity Tracking
- REST API Development
- Mobile Application Development
- Productivity Analytics Platform

## Future Enhancements

- AI-based study recommendations
- Gamification and streak tracking
- Personalized learning insights
- Multi-platform support
- Push notifications and reminders

## Author

**R R Arunachalam**

LinkedIn: https://www.linkedin.com/in/arunachalam-ramalingam-9321b82a1/

GitHub: https://github.com/arunachalam6281

Email: arunachalam6281@gmail.com

## License

This project is developed for educational and learning purposes.
