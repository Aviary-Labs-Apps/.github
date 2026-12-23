# Aviary Labs Design System

> **AI Agent Instruction:** Read this file together with `tokens.json` and the current repository's local theme file before writing or modifying any UI code. When an app-level rule conflicts with an umbrella rule, the app-level rule wins inside that app's active workspace, except for **Section 2 (Brand vs. Native Boundaries)** and **Section 6 (Anti-Slop Rules)**, which are mandatory everywhere.

## 1. Philosophy: Federated ("Endorsed") Design

Aviary Labs builds single-purpose, bird-named tools across different platforms. Apps do **not** share a heavy cross-platform UI component kit. Instead, they follow a two-layer model:

1. **The Aviary Thread (Umbrella Voice):** Shared editorial serif typography (Fraunces), surface philosophy, logo grammar, motion timing, copy restraint, and a shared endorsement stamp.
2. **The Native Shell (Platform Work):** Each app adopts the design language of its host platform or web target (Fluent Design on Windows, Material Design 3 on web/desktop). Controls, navigation, chrome, and dialogs behave natively.

---

## 2. Brand Layer vs. Native Layer (Hard Boundary)

Never blur brand styling into interactive controls or live workspaces. Use this matrix to decide which layer owns a component.

| UI Element / Surface | Owner Layer | Rule |
| :--- | :--- | :--- |
| **Window chrome, titlebars, min/max/close** | **Native** | Use OS/framework defaults (Mica/Fluent titlebar on Windows, standard desktop frame/Material top bar). |
| **Buttons, inputs, toggles, sliders, selects** | **Native** | Style with host framework (`WPF-UI` / Fluent, Material Design 3). Never apply Fraunces here. |
| **Navigation bars, sidebars, tabs, menus, tooltips** | **Native** | Follow platform conventions, keyboard shortcuts, and native focus rings. |
| **Live data, tables, telemetry, scores, forms** | **Native** | Native sans-serif + tabular numerals (`tabular-nums` / monospace). Maximum scannability. |
| **Active gaming overlay (Kestrel)** | **Native** | Pure utility telemetry. Zero serif font, zero decorative chrome. |
| **Splash / welcome / landing hub hero headings** | **Brand** | **Fraunces** variable serif, generous whitespace, calm dark-first surface. |
| **Modal / dialog titles & empty-state headings** | **Brand** | **Fraunces** for short landmark titles (2–5 words). Body text inside remains native sans. |
| **About screen, onboarding, installers, READMEs** | **Brand** | **Fraunces** headings + Aviary Stamp lockup. |
| **App icons & favicon/PWA marks** | **Brand** | Single abstract, borderless geometric bird silhouette. No outer badge borders or baked-in text. |
| **Primary interactive accent color** | **App Brand** | One species-specific accent per app. Never use Aviary Labs blue-purple inside an app's UI chrome. |
| **Status colors (error, warning, offline)** | **Semantic** | Standard red/amber/green/neutral reserved strictly for system meaning. |

---

## 3. Typography: "Fraunces for Voice, Native for Work"

### Umbrella Serif — `Fraunces` (Variable Font)
Bundle `Fraunces` locally inside desktop apps for offline support; self-host or load the variable `.woff2` on web. Pin the variable axes to keep letterforms composed across utility apps:

* **Allowed surfaces:** Wordmarks (where no SVG exists), splash/landing headers, view/hub hero titles, empty-state headers, About dialogs, and the `by Aviary Labs` endorsement stamp.
* **Forbidden surfaces:** Buttons, labels, inputs, nav items, tabs, tooltips, toast messages, dense lists, table cells, settings rows, live FPS/metric overlays, match scores, or status pills.
* **Weights:** `400` (Regular) and `500` (Medium) only. Avoid `700+` black weights in app chrome.
* **Variable axes (mandatory CSS / font settings):**
  * `opsz`: `auto` (optical sizing enabled automatically)
  * `WONK`: `0` (disable eccentric swooping terminals across all software UI)
  * `SOFT`: `0` for precision desktop utilities (Kestrel, Magpie); `0` to `30` maximum for web/marketing hero display (Tandem, org hub)
* **Fallback stack:** `"Fraunces", Georgia, "Times New Roman", serif`

```css
/* Reference web utility for Fraunces headings */
.aviary-display {
  font-family: "Fraunces", Georgia, serif;
  font-weight: 400;
  font-optical-sizing: auto;
  font-variation-settings: "SOFT" 0, "WONK" 0;
  letter-spacing: -0.015em;
}
```

### UI Sans-Serif & Live Numerals
* **Windows / Fluent (Kestrel):** `Segoe UI Variable Text` (UI), `Segoe UI Variable Display` (non-brand section headers).
* **Web / Material (Tandem, Magpie):** System sans stack (`system-ui, -apple-system, "Segoe UI", Roboto, sans-serif`) or `Inter` / `Roboto` where bundled.
* **Live Telemetry, Timers, & Scores:** Always enable tabular lining figures so values do not jitter horizontally during updates.
  * Web/CSS: `font-variant-numeric: tabular-nums;`
  * Desktop/XAML/Rust: Use explicit tabular figures or a clean monospace font for FPS, CPU/GPU load, temperatures, court timers, scores, and DUPR ratings.

---

## 4. Color Governance

1. **Umbrella Blue-Purple is Reserved:** Blue-purple belongs exclusively to **Aviary Labs** (organization hub, GitHub profile, installers, cross-app docs, and the hover state of the Aviary Stamp). Do **not** use blue-purple as an interactive accent inside any bird app.
2. **One Species Accent per App:** Each app claims a single non-colliding accent hue derived from its bird identity.
3. **Semantic Guardrail:** Red (error/critical/thermal), amber (warning/reconnect/unrated notice), and green/emerald (connected/healthy/confirmed) are reserved for state meaning.
   * *Tandem exception:* Because Tandem Round Robin uses **lime green** as its brand accent, indicate success/confirmation states with neutral check icons, crisp monochrome pills, or a cooler emerald/teal hue rather than duplicating lime green.
4. **Dark-First Luminance Stepping:** Every app defaults to Dark Mode with clean Light/System theme parity. Build elevation using subtle neutral surface steps (`base` -> `raised` -> `elevated` -> `overlay`) and `1px` hairline borders instead of heavy drop shadows or glowing gradients:
   * Dark hairline border: `rgba(255, 255, 255, 0.08)`
   * Light hairline border: `rgba(0, 0, 0, 0.08)`

---

## 5. Shared Aviary Fingerprints

* **4px Spacing Rhythm:** Use `4, 8, 12, 16, 24, 32px` consistently. Entry/hub views get airy spacing (`24–32px`); active workspaces (overlays, round-robin grids, mirroring toolbars) use tighter density (`4–12px`).
* **Concentric Corner Radius Formula:** Do not force identical pixel radii across Fluent and Material 3. Instead, match nested radii geometrically:
  `outer_radius = inner_radius + padding`
  * Fluent base (Kestrel): tighter radii (`4–8px` controls).
  * Material 3 base (Tandem, Magpie): softer radii (`12–20px` cards, pill buttons where native).
* **Calm Motion:** Transitions run `150ms` (micro-interactions) to `200ms` (panels/modals) using standard ease-out curves. No elastic bounce, pulsing badges, or animated background gradients.
* **Borderless Bird Icons:** App icons use a single abstract silhouette with no baked-in rounded-square outer frame and no outer text. Must read cleanly from `16x16` (`.ico` / favicon) up to `512x512` (PWA / installer). Use monoline platform-native icons inside UI chrome.
* **The Aviary Stamp (Endorsement Lockup):** Place in each app's About screen, installer footer, and GitHub README. Format: minimal monochrome Aviary harmony silhouette beside `by Aviary Labs` set in Fraunces (`400`, `WONK 0`, `SOFT 0`). Muted neutral at rest; transitions to reserved blue-purple on hover or on the organization hub.

---

## 6. Copy & Anti-Slop Rules (Mandatory)

Local and cloud coding assistants must strictly enforce these constraints:

* **Zero Emojis in UI:** Never place emojis inside buttons, headers, tabs, status pills, empty states, toasts, or navigation items. Use monoline icons or plain text.
* **Literal Microcopy:** Keep labels short, direct, and un-clever (e.g., `Connect Device`, `Next Round`, `Overlay Position`, `Reset Defaults`). No marketing taglines inside utility dialogs.
* **No Visual AI Tropes:** Avoid neon/purple-pink mesh gradients, glowing glassmorphic cards, unnecessary shimmer loaders, fake "AI sparkle" icons, or excessive nested card-inside-card borders.
* **Minimalist Restraint:** If an element does not aid clarity, interaction, or brand anchoring (Section 2), omit it.

---

## 7. App Profiles

### Kestrel (Windows Gaming Performance Overlay)
* **Stack & Shell:** C# / `.NET 11` / `WPF-UI` — Native **Fluent Design** (Windows 11).
* **Brand Accent:** Neutral silver / slate with subtle wing accent (never Aviary blue-purple).
* **Surface:** Dark-first Mica in the settings window; transparent/configurable opacity on the live overlay with OLED pixel shift enabled by default.
* **Fraunces Placement:** Settings window welcome/brand header and About dialog only.
* **Native Only:** Live FPS / CPU / GPU / temp overlay, polling & hotkey controls, tray menu, threshold sliders, all buttons and inputs.

### Tandem Round Robin (Pickleball Tournament Web App & PWA)
* **Stack & Shell:** React / TypeScript / Firebase / Cloudflare — **Material Design 3** blended with Apple-like minimalist restraint.
* **Brand Accent:** Lime green, black, and white (exact values live in Tandem's theme file).
* **Brand Assets:** Uses existing `tandem-text-logo.svg` for primary home lockup and `tandem-icon.svg` + light/dark PWA icons.
* **Fraunces Placement:** Secondary landing/hub titles, modal headers, empty states, and the Aviary Stamp footer (do not replace `tandem-text-logo.svg` unless requested).
* **Native Only:** Matchmaker forms, player list, court grid, leaderboard, `NR` pills, DUPR controls, score entry/override controls, and toast notices. All scores, timers, and ratings must use `tabular-nums`.

### Magpie (Android Screen Mirroring Desktop App)
* **Stack & Shell:** Rust desktop application (`scrcpy-server 5.0.1` + wireless ADB) — **Material Design 3** adapted for desktop.
* **Brand Accent:** Warm muted plumage palette on warm dark obsidian / crisp neutral light surfaces (exact values live in Magpie's theme file).
* **Fraunces Placement:** Initial device-discovery / empty-state header, connection modal title, and About screen.
* **Native Only:** Streaming viewport, device toolbar, wireless ADB pairing form, drag-and-drop transfer banner, resolution/bitrate settings, and error states.

### Template for Future Bird Apps (#4+)
Before scaffolding a new repo under Aviary Labs, record four lines in its local `APP_DESIGN.md`:
1. **Bird Name & Purpose:** One sentence.
2. **Native Shell & Stack:** OS/web framework and native UI sans font.
3. **Species Accent:** One unused hue (never blue-purple, silver/slate, lime green, or Magpie's warm tone).
4. **Fraunces Zones:** Confirm exact 2–4 headers where Fraunces appears; everything else defaults to native.

---

## 8. AI Pre-Output Verification Checklist

Before finalizing any UI code change, verify:
- [ ] Fraunces is used **only** on allowed landmark/brand headings (never on buttons, inputs, nav, tables, or overlays).
- [ ] Fraunces explicitly sets `WONK: 0` (and `SOFT: 0` on desktop tools).
- [ ] Aviary Labs blue-purple is **not** used as an app accent (only inside the Aviary Stamp hover / org docs).
- [ ] Live numbers, percentages, timers, scores, and ratings use tabular numerals (`tabular-nums` or mono).
- [ ] Elevation uses surface steps and `1px` hairline borders instead of heavy drop shadows or glowing gradients.
- [ ] Zero emojis appear anywhere in rendered UI strings.
