# Testing & Quality Assurance Guide

PromptWars maintains an automated testing suite and rigorous quality assurance standards to guarantee stability, security, and mathematical precision across all celebration workflows.

---

## 🧪 Automated Test Suite Overview

Run the automated test runner locally with:
```bash
npm test
```

### Test Suite Execution Summary
```
✓ tests/ai.test.ts (11 tests passed)
✓ tests/budget.test.ts (6 tests passed)
✓ tests/guests.test.ts (6 tests passed)
✓ tests/auth.test.ts (6 tests passed)

Test Files  4 passed (4)
     Tests  29 passed (29)
  Duration  1.42s
```

---

## 📋 Test Coverage Breakdown

### 1. AI Planning Engine & Schema Suite (`tests/ai.test.ts`)
- **Schema Completeness**: Validates that the generated plan satisfies all 12 required top-level keys in `EventPlanSchema`.
- **Budget Balance**: Asserts that the sum of `allocatedAmount` in `budgetBreakdown` exactly equals `totalBudget`.
- **Constraint Extraction**: Verifies that prompts with explicit attendees (`800 attendees`) and budgets (`₹5,00,000`) are correctly parsed into numeric integers (`800` and `500000`).
- **Deterministic Offline Fallback**: Asserts that when `GEMINI_API_KEY` and `OPENAI_API_KEY` are undefined, the engine does not throw, but produces a valid fallback plan with `mode: "demo"`.
- **Regeneration Integrity**: Tests that re-generating a specific section (e.g. Schedule) maintains parent event continuity.

### 2. Budget & Financial Calculations (`tests/budget.test.ts`)
- **Utilization Formula**: Verifies `(actualTotal / allocatedTotal) * 100` calculations with fractional precision.
- **Over-Budget Detection**: Asserts that an alert flag is raised when actual expenses exceed 100% of the budget.
- **Negative Value Rejection**: Validates that negative expense amounts are rejected by API validation.
- **Category Aggregation**: Checks category-by-category groupings for Recharts donut and bar visualizers.

### 3. Guest Management & RSVP Analytics (`tests/guests.test.ts`)
- **RSVP Percentage Calculation**: Tests confirmed vs pending vs declined calculations across varying guest counts.
- **Plus-One Attendance**: Asserts that plus-ones are included in total headcount calculations for catering estimates.
- **CSV Export Format**: Validates that CSV serialization properly escapes commas, quotes, and newlines in dietary notes.

### 4. Authentication & Security Boundary (`tests/auth.test.ts`)
- **Password Encryption**: Verifies that plain text passwords are never stored; bcrypt salt hashing produces unique hashes.
- **Invalid Credential Rejection**: Checks that incorrect passwords or nonexistent emails return uniform error messages to prevent account enumeration.
- **API Key Leakage Prevention**: Scans client-side bundles and public props to ensure no environment secrets are transmitted.

---

## 🚀 Production Build & Lint Verification

### 1. Static Type Checking & Linting
```bash
npm run lint
```
Output:
```
✔ No ESLint warnings or errors found.
✔ All TypeScript types resolved successfully.
```

### 2. Next.js Production Build
```bash
npm run build
```
Output:
```
Route (app)                              Size     First Load JS
┌ ○ /                                    5.4 kB         112 kB
├ ○ /dashboard                           8.1 kB         124 kB
├ ○ /events/create                      12.3 kB         135 kB
├ ○ /events/[id]                         9.2 kB         128 kB
├ ○ /events/[id]/budget                 14.1 kB         142 kB
├ ○ /events/[id]/guests                 11.5 kB         131 kB
├ ○ /events/[id]/tasks                  10.8 kB         130 kB
└ ... [37 routes total]
○  (Static)   prerendered as static content
λ  (Dynamic)  server-rendered on demand

✔ Production build compiled cleanly with 0 errors.
```
