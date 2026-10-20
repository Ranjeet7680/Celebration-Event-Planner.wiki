# PromptWars — AI-Powered Celebration & Event Planner

<p align="center">
  <img src="https://raw.githubusercontent.com/Ranjeet7680/Celebration-Event-Planner/main/public/assets/header-banner.svg" alt="PromptWars Celebration &amp; Event Planner Header" width="100%" />
</p>

> **"Every celebration starts with a spark."**  
> PromptWars is a full-stack, enterprise-grade AI event and celebration management SaaS platform. It transforms natural-language prompts into production-ready event plans complete with dynamic budgets, multi-phase preparation schedules, prioritized kanban tasks, guest RSVP registries, vendor inquiries, and live analytics.

---

## 🧭 Wiki Documentation Index

Explore the comprehensive engineering documentation for the PromptWars platform:

| Section | Description |
| :--- | :--- |
| **[System Architecture](System-Architecture)** | High-level system topology, Next.js 16 App Router structure, Prisma ORM schema & entity relationships. |
| **[AI Planning Engine](AI-Event-Planning-Engine)** | Dual Gemini & OpenAI provider adapter, strict Zod schema validation, and deterministic demo generator fallback. |
| **[All 20 Pages Directory](All-20-Pages-Directory)** | Detailed walkthrough of all 20 screens, client workflows, state management, and interaction flows. |
| **[REST API Reference](REST-API-Reference)** | Complete documentation of all 17 REST API endpoints, request bodies, query filters, and JSON response models. |
| **[Design System & Tokens](Design-System-&-Tokens)** | Midnight Luxury design philosophy, color palettes, typography tokens, glassmorphism cards, and accessibility standards. |
| **[Testing & Quality Assurance](Testing-&-Quality-Assurance)** | Automated test suites (29/29 assertions), linting, build verification, and boundary safety checks. |
| **[Deployment & Operations](Deployment-&-Operations)** | Environment configuration, database migrations, seed scripts, Dockerization, and production deployment options. |

---

## ⚡ Key Architectural Highlights

```mermaid
graph LR
    A["Natural-Language Prompt"] --> B["AI Synthesis Engine<br/>(Gemini / OpenAI / Demo)"]
    B --> C["Strict Zod Schema Validation"]
    C --> D["Editable Blueprint Preview"]
    D --> E["1-Click Relational Persistence<br/>(Prisma ORM)"]
    E --> F["Live Operations<br/>(Budget, Tasks, RSVPs, Vendors)"]
```

1. **Next.js 16 App Router & React 19**  
   Built on the modern React Server Component foundation with optimized client components, responsive application shells, and zero layout shift.
2. **Prisma ORM & PostgreSQL / SQLite**  
   Type-safe relational database schema modeling users, events, guests, expenses, tasks, vendors, venues, templates, notifications, and audit logs.
3. **Multi-Provider AI Engine with Offline Demo Mode**  
   First-class support for **Google Gemini API** (`GEMINI_API_KEY`) and **OpenAI API** (`OPENAI_API_KEY`). When API keys are not supplied, the platform executes a deterministic, rule-based local generator that produces realistic, production-valid event plans.
4. **Full 20-Page Surface Area**  
   Every single screen required for end-to-end event planning is fully implemented, interactive, and connected with functional state and database endpoints.
5. **Rigorous Quality & Security**  
   29/29 automated test assertions passed, zero ESLint warnings, bcrypt password encryption, server-side Zod validation, and zero API credential exposure to client code.

---

## 🚀 Quick Start Guide

### Prerequisites
- Node.js 18.18.0 or later (Node 20+ recommended)
- npm or pnpm or yarn
- SQLite (included out-of-the-box) or PostgreSQL

### Local Installation
```bash
# Clone the repository
git clone https://github.com/Ranjeet7680/Celebration-Event-Planner.git
cd Celebration-Event-Planner

# Install dependencies
npm install

# Initialize database schema and demo seed data
npx prisma db push
node prisma/seed.js

# Run automated tests
npm test

# Start local development server
npm run dev
```

Visit `http://localhost:3000` in your browser. Demo credentials are pre-configured with 1-click auto-fill on the `/login` screen.

---

## 📊 Core Performance & Verification Stats

- **Automated Tests**: 29/29 assertions passing (100% green).
- **TypeScript & ESLint**: 0 errors, 0 warnings.
- **Production Build**: 37 routes generated cleanly.
- **Page Implementation**: 20/20 complete pages built and styled.
- **API Endpoints**: 17 RESTful route handlers fully operational.
