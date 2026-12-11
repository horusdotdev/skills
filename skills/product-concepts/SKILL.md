---
name: product-concepts
description: Explore and iterate on product concepts visually before writing production code. Use when designing or reinventing a screen, flow, or feature, pitching contrasting UX directions, prototyping motion and interactivity, or producing concept mockups and walkthrough videos for product review.
---

# Product Concepts

Explore product ideas visually and interactively before touching production code.

## Rules

1. **Stay in exploration mode.** Do not modify repository source files. Put prototypes, recording scripts, screenshots, and videos in a scratch or artifact directory outside the repo. Only move to a spec or implementation plan once the user chooses a direction.
2. **Ground in the real product first.**
   - Inspect existing screens, components, data models, performance constraints, design tokens/guidelines, and recent reference flows so proposals are both visually native and technically feasible.
   - If the app runs locally, capture reference screenshots of the current experience and visual benchmarks before ideating.
   - Call out the concrete friction points in the current experience before proposing changes.
3. **Deliver the full visual kit (with graceful fallbacks).**
   - **Concept visuals:** Generate high-fidelity mockups matching the product's design system and platform (mobile, web, or desktop). Visually inspect every generated image before sharing; regenerate any with garbled text, broken layout, or off-brand styling.
   - **Interactive prototype:** Build a self-contained, throwaway HTML/CSS/JS prototype demonstrating the real motion, transitions, and interactivity. Link it directly so the user can click through it.
   - **Paced keynote walkthrough video:** Record a smooth ~25–40s walkthrough per concept using a headless browser (e.g. Playwright) and `ffmpeg` (`libx264`, `yuv420p`, `+faststart`). Frame the interactive prototype beside concise live chapter callouts, include a visible tap/cursor indicator and smooth scrolling, and hold each beat long enough (1.5–4s) for viewers to read and follow. Spot-check rendered frames for clipping or scaling issues before sharing.
   - If image generation or video recording tools are unavailable in the current environment, note it briefly and deliver the remaining artifacts.
4. **Explore contrasts and stress-test scale.**
   - When the solution space is open or the user asks for options, propose 2–3 genuinely distinct directions rather than minor variations, and summarize them in a compact comparison table (core hook, strength, scaling/trade-offs, mix-and-match potential).
   - Actively probe real-world edge cases: high data volume, large groups/lists, empty or settled states, and personality/delight where it fits the product.
   - When iterating on feedback, briefly state what broke in the previous concept and how the updated version fixes it.
5. **End with a decision prompt.** Embed screenshots and walkthrough videos, link the clickable prototype(s), and close with 2–3 sharp product questions or mix-and-match suggestions to guide the next iteration.
