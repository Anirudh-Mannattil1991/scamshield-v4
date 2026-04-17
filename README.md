# 🛡 ScamShield

**AI-powered scam detection for senior citizens — built for the GenLink Hacks hackathon.**

ScamShield helps seniors instantly check if a message, email, phone script, or screenshot is a scam. Paste or speak suspicious content, get a clear verdict with a step-by-step action plan, and automatically alert trusted family members — all in a single HTML file with no install required.

---

## Live Demo

> Deploy to Vercel or Netlify by uploading `scamshield.html` directly.  
> No build step. No dependencies. No server.

---

## What It Does

ScamShield uses the Claude AI API to analyse suspicious messages in real time and return a structured verdict. Every part of the interface is designed with senior citizens in mind — large text, high contrast, voice input, simple navigation, and plain-English explanations throughout.

---

## Features

### Core Analyser
- **Paste text or upload a screenshot** — supports both text input and image upload (Claude vision API)
- **Voice input** — tap "Speak it instead" to dictate a suspicious message using your microphone; speech is transcribed live
- **AI verdict** — returns SCAM, SUSPICIOUS, or SAFE with a confidence score
- **Scam-O-Meter** — animated semicircular gauge showing risk level from Safe → Caution → Danger
- **Red flags breakdown** — each detected red flag listed with severity (high / medium / low)
- **Step-by-step action plan** — 4 specific numbered steps (e.g. "Block the sender", "Report to the FTC at reportfraud.ftc.gov")
- **Read Report Aloud** — text-to-speech reads the full verdict and advice; tap again to stop

### Safety Features
- **Scam pause prompt** — when a scam is detected, a 10-second "STOP — Do Not Respond Yet" banner locks the interface before results appear
- **Auto-notify safe contacts** — when a SCAM verdict comes back at ≥80% confidence, all saved contacts are notified instantly with a popup confirmation

### Safe Contact System
- **Multiple contacts** — add as many trusted family members as needed (son, daughter, carer, friend, etc.)
- **Auto-alert on high-confidence scams** — notifications go to everyone on the list simultaneously
- **Manual notify button** — send a report to all contacts at any time from results or logs
- **Migration support** — previously saved single contacts are automatically migrated

### Education
- **Scam Gallery** — 8 scam archetypes (IRS impersonation, grandparent, tech support, romance, phishing, Medicare, lottery, charity) with real example messages and red flags
- **Real vs. Fake side-by-side** — 3 annotated pairs showing a real bank alert / prize notification / IRS letter next to its fake equivalent, with callouts on every red flag
- **Quiz mode** — 30+ questions drawn randomly (10 per session), fully randomised each time, with instant feedback and explanations
- **Recent Scam Alerts** — curated list of scams actively circulating in 2025–2026

### Accessibility
- **Font size controls** — 4 sizes (small → extra large), persists across sessions
- **High contrast mode** — pure black/white theme for visual impairments, persists across sessions
- **Simple mode** — strips the UI to just a text box and one big Analyze button; ideal for first-time or less confident users
- **First-time walkthrough** — 5-step guided intro on first visit, never shown again after completion
- **Daily scam tip** — rotating practical tip shown every day based on date

### Logs
- **Auto-logging** — every analysis is automatically saved to the Logs tab
- **Expandable entries** — tap any log to see the full breakdown, red flags, and action plan
- **Notify from logs** — send any past report to contacts directly from the Logs tab
- **Persistent** — logs survive browser refresh via localStorage (up to 100 entries)

### Emergency Help
- **Get Help button** — always visible in the top nav
- **Location detection** — uses browser geolocation + OpenStreetMap reverse geocoding, with IP-based fallback and a manual country selector
- **Local police numbers** — emergency and non-emergency lines for US, UK, Canada, Australia, Singapore, India, Ireland, New Zealand, Malaysia
- **One-tap call / SMS** — deep links to phone dialler and SMS for emergency numbers
- **Online reporting links** — direct links to FTC, Action Fraud, Scamwatch, and equivalent national agencies

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML, CSS, JavaScript — single file, zero dependencies |
| AI | Claude Sonnet API (`claude-sonnet-4-20250514`) via `api.anthropic.com/v1/messages` |
| Vision | Claude vision API for screenshot analysis |
| Voice input | Web Speech API (`SpeechRecognition`) — Chrome/Edge |
| Text-to-speech | Web Speech Synthesis API — all modern browsers |
| Geolocation | Browser Geolocation API + Nominatim (OpenStreetMap) reverse geocoding |
| Storage | `localStorage` — no external database |
| Fonts | Google Fonts (DM Serif Display, DM Sans) |
| Hosting | Any static host — Vercel, Netlify, GitHub Pages |

---

## Getting Started

### Prerequisites

- A Claude API key from [console.anthropic.com](https://console.anthropic.com)

### Running locally

```bash
# Clone the repo
git clone https://github.com/your-username/scamshield.git
cd scamshield
```

Open `scamshield.html` in Chrome or Edge. The Claude API is called directly from the browser.

> **Note on the API key:** For a demo or hackathon submission, the API key is injected via the `api.anthropic.com` endpoint directly from the browser. For a production deployment, route requests through a serverless function (e.g. a Vercel Edge Function) so the key is never exposed in client-side code.

### Deploying to Vercel

1. Push `scamshield.html` to a GitHub repo
2. Import the repo at [vercel.com/new](https://vercel.com/new)
3. Set the output directory to `/` and deploy
4. Your app is live at a `*.vercel.app` URL — paste this into your hackathon submission

### Deploying to Netlify

1. Drag and drop `scamshield.html` into [app.netlify.com/drop](https://app.netlify.com/drop)
2. Netlify gives you a live URL in under 30 seconds

---

## Project Structure

```
scamshield/
├── scamshield.html   # Entire application — HTML, CSS, and JS in one file
└── README.md
```

---

## Next Steps

1. Develop the Voice Input function fully.
2. Integrate more languages and accessibility.
3. In production, this runs via a secure serverless API (e.g., Vercel Edge Function). 

## Built By

> Anirudh Mannattil

## License

MIT
