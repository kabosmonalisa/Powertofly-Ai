# PowerToFly AI — COMPONENT INVENTORY & build contract
**Read this in full every time you start or edit a page. This is the closed list of what exists. If it is not in this file, it does not exist — do not invent it.**

---

## ⛔ THE CONTRACT — how you build a page from Lizu's copy (NON-NEGOTIABLE)

When Lizu gives you copy and says "make a page" / "new section" / "use this copy":

1. **Map, don't make.** For every block of her copy, find the matching component in the INVENTORY below. Build the page by **copying that component's markup verbatim from its canonical source file** and changing **only the text and images**.
2. **Only `ptf.css` + `ptf.js`.** A page links `../ds/ptf.css` and `../ds/ptf.js` and the fonts from `ds/template.html`. **You may not write component CSS in the page.** No `<style>` block except genuinely page-unique layout (see "Allowed page-specific CSS" — and even then keep it tiny and comment why).
3. **Never invent a class.** Use only the class names listed here. Do not coin `.hero-eyebrow`, `.pricing-card`, `.my-thing`, etc. If you catch yourself typing a class that isn't in this file, STOP.
4. **Never rebuild what exists.** Nav, footer, buttons, cards, forms, sections, flows, icons — all already built. Copy them. Do not re-implement, re-style, or "improve" them on the page.
5. **No component fits? STOP and ask.** If a piece of her copy has no home in the inventory, do not improvise a component or write new CSS to fake it. Tell Lizu exactly which block has no component and ask how to handle it. A missing component is a conversation, not a guess.
6. **Dark page = one class.** Add `class="theme-dark"` to `<body>`. Nothing else. Every component recolors itself from the tokens. Never hand-roll dark styling.
7. **The 5 non-negotiables apply automatically** (see `DESIGN-SYSTEM.md` → "things Lizu keeps repeating"): even spacing (one `--section-y` token), aligned widths, plain-green eyebrows (NEVER pills), real/diverse people, the one icon recipe. Don't make her re-ask.
8. **Verify before declaring done:** screenshot at 1280 / 768 / 375 px. Light or dark, check it renders and matches.

**If you ever feel the urge to write CSS for something visual on a new page, that urge is the bug. Find the component, or ask.**

9. **Prototypes are NOT exempt.** A throwaway/preview page still uses only existing components — buttons especially. "It's just a prototype" is how drift starts; build prototypes from the same closed set as production.
10. **Buttons are never hand-styled.** They are a closed set (see Buttons below). A small outlined pill is `class="btn btn-sm"`. A button that opens a flyout is a `.btn` + `data-fly`. If you type `border:` or `padding:` on a button, stop — you're doing it wrong.

---

## CANONICAL SOURCE FILES — copy markup FROM these (never reinvent)
| Need | Copy from |
|---|---|
| Page skeleton (head, fonts, nav, footer) | `ds/template.html` |
| Full mega-flyout nav + mobile drawer + top-alert bar | `top-alerts.html` (the canonical nav) |
| Cards & section layouts (each shown light **and** dark) | `ds/_showcase.html` |
| Regular signup flow (toggle, steps, password, thanks) | `ds/flow-signup.html` |
| Event/registration flow (2-col, event-info panel) | `ds/flow-event.html` |
| Icons (the one recipe, every icon, light + dark) | `ds/_icons.html` |
| The rules & philosophy behind all of it | `ds/DESIGN-SYSTEM.md` |

To scaffold: run **`/new-page`** (marketing page) or **`/new-flow`** (signup/event flow). They enforce this contract.

---

## INVENTORY — the closed list of components

### Page chrome
- **Mega-flyout nav** — `.nav .nav-inner .nav-items .nav-drop .nav-btn .nav-chev .nav-fly .mega-inner .mega-items .mega-left .mega-right .mega-right-dark .fly-item .fly-title .fly-desc .fly-eyebrow .fly-rule .fly-badge .fly-badge-soon .fly-cta .ind-grid .ind-item .ind-name .ind-desc .nav-cta .brand .brand-ai .hamburger` → copy from `top-alerts.html`. Behavior: `PTF.initMegaNav()` + `PTF.initHeader()`.
  - ❗ **A clickable item inside ANY dropdown is ALWAYS `.fly-item`** (`> .fly-title` + optional `.fly-desc`), separated by `.fly-rule`. Never build a custom row class (no `.login-row`, no `.xyz-card`). This guarantees the one dropdown-item hover: **`.fly-title` turns green, NO background fill.** A dropdown row hover NEVER gets a background.
  - A dark right panel in a dropdown = `.mega-right` (CTA: `.fly-eyebrow` + `.proof-item`s + `.fly-cta`) or `.mega-right-dark` (featured: `.event-ey` + `.event-hl` + `.event-date` + `.event-reg`). Reuse one of these — don't invent a panel.
- **Logged-in nav** — add `data-auth="in"` to the `<div data-ptf-nav>` placeholder and `renderNav` swaps "Log in"+"Get matched" for the account menu: a name `.btn btn-sm` trigger (same size as Log in / Get matched — no avatar inside it) opening a `.login-fly` of `.fly-item` rows (profile, dashboard, applications, saved, settings, log out). Optional `data-user` / `data-user-full` override the sample identity. No new dropdown classes — reuses the login flyout.
- **Avatar** — `.avatar` (initials chip, solid brand green, `--r-pill`) + `.avatar-lg`. Standalone reusable component; never a gradient behind initials. NOT used inside the nav button (it made the button taller than every other) — keep it out of buttons.
- **Mobile drawer** — `.mobile-drawer .drawer-group .drawer-cat .drawer-links .drawer-badge .nav-overlay` → from `top-alerts.html`. Behavior: `PTF.initNav()`.
- **Top alert bar** — `.top-alert .top-alert-close .ta-box .ta-badge .ta-dot .ta-thumb .ta-title .ta-count` → from `top-alerts.html`.
- **Footer** — `.footer .footer-inner .footer-cols .footer-col .footer-brand .footer-bio .footer-social .footer-bottom` → from `ds/template.html`. (Footer h5/links are always dark — it's an always-dark block.)

### Layout & headings
- **Section wrappers** — `.section` (standard `--section-y`), `.section-tight`, `.section-loose`, `.section-narrow`. ONE spacing token; never hand-pad.
- **Hero (first section under the nav)** — `.section-hero`: tighter TOP (`--hero-top`, 56px) so it sits close to the nav (like the hire page), standard `--section-y` bottom, and a wider headline column (its inner `.section-head` is `--content`, not the 720 narrow). Use it for the first section of a page. Composition inside (centered text, text+image, video) is page-specific.
- **Content widths** — `.content` (`--content`), `.content-narrow` (`--content-narrow`). Content sits *inside* the nav/footer edge.
- **Section heading** — `.section-head` → `h2` + `p`. Flips dark via tokens.
- **Eyebrow** — `.eyebrow` (+ inner `.dot`). Plain green uppercase, NEVER a pill. `.eyebrow-on-dark` for an ad-hoc dark block on a light page.
- **Hero search bar** — `.hero-search` > `.hero-search-ico` (MUI magnifier, plain ink) + `.hero-search-input` + a plain `.btn.btn-primary`. **There is ONE search bar for hero areas — this one.** Modifier **`.hero-search-sm`** = the small sibling for a control row beside filter chips (same pill, magnifier and elevation; no submit button, since a live-filtering list has nothing to submit) — use it for a "quick search" so it reads as family with the big bar, never the bare `.ev-search`. Magnifier + field + submit button in a single pill, max 540px, stacking to a full-width input over a full-width button ≤600px. Promoted 2026-08-20 from `talents/index-v2.html` (page-local until Resources needed the same bar). ❗ Not to be confused with `.ev-search` — that is the bare filter field belonging to the event/article listing (`[data-ev-search]` inside `[data-ev-list]`). If a hero needs a search, it is `.hero-search`; never build a second shape. The button takes NO new class (`.btn-search` is dead) — the component fits the plain `.btn` to the pill. Live examples: `talents/index-v2.html`, `resources/index.html`.

### Buttons — CLOSED SET. Never create a new button class or set a button's border/padding/radius inline.
- `.btn` — **secondary/outlined** pill (white bg, `1.5px solid var(--ink)` border, ink-fill hover). The outlined button: "Log in", "Find work".
- `.btn-primary` — **primary** dark pill (ink fill, inverts white in dark).
- `.btn-cta` — primary for the always-dark final CTA band (white-on-dark, fixed black label).
- `.btn-ghost-dark` — **secondary on dark**: transparent, white label + white outline (inset ring, so it's exactly `.btn-cta`'s height). Use beside `.btn-cta`; wrap the pair in `.cta-actions`. Added 2026-09-28 for the Employers closer (resolves f-ghost-dark).
- `.btn-light`, `.btn-sm` (smaller), `.btn-block` (full-width) — **modifiers**; combine, e.g. `class="btn btn-sm"`.
- Flow buttons: `.btn-auth` (primary, inverts), `.btn-social`, `.btn-dashboard`, `.btn-skip`.

**Button hover is ONE language everywhere:** a subtle lift (`translateY(-1px)`) + a soft green-glow shadow (`box-shadow: 0 12px 28px rgba(79,232,169,0.25), 0 4px 12px rgba(0,0,0,0.18)`). ❌ A hover **never swaps the fill colour** — no green-on-hover, no colour change. (Exception: the outlined `.btn` fills ink on hover, which is its defined state — not a one-off.)
❌ **Never** invent `.btn-login` / `.btn-foo` or hand-style a button. A "small outlined pill" is `class="btn btn-sm"` — full stop.
**A button that also opens a mega-flyout** = an existing button class **+ `data-fly="fly-<id>"`** (the JS binds any `[data-fly]`): `<button class="btn btn-sm" data-fly="fly-login">Log in</button>`. Never build a custom trigger.

### Section components (the big repeating layouts) — markup in `ds/_showcase.html`
- **Mission statement** — `.section-mission` > `.mission-statement` (one big centered line).
- **Stat band** — `.section-statband` > `.statband-inner` > `.statband-item` (`.statband-icon` + `.statband-text` > `.statband-num` + `.statband-lbl`). 4-up, hairline-separated.
- **Stats + portrait** — `.section-stats` > `.stats-card-wrap` (`.stats-portrait` [+ `.stats-portrait-icon`] + `.stats-card-dark` > `.stat-big-num`/`.stat-unit`/`.stat-big-label`).
- **Stat grid** — `.stats-grid` > `.stat-block` (`.stat-block-num` + `.stat-block-label`).
- **Expert / illustration rows** — `.experts-list` > `.expert-row` (`.sc-left`: `.sc-tag` + `h3` + `.sc-body` + `.sc-bullets`/`.sc-ck` + `.sc-titles`/`.sc-title-chip` + `.sc-more`) + (`.sc-right` panel). Panel tints: `.sc-tint-blue/green/amber` (light pages) or `.sc-right-domain/function/ai` (train-style). Mock UI inside: `.sc-mock` (+ `.sc-mock-dark-blue/green/red` for the dark "app" card), `.sc-mock-hd/-icon-box/-title/-sub/-hr/-rows/-row/-row-lbl`, `.sc-badge` (`-green/-amber/-gray`), `.sc-person-card` (`.sc-person-name/-role/-sep/-verify`, `.sc-verify-dot`), `.sc-photo`. **Card placement** (pick the empty part of the photo, never a face): default bottom-left · `.sc-person-card--tr` top-right · `.sc-person-card--out` hangs off the left edge (panel needs `.sc-right--bleed`) · `.sc-chat` = a live-chat window (`.sc-chat-hd` with `.sc-chat-live` dot + `.sc-chat-count`, `.sc-chat-body` > `.sc-chat-msg` [avatar img + `.sc-chat-bubble` with `.sc-chat-who`], `.is-reply` flips a message right in brand green, `.sc-chat-input` + `.sc-chat-send`; `.sc-chat--out` / `--out-r` hang it off the photo's left / right edge; the same window shell also frames non-chat content — `.sc-person-name` + `.ev-people` or `.sc-titles` badges inside `.sc-chat-body` — so every overlay on a page reads as one family). Live example: `events-explained/index.html`.
- **How-it-works** — `.how-inner` > `.how-portrait-card` (+ `.how-portrait-icon`) + `.steps` > `.step` (`.step-num` + `.step-content` > `h4` + `p`).
- **Floating outcome cards (animated)** — `.outcomes-wrap` > `.oc-float` (`.oc-float-1..4`, `.oc-float-spark-col` + `.oc-float-vline` + `.oc-float-body`). Animation via `PTF` scroll init.
- **Benefit cards** — `.benefit-card` (`.benefit-eyebrow` + `.benefit-sparkle`).
- **Testimonials** — `.testimonials` > `.t-card` (`.t-stars`, `.t-quote`, `.t-author`, `.t-role`, `.t-company`, `.t-logo`, `.t-meta`).
- **Logo strip (marquee)** — `.logo-strip` > `.logo-strip-track`. Behavior: `PTF.initMarquee()`.
- **Industries grid** — `.ind-grid` > `.ind-item` (`.ind-name` + `.ind-desc`).
- **Event listing** (marketing Events page `/browse-events`) — date-sorted events in a **3-up grid of text tiles**, filters on top, numbered pagination. A `.section` holds `.ev-head` (left `h2`, optional right `.ev-head-link`) then `.ev-listing` (a `[data-ev-list]` block, `data-ev-per` = page size) stacking: `.ev-filter` (horizontal `.ev-filter-btn[data-filter]` pill chips; active fills ink) → optional `.ev-search[data-ev-search]` → `.ev-list` (3-up grid → 2 ≤900 → 1 ≤600) of `.ev-row[data-type]` tiles → optional `.ev-empty[data-ev-empty]` → `.ev-pager[data-ev-pages]`. Each tile `.ev-row` = `.ev-row-date` + `.ev-row-body` (`.sc-tag` type label + `.ev-row-title` + `.ev-row-desc` [3-line clamp] + `.ev-row-link`). Pager: JS fills `[data-ev-pages]` with **`← Prev` + windowed `.ev-page` numbers + `Next →`** (`.ev-page-nav` for the two ends, `.ev-page-gap` for the `…`); active page = green + green underline, `aria-current="page"`; the end buttons disable rather than disappear so the control keeps its shape; hidden entirely when there is 1 page. **Up to 7 pages are listed in full — no ellipsis.** Past that it slides a 7-wide window around the current page, still anchored by the first and last (`1 … 7 8 9 10 11 … 18`), so a long archive can't run the pager off the page. Changing page returns to the top of the list, but only when the list has scrolled out of view. Behavior: `PTF.initEventList()` (filter + search + numbered pagination, auto-runs for EVERY `[data-ev-list]` — e.g. an "Upcoming events" list + a "Past events" archive). Type is a plain `.sc-tag` — never a pill. NOTE: `.ev-*` ≠ the flow `.event-card` panel. Live example: `events/index.html`.
  - **Which one to use:** infinite scroll only when the list is the LAST thing on the page (Talent resources — nothing after it but the closer). If sections follow it, use numbered pages: every auto-loaded batch pushes what comes next further out of reach, and people stop believing there is anything down there. Employer resources paginates for exactly that reason; so does Events.
  - **`data-ev-infinite`** on the `[data-ev-list]` swaps page numbers for infinite scroll: the next batch of `data-ev-per` appends as the reader nears the end of the list, and earlier batches stay on screen. Chips, search and empty state behave the same. Numbered pagination stays the default — Events still uses it. Live example: `resources/index.html`.
    - **`data-ev-auto="N"`** — auto-load N batches, then hand over to a **`.ev-more[data-ev-more]`** > plain `.btn` (secondary — it's an optional continue, not the page's main action). Without it the list auto-loads forever and the footer becomes unreachable on a long list. Resources uses `3`.
    - Its states ship with it, markup only, all starting `hidden` and toggled by the JS: `.ev-loading[data-ev-loading]` (JS fills it with `.ev-skeleton` tiles — blocked-out cards with a shimmer — while the next batch loads), `.ev-more[data-ev-more]`, and `.ev-end[data-ev-end]` > `.ev-end-note` (shown once everything is loaded, and only when there was more than one batch). Newly arrived rows get `.is-new` for a staggered fade-and-lift entrance.
    - **`.ev-to-top`** > `button.btn.btn-primary.btn-sm[data-ev-top]` — the floating back-to-top: a 46px icon-only circle (MUI arrow_upward + `aria-label`), fixed bottom-**right, its right edge on the nav's right edge**, so it sits on the page grid and can never collide with "Load more". Appears once the reader is inside the list, hides over the always-dark footer, and returns to the top of the LIST rather than the page. Solid fill, not outlined; the wrapper carries the elevation. **Never animate its entrance** — a context that freezes animations pins it at opacity 0 and the escape hatch disappears.
  - **`.ev-controls`** — the control row above a listing: `.ev-filter` chips on the left, a `.hero-search.hero-search-sm` quick search on the right, wrapping on narrow screens. **≤700px the chips become one horizontally scrolling row** (35px instead of 200px+ of stacked pills before the first card) and the quick search takes the full width beneath them. Put the controls next to the grid they act on, never up in the hero — changing a topic must not mean scrolling back. Live examples: `resources/index.html`, `events/index.html` (Past events).
  - **More than one search field per list.** Every `[data-ev-search]` in the scope drives the same list and mirrors the others' text, so a page can offer a hero bar *and* a quick search by the chips without a second source of truth. The scope may span sections — put `data-ev-list` on a wrapper around the hero and the listing. Live example: `resources/index.html`.
  - **The × clear is automatic.** Wrap a field in `.ev-search-wrap` with an `.ev-search-clear` button and `initEventList` wires the show/hide and the clearing — no page script. (Events still carries the old inline snippet; it is now redundant.)
  - **Promo variant** (`.ev-promo`) — the same `.ev-row` tile card look for a narrow column (e.g. the flow thank-you step), **2-up so it stays short / above the fold, stacking to 1-up on mobile (≤700px)**. Markup: `.ev-listing.ev-listing--grid.ev-promo` > `.ev-list` > `.ev-row` (`.ev-row-date` + `.ev-row-body` with `.sc-tag` + `.ev-row-title` + `.ev-row-desc` [2-line clamp] + `.ev-row-link`). Presentational only — **no `[data-ev-list]`**, so no filters/search/pagination. Use to promote a couple of upcoming events. Live example: `event-common/index.html` step 5.
- **Logo cluster** — `.logo-cluster` > `.logo-tile` (each wraps one `<img>`) + optional trailing `.logo-tile.logo-tile--count` ("+N"). Uniform rounded tiles so mixed-shape company logos line up tidily. Reusable anywhere logos appear (event cards, participating companies, …). **`.logo-tile--lg`** (48px tall, width-flexible) for a mark carrying a hero or a dark band. **`.logo-tile--plate`** keeps the plate light inside a dark scope (a scrim over an image, a dark band) — without it the pale card that makes a dark logo readable goes dark too. Live examples: `event-common/index.html` step-5 VJF cards; `chat-learn/index.html` hero (`--plate`).
- **Job card** — `a.job-card` > `h3.job-card-title` + `.job-card-meta` (`.job-card-logo` [an `<img>` logo file or an inline `<svg>` mark] + `.job-card-co` > `strong` company + `.job-card-loc` [small pin svg + city]). One open role; the whole card is the link. **Logo + company are optional** — drop them (keep `.job-card-meta` > `.job-card-loc`) when the context already names the company, e.g. a per-company carousel. Lay it out in a page-level grid or inside a **Card carousel**. Promoted 2026-11-19 from Meet with Companies (`.mwc-job`). Live examples: `meet-with-companies/index.html` (#roles, 2-up grid), `vjf/index.html` (#companies, one carousel per sponsor).
- **Card carousel** — `.card-carousel[data-carousel]` > `.card-carousel-head` (a left label — `.eyebrow`, or a logo tile + name + link — + `.card-carousel-nav` > two `button.card-carousel-btn` with `data-carousel-prev` / `data-carousel-next`, MUI chevron svgs, `aria-label`s) + `.card-carousel-track` > cards. A swipeable row: native horizontal scroll + snap (touch/trackpad swipe needs no JS), **3-up → 2-up ≤900 → one card + a peek ≤600**. Behavior: **`PTF.initCarousel()` auto-runs** — arrows scroll one page, disable at each end, and hide when everything fits. Use for a set of cards that would otherwise push the page long (e.g. featured roles across sponsors). Several can stack on one page, each with its own arrows. Live example: `vjf/index.html` #companies (one per sponsor).
- **Inline email capture** — `.cta-signup` > `.cta-signup-input` + `.btn.btn-cta`, with an optional `.cta-signup-note[role="status"]` under it for the confirmation. Sits inside the CTA band so people can subscribe without leaving the page; same "field + button in a pill" molecule as `.hero-search`, built from the band's dark values, stacking to a full-width button ≤600px. The submit handler is the page's (there is no newsletter endpoint yet) — and the address is **never** put into a URL or query string. Live example: `resources/index.html`.
- **Final CTA band** — `.section-cta` > `.section-cta-inner` (**`.eyebrow` [required] + `h2` + `p` + `.btn.btn-cta`**, or `.cta-signup` in place of the button when the ask is an email). Always-dark closer; blends into footer. The green eyebrow is a REQUIRED part of the band — never omit it. It auto-greens (the band sets `.section-cta .eyebrow` → green-mid), so a plain `.eyebrow` is enough (no `.eyebrow-on-dark` needed).
- **FAQ accordion** — `.faq-list` > `.faq-item` > (`button.faq-q` [question text + `.faq-icon` > svg plus] + `.faq-a` > `.faq-a-inner` [answer]). Click a question to expand its answer; opening one closes the others. Theme-aware (recolors from tokens, works on `.theme-dark`). The plus icon is coloured by CSS — its svg `<line>`s need NO colour attribute. Behavior: **`PTF.initFaq()` auto-runs** on DOMContentLoaded for every `.faq-list` — no page script. Live examples: `talents/index.html`, `vjf/index.html`. Question text is a plain button — never a pill.

### Interactive illustration kit — `.sci` (markup in `ds/_showcase.html`)
`.sci .sci-card .sci-card-hd .sci-card-icon .sci-card-title .sci-card-sub .sci-rows .sci-row .sci-chip .sci-dots .sci-dot .sci-avatars .sci-av .sci-av-lbl .sci-cursor .sci-cursor-tip .sci-reveal`. Already dark by default. Behavior: `PTF.initIllustrations()` (auto).

### Forms & flows — markup in `ds/flow-signup.html` / `ds/flow-event.html`
- **Flow shell** — `<body class="flow-shell">` (gradient bg), `.auth-bg` + `.auth-bg-blob`, `.auth-nav` (`.nav-brand` + `.nav-back`).
- **Card + panels** — `.auth-card` (`.wide`), `.auth-toggle` (sign in/up), `.auth-panel`, `.flow-step`.
- **Copy** — `.auth-heading` (+ `.auth-heading--sm` for long, sentence-style headers that need to stay ~2 lines), `.auth-sub`, `.auth-note`, `.auth-fineprint`, `.auth-divider`.
- **Fields** — `.auth-form`, `.field`, `.field-row`, `.field-msg`; `.upload-area` (`.upload-icon`/`.upload-name`); `.social-btns`; `.step-indicator`.
- **Identity chips** — `.id-grid` > `.id-section` (`.id-section-label` + `.id-chips` > `.id-chip`); actions `.id-actions`/`.id-actions-right`/`.id-skip`/`.id-privacy`.
- **Checkboxes / questions** — `.check-row` + `.check-box`, `.q-group`/`.q-label`, `.event-list`/`.event-opt`(`-title/-date`), `.agree-row`.
- **Thank-you** — `.thanks-icon`, `.thanks-eyebrow`, `.thanks-body`, `.thanks-divider`, `.thanks-actions`.
- **Event-info panel (event flow)** — `.reg-wrap`/`.reg-layout`, `.event-card` (`.event-top`/`.event-pill`/`.event-title`/`.event-host`(+`-avatar`/`-name`/`-role`/`-text`)/`.event-meta`/`.event-meta-row`/`.event-ico`/`.event-meta-text`). Collapses to a short header on mobile automatically.

### Icons — ONE family (MUI Outlined), treatment by SIZE (proof + copy-paste in `ds/_icons.html`)
Always genuine MUI **Outlined** paths, NOT Feather/Lucide, one family per page. Treatment depends on rendered size:
- **Big (≥40px)** — feature/hero icons + the thank-you check — use the **gradient** recipe: `fill="url(#ptf-grad)" stroke="url(#ptf-grad)" stroke-width="1.4" stroke-linejoin="miter" stroke-linecap="square"` (needs the `#ptf-grad` `<linearGradient>` def on the page). Thank-you check = same family, `stroke-width="6.5"`, no fill.
- **Small (<40px)** — list bullets, chips, inline labels, fields, buttons, stepper marks, row icons — are **plain single-color ink**: `<path d="…">` (no colour attrs) coloured with `fill: var(--ink)` (or `--ink-3` muted) in CSS. **NO gradient below 40px** — it turns to mush. (Full rule: DESIGN-SYSTEM rule #5.)

### Tokens (reference them; never hardcode hex)
Color: `--ink --ink-2 --ink-3 --bg --surface --surface-2 --line --line-2 --accent --btn-bg --btn-fg`. Radius: `--r-sm..--r-pill` — **feature images/portraits = `--r-2xl` (28px); cards/panels = `--r-xl` (20px); small UI = `--r-md/-sm`; buttons/avatars = `--r-pill`** (never a raw px; see DESIGN-SYSTEM "Border-radius — what gets which"). Width: `--container --content* --gutter`. Spacing: `--section-y(-tight/-loose)`, `--hero-top` (hero). `.theme-dark` re-defines the color tokens — that's the whole dark mode.

---

## `[hidden]` actually hides — don't fight it
`ds/ptf.css` carries a global `[hidden] { display: none !important; }`. It is there because any component that sets `display` (flex/grid/block) outranks the browser's own `[hidden] { display: none }`, so hiding such an element in markup or JS silently does nothing: it stays laid out, and if it is positioned it will sit over the page and swallow clicks. This bit twice — a closed `.modal-scrim` blocked every click on the cohort page, and a hidden `.auth-form` rendered underneath its own confirmation. Hide things with the `hidden` attribute and trust it; never add a page rule to re-hide a component.

## Promote candidates — named here so they stop being re-invented
These are page-own today but appear on more than one page, which by our own audit rule means the system is missing them. Decide them before the next page needs one.
- **Shortlist rail** (`.tal-rail`, `.rail-head/-badge/-row/-thumb/-text/-name/-role/-x`, `.tn-shortlist` as its narrow-screen bar) — the multi-select-then-act pattern. The system still has none.

## Allowed page-specific CSS (the ONLY exceptions)
Per `DESIGN-SYSTEM.md` → "Not in the system": a genuinely unique hero composition or one-off decorative layout MAY have a small page `<style>` — but it must (a) use tokens, never raw hex; (b) never restyle a shared component; (c) be commented with why it's page-specific. When unsure whether something qualifies → it doesn't; ask Lizu.

## Event listing parts (were in use before they were written down)
These ship in `ds/ptf.css` and are used across Events, Virtual job fair, Summit and Chat & Learn.
They were live for months without being in this file — which is how a fifth copy gets built by hand.

- **Event thumbnail** — `.ev-thumb` (`ds/ptf.css:1354`) + `.ev-thumb img`. A clipped, rounded event image: `--r-lg` corners, `--surface-2` behind it, `object-fit: cover` so any aspect ratio behaves. Use it for every event image in a listing; never re-crop by hand.
- **People row** — `.ev-faces` (`ds/ptf.css:1358`) + `.ev-faces img`. Overlapping 32px round avatars (`-10px` overlap, 2px `--bg` ring so they read on any background). Use it wherever you show "who's coming"; the first face never gets a negative margin. Ends on **`.ev-faces-count`** ("+N") when there are more people than faces shown — the avatar equivalent of `.logo-tile--count`.
- **About-stat card** — `.about-stat-grid` (`ds/ptf.css:1416`) and its `.about-stat-*` parts. A three-up number grid. Shared by About, Summit and Chat & Learn — it is NOT an About-page thing despite the name.

## Page Recipe — Event detail (Virtual job fair · Summit · Chat & Learn)
These three pages are one recipe, not three designs. Build the fourth from this and it inherits
the spacing law, the dark theme and the hover language for free.

Section order, top to bottom — every slot is an existing component:
1. `.ev-hero` — the event hero. Shared by all three; no state toggle.
2. `.section-how` — how it works, beside `photos/how_it_works.png` (the generic portrait, reused on every event type).
3. `.section` — who's speaking / who's coming: `.ev-faces` for the people row.
4. `.section` — the detail body.
5. `.section-cta` — the always-dark closer. Green `.eyebrow` is part of the band, not decoration.

Rules: these siblings share `.ev-hero` — build a new one consistent with THIS system, not the
legacy purple design. Signing up goes to the common event flow (`event-common/`), not a new flow.

## Hero glow — one wash, one owner (`.hero-glow`)
The iridescent radial wash behind a light hero lives in `ds/ptf.css` as `.hero-glow`, built from `--iri-green` / `--iri-lime` / `--bg`. Add `hero-glow` to the hero section — do not paste the `radial-gradient(...)` into a page's own `.hero` rule. It was promoted from three inline copies on 2026-07-07; Employers, Hire and Events kept re-typing it and were re-pointed at the token version (identical on light, correct in dark). If you need the wash, use the class.

## Schedule / agenda (`.agenda-*`)
A time rail beside the session, for any event that publishes what happens when. Promoted 2026-09-08 from `meet-with-companies`' page-local `.mwc-agenda` (which was commented there as "no component exists yet") once Summit needed the same shape. ONE component covers both sizes of event: a short in-person agenda (time + title + panelists) and a multi-day summit schedule (day headings + descriptions + a per-session action).

Parts: `.agenda` (the `<ol>`) · `.agenda-note` (the "times shown in…" line above it) · `.agenda-day` (a day heading INSIDE the list — not an `h2`, the section owns that) · `.agenda-row` (time rail | content) · `.agenda-time` · `.agenda-title` · `.agenda-desc` · `.agenda-action` (the per-session link) · `.agenda-people` (panelists under a session). Collapses to a single column ≤640px. Centered by default; a page that needs it left-aligned in a column overrides `margin-left/right` only (see `meet-with-companies`).

❗ **The past state belongs to the PAGE, not the component.** Once an event is over its schedule *is* its recordings: the page swaps each `.agenda-action` from "Add to calendar" to "Watch the recording" and points the hero's "Watch the recordings" button at `#schedule`. One section, two states — never build a second recordings list. Live example: `summit/index.html` (its `STATES.past.recordings` flag drives the swap).

```html
<ol class="agenda">
  <li class="agenda-day">Wednesday, September 16, 2026</li>
  <li class="agenda-row">
    <div class="agenda-time">7:00 – 7:30 PM
      <a class="agenda-action" href="#"><svg …/>Add to calendar</a>
    </div>
    <div>
      <h3 class="agenda-title">Session title</h3>
      <p class="agenda-desc">One short paragraph.</p>
    </div>
  </li>
</ol>
```

## Modal (`.modal-*`)
A dialog over a scrim, for a record that is too long for a card but does not deserve its own page. Promoted 2026-09-14: `plan-details/` and `profile-enrich/` had each hand-built one with *different* class names (`.modal`/`.modal-body`/`.modal-actions` vs `.modal-card`/`.modal-scroll`/`.modal-foot`), and the cohort page would have been the third. This is the merged shell — plan-details' naming, profile-enrich's head / scrolling body / pinned foot.

Parts: `.modal-scrim` (the overlay; starts `hidden`, gets `.is-open`) · `.modal` (the card, 560px; `.modal-lg` = 920px) · `.modal-close` (X, top-right) · `.modal-head` · `.modal-body` (**this is what scrolls** — the modal never exceeds the viewport) · `.modal-foot` > `.modal-actions`. Under 640px it becomes a bottom sheet.

Behavior: **`PTF.initModal()` auto-runs.** Any element with `data-modal="<scrim id>"` opens that modal; the X, a click on the scrim, and Esc all close it. Page scroll locks while open and focus returns to the trigger. A page needs markup only — no per-page open/close script.

```html
<button class="btn btn-sm" data-modal="profileModal">View profile →</button>

<div class="modal-scrim" id="profileModal" hidden>
  <div class="modal modal-lg" role="dialog" aria-modal="true" aria-labelledby="pmName">
    <button class="modal-close" type="button" aria-label="Close"><svg …/></button>
    <div class="modal-head">…</div>
    <div class="modal-body">…</div>
    <div class="modal-foot"><div class="modal-actions">…</div></div>
  </div>
</div>
```

❗ Opening a modal is **reading, not choosing**. If the modal offers an action (pick, add, confirm), that action is an explicit button inside it — closing must never commit anything. Live example: `talent-network/cohort.html`.

## Speaker grid (`.speaker-*`)
The wall of faces for an event with MANY speakers: headshot, name, role, **no bio**. 4-up → 3 ≤900px → 2 ≤640px. Square photos at `--r-2xl` (they are feature portraits). Built for Summit (16 speakers) 2026-09-08.

❗ **Not a replacement for `.cl-speaker`** — that is a photo *beside a bio*, for the two or three people a small event is built around. **Few speakers with bios → `.cl-speakers`. Many speakers, no bios → `.speaker-grid`.** Picking the wrong one is what produces a 2,000px column of empty rows.

```html
<div class="speaker-grid">
  <div>
    <img class="speaker-photo" src="…" alt="Name">
    <p class="speaker-name">Name</p>
    <p class="speaker-role">Title, Company</p>
  </div>
</div>
```

## Talent card (`.tal-card`, `.tal-grid`)
A person as a card: photo, name, role, optional summary, chips, and a meta row. The whole card is normally one link. Promoted to `ds/ptf.css` 2026-11-09 from `browse-talent/index-photos.html`, values unchanged.

Parts: `.tal-grid` (auto-fill, 240px minimum, one column ≤460px) · `.tal-grid-compact` (add it for 200px minimum, five across inside `.section-narrow`) · `.tal-card` (`.is-hidden` hides it) · `.tal-card-photo` (photo via inline `background-image`) · `.tal-card-photo--initials` (no photo yet: holds an `.avatar.avatar-lg`, never a stand-in face) · `.tal-card-body` · `.tal-card-name` · `.tal-card-role` · `.tal-card-sum` (optional) · `.sc-titles` > `.sc-title-chip` · `.tal-card-meta` (`.dot-sep`, `.tal-rate`).

❗ Change the card in `ds/ptf.css`, never on a page. Pages keep only their real differences: `talent-network/cohort.html` (wider grid, `--anon` variant, `.tal-card-ref`, `.tal-card-trust`), `browse-talent/profile.html` ("similar experts" sizing), and the non-clickable Browse talent versions. A card with no `.tal-card-sum` needs `.tal-card .sc-titles { margin-top: 12px; }` on the page. Live example: `claude-certified/index.html`.

```html
<div class="tal-grid">
  <a class="tal-card" href="…">
    <div class="tal-card-photo" style="background-image:url('…')"></div>
    <div class="tal-card-body">
      <div class="tal-card-name">Name</div>
      <div class="tal-card-role">Role</div>
      <div class="tal-card-sum">One short summary.</div>
      <div class="sc-titles"><span class="sc-title-chip">Skill</span></div>
      <div class="tal-card-meta">Meta line</div>
    </div>
  </a>
</div>
```

## Talent profile page (`.prof-*`)
The page a `.tal-card` opens to: portrait + identity header, about, what they can help with, experience. Promoted to `ds/ptf.css` 2026-11-09 from `browse-talent/profile.html`, values unchanged.

Parts: `.prof-back-wrap` > `.prof-back` · `.prof-hero` > `.prof-hero-inner` (`.prof-photo` + `.prof-id`) · `.prof-id-avail` · `.prof-role` · `.prof-meta` (`.dot-sep`) · `.prof-rate` · `.prof-actions` · `.prof-body` · `.prof-do` · `.prof-exp` > `.prof-exp-row` (`.prof-exp-role`, `.prof-exp-co`, `.prof-exp-when`). Live examples: `browse-talent/profile.html`, `claude-certified/elizabeth-grillo.html`, `experts/deveshe-dutt.html`.

❗ **Rhythm (2026-12-04):** every body part (about, video, what they can help with, experience, credentials) is a `.prof-body` inside ONE `<section class="section">`, never a section each. `ptf.css` separates consecutive `.prof-body` blocks with a hairline and 48px either side (36px ≤768px). A section per part gave 168px gaps between short blocks and broke the profile into islands. The outer gaps (hero → body → CTA) stay on `--section-y`.

## Speaker bio card (`.cl-speaker`)
A photo beside name / role / bio, stacked in a `.cl-speakers` column. 96px round photo (`--r-pill`, `--surface-2` placeholder), 20px/700 name, 14px `--ink-3` role, 15px `--ink-2` bio; drops to a 72px photo under 700px. Promoted from identical copies on Chat & Learn and Meet with companies. Part of the Event-detail recipe (see that Page Recipe) — use it for 'meet the speakers', never rebuild it on the page.

Markup:
```html
<div class="cl-speakers">
  <div class="cl-speaker">
    <img class="cl-speaker-photo" src="…" alt="…">
    <div>
      <p class="cl-speaker-name">Name</p>
      <p class="cl-speaker-role">Title, Company</p>
      <p class="cl-speaker-bio">Bio…</p>
    </div>
  </div>
</div>
```
