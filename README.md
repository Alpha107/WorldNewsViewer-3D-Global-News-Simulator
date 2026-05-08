# 🌍 WorldNewsViewer — 3D Global News Simulator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Build Status](https://img.shields.io/badge/Build-Passing-brightgreen.svg)]()
[![AI Powered](https://img.shields.io/badge/AI-Sentiment--Analysis-blue.svg)]()

**WorldNewsViewer** is a premium, interactive geopolitical intelligence platform that visualizes real-time global news on a stunning 3D globe. Built with high-performance WebGL and AI-driven analytics, it provides a unique perspective on how information flows across borders.

![WorldNewsViewer UI Mockup](world_news_viewer_ui_mockup_1778233297488.png)

---

## ✨ Key Features

### 🌐 Interactive 3D Globe
- **High-Fidelity Visualization:** Powered by `Globe.gl` and `Three.js` for smooth, hardware-accelerated rendering.
- **Orbital Animations:** Features dynamic orbital rings and country-specific pulse markers.
- **Geospatial Navigation:** Click any country to instantly pivot the news feed to that region.

### 📰 Real-Time News Engine
- **Global Coverage:** Live feeds from over 57 countries including the US, UK, India, Nepal, Brazil, and more.
- **Category Filtering:** Sort news by Technology, Business, Politics, Science, Health, and Entertainment.
- **Breaking News Ticker:** A live-scrolling footer keeping you updated on the latest headlines globally.

### 🧠 AI-Driven Intelligence
- **Sentiment Analysis:** Uses a built-in lexicon-based engine to color-code countries based on the emotional tone of their current news (Positive 😊, Neutral 😐, Negative 😟).
- **Global Event Detector:** Leverages **TensorFlow.js** and the **Universal Sentence Encoder** to detect cross-border story clusters, identifying major global events reported across multiple nations.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | HTML5, Vanilla JavaScript (ES6+), CSS3 (Custom Design System) |
| **3D Rendering** | Three.js, Globe.gl, WebGL |
| **Artificial Intelligence** | TensorFlow.js, Universal Sentence Encoder (USE) |
| **Data Source** | TheNewsAPI (v1) |
| **Aesthetics** | Glassmorphism, CSS Variables, High-contrast Neon Palettes |

---

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Edge, or Safari).
- A [TheNewsAPI](https://www.thenewsapi.com/) API key (Free tier available).

### Installation
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/yourusername/WorldNewsViewer.git
    cd WorldNewsViewer
    ```

2.  **Configure your API key:**
    Open `js/config.js` and replace the placeholder `NEWS_API_KEY` with your own:
    ```javascript
    const CONFIG = {
      NEWS_API_KEY: 'YOUR_API_KEY_HERE',
      // ...
    };
    ```

3.  **Launch the application:**
    Simply open `index.html` in your browser or use a live server:
    ```bash
    # If using VS Code, use Live Server extension
    # Or use python's simple server
    python -m http.server 8000
    ```

---

## 📂 Project Structure

```text
WorldNewsViewer/
├── index.html          # Main application entry point
├── css/
│   └── style.css       # Core design system & glassmorphic UI
└── js/
    ├── config.js       # API keys and country metadata
    ├── store.js        # Centralized state management
    ├── news.js         # API integration and news processing
    ├── globe.js        # 3D Globe logic and Three.js setup
    ├── ai.js           # Sentiment & TF.js Event Detection
    └── app.js          # Main application controller
```

---

## 📸 UI Design Highlights

The interface is designed with a **"Dark Intelligence"** aesthetic:
- **Glassmorphic Sidebars:** Transparent, frosted-glass panels that float over the 3D space.
- **Dynamic Legends:** Real-time sentiment legends that update based on active news.
- **Responsive Layout:** Seamlessly transitions between desktop panoramic views and mobile-friendly side-drawers.

---

## 🤝 Contributing

Contributions are welcome! Whether it's adding new country metadata, improving the AI sentiment lexicon, or optimizing the 3D rendering performance.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📜 License

Distributed under the MIT License. See `LICENSE` for more information.

## ✉️ Contact

**Author:** Your Name / [GitHub Profile](https://github.com/yourusername)  
**Project Link:** [https://github.com/yourusername/WorldNewsViewer](https://github.com/yourusername/WorldNewsViewer)

---
*Created with ❤️ by the WorldNewsViewer Team.*
