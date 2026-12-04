# site.css: look and layout

`site/assets/site.css` is the single stylesheet behind every page: the two start pages, the two 404 pages and the four legal pages. It has no preprocessor, no framework and no build step, so the file you read is exactly what the browser receives. This chapter goes through it from top to bottom, rule by rule, and explains for each declaration what it does, which mechanism makes it work and what would break without it.

Figures marked "measured" come from Chromium. Pixel values in brackets assume the browser default of 16px for 1rem.

---

## File header

```css
/* peterstieg.com · Admiring complexity. Loving simplicity. */
```

- Everything between `/*` and `*/` is a comment. The browser skips it, but it is still downloaded, so anyone who opens the file reads the line. The page itself does not show it.

## Fonts: @font-face

```css
@font-face {
  font-family: "Atkinson Hyperlegible";
  src: url("fonts/atkinson-hyperlegible-latin-400-normal.woff2") format("woff2");
  font-weight: 400; font-style: normal; font-display: swap;
}
@font-face {
  font-family: "Atkinson Hyperlegible";
  src: url("fonts/atkinson-hyperlegible-latin-400-italic.woff2") format("woff2");
  font-weight: 400; font-style: italic; font-display: swap;
}
@font-face {
  font-family: "Atkinson Hyperlegible";
  src: url("fonts/atkinson-hyperlegible-latin-700-normal.woff2") format("woff2");
  font-weight: 700; font-style: normal; font-display: swap;
}
@font-face {                                          /* the torch's code and the keys card – loaded on first use */
  font-family: "Atkinson Hyperlegible Mono";
  src: url("fonts/atkinson-hyperlegible-mono-latin-400-normal.woff2") format("woff2");
  font-weight: 400; font-style: normal; font-display: swap;
}
```

`@font-face` styles nothing. It registers a font face – "if text asks for this family at this weight and style, here is the file" – and the `font-family` declaration on `body` later puts the family to use. The lines inside are descriptors that describe the file, not properties applied to elements.

- `font-family: "Atkinson Hyperlegible";` – the family name the rest of the CSS refers to. All three blocks register the same name, so the browser sees one family with three faces.
- `src: url(...) format("woff2");` – where the file lives. A relative URL inside a stylesheet resolves against the stylesheet's own location, so `fonts/…` means `site/assets/fonts/…` on every page, including `de/index.html`. `format("woff2")` names the format up front; a browser that cannot decode it skips the source without downloading it. WOFF2 is a compressed font container; each file here is about 17–18 KB.
- `latin` in the file names marks a subset: each file holds only 220 characters – Latin letters, digits, punctuation, € · × – and a few more. That keeps the files small. It also means that characters outside the subset – arrows, box-drawing lines, superscript digits – are missing. Three later sections (P⁴, the #JobAlert tree, the drawn arrows), the ↓ in the ledger and the ↗ after links that leave the site exist because of this.
- `font-weight: 400; font-style: normal;` – this file is the regular upright face. When an element asks for `font-weight: 700`, the browser's font matching picks the block that declares 700; for `font-style: italic`, the italic block.
- `font-display: swap;` – what happens while the file is still downloading. `swap` renders text straight away in the next font of the stack (see `body`) and replaces it when the web font arrives. Trade-off: text is readable from the first frame instead of invisible, but the swap can re-wrap lines, because the fallback font has different widths. The project softens this on both ends: `index.html` preloads the 400 and 700 upright files with `<link rel="preload">`, so they are requested before the stylesheet is even parsed, and `site.js` measures the docking positions only after `document.fonts.ready`, because positions measured in the fallback font would be wrong after the swap.

**Why italic and bold need their own files.** A font file contains one design. Bold is not the regular drawn thicker, and a true italic has its own letterforms. If no matching face is registered, the browser synthesizes one: fake bold smears the regular outlines, fake italic slants the upright letters. With real faces registered, nothing is faked. Browsers download a face only when text on the page actually uses it – the italic file is fetched because `.pos` and `.ety i` set italic. There is no bold-italic file; the site never combines the two.

**The monospace face.** The fourth block registers a second family, Atkinson Hyperlegible Mono, regular only, 10 KB. Code is set in it: the torch's boxes and the keys card (see Torch). Nothing on the page asks for it until one of them appears, so a visitor who never switches the torch on never downloads it – registering a face costs nothing, using it does. The forward page on peterstieg.github.io uses the same family (chapter 5).

**The license file.** Atkinson Hyperlegible is published by the Braille Institute of America under the SIL Open Font License 1.1. Self-hosting means redistributing the font files, which the OFL allows as long as the copyright notice and the license travel with them; `assets/fonts/OFL.txt` takes care of that; the monospace family has its own copyright line and travels with `OFL-mono.txt`. The OFL also permits embedding in web pages and forbids selling the fonts on their own. Self-hosting has a second effect: no request goes to a third-party font service, which keeps the site's no-tracking promise.

## Design tokens and the theme system

### Cascade and specificity, briefly

The theme system depends on how the browser decides between competing rules, so this comes first. When several rules set the same property on the same element, the browser picks one winner. It compares, in this order: origin and importance (browser defaults versus site styles, `!important`), then **specificity**, then **source order** – the later rule wins only when specificity ties.

Specificity counts the parts of a selector in three columns, written (a,b,c): a = ID selectors, b = classes, attribute selectors and pseudo-classes, c = element names and pseudo-elements. The columns are compared from the left; the first one that differs decides.

| Selector | (a,b,c) |
|---|---|
| `html` | (0,0,1) |
| `:root` | (0,1,0) |
| `:root[data-theme="dark"]` | (0,2,0) |
| `:root:not([data-theme="light"])` | (0,2,0) – `:not()` counts as its argument |
| `.hw` | (0,1,0) |
| `:where(.body) p` | (0,0,1) – `:where()` counts as nothing |
| `.js .top.dock .home` | (0,4,0) |

Media queries and `@supports` add nothing to specificity; they only decide whether the rules inside take part at all. Inline styles (`style="…"`, which `site.js` writes) beat every stylesheet selector – unless the stylesheet declaration is marked `!important`, which the print rules use.

### Light values on :root

```css
:root {
  --paper: #F7F6F3;
  --ink: #1A1C1E;
  --muted: #565B60;
  --line: #DCDAD4;
  --accent: #7A1A2C;
  --accent-soft: #E8C3CA;
  --bar: #C4C6C9;
  --bar-lit: #6E7378;
  --lit: #FFFFFF;                                     /* the paper under the torch's light */
  color-scheme: light dark;                         /* the browser's own surfaces (scrollbars, canvas) follow the system */
}
:root[data-theme="light"] { color-scheme: light; }  /* a pick pins them */
```

- `:root` – matches the root element of the document, `<html>`. Same element as the selector `html`, but as a pseudo-class it weighs (0,1,0) instead of (0,0,1).
- `--paper`, `--ink`, … – **custom properties**. Any name that starts with two hyphens is one. They do nothing on their own; other declarations read them with `var(--name)`. Two mechanisms make them the right tool for themes:
  - They **inherit**. A value set on `<html>` is visible on every element below it, unless an element sets its own.
  - `var()` is resolved **per element, at computed-value time**. When `--paper` changes on `<html>`, every `var(--paper)` in the page picks up the new value in the same frame. No other rule needs to know that themes exist.
- The roles:
  - `--paper` – page background, a warm off-white.
  - `--ink` – body text, near-black with a cool tint. Not pure #000, which glares on a bright screen.
  - `--muted` – secondary text: dates, labels, descriptions.
  - `--line` – hairlines: borders, link underlines, pill outlines.
  - `--accent` – the bordeaux: prompt caret, cursor block, focus ring, hover underline, footnote numbers.
  - `--accent-soft` – the text-selection highlight.
  - `--bar`, `--bar-lit` – minimap bars, normal and highlighted.
  - `--lit` – the paper where the torch's light falls: white on the light page, a lighter grey (#25282C) on the dark one. A light makes the paper brighter in both themes.
- `color-scheme: light dark;` – a real property, not a variable. It tells the browser which schemes the page supports, so the parts the browser draws itself match: the default canvas color, scrollbars, form controls and system colors. With both, the browser picks the system's scheme – as long as no theme is picked, that is the scheme the page shows too. The media block below sets `dark` on a dark system anyway; the base value states the support where a reader looks first, and it says what the `<meta name="color-scheme">` in the HTML says (until 17.11.2026 it read `light`).
- `:root[data-theme="light"] { color-scheme: light; }` – with `light dark` as the base, a light pick on a dark system would get dark scrollbars under a light page. This rule pins the browser's parts to light. (0,2,0) beats `:root`. A pick of dark needs no rule of its own: both dark blocks below set `color-scheme: dark`. The `<meta name="color-scheme">` in the HTML says the same before the stylesheet has arrived ([chapter 2](02-html.md)).

Below this point the stylesheet contains no hex color at all – every color is a `var()` or `transparent`, and in high-contrast mode a system colour (see High contrast). That is why three small blocks are enough to re-theme the whole site.

### Dark by system preference

```css
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --paper: #181A1C;
    --ink: #F5F4F2;
    --muted: #A3A8AD;
    --line: #2F3337;
    --accent: #C98593;
    --accent-soft: #4E0E1B;
    --bar: #3A3F44;
    --bar-lit: #8E949A;
    --lit: #25282C;
    color-scheme: dark;
  }
}
```

- `@media (prefers-color-scheme: dark)` – a media feature for a user preference: true when the operating system or browser is set to a dark appearance. While it is false, the rules inside are ignored. When the visitor flips the OS setting, the page follows live.
- `:root:not([data-theme="light"])` – the root element, unless it carries `data-theme="light"`. The `:not()` is what lets an explicit light choice beat a dark OS.
- The nine values: dark paper, light ink, a lighter accent. `color-scheme: dark` switches scrollbars and other browser-drawn parts to dark.

### Dark by explicit choice

```css
:root[data-theme="dark"] {
  --paper: #181A1C;
  --ink: #F5F4F2;
  --muted: #A3A8AD;
  --line: #2F3337;
  --accent: #C98593;
  --accent-soft: #4E0E1B;
  --bar: #3A3F44;
  --bar-lit: #8E949A;
  --lit: #25282C;
  color-scheme: dark;
}
```

- `:root[data-theme="dark"]` – the root element with the attribute `data-theme="dark"`, whatever the OS says. Its (0,2,0) beats the bare `:root` (0,1,0), so these values replace the light defaults. Specificity decides on its own here; the rule would win even if it stood at the top of the file.

Where the attribute comes from: every page has a one-line script in `<head>` that reads `localStorage.theme` and sets `data-theme` on `<html>` before the first paint, so a returning visitor never sees a flash of the wrong theme. The two theme buttons set it on click, and a click on the pressed one removes it again ([chapter 4](04-js.md)). No attribute means "follow the system".

### The three states

| `data-theme` on `<html>` | OS set to light | OS set to dark |
|---|---|---|
| none – system | `:root` → light | media block → dark |
| `light` | `:root` → light | `:root` → light; the media block is excluded by `:not()` |
| `dark` | `:root[data-theme="dark"]` → dark | both dark rules match, with identical values |

`color-scheme` follows the same three states: `light dark` with no pick, so the browser's parts follow the system; `light` with a light pick, from `:root[data-theme="light"]`; `dark` with a dark pick.

### Why the dark values appear twice

The two reasons for dark – "the OS prefers dark" and "the visitor chose dark" – are different kinds of condition. The first is a media condition about the environment; the second is a selector about the document. CSS cannot join a media condition and a selector with OR in one rule, so the same values are written once under each condition. The price: both copies must be edited together.

The `:not([data-theme="light"])` saves a third copy. With a plain `:root` inside the media query, a dark OS would always beat the light defaults (same specificity, later in the file), and an explicit light choice would need yet another block repeating all light values under `:root[data-theme="light"]`.

### The contrast behind the values

WCAG contrast ratios computed from the token values. For reference, level AA asks for 4.5:1 for body text and 3:1 for large text, focus indicators and UI parts.

| Token | Light | vs `--paper` | Dark | vs `--paper` |
|---|---|---|---|---|
| `--ink` | #1A1C1E | 15.8:1 | #F5F4F2 | 15.9:1 |
| `--muted` | #565B60 | 6.4:1 | #A3A8AD | 7.3:1 |
| `--accent` | #7A1A2C | 9.7:1 | #C98593 | 6.0:1 |
| `--bar-lit` | #6E7378 | 4.4:1 | #8E949A | 5.7:1 |
| `--bar` | #C4C6C9 | 1.6:1 | #3A3F44 | 1.6:1 |
| `--line` | #DCDAD4 | 1.3:1 | #2F3337 | 1.4:1 |
| `--ink` on `--accent-soft` | #E8C3CA | 10.7:1 | #4E0E1B | 13.6:1 |

- Each role keeps about the same contrast in both themes: ink near 16:1, muted text well above 4.5:1. The dark theme is a re-tuning, not an inversion.
- All four accent values share one hue, about 348° – bordeaux – and differ only in lightness and saturation. The dark bordeaux #7A1A2C on near-black paper would almost disappear, so dark mode lightens it to a dusty rose. `--accent-soft` swaps roles: pale pink behind dark ink in light mode, deep wine behind light ink in dark mode.
- `--line` and `--bar` are faint on purpose. Hairlines and inactive minimap bars carry no information of their own.
- The neutrals are not pure grey. Light paper and light ink lean warm; the dark paper, the dark ink and both muted greys lean cool blue-grey, all with very low saturation.

## Base: box model, html, body

```css
*, *::before, *::after { box-sizing: border-box; }
```

- `*` – the universal selector: every element. Pseudo-elements are not elements, so `*::before, *::after` adds the generated boxes (the tree lines use them).
- `box-sizing: border-box` – `width` and `height` include padding and border. With the default `content-box`, padding and border are added on top: the jump control `.jump` would be 2.75rem plus 2px of border wide, and `.wrap`'s 70rem maximum would grow by its side padding. With `border-box`, the size you write is the size you get.
- `*` has specificity (0,0,0), so any other rule can override this.

```css
html { -webkit-text-size-adjust: 100%; text-size-adjust: 100%; scroll-padding-top: 4.5rem; }
@media (prefers-reduced-motion: no-preference) { html { scroll-behavior: smooth; } }
```

- `-webkit-text-size-adjust: 100%; text-size-adjust: 100%;` – some mobile browsers, Safari on iOS in particular, enlarge text on their own, for example after rotating to landscape. `100%` switches that off, because the site's sizes are already designed for small screens. Pinch-zoom is unaffected. The prefixed name is the one iOS Safari has relied on for years; the standard name covers the others.
- `scroll-padding-top: 4.5rem;` – when the browser scrolls to an anchor target (`#profile`, a footnote, the skip-link target `#main`), it aligns the target with the top edge of the viewport – exactly where the sticky header sits, so the heading would end up underneath it. Scroll padding on the scroll container (for the page, that is `html`) moves this alignment line down: targets land 4.5rem (72px) below the top. The header is 3.5rem plus a 1px border (57px, measured), which leaves about 15px of air. Remove the declaration and every in-page link hides its heading behind the header. Phones use a smaller value, 3.5rem, because there the section heading itself sticks under the header (see Sections).
- `@media (prefers-reduced-motion: no-preference)` – true when the visitor has not asked the OS to reduce motion. Large animated movements can cause dizziness or nausea for people with vestibular disorders; the OS setting exists for them.
- `scroll-behavior: smooth;` – anchor jumps glide instead of jumping. Because the rule sits behind `no-preference`, the instant jump is the default: visitors who asked for less motion, and browsers that don't know the media feature, get no animation.

```css
body {
  margin: 0;
  background: var(--paper);
  color: var(--ink);
  font-family: "Atkinson Hyperlegible", system-ui, -apple-system, "Segoe UI", sans-serif;
  font-size: 1.125rem;
  line-height: 1.55;
  font-kerning: normal;
}
```

- `margin: 0;` – removes the browser's default 8px around the page.
- `background: var(--paper);` – the page color. A background on `body` (with none on `html`) is propagated to the canvas, so it fills the whole viewport, including the overscroll area.
- `color: var(--ink);` – the text color. `color` inherits, so every element that doesn't set its own gets ink.
- `font-family: …` – a fallback stack. For each character, the browser uses the first font in the list that is available and contains it: Atkinson; `system-ui`, the operating system's interface font; `-apple-system`, older Safari's name for the same; `"Segoe UI"`, the Windows interface font, for browsers that predate `system-ui`; `sans-serif`, the generic last resort. The fallbacks show during the font swap and for characters missing from the Latin subset.
- `font-size: 1.125rem;` – 18px at default settings. **rem** is relative to the root element's font size. This site never sets one, so 1rem is the browser default – 16px unless the visitor changed it. Someone who raises the default to 20px gets 22.5px body text. **em**, used further down, is relative to the element's own font size (inside `font-size` itself: the parent's). The rule of thumb in this file: rem for sizes that should follow the visitor's setting, em for details that should scale with the text they belong to.
- `line-height: 1.55;` – unitless on purpose. A unitless line height is inherited as the factor, and each element multiplies it by its own font size: 1.55 × 18px for body text, 1.55 × 20px for a 1.25rem paragraph. With `1.55em` or `27.9px`, the computed length would be inherited instead, and every larger text below would get 27.9px lines – cramped or overlapping.
- `font-kerning: normal;` – kerning adjusts the space between specific letter pairs (AV, To, Te). Atkinson ships kerning data; the default `auto` lets the browser skip it, for example at small sizes; `normal` always applies it.

## Selection, links, focus

```css
::selection { background: var(--accent-soft); color: var(--ink); }
```

- `::selection` – a pseudo-element for the text the visitor highlights. Only a few properties work inside it (color, background color, text decoration and a few more).
- Pale bordeaux in light mode, deep wine in dark mode, with ink on top at 10.7:1 and 13.6:1.

```css
a {
  color: inherit;
  text-decoration-line: underline;
  text-decoration-color: var(--line);
  text-decoration-thickness: 1px;
  text-underline-offset: 0.22em;
}
a:hover { text-decoration-color: var(--accent); }
a:focus-visible, button:focus-visible, summary:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 3px;
  border-radius: 2px;
}
```

- `color: inherit;` – links take the color of the text around them instead of the browser's blue and purple. From here on, a link is recognized by its underline alone.
- `text-decoration-line`, `text-decoration-color`, `text-decoration-thickness` – the underline set through its longhands. Longhands let `a:hover` change only the color; the shorthand `text-decoration` would reset every part at once.
- The underline color is `--line`, about 1.3:1 against paper: deliberately quiet. Trade-off: links in running text are easy to overlook until hovered.
- `text-underline-offset: 0.22em;` – moves the underline down, clear of descenders (g, p, y). In em, so the gap scales: the 1.25rem e-mail link and a 0.95rem footer link get proportionally the same distance.
- `a:hover { text-decoration-color: var(--accent); }` – on hover only the underline color changes. (0,1,1) beats `a` (0,0,1).
- `:focus-visible` – matches an element that has focus *and* for which the browser decides a focus indicator should show: yes after keyboard navigation, usually not after a mouse click on a link or button. Plain `:focus` would also draw the ring on every click.
- `outline: 2px solid var(--accent);` – the focus ring. An outline is drawn outside the border and takes no space, so focusing never shifts the layout, which a border would. The accent reaches 9.7:1 and 6.0:1, far above the 3:1 needed for focus indicators.
- `outline-offset: 3px;` – a gap between element and ring.
- `border-radius: 2px;` – current browsers draw outlines along the border radius, so the ring gets soft corners. Side effect: it rounds the element itself too, and at (0,1,1) it beats any single-class rule. A round element therefore needs a rule of at least the same weight to stay round while focused. The jump control's ends have one: `.jump .up` and `.jump .down` weigh (0,2,0), beat (0,1,1), and keep their rounded ends under focus (see the jump control section). The theme buttons need nothing extra: `.themes button` is also (0,1,1), ties, and wins because it comes later.
- `summary` – the clickable line of a `<details>` element, used three times on each start page (the jump control's number, "Three promotions" and "Six positions"). It is focusable like a button but is neither `a` nor `button`; without its own entry it would get the browser's default ring instead of the accent one.

## Skip link and visually hidden text

```css
.skip {
  position: absolute; left: 1rem; top: -3rem;
  background: var(--ink); color: var(--paper);
  padding: 0.5rem 0.75rem; z-index: 10; text-decoration: none;
}
.skip:focus { top: 1rem; }
```

The skip link is the first focusable element on every page. Keyboard users press Tab once, then Enter, and land in `<main id="main">`, past the header.

- `position: absolute; left: 1rem; top: -3rem;` – out of the flow and above the visible area. No ancestor is positioned, so the coordinates refer to the top of the page.
- `background: var(--ink); color: var(--paper);` – inverted colors, so it stands out in both themes.
- `padding: 0.5rem 0.75rem;` – a comfortable target.
- `z-index: 10;` – above everything else (the header uses 5, the flying hero name 6).
- `text-decoration: none;` – no underline on a button-like label.
- `.skip:focus { top: 1rem; }` – when focused, the link moves into view. `:focus` rather than `:focus-visible`, because it must appear on any focus.
- Why not `display: none` until focused: an element that isn't rendered cannot receive focus at all.

```css
.sr-only {
  position: absolute; width: 1px; height: 1px; overflow: hidden;
  clip: rect(0 0 0 0); clip-path: inset(50%); white-space: nowrap;
}
```

Visually hidden, still read by screen readers. In the hero, the visible typed text `.cmd` is `aria-hidden`, because `site.js` rewrites it letter by letter; a `.sr-only` copy holds the full sentence for assistive technology. The drawn arrows use the class for their word "to" (see Drawn arrows), the ↗ for "(opens in a new tab)" (see Links that leave the site).

- `position: absolute;` – out of the flow, so it takes no space.
- `width: 1px; height: 1px;` – tiny but not zero: some screen readers skip elements without size.
- `overflow: hidden;` – content beyond the 1 × 1 box is not painted.
- `clip: rect(0 0 0 0);` – the old way to cut an absolutely positioned box down to nothing. Deprecated but still working; it stays for older browsers.
- `clip-path: inset(50%);` – the modern equivalent: every edge moves inward by half the box, which leaves a visible area of zero.
- `white-space: nowrap;` – in a 1px-wide box, text would wrap after every word, and some screen readers then read the words run together.
- The obvious alternatives fail: `display: none` and `visibility: hidden` remove the text from the accessibility tree as well; `opacity: 0` keeps its space in the layout.

## Layout frame

```css
/* ---------- frame ---------- */

.wrap {
  max-width: 70rem;
  margin-inline: auto;
  padding-inline: 1rem;
}
@media (min-width: 48rem) { .wrap { padding-inline: 2.5rem; } }
@media (min-width: 74rem) { .wrap { padding-right: 8rem; } }
```

`.wrap` is the content frame inside header, main and footer, so all three share the same edges.

- `max-width: 70rem;` – 1120px at most; with `border-box` this includes the padding.
- `margin-inline: auto;` – a logical property: left and right margin in a left-to-right language. `auto` margins on both sides split the remaining space equally, which centers the block.
- `padding-inline: 1rem;` – a 16px gutter on phones, so text never touches the screen edge.
- `@media (min-width: 48rem)` – from 768px viewport width (at default font size), the gutter grows to 2.5rem.
- **rem in media queries** refers to the browser's *initial* font size – the visitor's default setting – never to a font size set in CSS. With a 20px default, 48rem means 960px: the layout switches to the narrow version earlier, which is what larger text needs. Pixel breakpoints would ignore the setting.
- `@media (min-width: 74rem) { .wrap { padding-right: 8rem; } }` – from 1184px, the right padding grows to 8rem: a lane for the minimap, which appears from the same width. `padding-right` is the physical twin of the logical `padding-inline-end`; when both target the same side, the later declaration wins. The minimap also needs a height of at least 30rem, so on a wide but very short window the lane stays reserved while the minimap is hidden.

## Sticky header

```css
.top {
  position: sticky; top: env(safe-area-inset-top, 0px); z-index: 5;
  background: color-mix(in srgb, var(--paper) 92%, transparent);
  -webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px);
  border-bottom: 1px solid transparent;
}
.top.scrolled { border-bottom-color: var(--line); }
.top .wrap {
  display: flex; align-items: center; justify-content: space-between;
  gap: 1.5rem; min-height: 3.5rem;
}
```

- `position: sticky;` – the header stays in the normal flow (it takes its space at the top, so nothing starts underneath it), and as soon as scrolling would carry it above its `top` offset, it sticks there. It sticks only within its containing block; the header is a direct child of `body`, which spans the whole page, so it sticks all the way down. **sticky versus fixed:** a `fixed` element leaves the flow entirely and is placed relative to the viewport; the content would start underneath it and need a compensating padding.
- `top: env(safe-area-inset-top, 0px);` – the sticking offset. `env()` reads values the browser provides; `safe-area-inset-top` is the height of the notch or status-bar zone on phones; the second argument is the fallback for browsers that don't know the variable. Caveat: browsers report non-zero insets only to pages that opt into edge-to-edge drawing with `viewport-fit=cover` in the viewport meta tag. These pages don't, so the browser keeps the page inside the safe area and the value is 0. The declaration is future-proofing.
- `z-index: 5;` – sticky elements are positioned, so `z-index` applies. 5 keeps the header above the content scrolling beneath it. A positioned element with a z-index other than `auto` forms its own **stacking context** (see the docking rules).
- `background: color-mix(in srgb, var(--paper) 92%, transparent);` – mixes 92% paper with 8% nothing: the paper color at 92% opacity, in whichever theme is active. `color-mix()` works in all major browsers since 2023. There is no fallback declaration, so an older browser would show a fully transparent header.
- `-webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px);` – `filter` would blur the element itself; `backdrop-filter` blurs whatever lies *behind* it. Content scrolling under the header is blurred and shows faintly through the 8% transparency. Older Safari versions only understand the prefixed name. A backdrop filter also forms a stacking context.
- `border-bottom: 1px solid transparent;` – reserves the pixel from the start, so the line that appears later doesn't push the page down.
- `.top.scrolled { border-bottom-color: var(--line); }` – `site.js` adds `.scrolled` once the page has moved more than 8px; the hairline separates header and content. No space between two classes means both on the same element: (0,2,0). On phones, `.top.ext` takes the line away again while a section heading is stuck under the header (see Sections).
- `.top .wrap` – with a space: a `.wrap` *inside* `.top`.
  - `display: flex;` – logo and navigation become flex items in a row.
  - `align-items: center;` – vertical centering within the row.
  - `justify-content: space-between;` – logo at the left edge, navigation at the right, the free space between them.
  - `gap: 1.5rem;` – the minimum distance when space runs short.
  - `min-height: 3.5rem;` – the header height (56px). `min-height` instead of `height`, so the header can grow rather than clip if its content ever wraps.

```css
.home {
  position: relative; flex: none;
  font-weight: 700; text-decoration: none; white-space: nowrap;
  font-size: 1rem;
}
/* logo: the lockup >_ P/S, 28 px tall – its clear space (one stem, 158 of 813 units: 5.4 px) is inside the
   header's height and gaps. overflow: visible lets the wordmark reach out while it condenses (site.js). */
.home .lockup { display: block; height: 1.75rem; width: auto; overflow: visible; }
.lockup .acc { fill: var(--accent); }
.lockup .ink { fill: var(--ink); }
/* the wordmark the hero name docks into: measured, never shown – site.js draws it into the lockup instead */
.home .word { position: absolute; left: 0; top: 50%; transform: translateY(-50%); visibility: hidden; pointer-events: none; }
.home .caret { display: inline-block; color: var(--accent); margin-right: 0.45em; }
.home .name { display: inline-block; text-transform: uppercase; letter-spacing: 0.055em; }
```

`.home` is the header logo – the lockup `>_ P/S`, a link to the top – plus the invisible wordmark `>_ PETER STIEG` that the hero name docks into.

- `position: relative;` – makes `.home` the reference box for the absolutely positioned wordmark inside it.
- `flex: none;` – the logo never shrinks, however tight the header gets. Without it a flex item may be squeezed below its content width.
- `font-weight: 700; text-decoration: none;` – bold, no underline.
- `white-space: nowrap;` – caret and name always on one line. `site.js` needs the docking target to be a single line box; if it wrapped, the script would fall back to a plain swap without the flight.
- `font-size: 1rem;` – a fixed 16px base for the wordmark, independent of the body's 18px.
- `.home .lockup` – the SVG.
  - `display: block` – an inline SVG sits on the text baseline like a letter and leaves a gap below it for descenders. As a block it is exactly as tall as its height.
  - `height: 1.75rem` – 28 px. `width: auto` follows from the `viewBox` ratio: 28 × 1971 / 813 = 67.9 px (measured). The lockup's minimum is 24 px; at 28 px its three gaps are 1.7 px wide and stay sharp on ordinary screens too.
  - **Clear space:** the design asks for one stem – 158 of 813 units, 5.4 px at this size – on every side. The 56 px header leaves 14 px above and below, the `gap` of the header row at least 12 px to the right.
  - `overflow: visible` – an `<svg>` clips everything outside its box by default. While the wordmark condenses, it is wider than the final lockup and reaches out to the right; without this rule, `PETER STIEG` would be cut off after "PE".
- `.lockup .acc` and `.lockup .ink` – the two colours of the logo: the prompt in the accent colour, the letters in ink. They serve the finished lockup, whose two paths carry the classes `acc` and `ink` (`build.py` swaps the file's inline fills for them), and the wordmark `site.js` draws while condensing, whose groups carry the same classes. One pair of rules for both, and one place where high-contrast mode recolours them (see High contrast).
- `.home .word` – the old wordmark, kept only as a measuring target.
  - `position: absolute; left: 0; top: 50%; transform: translateY(-50%)` – takes it out of the flow, so the link is only as wide as the lockup, and centres it vertically on the header line: `top: 50%` puts its top edge at the middle, `translateY(-50%)` pulls it up by half its own height.
  - `visibility: hidden` – invisible, but still laid out, so `getClientRects` can measure every letter. `display: none` would leave nothing to measure.
  - `pointer-events: none` – it never catches a click meant for the link.
- `.home .caret` – `display: inline-block` gives the span a box of its own that the script can measure (its hero counterpart must be inline-block to be transformable at all). `color: var(--accent)` makes the `>_` bordeaux; `margin-right: 0.45em` is the gap before the name.
- `.home .name` – `text-transform: uppercase` renders capitals while the HTML says "Peter Stieg". The source keeps normal case for screen readers and search engines. `letter-spacing: 0.055em` adds 5.5% of the font size after each letter: capitals are designed to stand next to lowercase letters and look cramped in a row of their own.

**Why the letter spacing is in em.** During docking, `site.js` shrinks the big hero name onto the header name with `transform: scale(k)`, where k is the ratio of the two text heights – about 0.175 on a wide screen (measured). A transform scales everything, the gaps between letters included. Both names use `0.055em`, so the hero's spacing is 0.055 × 92px and the header's 0.055 × 16px – the same proportion. After scaling, the two words are exactly the same width and the hand-over at the end is invisible. With `letter-spacing: 1px` on both, the hero's spacing would shrink to about 0.17px in flight while the header keeps a full 1px, and the name would jump in width at the moment of the swap.

```css
.nav { display: flex; align-items: center; gap: 1.25rem; font-size: 0.95rem; }
@media (max-width: 47.99rem) { .nav { gap: 0.5rem; } .top .wrap { gap: 0.75rem; } }
```

- `.nav` – a flex row of section links, language pill and theme pill, centered vertically, 1.25rem apart, at 0.95rem.
- `@media (max-width: 47.99rem)` – the counterpart of the `min-width: 48rem` queries: tighter gaps on phones. The .01 keeps the two ranges from overlapping at exactly 48rem. Small caveat: at fractional widths between 47.99rem and 48rem, which zoom can produce, neither applies; the newer range syntax `(width < 48rem)` has no such gap.

## Docking rules

```css
/* docking: the hero name and its prompt become the header logo (see site.js) */
.js .top.dock .home { visibility: hidden; }
.js .top.dock.docked .home { visibility: visible; }
.hero h1, .hero .prompt .caret { transform-origin: 0 0; }
.hero.flying h1, .hero.flying .prompt .caret { position: relative; z-index: 6; will-change: transform; }
.hero.docked h1, .hero.docked .prompt .caret { opacity: 0; pointer-events: none; }
```

While you scroll, the hero's `PETER STIEG` and its `>_` travel into the header logo. `site.js` moves them with inline `transform` values tied to the scroll position; CSS provides the states. The classes involved:

- `.js` on `<html>` – set by the inline script in `<head>` whenever JavaScript runs.
- `.dock` on the header – set by `site.js` on pages where docking is possible (a hero name and a header logo exist).
- `.docked` on header and hero – set once the flight is complete.
- `.flying` on the hero – present while the elements are in motion.

Declaration by declaration:

- `.js .top.dock .home { visibility: hidden; }` – while the hero name is on screen, the header logo is hidden: the name is visible exactly once. The lockup shows only once the name has docked. `visibility: hidden` keeps the logo's space, so the header layout doesn't shift, and takes it out of the tab order and the accessibility tree – measured: the first Tab presses go skip link, then the section links. Without JavaScript, `.js` is missing, nothing is hidden, and the header logo simply stays visible.
- `.js .top.dock.docked .home { visibility: visible; }` – once docked, the real logo appears. (0,5,0) beats (0,4,0).
- `.hero h1, .hero .prompt .caret { transform-origin: 0 0; }` – a selector list: the comma gives both selectors the same declaration. `transform-origin: 0 0` makes scaling start from the top-left corner instead of the default center, matching the coordinates the script calculates with. While flying, `site.js` sets a more precise origin inline (the offset of the text inside its box), and inline styles beat stylesheet rules; the CSS value is the baseline when no inline value is set.
- `.hero.flying …` – three declarations that apply only while the elements are in motion:
  - `position: relative;` – without offsets, the element stays exactly where it is. It is there because `z-index` only works on positioned elements (and flex or grid items).
  - `z-index: 6;` – one more than the header's 5, so the travelling name is painted *over* the header it flies into, not under its blurred background.
  - `will-change: transform;` – tells the browser that `transform` is about to change, so it can prepare, typically by giving the element its own compositing layer and moving it without repainting. A permanent `will-change` would keep such layers in memory for nothing.
- **Why only while flying.** Outside the flight, the name must behave like any other content and scroll *under* the sticky header. With a permanent z-index of 6, it would be painted over the header whenever it is not being moved – before the flight starts and, above all, in the reduced-motion "swap" mode, where the name never flies and simply scrolls away beneath the header.
- **Stacking contexts.** `z-index` values are compared only among elements in the same stacking context. The header (sticky with a z-index) is one such context inside the page's root context. The flying name's 6 can only beat the header's 5 because none of its ancestors – `.hero`, `.wrap`, `main` – forms a context of its own. Give any of them a `transform`, a `filter`, an `opacity` below 1, `isolation: isolate` or a position with a z-index, and the h1's 6 would count only inside that ancestor. The whole hero would then be compared with the header as a single layer at the ancestor's own level – 0 for a transform, filter or opacity – and the name would slide *under* the header.
- `.hero.docked …` – after landing, the hero copies disappear and the real header logo takes over.
  - `opacity: 0;` – invisible, but still in the layout and in the accessibility tree. The hero `<h1>` is the page's main heading; screen-reader users who jump between headings still find it after the name has docked. `visibility: hidden` would remove it from that tree, `display: none` would also collapse its box and make the page height and scroll position jump.
  - `pointer-events: none;` – an element at opacity 0 still catches clicks and text selection. The docked copy has been moved onto the header logo's position; this lets every click pass through to what lies beneath.
- With reduced motion, `site.js` uses the swap mode: no flight, the hero gets neither `.flying` nor `.docked`, the name keeps its normal stacking, and the header logo appears once the hero name has scrolled under the header.

## Navigation and language pill

```css
.nav a { text-decoration: none; color: var(--muted); }
.nav a:hover { color: var(--ink); }
/* menu numbers match the headings ("01 Profile"). You are here (site.js): the section being read looks like
   its heading – number in accent, label in ink and bold. A hidden bold copy of the label (data-label)
   reserves the width, so the menu never shifts. */
.nav .sect { white-space: nowrap; }
.nav .sect .no { font-variant-numeric: tabular-nums; }
.nav .sect .label { display: inline-grid; }
.nav .sect .label::after { content: attr(data-label); font-weight: 700; height: 0; overflow: hidden; visibility: hidden; }
.nav .sect[aria-current] { color: var(--ink); }
.nav .sect[aria-current] .no { color: var(--accent); }
.nav .sect[aria-current] .label { font-weight: 700; }
.langs {
  display: inline-flex; align-items: center;
  border: 1px solid var(--line); border-radius: 999px;
  padding: 0.1rem 0.3rem;
}
.langs > * { padding: 0 0.35rem; line-height: 1.6; }
.nav .langs a { color: var(--muted); }
.nav .langs a:hover { color: var(--ink); }
.langs [aria-current] { color: var(--ink); font-weight: 700; }
```

These rules continue the header after the docking block.

- `.nav a { text-decoration: none; color: var(--muted); }` – navigation links without underline, in muted grey. The shorthand `text-decoration: none` resets all three longhands set on `a`. (0,1,1) beats `a`.
- `.nav a:hover` – ink on hover. (0,2,1) beats `.nav a` (0,1,1), because `:hover` is a pseudo-class and counts like a class.
- **Menu numbers.** Each link reads like its chapter heading – "01 Profile", "02 Experience" – in the muted grey of the menu.
  - `white-space: nowrap` – number and label stay on one line. Without it, a squeezed header breaks "01" and "Profile" onto two lines (measured at 768 px).
  - `font-variant-numeric: tabular-nums` – equal-width digits, as on the headings (see Sections).
- **You are here.** `site.js` gives the link of the section being read `aria-current="location"`. The three `[aria-current]` rules then style it like the heading it points to: the link in ink, the number in the accent colour, the label in bold.
  - **The problem:** bold letters are wider. "Experience" is 73.9 px in regular weight and 78.9 px in bold (measured), so every change of section would push the pills to its right sideways.
  - **The fix:** `.label::after` adds a second copy of the label – `content: attr(data-label)` reads the `data-label` attribute that `build.py` writes – in bold, but with `height: 0`, `overflow: hidden` and `visibility: hidden`. It takes no height and shows nothing, yet it still has its full bold width.
  - `display: inline-grid` makes the label a one-column grid: the text and the hidden copy are stacked in that column, and a column is as wide as its widest item. So the label is always as wide as its bold version, whether it is bold or not. Measured: the menu stays on the same pixels in every state.
  - The trick sits on `.label`, not on the whole link, because a grid would put the number, the space and the label into separate rows. The number never turns bold, so it needs no reserve.
  - Two rules further down hide things on smaller screens; they come later in the file with the same or higher specificity, so they win (see Theme switch).
- `.langs` – the language pill.
  - `display: inline-flex; align-items: center;` – a flex row, centered vertically. As a child of the `.nav` flex container it is a flex item, and flex items are block-level anyway, so `inline-flex` acts like `flex` here.
  - `border: 1px solid var(--line);` – the hairline outline.
  - `border-radius: 999px;` – the pill trick. When the radii are larger than the box can hold, browsers scale them down until they fit, which gives perfect half-circle ends at any height.
  - `padding: 0.1rem 0.3rem;` – space inside the outline.
- `.langs > *` – the child combinator `>` with the universal selector: every direct child of the pill (the EN span, the DE link). Equal side padding, line height 1.6.
- `.nav .langs a` and `.nav .langs a:hover` – repeat what `.nav a` and `.nav a:hover` already set; currently redundant.
- `.langs [aria-current]` – an attribute presence selector: any element inside the pill that has `aria-current`, whatever the value. The current language is a `<span aria-current="page">`, not a link, because a page shouldn't link to itself. Ink and bold mark it.

## Theme switch

```css
/* theme switch: same pill as the languages */
.themes {
  display: inline-flex; align-items: center;
  border: 1px solid var(--line); border-radius: 999px;
  padding: 0.1rem 0.2rem;
}
.themes button {
  display: inline-grid; place-items: center;
  width: 1.7rem; height: 1.5rem; padding: 0; margin: 0;
  border: 0; border-radius: 999px; background: none;
  color: var(--muted); cursor: pointer;
}
.themes button:hover { color: var(--ink); }
.themes button[aria-pressed="true"] { color: var(--ink); }
.themes svg { width: 1rem; height: 1rem; fill: none; stroke: currentColor; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
.themes button[aria-pressed="true"] svg { stroke-width: 2; }
/* touch screens: the language and theme buttons take taps 44 px high – the header has room above and below them */
@media (pointer: coarse) {
  .themes button, .langs a { position: relative; }
  .themes button::after, .langs a::after { content: ""; position: absolute; inset: -10px 0; }
}
html:not(.js) .themes { display: none; }
@media (max-width: 47.99rem) { .nav .sect { display: none; } }
@media (max-width: 55.99rem) { .nav .sect .no { display: none; } }  /* narrow desktops: labels only, so the header fits */
/* Contact: outside the numbering – a button after the chapters, outlined in the accent, so it does not read as a third
   setting. On phones the jump control's list carries it, except on the pages without one (legal pages, 404: .solo) */
.nav .contact {
  display: inline-flex; align-items: center;
  border: 1px solid var(--accent); border-radius: 999px;
  padding: 0.1rem 0.75rem; line-height: 1.6; color: var(--accent); white-space: nowrap;
}
.nav .contact:hover { background: var(--accent); border-color: var(--accent); color: var(--paper); }
@media (max-width: 47.99rem) { .nav .contact:not(.solo) { display: none; } }
```

- `.themes` – the same pill as `.langs`, with less side padding because the buttons bring their own width.
- `.themes button` – removes the browser's button look and builds a small target:
  - `display: inline-grid; place-items: center;` – a one-cell grid. `place-items` is shorthand for `align-items` plus `justify-items`, so the icon sits in the middle on both axes.
  - `width: 1.7rem; height: 1.5rem;` – the button size.
  - `padding: 0; margin: 0; border: 0; background: none;` – removes whatever padding, margin, border and background the browser gives buttons by default.
  - `border-radius: 999px;` – rounds the focus ring, which follows the radius.
  - `color: var(--muted);` – the icon color, passed on through `currentColor` below.
  - `cursor: pointer;` – buttons get the arrow cursor by default; the hand matches the links.
- `:hover` and `[aria-pressed="true"]` – ink. `site.js` sets `aria-pressed="true"` on the button of a stored pick – with no pick, neither is pressed – and screen readers announce it as "pressed". Styling the ARIA attribute instead of a separate class means the visible state and the announced state come from one attribute and cannot drift apart.
- `.themes svg` – CSS can set SVG presentation properties directly:
  - `width: 1rem; height: 1rem;` – icon size.
  - `fill: none;` – outline icons, no filled shapes.
  - `stroke: currentColor;` – `currentColor` is the element's computed `color`. The SVG inherits it from the button, so hover and pressed states recolor the icon without rules of their own.
  - `stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round;` – line weight in viewBox units (the icons use a 16 × 16 viewBox), with rounded ends and corners to match the rounded letterforms.
- `.themes button[aria-pressed="true"] svg { stroke-width: 2; }` – the picked theme's icon is drawn heavier. Muted versus ink alone is a subtle difference; a change in shape keeps the state recognizable without relying on color.
- `@media (pointer: coarse)` – the primary pointer is imprecise: a finger. The theme buttons are 24 px high (1.5rem), the language link about as high; enough for a mouse, small for a fingertip. The block enlarges where they react, not how they look:
  - `::after` with `content: ""` – an empty box inside each button and each language link. A pseudo-element is part of its element, so a tap on it is a tap on the button.
  - `position: absolute; inset: -10px 0;` – `inset` sets `top`, `right`, `bottom` and `left` at once; here 10 px beyond the top and the bottom edge, none to the sides. The box reaches 10 px above and below: 24 + 20 = 44 px of tap height, the size Apple and WCAG 2.5.5 recommend. The width stays: the buttons sit side by side, and wider boxes would overlap their neighbours.
  - `position: relative` on the button and the link – the box is placed against them, not against the next positioned ancestor, the header.
  - Room for it: the header is 56 px high and the pills sit in its middle, so 10 px above and below stay inside it.
  - The language switch's current language is a `<span>`, not a link – it gets no box, there is nothing to tap.
- `html:not(.js) .themes { display: none; }` – without JavaScript the buttons cannot work, so they are removed. The system preference still applies through the media query.
- `@media (max-width: 47.99rem) { .nav .sect { display: none; } }` – on narrow screens the three chapter links disappear; logo, language pill and theme pill stay. The rule belongs to the navigation and only sits here by placement.
- `@media (max-width: 55.99rem) { .nav .sect .no { display: none; } }` – between 48 and 56rem the links stay, but without numbers. With numbers, the English header needs a window about 800 px wide and overflows at 768 px (measured); without them, it fits with room to spare. The space between number and label disappears with the number: at the start of a line, white space is dropped.
- `.nav .contact` – the Contact button (since 01.12.2026), Contact outside the chapters' numbering. It sits between the chapter links and the switches and takes their pill shape, outlined in the accent (since 04.12.2026). Until then it was the neutral pill of the switches, and with the same look and the same gap it read as a fourth setting; a wider gap after it looked off. The accent sets it apart from the switches and ties it to the numbers of the chapters before it.
  - `border`, `border-radius`, `line-height: 1.6` – the frame and height of `.langs`, so the three pills share one baseline and one height. `var(--accent)` for the frame instead of `--line`.
  - `padding: 0.1rem 0.75rem` – more room at the sides than the language pill's letters: a word, not two codes.
  - `color: var(--accent)` – the word in the frame's colour: bordeaux #7A1A2C on the light paper (contrast 9.7 : 1), the lighter #C98593 on the dark one (6.0 : 1) – both above the 4.5 : 1 that WCAG asks for text.
  - `white-space: nowrap` – "Kontakt" never breaks; the flex row may shrink, the word may not.
  - `:hover` – the pill fills with the accent and the word turns `--paper`: the inverse, with the same contrast. `border-color` is repeated, so the rule states the full state in one place; `.nav .contact:hover` (0,3,0) beats `.nav a:hover` (0,2,1), which would set the colour to ink.
  - `@media (max-width: 47.99rem) { .nav .contact:not(.solo) … }` – on phones the button goes with the chapter links: the jump control's list ends with Contact. `.solo` marks the button on the legal pages and the 404s, which have no jump control, so there it stays. With logo and both switches it fits at 360 px (measured).
  - The header fits on one line with the button at 1440, 1280, 1024, 896 and 768 px in EN and DE (measured; at 768 px 123 px stay between logo and menu in English, 130 in German). The outline changes colours only, no size.

## Hero

```css
/* ---------- hero ---------- */

.hero { padding-block: clamp(3.5rem, 13vh, 8.5rem) clamp(3rem, 9vh, 6rem); }
```

- `padding-block` – padding on the block axis, which in horizontal text means top and bottom. Two values: start (top), then end (bottom).
- `clamp(MIN, PREFERRED, MAX)` – returns PREFERRED, but never less than MIN and never more than MAX; the same as `max(MIN, min(PREFERRED, MAX))`.
- `13vh` – 13% of the viewport height. The space above the name grows on tall screens and stays between 3.5rem and 8.5rem; below it, 9% between 3rem and 6rem.
- On phones the block under Sections replaces both with 2.5rem, so the first screen reaches the profile text. From 48rem on, this rule stands.

```css
.hero h1 {
  margin: 0 0 1.1rem;
  font-size: clamp(2.6rem, 9.2vw, 5.75rem);
  line-height: 0.98;
  font-weight: 700;
  letter-spacing: 0.055em;
  text-transform: uppercase;
}
```

- `margin: 0 0 1.1rem;` – no default heading margin above, 1.1rem below.
- `font-size: clamp(2.6rem, 9.2vw, 5.75rem);` – fluid type. `vw` is 1% of the viewport width: the name is 9.2% of the screen width, never smaller than 2.6rem (41.6px), never larger than 5.75rem (92px). The maximum is reached at a 1000px-wide viewport, the minimum below about 452px. Without `clamp()` this would take a staircase of media queries. Trade-off: between the bounds, the size depends on the viewport width alone, so a visitor's larger default font size only moves the bounds. A preferred value that mixes units, such as `2rem + 6vw`, would follow that setting throughout. Browser zoom works either way, because zooming changes the viewport width in CSS pixels.
- `line-height: 0.98;` – very tight leading for display capitals. It only shows when the name wraps on a very narrow screen; capitals have no descenders, so the lines don't collide.
- `font-weight: 700;` – bold, from the 700 face.
- `letter-spacing: 0.055em; text-transform: uppercase;` – identical to `.home .name`. This is what makes the scaled hero name match the header name exactly (see the header section).

```css
.tagline {
  margin: 0 0 0.35rem;
  font-size: clamp(1.3rem, 3.3vw, 2rem);
  line-height: 1.25;
}
.claim {
  margin: 0 0 1.6rem;
  font-size: clamp(1.1rem, 2.5vw, 1.5rem);
  line-height: 1.3;
  color: var(--muted);
}
.prompt {
  margin: 0;
  font-size: clamp(1rem, 2.1vw, 1.25rem);
  min-height: 1.6em;
}
```

- `.tagline` – "Performance Marketing · Data Science": fluid between 1.3rem and 2rem, line height 1.25 because larger text needs less relative leading, a small gap of 0.35rem below.
- `.claim` – the one-line claim, a step smaller, muted, 1.6rem of space before the prompt.
- `.prompt` – the terminal line `>_ sudo dream plan ship`.
  - `margin: 0;` and a fluid size between 1rem and 1.25rem.
  - `min-height: 1.6em;` – reserves one line of height (em here is the prompt's own font size). `site.js` empties the text and types it letter by letter; the reserved height keeps the line from changing size meanwhile, so nothing below it moves.
- The four hero sizes all reach their maximum at roughly 950–1000px viewport width, so the hierarchy keeps its proportions as the screen grows.

```css
.prompt .caret { display: inline-block; color: var(--accent); font-weight: 700; margin-right: 0.45em; }
.cursor {
  display: inline-block; width: 0.55em; height: 1.05em;
  margin-left: 0.12em; vertical-align: -0.16em;
  background: var(--accent);
}
```

- `.prompt .caret` – `display: inline-block` is required here: CSS transforms don't apply to ordinary inline boxes, and this caret gets transformed when it flies into the header. Bordeaux, bold, and the same 0.45em gap as the header caret.
- `.cursor` – the block cursor at the end of the prompt, an empty `<span>`.
  - `display: inline-block;` – an empty inline span has no width or height; as inline-block, `width` and `height` apply.
  - `width: 0.55em; height: 1.05em;` – about one character cell, scaling with the prompt's font size.
  - `margin-left: 0.12em;` – a small gap after the last letter.
  - `vertical-align: -0.16em;` – an inline-block sits on the text baseline by default. Lowering it by 0.16em lets it reach into the descender zone, like a terminal cursor that fills a whole character cell.
  - `background: var(--accent);` – a solid bordeaux block.

```css
@media (prefers-reduced-motion: no-preference) {
  .typed .cursor { animation: blink 1.1s steps(2, start) 3; }
}
@keyframes blink { to { visibility: hidden; } }
```

- `@keyframes blink { to { visibility: hidden; } }` – defines an animation named `blink`. Only the end state is written; the start is the element's normal value, `visible`.
- `.typed .cursor` – `site.js` adds `.typed` to `<html>` when the text is fully typed. An animation starts the moment its `animation` declaration begins to apply, so the blinking starts exactly then.
- `animation: blink 1.1s steps(2, start) 3;` – shorthand for name, length of one cycle, timing function and number of cycles.
  - `visibility` cannot fade. Between `visible` and `hidden` it stays `visible` at any progress strictly between 0 and 1 and becomes `hidden` only at the end. With a smooth timing function, the cursor would be visible almost all the time.
  - `steps(2, start)` cuts each cycle into two jumps and takes the first jump immediately: progress is 0.5 in the first half (visible) and 1 in the second (hidden) – 0.55s on, 0.55s off (measured). With `steps(2, end)` the values would be 0 and 0.5, both visible, and the cursor would never blink.
  - `3` – three cycles; then the animation ends, the cursor returns to its normal style and stays solid. Endless blinking distracts from reading. The number stays under a limit: WCAG 2.2.2 (Pause, Stop, Hide) asks for a pause control when blinking content runs longer than 5 seconds. Three cycles last 3.3 seconds. (Until November 2026 it was four, 4.4 seconds; a version with a `?` in the third blink was tried and dropped.)
- The rule sits inside `prefers-reduced-motion: no-preference`, so visitors who asked for less motion see a steady cursor. (`site.js` skips the typing for them as well.)

**Transitions versus animations.** A transition reacts to a change: when a property gets a new value (a class is added, `:hover` begins), the browser interpolates from the old value to the new one over the given time. It needs a trigger and runs once per change. An animation runs keyframes on its own timeline as soon as it applies; it can loop or run a fixed number of times, with no change of state needed. The cursor uses an animation; the jump control and the chevrons of the disclosures in Experience use transitions.

## Sections

```css
/* ---------- sections ---------- */

.sec {
  display: grid;
  gap: 0.75rem 2.5rem;
  padding-block: 3rem;
  border-top: 1px solid var(--line);
}
@media (min-width: 48rem) {
  .sec { grid-template-columns: 11rem minmax(0, 1fr); padding-block: 3.75rem; }
  .sec > h2 { position: sticky; top: 5rem; align-self: start; }
}
.sec > h2 {
  margin: 0;
  font-size: 1.25rem;
  line-height: 1.3;
  font-weight: 700;
}
```

Each content section is a `.sec`: heading left and body right on wide screens, stacked on phones.

- `display: grid;` – a grid container. Without `grid-template-columns` there is a single column, so heading and body stack.
- `gap: 0.75rem 2.5rem;` – row gap 0.75rem, column gap 2.5rem (used once there are two columns).
- `padding-block: 3rem;` – vertical breathing room.
- `border-top: 1px solid var(--line);` – a hairline between sections.
- From 48rem:
  - `grid-template-columns: 11rem minmax(0, 1fr);` – two tracks: a fixed 11rem heading column and a flexible content column. `fr` is a share of the free space.
  - **Why `minmax(0, 1fr)`:** a plain `1fr` means `minmax(auto, 1fr)`, and `auto` as a minimum is the content's min-content width – the widest piece that cannot wrap, such as a long URL or a `nowrap` figure. If that piece is wider than the free space, a `1fr` column grows anyway and pushes the page wider than the screen. `minmax(0, 1fr)` lets the column shrink to the space actually available; wide content then has to wrap or overflow inside its own box instead of breaking the layout.
  - `padding-block: 3.75rem;` – a little more space on large screens.
  - `.sec > h2 { position: sticky; top: 5rem; align-self: start; }` – the heading stays visible while you scroll through a long section; `top: 5rem` keeps it clear of the header. The child combinator `>` limits this to the section's own `h2`.
  - **Why `align-self: start` is essential:** grid items stretch to the full height of their row by default. The row is as tall as the section body, so a stretched heading would already fill its whole area and have no room to move – sticky would do nothing. With `start`, the heading is only as tall as its text and can slide down inside the tall grid area. It stops at the end of the section, because a sticky element never leaves its containing block.
- `.sec > h2` – no margin, 1.25rem (20px; on phones 1.625rem, below), line height 1.3, bold. This unconditional rule comes after the media query; the two set different properties, so the order doesn't matter.

```css
/* phones: the heading of the section being read sticks under the header, as one bar with it – a heading
   is always in view. site.js marks the stuck one (.stuck): it takes over the header's hairline (.ext).
   Stacked above its content, the heading is larger than on desktop, where its own column sets it apart:
   26 px, above the headword (24 px) and the P⁴ headings (22 px). */
@media (max-width: 47.99rem) {
  html { scroll-padding-top: 3.5rem; }            /* a jump to a section lands its border on the header's */
  .hero { padding-block: 2.5rem; }                /* the first screen reaches the profile text */
  .sec { padding-block: 2rem; }
  .sec > h2 {
    font-size: 1.625rem;
    margin-inline: -1rem; padding: 0.5rem 1rem;
    background: color-mix(in srgb, var(--paper) 92%, transparent);
    -webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px);
    border-bottom: 1px solid transparent;
  }
}
/* the bar sticks only where the screen is tall enough – in landscape, header and bar would cover a third of it */
@media (max-width: 47.99rem) and (min-height: 30rem) {
  .sec > h2 { position: sticky; top: calc(3.5rem + 1px); z-index: 3; }
  .sec > h2.stuck { border-bottom-color: var(--line); }
  .top.ext { border-bottom-color: transparent; }
  /* jump targets and focused links clear the stuck heading – Shift+Tab no longer hides a link behind it */
  .role, .projects > li, .fnref a, .notes li, .sec .body :is(a[href], summary) { scroll-margin-top: 3.75rem; }
}
```

On wide screens the heading column keeps the current heading in view. On phones there is no such column – heading and body stack – and without these blocks a long section such as Experience would scroll its heading away after the first screen. Here the heading of the section being read sticks directly under the header, and the two read as one bar – on a phone held upright. Two blocks: the first gives the heading the look of a bar on every phone, the second makes it stick where the screen is tall enough.

- `@media (max-width: 47.99rem)` – phones; the counterpart of the `min-width: 48rem` block above.
- `html { scroll-padding-top: 3.5rem; }` – replaces the 4.5rem of the base rules. 3.5rem is 56px, one pixel less than the header with its border. A jump to a section therefore puts the section's 1px top border exactly on the header's hairline (measured: the section starts at 56px). With 4.5rem, a 15px strip of the previous section would stay visible between the two. `site.js` reads the same computed value to decide which section counts as "above" for the jump control (see [chapter 4](04-js.md)).
- `.hero { padding-block: 2.5rem; }` – 40px above the name and below the prompt, instead of the clamps of the base rule (at least 3.5rem and 3rem). Measured at 360 × 700: the gaps above the name, below the prompt and above "01 Profile" took 195px, 28 % of the first screen, and the profile text did not reach it. Now its first lines show on the first screen.
- `.sec { padding-block: 2rem; }` – 2rem above and below instead of the base 3rem. The heading's own top padding (below) adds 0.5rem, so the title starts 2.5rem below the section's line. Sections now sit about 64px apart (2rem + 2rem), instead of 89 to 123px (measured at 360 × 700, 13.11.2026). Wide screens keep their 3.75rem; the desktop layout is unchanged.
- `.sec > h2 { … }` in the first block – the heading becomes a bar, on every phone:
  - `font-size: 1.625rem;` – 26px instead of the 20px of the base rule. On wide screens the heading has a column of its own, and the column sets it apart; on phones it stands above its content, and only size ranks it there. 26px puts it above the headword of the dictionary entry (24px on phones, see Dictionary entry) and the P⁴ headings (22px). Wide screens keep 20px: at 26px, "02 Experience" wraps to two lines in the 11rem column (measured).
  - `margin-inline: -1rem; padding: 0.5rem 1rem;` – the negative margins pull the heading's box 1rem out on both sides, over the 1rem gutter of `.wrap`, and the side padding puts the text back where it was. The background now spans the full screen width like the header's (measured: 390px on a 390px screen). The 0.5rem above and below give the bar its height: 51px around the 34px line – 26px × 1.3, plus the 1px border (measured: 50.8px).
  - `background: …; backdrop-filter: blur(6px);` – the same frosted surface as the header, so header and heading look like one piece.
  - `border-bottom: 1px solid transparent;` – reserves the hairline, as in the header.
- `@media (max-width: 47.99rem) and (min-height: 30rem)` – phones at least 30rem (480px) tall: held upright. Held sideways, a phone is about 375px tall; header and stuck bar took 29 % of a 667 × 375 screen (measured), and the text ran in the strip left over. There the heading keeps the look of the bar and scrolls away with its section, like the hero. `site.js` asks the same query before it marks a stuck heading (chapter 4).
- `.sec > h2 { position: sticky; top: calc(3.5rem + 1px); z-index: 3; }` – the sticking itself:
  - `position: sticky; top: calc(3.5rem + 1px);` – it sticks right under the header: 3.5rem of header height plus the header's 1px border. `calc()` can add rem and px. As on wide screens, it sticks only while its own section is on screen; at the section's end it scrolls away and the next heading takes its place.
  - No `align-self: start` is needed here. With a single column, every grid item gets a row of its own, as tall as its content, so there is nothing to stretch into. Measured: in the middle of Experience, its heading sits at 57px.
  - `z-index: 3;` – sticky elements are positioned, so `z-index` applies. Positioned elements without a z-index are painted in document order, and the section body contains some: the tree items (`position: relative`, see the #JobAlert tree) come after the heading and would be painted over it as they scroll underneath. 3 keeps the bar above the content and below the header and the jump control (5).
- `.sec > h2.stuck { border-bottom-color: var(--line); }` – `site.js` gives `.stuck` to the heading that currently sits at the header's lower edge (see [chapter 4](04-js.md)). Only that heading shows the hairline, at the bottom of the combined bar.
- `.top.ext { border-bottom-color: transparent; }` – at the same time `site.js` gives the header `.ext`, and the header drops its own hairline: the bar has one line at its bottom instead of one in the middle. `.top.scrolled` sets the line with the same (0,2,0); this rule comes later in the file, so it wins while both classes are present.
- `.role, .projects > li, .fnref a, .notes li, .sec .body :is(a[href], summary) { scroll-margin-top: 3.75rem; }` – targets *inside* a section: a role reached from the ledger or from the language switch, a project reached from the language switch (19.11.2026), a footnote number reached from its back link `^`, a source reached from its footnote. Scroll padding alone would put them directly under the header – behind the stuck heading of their own section. `scroll-margin-top` is set on the target instead of the scroll container, and the browser adds the two: 3.5rem + 3.75rem = 7.25rem (116px). The bar ends at 108px (57 + 51), which leaves 8px of air (measured: `#posterlounge` lands at 116px, under the stuck "02 Experience"; checked again with the smaller phone paddings, 13.11.2026). The value grew with the heading: 3.25rem left the same 8px around the 20px heading.
  - `.sec .body :is(a[href], summary)` – every link and every disclosure toggle in a section's content: the elements that take keyboard focus. When focus moves to an element outside the view, the browser scrolls it in, and it honours the same scroll margin. Without it, Shift+Tab upwards stopped on a link right under the header – behind the stuck bar: measured at 390 × 844, the Contact email link sat at y 75, the bar ends at 108 (WCAG 2.4.11, Focus Not Obscured). With it, the link lands at 121. `:is()` takes a list and matches any of it: `a[href]`, links with a target, and `summary`.
  - Sections themselves get no scroll margin: when a section has just been reached, its heading is still in the flow, not stuck.

```css
/* chapter number, like a slide deck's parts: "01 Profile" – equal-width digits keep the titles aligned.
   The other sections of a chapter carry the same number invisibly (.ghost), so their titles line up with it. */
.sec > h2 .no { color: var(--accent); font-weight: 400; font-variant-numeric: tabular-nums; }
.sec > h2 .ghost { visibility: hidden; }
.no[data-no]::before { content: attr(data-no); }   /* drawn, not in the text: headings and the jump control's list */
```

- `.sec > h2 .no` – the chapter number in front of the heading: accent colour, regular weight, so the title stays the strong part.
  - `font-variant-numeric: tabular-nums` – switches the font to its equal-width digits (the OpenType feature `tnum`). By default Atkinson Hyperlegible uses proportional digits: in the regular weight used here, a "1" is about 60 % as wide as a "0". With tabular digits every number from 00 to 03 has the same width, so all titles start on the same pixel (measured).
- `.sec > h2 .ghost { visibility: hidden; }` – the sections inside a chapter (P⁴, Languages, Education) carry their chapter's number with this extra class; Contact and Sources, in no chapter, carry `00`. `visibility: hidden` hides it but keeps its box, so the title after it starts on the same pixel as the chapter's title (measured 22.11.2026: all eight titles at x 146 at 1280 px, in both languages). The page reads like an outline.
  - Why not `padding-left` instead: the padding would have to equal the width of "01" plus a space in this font at this size – a number to measure and to update with every font change. The invisible number is always exactly as wide as the visible one.
- `.no[data-no]::before { content: attr(data-no); }` – draws the number (since 03.12.2026). `build.py` writes it into the span's `data-no` attribute and leaves the span empty; `attr()` reads the attribute, `content` puts it into a `::before` box at the start of the span. Font, colour, tabular digits and `visibility` reach the box from the span, so the drawn number looks and measures exactly like the text it replaces (compared to the pixel at 1280 and 390 px).
  - Why: as text, the invisible numbers were part of the page's plain text – "00 Contact", "01 P⁴", "02 Education" for search snippets, CV parsers and anything that reads the HTML. Generated content is not in the document's text: it is not copied with the heading, not part of `textContent`, and not what those tools read. Screen readers skipped the numbers before (`aria-hidden`), and still do.
  - `.no[data-no]` – only spans that carry the attribute: the headings and the jump control's list. The numbers in the header menu (`.nav .sect .no`) stay text – they label links and hide below 56rem anyway.
  - The minimap draws its bars from text; the visible numbers are no text now, so `site.js` adds their box to the heading's bar (chapter 4, Minimap).

```css
.body { max-width: 42rem; container: body / inline-size; }   /* its grids switch on its own width, not the window's */
/* line breaks: headings in lines of even length, paragraphs without a lone word on the last line.
   Not the section headings (the phone bar has a background) and not the hero's name (one line). Ignored where unsupported. */
h3, h4, .tagline, .claim, .lost h1, .legal h1, .legal h2 { text-wrap: balance; }
:where(.body) p, .tree li, .notes li, .facts dd { text-wrap: pretty; }
.body > :first-child { margin-top: 0; }
.body > :last-child { margin-bottom: 0; }
:where(.body) p { margin: 0 0 1em; }
```

- `.body { max-width: 42rem; … }` – caps the content column for a comfortable line length; on wide screens it doesn't use the whole grid track.
- `container: body / inline-size;` – makes the content column a **container**: the grids inside it – P⁴, the roles, Education and Contact – switch their columns on its width, not on the window's (see Fields of work).
  - The shorthand reads name, slash, type. `body` is the name the queries use, `@container body (…)`; it has nothing to do with the `<body>` element.
  - `inline-size` – the width in horizontal text can be queried. In exchange, the column's width must not depend on its content (size containment on that axis). It never did: a block takes its width from its parent, here the grid track, capped at 42rem.
  - Why the column and not the window: from 48rem the section splits into an 11rem heading column and the content column. Just above that, the window is wide but the column is narrow – at 768px it is 472px. Media queries saw 768px and set two columns of P⁴ into 472px. The column's own width is the measure that matters.
  - The legal pages' `.body` is a container too; nothing in it queries it.
  - The Nu Html Checker (26.9.30) does not know `container` and `@container` yet and reports them as CSS errors. Browsers know them: Chrome and Edge since 105, Safari since 16, Firefox since 110.
- `text-wrap` – how the browser breaks lines inside a block. The default fills each line as far as it goes and breaks where the next word no longer fits, line by line.
  - `balance` on headings and short lines – h3, h4, the tagline, the claim, the 404's heading, the legal pages' h1 and h2. The browser evens out the line lengths, so a heading that wraps does not leave one word on its second line. Balancing compares the lines with each other, so browsers limit it to blocks of a few lines (Chromium: six).
  - `pretty` on running text – paragraphs in the content column, tree items, the sources and the values in Education and Contact. The browser takes more care over the end of a paragraph and avoids a last line with a single word. Measured before the change, across 360 to 1280px: 9 to 26 paragraphs ending in a single word on the English start page, 10 to 20 on the German one; expected after: 4–6 and 6–9.
  - Not on the section headings: on phones they are a bar with a background. Not on the hero's name: it is one line.
  - A browser that knows neither value ignores the declaration and breaks lines as before; nothing depends on it.
- `.body > :first-child { margin-top: 0; }` – `:first-child` without an element name means `*:first-child`: whatever comes first. Its top margin goes, so the first line of the body aligns with the heading. (0,2,0).
- `.body > :last-child { margin-bottom: 0; }` – the same at the end; the section padding alone sets the spacing.
- `:where(.body) p { margin: 0 0 1em; }` – paragraphs inside `.body` get space only below: 1em of their own font size. It matches exactly the same elements as `.body p` would; only its weight differs.

**`:where()` and why the default must be weak.** `:where()` is a pseudo-class that takes a list of selectors and matches whatever any of them matches – but it always adds zero specificity, whatever is inside. So `:where(.body) p` weighs (0,0,1), the same as a bare `p`.

This rule is a default: "paragraphs in the content column get a bottom margin unless something more specific says otherwise". A default must lose against every class rule written for a particular paragraph. Written as `.body p`, it would weigh (0,1,1) – one class plus one element – and beat any single-class rule such as `.hw` (0,1,0), wherever that rule stands in the file. The margins of five paragraph classes would then be silently ignored: `.hw`, `.def`, `.when`, `.org` and `.ctx` (`.def` would get 20px below instead of none, `.hw` 18px instead of 6.4px). With `:where()`, every one of them wins by specificity, and the margins they declare are the ones you see (measured). Rules such as `.fields p` (0,1,1) win by specificity as well, wherever they stand in the file, and `.body > :first-child` and `.body > :last-child` (0,2,0) still trim the ends.

`:where()` works in all major browsers since early 2021. A browser that doesn't know it drops the whole rule, as with any selector it cannot parse, and paragraphs fall back to the browser's default margins.

```css
h3 { margin: 0 0 0.3rem; font-size: 1.125rem; line-height: 1.35; font-weight: 700; }

.muted { color: var(--muted); }
```

- `h3` – a type selector at (0,0,1): the base for every h3, easy to override (`.fields h3`, `.role h3` and `.group > h3` do). No top margin, a small one below, size, leading and weight.
- `.muted` – a utility class for secondary text, used for the issuers in Education, the line under the heading of three legal pages and the companies in the list behind "Six positions" (see Experience timeline).

## Ledger of results

```css
/* ledger of results */
.ledger { margin: 2rem 0 0; padding: 0; }
.ledger div {
  display: grid; gap: 0.15rem 1.5rem;
  padding-block: 0.9rem;
  border-top: 1px solid var(--line);
}
```

The ledger in the Profile section is a `<dl>`: a big result (`<dt>`) with its context and company (`<dd>`), each pair wrapped in a `<div>` – which HTML allows inside `<dl>`.

- `.ledger { margin: 2rem 0 0; padding: 0; }` – space above, browser defaults removed.
- `.ledger div` – each row: a single-column grid at every width, the result above its context, vertical padding and a line above, like a ruled table.
- No line under the last row: the next section starts with a line of its own (`.sec { border-top }`), and a closing line here would draw a second one 3rem above it – two rules with nothing between them.
- Why one column everywhere: until November 2026, from 36rem the figures and explanations stood side by side, in two columns aligned by `subgrid`. The results now open with a label – "Leads > 2×", "Media budget €6k → €240k" – and the widest one would take half of a 768px screen's text column, leaving too little for the context next to it. Stacked, every result reads the same on every screen: result, one line of context, the company.

```css
.ledger dt {
  font-size: 1.5rem; font-weight: 700; line-height: 1.2;
  font-variant-numeric: tabular-nums; white-space: nowrap;
}
.ledger dd { margin: 0; color: var(--muted); }
.ledger dd a { white-space: nowrap; }
@media (max-width: 22rem) { .ledger dt { font-size: 1.3rem; } }   /* the longest result still fits a 320px screen */
```

- `font-size: 1.5rem; font-weight: 700; line-height: 1.2;` – the figure as the visual anchor.
- `font-variant-numeric: tabular-nums;` – Atkinson's digits are proportional by default (the 1 is much narrower than the 0). `tabular-nums` switches on the font's tabular figures (the OpenType feature `tnum`, which these files contain): every digit gets the same width, so numbers line up.
- `white-space: nowrap;` – "Media budget €6k → €240k" stays on one line instead of breaking at the arrow.
- `.ledger dd { margin: 0; color: var(--muted); }` – `<dd>` has a 40px left margin by default; removed. Explanations in muted grey.
- `@media (max-width: 22rem)` – below 352px the results shrink from 1.5rem to 1.3rem. The longest, "Media budget €6k → €240k", is 322px wide at 1.5rem; a 320px screen leaves 288px of text column, and `nowrap` would push the line past the edge (measured: 284px at 1.3rem). From 360px up, the full size fits.
- `.ledger dd a { white-space: nowrap; }` – each context is followed, on a line of its own, by a link to the company's role under Experience ("Posterlounge", `href="#posterlounge"`), with a raised ↓ at the end of the link (next block). The link keeps the underline and the muted colour of the text around it. `nowrap` keeps the link on one line: when the row runs out of space, the whole name moves to the next line, its ↓ with it. The three current names are single words, so at real screen widths the rule changes nothing (measured at 320 to 390px, with and without it). It guards against a name of several words, and against a ↓ alone at the start of a line: CSS puts a soft wrap opportunity before and after every inline-block, even with no space next to it. In a row squeezed to the width of the name, the ↓ wraps on its own without `nowrap`; with it, the ↓ stays next to the name (measured). A `<br>` in the HTML puts the name on its own line.

```css
/* ↓ after the company: the link stays on this page – superscript and in accent, like the footnote numbers */
.ledger .jmp { display: inline-block; width: 0.6em; height: 0.6em; margin-left: 0.1em; position: relative; top: -0.5em; color: var(--accent); }
```

In the HTML, the company name is followed by `<span class="jmp">` with an inline SVG, still inside the link: the same downward arrow as in the jump control. It says where the link goes – down the page, to the role under Experience. Links that leave the site carry the conventional sign for that instead, an arrow pointing up and to the right (↗, next section). Like →, the ↓ is not in the font subset, so it is drawn. The SVG is `aria-hidden`, so the link's name stays the company name.

- `.ledger .jmp`:
  - `display: inline-block;` – a box in the line that accepts width and height, like `.arr`.
  - `width: 0.6em; height: 0.6em;` – a square of 0.6 times the explanation's 18px: 10.8px (measured). In em, so it follows the text size.
  - `margin-left: 0.1em;` – a hair of space after the name.
  - `position: relative; top: -0.5em;` – superscript. The box keeps its place in the line – an inline-block with no text inside sits with its bottom edge on the baseline, and its 0.6em fit within the line – and `top: -0.5em` draws it 0.5em (9px) higher. Relative positioning moves only the drawing, never the layout: the line keeps its height (measured: 27.9px, as without ↓), and the arrow's bottom edge ends up 9px above the baseline of the name.
  - Why not `vertical-align: 0.5em`, the usual way to raise a box: it moves the box in the layout, so the line grows to make room – the ↓ reached 2.8px above the link's box and made each line 0.8px taller (measured: 27.9 → 28.7px). Negative margins do not help either: an inline-block that holds no text has its *bottom margin edge* as baseline, so a negative bottom margin lifts that baseline into the box and the arrow drops below the text.
  - `color: var(--accent);` – bordeaux. Raised and in the accent colour, the ↓ looks like the footnote numbers: on this site, that combination marks a jump within the page. The SVG draws in `currentColor` (the svg rule follows in the next section), so this one declaration colours it, while the name keeps the muted colour of the text.
- **Why the underline stops before the ↓.** The link's underline is a text decoration. Decorations propagate to the text of the element's inline descendants, but not into atomic inline-level boxes – inline-blocks, images, inline tables. The `.jmp` is an inline-block, so the underline ends under the last letter of the name and does not run on through the margin and under the arrow. On hover the underline turns bordeaux, the colour the ↓ already has.

## Links that leave the site

```css
/* ↗ after a link that leaves the site: it opens in a new tab. Quieter than the ↓ – muted, in accent on hover */
.newtab { display: inline-block; width: 0.55em; height: 0.55em; margin-left: 0.1em; position: relative; top: -0.5em; color: var(--muted); }
a:hover .newtab, a:focus-visible .newtab { color: var(--accent); }
.nw { white-space: nowrap; }                     /* the last word and its ↗ stay together */
.newtab.sym { width: 0.8em; height: 0.8em; top: -0.42em; }   /* envelope and pin: more detail than the ↗ … */
.newtab.sym svg { stroke-width: 1.5; }                       /* … drawn in the same line weight */
.ledger .jmp svg, .newtab svg { display: block; width: 100%; height: 100%; fill: none; stroke: currentColor; stroke-width: 2.2; stroke-linecap: round; stroke-linejoin: round; overflow: visible; }
```

Twenty-seven links lead off the site: twelve company websites and the two Liora course pages in Experience, GitHub and Demo in Projects, LinkedIn, GitHub and the map in Contact, "Verify credential" and "Course page" in Sources. They open in a new tab (`target="_blank"`), so peterstieg.com stays open behind them; `build.py` writes all of them with one helper, `offsite()` ([chapter 1](01-build.md)). The end of such a link reads `YOUniversal <span class="nw">Media<span class="newtab"><svg …></svg><span class="sr-only"> (opens in a new tab)</span></span></span>`: the last word and the marker share a span, and the marker holds a drawn ↗ (`aria-hidden`) and the words for screen readers. The mail link, the menus, the language switch and the legal pages stay in the same tab and carry no marker.

- `.newtab` – the ↗, built like the ↓. Named `newtab`, not `ext` for "external": on phones `site.js` already gives the header a state class `ext` (see Sections), and a rule `.ext` – one class, written later in the file – would also hit the header and override `.top`: it lost its sticky position (found before release). Class names share one namespace across the stylesheet and the script.
  - `display: inline-block; width: 0.55em; height: 0.55em; margin-left: 0.1em;` – a square box in the line, a hair of space after the word. 0.55em is 9.9px next to body text and 8.4px in the smaller technology line and in Sources (measured).
  - `position: relative; top: -0.5em;` – superscript, the technique of the ↓: the box keeps its place on the baseline and is only drawn 0.5em higher, so the line keeps its height (measured: 27.9px with and without the ↗). The hidden words inside the box are absolutely positioned, like the "to" of `.arr`: they form no line, so the box still has no text of its own and sits with its bottom edge on the baseline.
  - `color: var(--muted);` – grey, not bordeaux.
- **Why quieter than the ↓.** Twenty-six arrows on one page can clutter it, so the ↗ is deliberately the quieter of the two markers: muted instead of accent, and 0.55em instead of 0.6em. The colour also keeps the vocabulary apart: the accent superscripts – the footnote numbers and the ↓ – stay on this page; the muted ↗ leaves it. Muted still reaches 6.4:1 against the paper (7.3:1 in dark mode), far above the 3:1 that WCAG asks of graphics.
- As with the ↓, the underline stops under the last letter: an inline-block takes no text decoration from the link.
- `a:hover .newtab, a:focus-visible .newtab { color: var(--accent); }` – while the link is hovered or has keyboard focus, its ↗ turns bordeaux, together with the underline (`a:hover`) or next to the focus ring. The selector starts at the link: any `.newtab` inside an `a` in that state. (0,2,1) beats `.ext` (0,1,0).
- `.nw { white-space: nowrap; }` – keeps the last word and its ↗ on one line. An inline-block is a soft wrap opportunity on both sides (see `.ledger dd a` above), so without the span the browser may break between the word and the arrow, and the ↗ starts a line on its own. Measured at 320 to 390px, in steps of 5px: depending on the width, it happened after "GitHub", "credential", "page" and "GmbH" (the legal form, then still part of the company names). A word joiner (U+2060), the character that forbids a break between its neighbours, did not prevent it in Chromium (measured): the wrap opportunity at an inline-block exists even next to characters that would normally suppress one. `nowrap` on a span around both removes every wrap opportunity inside it; the space before the last word stays outside the span, so the line can still break there, and the word moves down together with its arrow. With the rule, no ↗ starts a line at any of those widths, on either page (measured).
  - Every figure pair around a drawn arrow sits in the span too (since 01.12.2026): "€6k → €240k", "13,2 → 12,8 %" – in the ledger and in every Result line. The arrow is an inline-block like the ↗, so a line broke beside it; in the span the pair moves down as one. `t()` in `build.py` sets the span (01-build, section 13).
  - The note under Posterlounge's steps uses the span for its date range (since 26.11.2026): "07/2017 – 09/2017" has two spaces, and the line broke at one of them – on the English page from 1024 px, the German one at 360 px. In the span, the dates move down as one; checked at 360, 390, 412, 820, 1024, 1280 and 1440 px.
  - Only the last word, not the whole link as in `.ledger dd a`: the ledger links are single words, while a link text such as "Brandible by KSi International" would move to the next line as one piece and leave a gap at the end of the line before it.
- `.newtab.sym` – the envelope after the mail address and the pin after the city (Contact) sit in the same box as the ↗, with the class `sym` added. A drawn symbol has more detail than an arrow: at 0.55em the envelope's flap and the hole in the pin closed up into blots (measured in a screenshot at 2× resolution). 0.8em – 14.4px next to body text – keeps both legible; `top: -0.42em` lowers the larger box a little, so its top lines up with the ↗ in the rows above. Two classes, (0,2,0), beat `.newtab` alone, (0,1,0), whatever the order in the file.
  - `.newtab.sym svg { stroke-width: 1.5; }` – the larger box would also thicken the line: 2.2 units on 14.4px are 2px. 1.5 units come to 1.35px, the weight of the ↗'s 1.4px, so the four marks in Contact look like one set.
- `.ledger .jmp svg, .newtab svg` – one rule for both markers, with the declarations of `.arr svg` (see Drawn arrows): a block that fills the span, a line drawing in `currentColor` with round ends, `overflow: visible` for the caps at the edge.
  - `stroke-width: 2.2;` – in viewBox units. Both 16-unit viewBoxes are drawn small: 2.2 units come to about 1.5px on the 10.8px ↓ and 1.4px on the 9.9px ↗. The jump control draws the same ↓ at 1.1rem with 1.8 units, about 2px; the much smaller markers need more units for a visible line.

## Fields of work

```css
/* fields of work */
.fields { display: grid; gap: 1.75rem 2.5rem; }
@container body (inline-size >= 34rem) { .fields { grid-template-columns: 1fr 1fr; } }
.fields p { margin: 0; color: var(--muted); }
```

- `.fields` – the four P⁴ fields as a grid: one column, two equal columns once the content column is at least 34rem (544px) wide. `1fr 1fr` splits the free space in half.
- `@container body (inline-size >= 34rem)` – a **container query**: like a media query, but it asks about the nearest ancestor that is a container named `body` – the `.body` column (see Sections) – instead of the window. `inline-size >= 34rem` is the range syntax: no `min-` prefix, and no gap between ranges as with `max-width: 47.99rem`. rem in a container query refers to the root element's font size; the site sets none, so it is the visitor's default, as in a media query.
- Until 17.11.2026 a media query, `min-width: 40rem`, decided. Measured at 768px: the content column is 472px, and P⁴ stood in two columns of 216px; now in one of 472px. At 810px one column of 514px; at 900px two. On phones and wide screens nothing changes: on a phone the column is the screen minus its gutters, on a wide screen 42rem.
- `.fields p` – (0,1,1) beats the default `:where(.body) p` (0,0,1). Spacing comes from the grid gap instead of margins.

## Experience timeline

```css
/* experience timeline */
.roles { list-style: none; margin: 0; padding: 0; }
.role { display: grid; gap: 0.2rem 1.5rem; padding-bottom: 2rem; }
.role + .role { padding-top: 2rem; border-top: 1px solid var(--line); }
.role:last-child { padding-bottom: 0; }
@container body (inline-size >= 30rem) { .role { grid-template-columns: 9.5rem 1fr; } }
```

- `.roles` – the `<ol reversed>` loses its numbers, margin and indent.
- `.role` – each job is a grid: date and content stacked, side by side (`9.5rem 1fr`) once the content column is at least 30rem (480px) wide – the container query of P⁴, with its own threshold. 2rem of space below.
  - Until 17.11.2026 a media query, `min-width: 36rem`. Measured at 768px: the role text had 296px next to the dates; now dates and text stack in 472px. At 810px the column is 514px: 152px of dates, 338px of text. From 900px both grids have two columns.
- `.role + .role` – the adjacent sibling combinator: a `.role` directly after another `.role`. Every role except the first gets a line and space above, so lines appear only *between* roles.
- `.role:last-child { padding-bottom: 0; }` – no trailing space after the last role.

```css
.when {
  margin: 0; color: var(--muted); font-size: 0.95rem;
  font-variant-numeric: tabular-nums; padding-top: 0.15rem; white-space: nowrap;
}
.when .dur { font-size: 0.85rem; }               /* the duration, on its own line under the dates */
.role h3 { margin-bottom: 0.1rem; }
.org { margin: 0 0 0.5rem; }
.org .place { color: var(--muted); }
.ctx { margin: 0 0 0.6rem; color: var(--muted); font-size: 1rem; }
/* reached from the ledger: dates and title in accent */
.role:target > .when, .role:target > div > h3 { color: var(--accent); }
```

- `.when` – the date column:
  - `margin: 0;` – no paragraph margin; the grid gap alone separates date and title when they stack on phones.
  - `color: var(--muted); font-size: 0.95rem;` – quieter than the job title.
  - `font-variant-numeric: tabular-nums;` – 05/2025 and 11/2023 take the same width.
  - `padding-top: 0.15rem;` – lowers the smaller date text so it lines up with the larger h3 next to it.
  - `white-space: nowrap;` – a date range never wraps.
- `.when .dur` – the length of the role, in words ("5 years 9 months"), on a line of its own under the dates. `build.py` counts it, and `site.js` recounts the running role when the page loads ([chapter 1](01-build.md), [chapter 4](04-js.md)). The line break is a `<br>` in the HTML, which also keeps dates and duration apart in plain text.
  - `font-size: 0.85rem;` – 13.6px, a step below the 0.95rem dates. Colour, tabular digits and `nowrap` are inherited from `.when`. In rem, so the size does not depend on the 0.95rem of `.when` around it.
  - `nowrap` and `<br>` do not conflict: `nowrap` removes the soft wrap opportunities, the places where the browser *may* break; a `<br>` is a forced break and still applies. A duration with two-digit months such as "3 years 11 months", the widest form, is 113px wide, 116px in German ("3 Jahre 11 Monate"), and fits the 152px of the 9.5rem column (measured).
- `.role h3 { margin-bottom: 0.1rem; }` – job title close to the company line.
- `.org` – the company line, 0.5rem above the next line. `.org .place` – the city, muted.
- `.ctx` – a context line (industry, size), muted at 1rem, 0.6rem above the tree. Both margins apply because `:where(.body) p` is weaker than any class.
- `.role:target > .when, .role:target > div > h3` – the three roles that the ledger links to carry an `id` (`posterlounge`, `brandible`, `e-service-check`). After a click on "· Brandible", the URL ends in `#brandible`, `:target` matches that `<li>`, and its dates (the duration included, which inherits the colour) and job title turn bordeaux: you see at once which entry the figure belongs to. The same idea as `.notes li:target` in the footnotes, with no JavaScript.
  - The child combinators `>` limit the colour to the role's own date (a direct child of the `<li>`) and its own title (the `h3` in its `<div>`). No role holds another `.when` or `h3` – the steps behind a disclosure below are tree items with their own classes – so descendant selectors would colour the same elements today; the `>` names exactly the two that are meant.
  - On phones, `scroll-margin-top` lets the target land below the stuck section heading (see Sections).

```css
/* behind a disclosure: the titles within one role (Posterlounge), the positions one entry sums up (2010–2014) */
.more { margin-top: 0.75rem; }
.more summary {
  display: inline-flex; align-items: center; gap: 0.5em;
  list-style: none; cursor: pointer; color: var(--muted); font-size: 1rem;
}
.more summary::-webkit-details-marker { display: none; }
.more summary::before {                           /* a chevron: points right, turns down when open */
  content: ""; width: 0.42em; height: 0.42em; margin-top: -0.1em;
  border-right: 1.5px solid currentColor; border-bottom: 1.5px solid currentColor;
  transform: rotate(-45deg);
}
.more[open] summary::before { transform: rotate(45deg); margin-top: -0.3em; }
.more summary:hover { color: var(--ink); }
@media (prefers-reduced-motion: no-preference) { .more summary::before { transition: transform 0.2s, margin 0.2s; } }
```

Two entries in the timeline hold more than their tree shows. Posterlounge is one role with four titles: below its tree, a `<details class="more">` whose `<summary>` reads "Three promotions" opens them, with a note on the freelance work before them. The years 2010–2014 appear as one entry, "Six companies · Rome"; its disclosure, "Six positions", opens the single positions. A click opens either; both hold the same kind of list (see the next block). `<details>` is the browser's built-in disclosure: it opens and closes without JavaScript, keyboard and screen readers included, and the browser sets the attribute `open` on the element while it is open. No rule shows or hides the content: a closed `<details>` renders only its `<summary>`.

- `.more { margin-top: 0.75rem; }` – space between the entry's tree and the disclosure.
- `.more summary`:
  - `display: inline-flex; align-items: center; gap: 0.5em;` – the chevron and the label in a row, centred vertically, half an em apart. *Inline*-flex makes the summary only as wide as its content. By default a `<summary>` is block-level, and the whole width of the column would be clickable.
  - `list-style: none;` – browsers draw the default triangle as the list marker of the summary, which by default is `display: list-item`. Only list items get markers, so `inline-flex` alone already removes it; `list-style: none` makes the intent explicit.
  - `cursor: pointer; color: var(--muted); font-size: 1rem;` – the hand cursor, quiet colour and size, like `.ctx`.
- `.more summary::-webkit-details-marker { display: none; }` – older Safari versions draw the triangle with a pseudo-element of their own, which neither `display` nor `list-style` removes.
- `.more summary::before` – a chevron drawn with CSS, in the same spirit as the tree lines:
  - `content: ""; width: 0.42em; height: 0.42em;` – an empty square. As a flex item, the pseudo-element is blockified, so `width`, `height` and `transform` apply – on an ordinary inline box they would not.
  - `border-right: 1.5px solid currentColor; border-bottom: 1.5px solid currentColor;` – only two sides drawn: an L with its corner at the bottom right. In `currentColor`, so it follows the summary's colour on hover.
  - `transform: rotate(-45deg);` – turned 45° anticlockwise, the corner points right: ›.
  - `margin-top: -0.1em;` – an optical correction that lifts the shape a little. Turned like this, the two strokes lie symmetrically around the middle of the square.
- `.more[open] summary::before { transform: rotate(45deg); margin-top: -0.3em; }` – while open, turned the other way: the corner points down. The visible strokes now lie in the lower half of the square, so the shape is lifted further.
- `.more summary:hover { color: var(--ink); }` – label and chevron in ink.
- `@media (prefers-reduced-motion: no-preference) { … }` – the turn is animated only for visitors who have not asked for less motion: the browser interpolates between the two rotations (and margins) in 0.2s. Everyone else gets the instant switch. This is the pattern of `scroll-behavior` in the base rules – motion added only under `no-preference` – while the jump control uses the opposite one: transitions by default, removed under `reduce`. Both work; adding motion only under `no-preference` also leaves browsers that don't know the media feature without it.

```css
.more .tree { margin-top: 0.5rem; }              /* the steps inside one entry, newest first */
.more .tree li { padding-bottom: 0.45rem; }
.more .tree .at { color: var(--muted); font-size: 0.95rem; font-variant-numeric: tabular-nums; }   /* dates · duration */
.more .note { margin: 0.1rem 0 0; padding-left: 1.7em; color: var(--muted); }   /* the indent of .tree li: in line with the step titles */
.more .note span { font-size: 0.95rem; }
```

Both disclosures hold one list, built by the same function in `build.py` (see [chapter 1](01-build.md)): an `<ol class="tree" reversed>` with one `<li>` per step – its title, for the positions followed by the company, and on a second line its dates and length. The steps run newest first, like the timeline: from "Head of Marketing" down to "SEO Manager Italy", from the positions of 2014 back to 2010. `reversed` makes the list count down, as the timeline's `<ol class="roles" reversed>` does. The numbers are never shown, so nothing changes on screen; the attribute keeps the list's numbering in line with its order for anything that reads it, such as a screen reader. The three `.tree` rules serve both lists; the last two, `.more .note` and its `span`, only Posterlounge's, the one disclosure with a note.

- `.more .tree { margin-top: 0.5rem; }` – job titles are terms people search for; behind the disclosure they are part of the page's text without lengthening the entry. The list is ordered because the steps follow one another, and the tree rules draw it with the same lines as the facts above it (see #JobAlert tree); `list-style: none` in `.tree` removes the numbers as it removes bullets. The rule itself only sets the space below the summary: 0.5rem (8px, measured) instead of the 0.35rem of `.tree`, which it beats at (0,2,0) against (0,1,0).
- `.more .tree li { padding-bottom: 0.45rem; }` – each step has two lines, title and dates; a little more space than the 0.2rem of `.tree li` keeps the steps apart. The branch lines follow: `::before` runs the full height of each item, padding included.
- `.more .tree .at` – the second line of a step, set like the timeline's dates: muted, 0.95rem, digits of equal width so the ranges line up. Unlike `.when` it may wrap – on a narrow phone "10/2017 – 10/2018 · 1 year 1 month" does not always fit on one line, and `.when`'s `nowrap` would push it past the edge.
- The company after a position's title needs no rule of its own: it sits in `<span class="muted">`, the utility class for secondary text (see Sections). A `&nbsp;` before the span keeps its dot on the line of the title, as in the company line of a role (`.org .place`). The promotions stay within one company and show none.
- `.more .note` – the one line after Posterlounge's list (since 25.11.2026): "Started early: freelance SEO until the move to Germany · 07/2017 – 09/2017". A `<p>` inside the `<details>`, not a step, so it has no branch line.
  - `padding-left: 1.7em` – the indent of `.tree li`, so the note starts where the step titles start. Both measure the `em` at the body's 1.125rem, so the two match to the pixel – also in print, where the body drops to 11pt. That is why the paragraph keeps the body size and only its `<span>` is set smaller: an `em` in `padding` counts in the element's own font size, and at 0.95rem the same 1.7em came out 4.8px short (measured at 390 and 1280 px).
  - `margin: 0.1rem 0 0` – the last step already brings 0.45rem of padding below it; the note adds a little, and no margin below, where the `<details>` ends. The rule sets all four sides, so the `<p>` margin from `:where(.body) p` (see Sections) does not apply: `.more .note` weighs (0,2,0), the `:where()` rule only (0,0,1).
  - `color: var(--muted)` – secondary information, like the dates of a step.
- `.more .note span { font-size: 0.95rem; }` – the size of `.at`. The line spacing follows the paragraph, at body size – the same as for the dates inside a step, whose `<span class="at">` sits in an `<li>` at body size. A note that wraps, as on a phone, keeps the rhythm of the list above it.

Opening a disclosure makes the page taller, so `site.js` redraws the minimap on every `toggle` event, and opens all disclosures before printing (see [chapter 4](04-js.md)).

## Projects

```css
/* projects */
.group + .group { margin-top: 2.5rem; }
.group > h3 { color: var(--muted); font-weight: 400; font-size: 1rem; margin-bottom: 1rem; }
.projects { list-style: none; margin: 0; padding: 0; display: grid; gap: 1.4rem; }
.projects h4 { margin: 0 0 0.15rem; font-size: 1.125rem; font-weight: 700; }
.projects p { margin: 0; }
.projects .stack { color: var(--muted); font-size: 0.95rem; margin-top: 0.2rem; }
```

- `.group + .group` – space between the two project groups, again only between.
- `.group > h3` – group headings as quiet labels: muted, regular weight, 1rem. They label; the project titles carry the weight.
- `.projects` – list reset, then `display: grid; gap: 1.4rem`. A grid gap instead of margins on list items: the space exists only between items, never before the first or after the last.
- `.projects h4` – the project title.
- `.projects p { margin: 0; }` – removes the paragraph default; (0,1,1) beats `:where(.body) p`.
- `.projects .stack` – the technology line, muted and smaller. At (0,2,0) it beats `.projects p` (0,1,1), so its `margin-top: 0.2rem` applies.

## Education

```css
/* education */
.facts { margin: 0; }
.facts div { display: grid; gap: 0.1rem 1.5rem; padding-block: 0.75rem; border-top: 1px solid var(--line); }
.facts div:first-child { border-top: 0; padding-top: 0; }
@container body (inline-size >= 30rem) { .facts div { grid-template-columns: 9.5rem 1fr; } }
.facts dt { color: var(--muted); font-size: 0.95rem; font-variant-numeric: tabular-nums; padding-top: 0.15rem; }
.facts dd { margin: 0; }
.lines { list-style: none; margin: 0; padding: 0; }    /* languages: one per line */
```

- `.facts` – another `<dl>` with div-wrapped pairs. Contact uses the same list – Email, LinkedIn, GitHub, Based in – so it needs no rules of its own (the line before it, `<p class="ask">`, is a plain paragraph of the column), and the two sections share one look: a label column, a value column, a line between the rows.
- `.facts div` – each row a grid, ruled with a line above.
- `.facts div:first-child` – no line and no top padding on the first row, so the list starts flush with the section heading.
- From a content column of 30rem, `9.5rem 1fr` – the same container query and the same column width as the experience dates, so the years in Education line up with the dates in Experience (until 17.11.2026 a media query, `min-width: 36rem`).
- `.facts dt` – the year or label: muted, smaller, tabular digits, lowered 0.15rem like `.when`.
- `.facts dd { margin: 0; }` – removes the default indent.
- `.lines` – the languages, one per line: the body of their own section since 22.11.2026, a `<ul class="lines">` (until then the value of the last row here, which is why the rule still stands in this block). A list rather than lines separated by `<br>`, because the five languages are a list: the markup says what they are, the CSS decides how they look. Bullets, margins and the 40px indent are removed, so the list looks like plain lines of text that start where every section's content starts.

## Dictionary entry

```css
/* dictionary entry: the word on GitHub, defined like Merriam-Webster, Duden or Treccani would */
.entry { margin: 0 0 1.75rem; }
.hw { margin: 0 0 0.4rem; display: flex; flex-wrap: wrap; align-items: baseline; gap: 0.1rem 0.8rem; }
.hw dfn { font-style: normal; font-weight: 700; font-size: clamp(1.7rem, 4.4vw, 2.3rem); line-height: 1.15; }
@media (max-width: 47.99rem) { .hw dfn { font-size: 1.5rem; } }   /* phones: below the section heading above it */
.hw .syl { color: var(--muted); font-weight: 400; margin: 0 0.03em; }
.pos { font-style: italic; color: var(--muted); }
.ety { color: var(--muted); font-size: 1rem; }
.def { margin: 0; font-size: 1.25rem; line-height: 1.5; }
.ety i { font-style: italic; }
```

The Profile section opens like a dictionary entry: headword with syllable dots, part of speech, etymology, definition.

- `.entry` – the wrapper, 1.75rem of space below.
- `.hw` – the headword line:
  - `margin: 0 0 0.4rem;` – keeps the definition close to its headword.
  - `display: flex;` – headword, part of speech and etymology become flex items. Whitespace between flex items is not rendered, so the spaces in the HTML vanish and `gap` controls the spacing instead.
  - `flex-wrap: wrap;` – on narrow screens, "noun" and the etymology move to the next line instead of squeezing the headword.
  - `align-items: baseline;` – the large headword and the small labels share a baseline, as in a printed dictionary.
  - `gap: 0.1rem 0.8rem;` – a small row gap when wrapped, 0.8rem between items.
- `.hw dfn` – `<dfn>` marks the term being defined. Browsers italicize it by default, so `font-style: normal` undoes that. Bold, fluid between 1.7rem and 2.3rem, line height 1.15.
- `@media (max-width: 47.99rem) { .hw dfn { font-size: 1.5rem; } }` – phones: a fixed 24px. The clamp never goes below 1.7rem (27.2px), and on a phone the headword would outrank the section heading above it, "01 Profile" at 26px (see Sections). A media rule of its own, right after `.hw dfn`: both weigh (0,1,1), so the later one wins below 48rem. Placed before it, the base rule would override it at every width (measured on a 390px screen: 24px).
- `.hw .syl` – the middle dots between syllables (mar·ke·tin·ker·er): muted, regular weight inside the bold word, with a hair of space (0.03em) on each side.
- `.pos` – the part of speech ("noun"), italic and muted, as dictionaries set it. One of the two reasons the italic font file loads.
- `.ety` – the etymology "[marketer × tinkerer]", muted, at 1rem.
- `.def` – the definition at 1.25rem, `margin: 0`. The space below the entry comes from `.entry` alone.
- `.ety i { font-style: italic; }` – `<i>` is italic by default, so this repeats the default. It also sits after `.def`, apart from the other `.ety` rule.

## P⁴

```css
/* P⁴ */
.sec > h2 sup { font-size: 0.62em; line-height: 0; vertical-align: 0.55em; margin-left: 0.04em; }
.fields h3 { font-size: 1.375rem; margin-bottom: 0.25rem; }
```

- `.sec > h2 sup` – the 4 in the heading "P⁴". The HTML uses `P<sup>4</sup>` rather than the character ⁴, which the font subset doesn't contain.
  - `font-size: 0.62em;` – 62% of the heading size.
  - `line-height: 0;` – the browser's default `vertical-align: super` raises the box and can make its line taller, so lines with a superscript get uneven spacing. With a line height of zero, the raised box adds nothing to the line's height.
  - `vertical-align: 0.55em;` – raises it by 0.55em of the superscript's own, already reduced, size.
  - `margin-left: 0.04em;` – a hair of space after the P.
  - The list of the jump control repeats the first three values for its own "P⁴" (see the jump control section).
- `.fields h3` – the four field names, larger than other h3s.

## #JobAlert tree

```css
/* #JobAlert tree: ├── and └── drawn with borders, so they align in any font */
.tree { list-style: none; margin: 0.35rem 0 0; padding: 0; }
.tree li { position: relative; padding-left: 1.7em; margin: 0; padding-bottom: 0.2rem; }
.tree li::before {
  content: ""; position: absolute; left: 0.3em; top: 0; bottom: 0;
  border-left: 1px solid var(--muted);
}
.tree li:last-child::before { bottom: auto; height: 0.8em; }
.tree li::after {
  content: ""; position: absolute; left: 0.3em; top: 0.8em; width: 0.95em;
  border-top: 1px solid var(--muted);
}
.tree .k { font-weight: 700; }
```

Each role lists its key facts as a file tree, the way the Unix `tree` command prints folders. The lines are drawn with CSS instead of the characters ├── and └──. Those characters are not in the Latin subset, so the browser would borrow them from a fallback font with different proportions. And their vertical strokes only join up from row to row when the glyphs fill the whole line height – with a line height of 1.55 they would leave gaps. Borders are drawn by the browser itself and line up in any font at any line height.

- `.tree` – list reset, a little space above.
- `.tree li`:
  - `position: relative;` – makes the item the containing block for its absolutely positioned pseudo-elements.
  - `padding-left: 1.7em;` – room for the lines; in em, so it scales with the text.
  - `margin: 0; padding-bottom: 0.2rem;` – the space between items is padding, inside the item, so the vertical line runs through it and meets the next item's line.
- **Pseudo-elements.** `::before` and `::after` create two extra boxes inside an element, before and after its content, without any markup. They exist only when `content` is set – here to an empty string.
- `.tree li::before` – the vertical line:
  - `content: ""; position: absolute;` – an empty box taken out of the flow.
  - `left: 0.3em; top: 0; bottom: 0;` – setting both `top` and `bottom` stretches the box over the full height of the item, padding included.
  - `border-left: 1px solid var(--muted);` – the box has no width; its left border is the line.
- `.tree li:last-child::before { bottom: auto; height: 0.8em; }` – on the last item, the vertical line stops at 0.8em, where the horizontal branch starts. That turns ├ into └.
- `.tree li::after` – the horizontal branch: from `left: 0.3em`, `width: 0.95em`, drawn as a top border at `top: 0.8em` – about the middle of the first text line (1.55 × 18px = 27.9px line height, half of that is 0.78em). It ends 0.45em before the text.
- `.tree .k { font-weight: 700; }` – the key with its colon ("Scope:", "Result:").

**The colon is text, not generated content.** The HTML writes it into the key: `<span class="k">Scope:</span>`. A `content` value on `::before` or `::after` is drawn, but it is not part of the document's text. It is not in the DOM, so `textContent` doesn't contain it; a selection copied to the clipboard leaves it out; and a program that reads the HTML without applying CSS – a search engine's parser, a tool that extracts a page's plain text – never sees it at all. With the colon generated in CSS, a copied line reads "Result 17 shops in 12 languages" (measured with a generated colon). Screen readers do announce generated content; the text of the page still lacks it. Punctuation that belongs to the sentence therefore goes into the HTML. Generated content suits what is decoration only – the tree lines, the chevron of the disclosures – or what should stay out of the text on purpose, like the i of the toggletip (see Toggletips).

## Drawn arrows

```css
/* drawn arrow: → is not part of Atkinson Hyperlegible */
.arr { display: inline-block; width: 0.95em; height: 0.62em; margin: 0 0.12em; vertical-align: 0.06em; }
.arr svg { display: block; width: 100%; height: 100%; fill: none; stroke: currentColor; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; overflow: visible; }
.ledger dt .arr svg { stroke-width: 2.1; }
```

The arrow in "€6k → €240k" is a small inline SVG in `<span class="arr">`, followed inside the span by `<span class="sr-only">to</span>`; the SVG itself is `aria-hidden`. The word is real text: screen readers read "to", a copied selection reads "€6k to €240k" (measured), and so does a parser that never applies CSS. The → character is missing from the font files, so a fallback font would draw it, with its own weight and size.

- `.arr`:
  - `display: inline-block;` – sits in the line of text and accepts width and height.
  - `width: 0.95em; height: 0.62em;` – in em, so the arrow scales with its text: small in the timeline, large in the ledger figures.
  - `margin: 0 0.12em;` – a little space on both sides.
  - `vertical-align: 0.06em;` – lifts the box slightly off the baseline, so the arrow's center sits at about half the height of capitals and digits.
- **The hidden word inside the box.** `.sr-only` sets `position: absolute`, so the word is out of the flow: it takes no room in the 0.95em box and leaves the arrow's size and position as they are (measured: the same pixels as an arrow without the word). Two details depend on that:
  - The baseline. An inline-block's baseline is the baseline of its last line of text; with no line of text inside, it is the bottom edge. The SVG is a block, and an absolutely positioned element creates no line, so `.arr` still has no line of text, and `vertical-align: 0.06em` still lifts its bottom edge. A plain "to" inside the box would form a line, move the baseline and spill out of the 0.95 × 0.62em box.
  - The place of the 1px box. It has no `top` or `left`, so it stays at its static position – where it would have been in the flow: directly below the SVG, at the arrow's lower left corner (measured). `clip-path` cuts it down to nothing there.
- `.arr svg`:
  - `display: block;` – an `<svg>` is inline by default and sits on the baseline with room for descenders below it. As a block it fills the span exactly.
  - `width: 100%; height: 100%;` – fills the span.
  - `fill: none; stroke: currentColor;` – a line drawing in the current text color: ink in a figure, muted in a muted line.
  - `stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round;` – line weight in viewBox units, rounded ends.
  - `overflow: visible;` – an SVG clips at its viewBox by default; this keeps round line caps near the edge from being cut off.
- `.ledger dt .arr svg { stroke-width: 2.1; }` – inside the big bold ledger figures, a heavier stroke matches the bold digits. (0,2,2) beats `.arr svg` (0,1,1).

## Footnotes

```css
/* footnotes */
.fnref { font-size: 0.68em; line-height: 0; vertical-align: 0.6em; margin-left: 0.08em; }
.fnref a { text-decoration: none; color: var(--accent); font-weight: 700; padding: 0 0.1em; }
.fnref a:hover { text-decoration: underline; }
.notes { margin: 0; padding-left: 1.4em; color: var(--muted); font-size: 0.95rem; display: grid; gap: 0.5rem; }
.notes li::marker { color: var(--ink); font-weight: 700; }
.notes .back { text-decoration: none; color: var(--accent); font-weight: 700; margin-right: 0.15em; }
.notes li:target { color: var(--ink); }
```

The Education section has footnote numbers (`<sup class="fnref">`) that link to the Sources section, and back links (`^`) that return to the text.

- `.fnref` – the same superscript technique as P⁴: smaller (0.68em), `line-height: 0` so the line spacing stays even, raised by 0.6em, a hair of space before.
- `.fnref a` – no underline (a raised number is clearly a reference), bordeaux, bold, and `padding: 0 0.1em` to widen the tiny target a little.
- `.fnref a:hover { text-decoration: underline; }` – the shorthand switches the underline on and resets its color to `currentColor`, here the accent.
- `.notes` – the ordered list of sources:
  - `margin: 0; padding-left: 1.4em;` – list numbers (markers) are drawn outside the item's box, in the list's left padding; 1.4em leaves room for them.
  - `color: var(--muted); font-size: 0.95rem;` – quieter than body text.
  - `display: grid; gap: 0.5rem;` – even spacing between sources. List items inside a grid keep `display: list-item` (measured), so their numbers still render.
- `.notes li::marker` – `::marker` is the pseudo-element for a list item's number or bullet. Only a few properties work on it (color, font properties, `content` and a few more). Ink and bold numbers against the muted text.
- `.notes .back` – the `^` back link: no underline, bordeaux, bold, a little space after it.
- `.notes li:target` – `:target` matches the element whose `id` equals the URL fragment. Click footnote 1, the URL ends in `#fn-ds`, and that list item switches from muted to ink: a highlight for the note you came to read, with no JavaScript.

## 404 page

```css
/* 404 */
.lost { padding-block: clamp(3.5rem, 13vh, 8.5rem) clamp(3rem, 9vh, 6rem); }
.lost .code { margin: 0; font-size: clamp(3rem, 10vw, 6rem); line-height: 1; font-weight: 700; letter-spacing: 0.04em; }
.lost h1 { margin: 0.6rem 0 0.35rem; font-size: clamp(1.3rem, 3.3vw, 2rem); line-height: 1.25; font-weight: 400; }
.dki { font-family: inherit; font-size: inherit; color: var(--accent); }
```

The two 404 pages, `404.html` and `de/404.html`, reuse the hero's rhythm, without docking.

- `.lost` – the same vertical padding as `.hero` (the values are repeated, not shared), so the error page has the start page's proportions. On phones the two part: the hero drops to 2.5rem (see Sections), the 404 keeps its clamps.
- `.lost .code` – the large "404", fluid and bold, with slight letter spacing.
- `.lost h1` – the message, sized like the tagline, in regular weight so it reads as a sentence. The page also reuses `.claim` and `.prompt` from the hero.
- `.dki` – the `{KeyWord:Page}` placeholder (German `{KeyWord:Seite}`), a nod to Google Ads keyword insertion, marked up as `<code>`. Browsers render `<code>` in a monospace font at a smaller size; `font-family: inherit` and `font-size: inherit` make it match the heading, and the accent color marks it.

## Jump control

```css
/* up · sections · down: appears once the name has docked; on wide screens it sits under the minimap.
   site.js points up and down at the section above and below, the middle shows the chapter and opens the list. */
.jump {
  position: fixed; z-index: 5;
  right: max(1rem, calc(env(safe-area-inset-right, 0px) + 1rem));
  bottom: max(1rem, calc(env(safe-area-inset-bottom, 0px) + 1rem));
  display: flex; flex-direction: column;
  width: 2.75rem; border-radius: 999px;
  background: color-mix(in srgb, var(--paper) 92%, transparent);
  -webkit-backdrop-filter: blur(6px); backdrop-filter: blur(6px);
  border: 1px solid var(--line);
  opacity: 0; visibility: hidden; transform: translateY(0.5rem);
  transition: opacity 0.2s, transform 0.2s, visibility 0s linear 0.2s;
}
```

The jump control is a vertical pill at the bottom right with three parts: an arrow up, the chapter number, an arrow down. In the HTML it is a `<nav class="jump">` after the footer, holding a link `.up`, a `<details class="menu">` whose `<summary>` shows the number and opens a list of all eight sections, and a link `.down` ([chapter 2](02-html.md)). `site.js` points the two links at the start of the section above and below and writes the number ([chapter 4](04-js.md)); the CSS draws the pill and its states.

- `position: fixed; z-index: 5;` – fixed to the viewport: out of the flow, unaffected by scrolling. Unlike a sticky element, it has no place in the document at all.
- `right: max(1rem, calc(env(safe-area-inset-right, 0px) + 1rem));` and the same for `bottom` – 1rem from the edges, plus the safe-area inset on phones with rounded corners or a home indicator. `max()` returns the larger argument. As written, the `calc()` can never be smaller than 1rem (insets are never negative), so the `max()` changes nothing; and as with the header, the insets are 0 without `viewport-fit=cover`.
- `display: flex; flex-direction: column;` – the three parts stacked from top to bottom.
- `width: 2.75rem; border-radius: 999px;` – 44px wide, the common minimum size for touch targets. No height: the pill is as tall as its three parts. The radius is the pill trick of the language switch: the browser scales it down to half the width, which gives half-circle ends at the top and bottom.
- `background: …; backdrop-filter: blur(6px); border: 1px solid var(--line);` – the same frosted look as the header.
- `opacity: 0; visibility: hidden; transform: translateY(0.5rem);` – the hidden state: transparent, not interactive, 0.5rem lower.
- `transition: opacity 0.2s, transform 0.2s, visibility 0s linear 0.2s;` – the transitions used when *entering* this hidden state.

**The visibility trick.** `opacity: 0` alone hides the control only for the eye: it stays clickable and keyboard-focusable, so a Tab press could land on an invisible control. `visibility: hidden` takes it out of the tab order, the accessibility tree and mouse hit-testing. But `visibility` cannot fade, and if it switched to `hidden` at once, the fade-out would be cut short. Hence the entry `visibility 0s linear 0.2s`: duration 0, delay 0.2s – it flips to `hidden` only after the 0.2s fade has finished. On the way in, the visible state's `transition` (next rule) has no `visibility` entry, so visibility switches on immediately and the fade-in can be seen. The mechanism behind it: a transition always uses the `transition` value of the state being entered.

```css
.top.docked ~ .jump { opacity: 1; visibility: visible; transform: none; transition: opacity 0.2s, transform 0.2s; }
html:not(.js) .jump { opacity: 1; visibility: visible; transform: none; }
html:not(.js) .jump .down { display: none; }       /* without JavaScript: up to the top and the list */
```

- `.top.docked ~ .jump` – the general sibling combinator `~`: a `.jump` that comes *after* a `.top.docked` element with the same parent – anywhere after it, not only directly. In the HTML, `<nav class="jump">` follows `<header class="top">`, `<main>` and the footer inside `<body>`. When `site.js` adds `.docked` to the header, the control's visibility follows from CSS alone; no script shows or hides it. Apart from the newer `:has()`, selectors can only look at later siblings and at descendants, which is why the control comes after the header in the markup. The declarations: fully opaque, visible, back in place, and transitions without the visibility delay. (0,3,0) beats `.jump` (0,1,0).
- `html:not(.js) .jump` – without JavaScript there is no docking, so the control is simply always visible.
- `html:not(.js) .jump .down { display: none; }` – without JavaScript, nothing updates the down link. The HTML points it at the first section, which is wrong as soon as you have read past it, so it is removed. The other two parts work without a script: up is a plain link to `#top`, and the list is a native `<details>` full of ordinary anchors. The pill then has two parts (measured).

```css
.jump .up, .jump .down, .jump summary {
  display: grid; place-items: center; height: 2.5rem;
  color: var(--ink); text-decoration: none; cursor: pointer;
}
.jump .up { border-radius: 999px 999px 0 0; }
.jump .down { border-radius: 0 0 999px 999px; }
.jump summary {
  list-style: none;
  background: linear-gradient(var(--line), var(--line)) top / 1.25rem 1px no-repeat,
              linear-gradient(var(--line), var(--line)) bottom / 1.25rem 1px no-repeat;   /* short hairlines between the three */
}
.jump summary::-webkit-details-marker { display: none; }
```

- `.jump .up, .jump .down, .jump summary` – the three parts:
  - `display: grid; place-items: center;` – the icon or number in the middle of its part.
  - `height: 2.5rem;` – the same 40px for all three, whatever they contain. The middle shows a number or an icon, and the pill keeps its height either way. Three parts of 40px plus 2px of border make the pill 122px tall; each part is 42px wide inside it (measured).
  - `color: var(--ink); text-decoration: none; cursor: pointer;` – ink icons, no underline, and the hand cursor on all three – the summary included, which is not a link.
- `.jump .up` and `.jump .down` – rounded ends that match the pill: at the top for up, at the bottom for down. The parts have no background, so the rounding is invisible until they get focus: the focus ring follows `border-radius` (see `.jump :focus-visible` below). The pill cannot simply clip its parts with `overflow: hidden` instead – the list opens outside the pill and would be clipped too.
- `.jump summary` – the middle part:
  - `list-style: none;` – no disclosure triangle. As with the "Six positions" disclosure, `display: grid` already removes the marker; `::-webkit-details-marker` in the next rule covers older Safari.
  - `background: linear-gradient(…) top / 1.25rem 1px no-repeat, …` – the two short hairlines between the parts. A border always runs along the full side of its box and would cut the pill into three boxes. A background image can be sized and placed: `linear-gradient(var(--line), var(--line))` is a gradient from one colour to the same colour – a solid image of any size. After the position (`top` or `bottom`; the other axis defaults to the centre), the slash introduces the size: 1.25rem wide, 1px high. `no-repeat` keeps one copy. Two comma-separated layers give the two lines.

```css
.jump .up:hover, .jump .down:hover, .jump summary:hover, .jump .menu[open] summary { color: var(--accent); }
.jump [aria-disabled="true"], .jump [aria-disabled="true"]:hover { color: var(--line); cursor: default; }
.jump :focus-visible { outline-offset: -3px; }
.jump svg { width: 1.1rem; height: 1.1rem; fill: none; stroke: currentColor; stroke-width: 1.8; stroke-linecap: round; stroke-linejoin: round; }
```

- The first rule – bordeaux on hover for all three parts. The summary also stays bordeaux while the list is open (`[open]` on the `<details>`), so the open state is visible.
- `.jump [aria-disabled="true"]` – at the very top there is nothing above, at the very bottom nothing below. `site.js` then sets `aria-disabled="true"` on the link concerned and ignores clicks on it ([chapter 4](04-js.md)). A link has no `disabled` attribute – that exists only for form controls – but `aria-disabled` tells screen readers that it is unavailable, and this rule shows it: the icon in the hairline colour, the default arrow cursor. WCAG exempts inactive controls from its contrast requirements.
  - Why the `:hover` twin: `.jump .up:hover` weighs (0,3,0) and would still turn a disabled arrow bordeaux under the mouse. `.jump [aria-disabled="true"]` is only (0,2,0) – an attribute selector counts like a class. With `:hover` added it reaches (0,3,0) as well and wins by coming later in the file.
- `.jump :focus-visible { outline-offset: -3px; }` – the space before `:focus-visible` makes it a descendant selector: any focused element inside the pill. The parts touch each other and the pill's border, so a ring 3px outside, as the global rule draws it, would run over the neighbours. `-3px` draws it 3px inside the part instead, along its rounded end. (0,2,0) beats the global `a:focus-visible` (0,1,1). The summary gets the same accent ring from the global rule, and this rule moves it inside as well.
- `.jump svg` – outline icons in `currentColor`, slightly heavier (1.8) than the theme icons: the two arrows and the three lines in the middle.

```css
.jump .cur { font-size: 0.9rem; font-weight: 700; color: var(--accent); font-variant-numeric: tabular-nums; }
.jump .cur:empty { display: none; }
.jump .cur:not(:empty) + svg { display: none; }    /* the chapter number once there is one, the lines before */
```

The summary holds a `<span class="cur">` followed by an icon of three lines, like lines of code. `site.js` writes the number of the chapter being read into the span – "01" to "03" – and empties it above the first section and in Contact and Sources, which belong to no chapter.

- `.jump .cur` – the number, set like the heading numbers: accent and tabular digits, here bold and at 0.9rem.
- `.jump .cur:empty { display: none; }` – `:empty` matches an element without any children: no elements, no text, not even a space. An empty span is removed.
- `.jump .cur:not(:empty) + svg { display: none; }` – `+` is the adjacent sibling combinator: the svg directly after a `.cur` that has content. So exactly one of the two shows: the number once there is one, the three lines before – in the hero, and always without JavaScript (measured). No class is toggled; the text of the span alone decides. Specificity (0,3,1): `:not()` counts as its argument.

```css
.jump .menu ol {
  position: absolute; right: calc(100% + 0.5rem); bottom: 0;
  margin: 0; padding: 0.4rem 0; list-style: none;
  max-height: calc(100vh - 6rem); overflow: auto;
  background: var(--paper); border: 1px solid var(--line); border-radius: 0.5rem;
  box-shadow: 0 0.4rem 1.25rem color-mix(in srgb, var(--ink) 14%, transparent);
  font-size: 0.95rem;
}
```

The list of sections opens beside the pill. As with the disclosures in Experience, no rule shows or hides it: a closed `<details>` renders only its summary.

- `position: absolute;` – the `<details>` is not positioned, so the nearest positioned ancestor, the fixed `.jump`, is the reference box.
- `right: calc(100% + 0.5rem);` – a percentage in `right` refers to the width of the reference box. The list's right edge sits one pill width plus 0.5rem in from the pill's right edge: 0.5rem to the left of the pill.
- `bottom: 0;` – the list's lower edge is aligned with the pill's, so it grows upwards, where there is room.
- `margin: 0; padding: 0.4rem 0; list-style: none;` – list reset, a little space at the top and bottom.
- `max-height: calc(100vh - 6rem); overflow: auto;` – on a short screen, such as a phone held sideways, the list never grows taller than the viewport minus 6rem, and the rest scrolls inside it. Counted from a pill 1rem or 1.75rem above the bottom, its top edge stays about 4.25rem or more below the top of the screen, clear of the 3.5rem header.
- `background: var(--paper); border: …; border-radius: 0.5rem; box-shadow: …` – an opaque card like the keys card, with a similar shadow.
- `font-size: 0.95rem;` – the size of the header menu.

```css
.jump .menu a { display: block; padding: 0.35rem 1.1rem 0.35rem 0.9rem; color: var(--muted); text-decoration: none; white-space: nowrap; }
.jump .menu a:hover { color: var(--ink); }
.jump .menu .no { color: var(--accent); font-variant-numeric: tabular-nums; }
.jump .menu .ghost { visibility: hidden; }
.jump .menu sup { font-size: 0.62em; line-height: 0; vertical-align: 0.55em; }
.jump .menu [aria-current] { color: var(--ink); font-weight: 700; }
.jump .menu .contact { margin-top: 0.4rem; padding-top: 0.4rem; border-top: 1px solid var(--line); }   /* outside the numbering */
```

- `.jump .menu a` – each entry is a block, so the whole row is the target, with comfortable padding; muted and without underline, like the header menu.
  - **Why `white-space: nowrap` is essential.** An absolutely positioned box with `width: auto` gets a *shrink-to-fit* width: as narrow as its content allows, but no wider than the space available. That space is computed from the reference box: the pill's 2.75rem minus a `right` offset of 2.75rem + 0.5rem – less than nothing. The list would therefore shrink to its min-content width, the widest single word, and break every entry after each word. `nowrap` makes each entry one unbreakable piece, so the list is as wide as its longest entry. Measured: 137px wide and 293px tall with `nowrap`, 113px and 363px without it.
- `.jump .menu a:hover` – ink.
- `.jump .menu .no` and `.jump .menu .ghost` – the numbers as in the section headings: chapter openers with a bordeaux number, the other sections with their chapter's number made invisible, so all eight titles start at the same x – Contact and Sources with an invisible 00. The numbers are drawn from `data-no` (see the section headings).
- `.jump .menu sup` – the 4 of "P⁴", with the values of `.sec > h2 sup`, minus its hair of margin.
- `.jump .menu [aria-current]` – `site.js` marks the entry of the section being read with `aria-current="location"`: ink and bold. The header menu marks the chapter; this list marks the section itself.
- `.jump .menu .contact` – the last entry, Contact, under a hairline (since 01.12.2026): outside the numbering, as the button in the desktop header. On phones the list is the only menu, so Contact is two taps away there. `margin-top` and `padding-top` give the rule the same air above and below; the border sits on the `<li>`, the link inside keeps its own padding.

```css
@media (prefers-reduced-motion: reduce) { .jump, .top.docked ~ .jump { transition: none; } }
@media (min-width: 74rem) and (min-height: 30rem) {
  .jump { right: calc(1.75rem + (4.25rem - 2.75rem) / 2); bottom: 1.75rem; }
}
```

- `@media (prefers-reduced-motion: reduce)` – no fade and no slide for visitors who asked for less motion. Both selectors are needed: `.top.docked ~ .jump` sets its own `transition` at (0,3,0), which `.jump` alone could not override.
- `@media (min-width: 74rem) and (min-height: 30rem)` – the same condition as the minimap. `right: calc(1.75rem + (4.25rem - 2.75rem) / 2)` comes to 2.5rem: the minimap starts 1.75rem from the edge and is 4.25rem wide, so adding half the difference between minimap and pill width centres the pill under it (measured: both centred on the same pixel column). `bottom: 1.75rem` puts the pill's lower edge 28px above the bottom of the screen; its 122px reach up to 150px. The minimap ends at 10.25rem, 164px, which leaves a 14px gap (measured). Same specificity as the base rule, later in the file, so it wins.

## Footer

```css
/* footer */
.foot { border-top: 1px solid var(--line); padding-block: 2rem 2.5rem; color: var(--muted); font-size: 0.95rem; }
.foot .wrap { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 0.75rem 2rem; }
.foot nav { display: flex; flex-wrap: wrap; gap: 0.5rem 1.25rem; }
.foot a { color: inherit; }
```

The footer holds only the legal links and the copyright, in one `<nav>`.

- `.foot` – a line above, 2rem of padding above and 2.5rem below, muted and smaller text.
- `.foot .wrap` – a wrapping flex row with a single item, the `<nav>`. `justify-content: space-between` puts the free space *between* items; with only one item it acts like `flex-start`, so the links start at the left edge of the column (measured: at 120px in a 1280px window, where the column starts). `flex-wrap` and `gap: 0.75rem 2rem` would only come into play with a second item.
- `.foot nav` – legal links and copyright as a wrapping flex row of their own.
- `.foot a { color: inherit; }` – repeats the global `a { color: inherit; }`; redundant.

## Legal pages

```css
/* legal pages */
.legal { padding-block: 3rem 4rem; }
.legal h1 { font-size: clamp(2rem, 5vw, 2.75rem); line-height: 1.15; margin: 0 0 2rem; }
.legal h2 { font-size: 1.25rem; margin: 2.25rem 0 0.5rem; }
.legal .body { max-width: 40rem; }
.legal address { font-style: normal; }
.legal ul { padding-left: 1.2em; }
```

On the four legal pages – `legal-notice.html`, `privacy.html`, `impressum.html`, `datenschutz.html` – the frame carries both classes (`class="wrap legal"`) and contains a `.body`.

- `.legal` – vertical padding in place of a hero.
- `.legal h1` – a fluid page title, tight leading, 2rem below.
- `.legal h2` – section headings at 1.25rem, with more space above than below, so each heading visibly belongs to the text that follows.
- `.legal .body { max-width: 40rem; }` – a slightly narrower column for long legal text. (0,2,0) beats `.body`.
- `.legal address { font-style: normal; }` – browsers italicize `<address>` by default.
- `.legal ul { padding-left: 1.2em; }` – a smaller list indent than the default 40px.

## Torch

```css
/* ---------- torch (site.js): the page's code under a light that follows the pointer ---------- */

.torch {
  position: fixed; left: 0; top: 0; z-index: 4;       /* under the header (5): the menu stays readable */
  width: 320px; height: 320px; border-radius: 50%; overflow: hidden;
  background: var(--lit); pointer-events: none;
  opacity: 0; visibility: hidden; transition: opacity 0.25s, visibility 0s 0.25s;
  -webkit-mask-image: radial-gradient(closest-side, #000 84%, transparent 100%);
  mask-image: radial-gradient(closest-side, #000 84%, transparent 100%);
}
.torch.on { opacity: 1; visibility: visible; transition: opacity 0.25s; }
.torch-sheet { position: absolute; left: 0; top: 0; }
.torch-box {
  position: absolute; overflow: hidden;
  font-family: "Atkinson Hyperlegible Mono", ui-monospace, monospace; font-weight: 400; line-height: 1.3;
  white-space: pre-wrap; overflow-wrap: anywhere; color: var(--ink);
}
.torch-box b { font-weight: 400; color: var(--accent); }
.torch-box i { font-style: normal; color: var(--muted); }
.torch-box .ln { color: var(--muted); }
.torch .g, .torch.deep .h { display: none; }
.torch.deep .g { display: inline; }
.torch-tag {
  position: fixed; left: 0; top: 0; z-index: 4; width: 320px;
  text-align: center; pointer-events: none; opacity: 0;
  font: 400 12px/1.2 "Atkinson Hyperlegible Mono", ui-monospace, monospace; color: var(--accent);
}
.torch-tag.on { opacity: 1; }
.torch-tag span { padding: 0.2em 0.6em; border-radius: 999px; background: var(--lit); }   /* legible over the page's text */
.torch-tag.on span { pointer-events: auto; cursor: pointer; }   /* a tap takes the step it names (site.js) */
.prompt .sudo { cursor: pointer; -webkit-tap-highlight-color: transparent; }   /* tap or click: the torch (site.js) */
@media (prefers-reduced-motion: reduce) { .torch, .torch.on { transition: none; } }

/* ? – the shortcuts, in a card under the header's right end (site.js places it): what it does left, the key right */
.keys {
  position: fixed; inset: auto; margin: 0; padding: 0;
  border: 1px solid var(--line); border-radius: 10px;
  background: var(--paper); color: var(--ink); font-size: 0.95rem; line-height: 1.4;
  box-shadow: 0 0.4rem 1.25rem color-mix(in srgb, var(--ink) 12%, transparent);
}
.keys .head {
  display: flex; align-items: center; justify-content: space-between; gap: 1.5rem;
  margin: 0; padding: 0.55rem 0.55rem 0.55rem 1rem; border-bottom: 1px solid var(--line);
}
.keys .close {
  display: inline-grid; place-items: center; width: 1.75rem; height: 1.75rem; padding: 0;
  border: 0; border-radius: 50%; background: color-mix(in srgb, var(--ink) 8%, transparent);
  color: var(--muted); cursor: pointer;
}
.keys .close:hover { color: var(--ink); }
.keys .close svg { width: 0.85rem; height: 0.85rem; fill: none; stroke: currentColor; stroke-width: 2; stroke-linecap: round; }
.keys dl { display: grid; grid-template-columns: auto auto; align-items: center; gap: 0.55rem 1rem; margin: 0; padding: 0.85rem 1rem 1rem; }
.keys dl div { display: contents; }
.keys dt { text-align: right; }
.keys dd { margin: 0; }
.keys kbd {                                           /* a key cap: a box with a heavier lower edge */
  display: inline-block; min-width: 1.75em; padding: 0.05em 0.45em;
  border: 1px solid var(--line); border-bottom-width: 2px; border-radius: 5px;
  background: color-mix(in srgb, var(--ink) 4%, var(--paper));
  font: 400 0.85em/1.5 "Atkinson Hyperlegible Mono", ui-monospace, monospace; text-align: center;
}
```

The torch (chapter 4) lays a light over the page: a circle that follows the pointer and shows, where it falls, the code of the page underneath – the HTML, one level deeper the lines of `build.py`. `site.js` builds the elements; this is how they look.

- `.torch` – the light:
  - `position: fixed;` – it moves with the pointer, not with the page. `site.js` places it with `transform: translate(…)`: a transform moves the drawing without a new layout, so following the pointer stays smooth.
  - `z-index: 4` – above the page, under the sticky header (5): the menu stays readable while the light passes it.
  - `width: 320px; height: 320px; border-radius: 50%; overflow: hidden;` – a circle that clips what lies inside it. Pixels, not rem: `site.js` computes with the radius in pixels. On a narrow screen it sets a smaller size inline – at most 60 % of the width, 234 px on a 390 px phone –, which overrides these values; 320 is the size until it does.
  - `background: var(--lit);` – the paper, lit (see the tokens).
  - `pointer-events: none;` – clicks pass through the light to the page underneath.
  - `opacity: 0; visibility: hidden;` with `transition: opacity 0.25s, visibility 0s 0.25s` – it fades out, and only then becomes `hidden`: the second transition waits 0.25 s (its delay) and takes 0 s. `.torch.on` sets `transition: opacity 0.25s` alone, so `visibility` switches to `visible` at once and the fade-in is seen.
  - `mask-image: radial-gradient(closest-side, #000 84%, transparent 100%);` – a soft edge. A mask keeps what lies under its opaque parts and hides what lies under its transparent ones; the radial gradient is opaque to 84 % of the radius and fades to nothing at the edge. `closest-side` – the gradient's 100 % ends at the nearest side of the box, the circle's edge. `-webkit-mask-image` for older Safari.
- `.torch-sheet` – a sheet as large as the page, inside the light. `site.js` moves it the opposite way, so its contents stay where the page's text is while the light moves: the code lies under the words it belongs to.
- `.torch-box` – one per block of text, at the block's position and size (`site.js` writes `left`, `top`, `width`, `height` and the font size, 60 % of the text's). In the monospace face, `white-space: pre-wrap` – line breaks in the code are kept, long lines still wrap –, `overflow-wrap: anywhere` – a long attribute may break anywhere, it would not fit otherwise.
- `b`, `i`, `.ln` – the colours of the code: tag names and replacement fields `{…}` in the accent, attribute values and line numbers muted. `b` and `i` lose their bold and italic, they only carry the colour – short tags keep the generated markup small.
- `.torch .g, .torch.deep .h { display: none; }` – each box holds both levels: `.h` the HTML, `.g` the lines of build.py. The class `deep` on the light decides which one shows. Switching levels changes one class; the boxes stay.
- `.torch-tag` – the line under the light ("HTML · again: build.py"), small, in the accent. Its `span` sits on the lit paper, so it can be read over the page's text. The line is as wide as the light; `site.js` narrows both together.
- `.torch-tag.on span { pointer-events: auto; cursor: pointer; }` – while the light is on, the words of the line take clicks and taps, though the line itself lets them through (`pointer-events: none` on `.torch-tag`). `pointer-events` is inherited, so the inner span can switch it back on. A tap takes the step the line names (since 19.11.2026): on a phone, the prompt with its `sudo` has long scrolled away. With a mouse the line runs ahead of the pointer and is never reached; the keyboard has `sudo` and Esc.
- `.prompt .sudo` – the motto's first word in the hero takes a tap or click and switches the torch on (chapter 4). The pointer cursor is the only hint, and only for a mouse resting on the word. `-webkit-tap-highlight-color: transparent` – mobile Safari and Chrome flash a grey box over a tapped element; the light coming on is feedback enough.
- Reduced motion: no fade.

- `.keys` – the card that `?` or F1 opens, a `<dialog>` shown as a popover, laid out like the shortcut cards of Instagram or GitHub: a title with a close button, a line under it, then one row per shortcut – what it does on the left, the key on the right. `inset: auto; margin: 0;` undoes the browser's centring of popovers and dialogs; `site.js` places the card under the header's right end, below the theme switch, with `top` and `right`. `padding: 0` – the head and the list bring their own, so the line under the head runs from edge to edge. `border`, `background` and `color` replace the dialog defaults as well (a heavier frame, the system's canvas colours).
- `.keys .head` – a flex row: the title at the start, the close button at the end (`justify-content: space-between`). Less padding on the right: the round button has its own room.
- `.keys .close` – a round button (`border-radius: 50%`) on a faint tint of the ink, the × drawn as two strokes like every icon here. It needs no script: `popovertarget="keys"` with `popovertargetaction="hide"` closes the popover with that id – the browser does it, as it would open one with `popovertarget` alone.
- `.keys dl` – a grid of two columns, `auto auto`: as wide as the longest description and the widest key. `.keys dl div { display: contents; }` makes each `div` step aside, so its `dt` and `dd` become grid items of the `dl` directly and all rows share the same two columns.
- `.keys dt { text-align: right; }` – the descriptions end at the keys, so each one sits next to its key however long it is.
- `.keys kbd` – a key cap: a box with rounded corners and a heavier lower edge (`border-bottom-width: 2px`), on a slightly darker paper, in the monospace face. `min-width: 1.75em` with centred text – a one-character key such as `?` gets a square cap, not a sliver. One cap per key: the last row holds two, `?` and `F1`, inline-blocks a space apart in one `dd`. `color-mix(in srgb, var(--ink) 4%, var(--paper))` – 4 % ink into the paper: a shade darker in the light theme, a shade lighter in the dark one, from the same line.

## Minimap

```css
/* ---------- minimap ---------- */

.minimap { display: none; }
@media (min-width: 74rem) and (min-height: 30rem) {
  .minimap {
    display: block;
    position: fixed;
    right: 1.75rem;
    top: 5rem;
    bottom: 10.25rem;                             /* above the jump control */
    width: 4.25rem;
    cursor: pointer;
    touch-action: none;
    z-index: 4;
  }
}
```

On wide screens, a rail at the right edge shows the page as lines of code, like a code editor's minimap. `site.js` draws one bar per rendered line of text; click or drag to navigate.

- `.minimap { display: none; }` – hidden by default. `site.js` reads the computed `display` and builds nothing while it is `none`, so this media query is the single switch for the whole feature.
- `(min-width: 74rem) and (min-height: 30rem)` – both conditions must hold: wide enough for the lane that `.wrap` reserves, tall enough for a usable rail.
  - `display: block; position: fixed;` – shown, and fixed to the viewport.
  - `right: 1.75rem; top: 5rem; bottom: 10.25rem;` – with both `top` and `bottom` set and no height, a positioned box stretches between them: the rail fills the viewport height below the header and above the jump control. 10.25rem is the control's 1.75rem distance from the bottom, plus its height of three 2.5rem parts, plus about 1rem of air.
  - `width: 4.25rem;` – the rail width.
  - `cursor: pointer;` – signals that the rail is clickable.
  - `touch-action: none;` – on a touch screen the browser would normally claim a drag for scrolling and cancel the pointer events. `none` leaves all touch gestures on the rail to the pointer handlers in `site.js`, so dragging works.
  - `z-index: 4;` – below the header and the jump control (5).

```css
.mm-measure .sec > h2 { position: static; }
```

- `.mm-measure .sec > h2 { position: static; }` – a rule for the script, not for the visitor. To place a heading's bar, `site.js` asks the browser for the heading's rectangles on screen. A sticky heading reports where it is *stuck* at that moment, which depends on the current scroll position, so its bar would land in the wrong place on the map. While measuring, `site.js` adds `.mm-measure` to `<html>`; this rule turns the sticky headings back into ordinary ones, and they report their place in the flow. (0,2,1) beats the sticky `.sec > h2` (0,1,1). The script removes the class again in the same run of code. The browser recalculates the layout for each measurement, but it paints no frame in between, so the headings never visibly unstick.

```css
.mm-bar {
  position: absolute; left: 0; height: 2px; border-radius: 1px;
  background: var(--bar);
}
.mm-bar.h { background: var(--bar-lit); }
.mm-bar.lit { background: var(--bar-lit); }
.mm-bar.h.lit { background: var(--ink); }
.mm-bar.ch, .mm-bar.ch.lit { background: var(--accent); }   /* the three chapters, like the numbers in their headings */
```

- `.mm-bar` – one bar:
  - `position: absolute;` – placed inside the rail. A fixed element counts as positioned, so the rail is the bars' containing block. Absolute positioning also turns the `<span>` into a block box, so width and height apply.
  - `left: 0; height: 2px;` – defaults only: `site.js` writes `top`, `left`, `width` and `height` inline on every bar, and inline styles win.
  - `border-radius: 1px; background: var(--bar);` – a faint, slightly rounded line.
- `.mm-bar.h` – bars for h1 and h2 headings are darker.
- `.mm-bar.lit` – bars inside the current viewport; `site.js` toggles the class on scroll.
- `.mm-bar.h.lit` – a heading inside the viewport gets full ink. (0,3,0) beats both two-class rules, whatever their order.
- `.mm-bar.ch` – the bar of a heading that opens a chapter (01 Profile, 02 Experience, 03 Projects), in the accent colour. On the map, the three chapters stand out like the numbers in front of their headings, and the page's outline is readable at a glance. `site.js` adds the class.
  - Why two selectors: a chapter bar is also `.h`, so it carries `.mm-bar.h.ch` or `.mm-bar.h.ch.lit`. `.mm-bar.ch` (0,2,0) ties with `.mm-bar.h` and wins by coming later; `.mm-bar.ch.lit` (0,3,0) ties with `.mm-bar.h.lit` and wins the same way. So a chapter bar stays in the accent in and out of the viewport.
  - Contrast: the bordeaux bar reaches 9.7:1 on the paper, the rose one in dark mode 6.0:1 – against 3:1 for graphics. The colour adds no meaning a reader needs: the bars are a map, not text, and the map is `aria-hidden`.

```css
.mm-view {
  position: absolute; left: -0.5rem; right: -0.5rem;
  border-radius: 3px;
  background: color-mix(in srgb, var(--ink) 6%, transparent);
  border: 1px solid var(--line);
  pointer-events: none;
}
```

- `.mm-view` – the box that marks the visible part of the page.
  - `position: absolute; left: -0.5rem; right: -0.5rem;` – negative offsets let it stick out 0.5rem on both sides of the rail. `site.js` sets `top` and `height`.
  - `border-radius: 3px;` – soft corners.
  - `background: color-mix(in srgb, var(--ink) 6%, transparent);` – a 6% tint of the text color: it darkens light paper and lightens dark paper, so one rule serves both themes.
  - `border: 1px solid var(--line);` – a hairline frame.
  - `pointer-events: none;` – the box ignores the mouse; clicks reach the rail beneath it.

## High contrast

```css
/* Windows high-contrast mode: the browser repaints with system colours and drops backgrounds. The logo takes the
   text colour, the minimap's bars become borders in system colours, and the picked theme gets an outline –
   a thicker stroke alone tells nothing apart. */
@media (forced-colors: active) {
  .lockup .acc, .lockup .ink { fill: CanvasText; }
  .mm-bar { background: none; border-top: 2px solid GrayText; }
  .mm-bar.h, .mm-bar.lit, .mm-bar.h.lit { border-top-color: CanvasText; }
  .mm-bar.ch, .mm-bar.ch.lit { border-top-color: Highlight; }
  .mm-view { border-color: CanvasText; }
  .themes button[aria-pressed="true"] { outline: 1px solid ButtonText; }
}
```

Windows offers contrast themes – a few colours chosen by the user, for example white text on black. With one active, the browser runs in **forced colours** mode: it replaces the page's colours with the theme's – text, links, borders and outlines take the system colours, and backgrounds are dropped. The media feature `forced-colors: active` lets a page adjust what that leaves broken. Outside that mode the block does nothing.

- **System colours** are keywords for the colours of the active theme: `CanvasText` the text, `GrayText` disabled text, `Highlight` the selection, `ButtonText` the text on buttons. In forced-colours mode they are the user's colours, so whatever this block sets fits the theme.
- `.lockup .acc, .lockup .ink { fill: CanvasText; }` – bordeaux and ink belong to the page's palette, not to the user's. In the theme's text colour, the logo reads on the theme's background like the text. The rule can reach both paths because their fills are classes, not inline styles (chapter 1, section 11).
- The minimap: its bars are spans with a background, and backgrounds are dropped – the map would go blank. So the bars become borders:
  - `.mm-bar { background: none; border-top: 2px solid GrayText; }` – a 2px line at the top of each bar, in the colour for inactive text. `site.js` sets each bar's height inline; the border takes the same 2px the bars have in the normal theme.
  - `.mm-bar.h, .mm-bar.lit, .mm-bar.h.lit { border-top-color: CanvasText; }` – headings and the lines in view in the text colour.
  - `.mm-bar.ch, .mm-bar.ch.lit { border-top-color: Highlight; }` – the three chapters in the selection colour, as they are in the accent otherwise.
  - `.mm-view { border-color: CanvasText; }` – the frame of the visible part, in the text colour; its tinted background is gone.
  - Not `forced-color-adjust: none`, which would exempt the map and keep the page's own colours in it: the `color` guide of Chrome's modern-web-guidance advises against it "just to preserve aesthetics". The map uses the user's colours like the rest of the page.
- `.themes button[aria-pressed="true"] { outline: 1px solid ButtonText; }` – both icons turn the same colour, so the heavier stroke of the picked one is the only difference left, and too slight to see. A 1px outline around the button marks the pick.

```css
@media print {
  .top, .minimap, .skip, .jump, .torch, .torch-tag, .keys { display: none; }
  .hero h1, .hero .prompt .caret { transform: none !important; opacity: 1 !important; }
  .hero .prompt .cmd, .hero .prompt .cursor { opacity: 1 !important; }
  .sec > h2 { position: static; }
  body { font-size: 11pt; }
}
```

- `@media print` – applies when the page is printed or saved as PDF.
- `.top, .minimap, .skip, .jump, .torch, .torch-tag, .keys { display: none; }` – navigation and screen-only aids don't belong on paper. The jump control matters most here: browsers typically repeat fixed elements on every printed page. The torch, its line and the keys card go too: a page printed with the light on would carry a grey circle of code. The disclosures in Experience need no rule: `site.js` opens them before printing ([chapter 4](04-js.md)).
- `.hero h1, .hero .prompt .caret { transform: none !important; opacity: 1 !important; }` – puts the name and its caret back in the hero. Once you have scrolled down, the name has docked: `site.js` has moved and shrunk it with an inline `transform`, and `.hero.docked` has set its opacity to 0. With the header hidden on paper, the printout would otherwise carry no name at all.
  - **Why `!important`.** An inline style beats every normal stylesheet declaration, whatever its specificity. The one way for a stylesheet to override it is `!important`: important declarations from the site outrank normal ones, inline styles included. The same flag also beats `.hero.docked`'s `opacity: 0` (0,2,1), which (0,1,1) alone could not.
  - Measured with Chromium's print emulation after scrolling: name visible, no transform.
- `.hero .prompt .cmd, .hero .prompt .cursor { opacity: 1 !important; }` – the rest of the prompt line. During the flight, `site.js` fades the typed motto and the cursor block with inline `opacity`, down to 0 once the name has docked. They don't move, so only the opacity needs resetting, and again only `!important` can beat the inline value. A page printed after scrolling shows the full `>_ sudo dream plan ship` with its cursor.
- `.sec > h2 { position: static; }` – sticky makes no sense on a printed page. Same specificity as both sticky rules – the wide-screen one and the phone one – and later in the file, so it wins.
- `body { font-size: 11pt; }` – `pt` (1/72 inch) is a natural unit on paper. Only text that inherits its size from `body` changes; everything sized in rem (headings, ledger figures, the hero name) stays relative to the root.

---

## Try it

Open peterstieg.com (or `site/index.html` locally) and the DevTools (F12).

1. **Change the accent.** In the Elements panel, select `<html>`. In the Styles pane, find the `:root` rule and change `--accent` to `#1A5A7A`. Prompt caret, cursor, hover underlines, footnote numbers and focus ring change at once – one variable, inherited everywhere. Then click the moon button: your color is gone, because `:root[data-theme="dark"]` (0,2,0) defines its own `--accent` and beats `:root` (0,1,0). Change it there to see it come back.
2. **Walk through the three theme states.** Remove the `data-theme` attribute from `<html>` (double-click it in the Elements panel). Open the Rendering tool (Ctrl+Shift+P, type "Rendering") and switch "Emulate CSS media feature prefers-color-scheme" between light and dark – the page follows. Now add `data-theme="light"` to `<html>` and emulate dark again: the page stays light, because `:not()` excludes it from the media block. Finally set `data-theme="dark"` and emulate light: dark wins without any media query.
3. **Watch the container query.** Open the device toolbar (Ctrl+Shift+M) and set the width to 768px. Select `<div class="body">` in Profile: the Elements panel marks it with a `container` badge, and the Styles pane of `<div class="fields">` shows the rule under `@container body (inline-size >= 34rem)`, crossed out – the column is 472px wide, the fields stand in one column. Widen the window step by step: once the column reaches 544px (34rem), at 840px of window, P⁴ splits into two. Then change the threshold in the Styles pane to `30rem`: the fields split at 776px of window, where the column reaches 480px. A media query at the same width would not see the difference between the window and the column.

## Key terms

- **Cascade** – the algorithm that picks one value when several rules set the same property on an element: origin and importance first, then specificity, then source order.
- **Specificity** – the weight of a selector, counted as (IDs, classes/attributes/pseudo-classes, elements/pseudo-elements) and compared from the left. Media queries and `:where()` add none; inline styles beat all selectors unless a stylesheet declaration is `!important`.
- **Custom property** – a variable such as `--accent`, read with `var()`. It inherits and is resolved per element, so changing it on `<html>` re-colors the whole page.
- **rem and em** – rem is relative to the root font size (the visitor's default, 16px unless changed); em to the element's own font size. In media queries, both refer to the browser's initial font size.
- **clamp()** – `clamp(MIN, PREFERRED, MAX)`: a fluid value with a floor and a ceiling, used for type that grows with the viewport.
- **fr and minmax()** – `fr` is a share of a grid's free space; `minmax(0, 1fr)` lets a track shrink below its content's minimum width, which a plain `1fr` does not.
- **Subgrid** – `grid-template-columns: subgrid` makes a nested grid reuse its parent's column tracks, so content in different rows aligns.
- **Sticky and fixed** – sticky stays in the flow and sticks at an offset while its containing block is on screen; fixed leaves the flow and is placed relative to the viewport.
- **Stacking context** – a group of elements whose z-index values are compared only with each other. Created, for example, by a position with a z-index, `transform`, `opacity` below 1 or `backdrop-filter`.
- **Pseudo-element** – a box CSS generates without markup: `::before`, `::after`, `::marker`, `::selection`. `::before` and `::after` need `content` to exist. What `content` generates is drawn, but it is not part of the document's text: copy and paste, `textContent` and parsers leave it out.
- **Disclosure: `<details>` and `<summary>`** – the browser's built-in open/close widget. A click on the summary toggles the `open` attribute; a closed `<details>` renders only its summary, with no CSS or script involved.
- **Popover and top layer** – an element with the `popover` attribute opens and closes from a button with `popovertarget`, without script. While open, it is drawn in the top layer: above every z-index and stacking context, positioned against the viewport. A click outside it or Esc closes it.
- **Transition and animation** – a transition interpolates between two values when a value changes; an animation runs keyframes on its own timeline, can repeat and needs no trigger.
- **User-preference media query** – `prefers-color-scheme` and `prefers-reduced-motion` read OS or browser settings, so the page can follow the visitor's choices live.
- **Container query** – `@container name (condition)`: a rule that applies by the size of an ancestor declared as a container (`container: name / inline-size`), not by the window's.
- **text-wrap** – `balance` evens out the lines of a short block, `pretty` avoids a lone word on the last line of a paragraph; browsers that do not know a value keep the default breaking.
- **Forced colours** – a mode, Windows' contrast themes, in which the browser replaces the page's colours with the user's system colours and drops backgrounds; `@media (forced-colors: active)` adjusts the page for it.

---

[Previous: The HTML](02-html.md) · [Next: JavaScript](04-js.md)
