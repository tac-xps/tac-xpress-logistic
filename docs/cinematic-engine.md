# Cinematic Scroll Engine (V2)

The TAC-XPRESS public hero uses a custom, scroll-driven animation engine rather than an autoplay background loop or a generic scroll-hijacking library.

## 1. Engineering Pipeline

```text
Scroll input -> Demand-driven rAF damping -> Monotone cubic interpolation
-> Quantized frame index (0..359) -> Throttled latest-wins seek scheduler
-> HTMLVideoElement decoder -> requestVideoFrameCallback -> Scene overlays
```

- **Demand-driven scroll damping:** `useScrollProgress` applies refresh-rate-independent exponential damping (`halfLifeMs: 85`) and halts its `requestAnimationFrame` loop once `|rawProgress - smoothed| < 0.00025`, waking only on `scroll` or `resize`.
- **Sticky stage alignment:** Scroll range is aligned against the sticky viewport stage below the `60px` landing navigation bar (`STICKY_TOP_PX = 60`, `100svh - 60px`) so `rawProgress === 1.0` aligns cleanly with the unstick instant across laptop, desktop, and 4K displays.
- **Monotone cubic interpolation:** Scroll progress maps monotonically forward and identically in reverse across reading plateaus and faster travel zones without overshoot.
- **Canonical 24 FPS timeline:** Every rendition follows an identical `15.0s`, `24 FPS`, `360`-frame (`0..359`), `45`-keyframe (max `8`-frame GOP) timeline. `quantizeToFrameCenter()` enforces a hard ceiling at `359 / 24 = 14.9583s` so the decoder never seeks to EOF (`15.0s`).
- **Throttled seek scheduling & frame observation:** `useVideoScrubber` distinguishes `requested`, `seeking`, and `presented` frame indices, enforces a `32ms` minimum seek interval (`MIN_SEEK_INTERVAL_MS`), restricts mobile decoder wakes to coarse-pointer/touch devices, pauses work on hidden tabs (`visibilitychange`), and observes presentation via `requestVideoFrameCallback` where supported.

## 2. Responsive Media Delivery (Verified V2 Manifest)

Centralized in `HERO_MEDIA_MANIFEST_V2` and `selectHeroMediaRendition()`:

| Delivery Tier | Format & Resolution | File Size | Selection Policy |
| :--- | :--- | :--- | :--- |
| Mobile / constrained network | H.264 MP4 (`1280x720`) | `3.46 MB` | Viewports `< 1024px`, `slow-2g`/`2g`/`3g` networks |
| Standard desktop & default large display | H.264 MP4 (`1920x1080`) | `6.54 MB` | Primary desktop rendition; avoids Lanczos-upscaled VP9 seek jitter |
| High-DPI desktop (opt-in) | VP9 WebM (`2560x1440`) | `18.15 MB` | Gated behind `MediaCapabilities.decodingInfo()` smooth & power-efficient check and explicit opt-in (`allowUpscaledWebm`) |
| 4K / ultrawide workstation (opt-in) | VP9 WebM (`3840x2160`) | `29.10 MB` | Gated behind `MediaCapabilities` proof and explicit opt-in; falls back to `1080p` MP4 on error |
| Reduced motion / Save-Data / error | WebP Poster (`1280w`/`1920w`/`3840w`) | `166-523 KB` | Static single-viewport `HeroFallback` with immediate tracking & booking CTAs |

- **Initial load discipline:** Desktop video uses `preload="metadata"` so the `6.54 MB` MP4 does not starve first-paint assets; the hero poster renders through Next.js Image Optimization with `fetchPriority="high"` (and no duplicate `<video poster>` fetch).
- **Two-stage recovery:** If a WebM rendition fails, the hero downgrades once to `1080p` MP4 before falling back to `HeroFallback`.
- **Known creative gate:** The `1440p` and `2160p` WebM tiers are upscaled from the `1080p` master, and physical iOS Safari / Android Chrome decode latency benchmarking remains a hardware QA follow-up.
