<div align="center">

<img src="assets/hero-banner.png" alt="WhatsApp & Gmail AI n8n Automation Banner" width="100%" />

# WhatsApp & Gmail Autonomous AI Automation Suite (n8n + WAHA + Gemini + Ollama)

[![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-FF6D5A?style=for-the-badge&logo=n8n&logoColor=white)](https://n8n.io/)
[![WAHA](https://img.shields.io/badge/WAHA-WhatsApp%20HTTP%20API-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://waha.devlike.pro/)
[![Google Gemini](https://img.shields.io/badge/Gemini-3.1%20Flash--Lite%20%7C%20TTS%20%7C%20Image-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Ollama](https://img.shields.io/badge/Ollama-qwen3.5%3A2b%20Local%20Fallback-000000?style=for-the-badge&logo=ollama&logoColor=white)](https://ollama.com/)
[![Gmail](https://img.shields.io/badge/Gmail-Alerts%20%26%20AI%20Drafts-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](https://mail.google.com/)

**Production-ready n8n AI workflows** featuring an autonomous personal WhatsApp AI assistant (via WAHA QR bridge), a multimodal WhatsApp RAG chatbot (MongoDB Atlas Vector Search), and an intelligent Gmail AI reply drafter.

</div>

---

## System Architecture

<div align="center">
  <img src="assets/architecture-diagram.png" alt="System Architecture Diagram" width="100%" />
</div>

### End-to-End Flow

```mermaid
flowchart LR
    A["📱 Personal WhatsApp<br/>(WAHA Linked Device)"] -->|POST Webhook| B["⚡ n8n Webhook<br/>(Anti-Loop + DM Filter)"]
    B --> C{Message Type}
    C -->|Audio| D["🎧 Download & Transcribe<br/>(Gemini 3.1 Flash-Lite)"]
    C -->|Image| E["🖼️ Download & Analyze<br/>(Gemini Vision)"]
    C -->|Text| F["📝 Normalize Prompt"]
    D --> F
    E --> F
    F --> G["🤖 AI Agent<br/>Primary: Gemini 3.1 Flash-Lite<br/>Fallback: Ollama qwen3.5:2b"]
    G --> H["📄 Create & Send Docs<br/>PDF / XLSX / CSV / RTF / TXT"]
    G --> I["🎙️ Voice Notes (TTS)<br/>Gemini TTS → WAV → OPUS"]
    G --> J["🎨 Generate & Send Images<br/>Gemini 3.1 Flash Image"]
    G --> K["⏰ Reminders & Alerts<br/>Data Table + WhatsApp + Gmail"]
    G -->|Final Summary| L["💬 Autonomous WhatsApp Reply"]

    M["📬 Gmail Trigger<br/>(Every 5 min)"] --> N["🛡️ Deterministic Pre-Filter<br/>(Skip no-reply & bulk mail)"]
    N --> O["🏷️ Text Classifier<br/>(Ollama qwen3.5:2b)"]
    O -->|Needs Reply| P["✍️ In-Thread Gmail Draft<br/>(Human Review)"]
```

---

## What's Inside This Repository

### 1. Autonomous WhatsApp AI Assistant (`workflows/waha-assistant/`)
Runs directly on your **personal mobile WhatsApp number** via **WAHA (WhatsApp HTTP API)** without disconnecting WhatsApp from your phone.

| File | Workflow Name | Purpose |
|---|---|---|
| [`01-reply-whatsapp-ai-assistant.json`](workflows/waha-assistant/01-reply-whatsapp-ai-assistant.json) | **Reply to WhatsApp messages with AI assistant** | Listens to WAHA webhooks, blocks self-loops (`fromMe: false`) & groups, transcribes voice notes, analyzes incoming images, runs the AI Agent with per-sender memory, and replies autonomously. |
| [`02-send-due-whatsapp-reminders.json`](workflows/waha-assistant/02-send-due-whatsapp-reminders.json) | **Send due WhatsApp reminders** | Polls the `whatsapp_reminders` n8n Data Table every 5 minutes, alerts you on WhatsApp & Gmail when reminders come due, and marks rows `sent`. |
| [`03-tool-create-send-document.json`](workflows/waha-assistant/03-tool-create-send-document.json) | **Create and send WhatsApp document** | Pure-JS **PDF 1.4** generator + `Convert to File` for **Excel (`.xlsx`)**, **CSV**, **Word-compatible Doc (`.rtf`)**, and **TXT**, sent via WAHA `/api/sendFile`. |
| [`04-tool-generate-send-voice.json`](workflows/waha-assistant/04-tool-generate-send-voice.json) | **Generate and send WhatsApp voice message** | Synthesizes natural speech with **Gemini TTS** (`gemini-2.5-flash-preview-tts`), prepends a 44-byte RIFF/WAV header, and sends via WAHA `/api/sendVoice` (`convert: true` → OPUS). |
| [`05-tool-generate-send-image.json`](workflows/waha-assistant/05-tool-generate-send-image.json) | **Generate and send WhatsApp image** | Generates images with **Gemini (`gemini-3.1-flash-image-preview`)** and sends directly via WAHA `/api/sendImage`. |
| [`06-tool-save-reminder-alert.json`](workflows/waha-assistant/06-tool-save-reminder-alert.json) | **Save reminder and alert owner** | Saves follow-ups into `whatsapp_reminders` and immediately sends alerts to your personal WhatsApp + Gmail. |
| [`07-error-notify-owner.json`](workflows/waha-assistant/07-error-notify-owner.json) | **Notify owner on WhatsApp automation error** | Global `errorWorkflow` catching any unhandled failures and emailing failed node details + execution links via Gmail. |

**Resilient Dual-Model Architecture:**
- **Primary Model:** `models/gemini-3.1-flash-lite` (fast tool calling, generous free-tier quota).
- **Automatic Local Fallback:** `Ollama qwen3.5:2b` (`needsFallback: true` on Agent v3.1) automatically takes over if Gemini hits a rate limit (`429`) or network blip—zero downtime.

---

### 2. Multimodal WhatsApp RAG Chatbot (`workflows/whatsapp-rag-chatbot/`)
| File | Workflow Name | Purpose |
|---|---|---|
| [`whatsapp-rag-chatbot.json`](workflows/whatsapp-rag-chatbot/whatsapp-rag-chatbot.json) | **AI-powered WhatsApp chatbot for text, voice, images, and PDF with RAG** | Meta WhatsApp Cloud API bot supporting text, audio transcription (Gemini), image analysis (Ollama Vision), and PDF/XLS/XLSX document ingestion + retrieval via **Google Docs**, **Gemini Embeddings**, and **MongoDB Atlas Vector Search**. |

---

### 3. Gmail AI Reply Drafter (`workflows/gmail-ai-drafter/`)
| File | Workflow Name | Purpose |
|---|---|---|
| [`draft-gmail-replies-with-ai.json`](workflows/gmail-ai-drafter/draft-gmail-replies-with-ai.json) | **Draft Gmail replies with AI** | Polls unread inbox emails every 5 minutes, filters out `no-reply`, `List-Unsubscribe`, `Auto-Submitted`, and bulk headers deterministically, classifies reply intent with **Ollama `qwen3.5:2b`**, and saves an **in-thread Gmail draft** for human review before sending. |

---

## Quick Start Guide

### Step 1 — Start WAHA (Personal WhatsApp Bridge)
1. Navigate to the [`waha/`](waha/) directory and create `.env`:
   ```bash
   cd waha
   cp .env.example .env
   ```
2. Generate a strong API key and set your n8n webhook URL inside `waha/.env`:
   ```env
   WAHA_API_KEY=your-generated-api-key
   N8N_WEBHOOK_URL=https://your-n8n-host.example.com/webhook/whatsapp-waha-assistant
   ```
3. Launch WAHA (`NOWEB` engine starts in ~2 seconds with low RAM):
   ```bash
   docker compose up -d
   ```
4. Open `http://localhost:3000/dashboard`, sign in (`admin` / your `WAHA_API_KEY`), connect the local worker with your `WAHA_API_KEY`, start a session named `default`, and scan the QR code from **WhatsApp → Settings → Linked Devices → Link a Device**.

---

### Step 2 — Create n8n Data Table & Credentials
1. **Create the `whatsapp_reminders` Data Table** in n8n with these string columns:
   `recipientPhone`, `senderName`, `reminderTitle`, `reminderDetails`, `dueAt`, `status`, `notifyChannel`.
2. **Create these credentials in n8n:**
   - **`WAHA API Key`** (`Header Auth` / `httpHeaderAuth`): Name `X-Api-Key`, Value = your `WAHA_API_KEY`.
   - **`Google Gemini(PaLM) Api account`** (`googlePalmApi`): Your Google AI Studio API key.
   - **`Ollama account`** (`ollamaApi`): Local Ollama base URL (e.g. `http://localhost:11434`) with `qwen3.5:2b` pulled (`ollama pull qwen3.5:2b`).
   - **`Gmail account`** (`gmailOAuth2`): Google OAuth2 for alerts and draft creation.
   - *(Optional, for RAG chatbot)* **`MongoDB account`**, **`Google Docs account`**, **`WhatsApp account`**, **`WhatsApp OAuth account`**.

---

### Step 3 — Import & Publish Workflows
1. Import the JSON files from `workflows/waha-assistant/` in order (`07` → `06` → `05` → `04` → `03` → `02` → `01`) so sub-workflow IDs and the error workflow can be re-selected cleanly.
2. Replace placeholders in the imported nodes:
   - `YOUR_PERSONAL_WHATSAPP_NUMBER@c.us` → your WhatsApp number (e.g. `9198XXXXXXXX@c.us`).
   - `your-email@example.com` → your notification email address.
   - Confirm the `whatsapp_reminders` Data Table and sub-workflows are selected on `01`, `02`, and `06`.
   - Confirm `07-error-notify-owner` is set as **Error Workflow** in workflow settings.
3. **Publish** all 7 workflows (in n8n, `toolWorkflow` sub-workflows must also be published/active to execute!).
4. Optionally import [`draft-gmail-replies-with-ai.json`](workflows/gmail-ai-drafter/draft-gmail-replies-with-ai.json) and/or [`whatsapp-rag-chatbot.json`](workflows/whatsapp-rag-chatbot/whatsapp-rag-chatbot.json).

> **Note:** If n8n runs inside its own Docker container separately from WAHA, replace `http://localhost:3000` in the HTTP Request nodes with `http://host.docker.internal:3000` (or the `waha` service name on a shared Docker network).

---

## Example Prompts You Can Send on WhatsApp

- *"Send me a PDF guide covering the top 10 productivity frameworks."*
- *"Create an Excel sheet with a sample 5-row monthly budget tracker."*
- *"Write a Word doc meeting agenda for tomorrow's product sync."*
- *"Send me a voice message welcoming new clients."*
- *"Generate an image of a minimalist neon developer workspace."*
- *"Remind me tomorrow at 10:00 AM to send the proposal."*
- *(Send any photo)* *"What is in this receipt and log the total?"*

---

## Pausing or Resuming Safely

- **Quick Pause (keeps phone linked):** Unpublish `Reply to WhatsApp messages with AI assistant` (and optionally `Send due WhatsApp reminders`) inside n8n.
- **Stop WAHA Session:** Stop the `default` session in `http://localhost:3000/dashboard` or run `docker stop waha` (`docker start waha` resumes with your saved `waha_sessions` volume).

---

## Repository Structure

```text
whatsapp-ai-n8n-automation/
├── assets/
│   ├── hero-banner.png
│   └── architecture-diagram.png
├── waha/
│   ├── docker-compose.yml
│   └── .env.example
├── workflows/
│   ├── waha-assistant/
│   │   ├── 01-reply-whatsapp-ai-assistant.json
│   │   ├── 02-send-due-whatsapp-reminders.json
│   │   ├── 03-tool-create-send-document.json
│   │   ├── 04-tool-generate-send-voice.json
│   │   ├── 05-tool-generate-send-image.json
│   │   ├── 06-tool-save-reminder-alert.json
│   │   └── 07-error-notify-owner.json
│   ├── whatsapp-rag-chatbot/
│   │   └── whatsapp-rag-chatbot.json
│   └── gmail-ai-drafter/
│       └── draft-gmail-replies-with-ai.json
├── .gitignore
└── README.md
```
