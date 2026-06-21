# WhatsApp AI Lead Qualification System — Pune Real Estate

> An end-to-end AI-powered WhatsApp chatbot that automatically qualifies real estate leads, books site visits, and notifies brokers — built with n8n, Google Gemini, WhatsApp Business API, and PostgreSQL.

---

## 🎯 Project Overview

This project automates the entire lead qualification process for a real estate brokerage in Pune, India. When a potential buyer messages the WhatsApp number, an AI agent named **Aarav** engages them in a natural conversation (English/Hinglish), collects key buying information, qualifies them based on intent, and hands off high-intent leads to the human sales team.

**No human intervention required** for the qualification stage — Aarav handles it all.

---

## 🚀 Live Demo

> **Test the bot:** Send any message to the WhatsApp number and Aarav will respond within seconds.

**Sample Conversation:**

```
User:  Hi, I'm looking for a flat in Pune
Aarav: Hi! Main Aarav — kaise madad kar sakta hoon? 
       Sabse pehle, aapka budget range kya hai?

User:  50 lakh approx
Aarav: Got it — around 50 lakh. Which area or locality 
       in Pune are you looking at?

User:  Near metro areas
Aarav: When are you planning to buy?
       • Immediate (ready to buy now)
       • Within 3 months
       • 3 to 6 months
       • Just exploring for now

User:  Immediate
Aarav: Great — since you're ready to buy for self-use, 
       we can arrange a site visit. Which date and time 
       suit you? Our sales executive will call to confirm.
```

---

## 🧠 System Architecture

```
WhatsApp Message
       ↓
WhatsApp Business API (Meta)
       ↓
n8n Webhook Trigger
       ↓
Extract Message Data (Phone, Name, Text, Timestamp)
       ↓
Log to PostgreSQL (Neon)
       ↓
┌─────────────────────────────────┐
│     AI Lead Qualifier (Aarav)   │
│   Google Gemini + Chat Memory   │
│   System Prompt + Conversation  │
│   History from PostgreSQL       │
└─────────────────────────────────┘
       ↓
Parse AI Response (Structured JSON)
       ↓
┌─────────────────┬───────────────────┐
│  Human Review?  │   Lead Qualified? │
│  (RERA/Legal)   │  (Budget+Timeline)│
└────────┬────────┴────────┬──────────┘
         ↓                 ↓
  Notify Broker    ┌───────┴────────┐
  (WhatsApp)       │               │
                Qualified       Nurture
                   ↓               ↓
            Create Site      Send Follow-up
            Visit Booking    Message
            (Google Cal)
                   ↓
            Notify Broker
            + Update CRM
                   ↓
            Log Execution
            (PostgreSQL)
```

---

## ⚙️ Tech Stack

| Layer | Technology |
|---|---|
| **Automation Engine** | n8n (self-hosted / cloud) |
| **AI Model** | Google Gemini 1.5 Flash / Claude Sonnet |
| **WhatsApp API** | Meta WhatsApp Business Cloud API |
| **Memory / Database** | PostgreSQL (Neon — serverless) |
| **Calendar Integration** | Google Calendar API |
| **CRM** | Airtable |
| **Language** | JavaScript (n8n Code nodes) |
| **Deployment** | n8n Cloud |

---

## 🤖 AI Agent — Aarav

Aarav is a custom AI persona designed to sound like a real Indian sales executive:

- **Language:** Hinglish (auto-switches to English/Hindi based on user)
- **Qualification Flow:** Budget → Location → Timeline → Purpose
- **Escalation Logic:** Flags legal/RERA questions for human review
- **Memory:** Persistent conversation history per phone number
- **Output:** Structured JSON with lead data + routing flags

**Qualification Criteria:**
- Budget confirmed ✓
- Timeline = Immediate OR Within 3 Months ✓
→ **Qualified Lead** → Site Visit Booking + Broker Notification

---

## 📋 Features

- ✅ **Natural Hinglish Conversation** — feels human, not scripted
- ✅ **Persistent Memory** — remembers context across messages
- ✅ **Smart Lead Routing** — qualified vs nurture vs human review
- ✅ **Site Visit Booking** — auto-creates Google Calendar event
- ✅ **Broker Notification** — instant WhatsApp alert with lead summary
- ✅ **CRM Integration** — stores all leads in Airtable
- ✅ **Error Handling** — retry logic, error logging, broker alerts on failure
- ✅ **Execution Logging** — full audit trail in PostgreSQL

---

## 🗂️ Project Structure

```
whatsapp-lead-qualification/
│
├── workflow/
│   └── WhatsApp_Lead_Qualification_System.json   # n8n workflow (importable)
│
├── database/
│   └── schema.sql                                 # PostgreSQL table definitions
│
├── docs/
│   ├── architecture.png                           # System architecture diagram
│   ├── conversation-demo.png                      # Sample conversation screenshots
│   └── workflow-screenshot.png                    # n8n workflow canvas
│
├── prompts/
│   └── aarav-system-prompt.md                     # Full AI agent system prompt
│
└── README.md
```

---

## 🛠️ Setup Guide

### Prerequisites
- n8n account (cloud or self-hosted)
- Meta Developer Account + WhatsApp Business API access
- Google Cloud account (for Gemini API + Calendar)
- Neon account (free PostgreSQL)
- Airtable account (free tier)

### Step 1 — Import Workflow
1. Download `workflow/WhatsApp_Lead_Qualification_System.json`
2. Open n8n → **Workflows** → **Import from file**
3. Select the JSON file

### Step 2 — Set Up Database
Run the SQL in `database/schema.sql` in your Neon/PostgreSQL instance:
```sql
CREATE TABLE conversation_logs (...);
CREATE TABLE execution_logs (...);
CREATE TABLE error_logs (...);
CREATE TABLE n8n_chat_histories (...);
```

### Step 3 — Configure Credentials
Add these credentials in n8n:

| Credential | Where to get |
|---|---|
| WhatsApp Business API | Meta Developer Console |
| Google Gemini API | aistudio.google.com |
| PostgreSQL (Neon) | console.neon.tech |
| Google Calendar OAuth2 | Google Cloud Console |
| Airtable Token | airtable.com/account |

### Step 4 — Configure WhatsApp Webhook
1. In n8n, open **WhatsApp Trigger** node → copy webhook URL
2. Go to Meta Developer Console → WhatsApp → Configuration
3. Paste webhook URL + verify token → Save
4. Subscribe to **messages** webhook field

### Step 5 — Update System Prompt
1. Open **AI Lead Qualifier** node
2. Replace `[Brokerage Name]` in System Message with actual brokerage name
3. Save and Publish

---

## 📊 Database Schema

```sql
-- Stores all incoming messages
CREATE TABLE conversation_logs (
  id SERIAL PRIMARY KEY,
  phone_number TEXT,
  message_id TEXT UNIQUE,
  sender_name TEXT,
  message_text TEXT,
  direction TEXT,
  timestamp TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Stores AI conversation history (per phone number)
CREATE TABLE n8n_chat_histories (
  id SERIAL PRIMARY KEY,
  session_id TEXT,
  message JSONB,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Logs every workflow execution
CREATE TABLE execution_logs (
  id SERIAL PRIMARY KEY,
  execution_id TEXT,
  phone_number TEXT,
  lead_status TEXT,
  conversation_tag TEXT,
  llm_response TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Logs errors for debugging
CREATE TABLE error_logs (
  id SERIAL PRIMARY KEY,
  execution_id TEXT,
  node_name TEXT,
  error_message TEXT,
  phone_number TEXT,
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 🎨 n8n Workflow Preview

The workflow contains **20+ nodes** organized into logical sections:

| Section | Nodes |
|---|---|
| **Entry** | WhatsApp Trigger → Extract Data → Log Message |
| **AI Core** | Load Memory → Gemini Model → AI Lead Qualifier → Parse Response |
| **Routing** | Human Review Check → Lead Qualification Check |
| **Qualified Path** | Site Visit Booking → Broker Notification → CRM Update |
| **Nurture Path** | Tag Lead → Follow-up Message → CRM Update |
| **Error Handling** | Error Trigger → Log Error → Alert Broker |

---

## 📈 Business Impact

| Metric | Before | After |
|---|---|---|
| Response Time | Hours (manual) | < 10 seconds |
| Leads Qualified Per Day | Limited by staff | Unlimited |
| After-hours Coverage | ❌ None | ✅ 24/7 |
| Lead Data Captured | Inconsistent | 100% structured |
| Human Time on Qualification | High | Near zero |

---



---

## 👨‍💻 Author

**Aditya Sonkar**


---

## 📄 License

MIT License — free to use, modify, and distribute.

---

> Built with ❤️ to showcase real-world AI Agent + Automation engineering skills.
