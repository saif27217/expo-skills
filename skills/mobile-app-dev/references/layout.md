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

## RN component & styling rules (verified on device/web — consult before rendering any new screen element)
- `TextInput` accepts ONLY `Text` children at runtime (nested `Text` fine); a `View`/`ScrollView` child crashes the screen at render while `tsc` stays clean. Put results as capped rows of nested `Text` joined by `'\n'` inside the TextInput, siblings below it. A `ScrollView` as a SIBLING of TextInput is safe.
- Search-results bug 'only N matches have text, no rows': two layers — (a) the search util's default `limit` silently truncates (count line reads exactly the cap); raise the cap and let the VIEW cap rows with 'showing first N · scroll for more'. (b) result rows as TextInput siblings with `flex: 1` collapse to 0px past the viewport → wrap rows in a `ScrollView` sibling with natural-height rows. Headless check: after typing a common query, count divs with `offsetHeight>15` containing badge text.
- RN list children in arrays (chips, rows, groups): `key` must be a STABLE datum identifier (`key={g.letter}`, `key={t.code || t.name}`), never the array index — index keys make RN reuse wrong component instances across renders, showing scrambled labels (row numbers appearing as chip text).
- Letter/section grouping keyed on the first character of dataset names: names leading with digits/symbols ("24 HOURS…", "(1-3)-BETA…") become meaningless single-char chips. Fold all non-A–Z leading chars into one '#' group, and before shipping, dump the first-char histogram of the dataset in node to confirm the chip set is clean.
- Badge/pill/stat rows in cards: `flexDirection:'row'` without `flexWrap:'wrap'` silently clips children past the card width (dept and hour cells invisible). Always add `flexWrap:'wrap'` to pill rows and stat-cell rows; label each pill with its own field (`Dept · X`, `Vendor · Y`) instead of fallback chains that show one field or the other.
- Long note/interpretation fields render as walls of tiny truncated paragraphs — split into sentence bullets (`value.split(/\.\s+(?=[A-Z0-9(])/)`), render as a bold section-label line + one `•` Text per sentence with lineHeight ≈ 1.4×fontSize. No mid-word truncation caps.
- Detail-card interaction: NEVER wrap a bottom-sheet ScrollView in a Pressable — taps and scroll gestures inside the sheet bubble to the parent, closing the card mid-read. Make the sheet a plain View, put an explicit ✕ Pressable (corner, ≥36px — 44px when paired with another corner control, and keep the pair identical in size/`top`/`borderRadius`) as the only close control, let tapping another row swap the open card, and give the inner ScrollView `flex: 1` so it scrolls within the tall sheet. `hitDimensions` is not in RN's Pressable typings — drop it for a bigger static button instead.
- Circular icon buttons (✕ close, ★ pin) need centring at BOTH levels: `alignItems: 'center', justifyContent: 'center'` on the Pressable AND `textAlign: 'center', textAlignVertical: 'center', includeFontPadding: false` on the glyph `Text`. Flex alone centres the font *line box* — height = ascent+descent plus Android font padding — so drawn ink sits high-left inside the circle even when the boxes agree. Never add a positional nudge (`top: 2`) to "fix" a glyph by eye: measure the ink first, nudge only when the measured offset exceeds ~1.5 px — a nudge stacked on already-sub-pixel centring overshoots to 2–3 px and reads worse than the un-nudged state, so revert it and ship the clean version.
- Directory-app detail cards: wire `Linking.openURL('tel:' + digits)` for Call and `Linking.openURL('https://maps.google.com/?q=' + encodeURIComponent(name + ', ' + area + ', City'))` for Directions. Filter contact strings to >=7 digits before `tel:` — datasets mix real numbers with placeholders (`0000-00000000`) and malformed lengths that dial garbage. The maps deep-link makes stored street addresses optional, so prefer it over scraping address data; RN-web renders these as buttons via the press handler (no raw `href` in the DOM — verify by innerText, not a `tel:` grep).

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
