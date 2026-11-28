# PrepGuruAI

**AI-Powered Placement Preparation and Campus Recruitment Platform**

PrepGuruAI is an Android application that helps engineering students get placement-ready in one place. Students practise with AI-generated quizzes on DSA, core CS subjects and aptitude, attempt AI mock interviews, match their resume against job descriptions, and track their readiness on a single dashboard.

A companion College TPO (Training and Placement Office) Portal lets placement officers see how each student is performing, upload companies and job roles, and organise recruitment drives.

All core data is stored locally with Room, so the main features work without a remote backend.

---

## Features

### Student App

- **AI Practice:** Generate topic-wise quizzes on DSA, Coding, OOP, DBMS, OS, Networks, Aptitude and HR, filtered by company and difficulty. Includes a timed quiz with question navigation and a progress bar.
- **AI Doubt Solver and Study Q&As:** Ask doubts and generate study questions and answers with Gemini.
- **Assessment Results:** Score, correct, incorrect and skipped answers, with a full review of explanations.
- **Mock Interviews:** Technical, HR, company-specific and role-based modes, with beginner, intermediate and advanced difficulty and text or voice mode.
- **Resume and JD Analyzer:** ATS-style review, skill gap detection, project feedback and job description matching.
- **Learning Roadmaps:** AI-generated roadmaps for DSA, Backend, Full-Stack and Java/Kotlin tracks, with daily goals.
- **Analytics Dashboard:** Placement readiness index, topic-wise score breakdown, quiz and interview statistics, and areas that need focus.
- **Profile:** Academic records, CGPA, skills and profile strength.
- **Settings:** Dark mode, campus schedule reminders, eligibility filter for jobs, and a custom Gemini API key option.

### TPO Portal

- **Overview Dashboard:** Registered students, average readiness, companies uploaded and average quiz score.
- **Student Performance:** Searchable list of students by name, branch or registration number, with CGPA, quiz results and readiness.
- **Companies and Drives:** Add companies with sector, description, location and rating; attach job roles with the number of open positions; organise campus drives for shortlisted companies.

---

## Architecture

The app follows MVVM with a repository layer and an offline-first data model.

```
Compose UI  →  ViewModels  →  Repository  →  Room (SQLite)
(Material 3)   (Coroutines    (single access   (single source
                and Flow)      point for data)    of truth)
```

- Gemini generates quizzes, study Q&As, doubt answers, interview questions, learning roadmaps and resume feedback.
- Every AI result is saved to the local Room database, so progress is kept between sessions and works offline.

---

## Tech Stack

- **Language:** Kotlin
- **UI:** Jetpack Compose with Material 3
- **Navigation:** Kotlin route navigation
- **Architecture:** MVVM, Repository pattern
- **Concurrency:** Kotlin Coroutines and Flow
- **Local database:** Room (SQLite), schema v3
- **AI:** Google Gemini API
- **Location:** Fused Location Provider, Geocoder and interactive map

---

## Getting Started

### Prerequisites

- Android Studio (latest stable version recommended)
- JDK 17 or newer
- An Android device or emulator running a recent Android version
- A Google Gemini API key from [Google AI Studio](https://aistudio.google.com/)

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/<repository-name>.git
   cd <repository-name>
   ```

2. Open the project in Android Studio and let Gradle sync.

3. Add your Gemini API key to `local.properties` in the project root:

   ```properties
   GEMINI_API_KEY=your_api_key_here
   ```

   You can also enter a custom Gemini API key later from **Settings** inside the app.

4. Select a device or emulator and click **Run**.

---

## Project Structure

```
app/
└── src/main/java/...
    ├── ui/            # Compose screens and components
    ├── viewmodel/     # ViewModels (MVVM)
    ├── repository/    # Single access point for all data
    ├── data/
    │   ├── local/     # Room database, DAOs and entities
    │   └── remote/    # Gemini API client
    └── navigation/    # Kotlin route navigation
```

> Adjust this structure to match the actual package layout in the repository.

---

## Screenshots

> Add screenshots to a `docs/screenshots/` folder and link them here.

| Dashboard | Practice | Analytics | TPO Portal |
|---|---|---|---|
| *(screenshot)* | *(screenshot)* | *(screenshot)* | *(screenshot)* |

---

## Future Scope

- **Shared cloud backend:** Sync data between the student app and the TPO portal so placement officers see live results.
- **Richer voice interviews:** Full voice-mode interviews with speech recognition and detailed feedback.
- **Company question banks:** Curated question sets for each company built from past placement data.
- **Push notifications:** Reminders for drives, interviews and daily goals.

---

## Author

**Sameer Swami**
Registration No.: 12308865
B.Tech Computer Science and Engineering, Lovely Professional University
Class of 2027

---

## License

This project is developed for academic purposes. Add a license here if you plan to distribute it.
