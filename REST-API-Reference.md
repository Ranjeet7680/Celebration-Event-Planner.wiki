# REST API Reference & Endpoints

PromptWars provides 17 RESTful API route handlers built with Next.js App Router route conventions (`src/app/api/.../route.ts`). All routes accept and return `application/json` unless otherwise specified.

---

## 📌 Summary of API Routes

| Endpoint | Method | Description | Authentication |
|:---|:---:|:---|:---:|
| `/api/events` | `GET` | List all events for the current user | Session |
| `/api/events` | `POST` | Create a new event (manual or AI blueprint) | Session |
| `/api/events/[id]` | `GET` | Get detailed event record with relations | Session |
| `/api/events/[id]` | `PUT` | Update event details (dates, status, budget) | Session |
| `/api/events/[id]` | `DELETE` | Delete event and cascade related records | Session |
| `/api/ai/plan` | `POST` | Generate AI event plan from natural prompt | Public / Session |
| `/api/guests` | `GET` | Get guest list for an event (`?eventId=...`) | Session |
| `/api/guests` | `POST` | Add a new guest to an event | Session |
| `/api/guests/[id]` | `PUT` | Update guest RSVP, group, or details | Session |
| `/api/guests/[id]` | `DELETE` | Remove a guest from the event | Session |
| `/api/budget` | `GET` | Fetch expense items for an event | Session |
| `/api/budget` | `POST` | Add a new expense item to an event | Session |
| `/api/budget/[id]` | `DELETE` | Delete an expense entry | Session |
| `/api/tasks` | `GET` | Fetch tasks list (`?eventId=...`) | Session |
| `/api/tasks` | `POST` | Create a new task | Session |
| `/api/tasks/[id]` | `PUT` | Update task status, priority, or assignee | Session |
| `/api/vendors` | `GET` | Fetch vendor directory with category filter | Public |
| `/api/vendors` | `POST` | Submit a vendor inquiry / RFP | Session |
| `/api/venues` | `GET` | Fetch venues directory with filters | Public |
| `/api/templates` | `GET` | Fetch pre-configured event templates | Public |
| `/api/notifications` | `GET` | List user notifications | Session |
| `/api/notifications` | `PATCH` | Mark notification(s) as read | Session |
| `/api/auth/register` | `POST` | Create a new user account | Public |
| `/api/auth/login` | `POST` | Authenticate user credentials & set cookie | Public |
| `/api/auth/logout` | `POST` | Terminate session & clear cookie | Session |
| `/api/auth/me` | `GET` | Return current session profile | Session |

---

## 🔍 Core Endpoint Specifications

### 1. `POST /api/ai/plan`
Generates a structured, validated celebration plan from natural-language instructions.

#### Request Body:
```json
{
  "prompt": "Plan a 2-day tech hackathon in Bengaluru for 300 developers with a budget of ₹3,00,000.",
  "targetCurrency": "INR"
}
```

#### Successful Response (`200 OK`):
```json
{
  "success": true,
  "mode": "ai", // or "demo" if no API key is provided
  "plan": {
    "eventName": "TechSprint Hackathon Bengaluru",
    "description": "A high-energy 48-hour competitive software hackathon...",
    "category": "CORPORATE",
    "proposedDate": "2026-11-14",
    "location": "Bengaluru, Karnataka",
    "estimatedGuestCount": 300,
    "totalBudget": 300000,
    "currency": "INR",
    "budgetBreakdown": [
      {
        "category": "VENUE",
        "percentage": 35,
        "allocatedAmount": 105000,
        "description": "Tech hub co-working space with gigabit internet"
      },
      {
        "category": "CATERING",
        "percentage": 30,
        "allocatedAmount": 90000,
        "description": "Midnight snacks, energy drinks, and meals"
      }
    ],
    "taskChecklist": [
      {
        "title": "Secure sponsor Wi-Fi infrastructure",
        "category": "LOGISTICS",
        "priority": "URGENT",
        "estimatedDaysBefore": 14
      }
    ]
  }
}
```

---

### 2. `POST /api/events`
Creates an event in the relational database. If `blueprint` is supplied, it transactionally creates child `Expense` and `Task` rows.

#### Request Body:
```json
{
  "title": "Bengaluru TechSprint 2026",
  "category": "CORPORATE",
  "date": "2026-11-14T09:00:00Z",
  "location": "Koramangala, Bengaluru",
  "guestCount": 300,
  "totalBudget": 300000,
  "currency": "INR",
  "blueprint": { /* Full output from /api/ai/plan */ }
}
```

#### Successful Response (`201 Created`):
```json
{
  "success": true,
  "eventId": "evt_clx9218d0001",
  "message": "Event and associated records created successfully."
}
```

---

### 3. `PUT /api/guests/[id]`
Updates a guest's attendance or dietary preferences.

#### Request Body:
```json
{
  "rsvpStatus": "CONFIRMED",
  "plusOnes": 1,
  "dietaryRestrictions": "Vegetarian / Nut allergy"
}
```

#### Response (`200 OK`):
```json
{
  "success": true,
  "guest": {
    "id": "gst_92018",
    "name": "Priya Sharma",
    "rsvpStatus": "CONFIRMED",
    "plusOnes": 1
  }
}
```

---

### 4. `POST /api/budget`
Records an expense against an event.

#### Request Body:
```json
{
  "eventId": "evt_clx9218d0001",
  "title": "DJ & Sound System Stage Rental",
  "category": "ENTERTAINMENT",
  "estimatedAmount": 25000,
  "actualAmount": 24000,
  "status": "APPROVED"
}
```

#### Boundary Validation:
- Negative amounts (`estimatedAmount < 0`) are rejected with `400 Bad Request`.
- If `actualAmount` causes total expenses to exceed `totalBudget`, the API accepts the entry but includes an `overBudget: true` warning header.

---

## 🛑 Error Codes & Formats

Standard RFC 7807 compliant error format:
```json
{
  "error": true,
  "code": "VALIDATION_FAILED",
  "message": "Total budget must be a positive number.",
  "details": [
    {
      "field": "totalBudget",
      "issue": "Expected number > 0, received -500"
    }
  ]
}
```
