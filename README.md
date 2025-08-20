# 🎤 Club Audition Registration Bot

An automated audition workflow bot for clubs that handles **registrations, duplicate checks, portfolio analysis, and candidate shortlisting**.  
This bot integrates **Telegram, Google Sheets, Google Forms, Google Drive, and AI evaluation** into a single seamless pipeline.

---

## ⚡ Features
- 🤖 Responds automatically on Telegram when someone sends `"Hy"`.
- 📋 Shares Google Form link for auditions.
- 📑 Stores responses in Google Sheets (`Audition Database`).
- 🔍 Checks for duplicate entries by **Registration No**.
- 📂 Reads portfolios from Google Drive.
- 🧠 Uses AI to evaluate and tag the **best candidates**.
- 🏷 Updates Google Sheets with `"Duplicate"` or `"Best Candidate"` tags.

---

## 🏗 Workflow Overview

### **1. Telegram Path**
- **Trigger**: User sends `"Hy"`.
- **Action**: Bot replies with welcome message + Google Form link.  

**Form URL:**  
[Audition Form](https://docs.google.com/forms/d/e/1FAIpQLSfNN0RhwcHG0rPAklWWDQ7K69jDV29BfBlx3sGbx-xRmmO18g/viewform?usp=header)

---

### **2. Google Sheets Path**
- **Trigger**: New row added in `Audition Database`.
- **Steps**:
  1. Check for duplicates by **Registration No**.
  2. If duplicate → Update `"Flag"` column as `"Duplicate"`.
  3. If not duplicate → Read portfolio file from Google Drive.
  4. AI evaluates portfolio → Tags `"Best Candidate"` in sheet.

---

## 🔄 Workflow Structure

### **Entry Points (Triggers)**
1. **Telegram Message Received**  
   - Trigger: `"Hy"`  
   - Action: Send welcome + form link  

2. **Google Sheets New Row Added**  
   - Trigger: New audition response  
   - Action: Validate and process response  

---

### **Actions**
1. **Send Form Link on Telegram**  
2. **Find Duplicate Entry (Sheets Lookup)**  
3. **Logic Node → Duplicate / Not Duplicate**  
4. **Read Portfolio from Google Drive**  
5. **Update Row in Google Sheets (Flag Duplicate)**  
6. **AI Portfolio Evaluation**  
7. **Update Row in Google Sheets (Tag Best Candidate)**  

---

## 📑 Spreadsheet Details
- **Spreadsheet ID**: `1WGC7VT0fn68amVBWk3GLJl9r9Y_EcBa1zAcWAoWKaJ8`  
- **Sheet Name**: `Form responses 1`  
- **Columns**:  
  - Timestamp  
  - Name  
  - Year  
  - Branch  
  - Specialization  
  - Section  
  - Registration No  
  - Email  
  - Phone  
  - Team  
  - Portfolio Link  
  - Flag  

---

## 🔐 Authentication
- **Telegram**: `68a1984b579d74a2f899f569`  
- **Google Services**: `68502790425d3e94d81f6fae`  

---

## 🚀 How It Works
1. Applicant says **"Hy"** → Receives form link.  
2. Applicant fills Google Form → Response stored in Sheets.  
3. System checks for duplicates → Updates sheet.  
4. Portfolio analyzed → AI tags best candidates.  
5. Final results available in Google Sheets.  

---

## 📌 Notes
- **Ask for Confirmation**: Disabled (bot works autonomously).  
- **Greeting Message**: Can be customized in Telegram Send Action.  
- **AI Evaluation**: Uses uploaded portfolio links for assessment.  

---

## 📝 License
This project is for internal club use. Customize freely for your organization.
