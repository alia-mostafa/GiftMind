# 🎁 GiftMind

> An AI-powered mobile application that helps users discover personalized and meaningful gift recommendations.

## 📱 About The Project

GiftMind is a mobile application developed as our graduation project as part of the **Information Technology Institute (ITI)** program.

The application aims to simplify the gift-selection process by providing personalized recommendations based on the user's preferences, occasion, budget, and other relevant factors.

Our goal was not only to build a functional application, but also to apply real-world software engineering practices by focusing on scalability, maintainability, and clean code.

---

## ✨ Features

- 🔐 User Authentication
- 🎁 Personalized Gift Recommendations
- 🤖 AI-powered Recommendations
- 👤 User Preferences
- 🔎 Gift Discovery
- 💾 Cloud Data Storage
- 📱 Responsive Cross-Platform UI

---

## 🛠️ Tech Stack

### Mobile Development
- Flutter
- Dart

### Architecture & State Management
- Clean Architecture
- BLoC / Cubit
- Dependency Injection
- Feature-based Architecture

### Backend & Services
- Firebase Authentication
- Cloud Firestore
- Firebase Storage
- REST APIs

### Navigation
- GoRouter

### AI
- AI-powered recommendation system

### Development & Collaboration
- Git
- GitHub

---

## 🏗️ Architecture

GiftMind follows **Clean Architecture** principles to maintain a clear separation of concerns and make the application easier to maintain, test, and scale.

The project is organized into feature-based modules with separate layers for:

- Presentation
- Domain
- Data
- Core

---

## 📂 Project Structure

```text
lib/
├── core/
│   ├── constants/
│   ├── errors/
│   ├── network/
│   ├── router/
│   ├── services/
│   └── utils/
│
├── features/
│   ├── auth/
│   ├── home/
│   ├── gifts/
│   ├── recommendations/
│   └── profile/
│
└── main.dart