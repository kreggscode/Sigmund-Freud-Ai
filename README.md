# 🧠 Sigmund Freud AI

<div align="center">

![Sigmund Freud AI](https://img.shields.io/badge/Sigmund%20Freud-AI-blue?style=for-the-badge)
![Android](https://img.shields.io/badge/Platform-Android-green?style=for-the-badge&logo=android)
![Kotlin](https://img.shields.io/badge/Kotlin-100%25-purple?style=for-the-badge&logo=kotlin)
![Jetpack Compose](https://img.shields.io/badge/Jetpack-Compose-4285F4?style=for-the-badge&logo=jetpackcompose)

**Explore the profound wisdom of Sigmund Freud, the father of psychoanalysis**

[Download on Google Play](https://play.google.com/store/apps/details?id=com.kreggscode.sigmundfreudquotes) | [Report Bug](https://github.com/kreggscode/Sigmund-Freud-Ai/issues) | [Request Feature](https://github.com/kreggscode/Sigmund-Freud-Ai/issues)

</div>

---

## 📖 About

**Sigmund Freud AI** is a premium Android application that brings the revolutionary insights of Sigmund Freud to your fingertips. Dive deep into the world of psychoanalysis, explore Freud's groundbreaking theories, and engage with an AI-powered chat that embodies his analytical approach.

### ✨ Key Features

- 🎨 **Premium UI/UX** - Stunning glassmorphic design with smooth animations
- 💬 **AI-Powered Chat** - Converse with an AI trained on Freud's psychoanalytic principles
- 📚 **Comprehensive Works** - Access Freud's major works, papers, letters, and essays
- 💭 **Daily Quotes** - Get inspired with daily psychological insights
- ⭐ **Favorites System** - Save and organize your favorite quotes
- 🌙 **Dark Mode** - Beautiful dark theme for comfortable reading
- 🔔 **Smart Notifications** - Daily quote notifications to keep you inspired
- 🎯 **Affirmations** - Psychology-based affirmations for mental wellness

---

## 🛠️ Tech Stack

### **Core Technologies**

| Technology | Version | Purpose |
|------------|---------|---------|
| **Kotlin** | 2.2.10 | Primary programming language |
| **Jetpack Compose** | 2025.10.00 | Modern declarative UI framework |
| **Material Design 3** | Latest | Premium UI components |
| **Coroutines** | Latest | Asynchronous programming |

### **Architecture & Patterns**

- **MVVM (Model-View-ViewModel)** - Clean separation of concerns
- **Repository Pattern** - Data access abstraction
- **Single Activity Architecture** - Modern Android navigation
- **Dependency Injection** - Manual DI for lightweight app

### **Key Libraries**

#### **UI & Animation**
```kotlin
// Jetpack Compose
implementation("androidx.compose.ui:ui")
implementation("androidx.compose.material3:material3")
implementation("androidx.compose.material:material-icons-extended")
implementation("androidx.compose.animation:animation")

// System UI Controller
implementation("com.google.accompanist:accompanist-systemuicontroller:0.36.0")
```

#### **Navigation**
```kotlin
implementation("androidx.navigation:navigation-compose:2.9.5")
```

#### **Data Persistence**
```kotlin
// Room Database
implementation("androidx.room:room-runtime:2.8.2")
implementation("androidx.room:room-ktx:2.8.2")
ksp("androidx.room:room-compiler:2.8.2")

// DataStore (Preferences)
implementation("androidx.datastore:datastore-preferences:1.1.7")
```

#### **Networking**
```kotlin
// OkHttp
implementation("com.squareup.okhttp3:okhttp:5.2.1")
implementation("com.squareup.okhttp3:logging-interceptor:5.2.1")

// Retrofit
implementation("com.squareup.retrofit2:retrofit:3.0.0")
implementation("com.squareup.retrofit2:converter-gson:3.0.0")
```

#### **Background Processing**
```kotlin
// WorkManager for notifications
implementation("androidx.work:work-runtime-ktx:2.10.5")
```

#### **Serialization**
```kotlin
implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.9.0")
```

### **Build Configuration**

- **Min SDK**: 26 (Android 8.0 Oreo)
- **Target SDK**: 36 (Android 15+)
- **Compile SDK**: 36
- **Java Version**: 17
- **KSP** (Kotlin Symbol Processing) - Modern annotation processing

---

## 🎨 Design System

### **Color Palette**

```kotlin
// Psychology-themed gradient colors
Deep Space: #0A0E27
Cosmic Indigo: #1A237E
Electric Purple: #8B5CF6
Psychoanalytic Blue: #283593
Mind Teal: #14B8A6
```

### **Premium Components**

- **GlassmorphicCard** - Frosted glass effect with blur
- **AnimatedGradientButton** - Spring-animated gradient buttons
- **PremiumFloatingBottomBar** - Floating navigation with glass effect
- **AnimatedOrbs** - Dynamic background animations
- **PulsingIcon** - Breathing animations for AI features

### **Animations**

- Slide + fade transitions (400ms)
- Spring physics for buttons
- Smooth gradient animations
- Edge-to-edge design with system bar handling

---

## 📱 Features Breakdown

### **1. Home Screen**
- Quick access to daily quotes
- Category browsing
- Recent favorites
- AI chat shortcut

### **2. Works Library**
- Major Works (The Interpretation of Dreams, etc.)
- Papers & Essays
- Letters & Correspondence
- Biography & Timeline

### **3. AI Chat**
- Powered by Pollinations AI
- Psychoanalytic conversation style
- Context-aware responses
- Markdown formatting support

### **4. Favorites**
- Save quotes across categories
- Search functionality
- Share quotes easily
- Export options

### **5. Settings**
- Dark/Light theme toggle
- Daily notification preferences
- About Sigmund Freud
- Rate & Share app
- Privacy policy & Terms

---

## 🚀 Getting Started

### **Prerequisites**

- Android Studio Hedgehog or later
- JDK 17
- Android SDK 36
- Gradle 8.0+

### **Installation**

1. **Clone the repository**
```bash
git clone https://github.com/kreggscode/Sigmund-Freud-Ai.git
cd Sigmund-Freud-Ai
```

2. **Open in Android Studio**
   - Open Android Studio
   - Select "Open an Existing Project"
   - Navigate to the cloned directory

3. **Sync Gradle**
   - Wait for Gradle sync to complete
   - Resolve any dependency issues

4. **Run the app**
   - Connect an Android device or start an emulator
   - Click "Run" or press Shift+F10

---

## 📦 Project Structure

```
app/
├── src/main/
│   ├── java/com/kreggscode/sigmundfreudquotes/
│   │   ├── data/              # Data layer (Repository, API, Database)
│   │   ├── model/             # Data models
│   │   ├── navigation/        # Navigation graph
│   │   ├── notifications/     # Notification workers
│   │   ├── ui/
│   │   │   ├── components/    # Reusable UI components
│   │   │   ├── screens/       # App screens
│   │   │   └── theme/         # Theme, colors, typography
│   │   ├── viewmodel/         # ViewModels
│   │   └── MainActivity.kt    # Main entry point
│   ├── assets/                # JSON data files
│   └── res/                   # Resources (layouts, drawables, etc.)
```

---

## 🔧 Configuration

### **API Integration**

The app uses **Pollinations AI** for chat functionality:
- No API key required
- Free to use
- Endpoint: `https://text.pollinations.ai/`

### **Notifications**

Daily quote notifications are scheduled using WorkManager:
```kotlin
NotificationScheduler.scheduleDailyNotification(context)
```

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Developer

**Kregg**
- GitHub: [@kreggscode](https://github.com/kreggscode)
- Email: kreg9da@gmail.com
- More Apps: [Kregg on Play Store](https://play.google.com/store/apps/developer?id=Kregg)

---

## 🙏 Acknowledgments

- **Sigmund Freud** - For his revolutionary contributions to psychology
- **Pollinations AI** - For providing free AI API
- **Material Design** - For design guidelines
- **Jetpack Compose** - For modern UI framework

---

## 📸 Screenshots

<div align="center">

| Home Screen | Works Library | AI Chat |
|-------------|---------------|---------|
| ![Home](screenshots/home.png) | ![Works](screenshots/works.png) | ![Chat](screenshots/chat.png) |

| Favorites | Settings | Dark Mode |
|-----------|----------|-----------|
| ![Favorites](screenshots/favorites.png) | ![Settings](screenshots/settings.png) | ![Dark](screenshots/dark.png) |

</div>

---

## 🔮 Roadmap

- [ ] Offline AI chat with local models
- [ ] More psychoanalytic content
- [ ] Audio quotes with TTS
- [ ] Widget support
- [ ] Tablet optimization
- [ ] Multi-language support

---

## 📊 Stats

![GitHub stars](https://img.shields.io/github/stars/kreggscode/Sigmund-Freud-Ai?style=social)
![GitHub forks](https://img.shields.io/github/forks/kreggscode/Sigmund-Freud-Ai?style=social)
![GitHub issues](https://img.shields.io/github/issues/kreggscode/Sigmund-Freud-Ai)
![GitHub license](https://img.shields.io/github/license/kreggscode/Sigmund-Freud-Ai)

---

<div align="center">

**Made with ❤️ and ☕ by Kregg**

[⬆ Back to Top](#-sigmund-freud-ai)

</div>
