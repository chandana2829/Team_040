# Team_040
Real time Emergency Response System Based on MCP

# 🚑 Real-Time Emergency Response System using MCP

## 📌 Project Overview
The Real-Time Emergency Response System is an intelligent healthcare support system built using MCP (Model Context Protocol). It helps users analyze their health condition based on symptoms and provides appropriate actions depending on severity levels.

The system is designed to reduce response time during emergencies and provide continuous health monitoring and assistance.

---

## 🎯 Problem Statement
In emergency situations, people often fail to communicate their health condition quickly. Existing systems require manual steps and do not provide intelligent guidance based on symptoms or severity.

Our solution provides:
- Instant response
- Smart symptom analysis
- Automated alerts
- Continuous health monitoring

---

## 🚀 Proposed Solution
We developed a system where users can:
1. Register and store basic health information (age, medical history, etc.)
2. Select multiple symptoms
3. Get responses based on severity levels:
   - Low
   - Medium
   - High

The system uses MCP principles to:
- Process user input
- Analyze context
- Execute appropriate actions

---

## ⚙️ Core Features

### 🔐 User Profile Management
- User login/signup
- Stores personal and medical history (BP, diabetes, heart issues, etc.)

---

### 🧠 Symptom Analysis System
- Multiple symptoms selection
- Intelligent severity classification:
  - 🟢 Low
  - 🟡 Medium
  - 🔴 High

---

### 🟢 Low Severity (Basic Care)
- Personalized suggestions:
  - Rest well
  - Reduce screen time
  - Hydration tips
- Lifestyle recommendations

---

### 🟡 Medium Severity (Guided Care)
- Precautionary advice
- AI Doctor Chatbot guidance
- Suggested medicines
- Home remedies
- Personalized diet plans (with preparation guidance)
- Tablet reminders
- Separate UI sections for:
  - Suggestions
  - Medicines
  - Diet
  - Remedies

---

### 🔴 High Severity (Emergency Response)
- Immediate alert system:
  1. Family members
  2. Friends
  3. Emergency services (112)

- Live location sharing
- Automatic escalation if no response
- Hospital admission notification to contacts

---

### 🚨 Emergency Quick Button
- One-click emergency trigger
- Skips symptom entry
- Sends immediate alerts + location

---

### 🤖 AI Doctor Chatbot
- Available for:
  - Medium cases
  - High-risk follow-ups
- Features:
  - Prescription understanding
  - Daily health monitoring
  - Personalized advice

---

### 📊 Health Tracking Dashboard
- Daily/weekly progress tracking
- Graph visualization:
  - 🟢 Green → improving health
  - 🔴 Red → worsening condition

---

## 🧩 MCP Implementation
Our system follows MCP architecture:

- **Input Layer** → User symptoms, voice input (planned)
- **Context Layer** → Health history + current condition
- **Execution Layer** → Suggestions, alerts, chatbot, notifications

This ensures intelligent decision-making and faster response.

---

## 🛠️ Technologies Used
- Frontend: HTML, CSS, JavaScript
- Backend: PHP, MySQL
- APIs: Geolocation API
- Future Scope: Voice recognition, AI chatbot integration

---

## 📷 Screenshots
(Add your screenshots here)

Example:
![Login Page](screenshots/login.png)
![Dashboard](screenshots/dashboard.png)
![Emergency Alert](screenshots/alert.png)

---

## 🔗 How to Run
1. Download the project
2. Install WAMP/XAMPP server
3. Place project in `htdocs`
4. Start Apache & MySQL
5. Open in browser:
