```markdown
# 🧘‍♂️ VitalPulse — GenAI Wellness & Activity Dashboard (PJ2)

![React](https://img.shields.io/badge/React-19-61DAFB.svg?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5+-3178C6.svg?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.0-06B6D4.svg?logo=tailwindcss&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933.svg?logo=node.js&logoColor=white)
![Gemini](https://img.shields.io/badge/GenAI-Google_Gemini-8E75B2.svg?logo=googlegemini&logoColor=white)

A personalized, full-stack interactive **Wellness & Physical Activity Dashboard** built with **React, TypeScript, Express, Tailwind CSS, and Google Gemini AI**. This project fulfills the **PJ2 (Wellness Dashboard)** requirements by combining sports-science formulas, rich activity/meal/sleep logging, customizable dashboard widgets, and Generative AI coaching in one unified web app.

---

## ✨ Features

- **🔐 Authentication & Biometric Onboarding**: Dedicated Login and Sign-Up screens capturing user biometrics (Age, Gender, Height, Weight, and Primary Fitness Goal), plus a **One-Click Demo Account** preloaded with workouts, meals, and sleep data.
- **🧭 Fully Interactive Sidebar Navigation**: Seamless switching across **Overview**, **Activity Log**, **Nutrition & Diet**, **Sleep & Recovery**, **Analytics & Trends**, and **Settings** (with responsive mobile drawer support).
- **📊 Customizable Overview Dashboard**: Quick-glance telemetry cards (Active Calories Burned, Daily Steps, Sleep Duration, Hydration), weekly strain bar chart, cardiovascular heart-rate zones, macro rings, hydration rapid logger (`+250ml` / `+500ml` / `+750ml`), and a daily recovery checklist.
- **🏃‍♂️ Detailed Physical Activity Logger**: Log workouts across multiple categories (Running, Cycling, Strength, HIIT, Swimming, Walking, Yoga, Rowing) with automatic **MET-based calorie estimation**, Average & Peak Heart Rate, Distance, Cadence/Reps, **RPE (1–10) exertion slider**, intensity filters, and search.
- **🥗 Dynamic Activity-Based Nutrition Engine**: Automatically adjusts daily caloric, macronutrient (Protein, Carbs, Fats), and hydration targets based on your BMR (**Mifflin-St Jeor** or **Harris-Benedict**) plus calories burned from logged workouts. Includes Gemini-generated meal plans, micronutrient highlights, and a food log.
- **🌙 Circadian Sleep & Recovery Optimizer**: Recommends nightly sleep duration based on physical strain, features an **Interactive Wake-Time Bedtime Tuner** (factoring 90-minute sleep cycles and sleep latency), a 4-phase wind-down protocol, caffeine curfew guidance, and sleep stage logging (Deep & REM).
- **🤖 Interactive AI Wellness Coach**: Built-in chat modal powered by **Google Gemini (`gemini-3.8-flash`)** that answers personalized questions about recovery, pre/post-workout nutrition, and sleep hygiene using your live dashboard context.
- **⚙️ Dynamic Settings & Data Export**:
  - Toggle visibility for **9 individual Overview widgets** (or switch between *Enable All* and *Minimal View*).
  - Switch between **Metric (kg/cm/km)** and **Imperial (lbs/in/mi)** units.
  - Edit biometric profiles, daily goals, export health records as **JSON**, or reset demo data.

---

## 🛠️ Tech Stack

- **Frontend**: [React 19](https://react.dev/), [TypeScript](https://www.typescriptlang.org/), [Vite](https://vitejs.dev/), [Tailwind CSS v4](https://tailwindcss.com/), [Lucide Icons](https://lucide.dev/)
- **Backend**: [Node.js](https://nodejs.org/), [Express](https://expressjs.com/), [tsx](https://tsx.is/)
- **Artificial Intelligence**: [Google GenAI SDK (`@google/genai`)](https://ai.google.dev/) using `gemini-3.8-flash` (with built-in sports-science algorithmic fallback)
- **Persistence**: Browser Web Storage API (`localStorage`) + JSON export

---

## 🔌 API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/gemini/wellness-insights` | Generates personalized daily nutrition plans, macro targets, and circadian sleep protocols from user biometrics and logged workouts. |
| `POST` | `/api/gemini/coach-chat` | Powers the interactive AI Wellness Coach modal with user-aware fitness, nutrition, and recovery advice. |
| `GET` | `/api/health` | Returns server status and Gemini API availability. |

---

## 📁 Project Structure

```text
Wellness-Dashboard-SIC-Proj-/
├── server.ts                          # Express server, Vite middleware & Gemini API routes
├── index.html                         # HTML entry point
├── package.json                       # Dependencies and scripts
├── .env.example                       # Environment variable template
└── src/
    ├── App.tsx                        # Main application state, routing & persistence
    ├── types/wellness.ts              # TypeScript interfaces for metrics & settings
    ├── data/initialData.ts            # Demo athlete dataset & initial plans
    ├── utils/wellnessCalculations.ts  # BMR, MET calorie burn & circadian sleep formulas
    └── components/
        ├── AuthScreen.tsx             # Login, Sign-Up & Demo Account entry
        ├── Sidebar.tsx                # Interactive navigation sidebar
        ├── Header.tsx                 # Top bar with quick actions & AI Coach trigger
        ├── views/
        │   ├── OverviewView.tsx       # Customizable main dashboard
        │   ├── ActivityLogView.tsx    # Workout history, search & filters
        │   ├── NutritionView.tsx      # Dynamic macros, AI meal plan & food log
        │   ├── SleepView.tsx          # Bedtime tuner, wind-down protocol & sleep logs
        │   ├── AnalyticsView.tsx      # Strain vs. recovery trends & streaks
        │   └── SettingsView.tsx       # Overview widget toggles, units, profile & export
        └── modals/
            ├── LogActivityModal.tsx   # Workout logger with MET estimator & RPE slider
            ├── LogMealModal.tsx       # Food & macro entry modal
            ├── LogSleepModal.tsx      # Sleep duration & stage logger
            └── AICoachModal.tsx       # Conversational Gemini Wellness Coach
```

---

## 🚀 Installation & Setup

Follow these steps to run the project locally on your machine.

### 1. Prerequisites
- [Node.js](https://nodejs.org/) **v18 or higher** installed.
- A free [Google Gemini API Key](https://aistudio.google.com/app/apikey) *(optional: the app also works offline using its built-in exercise-science calculation engine).*

### 2. Clone the Repository
```bash
git clone https://github.com/TheKrishanKant/Wellness-Dashboard-SIC-Proj-.git
cd Wellness-Dashboard-SIC-Proj-
```

### 3. Install Dependencies
```bash
npm install
```

### 4. Configure Environment Variables
Create a `.env` file in the project root (based on `.env.example`) and add your Gemini API key:
```env
GEMINI_API_KEY="your_gemini_api_key_here"
```

### 5. Run the Development Server
```bash
npm run dev
```
Open your browser and navigate to **`http://localhost:3000`**.

### 6. Build for Production
```bash
npm run build
NODE_ENV=production npm start
```

---

## 👤 Author

**Krishan Kant** — Solo Developer  
GitHub: [@TheKrishanKant](https://github.com/TheKrishanKant)

---

## 📄 License

This project is open-source and developed for educational purposes as part of the **AI Course (PJ2)**.
This project is created for educational purposes as part of a Python/GenAI curriculum. Feel free to use and modify it!
```
