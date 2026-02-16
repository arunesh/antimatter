**Goal**
Build a Chrome extension (MV3) that applies a high-quality dark theme to any webpage, including pages that are already dark, without ruining images, videos, or brand colors.

**Plan**

1. **Define behavior and quality bar**
   - Darken bright pages into readable dark UI.
   - Detect already-dark pages and apply minimal/no transformation.
   - Preserve media (`img`, `video`, `canvas`, `svg`) and avoid double-inversion artifacts.
   - Keep contrast accessible (target WCAG AA for text).

2. **Set up extension scaffold (MV3)**
   - `manifest.json` with:
     - `content_scripts` (all URLs)
     - `background` service worker (settings sync + site rules)
     - `storage` + optional `declarativeNetRequest` permissions
   - Popup UI for:
     - On/off toggle
     - Per-site toggle
     - Mode selector: `Auto`, `Force Dark`, `Force Light`

3. **Implement theme engine (content script)**
   - Read computed page colors (`body`, major containers, text) and estimate page luminance.
   - If page is bright:
     - Inject CSS variables + override stylesheet (backgrounds, text, borders, form controls).
   - If page is dark:
     - Use light-touch adjustments only (contrast fixes, highlight colors).
   - Exclude media elements from inversion and force neutral rendering rules for embedded content.

4. **Add dynamic adaptation**
   - Use `MutationObserver` for SPAs and lazy-loaded sections.
   - Recompute only affected nodes (performance-safe batching with `requestAnimationFrame`).
   - Handle iframes where possible (same-origin); graceful fallback for cross-origin.

5. **Create per-site compatibility system**
   - Rule presets:
     - `default`
     - `aggressive` (for hard bright sites)
     - `minimal` (for already dark or custom themed sites)
   - Persist per-domain mode/rules in `chrome.storage.sync`.

6. **Performance + UX hardening**
   - Prevent flash-of-unstyled-content (inject early at `document_start`).
   - Keep style recalculation lightweight; avoid full-tree rewrites.
   - Add keyboard shortcut for quick toggle.

7. **Testing strategy**
   - Test matrix:
     - News/blog pages (bright)
     - Dashboards/dev tools (already dark)
     - Media-heavy pages
     - React/Vue SPA navigation
   - Validate:
     - Readability/contrast
     - No broken icons/images
     - No major layout shifts
     - CPU/memory impact acceptable on long pages

8. **Release prep**
   - Add options page + privacy note (no data collection).
   - Package and test on latest Chrome stable.
   - Publish to Chrome Web Store with screenshots and known limitations.

**Suggested MVP order**
1. Scaffold + popup toggles  
2. Bright-page darkening CSS engine  
3. Dark-page detection + skip logic  
4. Media protection + SPA mutation handling  
5. Per-site rules + polish/testing
