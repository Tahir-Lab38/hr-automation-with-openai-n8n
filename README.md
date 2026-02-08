# AI-Powered HR Automation (n8n)

This project demonstrates a real-world HR automation built using **n8n** and **OpenAI (GPT-4o-mini)**.

## 🔧 What this automation does
- Triggers when a new job application is received (Google Form → Google Sheets)
- Prevents duplicate processing using a `Processed` flag
- Uses AI to classify candidates:
  - Shortlisted
  - Needs Review
  - Rejected
- Sends automated email responses
- Updates Google Sheets after successful processing

## 🧠 Why AI is used
Rule-based logic fails when:
- Candidates use polite language while complaining
- Skills and intent are implicit

AI handles **intent understanding**, while workflow logic handles **routing and reliability**.

## 🛠 Tools Used
- n8n Cloud
- Google Forms & Google Sheets
- OpenAI GPT-4o-mini

## 📁 Files
- `workflow.json` → Exported n8n workflow
- `README.md` → Project explanation

## 🚀 Use Case
This automation can be adapted for:
- HR screening
- Customer support triage
- Lead qualification

---

Built as a portfolio project.
