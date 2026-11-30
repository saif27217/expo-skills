# Verified src/ layout (Expo SDK 58, expo-router v5)

```
src/
  app/
    _layout.tsx   InitialTheme + ThemeProvider (useAutoMode via useColorScheme)
                  + StatusBar; one per root screen
    index.tsx     route "/" — home screen
    stats.tsx     route "/stats"; reached via Link href="/stats" (v58: href, NOT to)
  hooks/
    use-stopwatch.ts   RN-style hook: useCallback/useEffects/useSuspense shape;
                       custom hooks are src/hooks/use-*.ts (single exported useX)
  utils/
    format.ts          pure functions (formatReading(value, unit, decimals),
                       Infinity -> "— unit")
    format.test.ts     node:test + node:assert, run via npm test; EXCLUDED from build
assets/icons           generated icon.png (PWA/Android icon; not app icon)
```

Notes:
- Screens render as `export const Screen = () => ...` / `export index.tsx` pattern;
  expo-router file → URL mapping is src/app (configured via app config
  `expo.router.root` default "src/app").
- Screenshots from Expo Go / browser web-build are the cheapest UI verification;
  `curl -s <tunnel-or-lan>` returning the expo-reset HTML proves Metro serves
  the web bundle — necessary but not sufficient for runtime correctness.
- Disk: this VPS runs ~92% full; node_modules ~200 MB per project — check
  `df -h /` before scaffolding a second project.

## Measuring rendered UI geometry headlessly (alignment proof)
Needed whenever a rule is "glyph centred inside a fixed circle", "two controls same size/row", or anything the user judges by eye. Box geometry alone is NOT proof — measure the drawn ink.
1. Open the RN-web build in the browser tool, drive it (`fill_input`, `click_at_xy`) to the state under test, then read control rects with `aria-label` selectors:
   `[...document.querySelectorAll('*')].filter(e => (e.getAttribute('aria-label')||'').startsWith('Close details'))` → `getBoundingClientRect()` plus `getComputedStyle` (`borderRadius`, `top`) — assert paired corner controls share size/`top`/radius before measuring ink.
2. Scale: `JSON.stringify({iw: window.innerWidth, ih: window.innerHeight, dpr: window.devicePixelRatio})` vs the PNG size from `capture_screenshot()`; `scale = shotWidth / iw` (usually 1).
3. Ink bbox per control, colour-masking the glyph's own style colour (the dim circle border is the same hue at low alpha, so a bright threshold excludes it):
```python
a = np.asarray(Image.open(shot).convert("RGB")).astype(int)
r, g, b = a[...,0], a[...,1], a[...,2]
ink = (r>200)&(g>90)&(g<175)&(b>110)&(b<195)      # ✕ #FF7B8C
sub = ink[y:y+h, x:x+w]                            # button rect crop, scaled
ys, xs = np.nonzero(sub)
# centred => |xs.mean()-w/2| <= 1 and near-symmetric insets: xs.min(), w-1-xs.max(), ys.min(), h-1-ys.max()
```
4. For cross-checks without a screenshot, draw the same glyph/size/weight on an offscreen canvas and use `measureText` `actualBoundingBoxAscent/Descent/Left/Right` for ink metrics; canvas *font* ascent/descent (`asF`, `deF`) predicts the DOM baseline only approximately — trust the screenshot crop for the final number.
5. Report insets and centre deltas in px; never claim "centred" from a screenshot glance, and never claim it from the Text box rect alone.
