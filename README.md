# Adaptive-IQ-Assessment-System
Features
🔐 User Registration and Login Authentication
👤 User Profile Management
🧠 Adaptive IQ Question Generation
📈 Dynamic Difficulty Adjustment
🎯 Multiple Difficulty Levels (Easy, Medium, Hard)
📊 Score Tracking and Performance Evaluation
📋 Dashboard for Assessment Overview
💾 MongoDB Database Integration
🔄 RESTful API Communication
⚡ Responsive User Interface
📚 Question Management System
🛠️ Tech Stack
Frontend
React.js
React Router DOM
Axios
CSS
Backend
Node.js
Express.js
Database
MongoDB
Mongoose
Tools & Technologies
JavaScript (ES6+)
REST APIs
Git & GitHub
npm
📂 Project Structure
adaptive-iq-assessment/
│
├── client/
│   ├── public/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Login.js
│   │   │   ├── Dashboard.js
│   │   │   ├── Game.js
│   │   │   └── Profile.js
│   │   │
│   │   ├── components/
│   │   ├── App.js
│   │   └── index.js
│   │
│   └── package.json
│
├── server/
│   ├── models/
│   │   ├── User.js
│   │   ├── Question.js
│   │   └── GameSession.js
│   │
│   ├── routes/
│   │   ├── auth.js
│   │   ├── game.js
│   │   ├── questions.js
│   │   └── iq.js
│   │
│   ├── utils/
│   ├── server.js
│   └── package.json
│
└── README.md
🎯 Project Objectives
Develop an intelligent online IQ assessment platform.
Provide adaptive testing based on user performance.
Improve user engagement through dynamic difficulty levels.
Store and analyze assessment results.
Deliver a seamless full-stack web experience.
⚙️ How the System Works
Step 1: User Authentication
Users register and create an account.
Existing users can log in securely.
Step 2: Start Assessment
Users select an IQ assessment.
Questions are generated and displayed.
Step 3: Adaptive Testing
Correct answers increase difficulty.
Incorrect answers reduce or maintain difficulty.
The assessment adapts to the user's skill level.
Step 4: Score Evaluation
Responses are evaluated.
Scores are calculated automatically.
Step 5: Result Storage
Assessment results are stored in MongoDB.
User performance can be viewed later.
