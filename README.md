# 🤖 WhatsApp AI Agent

An intelligent WhatsApp automation workflow built with **n8n**, **Groq (LLaMA)**, and the **WhatsApp Business API**. Handles multilingual messages, payment detection, spam filtering, priority routing, rate limiting, and business hours — all logged to Google Sheets.

---

## ✨ Features

| Feature | Description |
|---|---|
| 💬 **Multilingual Support** | Replies in Hindi, English, or Hinglish — matches the user's language automatically |
| 💸 **Payment Detection** | Detects UPI/payment mentions and sends a confirmation reply |
| 🚫 **Spam Filtering** | AI identifies and silently skips spam/promotional messages |
| 🔔 **Priority Routing** | Flags urgent messages with a `PRIORITY:` prefix |
| ⏱️ **Rate Limiting** | Max 3 messages per user per minute (using n8n static data) |
| 🕐 **Business Hours** | Only responds during configured business hours |
| 📊 **Google Sheets Logging** | Every message logged with sender, content, and timestamp |
| ⚠️ **Error Handling** | Sends a fallback reply if something goes wrong |

---

## 🧱 Tech Stack

- **[n8n](https://n8n.io/)** — Workflow automation (self-hosted or cloud)
- **WhatsApp Business API** (via Meta)
- **Groq** — Ultra-fast LLM inference (LLaMA 3)
- **Google Sheets** — Message logging
- **n8n Memory Buffer** — Conversation context within sessions

---

## 🗺️ Workflow Architecture

```
WhatsApp Trigger
    │
    ├── Business Hours Check
    │       └── [Outside hours] → No response
    │
    ├── Message Type Check (text only)
    │       └── [Non-text] → Skip
    │
    ├── Rate Limiter (3 req/min per user)
    │       └── [Rate limited] → Send rate-limit reply
    │
    ├── AI Agent (Groq / LLaMA)
    │       ├── Simple Memory (conversation history)
    │       └── Generates reply
    │
    ├── Send AI Reply → WhatsApp
    ├── Append Row → Google Sheets
    └── [On error] → Send Error Reply
```

---

## 🚀 Setup Guide

### Prerequisites

- n8n instance (self-hosted on Railway/VPS or n8n Cloud)
- Meta Developer Account with WhatsApp Business API access
- Groq API key → [console.groq.com](https://console.groq.com)
- Google account (for Sheets logging)

### Step 1 — Import the Workflow

1. Open your n8n instance
2. Go to **Workflows → Import**
3. Upload `whatsapp_agent.json`

### Step 2 — Configure Credentials

Set up the following credentials in n8n (**Settings → Credentials**):

| Credential | Used By |
|---|---|
| WhatsApp Business API | WhatsApp Trigger + HTTP send nodes |
| Groq API | Groq Chat Model node |
| Google Sheets OAuth2 | Append row in sheet node |

### Step 3 — Configure the Workflow

**WhatsApp Trigger node:**
- Set your Meta App's Webhook Verify Token
- Point your Meta App webhook URL to your n8n webhook endpoint

**Send reply nodes (`send ai reply`, `send error reply`, `rate limited`):**
- Update the HTTP Request URLs with your WhatsApp Business phone number ID:
  ```
  https://graph.facebook.com/v18.0/YOUR_PHONE_NUMBER_ID/messages
  ```
- Add your `Authorization: Bearer YOUR_ACCESS_TOKEN` header

**Google Sheets node:**
- Select your target spreadsheet and sheet
- Map columns: `timestamp`, `from`, `message`, `reply`

**Business Hours node:**
- Adjust the time condition to match your business timezone and hours

### Step 4 — Activate

Toggle the workflow to **Active** in n8n. Send a test WhatsApp message to verify.

---

## ⚙️ Configuration Reference

### Rate Limiter

Edit the **rate limiter** Code node to change limits:

```js
const windowMs = 60000;   // Time window in ms (default: 1 minute)
const maxRequests = 3;    // Max messages per window per user
```

### AI System Prompt

The AI Agent's behaviour is controlled by the system message in the **AI Agent** node. Current rules:

- Payment keywords → confirmation reply
- Spam/promo → silently `SKIP`
- Urgent keywords → `🔔 PRIORITY:` prefix
- Language mirroring (Hindi / English / Hinglish)
- Replies capped at ~150 words for WhatsApp readability

Customise the system prompt to match your business context.

---

## 📁 Project Structure

```
whatsapp-ai-agent/
├── whatsapp_agent.json    # n8n workflow export
└── README.md
```

---

## 🔒 Security Notes

- Never commit API keys or tokens — use n8n's built-in credential manager
- The rate limiter uses n8n static workflow data (resets on workflow restart)
- Business hours check prevents off-hours automated replies
- AI is instructed never to reveal it is a bot unless directly asked

---

## 🛠️ Built With

Made as a portfolio project for AI automation freelancing. Part of a broader stack exploring n8n, WhatsApp Business API, and LLM-powered agents for small business automation in India.

---

## 📄 License

MIT — free to use and modify. Attribution appreciated.
