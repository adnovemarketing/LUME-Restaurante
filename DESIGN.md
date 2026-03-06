# Design System: LUME Restaurante
**Project ID:** 4552764081893183643

## 1. Visual Theme & Atmosphere
A sophisticated, modern, and minimalist dining experience that blends Brazilian roots with contemporary gastronomy. The atmosphere is elegant yet warm, utilizing generous whitespace, large evocative imagery, and a high-contrast dark/light mode experience to feel premium and exclusive.

## 2. Color Palette & Roles
* **Warm Gold - Primary** (#c09e5d) - Used for primary actions, buttons, highlighting important elements, and subtle borders.
* **Soft Off-White - Background Light** (#f8f7f6) - Used as the primary background for the light theme, providing a soft, non-stark base.
* **Deep Charcoal - Background Dark** (#1d1a15) - Used as the primary background for the dark theme, offering depth and luxury.
* **Slate Text** (slate-900 / slate-100) - High contrast text for readability on respective backgrounds.
* **Muted Slate** (slate-600 / slate-400) - Secondary text for descriptions and less emphasized information.

## 3. Typography Rules
* **Font Family:** 'Inter', sans-serif.
* **Headings:** Bold (700) to Black (900), often with tight letter spacing (`tracking-tight` or `tracking-tighter`) to feel modern and impactful.
* **Body Text:** Light (300) to Regular (400), with relaxed line height (`leading-relaxed`) for breathability and elegance.
* **Small Accents:** Uppercase, bold, with wide letter spacing (`tracking-[0.3em]` or `tracking-widest`) for overlines and small labels.

## 4. Component Stylings
* **Buttons:** Subtly rounded corners (`rounded-lg` / 8px), solid primary color (#c09e5d), dark text (#1d1a15), usually bold, with hover state modifying opacity or slight scaling.
* **Images/Cards:** Subtly rounded corners (`rounded-xl` / 12px), often utilizing aspect ratios like `aspect-video`. Images should have a subtle zoom on hover (`hover:scale-105`) with a slow transition duration (`duration-700` or `duration-1000`) for a premium feel.
* **Dividers/Borders:** Very subtle, using the primary color with low opacity (e.g., `border-primary/10` or an accent line of 1px height with opacity).

## 5. Layout Principles
* **Spacing:** Generous use of whitespace (`py-24`, `mt-16`), creating a breathable and uncluttered layout.
* **Grid:** Structured grids often used for displaying items like menu dishes or gallery images (`grid-cols-2`, `grid-cols-4`).
* **Header:** Fixed at the top, frosted glass effect (`backdrop-blur-md`), minimal and elegant.

## 6. Design System Notes for Stitch Generation
**DESIGN SYSTEM (REQUIRED):**
- Platform: Web, Desktop-first, Responsive
- Theme: High-contrast Minimalist UI supporting both Light and Dark modes.
- Typography: Inter font exclusively. Headings are bold/black and tightly tracked. Body is light/regular and relaxed. Uppercase widely tracked accents are used for section labels.
- Background Light: Soft Off-White (#f8f7f6)
- Background Dark: Deep Charcoal (#1d1a15)
- Primary Accent: Warm Gold (#c09e5d) for buttons, highlights, subtle borders, and specific text elements.
- Text Primary (Light Mode): Slate 900 (#0f172a)
- Text Secondary (Light Mode): Slate 600 (#475569)
- Text Primary (Dark Mode): Slate 100 (#f1f5f9)
- Text Secondary (Dark Mode): Slate 400 (#94a3b8)
- Buttons: Solid Gold (#c09e5d), dark text (#1d1a15), rounded-lg (8px), bold.
- Images: rounded-xl (12px), aspect-video or full cover. Often feature slow hover zoom effects.
- Sections: Ample vertical padding (py-24) to ensure a breathable, premium feel.
