# 🎯 Placement Readiness System

A Flask-based web application that helps students evaluate their placement readiness by analyzing scores across key skill areas and matching them against company-specific requirements.

---

## ✨ Features

- **User Authentication** — Register and login to track your personal progress
- **Skill Score Entry** — Input scores for Aptitude, Coding, Technical, and Communication
- **Smart Evaluation** — Identifies weaknesses and provides targeted course recommendations
- **Company Eligibility** — Checks your scores against real company cutoffs (TCS, Infosys, Amazon, and more)
- **Progress Tracker** — View your historical score trends over time
- **Admin Panel** — Add custom companies with their own cutoff criteria

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Flask |
| Database | SQLite (via `sqlite3`) |
| Frontend | HTML, CSS (Jinja2 templates) |

---

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- pip

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/placement-readiness-system.git
cd placement-readiness-system

# Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # macOS/Linux

# Install dependencies
pip install flask

# Run the application
python app.py
```

Open your browser at **http://127.0.0.1:5000**

---

## 📁 Project Structure

```
placement-readiness-system/
├── app.py                  # Flask application & routes
├── database.db             # SQLite database (auto-generated, git-ignored)
├── static/
│   └── style.css           # Application styles
└── templates/
    ├── index.html          # Landing page
    ├── register.html       # User registration
    ├── login.html          # User login
    ├── dashboard.html      # User dashboard
    ├── scores.html         # Score entry form
    ├── evaluate.html       # Evaluation results & recommendations
    ├── progress.html       # Score history
    ├── tests.html          # Practice test links
    └── admin.html          # Admin: manage companies
```

---

## 📊 Skill Areas Evaluated

| Skill | What It Covers |
|-------|---------------|
| **Aptitude** | Quantitative, logical reasoning |
| **Coding** | DSA, problem-solving |
| **Technical** | OS, DBMS, CN, core CS subjects |
| **Communication** | Verbal & written English |

---

## 🏢 Default Company Cutoffs

| Company | Aptitude | Coding | Technical | Communication |
|---------|----------|--------|-----------|---------------|
| TCS | 60 | 50 | 55 | 60 |
| Infosys | 65 | 60 | 60 | 65 |
| Amazon | 75 | 80 | 80 | 70 |

> More companies can be added via the **Admin Panel**.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
