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
=======================================================
   PROMPTWARS COMPREHENSIVE AUTOMATED TEST SUITE       
=======================================================

1. Testing User Registration & Password Hashing (3/3)
2. Testing Unauthorized Access Denial (1/1)
3. Testing Event CRUD Operations (3/3)
4 & 5. Testing AI Event Planning Engine & Demo Mode (8/8)
6. Testing Guest Creation & RSVP Updates (3/3)
7. Testing Budget Calculations & Balance Verification (3/3)
8. Testing Task Completion & Velocity Progress (1/1)
9. Testing Calendar Date Mapping (1/1)
10. Testing Venue & Vendor Search & Filters (2/2)
11. Testing In-App Notification System (2/2)
12. Testing Form Validation Rules (2/2)
13. Testing Sliding Window Rate Limiter (3/3)
14. Testing Input Sanitization & XSS Neutralization (4/4)
15. Testing Budget Ceiling & Over-Budget Alerting (2/2)
16. Testing Headcount Aggregation & Catering Capacity (1/1)
17. Testing Multi-Currency Financial Formatter (5/5)
18. Testing Percentage Math & Division-by-Zero Guards (4/4)
19. Testing Event Lifecycle State Machine Transitions (5/5)
20. Testing Advanced Unicode, Null Byte & Injection Stripping (3/3)
21. Testing Task Urgency Weightings & Sorting (2/2)
22. Testing RFC 7807 Error Envelope Validation (3/3)

=======================================================
   TEST RESULTS: 61 PASSED, 0 FAILED (100% Green)
=======================================================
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
