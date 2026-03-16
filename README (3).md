# PlainSpeak 🗣️

**Jargon in → Human out**

PlainSpeak is a lightweight AI-powered web app that translates corporate jargon, technical language, and complex text into plain, readable English.

## ✨ Features

- 🎙️ **Voice input** — click the mic and speak directly
- 🎨 **4 translation styles** — Like a friend, Explain to a teen, Short & punchy, ELI5
- ⚡ **Instant results** — powered by Claude AI
- 📋 **One-click copy** — grab your plain text instantly

## 🚀 Live Demo

👉 [https://YOUR-USERNAME.github.io/plainspeak](https://YOUR-USERNAME.github.io/plainspeak)

> Replace `YOUR-USERNAME` with your GitHub username after deployment.

## 🛠️ How to Deploy

1. Fork or upload this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch → `/ (root)`
4. Your app will be live at `https://YOUR-USERNAME.github.io/plainspeak`

## 🔑 API Key

This app uses the [Anthropic API](https://www.anthropic.com). The API key is handled by the claude.ai environment. If you're hosting this yourself outside of claude.ai, you'll need to add your own Anthropic API key in `index.html`:

```js
headers: {
  "Content-Type": "application/json",
  "x-api-key": "YOUR_API_KEY_HERE",   // add this line
  "anthropic-version": "2023-06-01"    // add this line
}
```

Get your key at: [console.anthropic.com](https://console.anthropic.com)

## 📁 Files

```
plainspeak/
├── index.html      ← The entire app (single file)
└── README.md       ← This file
```

## 🧠 Powered by

- [Claude Sonnet](https://www.anthropic.com/claude) — AI translation
- [Syne + DM Sans](https://fonts.google.com) — Typography
- Web Speech API — Voice input (Chrome/Edge only)

## 📄 License

MIT — free to use, modify, and share.
