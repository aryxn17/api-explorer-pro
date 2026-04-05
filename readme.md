# 🌐 API Explorer Pro

A modern, responsive **multi-API dashboard** that allows users to explore data from **GitHub** and **Weather APIs** with a clean UI, smooth animations, and real-world UX patterns.

---

## 🚀 Live Features

* 🔍 Search GitHub users and explore their repositories
* 📦 Infinite scrolling with pagination (real-world pattern)
* 🌤️ Search weather data by city (no API key required)
* 🔀 Multi-API switching (GitHub ↔ Weather)
* 🌗 Dark / Light theme toggle (persistent)
* ⏳ Skeleton loaders for better perceived performance
* ❌ Error handling UI (user not found, invalid city, etc.)
* 📱 Fully responsive design (mobile + desktop)
* ✨ Smooth animations and glassmorphism UI

---

## 🧠 Tech Stack

* **Frontend:** HTML5, CSS3, JavaScript (Vanilla JS)
* **APIs Used:**

  * GitHub REST API
  * Open-Meteo API (Weather)
* **Storage:** localStorage (theme persistence)

---

## 📸 UI Highlights

* Glassmorphism cards with blur effects
* Hover animations and transitions
* Skeleton loading shimmer effect
* Adaptive color system using CSS variables

---

## ⚙️ How It Works

### 1. GitHub Explorer

* Fetches user data using GitHub API
* Displays profile and repositories
* Implements **pagination via infinite scroll**

### 2. Weather Explorer

* Uses geocoding API to convert city → coordinates
* Fetches real-time weather using Open-Meteo
* Displays temperature and wind speed

### 3. Theme System

* Uses CSS variables for dynamic theming
* Stores user preference in `localStorage`

---

## 🏗️ Project Structure

```
API-Explorer-Pro/
│── index.html   # Single-file app (HTML + CSS + JS)
```

---

## ▶️ Getting Started

1. Clone the repository

```
git clone https://github.com/aryxn17/api-explorer-pro.git
```

2. Open the project

```
cd api-explorer-pro
```

3. Run locally

* Just open `index.html` in your browser

---

## 🧪 Future Improvements

* 🔎 Debounced search (real-time typing)
* 📊 Charts for GitHub repo languages
* 🔗 Shareable URLs (state in query params)
* 🧠 Caching API responses for performance
* 🎨 Advanced animations (particles, transitions)

---

## 💡 Learnings

* Handling asynchronous API calls and errors
* Implementing infinite scroll efficiently
* Designing responsive and accessible UI
* Managing state without frameworks
* Creating scalable UI using CSS variables

---

## 📌 Why This Project Matters

This project demonstrates:

* Real-world frontend engineering skills
* API integration and data handling
* UX-focused development (loading states, error handling)
* Clean UI design and responsiveness

---

## 👨‍💻 Author

**Aryan Sharma**

* GitHub: https://github.com/aryxn17
* LinkedIn: https://linkedin.com/in/aryan-sharma-ab7755360

---

## ⭐ If you like this project

Give it a ⭐ on GitHub and feel free to contribute!