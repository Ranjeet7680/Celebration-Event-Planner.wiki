# Design System & UI Tokens

PromptWars features a cohesive, premium SaaS visual language entitled **"Midnight Luxury"**. It merges dark atmospheric depths with neon violet highlights, ambient gold sparks, restrained glassmorphism, and accessible typography.

---

## 🎨 Color Palette & Design Tokens

```
+--------------------------------------------------------------------------------+
|  MIDNIGHT NAVY      SECONDARY BG       CARD BG            PRIMARY VIOLET       |
|  #0B1020            #11182B            #171F35            #8B5CF6              |
+--------------------------------------------------------------------------------+
|  INDIGO             CELEBRATION GOLD   MAIN TEXT          MUTED TEXT           |
|  #6366F1            #F5C76B            #F8FAFC            #A7B0C5              |
+--------------------------------------------------------------------------------+
|  SUCCESS EMERALD    DANGER / ERROR     BORDER STROKE      SEMI-TRANSPARENT     |
|  #34D399            #FB7185            rgba(255,255,255)  rgba(139,92,246,0.1) |
+--------------------------------------------------------------------------------+
```

### Color Token Table

| Token Name | Hex Value | Tailwind Class / CSS Var | Semantic Usage |
|:---|:---:|:---:|:---|
| **Midnight Navy** | `#0B1020` | `bg-[#0B1020]` | Canvas root background, shell background |
| **Secondary Background** | `#11182B` | `bg-[#11182B]` | Sidebar, sticky navigation, modal backdrops |
| **Card Background** | `#171F35` | `bg-[#171F35]` | Elevated cards, metric panels, table rows |
| **Primary Violet** | `#8B5CF6` | `text-violet-400`, `bg-violet-600` | Primary CTA buttons, brand badges, active links |
| **Indigo** | `#6366F1` | `text-indigo-400`, `bg-indigo-600` | Secondary buttons, gradient endpoints, charts |
| **Celebration Gold** | `#F5C76B` | `text-amber-300`, `bg-amber-400` | Celebratory badges, VIP tags, spark accents |
| **Main Text** | `#F8FAFC` | `text-slate-50` | Primary headings, body copy, card titles |
| **Muted Text** | `#A7B0C5` | `text-slate-400` | Captions, timestamps, inactive icons, helper text |
| **Success Emerald** | `#34D399` | `text-emerald-400`, `bg-emerald-500` | Confirmed RSVPs, completed tasks, under-budget |
| **Error Rose** | `#FB7185` | `text-rose-400`, `bg-rose-500` | Over-budget alerts, declined RSVPs, urgent deadlines |

---

## 🔠 Typography System

- **Primary Font Family**: Inter / Manrope (`system-ui, -apple-system, sans-serif`).
- **Heading 1**: `text-3xl md:text-4xl font-extrabold tracking-tight text-white`
- **Heading 2**: `text-2xl font-bold tracking-tight text-white`
- **Heading 3**: `text-lg font-semibold text-slate-100`
- **Body Regular**: `text-sm text-slate-300 leading-relaxed`
- **Meta / Caption**: `text-xs text-slate-400 font-medium`

---

## 💎 Glassmorphism & Elevation Tokens

Cards and floating dialogs utilize layered semi-transparent dark backgrounds with soft borders:
- **Card Radius**: `rounded-2xl` (16px) or `rounded-3xl` (24px).
- **Glass Border**: `border border-white/10 hover:border-violet-500/30 transition-all`.
- **Card Shadow**: `shadow-xl shadow-black/20`.
- **Backdrop Blur**: `backdrop-blur-md` for sticky navigation headers and modal overlays.

---

## ♿ Accessibility (a11y) Standards

- **Contrast Ratio**: Primary text (`#F8FAFC`) on Card Background (`#171F35`) achieves an **11.4:1 contrast ratio**, well exceeding the WCAG 2.1 Level AAA threshold of 7:1.
- **Keyboard Navigation & Bypass Links**:
  - Global "Skip to main content" link (`<a href="#main-content">`) enables instant keyboard navigation past navigation sidebars.
  - All interactive elements provide visible focus rings (`focus-visible:ring-2 focus-visible:ring-violet-400`).
- **Accessible Dialogs (WCAG 2.1 AA)**:
  - All modal popups implement `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, and `aria-describedby`.
  - Keyboard listeners automatically trap focus and dismiss dialogs upon pressing the `Escape` key.
- **Form Association & Screen Reader Support**:
  - All form controls explicitly bind `<label htmlFor="...">` to `<input id="...">` with standard `autoComplete` attributes.
  - All icon-only buttons include descriptive `aria-label` tags, and live notification badges broadcast updates using `role="status"` and `aria-live="polite"`.
