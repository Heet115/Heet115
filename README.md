<div align="center">

# Heet Viradiya

### Full-Stack Developer

**Ahmedabad, India** &nbsp;·&nbsp; [heet-viradiya.vercel.app](https://heet-viradiya.vercel.app) &nbsp;·&nbsp; [GitHub](https://github.com/Heet115) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/heet-viradiya) &nbsp;·&nbsp; [hpviradiya05@gmail.com](mailto:hpviradiya05@gmail.com) &nbsp;·&nbsp; +91 6355410801

</div>

---

## 👤 About Me

Full-Stack Developer building production web applications with **Next.js, React, TypeScript, PostgreSQL/Supabase, MongoDB, and Firebase**. My shipped work links biomass trading purchases to sales with exact integer-paise math, coordinates 50+ IPO & ASBA accounts, reconciles multi-account bank ledgers atomically, powers 4-role academic operations, manages campus recovery workflows, and curates bespoke gifts using Google Generative AI.

---

## 🛠️ Technical Stack

### Frontend
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=flat&logo=tailwind-css&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?style=flat&logo=shadcnui&logoColor=white)

### Backend & Validation
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=flat&logo=node.js&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-005571?style=flat)
![Server Actions](https://img.shields.io/badge/Next.js_Server_Actions-000000?style=flat&logo=next.js&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=flat&logo=reacthookform&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat&logo=zod&logoColor=white)

### Databases & Auth
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat&logo=supabase&logoColor=black)
![MongoDB](https://img.shields.io/badge/MongoDB_Atlas-47A248?style=flat&logo=mongodb&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Firestore-FFCA28?style=flat&logo=firebase&logoColor=black)
![Clerk](https://img.shields.io/badge/Clerk-6C47FF?style=flat&logo=clerk&logoColor=white)
![NextAuth](https://img.shields.io/badge/NextAuth-000000?style=flat&logo=next.js&logoColor=white)

### Reporting, AI & Deployment
![Recharts](https://img.shields.io/badge/Recharts-22B5BF?style=flat)
![ExcelJS](https://img.shields.io/badge/ExcelJS-217346?style=flat&logo=microsoftexcel&logoColor=white)
![Google AI](https://img.shields.io/badge/Google_Generative_AI-4285F4?style=flat&logo=google&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=flat&logo=cloudinary&logoColor=white)
![Vercel Blob](https://img.shields.io/badge/Vercel_Blob-000000?style=flat&logo=vercel&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)

---

## 🚀 Featured Projects

### [369 TradeDesk](https://369-tradedesk.vercel.app/) — Biomass Trading & Settlement Desk
> **Next.js 16 · TypeScript · Supabase · PostgreSQL · Zod · Recharts · ExcelJS**

[![Live](https://img.shields.io/badge/Live-369--tradedesk.vercel.app-000?style=flat&logo=vercel)](https://369-tradedesk.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Heet115/369--tradedesk-181717?style=flat&logo=github)](https://github.com/Heet115/369-tradedesk)

- Built an internal trading & settlement platform for **369 BIO-ENERGY** linking strictly 1:1:1 purchases, vehicle freight trips, and sales invoices (`TRD` IDs, HSN `44013900`, pre-close GST gates)
- Enforced exact integer-paise arithmetic using BigInt half-up rounding and deterministic Largest Remainder allocation so split costs never drift
- Implemented FIFO oldest-due and manual admin payment allocations, backdated edit recalculation, ageing bands (`1–30`, `31–60`, `61–90`, `90+` days), and multi-sheet ExcelJS/CSV exports

---

### [IPOLog](https://ipolog.vercel.app/) — Multi-Account IPO & ASBA Command Center
> **Next.js 16 · TypeScript · Firebase Auth · Firestore · Upstox API · Recharts**

[![Live](https://img.shields.io/badge/Live-ipolog.vercel.app-000?style=flat&logo=vercel)](https://ipolog.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Heet115/ipolog-181717?style=flat&logo=github)](https://github.com/Heet115/ipolog)

- Tracks IPO bids, bank ASBA utilization, and allotment outcomes across 50+ family and partner accounts with duplicate-category guards
- Integrates live Upstox IPO feeds (60s in-memory TTL cache) and commits bulk allotment & settlement updates in chunked Firestore `writeBatch` operations up to 450 records
- Calculates realized/unrealized profit shares and generates ready-to-send WhatsApp settlement summaries paired with pre-filled `upi://pay` links

---

### [BankLog](https://banklog.vercel.app/) — Personal Finance & Cash Flow Ledger
> **Next.js 16 · TypeScript · Firebase Auth · Firestore · Recharts · SheetJS · jsPDF**

[![Live](https://img.shields.io/badge/Live-banklog.vercel.app-000?style=flat&logo=vercel)](https://banklog.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Heet115/banklog-181717?style=flat&logo=github)](https://github.com/Heet115/banklog)

- Synchronizes multi-account net worth, liquid balances, income, expenses, and transfers in real time via Firestore `onSnapshot` listeners
- Executes income, expense, and inter-account transfer updates inside strict read-before-write Firestore `runTransaction` blocks
- Supports multi-column CSV/Excel bank statement ingestion (`xlsx`), daily/weekly/monthly/yearly recurring schedules, 6-month Recharts cash flow analytics, and formatted `jspdf-autotable` exports

---

### [LearnOps](https://learnops.vercel.app/) — Multi-Role Academic Operations ERP
> **Next.js 16 · TypeScript · MongoDB · Mongoose · Clerk Auth · Cloudinary · Recharts · Zod**

[![Live](https://img.shields.io/badge/Live-learnops.vercel.app-000?style=flat&logo=vercel)](https://learnops.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Heet115/learnops-181717?style=flat&logo=github)](https://github.com/Heet115/learnops)

- Coordinates 18 MongoDB/Mongoose domain models across **Admin, HOD, Professor, and Student** RBAC portals backed by Clerk authentication and Svix webhooks
- Manages hierarchical departments, courses, semesters, classes, bulk CSV/Excel student onboarding, Active Learning Activity (ALA) workflows, and Cloudinary resource uploads (up to 30MB)
- Streams real-time alerts over Server-Sent Events (`/api/notifications/stream`), runs deadline reminder cron jobs, and logs 26+ audit action types alongside HOD submission heatmaps

---

### [CampusClaim](https://campusclaim.vercel.app/) — Smart Campus Lost & Found Portal
> **Next.js 16 · TypeScript · React 19 Compiler · Tailwind CSS v4 · Framer Motion · Vercel Blob**

[![Live](https://img.shields.io/badge/Live-campusclaim.vercel.app-000?style=flat&logo=vercel)](https://campusclaim.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Heet115/campusclaim-181717?style=flat&logo=github)](https://github.com/Heet115/campusclaim)

- Replaces fragmented notice boards with a centralized lost-and-found reporting wizard, searchable/filterable item feed, and claim verification dashboard
- Tracks item and claim lifecycles (`Open`, `Pending`, `Reviewing`, `Approved`, `Returned`) with proof descriptions, claimant messaging UI, and admin moderation views
- Built with React 19 Compiler and Framer Motion choreography for editorial clarity across public, user, and admin workflows

---

### [Present Perfect](https://presentperfect.vercel.app/) — Atelier: Bespoke AI Gifting Concierge
> **Next.js 16 · TypeScript · Google GenAI (`@google/genai`) · Firebase Auth · Firestore · shadcn/ui**

[![Live](https://img.shields.io/badge/Live-presentperfect.vercel.app-000?style=flat&logo=vercel)](https://presentperfect.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-Heet115/present--perfect-181717?style=flat&logo=github)](https://github.com/Heet115/present-perfect)

- Runs four `@google/genai` API routes (`/recommendations`, `/assistant`, `/personalize-message`, `/presentation-ideas`) with resilient curated concierge fallbacks
- Supports structured recipient dossiers (interests, traits, dislikes, budgets, milestones) and conversational modifiers (`cheaper`, `more_personal`, `unique`, `practical`, `romantic`, `"Surprise Me"`)
- Persists 5-tier gift suggestions, active gift plans, multi-item presentation bundles, saved vaults, and gift history per user in Firestore

---

## 💼 Experience & Training

### Web Developer Trainee — Smart WebTech, Jamnagar *(Jan – Apr 2026)*
- Built responsive frontend features in production workflows using **React, JavaScript, HTML, CSS, and Tailwind CSS**; recognized as punctual and hardworking.

### Full-Stack Web Development Bootcamp — Udemy Certificate *(June 2025)*
- Completed **61.5 hours** of structured full-stack web engineering training.

---

## 🎓 Education

| Degree | Institution | Period |
|---|---|---|
| B.E. in Computer Engineering | Lok Jagruti Kendra University, Ahmedabad | 2026 – 2029 (expected) |
| Diploma in Information Technology | Gyanmanjari Innovative University | 2023 – 2026 |

---

## 🌐 Languages

- **English** · **Gujarati** · **Hindi**

---

## 📊 GitHub Stats

<div align="center">

![Heet's GitHub stats](https://github-readme-stats.vercel.app/api?username=Heet115&show_icons=true&theme=dark&hide_border=true&bg_color=14181b&title_color=faf6eb&text_color=a6aeb8&icon_color=f28b66)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Heet115&layout=compact&theme=dark&hide_border=true&bg_color=14181b&title_color=faf6eb&text_color=a6aeb8)

</div>

---

<div align="center">

**[heet-viradiya.vercel.app](https://heet-viradiya.vercel.app)** &nbsp;·&nbsp; [GitHub @Heet115](https://github.com/Heet115) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/heet-viradiya) &nbsp;·&nbsp; [hpviradiya05@gmail.com](mailto:hpviradiya05@gmail.com)

</div>
