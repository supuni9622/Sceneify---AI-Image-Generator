# 🎨 Sceneify — See Yourself in Every Scene

[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=nextdotjs)](https://nextjs.org/)
[![Fastify](https://img.shields.io/badge/Fastify-Framework-blue?logo=fastify)](https://www.fastify.io/)
[![Gemini API](https://img.shields.io/badge/Gemini-API-orange)](https://ai.google.dev/gemini)
[![Stripe](https://img.shields.io/badge/Stripe-Connect-blueviolet?logo=stripe)](https://stripe.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **AI x Web3 x Aesthetics.**  
> Upload your photo → pick a vibe → see yourself in cinematic AI-generated scenes.

---

## 🌈 Overview

**Sceneify** is a next-gen AI web application that turns *your real photo* into stunning themed visuals — fantasy, cinematic, vintage, futuristic, streetwear, and more.  
No prompts, no complexity. Just select, upload, and get your personalized art in seconds.

🧠 Powered by **Gemini API**, built with **Next.js + Fastify**, and inspired by **Web3 UI design**, Sceneify blends *creativity, personalization,* and *community-driven creation.*

---

## ✨ Core Features

### 👤 User Experience
- 🖼️ **AI Scene Generator** — Choose a theme, upload your photo, and see the transformation.  
- 🎨 **Dynamic Attributes** — Adjust color palettes, lighting, outfit tones, and props.  
- 💾 **Personal Gallery** — Free users get 24-hour previews; premium users keep everything.  
- 🔐 **Google Login** — Simple, secure authentication.

### 🧑‍🎨 Creator Mode
- 💡 Create your own prompts and upload sample images.  
- 🗂️ Add attributes, select categories, and preview outputs.  
- 🏆 Submit for approval and earn when others use your prompts.  
- 💰 Integrated with a reward engine — engagement points, revenue share, and marketplace.

### ⚙️ Admin Panel
- 👑 Manage prompts, categories, and creators.  
- 🧾 Approve or reject community submissions.  
- 📊 View analytics (usage, engagement, creator leaderboard).

---

## 💸 Monetization

| Model | Description |
|--------|--------------|
| **Freemium** | Basic access + 24h image retention |
| **Premium** | Permanent gallery, HD downloads, early access scenes |
| **Creator Rewards** | Monthly payouts based on prompt engagement |
| **Revenue Share** | % of premium usage distributed to creators |
| **Prompt Marketplace (Upcoming)** | Creators sell exclusive prompt packs; Sceneify takes commission |

---

## 🧱 Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | Next.js 15, TypeScript, TailwindCSS, shadcn/ui |
| **Backend** | Fastify (Node.js) |
| **Auth** | Google OAuth |
| **AI Engine** | Gemini API |
| **Storage** | AWS S3 |
| **Database** | MongoDB (Atlas), Redis, ClickHouse (analytics) |
| **Queue** | BullMQ (Redis) |
| **Payments** | Stripe Connect |
| **Deployment** | Vercel (Frontend) + AWS ECS (Backend) |

---

## 🧩 System Architecture

```mermaid
graph TD
    User -->|Upload + Select| Frontend
    Frontend -->|REST API| Fastify
    Fastify -->|Generate| GeminiAPI
    Fastify -->|Queue| BullMQ
    BullMQ -->|Process + Save| S3
    Fastify --> MongoDB
    Fastify --> Redis
    Fastify --> ClickHouse
    Fastify --> Stripe
```
# 🚀 Quick Start

## 1️⃣ Clone & Install

git clone https://github.com/<your-username>/sceneify.git
cd sceneify
pnpm install


## 2️⃣ Setup Environment

Create .env file in the root directory:

NEXT_PUBLIC_API_URL=http://localhost:3000
MONGO_URI=
REDIS_URL=
S3_BUCKET_NAME=
GEMINI_API_KEY=
STRIPE_SECRET_KEY=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=

## 3️⃣ Run Development Servers

# Web (Next.js)
pnpm dev:web

# API (Fastify)
pnpm dev:api

## 🧪 Testing (with GitHub Spec-Kit)

Sceneify uses Spec-Kit for structured specs and integration testing.

pnpm run spec
# or
npx spec test


Specs live under /packages/specs:

/specs
 ├── api/
 ├── ui/
 ├── jobs/
 └── integrations/

## 🧠 Marketing Preview (for Launch Page)

“Upload yourself. Unlock new worlds.”
Your photo → Your vibe → Your AI scene.
Sceneify makes it effortless to look like the main character.

## 🧰 Developer Notes

1. Developed in Cursor IDE for fast AI-assisted iteration.
2. All API + UI behavior defined via GitHub Spec-Kit.
3. Uses BullMQ queues for fast, scalable AI image generation.

## 🤝 Contributing

We welcome creators, engineers, and designers to collaborate.

1. Fork this repo
2. Create a branch (feat/your-feature)
3. Commit and push
4. Open a PR 🚀

## 🪙 License

MIT License © 2025 Sceneify

## ✨ Credits

Built by Suu —
Senior Software Engineer, AI Enthusiast & Creator of Sceneify.

“See yourself in every scene.”








