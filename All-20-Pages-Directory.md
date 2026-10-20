# All 20 Pages Directory & User Journeys

PromptWars features a complete 20-page frontend surface area designed for comprehensive celebration planning. Every screen is fully navigable and integrated with interactive state, responsive design, and API connections.

---

## 🗺️ Application Screen Directory

| # | Screen Name | Route Path | Primary Focus | Key Actions |
|---|:---|:---|:---|:---|
| 1 | **Landing Page** | `/` | Product Showcase & Conversion | Interactive prompt demo, feature cards, pricing tiers |
| 2 | **Sign Up** | `/signup` | User Registration | Email/password validation, bcrypt hashing, auto-login |
| 3 | **Login** | `/login` | Authentication | Credential verification, 1-click demo auto-fill |
| 4 | **Onboarding** | `/onboarding` | Preference Profiling | Experience level, preferred currency, favorite categories |
| 5 | **Dashboard** | `/dashboard` | Operational Headquarters | Upcoming events, active budget overview, quick shortcuts |
| 6 | **AI Event Creator** | `/events/create` | Natural-Language Generation | Prompt input, section re-generation, 1-click event creation |
| 7 | **Event Templates** | `/events/templates` | Pre-built Archetypes | Category filtering (Wedding, Tech, Gala), 1-click clone |
| 8 | **Event Overview** | `/events/[id]` | Event Command Center | Cover image, progress metrics, quick links to submodules |
| 9 | **Calendar View** | `/calendar` | Chronological Planning | Monthly, weekly, and agenda views with event pins |
| 10 | **Guest Management** | `/events/[id]/guests` | Attendee Registry | Add/edit guests, RSVP toggling, CSV export |
| 11 | **Invitation Designer** | `/invitations` | Visual Card Studio | Theme picking, editable headings/dates, print/PNG export |
| 12 | **Venue Discovery** | `/venues` | Location Sourcing | Capacity & price filters, amenities, verified badge |
| 13 | **Vendor Marketplace** | `/vendors` | Service Procurement | Caterers, DJs, photographers, inquiry modal |
| 14 | **Budget Planner** | `/events/[id]/budget` | Financial Analytics | Category charts (Recharts), add/delete expense, over-budget alert |
| 15 | **Theme Studio** | `/themes` | Visual Inspiration | Moodboards, hexadecimal color swatches, decoration checklists |
| 16 | **Task Management** | `/events/[id]/tasks` | Kanban Workflow | Drag-style columns (To Do, In Progress, Completed), priority badges |
| 17 | **Team Collaboration** | `/events/[id]/team` | Staff & Delegation | Invite members, role management (Lead, Finance, Logistics) |
| 18 | **Analytics & Reports** | `/analytics` | Performance Telemetry | Budget utilization graphs, RSVP response rates, report download |
| 19 | **Notifications Inbox** | `/notifications` | Alert Center | Real-time task reminders, RSVP updates, mark-all-as-read |
| 20 | **Profile & Settings** | `/settings` | User Configuration | Profile photo, dark mode toggle, password change, sign out |

---

## 🔍 Detailed Screen Walkthroughs

### 1. Landing Page (`/`)
- **Hero Section**: Tagline *"Every celebration starts with a spark"*, dynamic CTA to AI Event Creator.
- **Live Prompt Simulator**: Users can type an event vision or click sample prompts (e.g. *College Cultural Fest*, *Destination Wedding*, *Tech Hackathon*) to preview AI generation.
- **Feature Showcase**: Visual cards illustrating AI synthesis, smart budgeting, guest lists, and vendor matchmaking.
- **Pricing Matrix**: Starter, Pro Organizer, and Agency tiers with clear feature breakdown.

### 2. AI Event Creator (`/events/create`)
- **Input Form**: Multi-line natural-language prompt field with constraint helpers (date picker, headcount slider, currency switcher).
- **Generation Progress**: Visual pulsing status while LLM or local demo engine generates the plan.
- **Interactive Plan Preview**:
  - Event metadata header (Name, category, date, location).
  - 6-Category Budget Breakdown table with percentage bars.
  - Preparation Timeline phases (e.g. Concept, Vendor Booking, Final Prep, Event Day).
  - 48-Hour Hourly Schedule rundown.
  - Task Checklist with priority indicators (`URGENT`, `HIGH`, `MEDIUM`).
  - Risk & Contingency mitigation table.
- **Action Buttons**: "Regenerate Plan", "Edit Details", and "Accept & Create Event".

### 3. Guest Management (`/events/[id]/guests`)
- **Attendee Table**: Search bar, group filter (VIP, Family, Friends, Staff), and status filter (Confirmed, Pending, Declined).
- **Inline RSVP Toggle**: Fast status switching with real-time percentage recalculation.
- **CSV Data Export**: One-click download of the complete guest list for offline catering and badge printing.

### 4. Budget Planner (`/events/[id]/budget`)
- **Summary Cards**: Total Allocated, Actual Spent, Remaining Balance, and Utilization Rate.
- **Interactive Charts**: Donut and Bar charts powered by Recharts showing category distribution.
- **Over-Budget Guard**: Automatically triggers amber/red alert warnings when expenses exceed the allocated budget ceiling.

### 5. Task Management (`/events/[id]/tasks`)
- **Kanban Board**: 3 visual swimlanes:
  - `To Do`
  - `In Progress`
  - `Completed`
- **Card Metadata**: Task title, category pill, priority badge (`URGENT`, `HIGH`), assignee avatar, and due date.
- **Task Creation Modal**: Fast dialog to add tasks directly into specific stages.

### 6. Venue Discovery & Vendor Marketplace (`/venues` & `/vendors`)
- **Filter Controls**: City, capacity ranges, price tier (`$`, `$$`, `$$$`), and specialty categories.
- **Verified Badges**: Clear visual differentiation between verified partner vendors and simulated demo listings.
- **Inquiry Modal**: Allows organizers to send RFPs (Request For Proposals) with expected headcounts and dates.
