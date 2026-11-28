<h2>Hi, I'm enso 👋</h2>

**Aspiring IT consultant · Business × Tech × AI**

Systems engineer who turns business problems into working products — from requirements to deployed prototypes, with AI as a co-builder. Tech & AI blogger, trilingual (中文 · 日本語 · English).

技术 & AI 博主，写 [円相笔记](https://enso-blog.ensopresentenso.workers.dev/)。从需求整理到上线原型，和 AI 一起把业务问题落成能用的产品。<br>
業務課題を、要件整理から動くプロトタイプまで AI と一緒に形にしています。

### 🧭 What I bring

- **Business → Requirements → Product**：把模糊的需求拆清楚，做成可以试用的原型
- **AI-assisted delivery**：用 Claude Code 等工具快速交付，后端、部署、数据都能落地
- **Trilingual bridge**：中文 · 日本語 · English，在客户、业务和开发之间沟通

---

### 🚀 Projects

| Project | What it is | Built with |
|---|---|---|
| **[円相笔记 Ensō Notes](https://enso-blog.ensopresentenso.workers.dev/)** | 个人技术与思考博客 · Personal blog on tech, AI and thinking | Astro · Cloudflare Workers |
| **[🐞 supportive-insect](https://github.com/enso-12/supportive-insect)** · [Live demo](https://enso-12.github.io/supportive-insect/) | 住在浏览器里的心情记录瓢虫，三语、零追踪 · A tiny mood tracker that lives in your browser | HTML · CSS · JavaScript |
| **[华晨宇.skill](https://github.com/enso-12/huachenyu-skill)** | 用公开采访蒸馏出的心智模型，每条标注出处 · A Claude Code skill distilled from public interviews | Claude Code Skill |
| **Lang Study** <sub>private</sub> | 每天读一页、录音、复述、自动整理生词的语言学习站 · Daily reading & shadowing app with AI-curated vocabulary | Python · FastAPI · SQLite · Docker · AWS EC2 |
| **FE Study** <sub>private</sub> | 基本情報技術者試験 学习站：番茄钟、讲解、真题、错题本 · Exam-prep site with pomodoro, explanations and past papers | Python · HTML · JavaScript |

### 🏗️ How I ship — two deployment models

按需求选架构：纯内容用无服务器，需要后端和数据就自建。<br>
Pick the architecture by the requirement: serverless for content, self-hosted when you need a backend and data.

| | **円相笔记** — static & serverless | **Lang Study / FE Study** — full-stack & self-hosted |
|---|---|---|
| **Architecture** | Astro builds static HTML → served by Cloudflare Workers (Static Assets) on the global edge | Python backends (FastAPI + SQLite in Docker; a lightweight service under systemd) behind an nginx reverse proxy with HTTPS, on one AWS EC2 instance |
| **Deploy** | `git push` → Cloudflare builds and deploys automatically | One scripted deploy over SSH: build → swap container → health check → auto-rollback on failure |
| **Why** | Content only: no server to maintain, fast everywhere, free tier | Needs APIs, a database and private study data; two apps share one server under separate paths |
| **Ops** | Nothing to run | Scripted database backups, health checks, access control |

### 🛠️ Tech

![Java](https://img.shields.io/badge/Java-007396?style=flat&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat&logo=astro&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=claude&logoColor=white)

### 💬 Ask me about

AI-assisted development · IT consulting · 技术写作 · 日本語学習

⚡ *I lift, I ride, I ship* 🏋️ 🚴 💻

<img src="https://github-readme-stats.vercel.app/api?username=enso-12&show_icons=true&hide_border=true&count_private=true" alt="enso's GitHub stats" height="150">
