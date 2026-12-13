---
name: high-refresh-animations
description: Build and measure high-refresh web animations and gesture-driven interactions. Use for finger tracking, scroll-driven effects, momentum and snapping, or keeping motion smooth under main-thread load. Covers native scrolling, CSS timelines, OffscreenCanvas, and diagnosing input and display limits on iOS Safari and ProMotion displays.
---

# High-refresh animations

Identify what drives the motion and what actually draws it. A native scroller can move between JavaScript callbacks. Conversely, sampling a drag twice per display frame can waste work if the browser only presents one update.

## Choose who moves the pixels

| What drives the motion? | Start here |
| --- | --- |
| Time, with known endpoints | Use CSS transitions, keyframes, or the Web Animations API. Prefer `transform` and `opacity` where they express the effect. Check the trace for layout or repaint during playback. |
| A swipe along a track | Put the moving content **inside** a native overflow container. Use its bounds for travel, scroll snap for resting positions, and browser momentum for release. |
| Another element's scroll position | Link effects to a CSS scroll or view timeline. Keep the primary interaction usable without the effect. |
| Free dragging or custom physics | Track the pointer directly and compute the release separately. Keep the existing motion library if it can do this without rendering the component tree on every move. |
| Computed pixels, such as a refractive lens | Isolate the effect on a small canvas. Consider a transferred `OffscreenCanvas` when main-thread work or presentation limits matter. Keep controls in the DOM. |

For **iOS Safari, a 60 FPS ceiling, custom scroll controllers, or shader rendering**, read [High-refresh input and rendering](references/high-refresh.md). It covers the experiments in [Rida F'kih’s article](https://rida.dev/blog/bypassing-ios-safari-60-fps-limit), how to reproduce them selectively, and when to turn them off.

## Keep timed motion independent of frame rate

For a panel expanding into place, measure the start and end bounds once, apply the final layout, then animate the visual offset back to identity. Avoid scaling text if a translation and clip will do. If the target changes mid-flight, retarget from the current visual state.

For a custom loop, compute progress from elapsed time, e.g. `Math.min(1, (now - start) / durationMs)` for a positive duration. Use one timestamp for all linked effects. Stop at rest, render the end state immediately for zero duration, and avoid replaying a backlog of frames after a hidden tab resumes.

## Let scrolling do the dragging

For a gallery, give each slide a snap point. Let a decorative progress line follow the same offset through a slow drag, a reversal, and a fling. Avoid mirroring the scroll position into a second transform from a `scroll` handler.

In this example, `.gallery` contains a `.slides` row and an empty, full-width `.progress` sibling with `aria-hidden="true"`. The timeline scope makes the row's progress visible to its sibling.

```css
.slides {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
}
.slides > * { flex: 0 0 100%; min-width: 0; scroll-snap-align: start; }

@supports (timeline-scope: --travel) and (animation-timeline: --travel) {
  @media (prefers-reduced-motion: no-preference) {
    .gallery { timeline-scope: --travel; }
    .slides { scroll-timeline: --travel inline; }
    .progress {
      height: 2px;
      background: currentColor;
      transform-origin: left;
      animation: travel auto linear both;
      animation-timeline: --travel;
    }
    @keyframes travel {
      from { transform: scaleX(0); }
      to   { transform: scaleX(1); }
    }
  }
}
```

Declare [`animation-timeline`](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/animation-timeline) after the `animation` shorthand, which resets it. For right-to-left travel, move the transform origin to the right. Use mandatory snapping only when every part of the content stays reachable.

## When the gesture needs custom logic

1. **Press.** Stop any previous settle at its current visual position. Save that position and the input origin, then capture the active pointer on the drag handle. Cache bounds outside the move handler. On a custom horizontal drag surface, `touch-action: pan-y pinch-zoom` leaves vertical scrolling and zoom to the browser. A native horizontal scroller needs horizontal panning enabled.
2. **Track.** Filter by pointer ID and distinguish a tap from a drag with a small movement threshold. Map displacement from the origin directly to position, without trailing easing. Keep a short window of timestamped samples for velocity. Derive related visuals from the same progress, clamping opacity while retaining excess travel for stretch.
3. **Draw.** For JS-driven DOM motion, keep the latest position in a mutable value and schedule at most one pending `requestAnimationFrame` (rAF) write. Update the moving element directly. Avoid layout reads after writes, inherited style changes across large subtrees, and per-sample framework renders.
4. **Release.** Include the final sample, discard stale velocity after a pause, and choose a destination using distance and direction of travel. Seed custom physics with release velocity and use elapsed time. If native scrolling owns momentum, let it finish snapping. Avoid applying a second spring.
5. **Interrupt.** Cancel stale writes on re-grab. Handle `pointercancel` and unexpected lost capture without firing a tap or dismissal. Commit semantic changes once, keep keyboard and tap actions available, and reduce decorative travel and bounce under `prefers-reduced-motion`.

## Verify the result

Compare the same motion before and after the change. Check slow tracking, quick reversal, release, re-grab, nested scrolling, and idle work. In a trace, separate input gaps from long tasks, layout, paint, and expensive GPU work. Drop unnecessary work before increasing the sampling rate.

For a refresh-rate claim, count distinct inputs, draw submissions, and visibly different frames separately. Report the device, browser, power mode, and what you could actually measure. Desktop emulation alone cannot establish iPhone presentation speed.
