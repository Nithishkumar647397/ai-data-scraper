# 🤖 AI Data Scraper — Neura Global Internship Task

## What This App Does
- Scrapes public Names, Emails, and Organization info from demo websites
- Classifies each organization as: Sports / Education / Spiritual / Business
- Uses a keyword-based AI classification model
- Displays results in a table with filter and bar chart
- Lets you download the data as a CSV file

---

## How To Run

### Step 1 — Install Python
Make sure Python 3.8+ is installed: https://www.python.org/downloads/

### Step 2 — Install Dependencies
Open terminal/command prompt in this folder and run:
```
pip install -r requirements.txt
```

### Step 3 — Run The App
```
streamlit run app.py
```

Your browser will automatically open at: http://localhost:8501

---

## How To Use The App
1. Click **"🔍 Start Scraping"** button → data gets collected and classified
2. View the results table, metrics, and bar chart
3. Click **"⬇️ Download CSV"** button → saves data to your computer

---

## Project Structure
```
app.py              ← Main Streamlit application
requirements.txt    ← Python dependencies
README.md           ← This file
```

---

## Tech Stack
| Component       | Technology           |
|----------------|----------------------|
| UI Framework    | Streamlit            |
| Web Scraping    | BeautifulSoup + Requests |
| AI Classification | Keyword-based NLP model |
| Data Handling   | Pandas               |
| Export Format   | CSV                  |

---

Built for Neura Global AIML Internship Task 🚀
