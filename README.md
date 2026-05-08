#  WorldNewsViewer — 3D Global News Intelligence Platform

WorldNewsViewer is an interactive 3D geopolitical intelligence platform that visualizes real-time global news on a WebGL-powered globe.

The platform combines:
- real-time international news aggregation
- geospatial visualization
- sentiment analysis
- AI-powered event clustering

to create an immersive global intelligence dashboard capable of tracking how information propagates across countries and regions.

---

#  Core Features

##  Interactive 3D Globe Visualization

The platform uses Globe.gl and Three.js to render a real-time interactive Earth visualization with:

- country-level news markers
- animated orbital effects
- geographic navigation
- dynamic pulse indicators
- smooth WebGL rendering

Users can rotate, zoom, and interact with countries directly to explore region-specific news streams.

---

##  Real-Time Global News Aggregation

The system collects and visualizes live news feeds from multiple countries worldwide.

### Supported Features
- Multi-country news ingestion
- Region-based filtering
- Category-based filtering
- Live headline updates
- Breaking news ticker

### News Categories
- Technology
- Politics
- Business
- Science
- Health
- Entertainment

---

##  AI-Powered Intelligence Layer

### Sentiment Analysis Engine

The platform performs real-time sentiment classification on incoming news articles.

Countries are dynamically color-coded based on:
- Positive sentiment
- Neutral sentiment
- Negative sentiment

This provides a rapid visual overview of global emotional and political trends.

---

### Global Event Detection

Using TensorFlow.js and the Universal Sentence Encoder (USE), the system detects semantically related stories across countries.

This allows identification of:
- emerging global events
- cross-border news clusters
- synchronized geopolitical developments

---

#  System Architecture

```text
News APIs
    ↓
Data Ingestion Layer
    ↓
News Processing Pipeline
    ↓
AI Analysis Engine
 ├── Sentiment Analysis
 └── Event Similarity Detection
    ↓
Geospatial Mapping Engine
    ↓
3D Globe Visualization
    ↓
Interactive Intelligence Dashboard
```

---

#  Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| 3D Rendering | Three.js, Globe.gl, WebGL |
| AI/NLP | TensorFlow.js, Universal Sentence Encoder |
| Data Source | TheNewsAPI |
| UI Design | Glassmorphism, Responsive UI |
| State Management | Custom JavaScript Store Architecture |

---

#  Project Structure

```text
WorldNewsViewer/
│
├── index.html
│
├── css/
│   └── style.css
│
├── js/
│   ├── config.js
│   ├── store.js
│   ├── news.js
│   ├── globe.js
│   ├── ai.js
│   └── app.js
│
└── assets/
```

---

#  Installation & Setup

## 1. Clone Repository

```bash
git clone https://github.com/Alpha107/WorldNewsViewer-3D-Global-News-Simulator.git
cd WorldNewsViewer-3D-Global-News-Simulator
```

---

## 2. Configure API Key

Open:

```javascript
js/config.js
```

Add your API key:

```javascript
const CONFIG = {
  NEWS_API_KEY: "YOUR_API_KEY"
};
```

---

## 3. Launch Application

### Option 1 — VS Code Live Server
Use the Live Server extension.

### Option 2 — Python HTTP Server

```bash
python -m http.server 8000
```

Open:

```text
http://localhost:8000
```

---

#  Visualization Pipeline

The rendering engine follows this workflow:

```text
News Fetching
      ↓
Country Mapping
      ↓
Sentiment Processing
      ↓
AI Event Clustering
      ↓
Geospatial Coordinate Binding
      ↓
3D Globe Rendering
      ↓
Interactive User Exploration
```

---

#  UI/UX Design Philosophy

The interface follows a dark intelligence dashboard aesthetic inspired by:
- geopolitical monitoring systems
- aerospace visualization interfaces
- cyber intelligence platforms

### Design Features
- Glassmorphism panels
- Dynamic lighting effects
- Neon-accented visual hierarchy
- Responsive layouts
- Animated geographic indicators

---

#  Preview

##  Global Globe View

<img width="1117" height="808" alt="Screenshot 2026-05-08 153456" src="https://github.com/user-attachments/assets/cedf4ca4-37b1-4d04-8081-2ac162d28a66" />

##  Real-Time News Feed

<img width="1912" height="856" alt="Screenshot 2026-05-08 153547" src="https://github.com/user-attachments/assets/35e6955f-0ff7-469f-927c-eb70caa909cb" />

##  Overlay

<img width="386" height="831" alt="Screenshot 2026-05-08 153636" src="https://github.com/user-attachments/assets/d49e7120-9247-4bcb-a22f-207597923abc" />


<img width="1907" height="852" alt="Screenshot 2026-05-08 153724" src="https://github.com/user-attachments/assets/702b9b9c-5afd-443b-8e2d-d0ff98662742" />

---

#  Challenges Faced

Key technical challenges during development included:

- optimizing WebGL rendering performance
- synchronizing real-time data updates
- handling geographic coordinate mapping
- implementing efficient sentiment analysis in-browser
- reducing lag during globe interactions
- clustering semantically related articles

---

#  Future Improvements

Planned future enhancements include:

- multilingual NLP support
- live websocket news streaming
- advanced transformer-based sentiment analysis
- historical geopolitical timeline replay
- country relationship heatmaps
- AI-generated global summaries
- satellite/weather overlay integration
- user-custom intelligence feeds

---

#  Potential Applications

This platform can be extended for:
- geopolitical intelligence systems
- crisis monitoring
- journalism analytics
- OSINT dashboards
- international media analysis
- global trend monitoring
- educational visualization systems

---

#  Contributing

Contributions are welcome.

Areas for contribution:
- AI model improvements
- rendering optimization
- UI enhancements
- geographic datasets
- NLP improvements
- multilingual support

---

#  License

This project is licensed under the MIT License.

---

#  Author

**Abashesh Ranabhat**  
Computer Engineer • AI & Robotics Enthusiast • Intelligent Systems Developer

GitHub: https://github.com/Alpha107

LinkedIn:
https://www.linkedin.com/in/abashesh-ranabhat-803534259/

---

#  Final Note

WorldNewsViewer demonstrates the integration of:
- AI
- geospatial visualization
- real-time data systems
- WebGL rendering
- intelligent information analysis

to create a modern interactive global intelligence platform.
