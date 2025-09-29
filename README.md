# 📌 Telegram Job Application Assistant (n8n Workflow)

This project automates job application outreach using **n8n**, **Telegram Bot**, **Google Gemini (PaLM API)**, and **Gmail**.  

It allows you to:  
- Upload your **resume via Telegram**  
- Forward a **job post/recruiter message** from LinkedIn or elsewhere  
- Automatically generate a **personalized email body & subject line** using AI  
- Extract recruiter’s **email address** from text  
- Send the email via **Gmail**  
- Get confirmation back on Telegram ✅  

---

## 🚀 Features
- 📂 **Resume Management** – Upload resume once, AI remembers it using **Memory Buffer**  
- 🤖 **AI-Powered Emails** – Google Gemini crafts personalized subject & body  
- 📧 **Auto Gmail Sending** – Emails recruiters automatically with extracted address  
- 💬 **Telegram Notifications** – Get instant confirmations (“Resume Saved” / “Email Sent ✅”)  
- 🔄 **Smart Workflow Routing** – Switch node separates file uploads from text messages  

---

## 🛠️ Tech Stack
- **n8n** (automation platform)  
- **Telegram Bot API** (resume & job post input)  
- **Google Gemini / PaLM API** (AI text generation)  
- **FlowiseAI API** (resume storage & context)  
- **Gmail API** (email delivery)  

---

## 📂 Workflow Overview
```mermaid
flowchart TD
    A[Telegram Trigger] --> B{Switch}
    B -->|File| C[Get File → FlowiseAI Upload]
    B -->|Text| D[Job Post Handling]

    C --> E[AI Agent: Save Resume] --> F[Telegram: Resume Saved]

    D --> G[AI Agent: Email Body]
    G --> H[AI Agent: Subject Line]
    H --> I[Extract Recruiter Email]
    I --> J{Valid?}
    J -->|Yes| K[Gmail: Send Email] --> L[Telegram: Email Sent ✅]
    J -->|No| M[Telegram: Ask for Email]
```

---

## ⚙️ Setup Instructions
1. **Clone Repo & Open in n8n**
   ```bash
   git clone https://github.com/your-username/telegram-job-assistant.git
   cd telegram-job-assistant
   ```
   Import the `workflow.json` into your n8n instance.

2. **Configure Credentials**
   - Create a **Telegram Bot** via [@BotFather](https://t.me/botfather)  
   - Add credentials in n8n:  
     - `Telegram API`  
     - `Google Gemini / PaLM API`  
     - `Gmail OAuth2`  
     - `FlowiseAI API` (if applicable)

3. **Deploy Workflow**
   - Ensure your n8n is publicly accessible (e.g., via **Cloudflare Tunnel**, **ngrok**, or a custom domain).  
   - Activate the workflow.  

4. **Usage**
   - Send your resume (PDF/DOCX) to the bot → Bot saves it.  
   - Forward a job post → Bot extracts recruiter’s email, generates subject + body, and sends the email automatically.  

---

## 📸 Demo
*(Add screenshots or GIFs of Telegram interaction & sent email here)*  

---

## 🔮 Future Improvements
- Error handling if no recruiter email is detected  
- Option to **send resume as attachment** in Gmail  
- Logging applications to Google Sheets or Notion  
- Support for **multiple resumes** with labels  

---

## 📜 License
MIT License – feel free to fork & adapt!  
