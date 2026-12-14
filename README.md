<p align="center">
  <img src="./logo.png" width="96" height="96" alt="PulseChat Logo" />
</p>

<h1 align="center">PulseChat</h1>

<p align="center">
  <strong>Fast, Private, Real-Time Messaging — Built for Modern Conversations</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Live-22c55e?style=flat-square" alt="Live Status" />
  <img src="https://img.shields.io/badge/Platform-Web%20%7C%20PWA-6366f1?style=flat-square" alt="Platform Web and PWA" />
  <img src="https://img.shields.io/badge/Real--Time-WebSockets-0ea5e9?style=flat-square" alt="Real-Time WebSockets" />
  <img src="https://img.shields.io/badge/Edge-Cloudflare-f59e0b?style=flat-square" alt="Cloudflare Edge" />
  <img src="https://img.shields.io/badge/License-All%20Rights%20Reserved-334155?style=flat-square" alt="All Rights Reserved" />
</p>

<p align="center">
  <a href="https://pulsechat-chat-application.vercel.app"><strong>🚀 Launch PulseChat</strong></a> &nbsp;·&nbsp;
  <a href="https://pulsechat-chat-application.vercel.app/c/@tanishq"><strong>💬 Message @tanishq</strong></a> &nbsp;·&nbsp;
  <a href="https://www.linkedin.com/in/tanishq-agrawal-91a505335"><strong>🔗 LinkedIn</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/tanishqagrawal-dev"><strong>👤 GitHub</strong></a>
</p>

---

## ✨ About PulseChat

**PulseChat** is a production-grade, privacy-first real-time messaging web app & installable Progressive Web App (PWA). Designed with a sleek dark interface across desktop and mobile, it combines instant edge-powered WebSocket sync with thoughtful privacy controls you rarely find together in a single messaging platform.

> This is the **official public access & showcase repository** for PulseChat. Source code is kept private to protect platform security and proprietary work.

---

## 🔗 Quick Access

| Link | Purpose |
| :--- | :--- |
| [**pulsechat-chat-application.vercel.app**](https://pulsechat-chat-application.vercel.app) | Open the live web app |
| [**pulsechat-chat-application.vercel.app/c/@tanishq**](https://pulsechat-chat-application.vercel.app/c/@tanishq) | Start a direct chat with **@tanishq** |
| **Settings → Appearance → Install PulseChat App** | Install as a standalone Desktop or Android app (PWA) |

---

## 🚀 Feature Highlights

### ⚡ Real-Time Messaging
- **Instant WebSocket Sync** powered by edge-distributed Durable Objects with automatic heartbeat reconnection.
- **Zero-Refresh Offline Resilience** with background missed-message syncing and an automatic offline outbox queue.
- **Rich Messaging Tools:** Replies, forwarding, message editing, emoji reactions, starred messages, delivery & read receipts, typing/recording indicators, global message search, and cursor pagination.
- **Media & Voice Notes:** Share images, documents, and record voice messages directly in the browser.

### 🔒 Privacy & Control
- **Contacts-Only Search:** No public directory of users — discover new people only by exact `@username`, direct link (`/c/@username`), or QR code.
- **Profile Discoverability Toggle:** Hide yourself from search completely while keeping your personal invite link working.
- **24h Incognito Mode:** Toggle directly from the sidebar so messages automatically expire after 24 hours.
- **Stealth PIN Vault:** Hide sensitive conversations behind a secret 4-digit PIN and reveal them only via search.
- **Burn-After-Reading (10s):** Read-once messages that count down and self-destruct 10 seconds after being viewed.
- **Disposable Rooms (`1h` / `24h`):** Temporary invite-link rooms that wipe themselves automatically when time runs out.

### 🛠️ Built-In Productivity
- **Saved Messages (Self-Chat):** A personal space to save links, notes, files, and voice memos.
- **Live Shared Checklist & Notes Pad:** Collaborate on to-do items, notes, or code snippets in real time inside any chat.
- **Scheduled & Silent Messages:** Queue messages for future delivery or send quietly without triggering alerts.
- **Group Chats & Invite Links:** Create groups, manage members, rename groups, and share `/join/<code>` links.

### 📱 Progressive Web App & Push Alerts
- **Installable PWA** on Desktop (Windows/macOS) and Mobile (Android).
- **Web Push (VAPID) Notifications** delivered via Service Worker with `Open Chat` and `Dismiss` actions.
- **In-App Floating Notification Cards** when chatting in another conversation.

---

## 🏗️ Architecture Overview

```mermaid
flowchart LR
  U["Desktop / Mobile Browser & Installed PWA"] -->|HTTPS & WebSockets| V["Vercel Edge Frontend (React + Vite)"]
  U -->|REST API & Push| W["Cloudflare Workers API"]
  W -->|Real-Time Events| DO["Cloudflare Durable Objects (ChatHub)"]
  W -->|Persistence| D1["Cloudflare D1 (SQLite)"]
  W -->|RFC 8291/8292| P["Browser Web Push Services"]
```

---

## 🧰 Tech Stack

- **Frontend:** React, Vite, Tailwind CSS, Lucide Icons, PWA Service Worker
- **Backend & Real-Time:** Cloudflare Workers, Cloudflare Durable Objects (WebSocket Hibernation API)
- **Database:** Cloudflare D1 (SQLite)
- **Notifications:** Zero-dependency Web Push (VAPID / ES256 + AES-128-GCM via WebCrypto)
- **Hosting:** Vercel (Frontend) + Cloudflare Edge (Backend & Data)

---

## 📲 Install PulseChat as an App

- **Desktop (Chrome / Edge):** Click the **Install** icon in the address bar or open **Settings → Appearance → Install PulseChat App**.
- **Android (Chrome):** Open PulseChat → **Settings → Appearance → Install PulseChat App** (or `⋮` → **Add to Home screen / Install app**).
- **Notifications:** Open **Settings → Appearance → Desktop & Browser Alerts → Enable** once on each device.

---

## 👨‍💻 Creator

Built and maintained by **Tanishq Agrawal**

- **Direct Chat:** [@tanishq on PulseChat](https://pulsechat-chat-application.vercel.app/c/@tanishq)
- **LinkedIn:** [linkedin.com/in/tanishq-agrawal-91a505335](https://www.linkedin.com/in/tanishq-agrawal-91a505335)
- **GitHub:** [github.com/tanishqagrawal-dev](https://github.com/tanishqagrawal-dev)

---

## 📄 Security & License

- **Security:** Found an issue? Please follow [SECURITY.md](./SECURITY.md) to report it privately.
- **License:** Copyright © 2026 Tanishq Agrawal. **All Rights Reserved.** See [LICENSE](./LICENSE).
