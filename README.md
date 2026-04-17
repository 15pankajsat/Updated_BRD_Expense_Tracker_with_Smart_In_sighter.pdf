# 💰 Expense Tracker with Smart Insights

## 📌 Project Overview

The **Expense Tracker with Smart Insights** is a simple yet intelligent web application designed to help users manage their daily expenses efficiently.

Unlike traditional expense trackers, this system uses **AI and NLP (Natural Language Processing)** to automatically understand and categorize expenses from text inputs (e.g., *"Paid ₹200 for Uber"*).

It also provides **spending predictions** and **anomaly detection** to help users make smarter financial decisions.

---

## 🚀 Features

### 🤖 AI-Based Categorization

* Automatically detects category from text input
* Example: *"Swiggy ₹300"* → Food
* Improves over time with user corrections

### 📊 Expense Prediction

* Predicts monthly spending
* Warns users before overspending
* Simple trend-based analysis

### ⚠️ Anomaly Detection

* Detects unusual or high expenses
* Flags suspicious transactions
* Rule-based + basic ML approach

### 📈 Dashboard

* Total expenses overview
* Category-wise charts
* Monthly spending summary

---

## 🎯 Project Goals

* Better control over personal finances
* Smart insights into spending habits
* Early warnings to avoid overspending

---

## 📂 Scope

### ✅ In Scope

* Add / Edit / Delete expenses
* AI-based categorization
* Expense prediction
* Anomaly detection
* Dashboard & insights
* Budget alerts

### ❌ Out of Scope

* Bank integration
* OCR / bill scanning
* Multi-user system
* Advanced AI models

---

## 🛠️ Tech Stack

| Layer    | Technology           |
| -------- | -------------------- |
| Frontend | React                |
| Backend  | FastAPI / Node.js    |
| Database | PostgreSQL / MongoDB |
| AI/ML    | Python (NLP, Pandas) |

---

## ⚙️ Functional Requirements

### 👤 User

* Register / Login

### 💸 Expense

* Add expense
* View expense list
* Filter by date/category

### 🤖 AI Features

* Auto categorization
* Monthly prediction
* Anomaly detection

### 📊 Dashboard

* Total expense
* Category charts
* Monthly graphs

---

## 📏 Success Criteria

* ~80% categorization accuracy
* Basic prediction working
* Clean and simple UI
* Application runs without errors

---

## 📁 Project Structure (Suggested)

```
expense-tracker/
│
├── backend/
├── frontend/
├── docs/
│   └── BRD.pdf
├── README.md
```

---

## 📎 Documentation

* 📄 BRD: *Expense Tracker with Smart Insights*

---

## 👨‍💻 Author

**Pankaj Shukla**

---

## ⭐ Future Improvements

* Bank API integration
* Mobile app version
* Advanced AI models
* Multi-user support

---

## 📌 How to Run (Basic)

### Backend

```
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend

```
cd frontend
npm install
npm start
```

---

✨ *This project acts as a smart financial assistant for daily budgeting.*
