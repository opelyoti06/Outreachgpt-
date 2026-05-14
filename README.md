# ⚡ OutreachGPT

AI-powered cold email kit generator. Enter a prospect's details, get a subject line, cold email, and follow-up in seconds.

---

## 🚀 Deploy to Vercel (5 minutes)

### Step 1 — Get an Anthropic API Key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up for a free account
3. Go to **API Keys** → **Create Key**
4. Copy the key (starts with `sk-ant-...`)

### Step 2 — Push to GitHub
1. Create a new repo on GitHub called `outreachgpt`
2. Upload all these files (keep the folder structure)
3. Commit and push

### Step 3 — Deploy on Vercel
1. Go to [vercel.com](https://vercel.com) → **Add New Project**
2. Import your `outreachgpt` GitHub repo
3. Before clicking Deploy, go to **Environment Variables**
4. Add this variable:
   - **Name:** `ANTHROPIC_API_KEY`
   - **Value:** your key from Step 1
5. Click **Deploy**

Your app will be live at `https://outreachgpt.vercel.app` (or similar) in ~60 seconds! 🎉

---

## 📁 File Structure

```
outreachgpt/
├── index.html          # Entry point
├── package.json        # Dependencies
├── vite.config.js      # Build config
├── api/
│   └── generate.js     # Secure backend (hides your API key)
└── src/
    ├── main.jsx        # React entry
    └── App.jsx         # Main app
```

---

## 🔒 Security Note

Your Anthropic API key is stored as a Vercel environment variable and never exposed to the browser. All AI calls go through `/api/generate` on the server side.

---

## 💰 Adding Payments (when you're ready)

1. Sign up at [lemonsqueezy.com](https://lemonsqueezy.com) (free)
2. Create a product at $29/month
3. Add their payment link to your app
4. Use their webhooks to gate access

---

Built with React + Vite + Anthropic Claude API
