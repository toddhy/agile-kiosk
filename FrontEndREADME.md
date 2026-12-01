### UHMC Ka Lama Business Department Kiosk Front End — `index.html` + `styles.css` + `app.js`

---

## Big Picture: What Kind of App Is This?

This is a **single-page application (SPA)** — there is exactly one HTML file (`index.html`). Every "screen" the user sees is a `<section>` element that already exists in the HTML at page load. Navigation is not done by loading new pages; instead, JavaScript shows and hides these sections by toggling a CSS class. The CSS file (`styles.css`) handles all visual design.

---

## File Structure at a Glance

```
index.html          ← The entire app — all 8 screens in one file
styles.css          ← All visual styling (~2,980 lines)
admin.css           ← Styling for the admin panel overlay
app.js              ← All interactivity and navigation logic
content-store.js    ← Data (jobs, programs, events, directory rooms)
admin.js            ← Admin panel logic
cloud.js            ← Firebase sync (module)
firebase-config.js  ← Firebase project credentials
approved-emails.js  ← Whitelist for admin login
assets/
  images/
    welcome_screen/ ← 6 high-res slideshow photos
    main_screen/    ← 6 background photos for menu tiles
    welcome_screen/old/ ← Archived old screenshots
```

---

## How the HTML is Structured

The `<body>` has three layers:

```mermaid
flowchart TD
    A["#kiosk-frame-bar (dev toolbar — 'Fit Window' / 'Fullscreen' buttons)"]
    B["#kiosk-viewport (the kiosk bezel/frame)"]
    C["#kiosk-app (the actual app content)"]
    D[".kiosk-header (global — always visible on screens 2–8)"]
    E[".kiosk-body (holds all 8 view sections)"]
    F[".kiosk-footer (global — always visible on screens 2–8)"]
    G["Modals: Accessibility, Help, Virtual Keyboard"]
    B --> C
    C --> D
    C --> E
    C --> F
    C --> G
```

### The 8 Screens (Sections)

Each screen is a `<section class="view-panel">`. Only one has the `active` class at a time — that's the one currently visible. `app.js` swaps the `active` class when the user navigates.

| ID | Screen | Notes |
|---|---|---|
| `#view-attract` | **Welcome / Idle** | Auto-rotating slideshow, touch anywhere to enter |
| `#view-menu` | **Main Menu** | 2×3 grid of 6 photo-background tile buttons |
| `#view-directory` | **Building Directory** | SVG floor maps, search bar, 1st/2nd floor toggle |
| `#view-programs` | **Business Programs** | Tab selector (Business/Hospitality/Accounting/ABIT), program detail card |
| `#view-jobs` | **Job Opportunities** | Selected job hero card + filterable/paginated job list |
| `#view-events` | **Events & News** | Featured event hero + time-filtered event cards |
| `#view-survey` | **Student Survey** | Multi-step question flow with live results chart |
| `#view-website` | **UHMC Website Portal** | Simulated browser UI with quick-launch web destination cards |

---

## Screen-by-Screen Breakdown

### Screen 1 — Welcome / Attract (`#view-attract`)

**Purpose:** Idle display — plays while nobody is using the kiosk.

**HTML structure:**
```
#view-attract
  .attract-container  ← full-screen tap target
    .slideshow-card
      .slideshow-track#attract-slideshow
        .flyer-slide (×6)   ← each slide = 1 photo
          .flyer-overlay    ← semi-transparent darkening layer
          .flyer-badge      ← top label (e.g. "Welcome to UHMC")
          .flyer-body
            h2              ← main headline
            p.flyer-lead    ← sub-text
            .tag-gold       ← "Touch Screen to Begin"
      .slideshow-dots       ← 6 navigation dots
```

**How the photo backgrounds work:**
Each `.flyer-slide` has an inline style `--flyer-bg: url('...')` that sets a CSS custom property. The CSS picks it up with `background-image: var(--flyer-bg)`. This is a clean pattern — the images are assigned in HTML, the layout/sizing rules stay in CSS.

**Images used:** 6 high-res campus photos from `assets/images/welcome_screen/`.

---

### Screen 2 — Main Menu (`#view-menu`)

**Purpose:** Central navigation hub.

**HTML structure:**
```
#view-menu
  .menu-container
    .menu-intro
      h2  ← "What would you like to do?"
    .menu-grid-2x3
      button.menu-tile.menu-tile-programs   data-view="view-programs"
      button.menu-tile.menu-tile-directory  data-view="view-directory"
      button.menu-tile.menu-tile-jobs       data-view="view-jobs"
      button.menu-tile.menu-tile-events     data-view="view-events"
      button.menu-tile.menu-tile-survey     data-view="view-survey"
      button.menu-tile.menu-tile-website    data-view="view-website"
        .tile-text
          h3  ← tile label
```

**How tile navigation works:**  
Each `<button>` has a `data-view` attribute (e.g. `data-view="view-jobs"`). `app.js` reads this attribute on click and shows the matching `<section id="view-jobs">`.

**How photo backgrounds work (CSS):**  
Each tile gets its photo via a unique class:
```css
.menu-tile-jobs {
  background-image: url('assets/images/main_screen/Screenshot 2026-11-12 092103.png');
}
```
A `::before` pseudo-element sits on top of the photo and adds a dark gradient overlay so the white text is readable. The overlay gets slightly darker on `:hover` to give visual feedback.

---

### Screen 3 — Building Directory (`#view-directory`)

**HTML structure:**
```
#view-directory
  .directory-container
    .dir-selection-bar          ← shows active floor + selected room name
    .floor-map-card             ← the interactive map area
      .svg-map-frame            ← SVG floor plan (injected by JS)
      .map-overlay-controls
        .zoom-buttons           ← + / − zoom
        .map-qr-card            ← QR code linking to printable map
    .dir-search-wrap            ← search input field
    .floor-toggle-pills
      button.floor-pill-btn (×2) ← "1st Floor" / "2nd Floor"
    .dir-list-container         ← room listing cards (injected by JS)
```

**Key interaction:** Clicking a floor pill button switches the SVG floor plan and filters the room list. The active floor button is marked with `.active` class — the CSS gives it a gold border to show selection.

---

### Screen 4 — Business Programs (`#view-programs`)

**HTML structure:**
```
#view-programs
  .programs-container
    .program-picker-area
      button.prog-tab-btn (×4)  ← Business / Hospitality / Accounting / ABIT
    .program-hero-card          ← program photo banner + title
    .program-desc-card          ← program description paragraph
    .program-two-col
      .program-subcard          ← Degrees & Certificates list (JS-injected)
      .program-subcard          ← Career Paths chips (JS-injected)
    .program-advisor-card       ← QR code + advisor contact info
```

**Key interaction:** Clicking a `.prog-tab-btn` updates the program content. `app.js` reads from `content-store.js` data and rewrites the title, description, degrees list, and career chips without reloading any page.

---

### Screen 5 — Job Opportunities (`#view-jobs`)

**HTML structure:**
```
#view-jobs
  .jobs-container
    .selected-job-hero-card     ← full detail for the currently selected job
      .job-specs-grid           ← 2×2 grid: Pay / Schedule / Location / Deadline
      .job-apply-qr-card        ← QR code to apply on phone
    .jobs-list-section
      .jobs-count-header        ← "6 open positions · Updated Today"
      .job-filter-chips
        button.job-pill (×6)    ← All / Business / Hospitality / Accounting / ABIT / Internships
      .jobs-rows-container      ← job listing rows (JS-injected)
      .jobs-pagination          ← Prev / Page X of Y / Next
```

**Key interactions:**
- Clicking a `.job-pill` filters the list by category
- Clicking a job row updates the hero card at the top with that job's full details
- Pagination buttons step through multi-page results

---

### Screen 6 — Events & News (`#view-events`)

**HTML structure:**
```
#view-events
  .events-container
    .featured-event-hero        ← split-layout: decorative flyer art + event details
      .event-flyer-art          ← colored design panel (left)
      .featured-event-content   ← date, title, summary, RSVP QR code (right)
    .event-time-tabs
      button.event-time-btn (×3) ← This Week / This Month / Special Occasions
    .events-cards-list          ← event cards (JS-injected)
```

---

### Screen 7 — Student Survey (`#view-survey`)

**HTML structure:**
```
#view-survey
  .survey-container
    .survey-progress-header     ← "Question 1 of 3" + progress bar + privacy note
    .survey-question-block      ← question text (swapped by JS per step)
    .survey-art-card            ← decorative icon/subtitle area
    .survey-options-grid        ← multi-select answer buttons (JS-injected)
    .survey-actions-bar         ← Skip / Next buttons
    #survey-results-modal       ← results view shown after final submit (hidden by default)
```

**Key design:** The survey is multi-step — JS tracks the current step index and swaps in the next question + answer options. After the last step it shows bar charts of cumulative results.

---

### Screen 8 — UHMC Website Portal (`#view-website`)

**HTML structure:**
```
#view-website
  .website-container
    .browser-window-card        ← simulated browser chrome
      .browser-guard-notice     ← "EMBEDDED UHMC WEBSITE · links outside hawaii.edu blocked"
      .browser-address-bar      ← read-only URL display
      .browser-controls-row     ← Back / Forward / Reload / Site Home / Keyboard buttons
      .browser-viewport         ← the "content" area
        .portal-quick-launch    ← hero text + grid of 6 destination cards
          .web-dest-card (×6)   ← each card links to a verified UHMC web resource
      .browser-session-bar      ← "Session clears after 2 min idle" + End Session button
```

---

## Shared Global Elements

### Global Header (all screens except welcome)
```
.kiosk-header
  .uh-logo-box      ← "UHMC" badge
  h1#screen-heading ← page title (updated by JS per screen)
  #header-time      ← live clock (updated by JS every second)
  #header-date      ← today's date
  #header-weather   ← weather pill (static placeholder)
```

### Global Footer (all screens except welcome)
```
.kiosk-footer
  .idle-return-hint         ← "Returns to Home after 60s idle" countdown
  #btn-nav-mainmenu         ← "Main Menu" (hidden on screen 2, visible on 3–8)
  #btn-nav-accessibility    ← opens Accessibility modal
  #btn-nav-help             ← opens Help modal
  #btn-nav-exit             ← returns to welcome screen
```

### Modals (overlays, present on all screens)
Three modal dialogs sit at the end of `<body>`, hidden by default:
- **Accessibility** (`#modal-accessibility`) — high contrast, text size, ADA height options
- **Help** (`#modal-help`) — touch tips, QR code guidance, in-person contact info
- **Virtual Keyboard** (`#modal-keyboard`) — on-screen keyboard for survey "other" text input

Modals use `.kiosk-modal-backdrop` which is `opacity: 0; pointer-events: none` by default. JS adds `.open` to reveal them.

---

## How CSS is Organized

The stylesheet is ~2,980 lines structured in clearly labeled sections:

| Section | What it covers |
|---|---|
| `:root` custom properties | Brand colors, spacing, font scale variables |
| Reset & base | Box-sizing, `user-select: none` (prevents text selection on a kiosk) |
| Kiosk frame / viewport | The portrait device bezel and dev toolbar |
| Global header | Logo badge, title, clock, weather |
| View panel system | `.view-panel` visibility — `display: none` by default, `display: flex` when `.active` |
| Welcome / attract screen | Slideshow, flyer slide layout, overlay, pagination dots |
| Main menu | 2×3 tile grid, photo backgrounds, `::before` gradient overlay |
| Building directory | Floor map card, search bar, floor pills, room list |
| Business programs | Tab buttons, hero card, two-column layout, advisor card |
| Job opportunities | Hero card, specs grid, filter pills, job rows, pagination |
| Events & news | Featured hero split layout, time tabs, event cards |
| Student survey | Progress bar, options grid, results bars |
| UHMC website | Browser chrome simulation, destination cards, session bar |
| Global footer | Footer layout, idle countdown, nav buttons |
| Modals | Backdrop, card, accessibility options, help content, keyboard |
| Utility / accessibility | High-contrast mode overrides, font-scale overrides |

### Key CSS Patterns

**1. View switching:**
```css
.view-panel { display: none; }
.view-panel.active { display: flex; flex-direction: column; }
```
JS adds/removes `.active` to show the right screen.

**2. Photo tile backgrounds with text overlay:**
```css
.menu-tile {
  position: relative;
  background-size: cover;
  background-position: center;
}
.menu-tile::before {          /* dark gradient sits on top of the photo */
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(0,20,30,0.50) 0%, rgba(0,10,20,0.72) 100%);
  z-index: 1;
}
.tile-text {
  position: relative;
  z-index: 2;                 /* text goes above the overlay */
}
```

**3. CSS custom properties (design tokens):**
Colors like `--uhmc-primary`, `--uh-gold`, `--surface-card` are defined once in `:root` and reused throughout. Changing a brand color in one place updates the whole app.

**4. Touch-friendly sizing:**
All interactive elements are generously sized (minimum ~44px tap targets). `user-select: none` is applied globally so users can't accidentally highlight text.

---

## How `app.js` Works & Interacts with HTML and CSS

`app.js` is the controller that brings the static HTML shell and CSS styles to life. Everything runs inside a single `DOMContentLoaded` listener so the script waits until all HTML elements exist before attaching events or injecting content.

### 1. Startup & Centralized `state`
At the top of `app.js`, a single `state` object tracks what the kiosk is currently doing:
- `currentView` (starts as `'view-attract'`)
- `activeFloor`, `selectedRoom`, `mapZoom` (Building Directory)
- `selectedProgram` (Business Programs)
- `selectedJobCategory`, `selectedJobIndex`, `jobPage` (Job Opportunities)
- `activeEventFilter` (Events & News)
- `surveyStep`, `surveySelectedOptions`, `surveyVotes` (Student Survey)
- `idleSecondsRemaining` (`60`s countdown) & `isIdle`

Right after defining `state` and default data, `app.js` calls each module's `init*()` function (`initClock`, `initNavigation`, `initIdleTimer`, `initAttractSlideshow`, `initDirectoryModule`, `initProgramsModule`, `initJobsModule`, `initEventsModule`, `initSurveyModule`, `initWebsiteModule`, `initModalsAndA11y`, `initPreviewControls`) and opens `'view-attract'`.

### 2. Screen Switching (`switchView(viewId)`)
Navigation happens entirely through CSS class toggling rather than loading new HTML pages:
1. User taps the welcome screen (`#attract-touch-trigger`), a main menu tile (`.menu-tile` with a `data-view="..."` attribute), or footer buttons (`#btn-nav-mainmenu`, `#btn-nav-exit`).
2. `switchView(viewId)` removes `.active` from every `.view-panel` in `index.html` and adds `.active` only to the matching `<section id="...">`. CSS (`styles.css`) hides all panels except `.view-panel.active`.
3. In the same function, `app.js` updates the shared header and footer to match the current screen:
   - Adds or removes `.at-attract` on `#kiosk-app` (controls whether the welcome screen is full-screen without header/footer chrome).
   - Updates `#screen-heading` text (e.g., `"Main Menu"`, `"Building Directory"`, `"Job Opportunities"`).
   - Shows or hides `#btn-nav-mainmenu` and `#footer-idle-hint` (`display: none` vs `block`/`flex`).
   - Resets the scroll position (`target.scrollTop = 0`) and resets the idle timer.

### 3. Idle Timer & Attract Slideshow
- **Idle countdown (`initIdleTimer`):** Listens globally on `window` for `touchstart`, `click`, `mousemove`, and `keydown`. Any interaction calls `resetIdleTimer()` back to `60` seconds. A 1-second `setInterval` decrements `state.idleSecondsRemaining`, updates `#idle-secs-counter` in the footer, and calls `triggerAttractMode()` (`switchView('view-attract')`) when it reaches `0`.
- **Slideshow (`initAttractSlideshow`):** Every `4500` ms, JS moves the `.active` class to the next `.flyer-slide` inside `#attract-slideshow` and the matching `.dot` inside `#slideshow-dots`. CSS handles the visual fade/transition between active slides.

### 4. Dynamic DOM Injection & Content Rendering
Each screen module combines **HTML placeholders** with **CSS-styled templates** generated in JS:
- **Directory (`initDirectoryModule`):** Reads `state.activeFloor` and the search input (`#input-dir-search`), dynamically builds an interactive `<svg>` floor map inside `#svg-map-frame` (highlighting the selected room and walking path) and injects room cards into `#dir-list-container`. Floor pill clicks toggle `.active` on `.floor-pill-btn`.
- **Programs (`initProgramsModule`):** Clicking `.prog-tab-btn` reads `data-prog`, swaps `.active` on the tabs, updates `#prog-title`, `#prog-tagline`, `#prog-description`, and advisor text, and injects `.degree-item` and `.career-chip` elements into `#prog-degrees-list` and `#prog-careers-list`.
- **Jobs (`initJobsModule`):** Filters and paginates job postings, updates the top hero card (`#sel-job-title`, `#sel-job-pay`, etc.), and renders selectable rows into `#jobs-rows-container`.
- **Events (`initEventsModule`):** Filters event items by `.event-time-btn` (`week`, `month`, `special`) and injects cards into `#events-cards-list`.
- **Survey (`initSurveyModule`):** Updates `#survey-step-label`, `#survey-progress-fill` width, and `#survey-question-text` per step, renders option buttons into `#survey-options-grid`, and on completion removes `.hidden` from `#survey-results-modal` while setting `.bar-fill` widths (`style="width: ${pct}%;"`) for the vote chart.
- **Website Portal (`initWebsiteModule`):** Clicking any `.web-dest-card` reads its `data-url` attribute and updates `#browser-url-display` in the simulated address bar.

### 5. Modals, Accessibility & Display Controls
Instead of inline styles for themes or popups, `app.js` toggles CSS classes that `styles.css` already knows how to style:
- **Modals (`initModalsAndA11y`):** Clicking `#btn-nav-accessibility` or `#btn-nav-help` adds `.open` to `#modal-accessibility` or `#modal-help`. Any element with `data-close="<modal-id>"` removes `.open`. The virtual keyboard (`#modal-keyboard`) is built in JS (`buildVirtualKeyboard()`) and writes tapped keys into `#keyboard-input-display`.
- **Accessibility toggles:** Buttons in the Accessibility modal toggle classes directly on `document.body`:
  - `.high-contrast` (dark/high-contrast palette override)
  - `.large-text` / `.xlarge-text` (scales typography and touch targets)
  - `.ada-reach` (shifts interactive controls lower for wheelchair reach)
- **Preview toolbar (`initPreviewControls`):** Clicking `#toggle-display-mode` swaps `.kiosk-frame-mode` and `.kiosk-full-mode` on `document.body`; `#btn-fullscreen-toggle` calls the browser Fullscreen API (`requestFullscreen()` / `exitFullscreen()`).

### 6. How Data Flows Together
```
content-store.js (data) ──▶ app.js (reads state + events) ──▶ index.html (injects HTML / updates text)
                                                         └──▶ styles.css (toggles .active, .open, .hidden, body classes)
```

---

## Important Points

- **No framework** — this is plain HTML, CSS, and vanilla JS. No React, Vue, or build step needed. The whole app runs directly in a browser from GitHub Pages.
- **Content is separated from layout** — `content-store.js` holds all the data (job listings, program info, events). The HTML/CSS is just the shell; JS populates it at runtime.
- **Responsive to kiosk dimensions** — the app is designed for a 43″ 9:16 portrait screen. The dev toolbar at the top lets developers toggle between "Fit Window" (scaled preview) and "Fullscreen" (actual kiosk mode).
- **Accessibility hooks are built in** — the Accessibility modal lets users toggle high contrast, enlarge text, and lower the UI for wheelchair reach. These work by adding CSS classes to `<body>` that override base styles.
- **QR codes are static SVG** — the QR codes embedded in the programs, jobs, and events screens are hand-crafted inline SVG `<path>` elements. They are not dynamically generated.
