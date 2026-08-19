````markdown
# 🛡️ AI-Powered Insider Threat Detection System

An AI-powered prototype for **employee behavior analysis, anomaly detection, and automated insider threat risk scoring**.

Developed during an **Information Systems Internship at Indian Oil Corporation Limited (IOCL), Bongaigaon Refinery**, this project explores the use of machine learning and behavioral analytics to identify potentially abnormal employee activity and prioritize security risks.

> **Note:** This repository contains an independent prototype using sample/synthetic data. No confidential IOCL data, internal systems, or proprietary information is included.

---

## 🚀 Overview

Insider threats can be difficult to detect because potentially risky behavior may initially appear similar to normal employee activity.

This project analyzes employee activity patterns, detects anomalous behavior, and generates a **risk score** to help prioritize potentially suspicious activity.

### Key Capabilities

- 🔍 Employee behavior analysis
- 📊 Behavioral pattern analysis
- 🚨 Anomaly detection
- ⚠️ Automated risk scoring
- 📈 Risk-based activity monitoring
- 🌐 Flask-based web application
- 💾 SQLite database integration

---

## 🧠 System Workflow

```text
Employee Activity Data
          ↓
   Data Preprocessing
          ↓
 Behavioral Feature Analysis
          ↓
   Anomaly Detection
          ↓
   Risk Score Generation
          ↓
   Risk Classification
          ↓
 Security Insights / Alerts
````

---

## 🛠️ Tech Stack

| Category             | Technologies |
| -------------------- | ------------ |
| Programming Language | Python       |
| Web Framework        | Flask        |
| Data Analysis        | Pandas       |
| Machine Learning     | Scikit-learn |
| Database             | SQLite       |
| Frontend             | HTML, CSS    |
| Version Control      | Git, GitHub  |

---

## ✨ Features

### 1. Employee Behavior Analysis

Analyzes employee activity data to identify behavioral patterns and deviations from expected activity.

### 2. Anomaly Detection

Uses machine learning techniques to identify unusual activity that may require further investigation.

### 3. Automated Risk Scoring

Generates a risk score based on behavioral and anomaly-related indicators, helping prioritize potentially suspicious activity.

### 4. Web-Based Interface

A Flask-based interface allows activity data to be processed and analyzed through the application.

### 5. Data Storage

Uses SQLite for lightweight and efficient storage of application and analysis data.

---

## 📂 Project Structure

```text
AI-Insider-Threat-Detection-System/
│
├── app.py
├── requirements.txt
├── data/
│   └── sample_data.csv
├── models/
│   └── model files
├── templates/
│   └── HTML files
├── static/
│   ├── css/
│   └── js/
├── notebooks/
│   └── analysis.ipynb
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

* Python 3.x
* pip
* Git

### Clone the Repository

```bash
git clone https://github.com/KhushieBrahma/AI-Insider-Threat-Detection-System.git
cd AI-Insider-Threat-Detection-System
```

### Create a Virtual Environment

```bash
python3 -m venv venv
```

Activate the environment:

**macOS / Linux**

```bash
source venv/bin/activate
```

**Windows**

```bash
venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Application

```bash
python app.py
```

Open the local Flask URL displayed in the terminal.

---

## 📊 Example Use Cases

The system can be used to analyze activity patterns such as:

* Login frequency
* Access behavior
* Unusual activity patterns
* Resource access
* Behavioral deviations
* Risk-related activity indicators

These signals can contribute to an overall risk score and help security teams prioritize activities for further investigation.

---

## 🔐 Security & Privacy

This project is intended for **educational and prototyping purposes**.

* No real employee information is included.
* No confidential IOCL data is included.
* No proprietary internal systems are accessed.
* Sample or synthetic data should be used for demonstrations.

---

## 🎯 Project Objectives

The primary objectives of the project were to:

1. Analyze employee behavioral patterns.
2. Detect potentially anomalous activity.
3. Develop an automated risk-scoring mechanism.
4. Provide security-oriented insights through a web interface.
5. Demonstrate the application of Python and machine learning in an enterprise environment.

---

## 🔮 Future Enhancements

* Real-time employee activity monitoring
* Advanced behavioral profiling
* Explainable AI for risk predictions
* Role-based behavioral baselines
* Real-time security dashboards
* SIEM platform integration
* Automated alert prioritization

---

## 👩‍💻 Author

**Khushie Brahma**

B.Tech Computer Science & Engineering
Vellore Institute of Technology, Bhopal

* GitHub: https://github.com/KhushieBrahma

---

## 📌 Internship Context

Developed as part of an **Information Systems Internship at Indian Oil Corporation Limited (IOCL), Bongaigaon Refinery**.

This repository contains an independent prototype created for demonstration and learning purposes and does not contain confidential company information.

```
```

