# SenseEase — Autism Sensory Support App

<p align="center">
 <img src="https://img.shields.io/badge/Platform-Android-green?style=for-the-badge&logo=android"/>
 <img src="https://img.shields.io/badge/Language-Kotlin-purple?style=for-the-badge&logo=kotlin"/>
 <img src="https://img.shields.io/badge/Firebase-Auth%20%2B%20Firestore-orange?style=for-the-badge&logo=firebase"/>
 <img src="https://img.shields.io/badge/Architecture-Hybrid-blue?style=for-the-badge"/>
</p>

<p align="center">
 <b>"Calm your senses, your way"</b><br/>
 A mobile application to help individuals with Autism Spectrum Disorder (ASD) manage sensory overload and emotional distress.
</p>

---

## About SenseEase

SenseEase is a **hybrid Android application** built for individuals with Autism Spectrum Disorder (ASD). Many people with ASD experience sensory overload from sounds, lights, textures, and environments. SenseEase acts as a **digital sensory companion** that helps users understand their sensory profile, regulate emotions, and find calm through personalized content.

> Built as part of Bachelor of Engineering in Information Science — VTU, 2026-2027

---

## Features

### Authentication
- Firebase Email/Password Registration & Login
- Auto-login with session persistence
- Secure logout with confirmation dialog

### Sensory Profiling
- 8-question sensory questionnaire
- Scores across 4 categories: Sound, Visual, Touch, Environment
- Personalized sensory profile generation
- Profile saved to Firebase Firestore

### Emotion Support Chatbot
- 6 emotion quick-select buttons ()
- Keyword-based emotion detection
- Scripted calming responses per emotion
- Content suggestions based on emotion

### Content Library
- Calming videos (ocean, forest, meditation)
- Animated Box Breathing exercise
- 6 calming sounds (rain, ocean, white noise, forest, fireplace, piano)
- Calming activities (journaling, drawing, 5-4-3-2-1 grounding)

### System Features
- Internet connectivity check with AlertDialog
- Offline mode support
- Native share functionality (Implicit Intent)
- Back navigation control within WebView

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Kotlin |
| IDE | Android Studio Dolphin |
| UI | XML Layouts + HTML/CSS/JavaScript |
| Architecture | Hybrid (Native + WebView) |
| Authentication | Firebase Auth |
| Database | Firebase Firestore |
| Animations | Android AnimationUtils |
| Min SDK | API 25 (Android 7.1) |
| Target SDK | API 33 (Android 13) |

---

## Project Structure

```
SenseEase/
 app/src/main/
 java/com/senseease/app/
 SplashActivity.kt # Splash + auto login check
 LoginActivity.kt # Firebase login
 RegisterActivity.kt # Firebase registration
 MainActivity.kt # WebView host + logout
 assets/
 index.html # Home page
 questionnaire.html # Sensory quiz
 chatbot.html # Emotion chatbot
 content.html # Media library
 res/
 layout/ # XML layouts
 anim/ # Animations (fade, slide)
 drawable/ # Shapes, backgrounds
 AndroidManifest.xml
 build.gradle
```

---

## App Flow

```
Splash Screen
 ↓
Already logged in? Yes→ Home Screen
 ↓ No
Login Screen ←→ Register Screen
 ↓
Home Screen
 ↓

 Sensory Emotion Content 
 Quiz Chatbot Library 

```

---

## Screenshots

<img width="269" height="479" alt="Screenshot 2026-05-22 143034" src="https://github.com/user-attachments/assets/c29156df-94df-46f0-8b3a-ed8b70bc3090" />
<img width="354" height="639" alt="Screenshot 2026-05-22 143100" src="https://github.com/user-attachments/assets/dbdc4c11-76a4-4b62-8326-74e2ce5bab8a" />
<img width="1080" height="2309" alt="image" src="https://github.com/user-attachments/assets/369cf5c7-8faf-4cb3-94e3-72dae3f084cf" />
<img width="1080" height="2153" alt="image" src="https://github.com/user-attachments/assets/19ea1474-e960-485b-b5fa-39cf1077d605" />





| Splash | Login | Home | Quiz |
|--------|-------|------|------|
| ![splash]() | ![login]() | ![home]() | ![quiz]() |

---

## Research Basis

SenseEase is backed by peer-reviewed research:

1. **"Mobile Application to Identify and Recognize Emotions for Children with Autism"** — Frontiers in Child & Adolescent Psychiatry, 2023 — confirms mobile apps help ASD children express and recognize emotions.

2. **"A Survey on Autism Care, Diagnosis, and Intervention Based on Mobile Apps"** — MDPI Sensors, 2023 — confirms sensory regulation and emotion support are the most needed features in ASD apps.

---

## Getting Started

### Prerequisites
- Android Studio Dolphin or higher
- JDK 8
- Firebase account

### Setup

1. **Clone the repository**
```bash
git clone https://github.com/palak12-30/senseease-autism-app.git
```

2. **Open in Android Studio**
```
File → Open → Select the cloned folder
```

3. **Add Firebase Configuration**
- Go to [Firebase Console](https://console.firebase.google.com)
- Create a project named `SenseEase`
- Download `google-services.json`
- Place it in the `app/` folder

4. **Enable Firebase Services**
- Authentication → Email/Password
- Firestore Database → Start in test mode

5. **Build and Run**
```
Click Run in Android Studio
```

---

## Developer

**Palak**

---

## Future Scope

- [ ] AAC Communication Board for non-verbal users
- [ ] Visual Schedule feature
- [ ] AI-powered emotion detection (NLP)
- [ ] Parent dashboard
- [ ] Multi-language support
- [ ] Daily calming reminders

---

## License

This project is built for academic purposes under VTU curriculum.

---

<p align="center">Made with for individuals with ASD</p>
