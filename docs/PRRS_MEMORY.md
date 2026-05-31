# PRRS_MEMORY.md — Enterprise State Memory
# Auto-updated: 2026-06-01 01:52 IST
# Source: Claude Cowork Session — Full Setup Sprint
# Update this file whenever configuration changes

---

## IDENTITY & TEAM

| Person | Role | Contact |
|--------|------|---------|
| Pawi (P1) | Founder, Architect, Final Decision | pawisingh11@oxaam.com / pawi.singh@gmail.com |
| Rudra (P2) | Sys Ops, Security, AI R&D | Telegram |
| Ruchi (P3) | Digital Products, EasySkillup | Telegram |

---

## INFRASTRUCTURE — LIVE STATE

### Laptop (Command Center + DR) — Windows 11
- Tailscale IP: 100.113.217.41
- GitHub: pawan0631 / YT-ai-automation-hub
- Credentials storage: C:\AI_Agents\.env

### Docker Stack — 7 Containers (all restart=always)
| Container | Port | Status | Login |
|-----------|------|--------|-------|
| n8n | 5678 | ACTIVE | pawisingh11@gmail.com |
| open-webui | 3000 | ACTIVE | — |
| uptime-kuma | 3001 | ACTIVE | pawanRSRP / PRRSGlobal2026 |
| portainer | 9443 (HTTPS) | ACTIVE | admin / PRRSGlobal2026 |
| dozzle | 9090 | ACTIVE | — |
| glances | 61208 | ACTIVE | — |
| it-tools | 8080 | ACTIVE | — |

### Local AI Stack
| Tool | Status | Config |
|------|--------|--------|
| LM Studio | ACTIVE | phi-3.5-mini-instruct, 0.0.0.0:1234, CORS on |
| AnythingLLM | ACTIVE | LM Studio provider, 59 docs in PRRS KB, :8888/:58318 |
| Obsidian | ACTIVE | Automation_BackUp_LO vault, 4 plugins |
| Streamlit | ACTIVE | v1.58.0, C:\AI_Agents\agent_env |
| Gradio | ACTIVE | installed in agent_env |
| Whisper | INSTALLING | openai-whisper pip, agent_env |

---

## CREDENTIALS & KEYS (reference only — real values in C:\AI_Agents\.env)

| Service | Type | Status | Notes |
|---------|------|--------|-------|
| Telegram Bot | @PRRSNotificationsBot | ACTIVE | Token in .env, Chat ID: 234317879 |
| GitHub CLI | pawan0631 | ACTIVE | Token: gho_W9gS6z... in .env |
| Tailscale | pawi.singh@gmail.com | ACTIVE | IP: 100.113.217.41 |
| OpenAI GPT4o | sk-proj-... | ACTIVE | From AnythingLLM .env |
| Google Gemini Pro | AIza... | ACTIVE | 18-month subscription |
| OpenRouter | sk-or-v1-... | ACTIVE | anthropic/claude-3-haiku fallback |
| Perplexity | pplx-... | ACTIVE | Added to n8n |
| Anthropic Claude API | PLACEHOLDER | ❌ NEEDED | Add real key → n8n credential |
| ElevenLabs | PLACEHOLDER | ❌ NEEDED | Add real key → n8n + .env |
| HeyGen | PLACEHOLDER | ❌ NEEDED | Add real key → .env |
| RunwayML | PLACEHOLDER | ❌ NEEDED | Add real key → .env |

---

## N8N STATE

### Active Workflows
| ID | Name | Schedule | Status |
|----|------|----------|--------|
| 1648f92a-... | PRRS-OPS-WeeklyReport-v1 | Sat 8am IST (cron: 30 2 * * 6) | ✅ ACTIVE |

### Credentials in n8n (10 total)
- Telegram Bot - PRRS Notifications
- OpenAI API - GPT4o DALL-E
- LM Studio - phi-3.5-mini (Local)
- OpenRouter API - PRRS
- Perplexity API
- Groq account
- OpenRouter account (original)
- Google Gemini(PaLM) Api account
- Telegram account (original)
- Telegram account 2

### n8n API Key (do not share)
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9... (full key in C:\AI_Agents\.env)

---

## ANYTHINGLLM STATE

| Item | Value |
|------|-------|
| Version | 1.12.1 |
| LLM Provider | lmstudio |
| LLM Model | phi-3.5-mini-instruct |
| LM Studio URL | http://127.0.0.1:1234/v1 |
| Embedding Engine | native (Xenova/all-MiniLM-L6-v2) |
| Vector DB | LanceDB |
| Workspace 1 | My Workspace |
| Workspace 2 | PRRS Knowledge Base — 59 docs, 141 vectors |
| Sources ingested | GitHub: YT-ai-automation-hub + Obsidian vault |

---

## GOOGLE WORKSPACE

| Resource | ID / URL | Status |
|----------|----------|--------|
| Content Calendar | spreadsheet ID: 1uOxq2FKGf9... | ACTIVE |
| API Cost Tracker | spreadsheet ID: 11tnWgMe... | ACTIVE |
| /PRRS-Global/ | Drive folder ID: 1g6LKr8q... | ACTIVE |
| /YT/CYBER/ | Drive folder ID: 1aqf_1xH... | ACTIVE |
| /YT/BRAND/ | Drive folder ID: 1hWYbJY2... | ACTIVE |

---

## GITHUB REPO STATE

Repo: https://github.com/pawan0631/YT-ai-automation-hub
Local: C:\AI_Agents\YT-ai-automation-hub

Committed folders:
- /adk/ — 9 ADK v3.0 files
- /crewai-crews/ — PRRS_DEV_Agent_SecureLocal.py
- /n8n/ — PRRS-OPS-WeeklyReport-v1.json, PRRS-OPS-DailyReport-v1.json
- /requirements.txt — 38 packages
- /.env.template — all required keys
- /docker-compose.laptop.yml — 7-container stack

---

## UPTIME KUMA MONITORS (14 total)

| Monitor | URL | Interval |
|---------|-----|----------|
| n8n Automation Engine | http://localhost:5678 | 60s |
| Open WebUI AI Chat | http://localhost:3000 | 60s |
| Portainer Docker Manager | https://localhost:9443 | 60s |
| Dozzle Log Viewer | http://localhost:9090 | 60s |
| Glances System Monitor | http://localhost:61208 | 60s |
| IT-Tools | http://localhost:8080 | 60s |
| Telegram Bot API | https://api.telegram.org/... | 300s |
| GitHub PRRS Repo | https://github.com/pawan0631/... | 300s |
| Google Drive | https://drive.google.com | 300s |
| Whisper ASR | http://localhost:9000 | 120s |
| Gradio Demo | http://localhost:7860 | 120s |
| Streamlit SaaS | http://localhost:8501 | 120s |
| AnythingLLM RAG | http://localhost:8888 | 60s |
| LM Studio Local LLM | http://localhost:1234/v1/models | 60s |

---

## OBSIDIAN VAULT

Path: C:\AARYA_PAWAN\PAWAN\Business_2025\AI Study\AI Automation\Obsidian\Automation_BackUp_LO

Plugins installed:
- Dataview v0.5.68 — query notes as database
- Tasks v8.0.0 — task tracking
- Templater v2.20.5 — advanced templates
- Copilot v3.3.3 — LM Studio backend at localhost:1234/v1

---

## SPRINT 1 STATUS

Phase 1 (Foundation — Laptop): 19/19 tasks COMPLETE
Immediate actions: 2 pending (AnythingLLM connectors — UI)
n8n Credentials: 5 still need real API keys (Anthropic, ElevenLabs, HeyGen, RunwayML, Creatomate)
Pipeline workflows: NOT STARTED (blocked on real API keys)
First video: NOT STARTED

---

## NEXT CRITICAL ACTIONS

1. Get real Anthropic API key → add to n8n as 'Anthropic - Claude API'
2. Get real ElevenLabs API key → add to n8n + .env
3. Get real HeyGen API key → add to n8n + .env
4. Build n8n research workflow: Sheets → Perplexity → Drive
5. Build n8n script workflow: Research → Claude → Drive
6. First test: pick 1 cybersecurity topic → run pipeline → review script
7. Procure Contabo VPS 30 (~$17/month) → begin Phase 2

---

## PASSWORDS REFERENCE (save to password manager)

| Service | Username | Password |
|---------|----------|---------|
| Uptime Kuma | pawanRSRP | PRRSGlobal2026 |
| Portainer | admin | PRRSGlobal2026 |
| n8n | pawisingh11@gmail.com | (set in n8n UI) |
| Open WebUI | (first run setup) | — |
| Tailscale | pawi.singh@gmail.com | (Google OAuth) |

