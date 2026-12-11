---
name: product-concepts
description: Explore and iterate on product concepts visually before writing production code. Use when designing or reinventing a screen, flow, or feature, pitching contrasting UX directions, prototyping motion and interactivity, or producing concept mockups, storyboards, and walkthrough videos for product review.
---

# Product Concepts

Explore product ideas visually and interactively before touching production code.

## Rules

1. **Stay in exploration mode and clean up.** Do not modify repository source files. Save final deliverables (source HTML, storyboards, videos) in a durable folder outside the repo rather than an ephemeral scratchpad, and stop any dev server when finished. Only move to a spec or implementation plan once the user locks in a direction.
2. **Ground visually and technically in the real product first.**
   - Inspect the real screens, components, CSS/design tokens, design system docs (if any), data models, and backend/performance constraints—especially every existing screen the concept touches—plus 1–2 recent reference flows.
   - **Boot the app and capture real screenshots before ideating.** Install/build if needed and screenshot the real screens being modified and visual benchmarks (verify actual theme, e.g. dark-only vs. light). Only skip if the app genuinely cannot run locally, and say why.
   - Lock onto the product's real visual identity (theme, palette, typography, spacing, radii, navigation chrome, component anatomy). Never invent fake in-app navigation (like nonexistent tab bars or generic headers) or off-brand themes.
   - Call out concrete friction points in the current experience and note what fits today's data model/backend vs. what requires new contracts.
3. **Deliver the visual kit using real assets and frame-accurate rendering.**
   - **Image-gen sketches (early visual exploration):** When generating raster mockups, pass the captured app screenshots as visual style references. If the current agent lacks a native image-generation tool and multi-provider delegation is available, delegate raster sketches (with the reference screenshots) to a provider that supports native image generation (e.g. Codex or Gemini). Inspect every output side-by-side against the real screenshots and user constraints, regenerate any that drift off-brand or miss details, and combine multi-screen sketches into a single scannable `storyboard.png`. On later UX iterations, crisp stills from the HTML prototype can replace re-running image generation.
   - **Real-asset, seekable HTML scene:** Build a self-contained HTML/CSS/JS prototype that pulls **real repo assets**—inline the app's actual SVG icon sprite/icons, load its local webfont files (`.woff2`), and sample exact colors from the captured screenshots. Use realistic device shells and viewport dimensions (e.g. realistic iOS/Android status bars and phone frames at 360–390px wide for mobile, or standard laptop widths for desktop)—never widen a mock device to make cramped layouts fit. Expose a deterministic `window.render(t)` function with named timeline markers (`window.T`) and `window.DURATION` (adding interactive free-play controls when useful).
   - **Stills first, then parallel 60 fps walkthrough video:** Before rendering video, capture stills at every timeline marker and visually inspect them for cramped layouts, awkward wrapping, overlap, clipped controls, or off-brand styling—fix any issues first. Assemble key frames with short captions into a `storyboard.png`, then render the full walkthrough frame-by-frame at 60 fps across parallel headless browsers (e.g. Playwright) and encode with `ffmpeg` (`libx264`, `yuv420p`, `+faststart`). Pair the app frame with a clean chapter/narration panel, visible tap/cursor/drag indicators, and generous holds so every beat is easy to read.
   - If image generation or video rendering tools are unavailable, note it briefly and deliver the remaining artifacts.
4. **Explore contrasts, stress-test scale, and be candid about assumptions.**
   - When the solution space is open or the user asks for options, propose 2–3 genuinely distinct directions with a compact comparison table (core hook, strength, scaling/trade-offs, mix-and-match potential).
   - Actively probe real-world edge cases: narrow/small screens, high data volume, large groups/lists, partial/empty/error states, regional differences, and collaborative flows. When iterating, state what broke in the previous version and how the update fixes it.
   - Explicitly list **things you invented / haven't been confirmed**, any gaps you noticed in your own prototype, and what backend/model changes are needed. Track confirmed vs. undecided calls across rounds, and write a concise **Decisions & Product Direction** doc once the concept settles.
5. **Present inline and end with a decision prompt.** Deliver the review directly in your reply rather than hiding it behind an external markdown file. Embed the walkthrough video(s), storyboard(s), and key screenshots inline (`![caption](/absolute/path)`)—never as plain file links—link the HTML source/prototype, and close with 2–3 sharp decisions for the user.
