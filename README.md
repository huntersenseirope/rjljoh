> 📈 **free trading signals — daily picks** — [subscribe here](https://194-242-56-10.sslip.io/m/gh)

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=250&section=header&text=StockSense%20India&fontSize=55&animation=fadeIn&fontAlignY=38&desc=Financial%20Analytics%20Dashboard%20%7C%20AI%20Recommendations%20%7C%20Live%20Quotes&descAlignY=56&descAlign=50"/>

  [![Live Demo – Render](https://img.shields.io/badge/Live%20Demo-Render-46E3B7?style=for-the-badge&logo=render&logoColor=white)](https://stocksence-india.onrender.com/)
</div>

# 📈 StockSense India

**StockSense India** is a modern, responsive financial web dashboard that provides real-time stock analytics, news headlines, corporate announcements, and AI-powered recommendations (BUY/SELL/HOLD) for all 2,360+ companies listed on the National Stock Exchange (NSE) of India.

The project uses a **Python Flask backend** connected to a keyless **Yahoo Finance resolver** and the **Gemini API** for automated financial analysis. Its frontend is built with curated vanilla CSS glassmorphism.

---

## 🌐 Live Demo

| Platform | Link |
|----------|------|
| 🟢 **Render** | [stocksence-india.onrender.com](https://stocksence-india.onrender.com/) |

---

## ✨ Features

- **🔍 Complete Autocomplete Search** — Search all 2,360+ listed companies, with tolerance for spelling mistakes (e.g. typing `"relicance"` will match `"Reliance Industries Ltd"`).
- **⚡ Sub-Second Live Market Data** — Pulls live price quotes, percentage changes, and 52-week ranges directly from the Yahoo Finance API.
- **🛡️ Resilient Dual-Host Backend** — Retries across two hosts (`query2` / `query1`) to avoid rate limits or gateway latency.
- **🤖 Aligned AI Recommendation Badges** — Shows glassmorphic badges (**🟢 BUY**, **🔴 SELL**, **🟡 HOLD**) that match price movement:
  - **SELL**: Daily drop greater than **-1.0%**.
  - **BUY**: Daily gain greater than **+1.0%**.
  - **HOLD**: Flat trading day (between **-1.0%** and **+1.0%**).
- **📰 Integrated Financial News & Events** — Shows recent news headlines and upcoming corporate board meetings for the selected stock.
- **🎹 Keyboard Navigation & Accessibility** — Use arrow keys to move through the suggestion list, Enter to search, and Escape to hide the suggestion panel.

---

## 🏗️ System Architecture

StockSense India uses an asynchronous single-page application (SPA) architecture backed by a Python Flask microservice. The diagram below shows the data flow when a user searches for or selects a company:

```mermaid
graph TD
    User([User Search Input]) -->|1. Type / Select| JS[app.js Frontend Orchestrator]
    JS -->|2. HTTP GET /api/stock?query=ticker| Flask[Flask Server server.py]
    
    subgraph Backend Services
        Flask -->|3. Clean & Resolve Ticker| Utils[utils.py & nse_companies.json]
        Utils -->|4. Check Cache| Cache[(data/api_cache.json)]
        
        Cache -->|Hit < 2 mins| ReturnCache[Return cached response]
        Cache -->|Miss / Stale| FetchYahoo[api_client.py Live Quote Resolver]
        
        FetchYahoo -->|5a. Query Host 1| YF1[query2.finance.yahoo.com]
        FetchYahoo -->|5b. Query Host 2 Fallback| YF2[query1.finance.yahoo.com]
        
        FetchYahoo -->|6. Price Data| Gemini[ai_client.py Gemini Analysis]
        Gemini -->|7a. Generate Insights| GeminiAPI[Google Gemini Flash API]
        Gemini -->|7b. Offline Fallback| LocalRules[Local Threshold Recommendation Engine]
    end
    
    ReturnCache --> JS
```
    GeminiAPI -->|8. Compile & Save| Cache
    LocalRules -->|8. Compile & Save| Cache
    Cache -->|9. JSON Response| JS
    
    JS -->|10. Render UI| UI[Glassmorphic Dashboard]
    UI -->|Recommendation Badge| Badges[BUY / SELL / HOLD]
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | HTML5, Vanilla JavaScript (ES6+), Custom CSS (Variables, Glassmorphism, Micro-animations) |
| **Icons & Fonts** | Google Fonts – [Outfit](https://fonts.google.com/specimen/Outfit) |
| **Backend** | [Python 3.11+](https://www.python.org/) & [Flask](https://flask.palletsprojects.com/) |
| **APIs** | Yahoo Finance (Market Data), Google Gemini API (Financial Analysis) |

---

## 🚀 Getting Started

### 🛠️ Local Setup
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/Shabber10/StockSence_India.git
   cd StockSence_India
   ```

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Environment Variables**:
   Create a `.env` file in the root folder and add your Gemini API key:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

4. **Launch the Server**:
   ```bash
   python app/main.py
   ```
   *This launches the server on `http://127.0.0.1:5000` and automatically opens it in your default web browser.*

---

## 🌐 Cloud Deployment

### Render Deployment Steps:
1. Sign in to [Render](https://render.com) and click **New > Web Service**.
2. Connect your GitHub repository.
3. Configure the following service settings:
   - **Environment**: `Python`
   - **Build Command**: `pip install -r requirements.txt`
   - **Start Command**: `gunicorn -w 4 -b 0.0.0.0:$PORT app.server:app`
4. Under **Advanced**, add the environment variable:
   - `GEMINI_API_KEY` = `(your key)`
5. Click **Deploy Web Service** and your dashboard will be live!

---

## 📂 Project Structure

```text
StockSence_India/
├── app/
│   ├── static/             # Frontend assets
│   │   ├── index.html      # Glassmorphic dashboard template
│   │   ├── style.css       # Responsive styling properties
│   │   ├── app.js          # Autocomplete search & API fetch orchestration
│   │   └── nse_companies.json # Complete dataset of 2,361 equities
│   ├── config.py           # Loads API configurations
│   ├── api_client.py       # Yahoo Finance live quote resolver
│   ├── ai_client.py        # Gemini API & local analysis fallbacks
│   ├── utils.py            # Autocorrect & search string resolvers
│   ├── server.py           # Flask server API endpoints
│   └── main.py             # Server launcher & background threads
├── data/
│   └── api_cache.json      # Offline request cache
├── tests/                  # Pytest verification suites
├── .env.example
├── requirements.txt
└── README.md
```

---

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer"/>
</div>

<div align="center">
  Made with 💙 by <strong>Shabber (Team Lead), Surendra, Dheeraj</strong>
</div>


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
