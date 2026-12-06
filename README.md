<img src="https://capsule-render.vercel.app/api?type=waving&color=0:D2301F,100:FFC63D&height=200&section=header&text=Quoc%20Huy%20Bui&fontSize=56&fontColor=ffffff&desc=Software%20Engineer%20%C2%B7%20Frontend%20Lead%20%C2%B7%20Indie%20Founder&fontAlignY=34&descAlignY=60&descSize=18" width="100%" />

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Be+Vietnam+Pro&weight=600&size=22&pause=1200&color=D2301F&center=true&vCenter=true&width=640&lines=Building+products+end+to+end;%C6%A0i+-+QR+ordering+for+Vietnamese+restaurants;AI+marketing+agent+for+small+shops;Go+%C2%B7+Rust+%C2%B7+Next.js+%C2%B7+React+Native" alt="Typing intro" />

<br/>

<a href="mailto:work.buiquochuy@gmail.com"><img src="https://img.shields.io/badge/Email-work.buiquochuy%40gmail.com-D2301F?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://quochuy-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Visit-1C1A17?style=for-the-badge&logo=vercel&logoColor=white" /></a>
<a href="tel:+84388387471"><img src="https://img.shields.io/badge/Phone-%2B84%20388387471-2F9C6A?style=for-the-badge&logo=phone&logoColor=white" /></a>
<img src="https://img.shields.io/badge/Ho%20Chi%20Minh%20City-Vietnam-FFC63D?style=for-the-badge&logo=googlemaps&logoColor=1C1A17" />

</div>

---

## 👋 About Me

```ts
const huy = {
  role: ["Software Engineer", "Frontend Lead", "Indie Founder"],
  experience: "4+ years · web, mobile, desktop",
  focus: ["AI systems", "F&B SaaS", "blockchain SaaS", "real-time apps"],
  cares: ["performance", "architecture", "scalability"],
  sideQuest: "design, build and run my own products end to end",
};
```

---

## 🛠️ Personal Projects

<table>
<tr>
<td align="center" width="33%">
<a href="https://oiday.vn"><img src="https://oiday.vn/design/v3/app-icon/oi-quan-ios-180.png" width="72" /></a><br/>
<b>Ơi</b><br/>
<sub>QR ordering & restaurant management</sub><br/><br/>
<a href="https://oiday.vn"><img src="https://img.shields.io/badge/oiday.vn-live-D2301F?style=flat-square" /></a>
</td>
<td align="center" width="33%">
<a href="https://marketing-ai.oiday.vn"><img src="https://marketing-ai.oiday.vn/img/icon.png" width="72" /></a><br/>
<b>Ơi Đây Marketing Agent</b><br/>
<sub>AI social media marketing on your Mac</sub><br/><br/>
<a href="https://marketing-ai.oiday.vn"><img src="https://img.shields.io/badge/marketing--ai.oiday.vn-live-FFC63D?style=flat-square" /></a>
</td>
<td align="center" width="33%">
<a href="https://fivecutpro.com"><img src="https://fivecutpro.com/_next/image?url=%2Flogo.png&w=384&q=75" width="72" /></a><br/>
<b>Five Cut Pro</b><br/>
<sub>Template-based product videos for TikTok</sub><br/><br/>
<a href="https://fivecutpro.com"><img src="https://img.shields.io/badge/fivecutpro.com-live-1C1A17?style=flat-square" /></a>
</td>
</tr>
</table>

### <img src="https://oiday.vn/design/v3/app-icon/oi-quan-ios-180.png" width="26" /> Ơi · QR ordering & restaurant management
`Founder` · [oiday.vn](https://oiday.vn)

<a href="https://oiday.vn"><img src="https://oiday.vn/vh/og.jpg?v=1" width="100%" /></a>

A free platform for small Vietnamese restaurants and cafés. Diners scan the QR code on the table to order from their own phone: no app, no account. The kitchen gets the order at once, and the table pays by bank-transfer QR or cash. **Live in production with real restaurants.**

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js%2015-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat-square&logo=caddy&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white)
![payOS](https://img.shields.io/badge/payOS-2F9C6A?style=flat-square)

<details>
<summary><b>Highlights</b></summary>
<br/>

- 🏢 **Multi-tenant SaaS:** each shop runs in its own container with its own PostgreSQL schema, database account, and subdomain or custom domain (on-demand TLS)
- ⚙️ **Go backend** with an ERP-style core: sales, POS shifts, stock & BOM, purchasing, general ledger, HR & payroll
- 🦀 **Rust gateway** (tokio + hyper) that routes requests by shop domain, with per-IP and per-shop rate limits
- 📱 **Next.js 15 apps:** Ơi Bàn (diner ordering, shared table cart, bill splitting), Ơi Bếp & Ơi Quầy (kitchen display, table map, cashier), Ơi Quán (menu, inventory, staff, reports), and a platform admin
- 🚀 **Platform service:** sign-up review, Cloudflare DNS, automatic shop provisioning, rolling upgrades with rollback
- 💳 **Payments & invoicing:** VietQR, payOS auto-confirmation, e-invoice queue, web push notifications
- 🔐 **Privacy by design** for Vietnam's Personal Data Protection Law (91/2025): per-shop encryption keys, audited support access, automatic data retention, and a data processing agreement
- 💾 Nightly encrypted backups and Docker Compose deployment on self-hosted infrastructure

</details>

### <img src="https://marketing-ai.oiday.vn/img/icon.png" width="26" /> Ơi Đây Marketing Agent
`Founder` · [marketing-ai.oiday.vn](https://marketing-ai.oiday.vn)

<a href="https://marketing-ai.oiday.vn"><img src="https://marketing-ai.oiday.vn/img/og-2026-12-06.png" width="100%" /></a>

A macOS desktop app that runs a shop's social media marketing with AI. It runs on the owner's machine and uses the owner's own AI account, so no third-party server holds their accounts.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat-square&logo=ffmpeg&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)

<details>
<summary><b>Highlights</b></summary>
<br/>

- 🗓️ AI plans a weekly content calendar based on what was posted and how it performed
- ✍️ Writes posts in the shop's voice, then renders images and vertical videos with voice-over
- 📤 Schedules posts to Facebook, Instagram, Threads, TikTok, and YouTube
- 💬 Finds relevant posts to comment on, with owner approval before anything is sent
- 🦀 Native window in Rust (tao + wry) around a Python pipeline; browser automation over the Chrome DevTools Protocol; video rendering with ffmpeg

</details>

### <img src="https://fivecutpro.com/_next/image?url=%2Flogo.png&w=384&q=75" width="26" /> Five Cut Pro
`Founder` · [fivecutpro.com](https://fivecutpro.com/)

A mobile video creation app for KOCs, KOLs, and sellers who want product videos fast, without complicated editing. Ready-made templates and step-by-step shooting guides help users capture the right footage, then the app turns the clips into short-form sales videos ready for TikTok.

> **Choose a template → Follow the shooting guide → Upload clips → Generate videos → Export & publish**

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)

<details>
<summary><b>Highlights</b></summary>
<br/>

- 🎨 Designed the complete product UX/UI and the multilingual experience for international markets
- 🎬 Template-based workflow with a shooting guide for each required camera angle
- 🧩 Customizable video formulas for reusing different shot combinations
- ⚡ Automatic video assembly from multiple source clips, with batch creation of variations
- 📱 Optimized for vertical 9:16 video and TikTok publishing

</details>

---

## 💼 Work Experience

| When | Company | Role |
|---|---|---|
| Oct 2026 – Present | **Full Color Games** · Remote (USA) | Full-stack Engineer |
| Apr 2026 – Present | **Neovate Pte. Ltd** · Remote (Singapore) | Frontend Developer |
| Dec 2025 – Present | **Vietnam Silicon** · Onsite | Frontend Engineer |
| Dec 2024 – Dec 2025 | **CDEX** · Onsite | Software Engineer → Frontend Team Lead |
| Oct 2023 – Oct 2025 | **ZZP** | Software Engineer / Frontend Lead |
| May 2022 – Oct 2023 | **Hopee Software** · Onsite | Frontend Developer |

<details>
<summary><b>Full Color Games</b> · Full-stack Engineer</summary>
<br/>

- Full-stack engineering for a US-based game company, working remotely

</details>

<details>
<summary><b>Neovate Pte. Ltd</b> · Frontend Developer</summary>
<br/>

- Frontend development and product engineering for a Singapore-based product company

</details>

<details>
<summary><b>Vietnam Silicon</b> · Digital transformation platform for Agriculture AI systems</summary>
<br/>

- Set up the project structure and frontend coding standards
- Designed a scalable frontend architecture for the **HRMS platform**
- Built reusable component systems with **Shadcn UI**
- Improved performance, maintainability, and code quality
- Added **unit testing with Vitest**
- Worked with backend teams on **Python & Frappe HRMS integration**

`ReactJS` `Python` `Frappe HRMS` `Shadcn UI` `Vitest`

</details>

<details>
<summary><b>CDEX</b> · Blockchain SaaS for meme coin trading and AI automation</summary>
<br/>

**Team Lead**
- Mentored developers and resolved technical blockers
- Designed system architecture with the **CTO & Product team**
- Supported career development and roadmap alignment
- Built shared frontend infrastructure packages

**Engineering**
- Built **real-time streaming** with **SSE + Fetch ReadableStream**
- Developed **AI chat automation** with React hooks and Zustand
- Built a **cross-platform desktop app** with **Electron + React 18**, including the build pipeline and auto-update
- Implemented a **WebSocket monitoring layer** for AI message streaming
- Designed modular architecture for **proxy routing and AI interaction**
- Built a **Next.js admin dashboard** for real-time system monitoring

`React` `TypeScript` `Zustand` `Electron` `WebSocket` `SSE` `Playwright` `SOCKS5 Proxy` `Telegram Web K/A`

</details>

<details>
<summary><b>ZZP</b> · Brand–creator marketplace platform</summary>
<br/>

- Worked with the CEO on **product roadmap and technical strategy**
- Launched **4 products** and sped up development by **95%**
- Built **AI workflow automation** with **Gemini + n8n + Slack**
- Developed the **ZZP mobile app** with **React Native Expo**, published on the **App Store & Google Play**
- Supported **5,000+ daily active users**
- Built a **Next.js dashboard** integrated with the **TikTok Affiliate API**
- Migrated the mobile app from **pure React Native to a hybrid WebView architecture**, with a bridge between WebView and native
- Maintained internal SDKs, mentored engineers, and reviewed architecture decisions

`React Native` `Expo` `Next.js` `AWS` `TikTok API` `Google API` `React Query` `React Hook Form` `HMAC` `SSE` `Selenium`

</details>

<details>
<summary><b>Hopee Software</b> · Software outsourcing for Japanese clients</summary>
<br/>

- **Homis Admin:** Next.js admin system with SEO, complex forms (React Hook Form + Yup), Apollo Client caching
- **Performance:** optimized large data tables with HashMap + Redux; type-safe APIs with GraphQL Code Generation
- **Quality:** Storybook component system (Atomic Design) and **80%+ unit test coverage** with Jest

`ReactJS` `Next.js` `GraphQL` `Apollo Client` `Redux` `Storybook` `Jest` `Django` `SQL` `Google Maps API`

</details>

---

## 🧠 Tech Stack

<div align="center">

**Languages**

<img src="https://skillicons.dev/icons?i=js,ts,dart,go,rust,py,cpp,cs&perline=8" />

**Frameworks, Infrastructure & Tools**

<img src="https://skillicons.dev/icons?i=react,nextjs,flutter,electron,redux,graphql,apollo,postgres,mongodb,docker,cloudflare,aws,firebase,githubactions,figma,vitest,jest,selenium&perline=9" />

<sub>Also: React Native · Expo · Zustand · Caddy · Playwright · n8n · ffmpeg · Storybook · TipTap · Claude · Gemini</sub>

</div>

---

## 🎓 Education

**University of Information Technology** · Information Systems · GPA **8.0**

---

<div align="center">

**Portfolio** · [quochuy-portfolio.vercel.app](https://quochuy-portfolio.vercel.app) &nbsp;|&nbsp;
**TikTok Video Cut Pro** · [tiktok-video-cut-pro.vercel.app](https://tiktok-video-cut-pro.vercel.app)

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFC63D,100:D2301F&height=120&section=footer" width="100%" />
