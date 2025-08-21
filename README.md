#  QuickAI (PERN) — AI SaaS Platform  

**QuickAI** is an all-in-one AI content and image workspace built with the **PERN stack (PostgreSQL, Express, React, Node.js)**. It centralizes text/image generation, background/object removal, and resume review with secure, plan-based access.  

---

## 📖 Project Description  
QuickAI streamlines content creation and lightweight image editing into a single, authenticated web app.  
Users can:  
- Generate long-form articles and SEO titles  
- Create studio-quality images  
- Remove backgrounds and objects  
- Get actionable resume feedback  

All features are powered by **JWT-protected APIs**, with **free vs premium gating** for scalability and monetization.  

---

## 💡 Problem It Solves  
- **Fragmented toolchains:** Writing, image cleanup, and review are spread across multiple apps.  
- **Time-consuming workflows:** Repetitive content tasks and manual edits slow down delivery.  
- **Quality & consistency:** Inconsistent outputs and no unified publishing or feedback loop.  

---

## ✅ The Solution  
- **Unified workspace:** One web app for text, images, and resume analysis.  
- **Secure access & gating:** Clerk-based authentication, premium-only media tools, and free tier metering.  
- **Operational simplicity:** Serverless Postgres (Neon), Cloudinary media pipeline, Clipdrop for smart edits.  

---

## 🛠️ Tech Stack  
**Frontend:** React 19, Vite 7, Tailwind CSS 4, React Router 7, Clerk React, React Markdown, React Hot Toast 1  
**Backend:** Node.js, Express 5, Clerk middleware (`clerkMiddleware`, `requireAuth`), Multer, Axios  
**Database:** PostgreSQL (Neon) via `@neondatabase/serverless`  
**AI & Media:** Google Gemini (OpenAI SDK with custom `baseURL`), Clipdrop API, Cloudinary  
**Infra/Deploy:** Vercel (client and server), environment-based config  

---

## 🔑 Core Features  
- **Text:** Article generation with length presets; SEO blog title generation.  
- **Images:** Text-to-image; background removal; object removal.  
- **Resume:** PDF upload, structured review and recommendations.  
- **Social Layer:** Publish images, like/unlike creations.  
- **Plans:** Free tier with usage cap for text tools; premium unlocks media features.  

---

## 🏗️ Architecture Overview  
- **Auth:** Clerk JWT on the client; APIs protected by `clerkMiddleware` + `requireAuth`.  
- **Plan logic:** Custom auth middleware sets `req.plan` (free/premium) and tracks `free_usage` in Clerk `privateMetadata`.  
- **Data:** `creations` table stores prompts, outputs, type, publish flag, likes, timestamps.  
- **AI calls:** Text via Gemini; image gen via Clipdrop; media persisted to Cloudinary.  
- **Client <-> Server:** Axios with `Authorization: Bearer <JWT>`; base URL via `VITE_BASE_URL`.  

---

## 👥 Who It’s For  
- **Marketers & content teams:** Faster articles and SEO titles.  
- **Creators & SMBs:** Quick image generation and cleanup without pro tools.  
- **Job seekers:** Instant, actionable resume feedback.  

---

## 🔍 Why It’s Different  
- **Single login, single canvas:** Content, edits, and publishing in one place.  
- **PERN foundation:** Modern, maintainable stack with serverless Postgres.  
- **Production-ready:** CORS, env-based config, upload limits, and plan gating baked in.  

---

## 🔒 Security & Privacy  
- **JWT everywhere:** All API routes require Clerk tokens.  
- **Usage metering:** Free tier tracked via Clerk private metadata.  
- **File safety:** PDF size limit (5MB), controlled media pipeline via Cloudinary.  
- **Least exposure:** No secrets in client; server reads env vars only.  

---

Made by @anuragbaveja
