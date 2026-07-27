# 🔐 SecureShield

SecureShield is an Android application designed to protect sensitive media files during emergency situations. The application provides both manual and panic-triggered encryption, allowing users to secure their private files quickly and efficiently.

Developed as a 3rd Year Computer Science & Engineering project, SecureShield combines Android development, Firebase Authentication, background services, and device sensors to provide an additional layer of privacy and security.

---

## 📱 Features

- 🔐 Manual file encryption
- 📳 Panic mode with shake detection
- 🔒 Secure PIN authentication
- 👤 Firebase Authentication
- 📂 File recovery (decryption)
- ⚙️ Background monitoring service
- 🚀 Auto-start service after device reboot
- 📱 Simple and user-friendly interface

---

## 🛠 Tech Stack

- **Language:** Java
- **UI:** XML
- **Platform:** Android
- **Authentication:** Firebase Authentication
- **Database:** Firebase
- **IDE:** Android Studio
- **Build Tool:** Gradle

---

## 🏗 Project Architecture

```
User
   │
   ▼
Authentication
   │
   ▼
Dashboard
   ├────────► Manual Encryption
   ├────────► Recovery
   └────────► Shake Detection Service
                    │
                    ▼
            Automatic Encryption
```

---

## 📂 Project Structure

```
app/
├── activities/
├── adapters/
├── models/
├── services/
├── utils/
├── receivers/
└── res/
```

---

## 🚀 Getting Started

### Requirements

- Android Studio
- Android SDK 24 or higher
- Gradle
- Firebase Project

### Installation

1. Clone the repository

```bash
git clone https://github.com/Sahabi80/SecureShield.git
```

2. Open the project in Android Studio.

3. Sync Gradle.

4. Configure Firebase.

5. Run the application on an Android device or emulator.

---

## 📸 Screenshots

> Screenshots will be added soon.

- Login Screen
- Dashboard
- Encryption Process
- Recovery Screen
- Panic Mode

---

## 🎯 Motivation

Smartphones often contain sensitive personal information. During emergency situations, users may not have enough time to manually secure their private media.

SecureShield was developed to address this challenge by enabling automatic encryption through a predefined shake gesture, helping users protect their sensitive files instantly.

---

## 👨‍💻 Team Members

- Md. Emad Uddin Khan Sahabi
- Tarek Ahmed Chowdhury
- Fardin Rahman
- Supervisor
- Md. Amranul Haque

---

## 📚 Academic Information

**Project:** SecureShield

**Course:** 3rd Year Project

**Department:** Computer Science & Engineering

**University:** Leading University, Sylhet

---

## 🔮 Future Improvements

- AES-256 encryption
- Cloud backup support
- Face Authentication
- Fingerprint Authentication improvements
- Hidden vault mode
- Multi-folder protection
- Secure file sharing

---

## 🤝 Contributing

This project was developed for academic purposes. Suggestions and feedback are always welcome.

---

## 📄 License

This project is intended for educational purposes.

---

## ⭐ Support

If you found this project interesting, consider giving it a ⭐ on GitHub.
