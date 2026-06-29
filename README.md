<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Movie%20Success%20Prediction&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=AI-Powered%20Box%20Office%20Forecasting%20Platform&descSize=18&descAlignY=55" width="100%" />
</p>

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=for-the-badge&logo=python&logoColor=white&labelColor=1a1a2e)](https://python.org)
[![Flask](https://img.shields.io/badge/Flask-2.3%2B-000000?style=for-the-badge&logo=flask&logoColor=white&labelColor=1a1a2e)](https://flask.palletsprojects.com)
[![License](https://img.shields.io/badge/License-MIT-00C896?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=1a1a2e)](LICENSE)
[![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white&labelColor=1a1a2e)](Dockerfile)
[![XGBoost](https://img.shields.io/badge/XGBoost-Enabled-EB5424?style=for-the-badge&logo=xgboost&logoColor=white&labelColor=1a1a2e)](https://xgboost.ai)
[![LightGBM](https://img.shields.io/badge/LightGBM-Enabled-20B2AA?style=for-the-badge&logo=lightgbm&logoColor=white&labelColor=1a1a2e)](https://lightgbm.readthedocs.io)

<br>

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=00C896&center=true&vCenter=true&width=600&lines=Predict+Box+Office+Success+with+AI;Compare+6+ML+Algorithms+in+Real-Time;Interactive+EDA+%26+Visual+Analytics;Glassmorphism+UI+with+Dark+Mode" alt="Typing SVG" />

</div>

---

## 🎬 Overview

**Movie Success Prediction** is a production-grade, full-stack AI web application that empowers film studios, producers, and data enthusiasts to forecast movie box office performance using cutting-edge machine learning. Built with a modern glassmorphism UI and powered by six robust ML algorithms, the platform delivers real-time predictions, comprehensive exploratory data analysis, and automated report generation — all without requiring a database.

---

## 🏗️ System Architecture

```mermaid
flowchart TB
    subgraph CLIENT["🖥️ Client Layer"]
        A[Browser<br/>Chrome/Firefox/Safari]
        B[Mobile<br/>Responsive UI]
    end

    subgraph APP["⚡ Flask Application Layer"]
        C[Flask Web Server<br/>Port 5000]
        D[Jinja2 Templates<br/>Glassmorphism UI]
        E[Static Assets<br/>CSS/JS/Charts]
    end

    subgraph CORE["🧠 Core Engine"]
        F[Predictor Engine<br/>predictor.py]
        G[Data Analyzer<br/>analyzer.py]
        H[Utilities<br/>utils.py]
    end

    subgraph ML["🤖 ML Pipeline"]
        I[Logistic Regression]
        J[Decision Tree]
        K[Random Forest]
        L[XGBoost]
        M[LightGBM]
        N[CatBoost]
        O[Model Comparator<br/>Auto-select Best]
    end

    subgraph STORAGE["💾 Storage Layer"]
        P[JSON Files<br/>users / sessions]
        Q[Uploads Directory<br/>CSV Datasets]
        R[Models Directory<br/>.pkl / .joblib]
        S[Reports Directory<br/>HTML/JSON/TXT]
    end

    A --> C
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
    C --> H
    F --> I & J & K & L & M & N
    F --> O
    G --> Q
    H --> P
    F --> R
    G --> S
    O --> S

    style CLIENT fill:#1a1a2e,stroke:#00c896,color:#fff
    style APP fill:#16213e,stroke:#e94560,color:#fff
    style CORE fill:#0f3460,stroke:#533483,color:#fff
    style ML fill:#1a1a2e,stroke:#00c896,color:#fff
    style STORAGE fill:#16213e,stroke:#e94560,color:#fff
```

---

## 🔄 Data Flow Pipeline

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Web UI
    participant Auth as Auth Manager
    participant Upload as CSV Upload Handler
    participant Validator as Data Validator
    participant Analyzer as EDA Analyzer
    participant ML as ML Engine
    participant Report as Report Generator

    User->>UI: Register / Login
    UI->>Auth: Validate Credentials
    Auth-->>UI: JWT Session Token
    Note over UI,Auth: JSON-based user storage

    User->>UI: Upload CSV Dataset
    UI->>Upload: Stream File
    Upload->>Validator: Auto-detect Columns
    Validator->>Validator: Check Schema<br/>(budget, revenue, genre, etc.)
    alt Validation Failed
        Validator-->>UI: ❌ Error: Missing Columns
    else Validation Passed
        Validator-->>UI: ✅ Dataset Ready
    end

    User->>UI: Request Analytics
    UI->>Analyzer: Trigger EDA
    Analyzer->>Analyzer: Correlation Matrix
    Analyzer->>Analyzer: Distribution Metrics
    Analyzer->>Analyzer: Genre Insights
    Analyzer-->>UI: Plotly Charts + Stats

    User->>UI: Run Prediction
    UI->>ML: Send Movie Features
    ML->>ML: Train All 6 Models
    ML->>ML: Cross-Validation
    ML->>ML: Auto-Select Best Model
    ML-->>UI: Success Probability + Confidence

    User->>UI: Generate Report
    UI->>Report: Compile Results
    Report->>Report: HTML / JSON / TXT Export
    Report-->>UI: 📥 Download Link
```

---

## 🧠 Machine Learning Pipeline

```mermaid
flowchart LR
    subgraph INPUT["📥 Input Data"]
        A1[Raw CSV]
        A2[Feature Columns<br/>budget, genre, runtime]
        A3[Target Variable<br/>revenue / success_flag]
    end

    subgraph PREP["🔧 Preprocessing"]
        B1[Missing Value<br/>Imputation]
        B2[Categorical<br/>Encoding]
        B3[Feature<br/>Scaling]
        B4[Train/Test<br/>Split 80/20]
    end

    subgraph TRAIN["🏋️ Training Phase"]
        C1[Logistic Regression]
        C2[Decision Tree]
        C3[Random Forest]
        C4[XGBoost]
        C5[LightGBM]
        C6[CatBoost]
    end

    subgraph EVAL["📊 Evaluation"]
        D1[Accuracy]
        D2[Precision / Recall]
        D3[F1-Score]
        D4[ROC-AUC]
        D5[Cross-Validation<br/>k-Fold]
    end

    subgraph OUTPUT["🎯 Output"]
        E1[Best Model<br/>Auto-Selected]
        E2[Success Probability<br/>0.0 - 1.0]
        E3[Feature<br/>Importance]
        E4[Confusion<br/>Matrix]
    end

    A1 --> A2 --> A3
    A3 --> B1 --> B2 --> B3 --> B4
    B4 --> C1 & C2 & C3 & C4 & C5 & C6
    C1 & C2 & C3 & C4 & C5 & C6 --> D1 & D2 & D3 & D4 & D5
    D1 & D2 & D3 & D4 & D5 --> E1
    E1 --> E2 & E3 & E4

    style INPUT fill:#1a1a2e,stroke:#00c896,color:#fff
    style PREP fill:#16213e,stroke:#e94560,color:#fff
    style TRAIN fill:#0f3460,stroke:#533483,color:#fff
    style EVAL fill:#1a1a2e,stroke:#00c896,color:#fff
    style OUTPUT fill:#16213e,stroke:#e94560,color:#fff
```

---

## ✨ Feature Matrix

| Feature | Description | Status |
|---------|-------------|--------|
| 🤖 **6 ML Algorithms** | Logistic Regression, Decision Tree, Random Forest, XGBoost, LightGBM, CatBoost | ✅ Active |
| 📤 **Smart CSV Upload** | Auto column detection, schema validation, error feedback | ✅ Active |
| 📊 **Interactive EDA** | Correlation heatmaps, distribution plots, genre breakdowns | ✅ Active |
| 📈 **Real-time Charts** | Plotly & Chart.js powered visualizations | ✅ Active |
| 📑 **Report Export** | Downloadable HTML, JSON, and TXT reports | ✅ Active |
| 🔐 **User Management** | Secure registration, login, profile editing | ✅ Active |
| 🌓 **Theme System** | Full light/dark mode toggle with persistent preference | ✅ Active |
| 🎨 **Premium UI** | Glassmorphism, Claymorphism, Frosted Glass design | ✅ Active |
| 🐳 **Docker Ready** | Single-command containerized deployment | ✅ Active |
| ☁️ **Hugging Face** | Spaces-compatible Dockerfile included | ✅ Active |

---

## 🛠️ Technology Stack

```mermaid
flowchart TD
    subgraph FRONTEND["🎨 Frontend"]
        F1[HTML5 + Jinja2]
        F2[CSS3 / Glassmorphism]
        F3[JavaScript ES6+]
        F4[Chart.js]
        F5[Plotly.js]
    end

    subgraph BACKEND["⚙️ Backend"]
        B1[Python 3.11+]
        B2[Flask 2.3+]
        B3[Werkzeug]
        B4[JWT Sessions]
    end

    subgraph ML_STACK["🧠 ML & Data"]
        M1[Scikit-learn]
        M2[XGBoost]
        M3[LightGBM]
        M4[CatBoost]
        M5[Pandas]
        M6[NumPy]
    end

    subgraph DEVOPS["🚀 DevOps"]
        D1[Docker]
        D2[Gunicorn]
        D3[GitHub Actions<br/>CI/CD Ready]
    end

    FRONTEND --> BACKEND
    BACKEND --> ML_STACK
    BACKEND --> DEVOPS

    style FRONTEND fill:#1a1a2e,stroke:#00c896,color:#fff
    style BACKEND fill:#16213e,stroke:#e94560,color:#fff
    style ML_STACK fill:#0f3460,stroke:#533483,color:#fff
    style DEVOPS fill:#1a1a2e,stroke:#00c896,color:#fff
```

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Runtime** | Python 3.11+ | High-performance async backend |
| **Framework** | Flask | Lightweight WSGI web framework |
| **ML Core** | Scikit-learn, XGBoost, LightGBM, CatBoost | Model training & inference |
| **Data Processing** | Pandas, NumPy | Data manipulation & numerical ops |
| **Visualization** | Plotly, Chart.js | Interactive charts & dashboards |
| **Authentication** | Werkzeug + JSON Storage | Secure password hashing, session management |
| **Deployment** | Docker, Gunicorn | Containerization & production serving |

---

## 📁 Project Structure

```mermaid
flowchart TD
    ROOT["📦 Movie-Success-Prediction/"]

    ROOT --> APP["🐍 app.py<br/>Main Flask Application"]
    ROOT --> PRED["🧠 predictor.py<br/>ML Prediction Engine"]
    ROOT --> ANA["📊 analyzer.py<br/>EDA & Analytics"]
    ROOT --> UTIL["🔧 utils.py<br/>Helpers & Utilities"]
    ROOT --> REQ["📋 requirements.txt<br/>Dependencies"]
    ROOT --> DOCK["🐳 Dockerfile<br/>Container Config"]
    ROOT --> INSTL["💻 install.sh / install.bat<br/>Auto Installers"]

    ROOT --> DATA["💾 data/<br/>JSON Storage"]
    ROOT --> UP["📤 uploads/<br/>CSV Uploads"]
    ROOT --> REP["📑 reports/<br/>Generated Reports"]
    ROOT --> MOD["🤖 models/<br/>Trained ML Models"]
    ROOT --> TPL["🎨 templates/<br/>HTML Jinja2 Templates"]
    ROOT --> STA["✨ static/<br/>CSS, JS, Assets"]

    DATA --> D1[users.json]
    DATA --> D2[sessions.json]
    UP --> U1[dataset_001.csv]
    UP --> U2[dataset_002.csv]
    REP --> R1[report_001.html]
    REP --> R2[report_001.json]
    MOD --> M1[best_model.pkl]
    MOD --> M2[random_forest.joblib]

    style ROOT fill:#1a1a2e,stroke:#00c896,color:#fff
    style APP fill:#16213e,stroke:#e94560,color:#fff
    style PRED fill:#0f3460,stroke:#533483,color:#fff
    style ANA fill:#0f3460,stroke:#533483,color:#fff
    style UTIL fill:#0f3460,stroke:#533483,color:#fff
    style DATA fill:#1a1a2e,stroke:#00c896,color:#fff
    style UP fill:#1a1a2e,stroke:#00c896,color:#fff
    style REP fill:#1a1a2e,stroke:#00c896,color:#fff
    style MOD fill:#1a1a2e,stroke:#00c896,color:#fff
    style TPL fill:#16213e,stroke:#e94560,color:#fff
    style STA fill:#16213e,stroke:#e94560,color:#fff
```

---

## 🚀 Installation Guide

### 🐧 Linux (Kali Linux / Ubuntu / Debian)

```bash
# 1. Clone the repository
git clone https://github.com/issu321/Movie-Success-Prediction.git
cd Movie-Success-Prediction

# 2. Make installer executable
chmod +x install.sh

# 3. Run automated installer
./install.sh

# 4. Activate virtual environment & launch
source venv/bin/activate
python app.py
```

### 🪟 Windows 11 / 10

```cmd
:: 1. Clone the repository
git clone https://github.com/issu321/Movie-Success-Prediction.git
cd Movie-Success-Prediction

:: 2. Run automated installer
install.bat

:: 3. Launch application
venv\Scripts\python.exe app.py
```

### 🐳 Docker (Cross-Platform)

```bash
# Build image
docker build -t movie-predict .

# Run container
docker run -p 5000:5000 --name movie-predict movie-predict

# Or with persistent volumes
docker run -p 5000:5000 \
  -v $(pwd)/data:/app/data \
  -v $(pwd)/uploads:/app/uploads \
  -v $(pwd)/reports:/app/reports \
  movie-predict
```

### ☁️ Hugging Face Spaces

```bash
# Simply use the provided Dockerfile
# Push to Hugging Face Spaces with:
git lfs install
git add .
git commit -m "Deploy to Spaces"
git push
```

---

## 🎮 Usage Workflow

```mermaid
flowchart TD
    START([🚀 Start]) --> REG{New User?}
    REG -->|Yes| SIGNUP[📝 Register Account]
    REG -->|No| LOGIN[🔐 Login]
    SIGNUP --> LOGIN
    LOGIN --> DASH[🏠 Dashboard]

    DASH --> UPLOAD[📤 Upload CSV Dataset]
    DASH --> PREDICT[🔮 Predict Movie]
    DASH --> ANALYTICS[📊 View Analytics]
    DASH --> REPORTS[📑 Generate Reports]
    DASH --> PROFILE[👤 Edit Profile]

    UPLOAD --> VALIDATE{Valid CSV?}
    VALIDATE -->|No| ERROR[❌ Show Errors] --> UPLOAD
    VALIDATE -->|Yes| SUCCESS[✅ Dataset Loaded] --> DASH

    PREDICT --> INPUT[🎬 Enter Movie Features] --> RUN_ML[⚙️ Run ML Pipeline] --> RESULTS[📈 View Predictions]

    ANALYTICS --> EDA[📊 Correlation Matrix] --> DIST[📉 Distribution Charts] --> GENRE[🎭 Genre Insights]

    REPORTS --> SELECT[📋 Select Format] --> GEN[🔄 Generate] --> DOWNLOAD[⬇️ Download File]

    RESULTS --> DASH
    EDA --> DASH
    GENRE --> DASH
    DOWNLOAD --> DASH
    PROFILE --> DASH

    style START fill:#00c896,stroke:#fff,color:#1a1a2e
    style DASH fill:#1a1a2e,stroke:#00c896,color:#fff
    style UPLOAD fill:#16213e,stroke:#e94560,color:#fff
    style PREDICT fill:#0f3460,stroke:#533483,color:#fff
    style ANALYTICS fill:#0f3460,stroke:#533483,color:#fff
    style REPORTS fill:#0f3460,stroke:#533483,color:#fff
    style SUCCESS fill:#00c896,stroke:#fff,color:#1a1a2e
    style ERROR fill:#e94560,stroke:#fff,color:#fff
```

### Step-by-Step

| Step | Action | Details |
|------|--------|---------|
| **1** | 📝 **Register / Login** | Create a secure account or sign in. No email verification required. |
| **2** | 📤 **Upload Dataset** | Upload a CSV with movie data. The system auto-detects columns and validates the schema. |
| **3** | 🔮 **Predict** | Navigate to the Predict page, input movie features, and run the AI engine. |
| **4** | 📊 **Analytics** | Explore comprehensive EDA with correlation matrices, histograms, and genre breakdowns. |
| **5** | 📑 **Reports** | Export your analysis as HTML, JSON, or TXT reports with one click. |

---

## 📋 Supported CSV Schema

```mermaid
flowchart LR
    CSV["📄 movie_dataset.csv"] --> BUDGET["💰 budget<br/>Production budget<br/>Numeric"]
    CSV --> REVENUE["💵 revenue<br/>Box office revenue<br/>Numeric"]
    CSV --> GENRE["🎭 genre<br/>Movie genre<br/>Categorical"]
    CSV --> RUNTIME["⏱️ runtime<br/>Duration in minutes<br/>Numeric"]
    CSV --> RATING["⭐ rating / vote_average<br/>Audience rating<br/>Numeric 0-10"]
    CSV --> VOTES["🗳️ vote_count<br/>Number of votes<br/>Integer"]
    CSV --> POP["🔥 popularity<br/>Popularity score<br/>Numeric"]
    CSV --> DATE["📅 release_date<br/>YYYY-MM-DD<br/>Date"]
    CSV --> CAST["🎬 cast / director<br/>Popularity metrics<br/>Categorical"]
    CSV --> COMPANY["🏢 production_company<br/>Production house<br/>Categorical"]

    style CSV fill:#1a1a2e,stroke:#00c896,color:#fff
    style BUDGET fill:#16213e,stroke:#e94560,color:#fff
    style REVENUE fill:#16213e,stroke:#e94560,color:#fff
    style GENRE fill:#0f3460,stroke:#533483,color:#fff
    style RUNTIME fill:#0f3460,stroke:#533483,color:#fff
    style RATING fill:#16213e,stroke:#e94560,color:#fff
    style VOTES fill:#16213e,stroke:#e94560,color:#fff
    style POP fill:#0f3460,stroke:#533483,color:#fff
    style DATE fill:#0f3460,stroke:#533483,color:#fff
    style CAST fill:#1a1a2e,stroke:#00c896,color:#fff
    style COMPANY fill:#1a1a2e,stroke:#00c896,color:#fff
```

| Column | Type | Description | Example |
|--------|------|-------------|---------|
| `budget` | Float | Production budget in USD | `185000000` |
| `revenue` | Float | Worldwide box office revenue | `2787965087` |
| `genre` | String | Primary movie genre | `Action, Sci-Fi` |
| `runtime` | Integer | Duration in minutes | `162` |
| `rating` / `vote_average` | Float | Audience rating (0-10) | `7.8` |
| `vote_count` | Integer | Total number of votes | `25000` |
| `popularity` | Float | TMDB-style popularity score | `150.5` |
| `release_date` | Date | Theatrical release date | `2023-07-21` |
| `cast` / `director` | String | Key cast or director names | `Christopher Nolan` |
| `production_company` | String | Production house name | `Warner Bros.` |

> ⚠️ **Note:** The system uses **fuzzy column matching** — variations like `budget`, `production_budget`, or `film_budget` are automatically detected.

---

## ⚙️ Environment Configuration

```mermaid
flowchart LR
    ENV["🌍 Environment Variables"] --> SECRET["🔑 SECRET_KEY<br/>Flask session encryption"]
    ENV --> PORT["🌐 PORT<br/>Server bind port"]
    ENV --> DEBUG["🐛 FLASK_DEBUG<br/>Development mode"]

    SECRET --> DEFAULT1["Default: movie-success-prediction-secret-key-2024"]
    PORT --> DEFAULT2["Default: 5000"]
    DEBUG --> DEFAULT3["Default: False"]

    style ENV fill:#1a1a2e,stroke:#00c896,color:#fff
    style SECRET fill:#16213e,stroke:#e94560,color:#fff
    style PORT fill:#0f3460,stroke:#533483,color:#fff
    style DEBUG fill:#0f3460,stroke:#533483,color:#fff
    style DEFAULT1 fill:#1a1a2e,stroke:#00c896,color:#fff
    style DEFAULT2 fill:#1a1a2e,stroke:#00c896,color:#fff
    style DEFAULT3 fill:#1a1a2e,stroke:#00c896,color:#fff
```

| Variable | Description | Default Value |
|----------|-------------|---------------|
| `SECRET_KEY` | Flask secret key for session management & CSRF protection | `movie-success-prediction-secret-key-2024` |
| `PORT` | HTTP server port | `5000` |
| `FLASK_DEBUG` | Enable debug mode (auto-reload, detailed errors) | `False` |

```bash
# .env example
SECRET_KEY=your-super-secret-key-here
PORT=8080
FLASK_DEBUG=False
```

---

## 🚀 Deployment Options

```mermaid
flowchart TD
    DEPLOY["🚀 Deploy"] --> LOCAL["💻 Local<br/>python app.py"]
    DEPLOY --> DOCKER["🐳 Docker<br/>docker run -p 5000:5000"]
    DEPLOY --> HF["☁️ Hugging Face<br/>Spaces"]
    DEPLOY --> VPS["🖥️ VPS / Cloud<br/>Gunicorn + Nginx"]

    LOCAL --> ACCESS["http://localhost:5000"]
    DOCKER --> ACCESS
    HF --> ACCESS_HF["https://huggingface.co/spaces/YOUR_NAME"]
    VPS --> ACCESS_PROD["https://your-domain.com"]

    style DEPLOY fill:#1a1a2e,stroke:#00c896,color:#fff
    style LOCAL fill:#16213e,stroke:#e94560,color:#fff
    style DOCKER fill:#0f3460,stroke:#533483,color:#fff
    style HF fill:#16213e,stroke:#e94560,color:#fff
    style VPS fill:#0f3460,stroke:#533483,color:#fff
    style ACCESS fill:#00c896,stroke:#fff,color:#1a1a2e
    style ACCESS_HF fill:#00c896,stroke:#fff,color:#1a1a2e
    style ACCESS_PROD fill:#00c896,stroke:#fff,color:#1a1a2e
```

| Platform | Command | Best For |
|----------|---------|----------|
| **Local Development** | `python app.py` | Development & testing |
| **Docker** | `docker run -p 5000:5000 movie-predict` | Consistent environments |
| **Hugging Face Spaces** | Push Dockerfile | Free GPU hosting & demos |
| **Production VPS** | `gunicorn -w 4 -b 0.0.0.0:5000 app:app` | Scalable production |

---

## 🎨 UI Theme Showcase

```mermaid
flowchart LR
    subgraph LIGHT["☀️ Light Mode"]
        L1[Glassmorphism Cards]
        L2[Soft Shadows]
        L3[White Frosted Background]
    end

    subgraph DARK["🌙 Dark Mode"]
        D1[Neon Accents]
        D2[Deep Space Background]
        D3[Glowing Borders]
    end

    USER["👤 User"] --> TOGGLE["🔄 Theme Toggle"]
    TOGGLE --> LIGHT
    TOGGLE --> DARK
    LIGHT --> PERSIST["💾 Auto-saved Preference"]
    DARK --> PERSIST

    style USER fill:#1a1a2e,stroke:#00c896,color:#fff
    style TOGGLE fill:#16213e,stroke:#e94560,color:#fff
    style LIGHT fill:#f0f0f0,stroke:#333,color:#1a1a2e
    style DARK fill:#1a1a2e,stroke:#00c896,color:#fff
    style PERSIST fill:#0f3460,stroke:#533483,color:#fff
```

---

## 📊 Model Comparison Matrix

| Algorithm | Type | Strengths | Best For |
|-----------|------|-----------|----------|
| **Logistic Regression** | Linear | Fast, interpretable, baseline | Quick insights |
| **Decision Tree** | Tree-based | Highly interpretable, non-linear | Rule extraction |
| **Random Forest** | Ensemble | Robust, handles overfitting | General purpose |
| **XGBoost** | Gradient Boosting | High accuracy, regularization | Competition-grade |
| **LightGBM** | Gradient Boosting | Fast training, large datasets | Speed-critical |
| **CatBoost** | Gradient Boosting | Superior categorical handling | Rich genre data |

---

## 🤝 Contributing

```mermaid
flowchart TD
    FORK["🍴 Fork Repository"] --> CLONE["💻 Clone Locally"]
    CLONE --> BRANCH["🌿 Create Feature Branch"]
    BRANCH --> CODE["⌨️ Write Code"]
    CODE --> TEST["🧪 Run Tests"]
    TEST --> COMMIT["💾 Commit Changes"]
    COMMIT --> PUSH["📤 Push to GitHub"]
    PUSH --> PR["🔃 Open Pull Request"]
    PR --> REVIEW["👀 Code Review"]
    REVIEW --> MERGE["✅ Merge to Main"]

    style FORK fill:#1a1a2e,stroke:#00c896,color:#fff
    style CLONE fill:#16213e,stroke:#e94560,color:#fff
    style BRANCH fill:#0f3460,stroke:#533483,color:#fff
    style CODE fill:#1a1a2e,stroke:#00c896,color:#fff
    style TEST fill:#16213e,stroke:#e94560,color:#fff
    style COMMIT fill:#0f3460,stroke:#533483,color:#fff
    style PUSH fill:#1a1a2e,stroke:#00c896,color:#fff
    style PR fill:#16213e,stroke:#e94560,color:#fff
    style REVIEW fill:#0f3460,stroke:#533483,color:#fff
    style MERGE fill:#00c896,stroke:#fff,color:#1a1a2e
```

---

## 📜 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

### 🌟 Show Your Support

If this project helped you, please ⭐ the repository!

[![GitHub stars](https://img.shields.io/github/stars/issu321/Movie-Success-Prediction?style=social)](https://github.com/issu321/Movie-Success-Prediction/stargazers)

---

**Built with ❤️ by [issu321](https://github.com/issu321)**

📧 **GitHub:** [github.com/issu321](https://github.com/issu321)  
🌐 **Portfolio:** [issu321.github.io/issu321](https://issu321.github.io/issu321)  
📦 **Repository:** [github.com/issu321/Movie-Success-Prediction](https://github.com/issu321/Movie-Success-Prediction)

<br>

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer&text=Happy%20Predicting!%20🎬&fontSize=30&fontColor=ffffff&animation=twinkling&fontAlignY=65" width="100%" />

</div>
