---
name: webflow-partners-build
description: How to build Webflow sites through the Webflow MCP to Webflow Certified Partner standard, using the Client-First system, the partner grading rubric and this user's workflow. Use when the user is building a client site meant for their Webflow Partner program application or portfolio, or asks for a partner-standard build. For other Webflow work, use hasan-webflow-build.
---

# Webflow Partners build

Every Webflow build follows Finsweet's **Client-First** conventions, usually starting from the Client-First style guide. Do not use Relume components, Relume naming or Relume variable structures. The goal is a site any Client-First developer could open and understand immediately, and one that meets Webflow's Certified Partner grading rubric.

## Ask, don't assume

If you don't know something (a color, a font, a breakpoint value, a link target, which component to use, the content of a section, what the user meant), **ask**. Don't guess and don't fill gaps with placeholder decisions. When several questions come up, ask them together before building rather than one at a time mid-build.

**Never write site copy yourself.** Use only the text the client or user supplied. Where text is missing, build the element and put `Need content for it` in it, and list every gap for the user (e.g. under a "Content needed" heading in the client queries doc). Keep that marker out of SEO titles, meta descriptions, alt text, nav labels and JSON-LD; ask for those instead.

## Before touching anything

1. Confirm which site you are working on. With Webflow MCP 2.0 most design actions work without the Designer open. If a canvas action fails or reports that the Designer isn't connected, ask the user to open the site in the Webflow Designer and launch the **MCP Bridge App** (Apps panel, `E`).
2. **Inspect before creating.** List the existing variables, styles (classes), components and pages first. Reuse what exists; never create a class, variable or component that duplicates one already there.
3. Treat the Client-First style guide's utility classes and the existing variables as the source of truth.

## Work order

Work in this order unless told otherwise. Don't jump ahead to pages while foundations are missing.

1. **Variables**: colors, font families, radii, strokes. Styles reference variables, not raw hex values.
2. **Style guide**: typography, buttons and utility classes on the style guide page.
3. **Components**: navbar, footer, buttons, cards and any repeated section, built as Webflow components with properties where content varies and **component variants** where the look varies (e.g. navbar `absolute` vs default, button styles, card styles).
4. **Pages**: assembled from the components and utility classes above.

## Variables

Follow the Client-First variable structure exactly as Webflow names it (`Group/Name`; the leading `- ` keeps base colors sorted first):

**Collection `default`**

Base colors hold the raw values:
- `- Base Color - Brand/<Name>`: brand palette named after the color, e.g. `Purple`, `Blue`, `Green`, `Dark Green`, `Text Black`, `Text Grey`, `Footer Grey`, `bg-color-light`.
- `- Base Color - Neutral/<name>`: `white`, `black`, `neutral light`, `neutral`, `neutral dark`, `neutral darker`, `neutral darkest`, plus opacity tints `White 5`, `White 70`.
- `- Base Color - System/<name>`: `success green`, `success green dark`, `warning yellow`, `warning yellow dark`, `error red`, `error red dark`, `focus state`.

Semantic colors only **reference** base colors (as variable aliases, never raw hex):
- `Text Color/text primary|secondary|alternate|success|warning|error`
- `Background Color/background primary|secondary|tertiary|alternate|success|warning|error`
- `Border Color/border primary|secondary|alternate`
- `Link Color/link primary|secondary|alternate`

Layout values that are reused (e.g. `gutter`, 1rem) live here as size variables.

**Collection `Typography`**: font-family variables `Heading` and `Body`.

Styles use semantic variables first (`text-color-primary` → `Text Color/text primary`), base colors only for one-off brand accents.

## Fonts

- Upload fonts as `.woff2` with `font-display: swap`. Name the family with a `-w` suffix (e.g. `Satoshi-w`) and upload each weight separately (400, 500, 700).
- Point the `Typography` variables at the font family; styles use the variable, not the family name.

## Page structure

Every page uses this skeleton:

```
page-wrapper
├── Global Styles        (component; holds the style-overrides embed)
├── nav_fixed            (plain div on the page; positions the navbar, e.g. absolute over the hero)
│   └── Navbar           (component, root class nav_component; one Base variant)
├── main-wrapper         (<main>)
│   ├── section_hero     (<header>; on inner pages usually a Page Hero component instance)
│   ├── section_[name]   (<section>, one per section; may itself be a component instance)
│   └── ...
└── Footer               (component, root class section_footer, <footer> tag)
```

- The Style Guide page (`/style-guide`) is Finsweet's Client-First style guide (`fs-styleguide_*` classes). Keep it and update it when adding typography, buttons, colors or utilities.
- **Navbar positioning lives on the page, not in the component.** Wrap the Navbar instance in a page-level div (`nav_fixed`, or the site's existing wrapper such as `nav_wrap`) that holds `position` (absolute/fixed/sticky, top 0, left and right 0%). The Navbar component itself stays `position: relative` with a single Base variant; don't make "Absolute" / "Home" variants for positioning. If one page needs the nav to sit differently, change that page's wrapper.
- **Inner pages are assembled from section components:** a `Page Hero` instance first, then section components (e.g. `Split Section`, card sections) and a closing `CTA Section`, each filled through props. A section whose layout only one page uses stays a plain `section_[name]` block.

## Navbar

Build the Navbar on Webflow's native Navbar element so the mobile menu, hamburger and dropdowns work without code:

```
nav_component                     (Navbar wrapper; background = brand color variable, never hex)
└── padding-global
    └── nav_container             (flex, space-between, align center, max-width + auto side margins)
        ├── nav_brand             (Navbar Brand → home page; aria-label "<Brand> home")
        │   └── nav_logo          (logo image with alt = brand name; height in rem, width auto)
        ├── nav_menu              (Navbar Menu; flex row with gap on desktop)
        │   ├── nav_dropdown      (native Dropdown, one per section that has sub-pages)
        │   │   ├── nav_dropdown-toggle
        │   │   │   ├── nav_dropdown-text   (parent label, white-space nowrap)
        │   │   │   └── nav_dropdown-icon   (order 1 so it sits after the text)
        │   │   └── nav_dropdown-list
        │   │       └── nav_dropdown-link × n  (first link = the parent's overview page)
        │   ├── nav_menu-link × n (top-level pages)
        │   └── nav_menu-button   (mobile-only CTA: display none on desktop, flex at tablet)
        │       └── Button instance
        └── nav_actions           (flex, gap)
            ├── nav_actions-button (desktop CTA: display block, none at tablet)
            │   └── Button instance
            └── nav_button        (Navbar hamburger)
```

- **No Home link** in the menu; the logo goes home.
- **Every nav link is a Webflow page link** (link mode `page`), never `#` or a typed URL. That includes the dropdown links and both CTAs.
- **CTAs are Button component instances**, never hand-built links. The desktop CTA lives in `nav_actions-button` (hidden at tablet); a second instance lives at the end of `nav_menu` in `nav_menu-button` (shown at tablet only) so it appears inside the open mobile menu. The two can carry different labels (e.g. "Contact Us" on desktop, "Start a conversation" in the mobile menu); take the labels from the client's copy and ask if unsure.
- **Tablet (991px) overrides:** `nav_menu` becomes a column with its own solid background and padding, `align-items: stretch`; `nav_menu-link` and `nav_dropdown-toggle` get larger tap padding (the toggle `justify-content: space-between`); `nav_dropdown-list` turns `position: static`, drops its border, background and shadow, and is indented with left padding; `nav_dropdown` is `display: block`.
- **Desktop dropdown panel:** `nav_dropdown-list` has a min-width in rem, padding, a 1px border, radius, a dark background and a soft shadow; `nav_dropdown-link` has padding, radius and a hover background/color change via a Style-panel `transition`.
- Reuse the site's existing nav classes when they already exist (even if a name deviates slightly, such as `nav_menu_link`); use the names above for new builds.

Each section follows the Client-First pattern:

```
section_[name]                 (<section>; <header> for the hero)
└── padding-global
    └── container-large        (or container-medium / container-small)
        └── padding-section-large   (or -medium / -small)
            └── [name]_component
                └── [name]_content, [name]_image-wrapper, ...
```

- Name sections for their content: `section_services` > `services_component` > `services_content`, `section_team` > `team_component`. No numbered library names like `layout552` or `header36`.
- The footer uses the same inner pattern: `padding-global` > `container-large` > padding classes.
- A full-bleed section (e.g. split image/text) may skip `padding-global` and use a dedicated container class, but that's the exception.

## Class naming

- **Custom classes** use an underscore to separate folder from element: `hero_content`, `team_item`, `footer_link-list`. Always an underscore, never `section-services` or `services-component`.
- **Utility classes** have no underscore: `text-size-medium`, `heading-style-h2`, `text-color-white`, `text-weight-semibold`, `max-width-medium`, `text-align-center`, `align-center`, `padding-global`.
- **Heading tag vs style**: the tag follows the document outline and the look comes from `heading-style-h*`, e.g. `<h4 class="heading-style-h6">`. One `h1` per page.
- **Heading line breaks**: never use `<br>` to force a heading onto two lines. Control where it wraps with a `max-width` in `ch` on the heading itself (e.g. `max-width: 11ch`), set on an `is-` combo of the heading class (e.g. `heading-style-display is-narrow`). `ch` scales with the heading's own font size, so the break holds at every breakpoint; it must sit on the heading, not on a wrapper, or it measures the wrapper's font size instead.
- **Combo classes** are modifiers prefixed with `is-`: `button is-secondary`, `button is-alternate`, `team_image is-right`. A combo chain is the base class plus **at most two `is-` modifiers** (e.g. `button is-secondary is-small`). No exceptions: Webflow's partner rubric caps combo classes at two levels deep. Always use the `is-` prefix (not `larger`, `half`, `for-team`, `_2-col`), and name the modifier for what it does (`is-right`, `is-dark`) rather than numbering it (`is-2`, `is-2nd`) where possible.
- **Never** leave Webflow's auto-duplicates: no `-copy`, `-2`, `button-2`, `margin-top-2`. Rename or reuse the original class.
- **Size scale**: `tiny`, `xxsmall`, `xsmall`, `small`, `medium`, `large`, `xlarge`, `xxlarge`, `huge`, `xhuge`, `xxhuge`. When a value isn't on the scale, use Client-First's custom utilities (`margin-custom1`, `max-width-custom1`, `icon-1x1-custom1`, then `custom2` …) instead of inventing new classes. Each custom utility means one value; don't reuse it for different sizes.
- **Section padding variants** are `is-` combos: `padding-section-large is-no-bottom`, `padding-section-large is-no-top`.
- **Never** use shorthand utility names like `pt-10`, or classes that bake spacing into a custom name like `footer-links-margin-top`. Use spacing wrappers or the Client-First padding/margin utilities instead.
- Custom classes should follow `folder_element` (`tools_info-card`, `nav_dropdown-link`). Simple hyphenated names like `tool-info-card` are tolerated on existing sites, but use `folder_element` for anything new.
- **Visibility**: `hide`, `hide-tablet`, `hide-mobile-landscape`, `hide-mobile-portrait`.
- Lowercase with dashes and underscores only. No camelCase, typos or vague names like `div-block-12`.
- **Every Div Block gets a class.** No unclassed wrappers, including the inner divs Webflow adds automatically (e.g. form success/error message text → `form_message-text`). After each build step, audit the page tree for Blocks without classes and fix them before reporting done.
- **Sections are Div Blocks with the tag set to `section`** (`header` for the hero, `footer` for the footer), never Webflow's Section element.

## Footer

The Footer is a component whose root carries the `<footer>` tag, with the usual `padding-global` > `container-large` > `padding-section-*` inside it. Its link area mirrors the Navbar:

```
footer_links                      (<nav> tag; holds the link columns)
├── footer_link-column
│   ├── footer_link-heading       (link to the parent page, e.g. Capabilities overview)
│   └── footer_link × n           (the same sub-pages as the nav dropdown, same order)
└── footer_link-column
    └── footer_link-heading × n   (top-level pages without sub-pages: Resources, Company, Contact)
```

- **Column headings are links themselves**, not plain text, so the parent page is reachable from the footer.
- **Every footer link is a Webflow page link** (link mode `page`), never `#` or a typed URL. When pages are added to or removed from the nav, update the footer to match.
- **Social links** are Link Blocks (`social-link-block`) holding an icon image. Each gets an `aria-label` naming the network with its correct spelling ("LinkedIn", "YouTube", "X (Twitter)"); see Accessibility for the `role` rule. The icon image inside is decorative (empty alt), because the link's label already names it.
- Social URLs are external: set them with `target="_blank"` and `rel="noopener"`. When they come from component props, give the link props names like `LinkedIn Link` and set real default values in the component, so instances don't fall back to `#`. If the client hasn't given the URLs, ask, and list them as missing.
- The brand blurb and copyright line can be props (`Footer Text`, `Copyright Text`) with descriptive names, not `Text 1` / `Text 2`.

## Spacing

- Space elements with Client-First **spacing wrappers**: a div with a direction class plus a size class wrapping the element, e.g.
  ```html
  <div class="margin-bottom margin-small"><h1 class="heading-style-h1">…</h1></div>
  <div class="margin-top margin-medium"><div class="button-group">…</div></div>
  ```
- Vertical rhythm between sections comes from `padding-section-*`.
- Inside a custom flex or grid wrapper (e.g. a section heading group of tagline + heading + text), `gap` is fine for spacing its children.
- Don't put one-off margins on custom classes when a spacing wrapper or gap does the job.

## Components

- **Name components in Title Case** for what they are: `Navbar`, `Footer`, `Global Styles`, `Page Hero`, `Split Section`, `CTA Section`, `Capability Card`, `FAQ Section`.
- **Put components in groups:** `Sections` for whole sections, `Cards` for cards, `Effects` for effect/utility components. Global pieces (Navbar, Footer, Global Styles, Button) can stay ungrouped.
- **Give every component a one-line description** saying what it is and which props it has, e.g. "Inner-page hero with background image. Props: Eyebrow, Heading, Text."
- **Variants for different looks** (e.g. button: `Base`, `Gradient`, `White`, `Black Bg`, `Icon before`; footer: `Base`, `No Cta`; split section: `Base`, `Image Right`). Name variants for the look, not "Variant 2". When a section component has variants, expose the variant as a `Variant` prop so each instance picks its look.
- **Props:**
  - `textContent` / `richText` / `image` / `link` props for every piece of content that changes per instance.
  - Prefix prop names with the part they belong to so they read clearly in the panel: `Hero Heading`, `Hero Text`, `Card Title`, `Card Link`, `CTA Heading`.
  - Add a **tooltip** where the prop's use isn't obvious (e.g. `Hero Image` → "Background photo behind the hero text. Decorative."; `Card ID` → "Optional anchor id, e.g. compliance").
  - An `id` prop bound to the root's DOM id when instances need to be anchor targets.
  - `boolean` visibility props to switch optional parts on and off (e.g. `Tagline Visibility`, `Icon Visibility`, `Bottom Button Visibility`).
  - `string` props bound to a class for small modifiers that don't justify a variant (e.g. `Padding Class` → `is-no-bottom`, `Max width class`). The value must be an existing `is-` combo class.
  - When a component contains another component (e.g. a button inside a section), expose the inner one's props in a **prop group** named after it (`button`, `button 2`), including its `Variant`.
  - Give props descriptive names (`Card Title`, `Card Text`), not `Text 1`, `Override`.
- **Slots** for sections that hold a varying set of child components (e.g. `Section Cards` with a slot of `White Card` instances).
- A section reused on several pages becomes a component (the whole `section_[name]`), with its content as props.
- `Global Styles` is a component placed first inside `page-wrapper` on every page.
- **Inner pages copy the home page first.** Before building a section on a new page, look for a matching section, card or component on Home and reuse its structure and classes. Use an outside design (Figma, HTML, a Bolt/Lovable mock-up) only for what Home doesn't cover, and tell the user which parts came from where.
- Every card that shows an icon gets its own relevant icon; never one icon repeated across a set.

## Buttons

- Group buttons in a `button-group` (`button-group align-center` when centered).
- The button is a **component** (`button` class root, `button-inner` wrapper holding the text and optional icon image), with variants for its styles and props for `Link`, `Text`, `Button Icon` and icon visibility. Use instances of it everywhere, including inside the Navbar and inside section components; don't rebuild buttons by hand. If the site already has Button components (e.g. Primary / Secondary / Link), use those rather than new classes.
- Set button links as **page links** to the target page, not `#` or typed URLs.

## Units and breakpoints

- **rem** by default for font sizes, spacing, widths and radii (1rem = 16px).
- **vw** where the value must scale with the viewport: decorative lines, offsets, large grid gaps, occasionally fluid display text.
- `padding-global` side padding in rem (e.g. 2.5rem, stepping down to 1.25rem and 1rem on smaller breakpoints) or %, matching the site. **%** for fluid widths. px only for hairlines like 1px borders.
- Webflow's default breakpoints: desktop base, then 991px (tablet), 767px (mobile landscape) and 479px (mobile portrait). Design desktop-first and only override what changes. Heading sizes and `padding-section-*` step down at each breakpoint.

## Animations

**All animation is built with native GSAP Interactions (the Interactions panel), created through `data_interactions_tool`.** This covers scroll reveals, marquees and other loops, hero load sequences, navbar changes, hover sequences, split-text and scroll-scrubbed motion. **Custom code (CSS `@keyframes`/transitions in embeds or head code, GSAP or IntersectionObserver scripts) is an exception, used only when the user asks for it separately.** Reviewers score Webflow experience and reward "advanced Webflow features", and native Interactions stay editable by the client in the panel.

Why native: Interactions only play in Preview and on the published site, never on the Designer canvas. An infinite CSS animation in a Global Styles embed runs on the canvas and makes the Designer lag while scrolling (measured on Ember: style recalc 87ms → 0, main-thread work −34% once removed). **Never put `@keyframes`, infinite animations or `scroll-behavior: smooth` in an embed.**

The only CSS motion allowed without asking: simple state changes set in the Style panel (hover/focus states with a `transition` on the class), e.g. a button background colour on hover. Anything where one element's hover moves another element is a `wf:hover` Interaction.

### Naming and housekeeping

- Name each Interaction `Area – what it does` (e.g. `Marquee – logos loop`, `Reveal – fade up`, `Reveal – stats stagger`, `Navbar – scroll background`), never `New Interaction 3`.
- Scope it to the pages that use it (`{type:"pages"}`), or `site` when it is attribute-driven and reusable, or `component` for interactions inside a component.
- Add `conditionalPlayback: [{type:"prefers-reduced-motion", behavior:"skip-to-end"}]` on reveals (content ends visible) and `behavior:"dont-animate"` on loops.
- Delete every unused Interaction before publishing.

### Recipes (proven on Ember)

**Scroll reveal, attribute-driven (reusable site-wide):** elements carry the `fade-up` attribute (other attributes such as `fade-in`, `left-in`, `scale-in` get their own Interaction the same way).
- Trigger: `wf:scroll` with target `{extensionKey:"wf:attribute", value:"fade-up"}`, `scrollTriggerConfig: {start:"top 85%", end:"bottom top", enter:"play", leave:"none", enterBack:"none", leaveBack:"none"}`.
- Action target `{extensionKey:"wf:trigger-only", value:""}` so each element animates on its own.
- `timing: {duration: 0.7, ease: 8}` (8 = power3.out), `properties: {"wf:transform": {opacity:["0%","100%"], y:[40,0]}}` (FromTo, so the start value is explicit).

**Staggered group (cards, steps, stats):** trigger `wf:scroll` on the grid class (e.g. `process_grid`), action targets the item class (e.g. `process_item`) with `timing.stagger: {each: 0.08–0.1, from:"start"}`. Remove the reveal attribute from those items so they don't animate twice.

**Marquee loop:** duplicate the logo set inside the track. Trigger `wf:load` (no target), action on the track class: `properties: {"wf:transform": {xPercent:[0,-50]}}`, `timing: {duration: 30–40, ease: 0, repeat: -1}`. The fade edges are a static `mask-image` on the marquee wrapper (allowed in the embed, it doesn't animate).

**Navbar on scroll:** `wf:scroll` on the navbar, `start:"top top"`, `end:"top+=120 top"`, `scrub: 0.4`, animating `wf:style` `backgroundColor`/`borderColor` from transparent to the solid colour.

**Hero load sequence:** one `wf:load` Interaction with staggered FromTo actions (badge, heading words via `splitText: {type:"words"}`, text, buttons). Keep the LCP element (hero heading or image) visible or very short (≤0.4s), and never hide the hero image.

### API facts that bite

- `timing.ease` is a preset index, not a string (0 linear, 2 power1.out, 5 power2.out, 8 power3.out, 26 expo.out). A bare `duration` number is seconds.
- Opacity lives under `wf:transform`, never `wf:style`. Use `[from, to]` arrays; let `tt` be inferred.
- Initial Appearance is panel-only. Always send an explicit start value (FromTo) so reveals work without it.
- `splitText` sits on the action, not inside `timing`. Unknown keys are dropped silently, so read the response to confirm a field stuck.
- A successful create doesn't prove it plays: publish and check (e.g. puppeteer: computed opacity before/after scrolling, track transform changing over time).

### Restraint and accessibility

**Keep reveals restrained.** "Overused or distracting animations" is a listed reason for partner rejection.

- Reveal only where motion helps someone read the page: key headings, card groups, feature images. Don't animate every element in every section.
- Use at most one reveal style per section, and don't stack blur, scale and movement on text.
- Don't put reveals on the hero heading or hero image (LCP elements).
- Animate only transforms and opacity (and colours), never layout properties like `width`, `height`, `top` or `margin`.

### Non-animation scripts

Behaviour that isn't motion may still need a small script, e.g. the FAQ pattern: `data-faq-question` / `data-faq-answer` on CMS items, a footer script that builds accessible accordion buttons and injects `FAQPage` JSON-LD. Prefer a native element (Webflow dropdown, tabs, slider) when one fits.

### 3D and WebGL (custom code)

Three.js scenes can't be built with native Interactions, so 3D is custom code: build it only when the user asks for it. Native Interactions still handle the rest of the page's motion, and the Designer-lag rule above still applies (no infinite CSS animation in embeds). Learned from two hand-built portfolios with smooth WebGL (Hasan Zafar's and Faaiz Hussain's). Apply the same rules inside Webflow.

**Where it lives in Webflow**
- The canvas goes in a classed div placed in the Designer (e.g. `hero_canvas`, `work_stage`), usually `position: absolute; inset: 0` behind the section content, with `pointer-events: none` unless the scene is interactive. The script creates the `<canvas>` inside it or uses one already there; never style it by ID.
- Real content stays in the HTML: headings, text and links are Webflow elements, never drawn only in the canvas. If a 3D card links somewhere, the same link exists as a normal HTML link. The canvas gets `aria-hidden="true"`.
- Load libraries as **ES modules from jsDelivr with pinned versions**, through an import map in the page or site **Head** code (it must come before the body scripts that import from it), plus `<link rel="preconnect" href="https://cdn.jsdelivr.net" crossorigin>`:
  ```html
  <script type="importmap">
  { "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.170.0/build/three.module.min.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.170.0/examples/jsm/",
    "gsap": "https://cdn.jsdelivr.net/npm/gsap@3.13.0/index.js",
    "gsap/": "https://cdn.jsdelivr.net/npm/gsap@3.13.0/"
  } }
  </script>
  ```
  Never use `latest` or an unpinned URL. Don't use the old global builds (`three.min.js` r128 and `examples/js/`); they are deprecated. If the site already loads GSAP through Webflow's own GSAP setting, don't load a second copy.
- **All scene code goes in Webflow's body code** (Custom code → "Before </body> tag"), as `<script type="module">` blocks. Don't host scene code on GitHub or another server. Only the libraries themselves come from jsDelivr.
  - Code for one page goes in that **page's** body code (Page settings). Code shared by several pages, such as Lenis set-up or the shared loop, goes in the **site's** body code (Site settings).
  - Keep one clearly commented `<script type="module">` block per scene (`/* Hero: 3D logo */`), so each scene can be found and edited on its own.
  - **Size limit: 50,000 characters per box.** That applies to the site Head, site Footer, page Head and page body code, and to *each* Code Embed element separately. Check the size before pasting.
  - **When a page's code is too big, split it across Code Embeds** (tested in a real browser; each rule below breaks the code if ignored):
    - Split only **between whole pieces**: whole scenes, whole functions, whole statements. Never cut a function, object or block in half; both halves then fail with syntax errors and nothing in either runs.
    - Each embed holds its own complete `<script type="module">`. Modules don't share variables, so the pieces talk through one namespace object: the first sets `window.App = window.App || {}`, the others read and add to `App` (e.g. `App.renderer`, `App.onFrame`).
    - Order matters: modules run in page order, after the page is built. Put the shared set-up (Lenis, the loop, helpers) in the first embed and the scenes after it.
    - Place the embeds together at the end of `page-wrapper`, after the Footer, in a classed wrapper div (`page-code`) set to `display: none`. Never put them inside a component, or the code runs once per instance.
    - Avoid plain (non-module) scripts in embeds. If one is needed, it runs where it sits and can't see elements further down the page, so wrap its work in `DOMContentLoaded`.
    - The import map stays in the Head code, once, above every module.
    - Embed scripts don't run on the Designer canvas, so test on the published `.webflow.io` page.
  - Keep a readable copy of every block in the project files, because Webflow keeps no history of custom code.

**Start-up**
- Wrap set-up in `try { init(); } catch (e) { console.warn(...) }`. If WebGL is missing or fails, the section still works without it (static image or plain content), and nothing else on the page breaks.
- Heavy scenes below the fold start late: after `load`, in `requestIdleCallback` (fallback `setTimeout`), or as soon as an IntersectionObserver with a large `rootMargin` (about `150% 0px`) sees the section coming. Wait for the fonts and images the scene draws with before building it.
- Call `renderer.compile(scene, camera)` once at set-up, so shaders don't compile on the first scroll and stutter.

**Renderer**
- `renderer.setPixelRatio(Math.min(devicePixelRatio, 2))`, and cap it at 1.5 on phones (or for full-screen scenes).
- `powerPreference: 'low-power'` for small decorative objects, `'high-performance'` only for full-screen scenes.
- Over the Webflow design: `alpha: true` and `renderer.setClearColor(0x000000, 0)`. As a full background: an opaque clear color matching the section's background variable.
- Size from the container, not the window: `renderer.setSize(box.clientWidth, box.clientHeight, false)` (the `false` lets CSS own the display size), update the camera's aspect, and re-run on a `ResizeObserver` or a `resize` listener.
- For objects that line up with page layout, use an OrthographicCamera where one unit is one CSS pixel.

**Render loop: only when it can be seen**
- Render only while the canvas is on screen: an IntersectionObserver sets a `visible` flag and starts or cancels the `requestAnimationFrame`. Also skip frames when `document.hidden`.
- Use one clock per page: when GSAP is loaded, drive render work from `gsap.ticker` (or one shared rAF). With Lenis, call `lenis.raf(time)` in that same loop and `lenis.on('scroll', ScrollTrigger.update)`.
- Endless CSS animations elsewhere on the page (marquees, morphing blobs) also pause off screen, via `animation-play-state: paused` from an IntersectionObserver.

**Motion with GSAP**
- GSAP animates the Three.js objects and uniforms directly (`gsap.to(mesh.rotation, …)`, `gsap.to(uniforms.uProgress, { value: 1 })`), and ScrollTrigger drives scroll scenes (`scrub`, `pin`, `snap`, `invalidateOnRefresh: true`). Call `ScrollTrigger.refresh()` after `load` and after the loader finishes.
- Pointer-follow (tilt, look-at, lean) eases toward the target every frame (`cur += (aim - cur) * .06`) and only runs on `(hover: hover) and (pointer: fine)` devices.
- Webflow Interactions and custom GSAP never animate the same element.

**Phones**
- Lighter scenes below 760px: fewer geometry segments (e.g. 64 instead of 96), fewer particles (e.g. 900 instead of 2200), and no post-processing (bloom only on desktop).
- Re-frame for tall screens: a wider camera FOV and objects moved so they don't cover text or faces. Check the result at 390px wide.

**Reduced motion**
- Under `prefers-reduced-motion: reduce`, render **one still frame of the finished state** and start no loop, scroll scrub or pointer motion.
- Hidden start states are set only by script (add a class like `motion` to `<html>` when motion is allowed), with a timeout that shows everything if the script never runs.

**Testing**
- Test every scene in a real browser: check frame times and long tasks as well as screenshots, on desktop and a throttled phone profile. Use the parallax-threejs tools when they are available (`memcheck` for undisposed geometries and textures, `ship-check` for Lighthouse and Core Web Vitals).
- When a scene is removed or rebuilt, `dispose()` its geometries, materials, textures and render targets.

## Forms and sliders

- Use **native Webflow forms**, with the success and error states styled. Don't use third-party form services unless the user asks.
- Prefer the native Webflow slider; reach for a library only when the design needs it.

## Performance

### Fonts: preload first

1. Find the font files the site actually uses: inspect the published site's CSS (the `@font-face` rules in the Webflow stylesheet, or the Network tab filtered to fonts) and note each `.woff2` URL.
2. Preload only the fonts used in the first viewport (usually 2–4 files: body regular, heading weight, maybe one more) in **Site settings → Custom code → Head**, as the first lines:
   ```html
   <link rel="preload" href="https://cdn.prod.website-files.com/<site-id>/<file>_Satoshi-Regular.woff2" as="font" type="font/woff2" crossorigin>
   <link rel="preload" href="https://cdn.prod.website-files.com/<site-id>/<file>_Satoshi-Bold.woff2" as="font" type="font/woff2" crossorigin>
   ```
   `crossorigin` is required even for same-CDN fonts, or the browser downloads the file twice.
3. Uploaded fonts use `font-display: swap`. Prefer `.woff2` uploads over Google Fonts / `webfont.js`, which block rendering.
4. If the font URLs aren't available yet (fonts not uploaded or site not published), ask the user for them instead of guessing.

### Images

- Images in the **first viewport** (hero, logo, anything visible on load without scrolling) are set to **Load: Eager**. The main hero image / LCP image also gets `fetchpriority="high"`.
- Everything below the fold stays **Load: Lazy**.
- Images have width and height set so layout doesn't shift; use WebP/AVIF.
- If you can't tell what's in the first viewport on every breakpoint, ask.

### Prerender

Use the **Speculation Rules API** (not the deprecated `<link rel="prerender">`). Put it in the page's head code (or site-wide head code when the navbar links are the same everywhere):

```html
<script type="speculationrules">
{
  "prerender": [
    { "source": "list", "urls": ["/pricing", "/contact"], "eagerness": "eager" },
    { "source": "document",
      "where": { "and": [
        { "href_matches": "/*" },
        { "not": { "href_matches": ["/*\\?*", "/*#*"] } }
      ]},
      "eagerness": "moderate" }
  ]
}
</script>
```

- The `list` rule holds the **internal** links visible in the first viewport (navbar links and hero CTAs), prerendered right away.
- The `document` rule prerenders any other internal link when the visitor hovers over it.
- Never prerender external URLs, `mailto:`, `tel:`, `#` anchors or the current page, and don't list the same URL twice.
- Browsers without support simply ignore the script.

### Scripts

- Webflow's own jQuery and `webflow.js` are injected by Webflow; leave them alone.
- **Necessary scripts** that inline code depends on immediately (GSAP, ScrollTrigger and their plugins) load normally, before the code that uses them.
- **Everything else** gets `async` or `defer`:
  - `async` for independent scripts: analytics (GA4/gtag, Ahrefs, Clarity), tracking pixels.
  - `defer` for scripts that need the DOM or must keep their order: widgets, sliders, embeds, chat tools.
- Put scripts before `</body>` unless a vendor requires `<head>`.
- Use `preconnect` for third-party origins the page loads from early.

### Minify scripts and styles

- Turn on Webflow's minify settings for HTML, CSS and JS in **Site settings → Publishing**.
- Those settings don't touch code pasted into custom-code areas. Before launch, give the user a minified copy of every custom script and style block, and keep a readable source copy for the user.

## SEO and site settings

- Every page gets an SEO title, a meta description, an Open Graph title, description and image, and a slug.
- CMS template pages get these filled automatically from CMS fields.
- Every site has a favicon (32×32) and a webclip icon (256×256), and a designed 404 page built from the site's components.
- Turn off search indexing for the `.webflow.io` subdomain in **Site settings → SEO**.
- If any of this content is missing, ask the user for it instead of guessing.

## Accessibility

### Attributes

Follow the pattern from the reference sites:

- **Links whose content is an image or icon** (logo, social icons, image cards, icon buttons) get an `aria-label` naming the destination (`aria-label="Instagram"`, `aria-label="<Brand name>"` on the logo). Don't add `role="link"`: an `<a href>` is already a link, so the extra role does nothing. Plain text links don't need an `aria-label`.
- Decorative icons and SVG embeds inside links or buttons get `aria-hidden="true"`.
- Toggles (FAQ items, dropdowns, flip cards) get `aria-expanded` and update it on toggle; content that changes dynamically gets `aria-live="polite"`.
- Groups that need a name use `role="group"` + `aria-label` or `aria-labelledby`.
- Links that open a new tab: `target="_blank"` with `rel="noopener"`.
- Only real elements get roles: a clickable thing that goes somewhere is an `<a href>`, not a `<div role="link">`. A `div` with `role="link"` and no href is not keyboard-accessible.

### Keyboard and focus

- Every link, button, form field and toggle shows a visible `:focus-visible` style. Use the `focus state` system color, and never remove the browser outline without a replacement.
- Check that every interactive element can be reached and used with Tab, Enter, Space and Esc, including menus, dropdowns, the FAQ accordion and modals.

### Raise an alarm, don't ignore

If you find an accessibility problem, **stop and report it** to the user. Don't silently ignore it, and don't silently "fix" brand decisions such as colors. Report:

- **What**: e.g. "Text Color / text-grey #686f80 on background #071b27".
- **Measured vs required**: contrast ratio against WCAG AA: 4.5:1 for normal text, 3:1 for large text (24px+, or 18.66px+ bold) and for UI components/borders.
- **Where it's used**: classes, components, pages.
- **Suggested fix**: e.g. the nearest shade that passes.

Check contrast every time you create or apply a text/background color pair. Raise the same kind of alarm for missing alt text, skipped heading levels, links or buttons without an accessible name, and interactive elements that aren't keyboard-reachable.

## Rules

- **No ID-based styling.** Style only through classes. IDs are for anchor links and script hooks only.
- No inline styles on elements. Site-wide CSS goes in the `global-styles` embeds or site head code.
- Use semantic tags: `<main>`, `<section>`, `<nav>`, `<header>`, `<footer>`.
- Every image gets meaningful alt text, or is marked decorative.
- Repeated content (services, team, blog, testimonials) comes from CMS collections where it makes sense.

## Safety

- Sites the user connects as references are **read-only**. Inspect them to learn patterns; never change, fix or publish anything on them unless the user explicitly asks for that specific change.
- Spell every class, component, prop and variant name correctly. Never copy typos from existing sites into new work.

- Through the Webflow MCP, custom attributes with empty values are dropped, and some names (e.g. `bg`, `left`) are stripped by the data API. Give attributes a value (`left="true"`; selectors like `[left]` still match) and verify them after writing; if they still don't persist, set them with the Designer connected or ask the user to add them.
- When inserting HTML through the MCP, classes are only applied if the style already exists. Create every new class first (even with a single property), then insert the HTML. Verify links became real link settings (not a loose `href` attribute) and set DOM IDs with the DOM id setting, not an `id` attribute.
- Form input placeholders can't be set through the MCP; list them for the user to add in the Designer.
- **Publishing:** publish only to the `.webflow.io` subdomain during the build (no custom domains) unless the user explicitly asks for a custom-domain publish. Partner portfolio sites must end up live on the client's own domain, so remind the user of that when the build is finished.
- Ask before deleting pages, elements, classes, variables or CMS items, or renaming anything already in use.
- On an existing site, describe the planned change (which classes and elements are affected) before making large structural edits.
- After a build step, summarise what you created: new classes, variables and components, and where they're used.

## Pre-submission QA checklist

Run this before calling a site finished, and report the results to the user:

- **Class names:** no unclassed divs, no `-copy` or `-2` duplicates, no combo deeper than two levels.
- **Navbar, footer and links:** Navbar instance sits in the page's position wrapper on every page; all nav, footer and button links are page links (no `#`); social links have real URLs, an `aria-label` and open in a new tab; mobile and desktop CTAs show at the right breakpoints; dropdown works with the keyboard.
- **Interactions:** all motion built as native GSAP Interactions (no animation custom code unless the user asked), none unused, all named for what they do, reduced-motion playback set.
- **Animations:** reveals used sparingly, at most one reveal style per section. No `@keyframes`, infinite animations or `scroll-behavior` in embeds (they run on the Designer canvas).
- **3D scenes (if any):** pinned library versions, render only while on screen, pixel ratio capped, lighter on phones, still frame under reduced motion, page works with WebGL off, frame times checked in a real browser.
- **Headings:** one H1 per page, no skipped levels.
- **Breakpoints:** check all four (desktop, 991, 767, 479) for overflow and broken visual hierarchy.
- **PageSpeed Insights:** run it on mobile and desktop and report the Performance, Accessibility, Best Practices and SEO scores.
- **Content:** spelling and grammar checked, no placeholder text, no broken links, all images WebP/AVIF at the right size.
- **Page settings:** SEO and Open Graph settings, favicon, webclip, 404 page and `.webflow.io` indexing turned off (see "SEO and site settings").
- **MCP gaps:** give the user the list of things the MCP couldn't set (form placeholders, any dropped attributes) to finish in the Designer.
