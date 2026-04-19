# Design System Document: The Global Concierge

## 1. Overview & Creative North Star

### The Creative North Star: "The Digital Diplomat"
This design system moves beyond the utility of a standard visa tracker to become a premium, high-end editorial experience. We are not just building a "form-management tool"; we are crafting a "Digital Diplomat"—an interface that feels authoritative, calm, and effortlessly sophisticated. 

To break the "template" look common in Android applications, this system utilizes **Intentional Asymmetry** and **Tonal Depth**. We prioritize breathing room over information density. By using overlapping elements (e.g., a card partially resting on a hero section) and high-contrast typography scales between the Manrope headlines and Inter body text, we create a layout that feels curated rather than generated.

---

## 2. Colors & Surface Architecture

The palette is a sophisticated exploration of blues and whites, utilizing the full depth of Material 3's tonal ranges to define structure without visual clutter.

### The "No-Line" Rule
**Explicit Instruction:** You are prohibited from using 1px solid borders to section off content. Boundaries must be defined solely through:
1.  **Background Color Shifts:** Placing a `surface-container-low` card against a `surface` background.
2.  **Tonal Transitions:** Using `surface-bright` for primary actions and `surface-dim` for secondary utility areas.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers—like stacked sheets of fine stationery. 
*   **Base Layer:** `background` (#f7f9fb)
*   **Secondary Sectioning:** `surface-container-low` (#f2f4f6)
*   **Primary Interaction Cards:** `surface-container-lowest` (#ffffff)
*   **High-Priority Floating Elements:** `surface-bright` (#f7f9fb)

### The "Glass & Gradient" Rule
To elevate the "Abroad" theme, use Glassmorphism for floating navigation bars or modal overlays. Use semi-transparent `surface` colors with a `backdrop-blur` of 20px–40px. 
*   **Signature Textures:** Apply a subtle linear gradient (from `primary` #003d9b to `primary_container` #0052cc) at a 135-degree angle for main CTAs and hero headers. This provides a "soul" to the blue that flat hex codes cannot achieve.

---

## 3. Typography

Our typography creates a clear editorial hierarchy, balancing the modern geometry of **Manrope** with the high-legibility utility of **Inter**.

*   **Display & Headlines (Manrope):** Use `display-lg` through `headline-sm` for high-impact moments—visa approval status, country names, or welcome messages. These should feel like magazine headings: bold and spacious.
*   **Titles & Body (Inter):** Use `title-lg` for card headers and `body-md` for instructional text. Inter’s neutral character ensures that complex legal requirements remain readable and non-intimidating.
*   **Labels (Inter):** Use `label-md` in `on_surface_variant` (#434654) for metadata. The slight color shift provides hierarchy without needing to change font weight.

---

## 4. Elevation & Depth

We reject traditional drop shadows in favor of **Tonal Layering** and **Ambient Light**.

*   **The Layering Principle:** Depth is achieved by stacking. Place a `surface-container-lowest` card (Pure White) on a `surface-container-low` section to create a soft, natural lift.
*   **Ambient Shadows:** If a floating effect is required (e.g., a Fab or a floating "Apply Now" button), use an extra-diffused shadow:
    *   *Blur:* 24px - 32px
    *   *Opacity:* 4% - 6%
    *   *Color:* Use a tinted version of `on_surface` (#191c1e) rather than pure black to mimic natural light.
*   **The "Ghost Border" Fallback:** If a container requires more definition for accessibility, use the `outline_variant` token (#c3c6d6) at **15% opacity**. Never use 100% opaque borders.

---

## 5. Components

### Buttons
*   **Primary:** High-rounded (`full` radius). Use the Signature Gradient (Primary to Primary-Container). Text should be `label-md` in `on_primary`.
*   **Secondary:** `surface-container-high` background with `on_primary_fixed_variant` text. No border.
*   **Tertiary:** Ghost style. No background, no border. Use `primary` for text.

### Input Fields
*   **Styling:** Large `md` (0.75rem) corner radius. Use `surface-container-highest` as the background. 
*   **States:** On focus, transition the background to `surface-container-lowest` and add a 2px "Ghost Border" using the `primary` color at 30% opacity.

### Cards & Lists
*   **Rule:** **Forbid the use of divider lines.** 
*   **Implementation:** Separate list items using vertical white space (16dp-24dp). Use a `surface-container-lowest` card with `lg` (1rem) roundedness to group related visa information.

### Selection & Filtering (Chips)
*   **Filter Chips:** Use `secondary_container` for the selected state and `surface-container-high` for the unselected state. This keeps the "Blue and White" theme cohesive without introducing unnecessary colors.

### Additional Specialized Components
*   **Progress Stepper:** Use a "thick-to-thin" line logic. Completed steps use a `primary` 4dp line; upcoming steps use a `outline_variant` 1dp line.
*   **Visa Status Badge:** Utilize `tertiary_container` (#a33500) for "Action Required" and `primary_fixed` (#dae2ff) for "In Progress" to provide tonal variety that isn't the standard "Traffic Light" green/red.

---

## 6. Do’s and Don’ts

### Do
*   **Do** use asymmetrical margins (e.g., 24dp left, 16dp right) for headline elements to create an editorial feel.
*   **Do** embrace the `xl` (1.5rem) roundedness for large containers to soften the professional tone.
*   **Do** use `surface_tint` at low opacities (5%) over images to keep them on-brand.

### Don't
*   **Don't** use pure black (#000000) for text. Always use `on_surface` (#191c1e) to maintain a premium, softer contrast.
*   **Don't** use standard Material 3 shadows. They are too "heavy" for this system; stick to tonal shifts and ambient shadows.
*   **Don't** cram icons. Every icon should be surrounded by at least 12dp of padding to maintain the "Minimal" promise.