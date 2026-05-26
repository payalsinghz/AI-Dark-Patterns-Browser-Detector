# 🛡️ AI Dark Patterns Browser Detector

An AI-powered browser extension that detects deceptive design practices (Dark Patterns) on websites in real time using Natural Language Processing (NLP) and Machine Learning. Built with **Python**, **XGBoost**, **JavaScript**, and **Chrome Extension APIs**, the system identifies manipulative UI elements such as urgency cues, hidden costs, and misleading messaging to help users make informed decisions online.

---

## 🚀 Overview

Dark patterns are deceptive user interface techniques designed to manipulate user behavior. This project leverages machine learning and NLP to automatically identify and flag such patterns while users browse the web.

Developed as part of the **Dark Patterns Buster Hackathon (IIT-BHU)** for the **Ministry of Consumer Affairs**, the solution advanced to the **Final Round** and achieved a **91% F1-Score** on a custom-built dataset.

### Key Highlights

- Real-time dark pattern detection on webpages
- NLP-powered content analysis
- XGBoost classification model
- Chrome Extension integration
- 91% F1-score detection accuracy
- Custom dataset of 5,000+ labeled samples
- Automated webpage content extraction
- User-friendly browser notifications and alerts

---

## 🏗️ Tech Stack

| Category | Technology |
|-----------|------------|
| Programming Language | Python |
| Machine Learning | XGBoost |
| NLP | NLTK, Scikit-learn |
| Data Processing | Pandas, NumPy |
| Frontend | JavaScript, HTML, CSS |
| Browser Integration | Chrome Extension API |
| Data Collection | Web Scraping |
| Model Evaluation | F1-Score, Precision, Recall |

---

## 📂 Project Structure

```text
AI-Dark-Patterns-Browser-Detector/
│
├── extension/
│   ├── manifest.json
│   ├── popup/
│   ├── content_scripts/
│   └── background/
│
├── ml/
│   ├── training/
│   ├── inference/
│   └── models/
│
├── dataset/
│
├── scraper/
│
├── notebooks/
│
├── requirements.txt
└── README.md
```

---

## ✨ Features

### 🔍 Dark Pattern Detection

Detects common deceptive patterns including:

- False Urgency
- Countdown Timers
- Scarcity Manipulation
- Hidden Costs
- Misdirection
- Confirm Shaming
- Forced Actions
- Misleading Messaging

### 🤖 Machine Learning Engine

- NLP-based feature extraction
- XGBoost classification model
- Real-time webpage inference
- High-accuracy prediction pipeline

### 🌐 Browser Extension

- Live webpage scanning
- Instant dark pattern alerts
- Lightweight browser integration
- User-friendly interface

### 📊 Dataset & Training

- Custom dataset of 5,000+ labeled samples
- Web scraping and data collection pipeline
- Feature engineering and preprocessing
- Model evaluation and optimization

---

## 🧠 System Architecture

```text
Webpage Content
       │
       ▼
Content Extraction
       │
       ▼
Text Preprocessing
       │
       ▼
NLP Feature Engineering
       │
       ▼
XGBoost Classifier
       │
       ▼
Dark Pattern Detection
       │
       ▼
Browser Alert & Warning
```

---

## 🎯 Detection Categories

| Category | Description |
|-----------|-------------|
| Urgency | Fake time pressure to force quick decisions |
| Scarcity | Artificial stock limitations |
| Hidden Costs | Charges revealed late in checkout |
| Misdirection | Distracting users from intended actions |
| Confirm Shaming | Guilt-inducing opt-out messages |
| Forced Continuity | Difficult cancellation processes |
| Obstruction | Unnecessarily complex user flows |

---

## 📈 Model Performance

| Metric | Score |
|----------|--------|
| F1 Score | 91% |
| Precision | High |
| Recall | High |
| Classification Model | XGBoost |

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/payalsinghz/AI-Dark-Patterns-Browser-Detector.git
cd AI-Dark-Patterns-Browser-Detector
```

### Create Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔧 Train the Model

```bash
python train.py
```

---

## 🌐 Load Chrome Extension

1. Open Chrome Browser
2. Navigate to:

```text
chrome://extensions
```

3. Enable **Developer Mode**
4. Click **Load Unpacked**
5. Select the extension directory
6. Start browsing and receive real-time dark pattern alerts

---

## 📊 Dataset Creation

The training dataset was built by:

- Scraping e-commerce and service websites
- Identifying deceptive UI patterns
- Manual annotation and labeling
- Data cleaning and balancing

### Dataset Statistics

- 5,000+ labeled samples
- Multiple dark pattern categories
- Balanced classification dataset

---

## 🧪 Testing

Run tests:

```bash
pytest
```

---

## 🏆 Achievement

Qualified for the **Final Round** of the **Dark Patterns Buster Hackathon (IIT-BHU)** organized for the **Ministry of Consumer Affairs**, showcasing the system's practical application in consumer protection and responsible AI.

---

## 🔮 Future Enhancements

- Deep Learning-based Detection Models
- Multilingual Dark Pattern Detection
- Explainable AI Predictions
- Cross-Browser Support (Firefox, Edge)
- Visual UI Analysis with Computer Vision
- Crowdsourced Pattern Reporting

---

## 👩‍💻 Author

**Payal Singh**

GitHub: https://github.com/payalsinghz

---

## ⭐ Support

If you found this project useful, consider giving it a **Star ⭐** on GitHub.