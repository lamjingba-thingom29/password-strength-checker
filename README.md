# 🔐 Password Strength Checker  
A simple, clean, and beginner-friendly web app that checks the strength of any password in real time.  
Built using **HTML, CSS, and JavaScript** — perfect for learning basic web development and demonstrating cybersecurity interest.

---

## 🚀 Features

### ✔️ Real-Time Strength Evaluation  
- Checks password length  
- Uppercase & lowercase letters  
- Numbers  
- Special characters  
- Instantly updates strength meter (Weak → Strong)

### ✔️ Suggestions for Improvement  
Shows personalized tips such as:  
- “Add numbers (0–9)”  
- “Use at least 8 characters”  
- “Add special symbols (!@#$%)”

### ✔️ Built-In Strong Password Generator  
- Generates a secure 12-character password  
- Includes letters, numbers, symbols  
- Updates the strength meter instantly

### ✔️ Clean Modern UI  
- Dark theme  
- Minimal, centered layout  
- Responsive design

---

## 🛠️ Tech Stack  
- **HTML5**  
- **CSS3**  
- **JavaScript (Vanilla JS)**  
No frameworks, no backend — fully client-side.

---

## 📂 Project Structure
password-strength-checker/
│── index.html # Main UI
│── style.css # Design & styling
│── script.js # Password logic + generator
└── README.md # Project documentation

---

## 🧠 How It Works

### 🔍 1. User types a password  
JavaScript checks:  
- Length ≥ 8  
- Contains uppercase  
- Contains lowercase  
- Contains digits  
- Contains special characters  

Each condition increases the strength score → updates meter.

### ⚙️ 2. Generate Strong Password  
A button creates a 12-character secure password using:  
- A–Z  
- a–z  
- 0–9  
- !@#$%^&*()

---

## ▶️ How to Run the Project

1. Download or clone the repository:
   ```bash
   git clone https://github.com/<your-username>/password-strength-checker.git
