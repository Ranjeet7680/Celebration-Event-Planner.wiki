# System Architecture & Technical Design

<p align="center">
  <img src="https://raw.githubusercontent.com/Ranjeet7680/Celebration-Event-Planner/main/public/assets/diagram-architecture.svg" alt="PromptWars Full-Stack Architectural Topology" width="100%" />
</p>

## Overview

PromptWars is engineered following a modular, 3-tier architecture built entirely in TypeScript:
1. **Client Presentation Tier**: Next.js 16 App Router with React 19, Tailwind CSS, Lucide icons, Framer Motion, and Recharts.
2. **Application & Business Logic Tier**: Next.js Server Actions and Route Handlers, Zod schema validation, multi-model AI provider adapter, and session authorization.
3. **Persistence & Data Tier**: Prisma ORM abstraction layer connected to SQLite (default for development/portable demo) or PostgreSQL (for production scale).

---

## 🏗️ 3-Tier Architectural Topology

```
+-----------------------------------------------------------------------------------+
|                            CLIENT PRESENTATION TIER                               |
| Next.js 16 App Router  |  React 19 Hooks & Server Components  |  Tailwind CSS     |
| Recharts Analytics     |  Lucide Icons   |  Responsive App Shell & Modal Dialogs  |
+-----------------------------------------------------------------------------------+
                                      │  HTTPS / JSON / Server Actions
                                      ▼
+-----------------------------------------------------------------------------------+
|                        APPLICATION & BUSINESS LOGIC TIER                          |
|  17 REST Route Handlers (/api/events, /api/ai/plan, /api/budget, /api/tasks...)   |
|  Zod Runtime Validation  |  Bcrypt Password Hash  |  Session Cookie Auth          |
|  AI Multi-Provider Engine Adapter (Google Gemini / OpenAI / Local Deterministic)  |
+-----------------------------------------------------------------------------------+
                                      │  Prisma Client Queries
                                      ▼
+-----------------------------------------------------------------------------------+
|                            PERSISTENCE & DATA TIER                                |
|  Prisma ORM 6.4.1  |  Schema Migrations  |  Declarative Seed Scripts              |
|  SQLite (Local Dev / Embedded) / PostgreSQL (Production Serverless / Supabase)    |
+-----------------------------------------------------------------------------------+
```

---

## 🗄️ Relational Database Schema (Prisma ORM)

The relational schema is defined in `prisma/schema.prisma` with 11 primary models enforcing strict referential integrity and cascading relationships:

```mermaid
erDiagram
    USER ||--o{ EVENT : owns
    USER ||--o{ AUDIT_LOG : generates
    USER ||--o{ NOTIFICATION : receives
    EVENT ||--o{ GUEST : contains
    EVENT ||--o{ EXPENSE : tracks
    EVENT ||--o{ TASK : manages
    EVENT ||--o{ TEAM_MEMBER : collaborates
    EVENT ||--o{ VENDOR : books
    EVENT ||--o{ INVITATION : customizes
```

### Key Entity Models

### 1. `User`
Stores authenticated user accounts, planning preferences, and security credentials:
- `id`: String (UUID / CUID primary key)
- `email`: String (Unique)
- `password`: String (Bcrypt hashed with salt rounds)
- `name`: String
- `role`: Enum (`ORGANIZER`, `PLANNER`, `COLLABORATOR`, `ADMIN`)
- `experienceLevel`: String (`BEGINNER`, `INTERMEDIATE`, `PRO`)
- `preferredCurrency`: String (`USD`, `INR`, `EUR`, `GBP`)
- `createdAt`, `updatedAt`: DateTime

### 2. `Event`
Central entity representing a planned celebration:
- `id`: String (Primary key)
- `title`: String
- `description`: Text
- `category`: String (`WEDDING`, `CULTURAL`, `BIRTHDAY`, `CORPORATE`, `GALA`, `CONFERENCE`)
- `status`: String (`DRAFT`, `PLANNING`, `CONFIRMED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`)
- `date`: DateTime
- `location`: String
- `guestCount`: Integer
- `totalBudget`: Float
- `currency`: String
- `theme`: String
- `userId`: String (Foreign key to `User`)

### 3. `Guest`
Attendee list with real-time RSVP status and communication history:
- `id`: String
- `name`: String
- `email`: String
- `phone`: String?
- `group`: String (`VIP`, `FAMILY`, `FRIENDS`, `COLLEAGUES`, `CREW`)
- `rsvpStatus`: String (`PENDING`, `CONFIRMED`, `DECLINED`)
- `invitationSent`: Boolean
- `dietaryRestrictions`: String?
- `plusOnes`: Integer
- `eventId`: String (Foreign key to `Event`)

### 4. `Expense`
Dynamic financial records enabling multi-category budget tracking:
- `id`: String
- `title`: String
- `category`: String (`VENUE`, `CATERING`, `DECORATION`, `ENTERTAINMENT`, `LOGISTICS`, `MARKETING`, `OTHER`)
- `estimatedAmount`: Float
- `actualAmount`: Float
- `status`: String (`ESTIMATED`, `APPROVED`, `PAID`)
- `eventId`: String (Foreign key to `Event`)

### 5. `Task`
Kanban workflow management with assignment and priority tags:
- `id`: String
- `title`: String
- `description`: Text?
- `category`: String
- `status`: String (`TODO`, `IN_PROGRESS`, `COMPLETED`)
- `priority`: String (`LOW`, `MEDIUM`, `HIGH`, `URGENT`)
- `dueDate`: DateTime?
- `assignedTo`: String?
- `eventId`: String (Foreign key to `Event`)

### 6. `Vendor` & `Venue`
Marketplace listings and active vendor bookings:
- `id`: String
- `name`: String
- `category`: String
- `rating`: Float
- `priceRange`: String
- `contactEmail`, `phone`: String
- `verified`: Boolean
- `isDemo`: Boolean

---

## 🔒 Security Architecture

1. **Credential Safety**:
   - Zero hardcoded API keys. All keys (`GEMINI_API_KEY`, `OPENAI_API_KEY`, `DATABASE_URL`) are read exclusively from environment variables on the server.
   - Client bundles never receive LLM tokens or administrative database strings.
2. **Password Security**:
   - Passwords are encrypted before persistence using `bcryptjs` with high work factor salt rounds.
3. **Injection Prevention**:
   - Prisma ORM automatically prepares and parameterizes all SQL queries, preventing SQL injection.
4. **Input Sanitization**:
   - Every API endpoint parses and validates incoming payloads with strict Zod schemas before running business logic.
