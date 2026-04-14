# NYC Chop Watch — Mobile-First Redesign Spec
## For Claude Code execution

---

## Objective
Transform `index.html` from a desktop two-column layout into a mobile-first single-file PWA optimized for one-handed phone use. The primary user action is: **hear helicopter → open app → scan → tap aircraft → file complaint in 3 taps**. All existing logic, data, and backend wiring must be preserved exactly.

---

## Constraints
- **Single HTML file** — no separate JS/CSS files, no build step, no dependencies beyond existing Google Fonts CDN
- **Zero logic changes** — all JS functions (`scanAircraft`, `buildComplaintUI`, `logIncident`, `exportCSV`, `getComplaintRoutes`, `generateNarrative`, `lookupRegistryBatch`, etc.) are preserved verbatim
- **Backend unchanged** — `window.ADSB_PROXY`, Cloudflare Worker URL pattern, D1 logging, FAA registry cache all untouched
- **Demo mode preserved** — fallback to `getDemoData()` when proxy unavailable must still work
- **localStorage** — incident log read/write unchanged
- CSS variables (`--bg`, `--accent`, `--surface`, etc.) — preserve all, only add new ones if needed

---

## Layout Architecture: Mobile-First Stack

### Breakpoints
```
Default (mobile): < 640px  → single column, bottom-nav, full-width cards
Tablet:           640–1023px → single column, wider padding
Desktop:          ≥ 1024px → restore two-column grid (left: scan, right: complaint)
```

### Mobile Layout (primary target)
Replace the `main { grid-template-columns: 1fr 400px }` layout with a **tabbed single-column view**:

```
┌─────────────────────────────┐
│  HEADER (sticky, compact)   │
├─────────────────────────────┤
│  STATS ROW (2x2 grid)       │
├─────────────────────────────┤
│  ACTIVE TAB CONTENT         │
│  (Scan | Complaint | Log)   │
├─────────────────────────────┤
│  BOTTOM NAV (fixed)         │
│  [🚁 Scan] [📋 Complaint] [📊 Log] │
└─────────────────────────────┘
```

---

## Specific Changes Required

### 1. Header — Mobile Compact
**Current:** Full logo + tagline + two status pills side by side  
**Mobile:** Reduce to logo only (no tagline), single combined status pill showing location + scan state  
**Keep desktop header** as-is at ≥1024px

```html
<!-- Mobile header target -->
<header>
  <div class="logo">NYC <span class="chop">CHOP</span>WATCH</div>
  <div class="header-status">
    <div class="dot" id="loc-dot"></div>
    <span id="loc-text">No location</span>
    <span class="status-sep">·</span>
    <div class="dot" id="scan-dot"></div>
    <span id="scan-text">Idle</span>
  </div>
</header>
```

### 2. Stats Row
**Current:** `grid-template-columns: repeat(4, 1fr)` — 4 cards in a row (too small on mobile)  
**Mobile:** `grid-template-columns: repeat(2, 1fr)` — 2x2 grid, larger stat values  
**Desktop:** Keep 4-column

### 3. Bottom Navigation (mobile only, `display:none` at ≥1024px)
Add a fixed bottom nav with three tabs:

```html
<nav class="bottom-nav" id="bottom-nav">
  <button class="bnav-btn active" id="bnav-scan" onclick="showMobileTab('scan', this)">
    <span class="bnav-icon">🚁</span>
    <span class="bnav-label">Scan</span>
  </button>
  <button class="bnav-btn" id="bnav-complaint" onclick="showMobileTab('complaint', this)">
    <span class="bnav-icon">📋</span>
    <span class="bnav-label">Complaint</span>
    <span class="bnav-badge" id="bnav-badge" style="display:none"></span>
  </button>
  <button class="bnav-btn" id="bnav-log" onclick="showMobileTab('log', this)">
    <span class="bnav-icon">📊</span>
    <span class="bnav-label">Log</span>
  </button>
</nav>
```

**Bottom nav CSS:**
```css
.bottom-nav {
  display: none; /* hidden on desktop */
  position: fixed;
  bottom: 0; left: 0; right: 0;
  height: 60px;
  background: var(--surface);
  border-top: 1px solid var(--border);
  display: flex;
  z-index: 200;
  padding-bottom: env(safe-area-inset-bottom); /* iPhone notch */
}
.bnav-btn {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2px;
  background: none;
  border: none;
  color: var(--muted);
  font-family: var(--mono);
  font-size: 10px;
  cursor: pointer;
  position: relative;
  padding: 6px 0;
}
.bnav-btn.active { color: var(--accent); }
.bnav-btn.active .bnav-icon { filter: none; }
.bnav-icon { font-size: 20px; line-height: 1; }
.bnav-label { font-size: 9px; letter-spacing: 0.08em; text-transform: uppercase; }
.bnav-badge {
  position: absolute;
  top: 6px; right: calc(50% - 18px);
  background: var(--accent);
  color: #fff;
  font-size: 9px;
  font-weight: 700;
  border-radius: 8px;
  padding: 1px 5px;
  min-width: 16px;
  text-align: center;
}

@media (max-width: 1023px) {
  .bottom-nav { display: flex; }
  body { padding-bottom: 60px; }
}
```

### 4. Mobile Tab System
Add `showMobileTab(name, btn)` function. On mobile, the left and right columns become tab panels:

```javascript
function showMobileTab(name, btn) {
  if (window.innerWidth >= 1024) return; // no-op on desktop
  
  // Update nav active state
  document.querySelectorAll('.bnav-btn').forEach(b => b.classList.remove('active'));
  if (btn) btn.classList.add('active');
  
  // Show/hide panels
  document.getElementById('mobile-scan-panel').style.display = name === 'scan' ? 'block' : 'none';
  document.getElementById('mobile-complaint-panel').style.display = name === 'complaint' ? 'block' : 'none';
  document.getElementById('mobile-log-panel').style.display = name === 'log' ? 'block' : 'none';
}
```

Wrap the existing left-column content in `<div id="mobile-scan-panel">` and right-column content in `<div id="mobile-complaint-panel">`. The log/export/ref tabs become `<div id="mobile-log-panel">`.

### 5. Aircraft Cards — Touch Optimized
**Current:** `padding: 11px 14px`, small tap targets  
**Mobile additions:**
```css
@media (max-width: 1023px) {
  .aircraft-card { 
    padding: 14px 16px; 
    min-height: 72px;
  }
  .ac-tail { font-size: 26px; }
  .ac-alt  { font-size: 24px; }
}
```

### 6. Auto-advance to Complaint Tab on Aircraft Select
Modify `selectAC()` to auto-switch to complaint tab on mobile after selection:

```javascript
function selectAC(ac, cardEl) {
  document.querySelectorAll('.aircraft-card').forEach(c => c.classList.remove('selected'));
  cardEl.classList.add('selected');
  selectedAC = ac;
  document.getElementById('selected-tail-label').textContent = ac.tail + ' · ' + (TYPE_LABEL[ac.type] || ac.type);
  buildComplaintUI(ac);
  
  // Auto-switch to complaint tab on mobile + show badge
  if (window.innerWidth < 1024) {
    showMobileTab('complaint', document.getElementById('bnav-complaint'));
    const badge = document.getElementById('bnav-badge');
    if (badge) { badge.textContent = ac.tail; badge.style.display = 'block'; }
  }
}
```

### 7. Scan Button — Large Primary CTA on Mobile
On mobile, the scan button should be a full-width prominent CTA at the top of the scan panel:

```css
@media (max-width: 1023px) {
  #scan-btn {
    width: 100%;
    padding: 16px;
    font-size: 16px;
    letter-spacing: 0.08em;
    margin-bottom: 12px;
  }
  .scan-toolbar { flex-direction: column; align-items: flex-start; gap: 4px; }
}
```

### 8. "Set Location" — Prominent on First Load
On mobile, the location button should be large and obvious before first scan:

```css
@media (max-width: 1023px) {
  .loc-row { flex-direction: column; }
  .loc-row button { width: 100%; padding: 14px; font-size: 14px; }
  .loc-display { width: 100%; }
}
```

### 9. Complaint Panel Scrolling
On mobile, the complaint panel should scroll naturally within the tab (not fixed height):

```css
@media (max-width: 1023px) {
  #complaint-panel { max-height: none; overflow-y: visible; }
}
```

### 10. Step Cards — Larger Tap Targets
```css
@media (max-width: 1023px) {
  .step-header { padding: 14px 16px; min-height: 56px; }
  .step-num { width: 28px; height: 28px; font-size: 15px; }
  .step-open-btn { padding: 16px; font-size: 16px; }
  .copy-btn { padding: 8px 14px; font-size: 12px; }
}
```

### 11. Log Table — Mobile Simplified
On mobile, compress the log table or replace with card list. Minimum: hide "Operator" column on small screens.

```css
@media (max-width: 640px) {
  .log-table td:nth-child(3),
  .log-table th:nth-child(3) { display: none; }
}
```

### 12. PWA Manifest + Meta Tags
Add to `<head>`:

```html
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Chop Watch">
<meta name="theme-color" content="#0a0c0f">
<link rel="apple-touch-icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🚁</text></svg>">
```

### 13. Footer — Hide on Mobile
```css
@media (max-width: 1023px) { footer { display: none; } }
```

### 14. Subheader Banner — Hide on Mobile
The "Identify nonessential helicopters overhead → …" banner strip below the header:
```css
@media (max-width: 1023px) { .subheader-banner { display: none; } }
```
Add `class="subheader-banner"` to that div.

---

## Desktop Preservation
At ≥1024px, the layout must be **identical to current** — two-column grid, no bottom nav, full header, tabs in right panel. Add a media query block that explicitly restores desktop layout:

```css
@media (min-width: 1024px) {
  main { 
    display: grid;
    grid-template-columns: 1fr 400px;
    gap: 20px;
  }
  /* Show both panels regardless of mobile tab state */
  #mobile-scan-panel,
  #mobile-complaint-panel,
  #mobile-log-panel { display: block !important; }
  .bottom-nav { display: none !important; }
  body { padding-bottom: 0; }
}
```

---

## QA Checklist (Claude Code should verify each)

### Mobile (375px viewport simulation)
- [ ] Header fits without overflow, logo readable
- [ ] Stats show as 2x2 grid
- [ ] "Set Location" button is full-width and prominent
- [ ] Scan button is full-width
- [ ] Aircraft cards are tap-sized (min 72px height)
- [ ] Tapping aircraft card auto-navigates to Complaint tab
- [ ] Complaint tab badge shows selected tail number
- [ ] All 3 complaint step cards expand/collapse correctly
- [ ] Copy button works on each narrative textarea
- [ ] "Open FAA ANCIR ↗" / "Open 311 ↗" / "Open Council Member ↗" buttons are full-width and large
- [ ] Log tab shows incident table (operator column hidden at 375px)
- [ ] Export CSV button works
- [ ] Bottom nav doesn't overlap content (padding-bottom on body)
- [ ] No horizontal scroll

### Desktop (1200px)
- [ ] Two-column layout restored
- [ ] Bottom nav hidden
- [ ] All original functionality identical to current index.html

### Functional (both viewports)
- [ ] Demo mode fallback triggers when ADSB_PROXY not set
- [ ] 4 demo aircraft render correctly
- [ ] Selecting N412WA shows FAA registry badge (Metro Aviation Inc)
- [ ] Selecting N8BL (Hamptons) shows routing note excluding 311
- [ ] Low-altitude aircraft (N412WA, 850ft) shows violation banner
- [ ] logIncident() writes to localStorage
- [ ] exportCSV() downloads file

---

## Execution Order for Claude Code

1. Copy `index.html` → `index_mobile.html` (working copy)
2. Add PWA meta tags to `<head>`
3. Add `class="subheader-banner"` to the subheader div
4. Restructure `<main>` HTML: wrap left column in `#mobile-scan-panel`, right column in `#mobile-complaint-panel`, extract log/export/ref into `#mobile-log-panel`
5. Add bottom nav HTML before `</body>`
6. Add all mobile CSS within a `@media (max-width: 1023px)` block at end of `<style>`
7. Add desktop override block `@media (min-width: 1024px)`
8. Add `showMobileTab()` function to script section
9. Modify `selectAC()` to call `showMobileTab('complaint', ...)` on mobile
10. Run in browser at 375px viewport — work through QA checklist
11. Fix issues iteratively
12. Output final file as `index.html`

---

## Out of Scope (v1 — defer to post-STC call)
- NJ vs NYC geo-routing split (address after call)
- Congressional representative lookup by zip
- Push notifications / service worker
- Share/deep-link mechanic
- Any backend changes
