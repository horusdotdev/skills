---
name: product-concepts
description: Explore and iterate on product concepts visually before writing production code. Use when designing or reinventing a screen, flow, or feature, pitching contrasting UX directions, prototyping motion and interactivity, or producing concept mockups and walkthrough videos for product review.
---

# Product Concepts

Explore product ideas visually and interactively before touching production code.

## Rules

1. **Stay in exploration mode.** Do not modify repository source files. Put prototypes, recording scripts, screenshots, and videos in a scratch or artifact directory outside the repo. Only move to a spec or implementation plan once the user chooses a direction.
2. **Ground visually and technically in the real product first.**
   - Inspect the actual screens, components, CSS/design tokens, data models, and performance constraints involved—especially every existing screen the concept integrates into—plus 1–2 recent reference flows.
   - **Capture real reference screenshots before ideating.** Boot the local app (install/build if needed) and screenshot the real screens being modified and visual benchmarks. Only skip if the app genuinely cannot run locally, and say why.
   - Lock onto the product's real visual identity (theme, palette, typography, spacing, radii, navigation chrome, and component anatomy). Never invent generic OS chrome, fake tab bars, or off-brand themes.
   - Call out the concrete friction points in the current experience before proposing changes.
3. **Deliver the full visual kit (with graceful fallbacks).**
   - **Concept visuals:** Generate high-fidelity mockups layered onto the real product's visual identity. Pass the captured app screenshots as visual references to image generation whenever supported. Inspect every image side-by-side against the real screenshots and user constraints; regenerate any that drift off-brand, invent fake chrome, miss prompt details, or have garbled text/layout.
   - **Interactive prototype:** Build a self-contained, throwaway HTML/CSS/JS prototype reproducing the real app's tokens, theme, chrome, and screen layouts—not a generic wireframe—demonstrating the real motion, transitions, and interactivity.
   - **Paced keynote walkthrough video:** Record a smooth walkthrough per concept using a headless browser (e.g. Playwright) and `ffmpeg` (`libx264`, `yuv420p`, `+faststart`). Frame the interactive prototype beside concise live chapter callouts, include a visible tap/cursor indicator and smooth scrolling, and hold each beat long enough (1.5–4s) for viewers to read and follow. Spot-check multiple rendered frames (initial, mid-interaction, overlays/sheets) for text overlap, clipped controls, or off-brand styling—fix and re-record before sharing.
   - If image generation or video recording tools are unavailable in the current environment, note it briefly and deliver the remaining artifacts.
4. **Explore contrasts and stress-test scale.**
   - When the solution space is open or the user asks for options, propose 2–3 genuinely distinct directions rather than minor variations, and summarize them in a compact comparison table (core hook, strength, scaling/trade-offs, mix-and-match potential).
   - Actively probe real-world edge cases: high data volume, large groups/lists, empty or settled states, and personality/delight where it fits the product.
   - When iterating on feedback, briefly state what broke in the previous concept and how the updated version fixes it.
5. **Present inline and end with a decision prompt.** Deliver the review directly in your reply rather than hiding it behind an external markdown file. Embed reference screenshots, concept mockups, and walkthrough videos inline (`![caption](/absolute/path)`) alongside each option—never as plain file links—link the clickable HTML prototype(s), and close with 2–3 sharp product questions or mix-and-match suggestions.
