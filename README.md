# CRED Weather Application (Light Mode)

A premium weather application inspired by **CRED's iconic design language**, built strictly for **Light Mode**. Integrated with WeatherAPI for live climate metrics, dynamic weather mood card states, top 10 city chips, and interactive formatted JSON telemetry.

---

## 🌟 Key Features

1. **CRED Light Design System**: High contrast typography (Plus Jakarta Sans), crisp micro-shadows, pill badges, and glass borders with zero dark mode.
2. **Dynamic Atmospheric Mood Card**: Real-time mood state changes (Sunny ☀️, Rainy 🌧️, Cloudy ☁️, Snowy ❄️, Mist/Fog 🌫️, Thunderstorm ⚡) with animated ambient color glows.
3. **Top 10 Metropolises Chips**: Tokyo, London, New York, Paris, Mumbai, Sydney, Dubai, Singapore, Toronto, Berlin — click any chip for instant climate scan.
4. **Live WeatherAPI Integration**: Powered by API key `64356dcfc7234009b92101326261907`.
5. **Formatted JSON Viewer**: Real-time syntax-highlighted code viewer displaying formatted raw API telemetry with copy button.
6. **Modular Architecture**: Clean separation into backend routes/controllers/services and frontend API/UI/chips/app modules.
7. **Vercel Ready**: Preconfigured with `vercel.json` and serverless API route `api/weather.js`.

---

## 📂 Project Architecture

```
cred-weather-app/
├── api/
│   └── weather.js           # Vercel Serverless Function route
├── controllers/
│   └── weatherController.js # Backend controller
├── routes/
│   └── weatherRoutes.js     # Express router
├── services/
│   └── weatherService.js    # WeatherAPI service module
├── public/
│   ├── css/
│   │   └── styles.css       # CRED Light design system & mood themes
│   ├── js/
│   │   ├── api.js           # Frontend API fetcher & fallback
│   │   ├── app.js           # Main application orchestrator
│   │   ├── chips.js         # Top 10 city chips manager
│   │   └── ui.js            # UI renderer & JSON syntax highlighter
│   └── index.html           # Main HTML structure
├── package.json             # App dependencies & scripts
├── server.js                # Express local server entry point
├── vercel.json              # Vercel deployment manifest
└── README.md
```

---

## 🚀 How to Deploy to Vercel via GitHub

1. Open your terminal in the project directory:
   ```bash
   cd C:\Users\KARAN\.gemini\antigravity\scratch\cred-weather-app
   ```

2. Initialize Git, add your remote repository, and push:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: CRED Weather App"
   git branch -M main
   git remote add origin https://github.com/karansingh007-code/MadeOnAntigravity.git
   git push -u origin main --force
   ```

3. **Deploy on Vercel**:
   - Go to [vercel.com](https://vercel.com) and click **Add New Project**.
   - Select your repository: `karansingh007-code/MadeOnAntigravity`.
   - Click **Deploy** (Vercel automatically detects `vercel.json` and builds both frontend and serverless API).
