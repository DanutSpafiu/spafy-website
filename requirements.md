# requirements.md — spafy.ro Landing Page Redesign

## ⚠️ Critical instruction — no guessing allowed

**Before writing a single line of code**, read this entire document and `main.jpeg` carefully.

If **anything** is unclear, ambiguous, or missing — a file name, an asset path, a color, a font, a layout detail, anything — you **must stop and ask**. Do not guess, do not assume, do not proceed with "a reasonable interpretation." Ask first, then implement.

This rule applies throughout the entire implementation. If you encounter something unexpected mid-way (e.g. the project structure differs from what's described, an asset is missing, a filename doesn't match), **stop and ask** before continuing.

The goal is zero surprises. Every decision that isn't explicitly covered here must be confirmed with the user before it is made.

---

## Overview

The website currently opens directly to the shop presentation (`index.html`).
The goal is to introduce a **new landing/splash page** that is the first thing visitors see when they open the website. This page presents both business arms of the Spafy company and lets the user choose which one to explore.

---

## What needs to be done

### 1. Create a new landing page: `main.html` (or rename current `index.html`)

This new page will be the **entry point** of the website (i.e. the new `index.html`).

It should visually replicate the design provided in `main.jpeg` — the image attached in this brief — which shows:
- The **spafy.ro** logo at the top
- A headline: **"DOUĂ POVEȘTI. ACEEAȘI PROMISIUNE."**
- A subheading inviting the user to choose which story interests them
- **Two cards**, one for each business:
  1. **laDoiPași by SPAFY** — the neighborhood market/shop
  2. **SPAFY Materiale de Construcții** — the construction materials depot (founded 1996)
- Each card contains:
  - Brand logo/badge
  - A headline and short bullet-point features
  - A **"Descoperă povestea →"** CTA button
    - The laDoiPași card uses a **green** button
    - The SPAFY Construcții card uses a **yellow/orange** button
- A footer tagline: *"Indiferent de alegere, rămânem alături de tine, în orice proiect."*

### 2. Button behavior (for now)

Both **"Descoperă povestea"** buttons should redirect to the **current shop page** (`index.html` — which will be renamed, see step 3).

> This is a temporary setup. In the future, each button will point to its own dedicated page. The developer will update the hrefs manually at that time.

### 3. Rename the existing `index.html`

Rename the **current** `index.html` (the existing shop presentation) to something like `shop.html` or `ladoipasi.html`, so that the new landing page can take the `index.html` slot.

Update any internal links within the old page accordingly.

---

## Design requirements

> **The implementation must be a pixel-perfect recreation of `main.jpeg`. Treat it as the final design spec, not just inspiration. Every detail below is derived directly from that image and must be matched exactly.**

### Layout & structure (from `main.jpeg`)
- Full-width **dark black background** (`#0a0a0a`)
- At the top: `spafy.ro` logo — "spafy" in bold **orange/amber**, ".ro" in **white**, large centered
- Below logo: all-caps headline **"DOUĂ POVEȘTI. ACEEAȘI PROMISIUNE."** in white
- Subheading in smaller white text: *"Alege povestea care te interesează și descoperă cum construim, zi de zi,"* with **"încredere"** highlighted in orange and **"valoare"** in green
- Two vertically stacked cards, each filling most of the screen width with **rounded corners** and a **dark overlay on a store photo background**

### Card 1 — laDoiPași (top card)
- Background: photo of the laDoiPași store front (use existing asset from project)
- Top-left: **laDoiPași logo** (orange chevron arrows + shopping tag icon) with tagline *"Găsești exact ce-îți dorești"* on a green pill/badge, and **"SPAFY"** label in orange below
- Headline: **"LIDER ÎN COMERȚUL"** (white, bold) + **"DE PROXIMITATE"** (green, bold)
- Green horizontal divider line beneath headline
- Three bullet points with **green circle icons**:
  - 🛒 Produse pentru casă și grădină
  - 📍 Aproape de tine, în cartierul tău
  - 👥 Prețuri bune, în fiecare zi
- CTA button: **green pill button** — "Descoperă povestea →", full-width at card bottom

### Card 2 — SPAFY Materiale de Construcții (bottom card)
- Background: photo of the SPAFY construction depot (use existing asset from project)
- Top-left: **SPAFY oval logo** — yellow oval with "SPAFY" bold black text, brick icons, and "1996" underneath
- Headline: **"SPAFY"** (white) + **"MATERIALE"** (yellow/amber, bold) + **"DE CONSTRUCȚII"** (yellow/amber, bold)
- Yellow horizontal divider line beneath headline
- Three bullet points with **yellow/amber square-ish icons**:
  - 🧱 Materiale de calitate pentru orice proiect
  - ⛑ Experiență și consultanță de la specialiști
  - 🚛 Soluții complete pentru construcții
- CTA button: **yellow/amber pill button** — "Descoperă povestea →", full-width at card bottom

### Footer
- Small **"S."** Spafy icon on the left (golden circle)
- Text: *"Indiferent de alegere, rămânem alături de tine, în orice proiect."*
- Heart icon on the right

### Typography & colors
- Do **not** use generic fonts (no Inter, Roboto, Arial, system-ui)
- Use a bold, modern sans-serif — something like **Montserrat** or **Oswald** for headings (match the weight and style visible in `main.jpeg`)
- Exact colors to extract from the image:
  - Orange/amber: `#F5A623` (Spafy brand)
  - Green: `#4CAF50` or the exact green from the laDoiPași logo
  - Dark card overlay: semi-transparent black over photo (`rgba(0,0,0,0.55)`)
  - Card border: subtle rounded border matching the image

### Responsiveness
- The reference image is a **mobile layout** — implement mobile-first
- On desktop, the two cards can sit **side by side** in a two-column grid
- All spacing, padding, font sizes must feel proportional and balanced across breakpoints

### Interactions
- Smooth hover effect on both cards (slight brightness lift or border glow)
- Button hover: darken slightly, small scale transform
- Follow the **frontend-design skill** (`/mnt/skills/public/frontend-design/SKILL.md`) for motion and polish

---

## File structure after implementation

```
/
├── index.html          ← NEW landing page (was main.html / newly created)
├── ladoipasi.html      ← RENAMED from old index.html (shop presentation)
├── main.jpeg           ← Reference image (do not delete)
└── ... (rest of existing assets unchanged)
```

---

## Constraints & notes

- **Do not modify** the existing shop page content — only rename the file and update internal self-referencing links if any
- All assets (images, logos, CSS, JS) already present in the project can be reused freely
- The new page should load fast — avoid heavy external dependencies if possible; vanilla HTML/CSS/JS is preferred unless the project already uses a framework
- The existing website is live at **https://spafy.ro** — treat this as a production-grade change

---

## Summary of tasks (in order)

1. Read `/mnt/skills/public/frontend-design/SKILL.md` before writing any code
2. Rename `index.html` → `ladoipasi.html` (or equivalent)
3. Create new `index.html` matching the design in `main.jpeg`
4. Both CTA buttons link to `ladoipasi.html` (temporary)
5. Verify responsive layout on mobile and desktop
