# ApexKS - Elite Fitness & Community Hub

![ApexKS Logo](app/src/main/res/mipmap-xxxhdpi/ic_launcher.png)

**ApexKS** is a comprehensive, professional-grade Android fitness application designed to bridge the gap between individual training and community engagement. Built with a focus on performance, real-time data synchronization, and social connectivity, ApexKS empowers athletes to track their progress, optimize their nutrition, and stay connected with a global community.

## 🚀 Features

### 📊 Performance Dashboard
*   **Real-time Activity Tracking**: Live step counting, distance mapping (GPS), and metabolic (MET) calorie calculations.
*   **Daily Stats & Trends**: Visualized data for the last 7 days to keep you on track with your goals.
*   **Dynamic Streaks**: Automated streak calculation based on daily workouts and nutritional check-ins.

### 🏋️ Training & Guided Workouts
*   **Multi-Pillar Training**: Exercises organized by muscle group (Chest, Triceps, Back, etc.) for structured development.
*   **Foreground Tracking Service**: Continuous monitoring of workouts even when the app is in the background.
*   **Pace & Altitude Monitoring**: Detailed metrics for runners and hikers.

### 🍎 Fuel & Nutrition
*   **Macro Tracking**: Monitor Protein, Carbs, Fats, and Sugar intake.
*   **Hydration Log**: Interactive water tracking with daily goal monitoring.
*   **Barcode Scanning**: Quick entry for nutritional logs using ML Kit.

### 🤝 Community & Social
*   **Real-time Messaging**: Instant peer-to-peer communication powered by Supabase Realtime.
*   **Push Notifications**: System-level alerts for messages and community updates with deep-link navigation.
*   **Leaderboards**: Monthly and all-time step rankings to foster healthy competition.
*   **Activity Feed**: Share your progress and interact with posts from fellow athletes.

### 🤖 Smart Assistant
*   **AI Fitness Coach**: Integrated Generative AI to provide training advice and answer fitness queries.

## 🛠️ Tech Stack

*   **Language**: [Kotlin](https://kotlinlang.org/)
*   **UI Framework**: Android XML with View Binding & Material Design 3
*   **Architecture**: MVVM (Model-View-ViewModel) with Clean Architecture principles
*   **Database**: [Room Persistence Library](https://developer.android.com/training/data-storage/room) for local caching
*   **Cloud Backend**: [Supabase](https://supabase.com/) (Auth, Postgrest, Realtime, Storage)
*   **Background Processing**: [WorkManager](https://developer.android.com/topic/libraries/architecture/workmanager)
*   **Networking**: [Ktor](https://ktor.io/) & OkHttp
*   **Image Loading**: [Coil](https://coil-kt.github.io/coil/)
*   **Navigation**: Jetpack Navigation Component
*   **Maps & Location**: Google Maps SDK & Play Services Location

## 📦 Project Structure

```text
app/src/main/java/com/example/darkstarfitness/
├── ai/          # AI Assistant & Generative AI integration
├── community/   # Social feed, leaderboards, and hub logic
├── core/        # Global ViewModels, sync workers, and utility classes
├── data/        # Room Database, Repositories, and Supabase models
├── fuel/        # Nutrition tracking and barcode scanning
├── history/     # Workout history and session logs
├── home/        # Profile management and bio-data input
├── nutrition/   # Hydration and macro tracking logic
├── social/      # Messaging, auth, and community models
├── today/       # Main dashboard and daily stats
├── tracking/    # GPS services and sensor helpers
└── ui/          # Custom views and layout components
```

## 🛠️ Getting Started

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/your-repo/ApexKS.git
    ```
2.  **Configure Supabase**: Update `SupabaseConfig.kt` with your Project URL and Anon Key.
3.  **Google Maps API**: Add your API key to `local.properties` or `secrets.xml`.
4.  **Build**: Sync with Gradle and run on an Android device (Min SDK 26).

---
*Developed for elite performance by the Darkstar Fitness Team.*

