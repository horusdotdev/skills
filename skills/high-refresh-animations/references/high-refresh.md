# High-refresh input and rendering on iOS Safari

[Rida F'kih’s experiment](https://rida.dev/blog/bypassing-ios-safari-60-fps-limit) paired native scroll input with a transferred canvas. The author observed more frequent visible updates than with pointer events and DOM writes on the tested iPhone. Treat that result as device- and version-specific. ProMotion adapts its refresh rate, and feature detection alone cannot tell you how often pixels reach the screen.

## Find the limiting stage

Compare one change at a time with the same scene and motion. Start with a moving square before introducing an expensive shader.

| Observation during continuous movement | Next experiment |
| --- | --- |
| The native content moves smoothly but its JS follower lags | Put the follower in the scroller or drive it with a CSS timeline. |
| Many callbacks repeat the same coordinates | Measure changes between consecutive samples. Try the scroll controller below if the renderer can use fresher input. |
| Samples arrive frequently but the display repeats frames | Compare the same drawing routine on a regular canvas and a transferred canvas. |
| The square is smooth but the full effect stutters | Reduce texture uploads, sampled area, shader work, or backing resolution. |

## Use a scroller as an input device

When the visual cannot itself scroll, place a real overflow surface over just the gesture region. Give it a larger spacer along the required axes. Preserve the underlying control's accessible name, activation, focus, and keyboard behavior. Avoid an invisible layer across unrelated controls.

- **Direct tracking.** Read displacement only during contact. If you need no inertia, snapping, or bounce, first test a passive `touchmove` listener on the controller. Measure its cadence locally. A passive listener cannot cancel scrolling.
- **Momentum.** Continue reading offsets after release until scrolling settles. For a trackball, start near the middle of a large range and accumulate relative deltas. Recenter while idle and reset the baseline together so the reset produces no visual jump.
- **Bounds and detents.** Choose the scroll range and end padding to model travel and elastic edges. Place snap targets at the desired stops. Keep raw overshoot for stretch and clamp only the value used to select a valid target.

For a horizontal tab indicator in a left-to-right layout, record the starting scroll offset `s0` and visible indicator position `x0`. Use `x = x0 - (scrollLeft - s0) / scale` for finger-following motion. Dragging left increases the scroll offset. Track controller ID, time, and offset. Derive lift from contact, stretch from overshoot, and selection from the nearest tab center at rest. Choose either native snap or a custom settle for that axis.

Start with `scale = 1`. [Scroll offsets can be fractional](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollTop). If measured offsets advance in coarse whole pixels, try multiplying the controller dimensions and travel by `devicePixelRatio`, then visually scaling the controller by its reciprocal from the top left. Divide the resulting deltas once as above. Check hit testing and resize behavior. Leave viewport zoom and text sizing alone.

## Sample only while motion is active

Use ordinary events or rAF first. If momentum produces sparse `scroll` events, compare synchronous `scrollLeft` and `scrollTop` reads against them. Cache geometry and read before writing styles to avoid forcing layout.

The article describes these **experimental WebKit workarounds**. Isolate each behind a removable switch and keep only measured improvements.

1. For a renderer that can consume extra samples, use rAF timestamps as a phase reference. Pick a trial interval `T = 1000 / targetHz` in milliseconds. Use a timer to wake near the next deadline, then dispatch one read via `MessageChannel`. Advance to the next future slot on the original timeline, skipping missed slots. Allow for rounded clocks. A self-posting channel without a delay can saturate a core while returning identical positions.
2. Compare with and without a pending rAF during sampling. The author observed that queuing a rendering update encouraged WebKit to deliver fresher scroll offsets. Making rAF the only place that reads input would cap sampling at its callback rate.
3. If reproducing the last ProMotion uplift, the author combined a composited CSS animation with a tiny hidden smooth-scrolling element. For **page** scroll throttling during browser toolbar resizing, the author tried a scroll-driven animation between two transparent colors on a paint property. Both can add work. Keep these out of the default path and test power cost independently.

Start on contact or motion, continue through momentum or settling, and stop on completion, cancellation, hidden document, or teardown. Use an idle timeout as a backstop. Cancel timers and rAF, ignore queued messages from old runs, and close unused ports. Fall back to the baseline if extra reads fail to improve visible motion.

## Present computed pixels

For a time-driven canvas animation, test the rendering path independently of input. Advance from elapsed time so speed stays consistent across refresh rates. For a gesture-driven canvas, draw from the latest sample and continue only while physics or the scene changes.

1. Check for [`transferControlToOffscreen()`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/transferControlToOffscreen) on the visible canvas. Call it once **before** getting a context. The DOM canvas becomes a placeholder. The [HTML standard](https://html.spec.whatwg.org/multipage/canvas.html#the-offscreencanvas-interface) encourages browsers to shorten the presentation path but sets no target FPS.
2. Draw on the returned surface directly, or send it to a worker with `worker.postMessage({ canvas: surface }, [surface])` before creating the context there. Keep DOM reads on the main thread. Coalesce pending position updates while the worker is busy, preserving press, release, and cancel events. Avoid copying each frame back through a main-thread rAF.
3. Keep the ordinary renderer available. If worker or context initialization fails after transfer, mount a fresh canvas for the fallback. Resize the backing store on size or pixel-density changes and release workers and graphics resources on disposal.
4. For a glass effect, cache the background in a texture, update changed regions when their sources change, and sample only the area beneath the lens plus the distortion margin. Reuse resources and reduce effect resolution before sacrificing input tracking.

## Check what reached the display

Record timestamps for changed positions and submitted draws separately. For presentation, use a high-speed camera faster than the target display, such as 240 fps for 120 Hz. Film a moving test marker and compare successive visible positions over the same interval. A callback counter cannot detect repeated display frames.

Repeat with normal settings and Low Power Mode, then check a 60 Hz device or fallback browser. Confirm the page returns to idle. If hardware is unavailable, state which code paths were exercised and leave the display rate unverified.
