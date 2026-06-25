# Changelog

All notable changes to Ikiru are documented here.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.1] — Globalization, Personalization, Polish

### Added
- **8-language UI.** New `src/core/i18n.ts` module with translations for
  English, Español, Français, Deutsch, Italiano, Português, 日本語, and 中文.
  Every popup, onboarding, and settings string routes through the language
  selector in **Settings → Appearance**. The default follows the browser's
  `navigator.language` and the page's `<html lang>` attribute updates live.
- **50+ country life-expectancy tables.** `src/data/lifeTables.ts` expanded
  from 9 countries to a global set across the Americas, Europe, Asia-Pacific,
  the Middle East, and Africa, plus a `WORLD` global average that's used
  whenever a country isn't listed individually. Country dropdown in Settings
  is now populated dynamically and sorted by display name.
- **Light / Dark / Follow-browser theme.** New theme selector in
  **Settings → Appearance**. CSS overrides scoped to `:root[data-theme]`
  let the user pin a theme regardless of OS, while `system` (the default)
  still follows `prefers-color-scheme`.
- **Precise birth date.** Life-bar now accepts birth year + month + day
  for an exact age calculation (`new Date(...)` math, 365.25 days/year).
  Both Settings and the onboarding wizard expose three inputs; the math
  still works if only the year is provided.
- **Hide-pay in popup.** Eye toggle in the top-right of the stats card
  blurs hourly + take-home values. Click toggles the persistent state;
  hold Shift to peek. SVG icon (open eye / eye-with-slash) replaces the
  previous dot characters.
- **One-click uninstall.** New **Remove Ikiru** button in
  **Settings → Data** calls `chrome.management.uninstallSelf({ showConfirmDialog: true })`
  for a native uninstall flow — no `management` permission required.
- **Store listing assets.** Pixel-perfect mockups for the Chrome Web Store
  live under `store-assets/`: 5 screenshots (1280×800), small promo tile
  (440×280), marquee promo tile (1400×560), and the matching 128×128 icon.

### Changed
- **New extension logo.** Indigo gradient rounded square (`#3B3F8C → #2C2F6E`)
  with the white 生 ("ikiru" — "to live") glyph. Generated at 16 / 32 / 48 / 128
  for the active toolbar and matching desaturated `-off` variants for the
  paused state.
- **Defaults flipped to match real-world usage:**
  - `weeksPerYear` 50 → **52** (most people want a calendar year)
  - `takeHomeMode` `auto` → **manual** (more accurate; auto is the opt-in)
- **Slate-neutral settings palette** with indigo accent bars on each
  section heading, custom checkboxes, custom select chevron, and pill-shaped
  save-status badge — much easier to read in both light and dark modes.
- **Popup CTA only appears for first-run.** Once a user has finished
  onboarding, the "Add your pay info" card no longer shows in the popup;
  pay edits route through Settings.
- **Eye / pay-hide button sits ABOVE the stat rows**, not over them — fixes
  the eye icon overlapping the hourly value on the first row.
- **Setup-CTA card now respects the HTML `hidden` attribute.** A class-level
  `display:flex` rule was beating the user-agent `[hidden]{display:none}`
  rule, so the card stayed visible even when JS hid it. Added a global
  `[hidden]{display:none !important}` override.

### Fixed
- **Life-expectancy fallback is now the WORLD global average** for unknown
  country codes, rather than silently using US figures.
- **`remaining()` typing.** `birthMonth` / `birthDay` are accepted as
  `Partial<Pick<Settings, ...>>` so existing callers and tests that pass
  year-only objects continue to typecheck.

## [0.4.0] — Indigo Refresh + Robust Amazon

### Changed
- **New brand palette.** The "red on red" vermilion look is replaced with a
  calm, premium scheme:
  - Primary: **ai-iro indigo** `#3B3F8C` (deep Japanese blue)
  - Hover/active: `#2C2F6E`
  - Accent: **asagi teal** `#3DA39E` (used as badge hairline ring)
  - Paper/cream and ink/sumi are unchanged for body text
  - Dark mode automatically lightens to `#7B82D6` / `#5EC3BE`
- **Compact in-page badge.** The pill is now `font-size: 0.92em`,
  `padding: 0 .35em`, `font-weight: 600`, with a 1-px teal hairline ring.
  It sits in line with surrounding text without dominating it — should
  no longer look "super big" on Amazon product cards.
- All UI (popup, onboarding, options) inherits the new colors via the
  existing `--ik-vermilion` / `--ik-indigo` / `--ik-accent` variables;
  no per-component rewrites needed.

### Fixed
- **Amazon prices without an `.a-offscreen` child are now converted.**
  Some `.a-price` variants on Amazon (notably split-DOM whole/fraction
  spans inside deal cards) have no a11y offscreen text. The adapter
  now falls back to the visible `aria-hidden="true"` block's
  `textContent`, then to the entire container's `textContent`, so it
  finds `$409.99` even when it's assembled from `<span class="a-price-symbol">$</span><span class="a-price-whole">409<span class="a-price-decimal">.</span></span><span class="a-price-fraction">99</span>`.

### Notes
- This is the v0.4 visual refresh. **You must reload the extension** at
  `chrome://extensions` after building (or run `npx vite dev` for
  hot-reload). Open DevTools console on any page and look for
  `Ikiru v0.4.0 ready` in indigo to confirm the new build is loaded.

---

## [0.3.1] — Amazon Coverage + Reload Verification

### Fixed
- **Amazon `.a-price` containers added by MutationObserver are now matched.**
  The MutationObserver hands us nodes whose root element IS a `.a-price`,
  but `querySelectorAll('.a-price')` only finds descendants — so newly
  rendered prices (lazy-loaded results, search pages, infinite scroll)
  were silently skipped. `runSiteAdapters` now checks the root itself.
- **Amazon variant without aria-hidden wrapper** is now handled. Some
  struck-through "List Price" pills and search-result chips have the
  offscreen text but no separate visible block; we now strip non-offscreen
  children and append the badge directly.

### Added
- **Bootstrap console log:** `Ikiru v<version> ready` (vermilion) appears
  in the DevTools console on every page load. If you don't see the new
  version after editing code, the extension didn't reload — visit
  `chrome://extensions` and click the refresh icon on the Ikiru card.

---

## [0.3.0] — Real-world Retail Fixes

### Added
- **Amazon (and similar split-DOM sites) adapter.** Amazon hides the full
  price in a `.a-offscreen` span and renders the visible price as three
  separate elements (`$` / whole / fraction). Our text-walker could never
  reassemble that. New `siteAdapters.ts` reads the offscreen text, replaces
  the visible block with a single badge, and tags the container so we don't
  re-process it. Undo restores the original price text.
- **Unused fields are visually disabled, not hidden.** Manual take-home
  amount + frequency stay visible at all times — greyed out in Auto mode,
  active in Manual mode. Clearer mental model.
- **Auto-fill from estimate.** When you flip to "Enter take-home" the
  amount field is pre-filled with our auto-estimate (divided by your
  chosen frequency). Edit freely — we never overwrite a value you typed.
- **Specific popup CTA copy.** Instead of a generic "Finish setup", the
  popup now tells you what's missing: gross annual pay, hourly wage, or
  take-home amount.

### Changed
- **High-contrast in-page badge.** Switched from a flat vermilion pill
  ("red on red", per user feedback) to an **ink-black pill with cream
  text and a vermilion outline ring**. Reads on white retail pages,
  dark sites, and image-heavy backgrounds without depending on host
  color tokens.
- **Parser no longer rejects valid prices in discount context.** The
  old "looks rejected by context" heuristic threw out `-18%$409.99`,
  `List Price: $409.99`, and `Save 20% on $50 items` because of the
  surrounding `%`. The currency-symbol requirement is enough of a
  guard — bare numbers, stars, ZIPs, phones, and dates still fail
  because they lack any currency token. Net result: way more real
  Amazon / retail prices convert.

### Fixed
- Sale prices on Amazon-style product pages now convert (both the
  struck-through original and the discounted price, via the multi-match
  parser from 0.2.0 + the Amazon adapter).
- Manual take-home stays accessible in the UI even when auto mode is on,
  so users always know the field exists.

### Tests
- Added discount-context parser tests (`-18%$409.99`, `Save 20% on $50`,
  `List Price: $409.99`). All previous rejection tests still pass —
  they rely on the regex's currency requirement, not on the removed
  context heuristic.

---

## [0.2.0] — Visibility & Take-home Flexibility

### Added
- **Pay frequency for manual take-home.** Onboarding and Options now let you enter
  net pay per year, per month, twice a month, every 2 weeks, or weekly. The wage
  engine annualises whichever you choose, so your "real $/hr" stays accurate no
  matter how your employer cuts the check.
- **Multi-price detection in a single text node.** Discount listings like
  `Was $50 now $30` are now both converted — you see the time cost of the
  struck-through original AND the sale price, the way Amazon and other retailers
  present them.
- **High-contrast in-page badge.** The price→time pill is now a solid vermilion
  with white text, readable on light and dark sites without depending on the
  host page's text color.
- **High-contrast UI tokens** across popup, onboarding, and options. Muted text
  (`--ik-mist`) was lifted to WCAG AA on the cream paper background; toggle
  inactive states and stat labels now read clearly.
- `parseAllPrices()` helper in the content parser.
- `frequencyToAnnual()` and `PERIODS_PER_YEAR` exports in the wage core.

### Changed
- **Settings schema → v2** with an automatic migration from v1: the old
  `manualNetAnnual` field is split into `manualNetAmount` + `manualNetFrequency`
  (frequency defaults to `annual`, so existing v1 data is preserved exactly).
- DOM transformer now splits a text node into N badges in one pass instead of
  one-and-done.

### Fixed
- Regex prefix-capture bug that misread `$1299` and `¥1200` (caused by the
  grouped-number alternative greedily eating 3-digit prefixes of long integers).
- Double-broadcast of settings changes — the store fired listeners both directly
  and through `chrome.storage.onChanged`, causing content-script flicker. The
  `onChanged` channel is now the single source of truth.
- Removed dead-code "Try it" onboarding step that opened a random Wikipedia page;
  step 4 is now a single, clean Done.

### Tests
- 76 tests pass (was 49). New coverage: `frequencyToAnnual` across all 5
  frequencies, v1→v2 migration round-trips, multi-match parser, and `realNetHourly`
  end-to-end frequency integration.

---

## [0.1.0] — Initial build per `IKIRU_BUILD_SPEC.md`

### Added
- MV3 extension scaffold: service worker, popup, options, onboarding wizard,
  TreeWalker-based content script with `MutationObserver` + `requestIdleCallback`.
- Pure `core/` (no DOM, no `chrome.*`): `convert`, `wage`, `tax`, `format`,
  `lifeExpectancy`, `settings`.
- Versioned reference data in `data/` (currencies, US state flat-tax table).
- Integer-cents money math throughout (`minorDigitsFor(iso)` per currency).
- Typed messaging contract and a single `storage/store.ts` wrapper.
- 4-step onboarding wizard (pay → take-home → you → pin).
- Design tokens with `prefers-color-scheme` dark variants.
- Idempotent in-page badge with `data-ikiru` markers + undo path.
- 49 unit tests covering convert, tax, life-expectancy, price-parser.
