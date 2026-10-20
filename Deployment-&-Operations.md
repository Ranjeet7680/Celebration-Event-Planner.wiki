# Deployment & Operations Guide

This guide details environment setup, database provisioning, containerization, and production deployment for PromptWars.

---

## 🔑 Environment Variables Reference

Create a `.env` file in the project root:

```ini
# Application Port and Host
PORT=3000
NODE_ENV=production

# Database Connection (Prisma)
# SQLite (default for local development / portable demo):
DATABASE_URL="file:./dev.db"

# PostgreSQL (Production recommended):
# DATABASE_URL="postgresql://user:password@host:5432/celebration_db?schema=public&sslmode=prefer"

# Session Security Secret (32+ random characters)
SESSION_SECRET="your-super-secret-random-hex-string-for-auth"

# AI Model Provider Credentials (Optional - deterministic fallback activates if omitted)
# Google Gemini API:
GEMINI_API_KEY="AIzaSyYourGeminiApiKeyHere"

# OpenAI API:
OPENAI_API_KEY="sk-proj-YourOpenAiApiKeyHere"
```

---

## 🗄️ Database Provisioning & Seeding

### 1. Initialize Prisma Database Schema
```bash
# Push Prisma schema to the database
npx prisma db push
```

### 2. Populate Realistic Seed Data
Executes `prisma/seed.js` to create demo users, templates, venues, vendors, and sample events:
```bash
node prisma/seed.js
```

---

## 🚢 Production Deployment Options

### Option A: Vercel (Recommended for Next.js)
1. Push your repository to GitHub.
2. Import the project in your Vercel Dashboard.
3. Configure Environment Variables (`DATABASE_URL`, `SESSION_SECRET`, `GEMINI_API_KEY`).
4. Set Build Command: `prisma generate && next build`.
5. Deploy.

### Option B: Docker Container
Use the production-ready multi-stage `Dockerfile`:

```dockerfile
# Stage 1: Dependencies
FROM node:20-alpine AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci

# Stage 2: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npx prisma generate
RUN npm run build

# Stage 3: Runner
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/public ./public
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/prisma ./prisma

EXPOSE 3000
ENV PORT=3000
CMD ["node", "server.js"]
```

Build and run:
```bash
docker build -t promptwars:latest .
docker run -p 3000:3000 --env-file .env promptwars:latest
```

---

## 🩺 Health Check & Monitoring

- **Application Health**: `GET /api/auth/me` returns HTTP 200/401 when the Next.js server is operational.
- **Database Status**: Any query through `/api/events` validates Prisma database connectivity.
- **AI Engine Status**: `/api/ai/plan` returns `{ "mode": "ai" | "demo" }` to verify provider status.
