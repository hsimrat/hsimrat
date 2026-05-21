# Harsimrat Singh Thukral

**Principal Software Architect · AI Systems & Production Engineering · 20 Years Enterprise**

Founder of [TechScriptAid™](https://techscriptaid.com) (D-U-N-S® 581452107). I architect and ship AI-integrated production systems — not demos. Fortune 500 client engagements span Applied Materials (semiconductor) through ASM Technologies, PepsiCo (supply chain) through Melstar/Genpact, and United Airlines / Virgin Atlantic (aviation revenue management) through RTS Systems.

MBA in Business Analytics from BITS Pilani — bridging deep technical execution with senior business stakeholder strategy.

---

## What I'm shipping right now

### VoiceMeet Pro
Scalable real-time audio meeting platform. Multi-participant rooms, sub-2s latency, studio-grade WebRTC audio (LiveKit), per-participant cloud recording, AI transcription with real speaker names (Whisper large-v3 via Groq), host visibility controls, guest access without registration, waiting room, Google SSO, admin dashboard, Razorpay + Stripe payments. **Live on Google Play production.** React, Node.js/TypeScript, PostgreSQL, Redis, Oracle Cloud.

### ScriptPost AI
Autonomous WordPress content engine powered by local LLMs (Ollama / Qwen 2.5 Coder 14B). Generates 1,500–2,000 word SEO-optimized articles with syntax-highlighted code blocks, auto-fixes 14+ SEO issues, generates Schema.org JSON-LD and AI-powered meta descriptions, intelligent internal linking, batch processing with cron scheduling, and error recovery with exponential backoff. **Zero API costs through local inference.** TypeScript, Node.js, Python tooling, Clean Architecture, DDD.

### Spark
Python multi-agent evaluation system on FastAPI + React/TypeScript Vite. Five concurrent specialist agents (Anthropic Sonnet + Haiku) run via `asyncio.gather` after each interaction, each writing structured evaluations through atomic JSON patching with `asyncio.Lock` (read-inside-lock semantics). Crash-safe SQLite task queue with replay-on-startup recovery. SSE streaming chat. Three-pass JSON extractor with a documented switch trigger to tool-use enforcement when observer failure-rate data justifies the per-call token cost. Schema-versioned profile with auto-migration. **Production-grade Python concurrency and evaluation harness design.**

---

## Engineering approach

Clean Architecture. CQRS with MediatR. Circuit Breaker patterns. Atomic state coordination for concurrent systems. Crash-safe task queues with replay. Domain-driven design. Dependency injection. Repository pattern. Automated CI/CD with dependency-cruiser architecture fitness checks. Structured logging. Typed errors. Transactional reliability.

Every architecture decision is a deferral with a named trigger condition. I document what I'm not building and the signal that says "revisit." That discipline is the difference between a system that scales and one that ships once.

---

## Stack

**Languages:** Python, TypeScript, JavaScript, Node.js, C#, ASP.NET Core, SQL

**AI / LLM:** FastAPI multi-agent orchestration, Ollama (Qwen 2.5 Coder 14B, Gemma) local inference, Anthropic API, OpenAI API, Whisper large-v3 (Groq), RAG pipelines with pgvector, Claude Code in VS Code as primary dev environment

**Backends:** Python/FastAPI, Node.js, ASP.NET Core, PostgreSQL (+ pgvector), Redis, SQLite

**Frontends:** React, Next.js, Vite, Server-Sent Events, WebRTC/LiveKit

**Infra:** Oracle Cloud (ARM A1), AWS, Docker, GitHub Actions, automated CI/CD with architecture fitness checks

---

## Where I write and teach

- **Blog:** [techscriptaid.com](https://techscriptaid.com) — enterprise architecture, AI integration, production engineering
- **YouTube:** [@TECHScriptaid](https://www.youtube.com/@TECHScriptaid) — tutorials on system design, AI integration, Python concurrency, Node.js, React, Docker, cloud deployment
- **VoiceMeet Pro on Google Play:** [com.techscriptaid.voicemeetpro](https://play.google.com/store/apps/details?id=com.techscriptaid.voicemeetpro)

---

## Career

| Period | Role | Company | Domain |
|---|---|---|---|
| 2024 – present | Founder & Software Architect | TechScriptAid™ | AI / SaaS / Consulting |
| 2017 – 2024 | Tech Lead → Principal Engineer | ASM Technologies (consulting Applied Materials) | Semiconductor |
| 2015 – 2016 | Senior Software Developer | SDNA InfoTech | Credit management |
| 2014 – 2015 | Senior Software Engineer | RTS Systems (United Airlines + Virgin Atlantic via Star Alliance) | Aviation revenue management |
| 2013 – 2014 | Senior Software Development Engineer | Winux Software Solutions | Logistics |
| 2011 – 2013 | Lead / Senior Engineer | Clavax Technologies | E-commerce / Onsite Australia |
| 2010 – 2011 | Software Consultant | Melstar @ Genpact (PepsiCo) | Supply chain |
| 2005 – 2009 | Earlier roles | Diginatives, Secure Meters, Bulk Petroleum | Gaming, energy, oil & gas |

---

## Reach out

Architecture consulting, AI integration work, evaluation harness design, multi-agent systems, production engineering — open to selective engagements.

**[techscriptaid.com](https://techscriptaid.com)** · Jaipur, India
