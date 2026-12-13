<p align="center">
  <img src="./logo.svg" width="80" height="80" alt="PulseChat Logo" />
</p>

<h1 align="center">PulseChat — Real-Time Chat Application</h1>

<p align="center">
  Fast, private, full-stack real-time messaging platform built by <strong>Tanishq Agrawal</strong>.
</p>

<p align="center">
  <a href="https://pulsechat-chat-application.vercel.app"><strong>🚀 Launch Live App</strong></a> ·
  <a href="https://pulsechat-chat-application.vercel.app/c/@tanishq"><strong>💬 Chat with @tanishq</strong></a> ·
  <a href="https://www.linkedin.com/in/tanishq-agrawal-91a505335"><strong>LinkedIn</strong></a> ·
  <a href="https://github.com/tanishqagrawal-dev"><strong>GitHub</strong></a>
</p>

> **Note:** This is the **public showcase repository** for PulseChat. Source code is maintained privately to protect platform security and proprietary work.

---

## Live Access

- **Open PulseChat:** [https://pulsechat-chat-application.vercel.app](https://pulsechat-chat-application.vercel.app)
- **Direct Message the Developer:** [https://pulsechat-chat-application.vercel.app/c/@tanishq](https://pulsechat-chat-application.vercel.app/c/@tanishq) (`@tanishq`)
- **Installable App (PWA):** Open PulseChat in Chrome/Edge (Desktop or Android) → **Settings → Appearance → Install PulseChat App**.

---

## Original Internship Details

- **Company:** CODTECH IT SOLUTIONS
- **Name:** TANISHQ AGRAWAL
- **Intern ID:** CT06DG3410
- **Domain:** FRONT END DEVELOPMENT
- **Duration:** 6 WEEKS
- **Mentor:** NEELA SANTOSH
- **Original Prototype Demo:** [GitHub Pages Demo](https://tanishqagrawal-dev.github.io/real-time-chat-application/)

<img width="960" height="590" alt="Real-Time Chat Application Preview" src="https://github.com/user-attachments/assets/51d140ee-4d6f-4cc0-9825-900a7f446b2a" />

---

## Evolution: Internship Prototype → Production PulseChat

| Area | Original Internship Version | Upgraded PulseChat (Live Now) |
| :--- | :--- | :--- |
| **Frontend** | HTML, CSS, JavaScript | React + Vite + Tailwind CSS (Responsive Desktop & Mobile Dark UI) |
| **Messaging** | Simulated local replies | Real-time **WebSockets** with auto-reconnect & offline outbox queue |
| **Backend & Database** | Browser `localStorage` only | **Cloudflare Workers**, **Durable Objects**, and **Cloudflare D1 (SQLite)** |
| **Authentication** | Static local user list | Real registration/login, strong password checks, salted hashing, 30-day JWT sessions |
| **Notifications** | None | **Web Push (VAPID) + Service Worker** + In-app floating pop-up cards + **PWA** |
| **Groups & Sharing** | 1-on-1 demo | Groups with admin controls, `/c/@username` direct links, `/join/<code>` invites, QR sharing |

---

## Key Features

- **Real-Time Messaging:** Instant sync, delivery & read receipts, typing/recording indicators, replies, forwarding, editing, reactions, starred messages, global search, and cursor pagination.
- **Media & Voice Notes:** Images, documents, and in-browser voice note recording.
- **Privacy First:** Contacts-only search with exact `@username` lookup, profile discoverability toggle, **24h Incognito Mode**, **Stealth PIN Vault**, **Burn-After-Reading (10s)** messages, and **Disposable Time-Bombed Rooms (`1h` / `24h`)**.
- **Productivity:** **Saved Messages (Self-Chat)**, **Live Shared Checklist & Notes Pad** inside any chat, **Scheduled Messages**, and **Silent Messages**.
- **Cross-Device PWA:** Works seamlessly across desktop and mobile browsers with installable app support and push notifications.

---

## Connect & Feedback

Want to try PulseChat or share feedback directly with me?  
Start a conversation anytime at **[pulsechat-chat-application.vercel.app/c/@tanishq](https://pulsechat-chat-application.vercel.app/c/@tanishq)**.

---

## License

Copyright © 2026 Tanishq Agrawal. **All Rights Reserved.** See [LICENSE](./LICENSE).
