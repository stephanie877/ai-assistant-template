# AI Assistant Template
## Built On AI — Client Deployment Template

Deploy a branded AI assistant for any client in under 30 minutes.

---

## Setup

### 1. Clone & deploy
```bash
git clone https://github.com/stephanie877/ai-assistant-template.git client-name
cd client-name
# push to new GitHub repo, connect to Vercel
```

### 2. Set Vercel Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | ✅ | Your Anthropic API key |
| `SYSTEM_PROMPT` | ✅ | The bot's personality, knowledge, and instructions |
| `ALLOWED_ORIGIN` | optional | Client's domain for CORS (e.g. `https://clientsite.com`) |
| `MODEL` | optional | Claude model (default: `claude-haiku-4-5`) |

### 3. Customize the UI (edit index.html)

Change these values in the `CONFIG` block at the bottom of `index.html`:

```js
const CONFIG = {
  botName: 'Aria',           // Bot's display name
  botInitial: 'A',           // Avatar letter
  welcomeTitle: "Hi, I'm Aria",
  welcomeSubtitle: "Ask me anything...",
  welcomeIcon: '✨',
  brandColor: '#0f766e',     // Client's brand color (hex)
  suggestions: [             // Starter prompts shown on welcome screen
    'What services do you offer?',
    'How does pricing work?',
    'How do I get started?',
  ],
};
```

### 4. System Prompt (critical — this is the bot's brain)

Set in Vercel env vars as `SYSTEM_PROMPT`. Example:

```
You are Maya, an AI assistant for Acme Consulting. You help prospective 
clients understand our services and pricing.

About Acme Consulting:
- We provide HR consulting for mid-size companies (50-500 employees)
- Services: compliance audits, policy writing, training programs
- Pricing starts at $2,500/month
- Free 30-minute discovery call available at acmeconsulting.com/book

Always be warm, professional, and concise. If you don't know something, 
say so and offer to connect them with the team directly.

Never discuss competitor pricing. Never make promises about specific outcomes.
```

---

## Client Delivery Checklist

- [ ] Create new GitHub repo for client
- [ ] Clone template into it
- [ ] Update `CONFIG` in index.html (name, color, suggestions)
- [ ] Write system prompt based on client onboarding call
- [ ] Deploy to Vercel
- [ ] Add `ANTHROPIC_API_KEY` + `SYSTEM_PROMPT` env vars
- [ ] Point client subdomain (`chat.theirdomain.com`) → Vercel
- [ ] Test 10 common questions
- [ ] Hand off to client with usage guide

---

## Architecture

- **Frontend:** Pure HTML/CSS/JS — no framework, loads instantly
- **Backend:** Vercel Edge Function (`/api/chat.js`) — serverless, global CDN
- **AI:** Claude via Anthropic API
- **Security:** API key in Vercel env vars, never exposed to browser
- **Cost:** ~$0 hosting (Vercel free tier) + API usage (~$0.01-0.05/conversation)
