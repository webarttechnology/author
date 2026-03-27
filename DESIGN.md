```markdown
# Design System Document: Illuminated Discovery

## 1. Overview & Creative North Star
The Creative North Star for this design system is **"The Field Naturalist’s Ledger."** 

This system moves away from the sterile, modular "SaaS" look and toward a high-end editorial experience. It balances the wonder of a Victorian-era storybook with the rigorous clarity of a scientific journal. We achieve this by rejecting rigid grid lines and generic containers in favor of **intentional asymmetry**, **tonal layering**, and **breathing room**. 

The UI should feel like a living document—organic, resilient, and deeply human. We use overlapping elements and generous whitespace to suggest a sense of "discovery" as the user scrolls, moving away from "templates" toward a bespoke, curated narrative.

---

## 2. Colors & Surface Philosophy
Our palette is rooted in the earth but illuminated by a celestial light. We prioritize warmth and legibility over stark digital contrast.

### Color Tokens
- **Primary (Terracotta):** `#9d3d2e` – Used for moments of resilience and action.
- **Secondary (Moss Green):** `#506449` – Used for growth and grounding elements.
- **Tertiary (Celestial Blue):** `#3c627d` – Used for intellectual discovery and "Aha!" moments.
- **Background (Warm Parchment):** `#fff8ef` – The canvas for all storytelling.

### The "No-Line" Rule
Standard 1px solid borders are strictly prohibited for sectioning. Boundaries must be defined solely through:
1.  **Background Color Shifts:** Use `surface-container-low` sections sitting on a `surface` background.
2.  **Negative Space:** Utilize the Spacing Scale (e.g., `8` or `12`) to separate ideas.
3.  **Organic Dividers:** When a break is essential, use an 'illustrated' hand-drawn SVG line rather than a geometric stroke.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine deckle-edge paper. 
- **The Base:** Always start with `surface`.
- **The Inset:** Use `surface-container-low` for large content blocks.
- **The Focus:** Use `surface-container-highest` for interactive cards or highlighted sidebars.
Each inner container should use a slightly different tier to define its importance, creating a soft, natural depth that mimics physical media.

### Signature Textures & Glass
- **The "Soul" Gradient:** Apply a subtle linear gradient from `primary` to `primary_container` on hero buttons to give them a three-dimensional, "inked" quality.
- **The Glassmorphism Rule:** For floating navigation or modals, use `surface` at 80% opacity with a `backdrop-blur` of 12px. This allows the "parchment" textures underneath to bleed through, ensuring the UI feels integrated rather than pasted on.

---

## 3. Typography: The Narrative Voice
We utilize a high-contrast typographic scale to distinguish between "Story" (Serif) and "Observation" (Sans-Serif).

### The Storytelling Voice (Newsreader)
- **Display LG (3.5rem):** For monumental, poetic headings. Use for the start of new chapters or major life shifts.
- **Headline MD (1.75rem):** For standard section titles. Maintain a slightly tighter line-height to feel like a book title.
- **Role:** This typeface represents the "Resilient" tone. It should be used sparingly to command attention.

### The Educational Voice (Inter)
- **Title LG (1.375rem):** For sub-headers that provide clarity or instructional steps.
- **Body LG (1rem):** Our workhorse for all educational content. 
- **Label MD (0.75rem):** For metadata, scientific-style captions, or small annotations.
- **Role:** This typeface represents "Clarity." It is the steady hand that guides the user through the discovery process.

---

## 4. Elevation & Depth
Depth in this system is achieved through **Tonal Layering** rather than traditional drop shadows.

- **The Layering Principle:** Avoid elevation shadows where possible. Instead, place a `surface-container-lowest` card on a `surface-container-low` section. The subtle shift in parchment tone creates a "soft lift."
- **Ambient Shadows:** If a floating effect is required (e.g., a primary CTA button), use a diffused shadow: `box-shadow: 0 10px 30px rgba(86, 66, 62, 0.08)`. The shadow color should be a tinted version of `on-surface-variant`, never pure black.
- **The "Ghost Border" Fallback:** If a container lacks enough contrast against its background, use the `outline-variant` token at **15% opacity**. It should be felt, not seen.

---

## 5. Components & Primitive Styling

### Buttons: The Tactile Interaction
- **Primary:** Background `primary`, text `on-primary`. Use the `xl` (1.5rem) roundedness scale. No harsh corners.
- **Secondary:** Background `secondary_container`, text `on-secondary_container`.
- **Tertiary:** No background. Use `Newsreader` (Serif) with a custom hand-drawn underline for the hover state.

### Cards: The Specimen Box
- **Rule:** Forbid the use of divider lines inside cards. 
- **Structure:** Use `spacing-6` for internal padding. Separate the title (Serif) from the body (Sans) using a `surface-variant` background "pill" for the category label.
- **Rounding:** Use the `lg` (1rem) roundedness token to keep the feeling "organic" yet structured.

### Input Fields: The Journal Entry
- **Styling:** Use a `surface-container-lowest` fill. 
- **Border:** Use the "Ghost Border" (outline-variant at 20%) only on the bottom edge to mimic a lined journal.
- **Focus State:** Transition the bottom border to `tertiary` (Celestial Blue) and add a very soft `tertiary_container` outer glow.

### Signature Component: The "Discovery Deck"
A horizontal scrolling area for "specimen" cards. Each card uses `surface_container_high` and features an asymmetrical "illustrated" mask for images, making the gallery feel like a series of taped-in polaroids or sketches in a field notes book.

---

## 6. Do’s and Don’ts

### Do
- **Do** use asymmetrical margins. If the left margin is `16`, try a right margin of `20` for a bespoke, editorial feel.
- **Do** use the `tertiary` blue for links and scientific annotations to provide "illumination" against the earthy tones.
- **Do** embrace "Long-Form" scrolling. Let the content breathe using the `24` (8.5rem) spacing token between major thematic shifts.

### Don't
- **Don’t** use pure black (#000) or pure white (#FFF). Always use `on-surface` and `surface_container_lowest`.
- **Don’t** use icons that are too "slick" or corporate. Choose hand-drawn, illustrative icon sets with varying line weights.
- **Don’t** use heavy shadows. If a component feels flat, try changing its background color to a different `surface-container` tier before reaching for a shadow.
- **Don't** use "Salesy" language or aggressive, high-pressure UI patterns (like countdown timers or pop-ups). The tone must remain calm and resilient.```