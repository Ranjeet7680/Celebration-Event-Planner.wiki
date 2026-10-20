# AI Event Planning Engine

<p align="center">
  <img src="https://raw.githubusercontent.com/Ranjeet7680/Celebration-Event-Planner/main/public/assets/diagram-ai-workflow.svg" alt="AI Event Synthesis Pipeline" width="100%" />
</p>

## Overview

The **AI Event Planning Engine** is the core intelligence component of PromptWars. It transforms unstructured, conversational event descriptions into structured, mathematically balanced, and actionable event plans.

### Example User Prompt:
> *"Plan a college cultural festival for 800 attendees in Kolkata with a budget of ₹5,00,000. It should include a stage, music, food stalls, decorations, security, a volunteer team, and a two-day schedule."*

From this single natural-language sentence, the engine extracts constraints, formats an LLM prompt, generates a comprehensive event blueprint, validates it through Zod, and outputs an editable plan ready for 1-click database insertion.

---

## 🔌 Multi-Provider Adapter Architecture

The AI engine implements an abstract provider interface (`src/lib/ai.ts`):

```
                       +-------------------------+
                       |   AI Provider Adapter   |
                       +------------+------------+
                                    |
          ┌─────────────────────────┼─────────────────────────┐
          ▼                         ▼                         ▼
  +---------------+         +---------------+         +---------------+
  | Google Gemini |         |  OpenAI API   |         | Deterministic |
  | 1.5 / 2.0 Pro |         | GPT-4o / Mini |         | Demo Engine   |
  +---------------+         +---------------+         +---------------+
```

### Provider Precedence Order:
1. **Google Gemini (`GEMINI_API_KEY`)**: When present, invokes Google Gemini models with structured JSON mode and safety filters.
2. **OpenAI (`OPENAI_API_KEY`)**: When Gemini is absent but OpenAI is present, executes structured chat completions via GPT-4o.
3. **Deterministic Local Generator (Fallback)**: When neither API key is configured in `.env`, the system activates an offline, rule-based algorithmic generator. It computes proportional category percentages, realistic timelines, and prioritized task checklists without requiring external internet or API credentials.

> **Transparency Guarantee:** The UI explicitly labels plans generated in offline mode with a **"Demo / Offline Mode"** badge so organizers always know whether output is simulated or model-derived.

---

## 📐 Strict Zod Validation Schema

Every generated event plan must satisfy the `EventPlanSchema` defined in `src/lib/ai.ts`. Any missing fields or invalid types trigger immediate schema validation errors:

```typescript
export const EventPlanSchema = z.object({
  eventName: z.string().min(3),
  description: z.string().min(10),
  category: z.string(),
  proposedDate: z.string(),
  location: z.string(),
  estimatedGuestCount: z.number().int().positive(),
  totalBudget: z.number().positive(),
  currency: z.string().default("INR"),
  budgetBreakdown: z.array(
    z.object({
      category: z.string(),
      percentage: z.number().min(0).max(100),
      allocatedAmount: z.number().nonnegative(),
      description: z.string(),
    })
  ),
  preparationTimeline: z.array(
    z.object({
      phase: z.string(),
      duration: z.string(),
      milestones: z.array(z.string()),
    })
  ),
  eventDaySchedule: z.array(
    z.object({
      time: z.string(),
      activity: z.string(),
      responsibleParty: z.string(),
      notes: z.string().optional(),
    })
  ),
  taskChecklist: z.array(
    z.object({
      title: z.string(),
      category: z.string(),
      priority: z.enum(["LOW", "MEDIUM", "HIGH", "URGENT"]),
      estimatedDaysBefore: z.number(),
    })
  ),
  teamRoles: z.array(
    z.object({
      role: z.string(),
      responsibilities: z.array(z.string()),
      recommendedHeadcount: z.number(),
    })
  ),
  venueRequirements: z.array(z.string()),
  vendorCategories: z.array(z.string()),
  riskAndContingencies: z.array(
    z.object({
      risk: z.string(),
      likelihood: z.enum(["LOW", "MEDIUM", "HIGH"]),
      impact: z.enum(["LOW", "MEDIUM", "HIGH"]),
      mitigation: z.string(),
    })
  ),
  guestCommunicationPlan: z.object({
    saveTheDate: z.string(),
    formalInvitations: z.string(),
    rsvpDeadline: z.string(),
    reminders: z.string(),
  }),
});
```

---

## 🧮 Constraint Extraction Heuristics

The engine extracts key constraints using regular expressions and heuristics prior to LLM submission:
- **Guest Headcount**: Matches patterns like `\b(\d+)\s*(guests?|attendees?|people|pax)\b`.
- **Budget & Currency**: Matches `(₹|\$|€|£|INR|USD)\s*([\d,]+(\.\d+)?)` or expressions like `5,00,000` / `500k`.
- **Location**: Identifies city entities (`Kolkata`, `Mumbai`, `New York`, etc.) via preposition parsing (`in [City]`, `at [Venue]`).
- **Date**: Extracts explicit dates or calculates relative dates (e.g. `next month`, `in 2 weeks`).

---

## 💾 1-Click Database Persistence

When the organizer clicks **"Accept & Create Event"**, the application dispatches the plan payload to `/api/events` which executes a transactional batch write:
1. Creates the parent `Event` record with title, date, location, currency, and total budget.
2. Iterates `budgetBreakdown` to create individual `Expense` records marked with estimated amounts.
3. Iterates `taskChecklist` to create prioritized `Task` records mapped to relative due dates.
4. Initializes the `Guest` registry and default `TeamMember` assignments.
5. Returns the new event ID and redirects the organizer to the **Event Overview** workspace.
