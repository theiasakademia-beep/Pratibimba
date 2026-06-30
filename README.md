# VikashSir Telegram Bot

AI-powered philosophy and UPSC mentor bot representing VikashSir of TheIAS Akademia.

## Setup

### Step 1: Get your Telegram Bot Token
1. Open Telegram → search for `@BotFather`
2. Send `/newbot`
3. Follow prompts → you'll get a token like `7123456789:AAF...`

### Step 2: Get your Anthropic API Key
1. Go to console.anthropic.com
2. API Keys → Create Key
3. Copy it

### Step 3: Install & Run

```bash
pip install -r requirements.txt

# Set environment variables
export TELEGRAM_TOKEN="your_token_here"
export ANTHROPIC_API_KEY="your_key_here"

python bot.py
```

### Step 4: Deploy (free hosting)
**Option A — Railway:**
1. Push this folder to a GitHub repo
2. Go to railway.app → New Project → Deploy from GitHub
3. Add environment variables in Railway dashboard
4. Done. Bot runs 24/7.

**Option B — Render:**
1. Push to GitHub
2. render.com → New Web Service → connect repo
3. Start command: `python bot.py`
4. Add env vars → Deploy

## Commands
- `/start` — Welcome message
- `/reset` — Clear conversation history and start fresh

## Customizing VikashSir's Knowledge
Edit the `SYSTEM_PROMPT` in `bot.py` to add:
- Your specific teaching frameworks
- Paste in key concepts from your PDFs
- Add your signature shers
- Specific ANTIM ASSURED current affairs angles

## Phase 2 Roadmap
- [ ] Add PDF ingestion (RAG pipeline) for your study material
- [ ] Add /ask command for specific topic queries
- [ ] Webhook mode for website deployment
- [ ] Analytics: track most asked topics
- [ ] Human handoff: flag messages for real mentor follow-up
