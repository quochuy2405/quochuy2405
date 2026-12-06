# 🚀 Quoc Huy Bui

**Software Engineer | Frontend Lead | Indie Founder**

📍 Ho Chi Minh City, Vietnam  
📞 +84 388387471  
📧 work.buiquochuy@gmail.com  

---

## 👋 About Me

Frontend Lead / Software Engineer with **4+ years of experience** building **web, mobile, and desktop applications**.

I build platforms across **AI systems, F&B SaaS, blockchain SaaS, and real-time applications**, with a strong focus on **performance, architecture, and scalability**.

Outside my day job, I design, build, and run my own products end to end, from UX and frontend to backend, infrastructure, and legal compliance.

---

# 🛠️ Personal Projects

## Ơi: QR ordering & restaurant management
**Founder**  
🌐 [oiday.vn](https://oiday.vn)

<img src="https://oiday.vn/design/v3/app-icon/oi-quan-ios-180.png" width="80" />

<img src="https://oiday.vn/vh/og.jpg?v=1" width="600" />

A free platform for small Vietnamese restaurants and cafés. Diners scan the QR code on the table to order from their own phone: no app, no account. The kitchen gets the order at once, and the table pays by bank-transfer QR or cash. Live in production with real restaurants.

### Highlights

- **Multi-tenant SaaS:** each shop runs in its own container with its own PostgreSQL schema, database account, and subdomain or custom domain (on-demand TLS)
- **Go backend** with an ERP-style core: sales, POS shifts, stock & BOM, purchasing, general ledger, HR & payroll
- **Rust gateway** (tokio + hyper) that routes requests by shop domain, with per-IP and per-shop rate limits
- **Next.js 15 apps:** Ơi Bàn (diner ordering, shared table cart, bill splitting), Ơi Bếp & Ơi Quầy (kitchen display, table map, cashier), Ơi Quán (menu, inventory, staff, reports), and a platform admin
- **Platform service:** sign-up review, Cloudflare DNS, automatic shop provisioning, rolling upgrades with rollback
- **Payments & invoicing:** VietQR, payOS auto-confirmation, e-invoice queue, web push notifications
- **Privacy by design** for Vietnam's Personal Data Protection Law (91/2025): per-shop encryption keys, audited support access, automatic data retention, and a data processing agreement
- Nightly encrypted backups and Docker Compose deployment on self-hosted infrastructure

**Tech Stack**

Go • Rust • Next.js 15 • TypeScript • PostgreSQL • Docker • Caddy • Cloudflare • payOS

---

## Ơi Đây Marketing Agent
**Founder**  
🌐 [marketing-ai.oiday.vn](https://marketing-ai.oiday.vn)

<img src="https://marketing-ai.oiday.vn/img/icon.png" width="80" />

<img src="https://marketing-ai.oiday.vn/img/og-2026-12-06.png" width="600" />

A macOS desktop app that runs a shop's social media marketing with AI. It runs on the owner's machine and uses the owner's own AI account, so no third-party server holds their accounts.

### Highlights

- AI plans a weekly content calendar based on what was posted and how it performed
- Writes posts in the shop's voice, then renders images and vertical videos with voice-over
- Schedules posts to Facebook, Instagram, Threads, TikTok, and YouTube
- Finds relevant posts to comment on, with owner approval before anything is sent
- Native window in Rust (tao + wry) around a Python pipeline; browser automation over the Chrome DevTools Protocol; video rendering with ffmpeg

**Tech Stack**

Python • Rust • Claude / Gemini • ffmpeg • Chrome DevTools Protocol • macOS

---

## Five Cut Pro
**Founder**  
🌐 [fivecutpro.com](https://fivecutpro.com/)

<img src="https://fivecutpro.com/_next/image?url=%2Flogo.png&w=384&q=75" width="80" />

A mobile video creation app for KOCs, KOLs, and sellers who want product videos fast, without complicated editing. Ready-made templates and step-by-step shooting guides help users capture the right footage, then the app turns the clips into short-form sales videos ready for TikTok.

### Highlights

- Designed the complete product UX/UI and the multilingual experience for international markets
- Template-based workflow with a shooting guide for each required camera angle
- Customizable video formulas for reusing different shot combinations
- Automatic video assembly from multiple source clips, with batch creation of variations
- Optimized for vertical 9:16 video and TikTok publishing

**Core workflow:** Choose a template → Follow the shooting guide → Upload clips → Generate videos → Export & publish

---

# 💼 Work Experience

## Neovate Pte. Ltd
**Frontend Developer**  
Apr 2026 – Present | Remote (Singapore)  

- Frontend development and product engineering for a Singapore-based product company

---

## Vietnam Silicon
**Frontend Engineer**  
Dec 2025 – Present | Onsite  

Digital transformation platform for **Agriculture AI systems**

- Set up the project structure and frontend coding standards
- Designed a scalable frontend architecture for the **HRMS platform**
- Built reusable component systems with **Shadcn UI**
- Improved performance, maintainability, and code quality
- Added **unit testing with Vitest**
- Worked with backend teams on **Python & Frappe HRMS integration**

**Tech Stack**

ReactJS • Python • Frappe HRMS • Shadcn UI • Vitest

---

## CDEX
**Software Engineer → Frontend Team Lead**  
Dec 2024 – Dec 2025 | Onsite  

Blockchain SaaS platform for **meme coin trading and AI automation**

### Team Lead

- Mentored developers and resolved technical blockers
- Designed system architecture with the **CTO & Product team**
- Supported career development and roadmap alignment
- Built shared frontend infrastructure packages

### Engineering

- Built **real-time streaming** with **SSE + Fetch ReadableStream**
- Developed **AI chat automation** with React hooks and Zustand
- Built a **cross-platform desktop app** with **Electron + React 18**, including the build pipeline and auto-update
- Implemented a **WebSocket monitoring layer** for AI message streaming
- Designed modular architecture for **proxy routing and AI interaction**
- Built a **Next.js admin dashboard** for real-time system monitoring

**Tech Stack**

React • TypeScript • Zustand • Electron • WebSocket • SSE • Playwright • SOCKS5 Proxy • Telegram Web K/A

---

## ZZP
**Software Engineer / Frontend Lead**  
Oct 2023 – Oct 2025  

Brand–creator marketplace platform

- Worked with the CEO on **product roadmap and technical strategy**
- Launched **4 products** and sped up development by **95%**
- Built **AI workflow automation** with **Gemini + n8n + Slack**
- Developed the **ZZP mobile app** with **React Native Expo**, published on the **App Store & Google Play**
- Supported **5,000+ daily active users**
- Built a **Next.js dashboard** integrated with the **TikTok Affiliate API**
- Migrated the mobile app from **pure React Native to a hybrid WebView architecture**, with a bridge between WebView and native
- Maintained internal SDKs, mentored engineers, and reviewed architecture decisions

**Tech Stack**

React Native • Expo • Next.js • AWS • TikTok API • Google API • React Query • React Hook Form • HMAC • SSE • Selenium

---

## Hopee Software
**Frontend Developer**  
May 2022 – Oct 2023 | Onsite  

Software outsourcing for Japanese clients

- **Homis Admin:** Next.js admin system with SEO, complex forms (React Hook Form + Yup), Apollo Client caching
- **Performance:** optimized large data tables with HashMap + Redux; type-safe APIs with GraphQL Code Generation
- **Quality:** Storybook component system (Atomic Design) and **80%+ unit test coverage** with Jest

**Tech Stack**

ReactJS • Next.js • GraphQL • Apollo Client • Redux • Storybook • Jest • Django • SQL • Google Maps API

---

# 🧠 Technical Skills

**Languages:** JavaScript • TypeScript • Go • Rust • Python • C / C++ • C#

**Frontend & Mobile:** React • Next.js • React Native • Expo • Electron • Redux • Zustand • GraphQL • Apollo Client

**Backend & Infrastructure:** PostgreSQL • MongoDB • Docker • Caddy • Cloudflare • AWS • Firebase • GitHub Actions

**AI & Automation:** Claude • Gemini • n8n • Playwright • Selenium • ffmpeg

**Tools:** Storybook • Figma • TipTap • Vitest • Jest

---

# 🎓 Education

**University of Information Technology**  
Major: **Information Systems** · GPA: **8.0**

---

# 🌐 Links

- Portfolio: https://quochuy-portfolio.vercel.app
- GitHub: https://github.com/quochuy2405
- Ơi: https://oiday.vn
- Ơi Đây Marketing Agent: https://marketing-ai.oiday.vn
- Five Cut Pro: https://fivecutpro.com
- TikTok Video Cut Pro: https://tiktok-video-cut-pro.vercel.app
- Email: work.buiquochuy@gmail.com
