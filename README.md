# Zero Gym – A Flutter-Based Home Workout App 🏋️‍♂️🚀

**Zero Gym** is a home workout mobile application built using **Flutter** and powered by **Firebase**. It is designed to help users perform bodyweight workouts at home, track their progress, calculate BMI, and stay motivated — all within an intuitive and user-friendly interface.

---

## 🔥 Key Features

- ✅ **Workout Tracking**  
  Save completed sessions and track calories burned.

- ✅ **Home Page**  
  Explore categorized workout sections with video guides for each routine.

- ✅ **Report Page**  
  Calculate your BMI and get an overview of your workout progress.

- ✅ **Settings Page**  
  Includes:
  - About the App  
  - Feedback  
  - Share with Friends  
  - Logout  

- ✅ **Authentication**  
  Secure login and signup with Firebase Authentication.

---

## 🛠 Tech Stack

- **Flutter** – Frontend UI/UX Development  
- **Firebase** – Database, Authentication, and Cloud Storage  
- **Dart** – App logic and state management

---

## ✨ Future Enhancements

- 📊 Add visual progress graphs for better workout insight  
- 🧠 Implement AI-based personalized workout recommendations  
- 🎨 Optimize UI animations for a smoother and more engaging experience  

 
---


## 📱 Screenshots

<p align="center">
  <img src="assets/wel.png" width="200"/>
  <img src="assets/muscle_guy.png" width="200"/>
  <img src="assets/zero.png" width="200"/>
</p>

---

## 📦 Prerequisites

Before running this project, make sure you have:

- [Flutter SDK](https://docs.flutter.dev/get-started/install) (^3.7.2)
- A code editor (VS Code / Android Studio)
- A Firebase project set up (for Authentication & Firestore)

---

## 📌 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/codebyahmadd/Zero-Gym-Flutter-App.git
   cd Zero-Gym-Flutter-App
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Set up Firebase**
   - Create a project on [Firebase Console](https://console.firebase.google.com/)
   - Add your Android/iOS app to the Firebase project
   - Download `google-services.json` (Android) and/or `GoogleService-Info.plist` (iOS)
   - Place them in `android/app/` and `ios/Runner/` respectively
   - Enable **Authentication** and **Cloud Firestore** in the Firebase console

4. **Run the app**
   ```bash
   flutter run
   ```

---

## 📂 Project Structure

```
lib/
├── main.dart          # App entry point
├── screens/           # UI screens (Home, Report, Settings, Auth, etc.)
├── widgets/           # Reusable UI components
└── services/          # Firebase & business logic
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!  
Feel free to fork this repo and submit a pull request.

---

## 📄 License

This project currently has no license — feel free to reach out to the author for usage permissions.

---

## 👤 Author

**Ahmad**  
GitHub: [@codebyahmadd](https://github.com/codebyahmadd)
