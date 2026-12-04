# The HTML: what the browser receives

Every HTML page in `site/` is generated: `src/build.py` writes them, together with `robots.txt`, `sitemap.xml` and the two `.htaccess` files, from the texts and templates it contains. Never edit the HTML by hand – the next build overwrites it; change `src/build.py` and run `python3 src/build.py`. This chapter reads `site/index.html` from top to bottom, compares it with `site/de/index.html` where the two differ, and ends with the small files around it.

---

## Before the `<html>` element

```html
<!doctype html>
<!--
  Hallo · Hi · Ciao – view-source counts as root access, too.
  On the page: type or tap sudo · ? or F1 lists the keys.

  peterstieg.com
  └── no framework – build.py writes the HTML

  >_ sudo dream plan ship
-->
```

- `<!doctype html>` – switches the browser to standards mode. Without it, browsers fall back to quirks mode, which imitates the rendering bugs of late-1990s browsers (for example in how heights and table cells are calculated). This short form is all HTML needs; upper or lower case does not matter.
- `<!-- … -->` – a comment. The parser keeps it in the document (DevTools shows it above `<html>`), but nothing renders. It is an easter egg for anyone who opens view-source: the greeting is German, English and Italian, "root access" picks up the claim, the second line hands over to the torch – the same view of the source, on the page (see `<main>`) –, the tree imitates the Unix `tree` command – how the site is built: no framework, the HTML written by one script –, and the last line is the motto from the hero. `build.py` keeps the text in the constant `SOURCE_NOTE` and puts it on every page. `site.js` prints a similar message to the browser console, with the same line about `sudo`, `?` and F1.
- The comment sits before `<meta charset>`. That is fine as long as it stays short: browsers look for the charset declaration within the first 1024 bytes of the file. Here the declaration starts at byte 273.
- The comment keeps ordinary spaces around its middle dot. The function `dots()` in `build.py`, which makes middle dots non-breaking, only touches what comes after `<body>` (see "Non-breaking spaces and middle dots").

## `<html lang>`

```html
<html lang="en">
```

- `<html>` – the root element. Everything else is inside it.
- `lang="en"` – the language of the whole page. Every element inherits it unless it sets its own `lang`. Screen readers use it to choose voice and pronunciation rules; browsers use it for hyphenation, spell-checking and the "translate this page?" prompt. The German page has `lang="de"`.
- Search engines: Google states that it detects a page's language from the visible text and ignores `lang`. For search, the pairing of English and German versions comes from the `hreflang` links in the head.

---

## The head

The `<head>` holds information about the page, not content. Of all its lines, only the title (in the tab) and the icons become visible.

### Encoding and viewport

```html
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
```

- `<meta charset="utf-8">` – tells the browser how to turn bytes into characters. Without it, every character outside plain ASCII – `–`, `·`, `€`, the `à` in "Università" – can turn into garbage if the server does not name an encoding in its HTTP header. If the server does name one, the header wins.
- `<meta name="viewport">` – without it, phone browsers lay the page out for an imaginary desktop screen (typically 980 px wide) and shrink the result. `width=device-width` makes the layout width equal to the screen width in CSS pixels, so the media queries in `site.css` see the real width. `initial-scale=1` starts at 100 % zoom.
- No `maximum-scale=1`, no `user-scalable=no`. Both would stop visitors from pinch-zooming. People with low vision depend on zoom, and WCAG (the accessibility standard behind the EU accessibility rules) requires that text can be enlarged to 200 %. Some sites block zoom to avoid layout glitches; this one is built to survive zoom instead.

### Colour scheme

```html
<meta name="color-scheme" content="light dark">
```

- `color-scheme` – which colour schemes the page supports. The browser draws some parts itself: scrollbars, the canvas behind the page, form controls. With `light dark` it draws them in the scheme of the system – dark scrollbars on a dark system.
- Why a tag when `site.css` says the same (`color-scheme: light dark` on `:root`): the tag works from the first bytes of the HTML, before the stylesheet has arrived. Without it, the browser may paint its white default canvas on a dark system until the CSS is in – a flash.
- A stored pick changes it: the boot script below writes `light` or `dark` into `content`, `site.js` does so on every click and writes `light dark` back when the pick is released. Light scrollbars on a page picked dark would look like a mistake.
- It stands before the boot script, so the script finds it.

### The theme boot script

```html
<script>(function(){var r=document.documentElement;r.classList.add('js');try{var t=localStorage.getItem('theme');if(t==='light'||t==='dark'){r.setAttribute('data-theme',t);document.querySelector('meta[name=color-scheme]').content=t}}catch(e){}})()</script>
```

The same code, indented for reading (`build.py` writes it on one line, from the constant `THEME_BOOT`):

```js
(function () {
  var r = document.documentElement;
  r.classList.add('js');
  try {
    var t = localStorage.getItem('theme');
    if (t === 'light' || t === 'dark') {
      r.setAttribute('data-theme', t);
      document.querySelector('meta[name=color-scheme]').content = t;
    }
  } catch (e) {}
})()
```

- `(function () { … })()` – an IIFE ("immediately invoked function expression"): a function that is defined and called in one go. The outer parentheses make the parser read `function` as an expression instead of a declaration; the final `()` calls it. Its purpose is scope: variables declared inside, such as `r` and `t`, exist only within the function. A plain `var t` at the top level of a script would land on the global object as `window.t`, where any other script could overwrite or read it.
- `var r = document.documentElement` – the `<html>` element.
- `r.classList.add('js')` – turns it into `<html lang="en" class="js">`. CSS uses the class to tell "JavaScript runs" from "JavaScript is off": `html:not(.js) .themes` hides the theme buttons (without JavaScript they would do nothing), `html:not(.js) .jump .down` hides the down link of the jump control, which only the script can point at the right section.
- `localStorage.getItem('theme')` – reads the theme a visitor picked on an earlier visit. `site.js` stores it when someone clicks a theme button.
- `if (t === 'light' || t === 'dark')` – accepts only the two known values. Anything else (empty, outdated, edited by hand) is ignored, and the page follows the system setting.
- `setAttribute('data-theme', t)` – writes `data-theme="dark"` or `data-theme="light"` on `<html>`. The CSS has rules for `:root[data-theme="dark"]` and `:root:not([data-theme="light"])`, so this one attribute switches every color variable at once.
- `document.querySelector('meta[name=color-scheme]').content = t` – the colour-scheme tag above, narrowed to the pick before the first paint. The attribute value needs no quotes in the selector: `color-scheme` is a valid identifier.
- `try { … } catch (e) {}` – reading `localStorage` throws an error when the browser blocks storage, which some privacy settings do. The empty `catch` swallows the error; the page then simply follows the system theme.
- `var t` – a local variable, thanks to the IIFE. `site.js` uses the same pattern: its whole code sits inside one arrow function that runs immediately.

Why inline, and why exactly here:

- **Before the first paint.** The browser paints nothing until the stylesheet in the head has arrived. A script in the head runs within that window, so the very first frame already has the right `data-theme`. If the same code lived in `site.js` (loaded with `defer`, after parsing), a visitor who chose dark on a light system would see a light page flash before it turns dark.
- **Inline, not a file.** An external script costs a network request, and a plain `<script src>` stops the parser until it has downloaded. Four short statements are cheaper inline.
- **Before the stylesheet `<link>`.** A script that comes after a stylesheet has to wait until that stylesheet has downloaded, because scripts are allowed to ask for computed styles. Placed before the `<link>`, the script runs immediately.
- **Allowed by its hash.** The content security policy in `.htaccess` names this script's SHA-256 (see `.htaccess`). Change one character, rebuild, and the build writes the new hash with it.

### Speculation rules

```html
<script type="speculationrules">{"prefetch":[{"where":{"href_matches":"/*"},"eagerness":"moderate"}]}</script>
```

- `type="speculationrules"` – not a program but rules, in JSON: which pages the browser may load before the visitor clicks. Chrome and Edge read them; other browsers do not know the type and skip the element, as every browser skips the JSON-LD block.
- `"prefetch"` – fetch the next page's HTML and keep it ready; the click then needs no network round trip. Not `"prerender"`, which would also run the page out of sight: the start page's typing and docking would be over before anyone saw them.
- `"href_matches":"/*"` – every path on this site: the language switch, the legal pages, the menu on the legal pages and the 404s. Links to other sites do not match.
- `"eagerness":"moderate"` – only once the pointer rests on a link for a moment (about 200 ms in Chrome) or presses it, so the browser fetches what is likely to be clicked, not every link on the page.
- Inline, so the content security policy allows it by hash, like the boot script.

### Title, description, author

```html
<title>Peter Stieg // Performance Marketing · Data Science</title>
<meta name="description" content="Head of Marketing, based in Leipzig. Four leadership roles in e-commerce and B2B, teams of up to nine, up to €240k media budget a month.">
<meta name="author" content="Peter Stieg">
```

- `<title>` – the text in the browser tab, in bookmarks and history, and usually the headline of the search result (Google may rewrite it). Both languages use the same title, because the tagline is a brand element that stays English. `//` joins the name to what it stands for, as in the LinkedIn headline; `·` separates the two fields inside the tagline. The other pages use `›`, the path from the name to the page: "Peter Stieg › Impressum" (decisions, 22.11.2026). Screen readers read `//` as "slash slash" – accepted for the same title on every channel.
- `<meta name="description">` – the snippet search engines may show under the headline. It is not a ranking factor; its job is to earn the click. At 150 characters (about 940 pixels in the 14-pixel Arial of a search result) it sits at the edge of the roughly 920 pixels Google shows on a desktop before cutting with "…". At 136 characters it fits a search result on a phone too, where Google cuts sooner than on a desktop. It adds to the title, never repeats it: the title already names the two fields, so the description starts with the role and where Pete lives – "based in Leipzig", since the current job is in Laucha and "Head of Marketing in Leipzig" read like the workplace (22.11.2026) –, then three facts – leadership roles, team size, budget (20.11.2026). The coined word *marketinkerer* stays on the page, where its definition explains it; in a snippet it would be a riddle. The certificate stays in the profile. A figure rather than "proven track record": a claim every profile makes against a number the ledger backs up. "Up to": €240k was the peak month, not every month. The German page has its own text, "Marketingleiter aus Leipzig. Vier Führungsrollen in E-Commerce und B2B, Teams bis neun Personen, bis 240.000 € Mediabudget im Monat." – 132 characters.
- `<meta name="author">` – the author's name. Search engines do not use it for ranking; it is metadata for tools that look for an author.

### Canonical URL and language alternates

```html
<link rel="canonical" href="https://peterstieg.com/">
<link rel="alternate" hreflang="en" href="https://peterstieg.com/">
<link rel="alternate" hreflang="de" href="https://peterstieg.com/de/">
<link rel="alternate" hreflang="x-default" href="https://peterstieg.com/">
<meta property="og:locale:alternate" content="de_DE">
```

- `rel="canonical"` – names the one official URL of this page. The same file is reachable as `https://peterstieg.com/`, `…/?utm_source=linkedin` and more (`…/index.html` forwards to `/`, see `.htaccess`); the canonical tells search engines to treat them as one page and to collect all signals on `https://peterstieg.com/`. The German page points to `https://peterstieg.com/de/`.
- `rel="alternate" hreflang="en"` and `"de"` – "the same content exists in this language, at this URL". A German searcher then gets `/de/`, an English one `/`. The rules: absolute URLs, each page lists every version including itself, and the pairing must be confirmed from both sides – the German page carries the identical three lines. If page A names B as its alternate but B does not name A, Google ignores the pair.
- `hreflang="x-default"` – the fallback for everyone else: a visitor searching in Italian or French gets the English page.
- `og:locale:alternate` – the Open Graph counterpart for social networks: "this page also exists as `de_DE`". `build.py` emits one tag per other language, so the German page says `en_GB`. Facebook's crawler is the main reader of this tag.
- The legal pages carry the same block for their pair – `legal-notice.html` and `de/impressum.html`, `privacy.html` and `de/datenschutz.html`, x-default the English one (see "The legal pages"). The 404s carry none.

### Theme color

```html
<meta name="theme-color" content="#F7F6F3" media="(prefers-color-scheme: light)">
<meta name="theme-color" content="#181A1C" media="(prefers-color-scheme: dark)">
```

- `theme-color` – browsers that tint their own interface (address bar, status bar) with the page's color read this. Chrome on Android does; Safari has done so in several versions.
- Two tags with `media` – the browser uses the tag whose media query matches the system setting: the paper white in light mode, the dark background in dark mode. The values equal `--paper` in `site.css`, so the browser frame and the page blend.
- A media query only knows the system setting, not the theme buttons. That is why `site.js` writes the picked color into the `content` of both tags as soon as a visitor picks a theme – and gives each tag its own color back when the pick is released by a second click.

### Link preview: Open Graph, profile, Twitter

```html
<meta property="og:type" content="profile">
<meta property="og:title" content="Peter Stieg // Performance Marketing · Data Science">
<meta property="og:description" content="Head of Marketing, based in Leipzig. …">
<meta property="og:url" content="https://peterstieg.com/">
<meta property="og:image" content="https://peterstieg.com/og-image.png">
<meta property="og:image:width" content="1200">
<meta property="og:image:height" content="630">
<meta property="og:image:alt" content="Peter Stieg · Performance Marketing · Data Science · Marketing leadership with root access">
<meta property="og:locale" content="en_GB">
<meta property="profile:first_name" content="Peter">
<meta property="profile:last_name" content="Stieg">
<meta name="twitter:card" content="summary_large_image">
```

When someone pastes the URL into LinkedIn, Slack, WhatsApp or X, a crawler from that platform downloads the HTML, reads these tags and builds the preview card. It runs no JavaScript; what is not in these tags is guessed from the page, often badly.

- `property` vs `name` – Open Graph (a Facebook protocol, now read by almost every platform) is specified with the attribute `property`; ordinary HTML meta tags and the Twitter tags use `name`. Many crawlers accept either, but the specified form is the safe one.
- `og:type` = `profile` – the page is about a person, not an article or a generic website. This type unlocks the `profile:` properties below.
- `og:title`, `og:description` – headline and text of the card. Identical to `<title>` and the meta description, so the search result and the LinkedIn card say the same thing.
- `og:url` – the URL the card belongs to. Shares of `…/?utm_source=x` collapse into one card.
- `og:image` – the card's picture. It must be an absolute URL: the crawler only sees this tag, and a relative path has nothing reliable to resolve against.
- `og:image:width`, `og:image:height` – 1200 × 630 px, the 1.91 : 1 format that LinkedIn and Facebook show at full card width. Declaring the size lets a crawler lay out the card before it has downloaded the image, which helps on the very first share.
- `og:image:alt` – a text description of the image, for screen-reader users on platforms that pass it on. Not all do. It names what the image shows – name, tagline, claim –, joined by middle dots like the title (20.11.2026); two dashes in one line read like an aside inside an aside.
- `og:locale` = `en_GB` – language and region of this page, written with an underscore (`de_DE` on the German page). A different notation from `lang` (`en`, `de`).
- `profile:first_name`, `profile:last_name` – the two fields of the `profile` type. Few platforms show them; they make the page unambiguously one person's profile.
- `twitter:card` = `summary_large_image` – X (Twitter) has its own tags but falls back to the `og:` equivalents for title, description and image. One tag is therefore enough: it asks for the large-image card instead of the small square thumbnail.

LinkedIn's preview is built from `og:title`, `og:description`, `og:image` and `og:url`. If you change any of them, LinkedIn keeps showing the old card for up to about a week unless you refresh it (see "Try it").

### Icons

```html
<link rel="icon" href="favicon.ico" sizes="16x16 32x32 48x48">
<link rel="apple-touch-icon" href="apple-touch-icon.png">
<link rel="manifest" href="site.webmanifest">
```

Three lines for three kinds of reader. All of them show the same mark: the PS monogram in paper on bordeaux (see `favicon.svg` at the end of this chapter).

- `rel="icon"` with `favicon.ico` – the classic format: one file that holds several bitmaps, here 16, 32 and 48 px. Every browser takes it, and so do tools that ask for `/favicon.ico` without reading the HTML at all, such as some feed readers. Its 16 and 32 px images are drawn by hand on the pixel grid, so the small sizes stay crisp instead of blurring. Chrome and Firefox show the 16 px image in a tab on an ordinary screen and the 32 px image on a high-density one.
- `sizes="16x16 32x32 48x48"` – the three images in the file, separated by spaces. A browser can pick the one that fits from the HTML alone.
- **Why no SVG icon.** A browser that supports SVG favicons prefers the SVG whenever both are linked. At 16 px a vector lands its edges between pixels, and the browser smooths them into blur: the disc's rim, the P's counter and the one-pixel channel between P and S go soft. So the pages link only the ICO. `favicon.svg` stays on the server as the vector version, unlinked.
- **Why a disc.** Until October 2026 the icon was the bare bordeaux mark on a transparent ground. On a dark tab strip – Chrome `#35363A`, Firefox `#2B2A33` – that reached 1.2 : 1 and nearly disappeared. The disc brings its own ground: on a light tab the disc carries the shape (10.4 : 1 on white), on a dark tab the paper letters do (11.2 : 1 on Chrome's dark tab), and inside the disc it is always paper on bordeaux, 9.7 : 1. One version works for both colour schemes. The old SVG switched colour with `prefers-color-scheme`, but that query follows the operating system, not the colour of the browser's tab strip.
- `rel="apple-touch-icon"` – the icon iOS and iPadOS show when someone adds the page to the home screen. iOS does not take SVG here, so it is a 180 × 180 px PNG: the paper PS on a full-bleed bordeaux square. iOS rounds the corners itself; a disc inside that rounded square would be a second shape with a ring around it.
- `rel="manifest"` – the web app manifest, a small JSON file with the site's name and two larger icons. Android reads it when someone adds the page to the home screen (see `site.webmanifest` under "The other files").
- Relative paths – `favicon.ico` resolves against the page's own address. The German page, one folder deeper, writes `../favicon.ico`, `../apple-touch-icon.png` and `../site.webmanifest`. `build.py` handles this with the value `root` per language (`""` or `"../"`). Relative paths make the site work anywhere: on the domain, in a subfolder, or opened straight from disk. The 404 pages are the exception, for reasons explained there.

### Font preload and stylesheet

```html
<link rel="preload" href="assets/fonts/atkinson-hyperlegible-latin-700-normal.woff2" as="font" type="font/woff2" crossorigin>
<link rel="preload" href="assets/fonts/atkinson-hyperlegible-latin-400-normal.woff2" as="font" type="font/woff2" crossorigin>
<link rel="stylesheet" href="assets/site.css?v=…">
```

Without a hint, a web font is discovered late: the browser downloads the HTML, then the CSS, reads the `@font-face` rules, lays out the page, notices that text needs "Atkinson Hyperlegible" – and only then requests the font file. Until it arrives, the text appears in a fallback font (`font-display: swap` in the CSS) and visibly jumps when the real font replaces it.

- `rel="preload"` – "download this now, it will be needed". The request starts while the head is still being parsed, in parallel with the CSS.
- `as="font"` – the kind of resource. It sets priority and request headers, and it lets the browser match the preloaded file to the later request from `@font-face`. Without `as`, the browser cannot make that match and downloads the font again.
- `type="font/woff2"` – a browser that cannot read WOFF2 skips the preload instead of wasting bandwidth.
- `crossorigin` – the non-obvious one. Fonts are always requested in CORS mode, even from your own server; the CSS Fonts specification demands it. A preload without `crossorigin` is made in "no-cors" mode. The two requests differ in mode, the browser treats them as different resources, and the font is downloaded twice – Chrome then warns in the console that a preloaded resource was not used. The bare attribute means `crossorigin="anonymous"`: CORS mode without cookies, exactly what `@font-face` does.
- Only two of the three font files are preloaded: bold (name, headings, ledger figures) and regular (body text). The italic appears only in a few words of the dictionary entry and loads on demand. Every preload competes with the stylesheet for bandwidth, so preloads are limited to what the first screen needs.
- `rel="stylesheet"` – the CSS, one file of about 29 KB, no third-party styles. It is render-blocking: the browser paints nothing until it has arrived, which prevents a flash of unstyled content.
- `?v=…` – eight hex digits of the file's SHA-256, written by the build (`VERSION` in `build.py`). The server ignores the query and sends the same file; for the browser's cache, the query is part of the address. A changed stylesheet gets a new address, so `.htaccess` can let browsers keep each version for a year without ever pairing a new page with an old stylesheet (see `.htaccess`).

### Structured data: JSON-LD

```html
<script type="application/ld+json">{"@context": "https://schema.org", "@type": "Person", "name": "Peter Stieg", … }</script>
</head>
```

The content of the block, indented for reading (in the file it is one line):

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Peter Stieg",
  "url": "https://peterstieg.com/",
  "image": "https://peterstieg.com/og-image.png",
  "jobTitle": "Head of Marketing",
  "worksFor": {"@type": "Organization", "name": "E+SERVICE+CHECK", "url": "https://www.e-service-check.de/"},
  "description": "Head of Marketing, based in Leipzig. Four leadership roles in e-commerce and B2B, teams of up to nine, up to €240k media budget a month.",
  "address": {"@type": "PostalAddress", "addressLocality": "Leipzig", "addressCountry": "DE"},
  "email": "mailto:info@peterstieg.com",
  "sameAs": ["https://www.linkedin.com/in/peterstieg/", "https://github.com/PeterStieg"],
  "knowsLanguage": ["de", "en", "it", "es", "fr"],
  "alumniOf": [{"@type": "CollegeOrUniversity", "name": "Università degli Studi di Trento"}],
  "hasCredential": [
    {"@type": "EducationalOccupationalCredential", "name": "Data Scientist",
     "url": "https://document-factory.datascientest.com/verify/3225d69a-a3b6-4bd2-bafe-df9381eff729",
     "recognizedBy": {"@type": "Organization", "name": "Université Paris 1 Panthéon-Sorbonne"}},
    {"@type": "EducationalOccupationalCredential", "name": "MLOps Engineer",
     "url": "https://document-factory.datascientest.com/verify/46b46e0c-cd3b-458a-8e9f-4ee08feb9164",
     "recognizedBy": {"@type": "Organization", "name": "Université Paris 1 Panthéon-Sorbonne"}},
    {"@type": "EducationalOccupationalCredential", "name": "Agile project management specialist (IHK)",
     "url": "https://www.thekey.career/zertifikat/ac-2023-bfbe9c/",
     "recognizedBy": {"@type": "Organization", "name": "IHK-Projektgesellschaft"}},
    {"@type": "EducationalOccupationalCredential", "name": "Introduction to Artificial Intelligence (Microsoft)",
     "url": "https://courses.edx.org/certificates/e801d0f98e64454e8b81e052d1947108",
     "recognizedBy": {"@type": "Organization", "name": "Microsoft"}}
  ]
}
```

- `<script type="application/ld+json">` – a data block, not a program. Browsers do not execute scripts with a type they do not know; they keep the text and move on. Search engines and other crawlers parse it as JSON-LD ("JSON for Linked Data"): ordinary JSON whose keys come from a shared vocabulary. Because nothing executes, its position at the end of the head blocks nothing.
- `"@context": "https://schema.org"` – the vocabulary. Every key that follows is a schema.org term: `name` means schema.org/name.
- `"@type": "Person"` – the thing described is a person, not the website and not a company.
- `name`, `url`, `image` – who, where his home on the web is, which image represents him. The image is the Open Graph banner, not a portrait.
- `jobTitle` – "Head of Marketing"; the German page says "Leiter Marketing".
- `description` – the meta description again.
- `address` – a nested `PostalAddress` with only city and country (`DE`, the ISO country code). The full postal address stays on the legal notice, which is kept out of search results.
- `email` – written as a `mailto:` URL.
- `knowsLanguage` – language codes in the same notation as `lang`.
- `alumniOf` – the university, typed as `CollegeOrUniversity`.
- `sameAs` – URLs of other pages about the same person: LinkedIn and GitHub. This is how a search engine joins "Peter Stieg on peterstieg.com", "Peter Stieg on LinkedIn" and "PeterStieg on GitHub" into one entity instead of guessing from matching names. Together with `rel="me"` on the contact links, it is the clearest identity signal a small site can give.
- `hasCredential` – the four certificates, each an `EducationalOccupationalCredential` with a `name`, a `url` pointing to the issuer's verification page, and `recognizedBy` naming the organisation behind it (the Sorbonne, the IHK-Projektgesellschaft, Microsoft). It turns "Certified Data Scientist" from a sentence into a machine-readable claim with a link anyone can check – the same principle as the footnotes in the Education section.
- What it buys: Google offers no special search result for a standalone Person, so nothing visibly changes in the results. The value is disambiguation – which profiles, which job, which credentials belong together – for search engines and any other system that reads schema.org.
- `build.py` produces the block with `json.dumps(…, ensure_ascii=False)`, so "Università" stays readable instead of becoming `Università`. One trap if you ever add text here: the character sequence `</script>` inside a value would end the block early, because the HTML parser knows nothing about JSON.
- `</head>` – end of the metadata.

---

## The body

### Skip link

```html
<body>
<a class="skip" href="#main">Skip to content</a>
```

- `<body>` – everything visible.
- `<a class="skip" href="#main">` – the first focusable element on the page. A keyboard user presses Tab once, sees "Skip to content", presses Enter and lands at `<main id="main">`, past the header with its up to eight links and buttons. Without it, keyboard and screen-reader users would tab through the whole navigation on every visit.
- The CSS parks the link above the visible area (`top: -3rem`) and moves it into view on `:focus`. It is deliberately not hidden with `display: none`, which would also make it unreachable by keyboard.
- Following an in-page link also moves the keyboard's starting point: the next Tab goes to the first link inside `<main>`.

### Header and logo

```html
<header class="top">
<div class="wrap">
<a class="home" href="#top"><span class="word" aria-hidden="true"><span class="caret">&gt;_</span><span class="name">Peter Stieg</span></span><svg class="lockup" xmlns="http://www.w3.org/2000/svg" viewBox="40 -668 1971.03 813" role="img" aria-label="Peter Stieg"><g class="still"><path class="acc" d="…"/><path class="ink" d="…"/></g></svg></a>
```

- `<header>` – directly inside `<body>`, it becomes the page's banner landmark. Screen readers keep a list of landmarks (banner, navigation, main, regions, contentinfo) and let the user jump between them, the way a sighted reader scans a layout.
- `class="top"` – the hook for CSS: sticky position, translucent background, a hairline that appears once the page scrolls.
- `<div class="wrap">` – no meaning, only layout: maximum width and side padding. The same wrapper sits in `<main>` and `<footer>`, so all three align.
- `<a class="home" href="#top">` – the logo links to the hero section (`id="top"`), not to the page's address. On a one-page site, "home" means "back to the beginning" and needs no reload. A side note: `#top` would scroll to the top even without an element of that id, because the HTML specification treats the fragment `top` specially. Here the id exists, so the browser scrolls to the hero.
- **The logo** is the lockup `>_ P/S`, an inline `<svg>`: the prompt `>_` and the P/S monogram, built from the outlines of the site's own font (`src/lockup/`). Inline rather than an `<img>`, because only inline SVG can take its colours from the page's CSS: `class="acc"` and `class="ink"` on the two paths, and `site.css` fills them with `var(--accent)` – the prompt in Bordeaux – and `var(--ink)` – the letters. Both switch with the theme, and in Windows high-contrast mode both take the system's text colour (03-css, High contrast). The file in `src/lockup/` fills the paths with inline `style` attributes; `build.py` swaps them for the two classes, so no page carries an inline style (01-build, section 11).
- `viewBox="40 -668 1971.03 813"` – the drawing in font units: it starts at x = 40 (where the `>` begins) and y = −668 (the top of the P, since SVG's y axis points down), 1971 wide and 813 tall. The CSS sets the height to 28 px; the width follows from the ratio, 2.42 : 1.
- `role="img"` and `aria-label="Peter Stieg"` – to screen readers the drawing is one image with that name, and it gives the link its name: "Peter Stieg, link".
- `<g class="still">` – a group around the two paths, so `site.js` can hide them while it draws the condensing wordmark into the same SVG.
- `<span class="word" aria-hidden="true">` – the previous logo, `>_ PETER STIEG`, kept as text. It is never shown (`visibility: hidden` in the CSS) and hidden from screen readers; it marks where the flying hero name lands, so the script can measure it.
  - Inside it: `<span class="caret">&gt;_</span>` – the prompt, `&gt;` being the escaped `>` – and `<span class="name">Peter Stieg</span>`, whose capitals come from CSS (`text-transform: uppercase`).
  - No whitespace between the spans: inside an inline element, a space or line break would render as a visible space and shift the letters the script measures.
- Docking: `site.js` moves the large hero name into the wordmark's place while you scroll; scrolling on, the wordmark condenses into the lockup. Until the name has arrived, the whole logo has `visibility: hidden`, which also takes it out of the tab order and the accessibility tree. That is intended: at that point the hero name is visible.

### Navigation

`build.py` assembles the `<nav>` from f-string pieces: the three chapter links joined by line breaks, then the Contact button, the language switch and the theme buttons, each on a line of its own. The line breaks are for anything that reads the page as text. A tag is no separator: without whitespace between them, the link texts run together – "01 Profile02 Experience03 Projects…". On screen the whitespace changes nothing. The nav is a flex container, and a flex container ignores text that consists only of whitespace between its items – unlike the inline spans of the logo above; the spacing comes from CSS `gap`. The three parts, quoted one by one:

```html
<nav class="nav" aria-label="Main"><a class="sect" href="#profile"><span class="no" aria-hidden="true">01</span> <span class="label" data-label="Profile">Profile</span></a>
<a class="sect" href="#experience"><span class="no" aria-hidden="true">02</span> <span class="label" data-label="Experience">Experience</span></a>
…
<a class="contact" href="#contact">Contact</a>
…
```

- `<nav>` – a navigation landmark.
- `aria-label="Main"` – its name. Screen readers announce "Main navigation", which distinguishes it from the second `<nav>` in the footer. On the German page the label is "Hauptnavigation".
- `<a class="sect" href="#profile">` – three links to section ids. The fragment `#profile` scrolls to the element with `id="profile"`; `scroll-padding-top` in the CSS stops the target from sliding under the sticky header. The three links are the three chapters; the other sections belong to one of them and are a scroll away.
  - On the other pages the same menu leads to the start page's sections: `href="./#profile"` on the legal pages – the English ones sit next to the English start page, the German ones in `de/` next to the German –, `href="/#profile"` on the 404 (German: `./#profil`, `/de/#profil`). Every link names the folder, not `index.html`: the address search engines know, and one line per page in the statistics. Every page has the same header, so the chapters are one click away from anywhere. `site.js` marks none of them there ("You are here", below): their sections are not on the page.
- `<span class="no" aria-hidden="true">01</span>` – the chapter number, the same as on the heading: 01 Profile, 02 Experience, 03 Projects. `aria-hidden` keeps the link's name "Profile" for screen readers. Below 56rem the CSS hides the numbers, so the header still fits.
- `<a class="contact" href="#contact">Contact</a>` – Contact outside the numbering (since 01.12.2026; before, "04 Contact" was the fourth chapter link). A plain link to the section, set as a pill like the switches beside it (chapter 3). No number, no `aria-current`: while Contact is read, no chapter is marked. On the legal pages and the 404s it reads `class="contact solo"` and leads to the start page's section (`./#contact`, `/#contact`).
  - Below 48rem the chapter links and, on the start pages, the button hide: there the jump control's list ends with Contact, under a rule. The legal pages and the 404s have no jump control, so `.solo` keeps the button in their header.
- `<span class="label" data-label="Profile">` – the label in its own span, plus a copy as a data attribute. HTML ignores `data-*` attributes; they exist for CSS and scripts. Here the CSS prints a hidden bold copy of the label to keep the link's width constant when it turns bold.
- **You are here:** while scrolling, `site.js` gives the link of the chapter being read `aria-current="location"` – "the current location within this set of links". The CSS then styles the link like the heading it points to: number in the accent colour, label in ink and bold. In P⁴ and Languages the menu marks Profile, in Education Experience, and so on – like a slide deck whose header shows the current part on every slide.
- On narrow screens the CSS hides the `.sect` links with `display: none`, which hides them from screen readers as well.
- The German page uses German ids (`#profil`, `#werdegang`, `#projekte`, `#kontakt`), so shared links read naturally in each language. They come from the `ids` map in `build.py`.

```html
<span class="langs" role="group" aria-label="Language"><span aria-current="page" title="English">EN</span> <a href="de/" hreflang="de" lang="de" title="Deutsch" data-twins='{"profile":"profil","skills":"kompetenzen","languages":"sprachen","experience":"werdegang","education":"ausbildung","projects":"projekte","contact":"kontakt","sources":"quellen","freelance":"freiberuflich","rome-2010-2014":"rom-2010-2014","customer-portal":"kundenportal","call-and-inquiry-pipeline":"anruf-und-anfragen-pipeline","document-extraction":"dokumentenextraktion","rakuten-product-classification":"rakuten-produktklassifikation","rakuten-classification-mlops":"rakuten-klassifikation-mlops"}'>DE</a></span>
```

- `<span class="langs" role="group" aria-label="Language">` – a span carries no meaning; `role="group"` turns it into a named group, so a screen reader announces "Language, group" on entering. Visually it is the pill around EN and DE.
- The space between `EN` and `DE` – the same reason as the line breaks between the links: as text the pill reads "EN DE", not "ENDE". The CSS makes the pill `inline-flex`, so the space does not render either.
- `<span aria-current="page" title="English">EN</span>` – the current language is not a link; a link to the page you are on is a dead end.
  - `aria-current="page"` – screen readers that support it announce "current page". The CSS uses the same attribute (`.langs [aria-current]`) to set the label bold: one attribute drives both meaning and style.
  - `title="English"` – the tooltip on hover.
- `<a href="de/" hreflang="de" lang="de" title="Deutsch">DE</a>`:
  - `href="de/"` – relative, the folder: the server answers with its `index.html`. The address in the browser is then `/de/`, the same as the canonical tag and the sitemap name. (Opened straight from disk, a folder link shows a file list – serve `site/` locally instead, `python3 -m http.server -d site`.)
  - `hreflang="de"` – "the target is in German". On an `<a>` this is only an advisory hint; search engines use `hreflang` from the `<link>` tags in the head, not from ordinary links.
  - `lang="de"` – the link text itself is German, so a screen reader pronounces it with German rules. The convention for language switches: each language is named in that language.
  - `title="Deutsch"` – tooltip, again in its own language.
  - `data-twins='{…}'` – on the start pages only: which id each block has on the other page, where it differs – `"experience":"werdegang"`, `"freelance":"freiberuflich"`, `"customer-portal":"kundenportal"`. Blocks are the sections, every role and every project; a role named after its company keeps its id (`#sportspar` on both pages) and is left out. When the link is about to be used, `site.js` appends the id of the block being read, so the other page opens there instead of at the top (04-js, Language switch). Single quotes around the value, because the JSON inside is full of double quotes. Without JavaScript the attribute does nothing and the link leads to the top, as before.
- On the German page the roles swap: `EN` is the link (`../`, `hreflang="en" lang="en"`), `DE` is the `aria-current` span.
- On the legal pages the switch leads to the same page in the other language: from `legal-notice.html`, `DE` goes to `de/impressum.html`; from `de/datenschutz.html`, `EN` goes to `../privacy.html`.

```html
<span class="themes" role="group" aria-label="Theme"><button type="button" data-theme-set="light" aria-pressed="false" aria-label="Light" title="Light"><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><circle cx="8" cy="8" r="3"/><path d="M8 1v1.6M8 13.4V15M1 8h1.6M13.4 8H15…"/></svg></button><button type="button" data-theme-set="dark" aria-pressed="false" aria-label="Dark" title="Dark"><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M13.6 10.2A6 6 0 0 1 5.8 2.4a6 6 0 1 0 7.8 7.8z"/></svg></button></span></nav>
</div>
</header>
```

- `<span class="themes" role="group" aria-label="Theme">` – the same group pattern as the languages. German: "Darstellung".
- `<button type="button">` – a real button, not a clickable `<div>`: focusable, reacts to Enter and Space, announced as a button – all built in. `type="button"` states that it submits nothing; the default type is `submit`, which would matter inside a form.
- `data-theme-set="light"` – a custom data attribute. Any attribute that starts with `data-` is valid HTML and reserved for the page's own scripts. `site.js` reads it as `button.dataset.themeSet` and copies the value to `<html data-theme>`.
- `aria-pressed="false"` – makes the button a toggle button. A screen reader says "Light, toggle button, not pressed". `site.js` sets `"true"` on the button of a stored pick and updates both on every click; a click on the pressed button releases the pick, and the page follows the system again. With no pick, neither button is pressed – the device decides. The CSS styles `[aria-pressed="true"]`, so again one attribute drives both the announcement and the look. Both start as `"false"` in the HTML because the build cannot know the visitor's pick.
- `aria-label="Light"` – the accessible name. The button contains only an icon; without a label it would be announced as "button" and nothing else. German: "Hell", "Dunkel".
- `title="Light"` – the tooltip for mouse users. It does not replace `aria-label`: tooltips need a hover, which touch and keyboard users do not have, and screen readers handle `title` inconsistently.
- `<svg viewBox="0 0 16 16" aria-hidden="true" focusable="false">` – an icon drawn inline:
  - `viewBox="0 0 16 16"` – the drawing's own coordinate system, 16 × 16 units. CSS sets the real size (`1rem`), and the drawing scales to fit.
  - `aria-hidden="true"` – the icon is decoration; the name comes from the button's `aria-label`.
  - `focusable="false"` – Internet Explorer and the old Edge made inline SVGs tab stops. Modern browsers do not need it; it costs nothing.
  - Sun: `<circle cx="8" cy="8" r="3"/>` is the disc in the center (center at 8/8, radius 3). The `<path>` draws eight short rays, each an `M` (move to) followed by a short line: `v` vertical, `h` horizontal, `l` a relative line in any direction.
  - Moon: one closed path of two arcs with radius 6 (`A` absolute, `a` relative) that meet at two points – one bulges out, the other cuts in, which leaves a crescent. `z` closes the shape.
  - No colors in the SVG: CSS sets `fill: none; stroke: currentColor`, so the icons take the text color and follow the theme automatically.
- Without JavaScript the whole group is hidden (`html:not(.js) .themes`): a button that cannot work should not be offered.

- Strictly, `<nav>` is meant for navigation links; the theme buttons sit inside it because they share the header row. Screen readers cope with this without problems.

### Minimap

```html
<div class="minimap" aria-hidden="true"></div>
```

- An empty container. `site.js` fills it with one thin bar per rendered line of text in `<main>` – like the code overview in an editor – and lets you click or drag on it to scroll. CSS shows it only on wide and tall enough screens (at least 74rem × 30rem).
- `aria-hidden="true"` – it is a picture of the page, not content. Without the attribute, a screen reader could run into dozens of empty spans. It contains nothing focusable, which is the condition for using `aria-hidden` safely: a hidden element that can still receive focus leaves keyboard users on an invisible, nameless stop.
- A `<div>`, because HTML has no element for "decorative scroll widget".

### `<main>`

```html
<main id="main" data-torch="{&quot;tags&quot;: [&quot;&quot;, &quot;HTML&nbsp;· again: build.py&quot;, …]}">
<div class="wrap">
```

- `<main>` – the main landmark: the content that is unique to this page. One per page.
- `id="main"` – the target of the skip link.
- `data-torch` – the strings of the torch, in the page's language, as JSON. The torch is `site.js`'s view of the page's code (chapter 4): typing `sudo` anywhere on the page lays a light over it that follows the pointer and shows, where it falls, the HTML of every block of text; typed again, the lines of `build.py` that wrote it; a third time, off. Esc ends it, `?` or F1 opens a card with the keys. On a phone, a tap on `sudo` in the prompt does what typing does; the light then stays where the finger tapped, and a tap on the line under it goes one level deeper.
  - Inside an attribute every `"` must be written `&quot;`; the browser decodes them, and `site.js` reads clean JSON from `dataset.torch`. The `&nbsp;` before each `·` comes from `dots()`, as everywhere in the body.
  - As an attribute the strings stay out of the page's text – nothing for search engines or parsers to read as content.
  - Every page carries it – the start pages, the four legal pages and the two 404s – so the torch works everywhere.

### Hero

```html
<section class="hero" id="top">
<h1>Peter Stieg</h1>
<p class="tagline" lang="en">Performance&nbsp;Marketing&nbsp;· Data&nbsp;Science</p>
<p class="claim" lang="en">Marketing leadership with root access</p>
<p class="prompt" lang="en"><span class="caret" aria-hidden="true">&gt;_</span><span class="cmd" aria-hidden="true"><span class="sudo">sudo</span> dream plan ship</span><span class="sr-only">sudo dream plan ship</span><span class="cursor" aria-hidden="true"></span></p>
</section>
```

- `<section>` without a name – a section becomes a region landmark only when it has an accessible name (`aria-label` or `aria-labelledby`). The hero has none on purpose: it opens `<main>`, which is already a landmark, and its `<h1>` is the first thing a screen reader meets there. A name would only make the screen reader say "Peter Stieg" twice – once for the region, once for the heading.
- `id="top"` – the target of the logo and of the jump control's up link, as long as there is no section above to go to (and always without JavaScript).
- `<h1>` – the one top-level heading. Search engines read it as the page's main topic; screen-reader users reach it with a single key (H or 1 in most screen readers). Once the name has docked into the header, the CSS fades this `<h1>` out with `opacity: 0` (plus `pointer-events: none`, so it cannot be clicked or selected while invisible). Unlike `visibility: hidden` or `display: none`, opacity leaves the element in the accessibility tree: heading navigation still finds the `<h1>` while the page is scrolled down.
- `<p class="tagline" lang="en">` – three `&nbsp;` keep "Performance Marketing" and "Data Science" together and glue the middle dot to "Marketing". On a narrow phone the line can only break after the dot. `build.py` inserts the first two in the hero template; `dots()` adds the one before the dot. `lang="en"` marks the tagline as an English brand element, which matters on the German page.
- `<p class="claim" lang="en">` – the claim. `lang="en"` is redundant on the English page and essential on the German one (see "English inside the German page").
- `<p class="prompt" lang="en">` – the typing line, built from four spans:
  - `.caret` – `>_`, decorative, hidden from screen readers.
  - `.cmd` with `aria-hidden="true"` – the visible text. `site.js` empties it and types it again, letter by letter. It is hidden from screen readers so they never catch a half-typed "sudo dre".
  - `.sr-only` – the same text for screen readers only. The class does not use `display: none` (that would hide it from screen readers too); it shrinks the box to 1 × 1 px and clips it. Invisible on screen, present in the accessibility tree. Side effect: selecting and copying the whole line usually copies the motto twice.
  - `.cursor` – an empty span that CSS draws as a blinking block.
- Without JavaScript nothing is typed: `.cmd` simply shows the full text. When the visitor has turned on "reduce motion" in the operating system, `site.js` skips the typing too.

### The section pattern

```html
<section class="sec" id="profile" aria-labelledby="h-profile">
<h2 id="h-profile"><span class="no" data-no="01" aria-hidden="true"></span> Profile</h2>
<div class="body">
…
</div>
</section>
```

Every content section comes from this template (function `section()` in `build.py`):

- `<section>` – a thematic group with its own heading.
- `id="profile"` – the target for `#profile` links.
- `aria-labelledby="h-profile"` – names the region after its heading, so the screen reader's landmark list reads "Profile, Experience, Projects …". It points to the heading's id instead of repeating the text in `aria-label`: the name always matches the visible heading, and it is translated along with it (some browser translation tools leave `aria-label` untranslated).
- `<span class="no" data-no="01" aria-hidden="true"></span>` – the chapter number, like the parts of a slide deck. The page has three chapters: 01 Profile, 02 Experience, 03 Projects. `aria-hidden` keeps the number out of what screen readers announce, so the region is still named "Profile", not "01 Profile".
  - The span is empty: the number sits in `data-no`, and the CSS draws it in front (`content: attr(data-no)`, chapter 3) – since 03.12.2026. Text drawn by CSS is not part of the page's text, so plain text, search snippets and CV parsers read "Profile". On screen nothing changed.
- The sections inside a chapter repeat its number with a second class, `<span class="no ghost" data-no="01" aria-hidden="true"></span>` on P⁴. The CSS makes it invisible; it only keeps the space, so the title lines up with the chapter's title. Contact and Sources, in no chapter, carry an invisible `00`. As text, these were the numbers machines did read: "00 Contact", "01 P⁴", "02 Education" – with the attribute, the titles stand alone.
- `<h2 id="h-profile">` – the heading, with the id the section points to. Heading levels form an outline: `h1` (name) → `h2` (sections) → `h3` (roles, fields, project groups) → `h4` (single projects). Screen-reader users move through this outline the way sighted users skim bold text.
- `<div class="body">` – the content column next to the sticky heading (CSS grid). No meaning.
- The eight sections make eight region landmarks. That makes the landmark list longer; in exchange, every section is one keystroke away.

### Profile: a dictionary entry

```html
<div class="entry">
<p class="hw"><dfn>mar<span class="syl">·</span>ke<span class="syl">·</span>tin<span class="syl">·</span>ker<span class="syl">·</span>er</dfn> <span class="pos">noun</span> <span class="ety">[<i>marketer</i> × <i>tinkerer</i>]</span></p>
<p class="def">A marketing leader who builds the tools behind the campaigns – and the teams that run them.</p>
</div>
```

The section opens with the word "marketinkerer", set like an entry in a dictionary.

- `<div class="entry">` – groups the entry for spacing.
- `<p class="hw">` – the headword line (hw = headword, dictionary jargon).
- `<dfn>` – "this is the defining instance of the term". HTML has an element for exactly this; it tells machines that the surrounding text defines "marketinkerer". Browsers set `<dfn>` in italics by default; the CSS resets it to upright bold. Strictly, the HTML specification wants the definition inside the same paragraph as the `<dfn>`; here it follows in the next `<p>`. No browser or validator objects.
- `<span class="syl">·</span>` – syllable separators in a muted color. English dictionaries such as Merriam-Webster separate syllables with middle dots; the German page uses vertical bars as Duden does: `Mar|ke|tin|ke|rer`. Each language follows its own dictionary convention. The trade-off: a screen reader may read the word as five fragments, depending on its punctuation settings.
- `<span class="pos">noun</span>` – part of speech. German: `der; -s, -` (article, genitive, plural – Duden notation).
- `<span class="ety">[<i>marketer</i> × <i>tinkerer</i>]</span>` – the etymology. `<i>` marks text in an "alternate voice" – here words mentioned as words, which dictionaries set in italics. `×` is the multiplication sign, not the letter x. On the German page the two words carry `lang="en"`: `<i lang="en">marketer</i>`.
- `<p class="def">` – the definition.

### Profile: text and results ledger

```html
<p>Online marketing since 2010 – leadership roles at four companies, with marketing and design teams of up to nine people in <span class="nw">e-commerce</span> and B2B. Certified Data Scientist and MLOps Engineer.</p>
<dl class="ledger" aria-label="Selected results">
<div><dt>Leads &gt; 2×</dt><dd>inbound inquiries year over year<br><a href="#e-service-check">E+SERVICE+CHECK<span class="jmp"><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M8 2.5v10.7M3.4 8.8 8 13.4l4.6-4.6"/></svg></span></a></dd></div>
<div><dt>RoAS <span class="nw">7.6 <span class="arr"><svg viewBox="0 0 16 10" aria-hidden="true" focusable="false"><path d="M1 5h13.5M10 1.2 14 5l-4 3.8"/></svg><span class="sr-only">to</span></span> 7.8</span></dt><dd>with spend up 8.8% to €1.7m<br><a href="#brandible">Brandible<span class="jmp">…</span></a></dd></div>
<div><dt>Media budget <span class="nw">€6k <span class="arr">…<span class="sr-only">to</span></span> €240k</span></dt><dd>per month, at a RoAS of 4.0<br><a href="#posterlounge">Posterlounge<span class="jmp">…</span></a></dd></div>
</dl>
```

- `<p>` – a plain paragraph. It names the certificates without the school; the school and its partner university stand in Experience and Education, where they are dated.
- `<span class="nw">e-commerce</span>` – the word on one line (since 03.12.2026): a hyphen is a break opportunity, and at 390 px the line broke after "e-" (German "E-Commerce" on desktop). The span sets `white-space: nowrap`, as for the figure pairs below; the text keeps its normal hyphen, so a search for "e-commerce" finds it. The same span holds the word in SportSpar's Scope and the Rakuten card.
- `<dl>` – a description list: pairs of a term (`<dt>`) and its description (`<dd>`). The classic use is a glossary, but any name–value pairing qualifies – here result → context. A table would claim rows and columns that are not there; a `<ul>` would lose the pairing.
- `aria-label="Selected results"` – a name for the list. Screen readers differ in whether they announce a name on a `<dl>`, so it is a bonus; the section heading carries the context anyway.
- `<div>` around each `<dt>`/`<dd>` pair – allowed inside `<dl>`, but only `<div>` and only around complete groups. It gives CSS one box per row for the dividing lines.
- `<dt>Leads &gt; 2×</dt>` – what was measured, then the figure: the escaped `>` and the multiplication sign, "more than twice". All three results open this way – Leads, RoAS, Media budget –, so the word a reader scans for stands first.
- `<dd>` – one line of context, then `<br>` and the company. The three contexts are about equally long, so every result takes the same two lines under its figure. The `<br>` also separates them in plain text.
- The rows run newest first, in the order of the timeline they link into: E+SERVICE+CHECK, Brandible, Posterlounge. That puts the strongest figure, the media budget, last; one order throughout the page weighed more.

The company link:

- `<a href="#posterlounge">Posterlounge…</a>` – every result ends with its company, and the name leads to that company's role under Experience, `<li class="role" id="posterlounge">`. The figure makes the claim; one click further are the team, the scope and the years behind it.
- `<span class="jmp">` – a small ↓ after the name, inside the link: the down arrow of the jump control (the constant `DOWN_SVG` in `build.py`), its SVG `aria-hidden` as there. The CSS raises it and sets it in the accent colour, like the footnote numbers after "People". It says "this link stays on the page and leads further down"; its counterpart is the muted ↗ after every link that leaves the site (see "Links that leave the site"). Inside the link it is part of the click target, but the link's underline does not run under it: the span is an `inline-block`, and text decoration does not propagate into inline-blocks. The link's name stays "Posterlounge", and as text the row ends with the company name and nothing else.
- In `build.py` a ledger row is a tuple of figure, text and company key; the map `COMPANIES` turns the key into the name shown (see 01-build).
- The ids are the same on both pages: unlike the section ids, `#posterlounge` is not translated, because a company has one name in every language.
- After the jump, the CSS sets the dates and the title of the targeted role in the accent colour (`.role:target`), so you see where you landed – the same idea as the highlighted footnote under Sources.

The drawn arrow:

- `<span class="arr">` – the arrow → is not part of the Atkinson Hyperlegible font. A text arrow would come from a fallback font and look foreign, so `build.py` (function `t()`) replaces every → in the copy with this drawn version.
- `<span class="nw">` around the figure pair – "€6k → €240k" as one unit (since 01.12.2026). The drawn arrow is an inline-block, and a line may break on either side of one; "€6k →" ended a line and "€240k" began the next. With `white-space: nowrap` the pair moves to the next line whole. The same span wraps every pair in the Result lines.
- `<svg … aria-hidden="true">` – the drawing, hidden from assistive technology.
- `<span class="sr-only">to</span>` – the arrow's word as text, invisible on screen (the `.sr-only` class from the hero). A screen reader reads "€6k to €240k"; a text arrow would be read as "right arrow", which makes no sentence. Because the word is real text, everything else that reads the page as text gets the same sentence: a copy and paste, a search engine, a parser. An `aria-label` on the span would serve screen readers only – it is not text, and a copy would read "€6k €240k", two figures with nothing between them. The German page uses `auf`: "6.000 auf 240.000 €".
- The path `M1 5h13.5M10 1.2 14 5l-4 3.8`, in a 16 × 10 `viewBox`, command by command:
  - `M1 5` – move the pen to x 1, y 5 (the vertical middle) without drawing.
  - `h13.5` – a horizontal line 13.5 units to the right: the shaft.
  - `M10 1.2` – lift the pen, move to the upper end of the arrowhead.
  - `14 5` – coordinates without a command letter after `M` count as "line to": a line down to the tip at 14/5.
  - `l-4 3.8` – lowercase means relative: 4 units left, 3.8 down – the lower half of the head.
  - The stroke color is `currentColor` (set in CSS), so the arrow always matches the surrounding text.

### P⁴

```html
<section class="sec" id="skills" aria-labelledby="h-skills">
<h2 id="h-skills"><span class="no ghost" data-no="01" aria-hidden="true"></span> P<sup>4</sup></h2>
<div class="body">
<div class="fields">
<div><h3>Performance</h3><p>Google Ads, Microsoft Advertising, Meta, LinkedIn, Pinterest, Outbrain, Taboola; Amazon, Otto, Cdiscount – product feeds in PHP and Python. Optimised for RoAS, ACoS and CPL.</p></div>
…
<div><h3>People</h3><p>International marketing and design teams of up to nine, including career changers from retail and fine arts. Recruiting and in-house training in SEA, social media and data analysis.</p></div>
</div>
</div>
</section>
```

- `id="skills"` – not linked from the navigation, but addressable: what the section holds, in a word a reader would type. German: `kompetenzen`. (Until 22.11.2026: `fields` and `p-wie-peter`.)
- `P<sup>4</sup>` – "P to the power of four" for the four Ps. `<sup>` is meant for typographic conventions that need superscript (exponents, footnote marks), so this is correct use. Screen readers usually ignore the superscript and say "P4"; that is also the section's name in the landmark list.
- `<div class="fields">` – the section starts straight with its grid: 2 × 2 once the content column is wide enough (a container query, see 03-css). Four `<div>`s, each with an `<h3>` and a `<p>`. Not a list: each block stands on its own with a heading, and headings are more useful for navigation than list items.
- On the German page the four `<h3>` carry `lang="en"`, because the four Ps stay English.
- Plain prose in all four, no labels inside: Performance groups its channels with a semicolon – ad platforms; marketplaces (25.11.2026) –, Pixels its work the same way – corporate identity; online; print (19.11.2026). All four run to the same length, in both languages and without exception (25.11.2026): five lines on a phone at 360 and 390 px, four at 412, three at 820, five in the two columns of a wide screen (1024 to 1440 px) – measured, as the line count depends on where the words break. The German Pixels names its three products in the order that fits at 412 px, "Beschilderung, Fahrzeugbeklebung und Arbeitskleidung": in the English order, "Fahrzeugbeklebung" wrapped and took a fifth line. A change to any of the texts needs measuring again. At 768 px the four fields stand in one column, 472 px wide: the section has split into heading and content there, and two field columns of 216 px each were too narrow (03-css, Fields of work).

### Languages

```html
<section class="sec" id="languages" aria-labelledby="h-languages">
<h2 id="h-languages"><span class="no ghost" data-no="01" aria-hidden="true"></span> Languages</h2>
<div class="body">
<ul class="lines"><li>German (native)</li><li>English C2</li><li>Italian C2</li><li>Spanish B1</li><li>French A2</li></ul>
</div>
</section>
```

- A section of its own since 22.11.2026, the last of chapter 01: the ghost `01` lines its title up with Profile's, and the menu marks Profile while it is read. Before, the languages were the last row of Education, between the degrees.
- `<ul class="lines">` – one language per line, the level after the name. Five languages are five items of the same kind, so they form a list: a screen reader announces "list, 5 items" and can step through them. The CSS removes the bullets and the indent (03-css).
- German: `id="sprachen"`, "Deutsch (Muttersprache)" … "Französisch A2". The levels follow the Common European Framework of Reference (A1 to C2), the scale used across Europe.


### Experience: a reversed timeline

```html
<ol class="roles" reversed>
<li class="role" id="e-service-check">
<p class="when">since 11/2025<br><span class="dur" data-from="2025-11" data-units="year,years,month,months">1 year 2 months</span></p>
<div>
<h3>Head of Marketing</h3>
<p class="org"><a href="https://www.e-service-check.de/" target="_blank" rel="noopener"><span class="nw">E+SERVICE+CHECK<span class="newtab">…</span></span></a>&nbsp;<span class="place">· Laucha</span></p>
<p class="ctx">TÜV-certified electrical safety inspections (DGUV V3/V4), nationwide, 349 employees.</p><ul class="tree"><li><span class="k">Team:</span> two – marketing and marketing assistance</li><li><span class="k">Scope:</span> marketing, lead generation, design and automation, built from scratch – SEA, SEO, email marketing, events, employer branding; project management in Asana</li><li><span class="k">Result:</span> inbound inquiries more than doubled year over year; new corporate identity incl. groundwork for an EUIPO trademark application</li></ul>
</div>
</li>
…
</ol>
```

Eleven entries; the first stands for all.

- `<ol>` – an ordered list, because the order carries meaning: it is a timeline. A `<ul>` would say "these items could come in any order".
- `reversed` – an attribute only `<ol>` has: the numbering counts down instead of up. Without it the first item is number 1; with it the first item gets the highest number, here 11, and the last number 1. The list runs newest first, so counting down makes the numbers chronological: the oldest entry is number 1, the newest number 11. The CSS hides the numbers (`list-style: none`), so nothing changes on screen; you see them only if the stylesheet fails to load. The attribute keeps the list's numbering in line with its order for everything that reads it – assistive technology, a browser without the stylesheet, a parser. The two lists behind the disclosures further down run newest first as well and carry it for the same reason.
- A known quirk: Safari has, in many versions, stopped announcing lists as lists in VoiceOver once CSS sets `list-style: none`. The usual fix is `role="list"` on the list. It applies to all unstyled lists on this page.
- `<li class="role" id="e-service-check">` – one position. The `id` makes it a link target: the ledger in the Profile links to three roles – E+SERVICE+CHECK, Brandible and Posterlounge –, the language switch lands on any of them. Every role has one, from its `id` field in `build.py`: the company's name (`#sportspar`), the course for the trainings (`#liora-ds`), a German one on the German page where the role is named after what it was (`#freelance`, `#freiberuflich`).
- `<p class="when">` – the period, in the left column on wide screens, and under it the role's length.
- `<br>` – puts the duration on a line of its own. It also keeps dates and duration apart in plain text: text extraction turns a `<br>` into a line break, so the two do not run together as "since 11/20251 year".
- `<span class="dur">1 year</span>` – the duration in full words, "5 years 9 months" rather than abbreviations to decode; German "5 Jahre 9 Monate". It is counted like LinkedIn counts: first and last month included, so 10/2017 – 06/2023 makes 69 months, 5 years 9 months. `build.py` reads the dates from the period (`months()`) and writes the words (`duration()`, with the singular and plural from the key `dur` of each language). The CSS sets the line a little smaller.
- `data-from="2025-11"` and `data-units="year,years,month,months"` – only on the role that is still running, the one whose period has a single date. The build counts it up to the build date, so the "1 year 2 months" in the file is the count of the build day, 1 December 2026. `site.js` recounts it from `data-from` when the page loads, with the words from `data-units` – the German page carries `Jahr,Jahre,Monat,Monate`, so the script itself contains no language. The duration never goes stale between two uploads; without JavaScript, the build's count stands.
- `<div>` – groups everything else into the right column, so the CSS grid gets exactly two columns: date | details.
- `<h3>` – the job title. As a heading, every role is reachable through heading navigation.
- `<a href="https://www.e-service-check.de/" target="_blank" rel="noopener">` – the company name links to its website, in a new tab; the next section takes the link apart. All seven roles at a company link it; the two Liora trainings link the course page of each (below), and the 2010–2014 entry links five of its six companies behind its disclosure. The freelance entry links nothing: the client sites are offline. The names carry no legal form – "E+SERVICE+CHECK", not "E+SERVICE+CHECK GmbH": the names people know, and the ↗ already leads to the website.
- `<p class="org">` with `<span class="place">· Laucha</span>` – employer and location; the span mutes the location. The `&nbsp;` before the span glues the dot to the end of the link, the name with its ↗, so the location can wrap to the next line but the dot never starts it (see "Non-breaking spaces and middle dots").
- `<p class="ctx">` – one line of company context. Optional: `build.py` emits it only for roles that have a `ctx`, and the `place` span only for roles that have a place (the freelance entry has none).
- `<ul class="tree">` – the details as an unordered list, styled like the output of the Unix `tree` command – the format of the #JobAlert posts. The branches `├──` and `└──` are not characters in the HTML but CSS borders on `::before` and `::after`. They align in any font, and screen readers do not read out box-drawing characters.
- `<span class="k">Scope:</span>` – the key with its colon, set bold by the CSS. The colon is text in the HTML, not CSS-generated content (`::after`): generated content is not part of the document's text, so a text extraction would read "Scope marketing, design …" without it. With the colon in the HTML, screen readers, search engines and a copy and paste all get "Scope: marketing, design …". On the German page the keys carry `lang="en"` – Scope, Team, Result are brand vocabulary.
- The same three keys, in the same order, wherever there are facts for them: Team (who), Scope (what), Result (what came of it). Someone comparing two roles finds the same kind of fact in the same place. Facts that fit none of the three go elsewhere: the company into the `ctx` line, the job titles at Posterlounge into a disclosure (see "Experience: five positions behind a disclosure"). For the two Liora trainings, Scope is the curriculum and Result the certificate with its capstone project.
- Two entries are trainings, not jobs, and their titles say so: `<h3>Data Scientist training</h3>` and `<h3>MLOps Engineer training</h3>`, German "Weiterbildung Data Scientist" and "Weiterbildung MLOps Engineer". Working hours appear only where they are the exception – "(part-time)" at Rapidobject, which overlapped both. The trainings stay in the timeline: full-time from 02 to 07/2025, between Brandible (until 12/2024) and E+SERVICE+CHECK (from 11/2025), they show what that stretch was. The word in the title keeps them from reading as positions.
- Their company line links Liora and names the Sorbonne after the link:

  ```html
  <p class="org"><a href="https://liora.io/en/courses/data-ai/mlops" target="_blank" rel="noopener"><span class="nw">Liora<span class="newtab">…</span></span></a>&nbsp;· Université Paris 1 Panthéon-Sorbonne&nbsp;<span class="place">· Remote</span></p>
  ```

  - The link leads to the course page of that training – the same page as "Course page" in its footnote under Sources, but without `hreflang="en"` there.
  - "· Université Paris 1 Panthéon-Sorbonne" stands outside the link: the ↗ belongs to Liora's page, and the partner is not part of that target. `build.py` writes it from the role's key `with`; the `&nbsp;` comes from `dots()`.
  - "(formerly DataScientest)" stands in Education, not here (see "Education and footnote references").
- Variants among the eleven entries: some have no `ctx`, one has no place (the freelance entry), some have only a Scope line, and the Brandible and Posterlounge entries contain the drawn arrow inside their tree items. Brandible's Scope also carries two footnote references, to the customer video and the TV episode it names (see Sources). Two entries hold more behind a disclosure: Posterlounge its four titles, the last entry its six positions.
- The freelance entry is the one without months, without a length and without a link:

  ```html
  <p class="when">2013 – 2020</p>
  <div>
  <h3>Freelance: websites, design, translation</h3>
  <p class="org">Alongside employment</p>
  ```

  - Years only, and no length under them (since 25.11.2026; "8 years" before): next to the full-time roles of those years, a length read as eight years of main work. The role key `nodur` in `build.py` leaves out the `<br>` and the `<span class="dur">`.
  - "Alongside employment" in the company line, where the other entries name an employer: the work ran next to the jobs of those years, so the entry overlaps them in the timeline.
  - Its Scope names the work and TextMaster, the platform the translations went through, without a link: TextMaster now belongs to Acolad. Its Result names the two client sites, a music school and a kiteboarding school in Rome – offline today, so no link either.

### Links that leave the site

```html
<a href="https://www.e-service-check.de/" target="_blank" rel="noopener"><span class="nw">E+SERVICE+CHECK<span class="newtab"><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M4 12 12.5 3.5M6 3.5h6.5V10"/></svg><span class="sr-only"> (opens in a new tab)</span></span></span></a>
```

The company name is the first of 30 links on each page that lead to another website: fifteen in Experience – seven company websites and the two Liora course pages in the roles, all six early positions –, GitHub and Demo under Projects, LinkedIn, GitHub and the map under Contact, "Verify credential", "Course page" and the two videos under Sources. All of them open in a new tab, and all come from one function in `build.py`, `offsite()`, so they carry the same markup. Links within the site keep the tab: the ledger and the footnotes, the menu, the language switch, the legal pages. So does the mail link, which hands the address to the mail program and opens no page.

- `target="_blank"` – opens the target in a new tab (some browser settings make it a new window). peterstieg.com stays open in the tab behind it, at the same scroll position: a visitor checks a company or a credential and comes back to the place they left. The price: the new tab has no history to go back to, and the link no longer leaves the choice of tab to the visitor. That is why it announces itself, to the eye and to the ear (the next points).
- `rel="noopener"` – a page opened in a new tab normally receives a reference to the page that opened it, `window.opener`, and can use it to send that tab to another address – for example to a copy of a login page while the visitor reads the new tab, known as reverse tabnabbing. `noopener` withholds the reference. Current browsers already treat every `target="_blank"` link this way (Chrome since version 88, Firefox 79, Safari 12.1); the attribute states it explicitly and covers older browsers. `noreferrer` is not set, so the target still learns which site the visitor came from – the site, not the page: the referrer policy in `.htaccess` sends only the origin to other sites.
- `<span class="newtab">` – the marker for the eye: a small ↗, an arrow pointing out of the page, drawn as an SVG (the constant `OUT_SVG` in `build.py`) and `aria-hidden` like every icon here. Its path `M4 12 12.5 3.5M6 3.5h6.5V10` draws the shaft from bottom left to top right, then the head as one corner: along the top to the tip, and down. WCAG recommends warning before a link opens a new window (technique G201), and the ↗ is the common sign for it. It is the counterpart of the ↓ in the ledger and built the same way – raised, an `inline-block`, so the link's underline does not run under it – but quieter: muted instead of the accent colour, a little smaller, in the accent only on hover and keyboard focus. The accent marks belong to what stays on the page – footnote numbers, the ↓; the muted ↗ leaves it. The details are in 03-css.
- `<span class="sr-only"> (opens in a new tab)</span>` – the same notice for screen readers, as text: hidden on screen by the `.sr-only` class from the hero, present in the accessibility tree. It sits inside the link, so it becomes part of the link's accessible name, "E+SERVICE+CHECK (opens in a new tab)" – also when a screen-reader user tabs from link to link or calls up a list of all links, where the text around a link is not read. After the `</a>` it would be ordinary text that only reading on reaches. The leading space keeps it apart from the last word. German: "öffnet in neuem Tab", the UI string `new_tab`.
- `<span class="nw">E+SERVICE+CHECK…</span>` – the last word of the link text and the ↗ share a span with `white-space: nowrap`. An `inline-block` is a break opportunity on both sides, so without the span the ↗ could wrap onto a line of its own – on phones 320 to 390 px wide it did. Inside the span, it moves to the next line together with the word. `offsite()` splits the text at its last space (`rpartition(" ")`): "YOUniversal Media" keeps "YOUniversal " outside the span, a one-word text such as "E+SERVICE+CHECK" or "LinkedIn" goes in whole. A word joiner (U+2060) between word and arrow, the usual way to forbid a break, did not stop it in Chromium.
- `offsite(c, url, text, attrs="", mark=OUT_SVG, kind="")` – extra attributes come in `attrs` and are written as they are: `hreflang="en"` for the course pages, `rel="me noopener"` for the two profiles under Contact. If `attrs` contains a `rel`, the default `rel="noopener"` is left out, so the profile links keep their `me` (see "Contact").

### Experience: three promotions behind a disclosure

```html
<li class="role" id="posterlounge">
<p class="when">10/2017 – 06/2023<br><span class="dur">5 years 9 months</span></p>
…
<p class="ctx">Online shops for wall art, art prints and frames in more than 15 European countries.</p><ul class="tree">…</ul>
<details class="more">
<summary>Three promotions</summary>
<ol class="tree" reversed><li>Head of Marketing<br><span class="at">09/2021 – 06/2023&nbsp;· 1 year 10 months</span></li><li>Senior Marketing Manager<br><span class="at">10/2020 – 08/2021&nbsp;· 11 months</span></li><li>Online Marketing Manager<br><span class="at">11/2018 – 09/2020&nbsp;· 1 year 11 months</span></li><li>SEO Manager Italy<br><span class="at">10/2017 – 10/2018&nbsp;· 1 year 1 month</span></li></ol>
<p class="note"><span>Started early: freelance SEO until the move to Germany&nbsp;· <span class="nw">07/2017 – 09/2017</span></span></p>
</details>
</div>
</li>
```

The heading of the role names the last title, Head of Marketing. The way there took four titles, and each is a real job title that people search for by name. The contract was signed first; three months of freelance SEO for the same company bridged the time until the move to Germany – a note under the list, not a row in it. In the HTML they are text that any search engine or parser finds; behind the disclosure they stay out of the way of a reader who skims the timeline.

- `<details class="more">` – the same disclosure as under 2010–2014 (next section), with the same kind of list inside: one item per step.
- `<summary>Three promotions</summary>` – four titles are three steps up, and that is the story the list tells. German: "Drei Beförderungen". From 18 to 25.11.2026 the label read "Five positions" ("Fünf Stationen"), counting the freelance work as a fifth row; but a freelance contract is no position at the company, and its dates lay outside the role's own.
- `<ol class="tree" reversed>` – ordered, because the steps are a sequence. It runs newest first, like the timeline around it: Head of Marketing on top, the title the role's heading names, SEO Manager Italy at the bottom. `reversed` counts it down, as on the timeline (see "Experience: a reversed timeline"): Head of Marketing is number 4, SEO Manager Italy number 1. The class gives it the branches of the Team/Scope/Result list; it has no keys, each item is one step. The CSS adds a little space under the summary (`.more .tree`).
- Each step: the title, a `<br>`, and in `<span class="at">` its dates and length – the same pattern as the role's own dates with their duration. The dates come from the contracts; the four steps add up to the role's 5 years 9 months. German: "SEO Manager Italien", "1 Jahr 1 Monat".
- `<p class="note">` – one line after the list, inside the disclosure: "Started early: freelance SEO until the move to Germany · 07/2017 – 09/2017". "Started early" carries the point – the job was already his, and he began before relocating. Its dates lie before the role's own, which count the employment, so the line gives them without a length. A paragraph, not a list item: it is no step and stays out of the count. Muted and in line with the step titles; the `<span>` makes the text as small as the dates above it (03-css). The inner `<span class="nw">` keeps the date range on one line (since 26.11.2026): without it, "07/2017 – 09/2017" broke after its dash – on the English page from 1024 px, the German one at 360 px. German: "Vorzeitig gestartet: SEO, freiberuflich bis zum Umzug nach Deutschland · 07/2017 – 09/2017".
- In `build.py` this is the role key `path`: a label and a list of (start, title) pairs, newest first. `role()` computes the ends: the newest step ends with the role, every earlier one the month before the step above it starts. An optional third item in the key holds the note. It then hands the rows to the function `steps()`, which writes the disclosure; the six positions in the next section go through the same function.
- `site.js` treats it like every `details.more`: it redraws the minimap when the disclosure opens, and printing shows it open.

### Experience: six positions behind a disclosure

```html
<li class="role" id="rome-2010-2014">
<p class="when">10/2010 – 09/2014<br><span class="dur">4 years</span></p>
<div>
<h3>Marketing, market research, export</h3>
<p class="org">Six companies&nbsp;<span class="place">· Rome</span></p>
<ul class="tree"><li><span class="k">Scope:</span> web design, online marketing, lead generation; export promotion for the German Federal Ministry for Economic Affairs, brand protection; competitive intelligence, OSINT, primary and secondary research</li></ul>
<details class="more">
<summary>Six positions</summary>
<ol class="tree" reversed><li>Business Development Specialist&nbsp;<span class="muted">· <a href="http://www.3d2b.com/" target="_blank" rel="noopener"><span class="nw">3D2B<span class="newtab">…</span></span></a></span><br><span class="at">09/2014&nbsp;· 1 month</span></li><li>Marketing Consultant&nbsp;<span class="muted">· <a href="https://it.sbsbusiness.eu/" target="_blank" rel="noopener">SBS systems for business <span class="nw">solutions<span class="newtab">…</span></span></a></span><br><span class="at">04/2014 – 08/2014&nbsp;· 5 months</span></li>…</ol>
</details>
</div>
</li>
```

The years 2010 to 2014 stay one entry in the timeline: six positions in and around Rome, summed up as "Six companies" with one Scope line. The single positions are there for anyone who wants them, without making the timeline longer for everyone else. The entry's period runs from the first month of the earliest position to the last month of the latest, 10/2010 – 09/2014, with months like every other employment.

- `<details class="more">` – HTML's built-in disclosure widget. Closed, it shows only its `<summary>`; a click, Enter or Space opens it, and the browser announces the summary as a control that is collapsed or expanded. No JavaScript, no ARIA. The content of a closed `<details>` is not rendered, so screen readers skip it too until it is opened.
- `<summary>Six positions</summary>` – the label of the toggle, as visible text: number and noun, like "Three promotions" under Posterlounge. Browsers draw a small triangle in front of it; the CSS replaces that with a chevron that turns down when the disclosure is open. German: "Sechs Stationen".
- `<ol class="tree" reversed>` – the same list as under Posterlounge, written by the same function, `steps()`: one item per position, newest first, counted down like the timeline. Each item is the title, the company, a `<br>`, and in `<span class="at">` the dates and length.
- The newest row, 3D2B, is one month in Rome, right after SBS: "09/2014 · 1 month", a single date. In the disclosure rather than as an entry of its own, which would weigh like a role of several years.
- `&nbsp;<span class="muted">· …</span>` – the company, in grey like the issuers under Education. Where its website could be verified, the name is a link like every company's in Experience, with its ↗: 3D2B, SBS (its Italian site), Inner Valor, Fontebona, Proactive Worldwide and PaesiOnLine. Proactive is named as the group people know, with a note for the contract: "Proactive Worldwide, European subsidiary" – the employer was Proactive Europe, which has no website of its own; until 22.11.2026 its name stood there as plain text. Posterlounge's rows have no such span: all four were at one company, named in the role's own line, and `steps()` writes the company only where a row has one. The `&nbsp;` before the span glues the dot to the title, as in the employer line, where a tag sits between space and dot too (see "Non-breaking spaces and middle dots").
- No place and no Scope per position: the entry's own lines sum them up, "Six companies · Rome" and the Scope above the disclosure.
- No heading per position: each title is a list item, not an `<h4>`. Under Experience the outline ends at the entries' `<h3>`.
- In `build.py` the entry's key `positions` holds the label and one (dates, title, company, url) row per position, newest first. Unlike Posterlounge's rows, each row carries its own dates – a range, or the single month of 3D2B: the positions overlap and leave gaps, so no end can be derived from the next start.
- Opening the disclosure makes the page taller, so `site.js` redraws the minimap on the `toggle` event. For printing, it opens the closed ones before and closes them again afterwards (`beforeprint`, `afterprint`), so paper shows all six; see 04-js.

### Education and footnote references

```html
<dl class="facts">
<div><dt>2025</dt><dd>Data Scientist<sup class="fnref"><a href="#fn-ds" id="ref-ds" aria-describedby="h-sources">3</a></sup>&nbsp;· MLOps Engineer<sup class="fnref"><a href="#fn-mlops" id="ref-mlops" aria-describedby="h-sources">4</a></sup><br><span class="muted">Liora (formerly DataScientest) in partnership with Université Paris 1 Panthéon-Sorbonne</span></dd></div>
<div><dt>2023</dt><dd>Agile project management specialist<sup class="fnref"><a href="#fn-ihk" id="ref-ihk" aria-describedby="h-sources">5</a></sup><br><span class="muted">IHK</span></dd></div>
<div><dt>2018</dt><dd>Introduction to Artificial Intelligence<sup class="fnref"><a href="#fn-edx" id="ref-edx" aria-describedby="h-sources">6</a></sup><br><span class="muted">Microsoft on edX</span></dd></div>
<div><dt>2010</dt><dd>Bachelor’s degree in economics<br><span class="muted">Università degli Studi di Trento</span></dd></div>
</dl>
```

- `<dl class="facts">` – the description-list pattern from the ledger: year → what.
- `<br>` – a line break that belongs to the content: the institution goes on its own line.
- `<span class="muted">` – grey text, no meaning. It holds the issuer under each title: Liora, IHK, Microsoft on edX, the university. "Liora (formerly DataScientest)" – the school's earlier name stands here, not in Experience: it also explains why the two verification links in Sources lead to datascientest.com. The 2023 certificate follows the same pattern, so "IHK" stands on the second line instead of in brackets after the title. The note under Sources and the JSON-LD keep the certificate's full name, "Agile project management specialist (IHK)".
- `’` in "Bachelor’s" – a typographic apostrophe, not the straight `'`.
- The languages, until 22.11.2026 the last row here, have a section of their own (see "Languages").

The footnote reference, piece by piece:

- `<sup class="fnref">` – superscript, the typographic convention for footnote marks.
- `<a href="#fn-ds">` – jumps to the note with `id="fn-ds"` in the Sources section.
- `id="ref-ds"` – the reference itself has an id, so the note can link back to exactly this spot.
- `aria-describedby="h-sources"` – adds a description to the link: the text of the element with that id, the heading "Sources". A screen reader reads "1, link" and then, typically on focus, "Sources". Without it, a lone "1" would mean nothing.
- `1`, `2` – `build.py` numbers the notes in order of first appearance (the inner function `fn()` collects the keys in a list). Reorder the text and the numbers and the list of notes follow.

### Projects

```html
<section class="sec" id="projects" aria-labelledby="h-projects">
<h2 id="h-projects"><span class="no" data-no="03" aria-hidden="true"></span> Projects</h2>
<div class="body">
<div class="group"><h3>At E+SERVICE+CHECK</h3>
<ul class="projects">
<li id="customer-portal"><h4>Customer portal</h4><p>Moved to a company-owned Azure tenant with separate production and staging. Running cloud costs: a fraction of before.</p><p class="stack">Azure</p></li>
…
</ul></div>
<div class="group"><h3>Certification capstones</h3>
<ul class="projects">
<li id="rakuten-product-classification"><h4>Rakuten product classification</h4><p>Around 85,000 <span class="nw">e-commerce</span> products classified from text and images.</p><p class="stack">Python&nbsp;· Keras&nbsp;· PyTorch&nbsp;· Google Cloud&nbsp;· <a href="https://github.com/PeterStieg/feb25_bds_classification-of-rakuten-e-commerce-products" target="_blank" rel="noopener"><span class="nw">GitHub<span class="newtab">…</span></span></a>&nbsp;· <a href="https://feb25-bds-rakuten.streamlit.app/" target="_blank" rel="noopener"><span class="nw">Demo<span class="newtab">…</span></span></a></p></li>
…
</ul></div>
</div>
</section>
```

- The section pattern without variation: `aria-labelledby="h-projects"` names the region after its heading, "Projects", and the body starts straight with its first group.
- `<div class="group">` – two groups, each with an `<h3>` and a list. The outline reads: Projects (h2) → At E+SERVICE+CHECK (h3) → Customer portal (h4).
- `<ul class="projects">` – unordered: the projects are not ranked.
- `<li id="customer-portal"><h4>…</h4><p>…</p><p class="stack">…</p></li>` – name, description, tech stack. A list item may hold headings and paragraphs; it does not have to be a single line. The `id` is the name in lower case with hyphens – German `#kundenportal` –, a target for the language switch and for a shared link.
- `<a href="https://github.com/…" target="_blank" rel="noopener">` and the same for "Demo" – only the capstones link out: to their code and to the running app on Streamlit, in a new tab like every link that leaves the site (see "Links that leave the site"). Each text is one word, so all of it goes into the `nw` span. The link text "GitHub" appears three times on the page with three different targets (two repositories, one profile), "Demo" twice. A screen-reader user who lists all links out of context finds identical names, "GitHub (opens in a new tab)"; the surrounding list item supplies the context, which WCAG accepts.

### Contact

```html
<p class="ask">Questions about performance, pipelines, pixels or people:</p>
<dl class="facts">
<div><dt>Email</dt><dd><a href="mailto:info@peterstieg.com"><span class="nw">info@peterstieg.com<span class="newtab sym"><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M1.8 3.6h12.4v8.8H1.8zM2.2 4 8 8.8 13.8 4"/></svg></span></span></a></dd></div>
<div><dt>LinkedIn</dt><dd><a href="https://www.linkedin.com/in/peterstieg/" target="_blank" rel="me noopener"><span class="nw">linkedin.com/in/peterstieg<span class="newtab"><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M4 12 12.5 3.5M6 3.5h6.5V10"/></svg><span class="sr-only"> (opens in a new tab)</span></span></span></a></dd></div>
<div><dt>GitHub</dt><dd><a href="https://github.com/PeterStieg" target="_blank" rel="me noopener"><span class="nw">github.com/PeterStieg<span class="newtab">…</span></span></a></dd></div>
<div><dt>Based in</dt><dd><a href="https://www.openstreetmap.org/?mlat=51.3673&mlon=12.3668#map=15/51.3673/12.3668" target="_blank" rel="noopener"><span class="nw">Leipzig<span class="newtab sym"><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M8 14.8C5.2 11.9 3.3 9.3 3.3 6.5a4.7 4.7 0 0 1 9.4 0c0 2.8-1.9 5.4-4.7 8.3z"/><circle cx="8" cy="6.5" r="1.6"/></svg><span class="sr-only"> (map, opens in a new tab)</span></span></span></a></dd></div>
</dl>
```

- `<p class="ask">` – one line before the rows: what to write about, in the four words of P⁴. German: "Fragen zu Performance, Pipelines, Pixels oder People:". A plain paragraph – the colon leads into the list, and in plain text the line stands before the addresses as it does on screen. The class has no style of its own; it gives the torch a rule for the line (01-build, section 28).
- `<dl class="facts">` – the same pattern as Education: a label in the `<dt>`, the value in the `<dd>`, each pair in a `<div>`. Four rows: Email, LinkedIn, GitHub, Based in. Like a table, but without `<table>`: there are no columns to compare, just labels and their values, which is what a description list is for. A screen reader announces the pairs as term and description.
- The link texts are the addresses themselves – `linkedin.com/in/peterstieg`, `github.com/PeterStieg` – without `https://`, `www.` and the closing slash. They can be read off a printout or a screenshot and typed, and a parser that reads only the text still finds the profiles.
- `href="mailto:…"` – opens the visitor's mail program with the address filled in. The address is in clear text here and in the JSON-LD: convenient for people, readable for address harvesters. The site accepts that trade-off. The link has no `target`: it opens no page, so there is no tab to keep.
- `rel="me noopener"` – `rel` holds a list of link types, separated by spaces, and each applies. `me` says "the linked page represents the same person as this one". Services that verify profile links – Mastodon is the best known – check for `rel="me"` in both directions. Together with `sameAs` in the JSON-LD, it ties the site to the LinkedIn and GitHub profiles. That is why the two links hand `offsite()` a `rel` of their own: `me`, plus the `noopener` that every link to another site carries. Given a `rel`, the function writes no default: two `rel` attributes on one element are an error, and the HTML parser keeps only the first.
- The address has no space, so the whole of it sits in the `<span class="nw">` with the ↗: if the line is too narrow, the address moves to the next line in one piece, arrow included.
- Every value carries a raised mark in the ↗'s place, so the four rows read alike, and each mark says what the click does: an envelope – the mail program; ↗ – another website; a pin – a map. Envelope and pin carry the extra class `sym`: drawn symbols have more detail than an arrow, so the CSS draws them larger and with a thinner line (03-css).
- The envelope needs no hidden words: the row is labelled "Email", and screen readers announce a link anyway. The pin does: `(map, opens in a new tab)` – the map opens in a new tab like every other page outside the site.
- `https://www.openstreetmap.org/?mlat=51.3673&mlon=12.3668#map=15/51.3673/12.3668` – `mlat` and `mlon` set a pin, on Coppiplatz in Gohlis; the part after `#` positions the map: zoom 15, latitude, longitude. The bare `&` between the two parameters is valid HTML: an ampersand only starts a character reference when a known name and a semicolon follow, and `&mlon=` is none. OpenStreetMap opens without the consent page that Google Maps shows visitors in the EU first.
- German page: "E-Mail" and "Wohnort" as labels, LinkedIn and GitHub as they are.

### Sources

```html
<section class="sec" id="sources" aria-labelledby="h-sources">
<h2 id="h-sources"><span class="no ghost" data-no="00" aria-hidden="true"></span> Sources</h2>
<div class="body">
<ol class="notes">
<li id="fn-h42"><a class="back" href="#ref-h42" aria-label="Back to text">^</a> <cite lang="de">Hellinger 42 + Brandible: erfolgreiches Merchandise-Konzept</cite>&nbsp;· Brandible&nbsp;· published 22 May 2024&nbsp;· <a href="https://www.youtube.com/watch?v=swBJnkVCTNM" target="_blank" rel="noopener" hreflang="de">Watch on <span class="nw">YouTube<span class="newtab">…</span></span></a></li>
<li id="fn-galileo">…</li>
<li id="fn-ds"><a class="back" href="#ref-ds" aria-label="Back to text">^</a> Data Scientist&nbsp;· issued 10 June 2025&nbsp;· <a href="https://document-factory.datascientest.com/verify/3225d69a-a3b6-4bd2-bafe-df9381eff729" target="_blank" rel="noopener">Verify <span class="nw">credential<span class="newtab">…</span></span></a>&nbsp;· <a href="https://liora.io/en/courses/data-ai/data-scientist" target="_blank" rel="noopener" hreflang="en">Course <span class="nw">page<span class="newtab">…</span></span></a></li>
<li id="fn-mlops">…</li>
<li id="fn-ihk"><a class="back" href="#ref-ihk" aria-label="Back to text">^</a> Agile project management specialist (IHK)&nbsp;· completed 16 February 2023&nbsp;· <a href="https://www.thekey.career/zertifikat/ac-2023-bfbe9c/" target="_blank" rel="noopener">Verify <span class="nw">credential<span class="newtab">…</span></span></a></li>
<li id="fn-edx">…</li>
</ol>
</div>
</section>
```

- `<h2 id="h-sources">` – the heading that the footnote references use as their description. German: `h-quellen`.
- `<span class="no ghost" data-no="00" aria-hidden="true"></span>` – Sources belong to no chapter (since 22.11.2026; before, they were the second section of 04 Contact). Contact carries the same invisible `00` since 01.12.2026. The invisible `00` keeps the title in line with the others; `site.js` reads the attribute as "no chapter" and marks none in the menu while the notes are read. The numbered references stay: each tells the reader which source backs which line, and `^` leads back to it.
- `<ol class="notes">` – ordered: note 1, note 2. Here the numbers are visible (CSS colors the `::marker`), and they match the superscripts because both come from the same list in `build.py`. The two videos cited in Brandible's Scope come first, because Experience comes before Education; the certificates follow as 3 to 6.
- `<cite lang="de">` – a video note starts with the video's title: `<cite>` is the element for the title of a work, and browsers set it in italics. Both titles are German, so on the English page `lang="de"` tells a screen reader to switch voice. Then who published or aired it and when – "published 22 May 2024" on Brandible's YouTube channel, "aired 9 June 2024" on ProSieben – and the link, "Watch on YouTube", "Watch on Joyn", Joyn being ProSieben's streaming service. `hreflang="de"`, the videos being German.
- `<li id="fn-ds">` – the jump target. CSS highlights the targeted note with the `:target` selector, so after the jump you see where you landed.
- `<a class="back" href="#ref-ds" aria-label="Back to text">^</a>` – jumps back to the reference. The visible `^` says nothing when spoken, so `aria-label` replaces it: "Back to text, link".
- `Verify credential` – the issuer's verification page, in a new tab; the same URL as in the JSON-LD `hasCredential`. Only "credential" shares the `nw` span with the ↗, so the line may still break after "Verify".
- `completed 16 February 2023` – the IHK certificate page states when the course was completed, not when a certificate was issued, so this note uses that word. It has no course page, and neither has the edX course; their lines end after "Verify credential".
- `hreflang="en"` on "Course page" – a hint that the target is in English, which matters on the German page. It reaches `offsite()` through `attrs` and stands after `target` and `rel`.

### Footer

```html
</div>
</main>
<footer class="foot">
<div class="wrap">
<nav aria-label="Legal">
<a href="legal-notice.html">Legal notice</a>
<a href="privacy.html">Privacy</a>
<span>© 2026 Peter Stieg</span>
</nav>
</div>
</footer>
```

- `</div></main>` – end of the content.
- `<footer>` – directly inside `<body>`, it becomes the contentinfo landmark: copyright and legal links.
- `<nav aria-label="Legal">` – a second navigation landmark, named so screen readers can tell "Main" from "Legal". German: "Rechtliches".
- The legal pages in the page's language: `legal-notice.html` and `privacy.html` from the English pages, `impressum.html` and `datenschutz.html` from the German ones – all four German pages share the folder `de/`. No `hreflang`: link and target share the page's language.
- Here the tags sit on separate lines. The nav is a flex container (CSS), so the line breaks do not create extra spaces.
- `© 2026` – `build.py` inserts the current year at build time (`date.today().year`). The year changes with the next build, not on its own.

### Jump control

```html
<nav class="jump" aria-label="Sections" data-up="Up: %s" data-down="Down: %s" data-top="Back to top">
<a class="up" href="#top" aria-label="Back to top" title="Back to top"><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M8 13.5V2.8M3.4 7.2 8 2.6l4.6 4.6"/></svg></a>
<details class="menu">
<summary aria-label="All sections" title="All sections"><span class="cur" aria-hidden="true"></span><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M2.5 4.5h11M4.5 8h9M2.5 11.5h7"/></svg></summary>
<ol>
<li><a href="#profile" data-t="Profile"><span class="no" data-no="01" aria-hidden="true"></span> Profile</a></li>
<li><a href="#skills" data-t="P⁴"><span class="no ghost" data-no="01" aria-hidden="true"></span> P<sup>4</sup></a></li>
<li><a href="#languages" data-t="Languages"><span class="no ghost" data-no="01" aria-hidden="true"></span> Languages</a></li>
<li><a href="#experience" data-t="Experience"><span class="no" data-no="02" aria-hidden="true"></span> Experience</a></li>
…
<li><a href="#sources" data-t="Sources"><span class="no ghost" data-no="00" aria-hidden="true"></span> Sources</a></li>
<li class="contact"><a href="#contact" data-t="Contact"><span class="no ghost" data-no="00" aria-hidden="true"></span> Contact</a></li>
</ol>
</details>
<a class="down" href="#profile" aria-label="Down: Profile" title="Down: Profile"><svg viewBox="0 0 16 16" aria-hidden="true" focusable="false"><path d="M8 2.5v10.7M3.4 8.8 8 13.4l4.6-4.6"/></svg></a>
</nav>
```

A vertical pill in the bottom-right corner with three parts: up, the number of the chapter being read, down. Up and down lead to the start of the section above and below; a section counts as above once its start has passed under the header, so the first click on up returns to the start of the section being read (the details are in 04-js). The number opens a list of all eight sections. The CSS fixes it in place and fades it in once the name has docked into the header; on wide screens it sits under the minimap.

- `<nav>` – everything in it leads to a place on the page, so it is navigation: a third navigation landmark next to "Main" and "Legal".
- `aria-label="Sections"` – its name in the landmark list. German: "Abschnitte".
- Position in the source: after `</footer>`, directly inside `<body>`. Since the CSS fixes it to the corner, its place in the source decides only two things: the order in which keyboard and screen-reader users meet it, and the landmark it belongs to. After the footer, the Tab key reaches it last – after the content and the legal links – instead of putting a stop between the header and the content. Outside `<main>` and `<footer>`, it is part of neither the content nor the contentinfo landmark. One more condition comes from the CSS: it shows the control with `.top.docked ~ .jump`, and the `~` combinator only finds elements that follow the header among its siblings.
- `data-up="Up: %s"`, `data-down="Down: %s"`, `data-top="Back to top"` – label templates for `site.js`. The script builds the labels from them, with the section name in place of `%s` ("Up: Experience"), and uses `data-top` when up leads to the top of the page. `build.py` writes the strings per language (German: "Nach oben: %s", "Nach unten: %s", "Nach oben"), so `site.js` itself contains no language.
- `<a class="up">` and `<a class="down">` – links, not buttons, because they go somewhere: to a place on the page with an address. A link works without JavaScript, shows its target in the status bar and can be opened in a new tab; `site.js` leaves clicks with a modifier key or the middle mouse button to the browser. While the page scrolls, the script points `href` at the start of the section above or below (`#experience`) and updates the labels to match.
- `aria-label` and `title` – the links contain only an arrow, so they need a name, the same reasoning as with the theme buttons. The name says where the link leads ("Down: Education"); `title` shows the same text as a tooltip. When there is nothing left above or below, `site.js` sets `aria-disabled="true"`: the link stays focusable but is announced as unavailable, and the CSS dims it.
- The arrows: `M8 13.5V2.8` draws the shaft from bottom to top, `M3.4 7.2 8 2.6l4.6 4.6` the head; the down arrow is the mirror image. How the coordinates after `M` work is explained with the arrow in the Profile section.
- `href="#top"` and `href="#profile"` – the starting values from the build: at the top of the page, up leads to the top and down to the first section. Without JavaScript, up keeps leading to the top, which is always correct. Down would always lead to Profile, whatever the visitor is reading, so the CSS hides it.
- `<details class="menu">` – the middle part does not go anywhere; it shows something. Showing and hiding a list under a visible control is what `<details>` and `<summary>` do on their own: open on a click, Enter or Space, announced as expanded or collapsed, no script needed. `site.js` adds three ways to close it: choosing a section, clicking elsewhere, and Esc, which also puts the focus back on the summary.
- `<summary aria-label="All sections" title="All sections">` – its visible content is a number or an icon, so the label names it.
- `<span class="cur" aria-hidden="true"></span>` – empty in the HTML. `site.js` writes the number of the chapter being read ("02"), taken from the heading of the section at the reading line. Until the first section is reached, in Contact and Sources (no chapter, `00`), and without JavaScript, the CSS shows the icon instead: three lines of different length and indent (`M2.5 4.5h11M4.5 8h9M2.5 11.5h7`), like lines of code in the minimap.
- `<ol>` – the eight sections; ordered, because the order is the page's. `build.py` builds the list from `SECTIONS`, the page order derived from `CHAPTERS` plus Contact and Sources at the end – in the list, Contact moves to the very end (since 01.12.2026). Each entry repeats the heading pattern: the number drawn from `data-no`, visible for the three sections that open a chapter, `no ghost` for the others – invisible, but it keeps the titles aligned; Contact and Sources hold the place with `00`.
- `<li class="contact">` – the last entry, under a hairline (CSS): outside the numbering, like the button in the desktop header, which the phone layout hides – there this entry is the way to Contact, two taps.
- `data-t="Profile"` – the section's name as plain text, for the up and down labels. For P⁴ it is `P⁴` with the Unicode superscript four: an attribute holds text, not markup, so the `<sup>` of the heading cannot go there.
- While scrolling, `site.js` marks the entry of the section being read with `aria-current="location"`, as it does for the chapter in the header menu.
- Without JavaScript the control is visible from the start: up leads to the top, the list opens and every entry works, down is hidden.

### The script

```html
<script src="assets/site.js?v=…" defer></script>
</body>
</html>
```

- `src` – an external file, so the browser can cache it between visits. `?v=…` – its fingerprint, as with the stylesheet: browsers keep it for a year and fetch a new address when it changes.
- `defer` – download without stopping the parser, run after the whole document has been parsed, just before the `DOMContentLoaded` event; several deferred scripts run in source order. `site.js` can therefore rely on every element being present. `defer` only works on external scripts.
- Position: a deferred script could also sit in the head, where its download would start earlier. At the end of the body, the download starts only when the parser gets there. For a 35 KB page the difference is milliseconds, and the time-critical part – the theme – already ran in the head.
- Everything `site.js` adds is an enhancement. Without it the page is complete: the motto stands untyped, the theme follows the system, the jump control leads to the top and to every section, the two disclosures work, and the running role shows the duration counted at the build.

---

## Non-breaking spaces and middle dots

`&nbsp;` is the entity for U+00A0, the no-break space. It looks like a space but forbids a line break at that point. The site uses it for two typographic rules.

**Middle dots never start a line.** The copy in `build.py` uses " · " as a separator. Before writing any page – the two start pages, the four legal pages and the two 404s – the function `dots()` replaces every " · " after `<body>` with `&nbsp;· `. The dot is now glued to the word before it, and the only break opportunity is after it:

```html
<p class="stack">Python&nbsp;· BigQuery&nbsp;· Data Studio</p>
```

On a narrow screen a list like this breaks as "Python · BigQuery ·" / "Data Studio" – never with a dot at the start of a line, where it would look like a bullet point. The tagline adds two more `&nbsp;` so that "Performance Marketing" and "Data Science" stay in one piece each.

`dots()` is a plain text replacement, so it only finds the pattern space – dot – space. In the employer line, a tag sits between the space and the dot. There the role template in `build.py` writes the `&nbsp;` itself, in front of the tag – and `steps()` does the same before the company of each position behind "Six positions":

```html
<p class="org"><a href="https://posterlounge.com/shop" target="_blank" rel="noopener"><span class="nw">Posterlounge<span class="newtab">…</span></span></a>&nbsp;<span class="place">· Leipzig</span></p>
```

The no-break space works across the tag boundaries: "Posterlounge", its ↗ (held to the word by the `nw` span, see "Links that leave the site") and "·" stay on one line, and the break opportunity is the space after the dot, inside the span. The Sorbonne after the Liora link needs no such help: `role()` writes it as plain " · " after the `</a>`, and `dots()` turns it into `</a>&nbsp;· Université…`.

**German numbers stay with their units.** On the German page only, the function `nbsp()` glues "25 %", "240.000 €" and "1,7 Mio. €" together, as German typography (DIN 5008) asks. It inserts the character U+00A0 itself, not the entity `&nbsp;` – the same character for the browser, but invisible in view-source and in an editor. The German copy contains twelve of them; a search for ` ` finds them. The search also turns up two more, in the label templates of the jump control (`data-up` and `data-down`): `nbsp()` is a plain text replacement too, and in `Nach oben: %s` the space before `%s` looks to it like the space before a percent sign. Harmless for the labels; `site.js` allows for it where it removes the placeholder ([chapter 4](04-js.md)).

```html
<dd>im Monat, bei einer KUR von 25 %<br><a href="#posterlounge">Posterlounge<span class="jmp">…</span></a></dd>
```

(The space between "25" and "%" in this line is a U+00A0.)

## English inside the German page

`build.py` follows an editorial rule: brand elements stay English in every language – claim, tagline, motto, the four Ps and the tree labels. On the German page, these elements carry `lang="en"`:

```html
<p class="tagline" lang="en">Performance&nbsp;Marketing&nbsp;· Data&nbsp;Science</p>
<p class="claim" lang="en">Marketing leadership with root access</p>
<div><h3 lang="en">Performance</h3>…
<li><span class="k" lang="en">Scope:</span> Marketing, Leadgenerierung, Design und Automatisierung von Grund auf aufgebaut – …</li>
<span class="ety">[engl. <i lang="en">marketer</i> × <i lang="en">tinkerer</i> ‚Tüftler‘]</span>
```

- The mechanism: a screen reader switches voice at every `lang` change. Without the attribute, a German voice would read "Marketing leadership with root access" with German pronunciation rules – recognizable at best. Spell-checkers and hyphenation use the same attribute.
- On the English page some of these attributes are left out: `build.py` adds them to the P⁴ headings, the tree keys and the italic words only when the page language is not English (variables `en_attr` and `lang`). Others are written into the shared template and therefore appear on both pages – tagline, claim and prompt. On the English page they are redundant and harmless.
- The mirror cases: the two 404 pages – each has one line in the other language, marked with its `lang` – and the English legal pages, whose link to the German original carries `lang="de"`.

## The page as plain text

Not every reader renders the page. A search engine indexes its text, a parser pulls names, titles and dates out of it, a visitor copies a passage into an email. All of them work with the text of the HTML, not with the screen: what the CSS generates (`::before`, `::after`) is missing, an `aria-label` is missing, and a tag separates nothing – two elements without whitespace between them run together. A plain-text extraction of the page showed four such glitches. All four are fixed in the HTML, without a visible change:

- The arrows read "€6k €240k", now "€6k to €240k": the word sits in an `.sr-only` span inside the drawn arrow (see "Profile: text and results ledger").
- The tree keys read "Scope marketing …", now "Scope: marketing …": the colon is text in the HTML (see "Experience: a reversed timeline").
- The header read "01 Profile02 Experience03 Projects04 ContactENDE", now "01 Profile 02 Experience 03 Projects Contact EN DE": whitespace between the items, which the flex containers ignore on screen (see "Navigation").

The durations under the dates follow the same rule: the `<br>` keeps "10/2017 – 06/2023" and "5 years 9 months" apart. To see the result, select the ledger, copy it and paste it into a plain text editor.

One addition goes the other way. The notice behind each ↗ is real text, like the "to" in the arrows, so the extraction now reads "LinkedIn (opens in a new tab)" and "Verify credential (opens in a new tab)" – 26 times per page, plus "Leipzig (map, opens in a new tab)" once, on the German page "(öffnet in neuem Tab)". Screen readers need the notice as text inside the link (see "Links that leave the site"), and an extraction takes it along with the link text.

---

## The other files

### `404.html` and `de/404.html`

```html
<meta name="color-scheme" content="light dark">
<script>…</script>
<script type="speculationrules">…</script>
<title>Peter Stieg › 404</title>
<meta name="description" content="Page not found.">
<meta name="author" content="Peter Stieg">
<link rel="canonical" href="https://peterstieg.com/404.html">
…
<link rel="icon" href="/favicon.ico" sizes="16x16 32x32 48x48">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
<link rel="manifest" href="/site.webmanifest">
<link rel="preload" href="/assets/fonts/atkinson-hyperlegible-latin-700-normal.woff2" as="font" type="font/woff2" crossorigin>
…
<link rel="stylesheet" href="/assets/site.css?v=…">
<meta name="robots" content="noindex">
</head>
```

```html
<a class="home" href="/"><svg class="lockup" xmlns="http://www.w3.org/2000/svg" viewBox="40 -668 1971.03 813" role="img" aria-label="Peter Stieg"><g class="still">…</g></svg></a>
<nav class="nav" aria-label="Main"><a class="sect" href="/#profile"><span class="no" aria-hidden="true">01</span> <span class="label" data-label="Profile">Profile</span></a>
…
<span class="langs" role="group" aria-label="Language"><span aria-current="page" title="English">EN</span> <a href="/de/" hreflang="de" lang="de" title="Deutsch">DE</a></span>
<span class="themes" role="group" aria-label="Theme">…</span></nav>
…
<main id="main" data-torch="…">
<div class="wrap">
<section class="lost">
<p class="code">404</p>
<h1><code class="dki">{KeyWord:Page}</code> not found.</h1>
<p class="claim" lang="de">Diese Seite gibt es nicht.</p>
<p class="prompt"><span class="caret" aria-hidden="true">&gt;_</span><a href="/">cd ~<span class="sr-only"> – start page</span></a></p>
</section>
</div>
</main>
…
<script src="/assets/site.js?v=…" defer></script>
```

The German one, `de/404.html`, mirrors it:

```html
<h1><code class="dki">{KeyWord:Seite}</code> nicht gefunden.</h1>
<p class="claim" lang="en">This page does not exist.</p>
<p class="prompt"><span class="caret" aria-hidden="true">&gt;_</span><a href="/de/">cd ~<span class="sr-only"> – Startseite</span></a></p>
```

- One error page per language. The server picks: `.htaccess` sends every missing address to `/404.html`, `de/.htaccess` every missing address under `/de/` to `/de/404.html` (next section). Each page has one line in the other language and, in the header's language switch, a link to the other start page, for a visitor who landed in the wrong one.
- Absolute paths (`/…`) – the server answers a missing URL such as `https://peterstieg.com/de/old/page` with the content of the 404 page, but the browser still believes it is at `/de/old/page`. Relative paths resolve against that address: `assets/site.css` would become `/de/old/assets/site.css`, which does not exist, and the error page would appear unstyled. A path starting with `/` always begins at the domain root. The trade-off: opened from disk, `/assets/…` points to the root of your file system, so the 404 pages only look right on a server. `build.py` passes `root="/"` for these pages alone.
- The head opens like every page's: the colour-scheme tag, the boot script, the speculation rules. `"/*"` in the rules is an absolute path pattern, so it matches the site's pages from any address the 404 is served under.
- `canonical` – the page's own address, `https://peterstieg.com/404.html` or `…/de/404.html`.
- `<meta name="robots" content="noindex">` – error pages do not belong in search results.
- No `hreflang` alternates (`alternates=False` in `build.py`): a missing page has no counterpart.
- The header is the one of every page (`topbar(c, start=False)`): the menu leads to the start page's sections, `/#profile` – absolute, like every path here –, and the language switch to the other start page, `/de/`; on the German 404, `/de/#profil` and `/`. Until 13.11.2026 the 404s had neither, and the prompt line carried the link to the other start page.
- The logo links to `/` (German: `/de/`), because there is no `#top` on this page.
- `{KeyWord:Page}` – Google Ads syntax for Dynamic Keyword Insertion: `{KeyWord:Default}` puts the searched keyword into an ad, or the default text when the keyword does not fit. The capitalization of `KeyWord` even controls the case of the inserted words. Here the "default" won – a joke for anyone who has run search campaigns; German: `{KeyWord:Seite}`. `<code>` marks it as code; the CSS keeps the regular font and sets it in the accent color.
- `lang="de"` – the German line inside the English page; on the German page, `lang="en"` on the English one.
- `cd ~` – the shell command "change to the home directory", linked to the start page of the page's language: `/` or `/de/`. `<span class="sr-only"> – start page</span>` inside the link – hidden on screen, read by screen readers: "cd ~ – start page" (German "Startseite") names where the link goes, which the command alone does not.
- `data-torch` – the torch works here too; its second level shows the four lines of `not_found()` that write the section.
- The page has no minimap and no jump control. `site.js` checks whether elements exist before using them, so it runs here without errors.
- Like every page, this one passes through `dots()`. The prompt line has no dot left; the strings in `data-torch` still get their `&nbsp;`.

### `.htaccess` and `de/.htaccess`

```apache
ErrorDocument 404 /404.html
ErrorDocument 403 /404.html
AddType application/manifest+json .webmanifest

# one address: https://peterstieg.com/ – www. and http:// forward there (the port check IONOS recommends)
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteCond %{HTTP_HOST} ^www\. [NC,OR]
RewriteCond %{SERVER_PORT} !=443
RewriteRule ^ https://peterstieg.com%{REQUEST_URI} [R=301,L]
# a start page has one address, its folder: /index.html → /, /de/index.html → /de/. THE_REQUEST is the line the
# browser sent – the server's own step from / to index.html does not match it, so nothing loops.
RewriteCond %{THE_REQUEST} \s/((de/)?)index\.html[?\s]
RewriteRule ^ https://peterstieg.com/%1 [R=301,L]
# the German legal pages moved to de/ (November 2026): old links and bookmarks follow
RewriteRule ^(impressum|datenschutz)\.html$ https://peterstieg.com/de/$1.html [R=301,L]
</IfModule>

# security: HTTPS only for a year, no content sniffing, no framing, no camera, microphone or location; the referrer
# leaves the site as the origin only. The content security policy allows this server and the two inline scripts
# (by hash) – report-only for now: violations show in the browser console, nothing is blocked.
<IfModule mod_headers.c>
Header always set Strict-Transport-Security "max-age=31536000"
Header always set X-Content-Type-Options "nosniff"
Header always set X-Frame-Options "DENY"
Header always set Referrer-Policy "strict-origin-when-cross-origin"
Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"
Header always set Content-Security-Policy-Report-Only "default-src 'self'; script-src 'self' 'sha256-…' 'sha256-…'; style-src 'self'; img-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'; frame-ancestors 'none'"
</IfModule>

# stylesheet and script change their address with their content (?v=), fonts never change: kept for a year.
# Pages and torch.json are asked for on every visit – unchanged, the answer is a short 304.
<IfModule mod_headers.c>
<FilesMatch "\.(css|js|woff2)$">
Header set Cache-Control "public, max-age=31536000, immutable"
</FilesMatch>
<FilesMatch "\.(html|json)$">
Header set Cache-Control "no-cache"
</FilesMatch>
</IfModule>

# text goes out compressed – pages, stylesheet and script shrink to a quarter to a third
<IfModule mod_deflate.c>
AddOutputFilterByType DEFLATE text/html text/css text/javascript application/javascript application/json image/svg+xml application/manifest+json
</IfModule>
```

A configuration file for the Apache web server, read per directory on every request. The site runs on shared hosting at IONOS, where Apache's own configuration is out of reach; `.htaccess` is the one place where a site can add to it. `build.py` writes it from the constant `HTACCESS`, with the hashes of the two inline scripts filled into the policy.

**Error pages.**

- `ErrorDocument 404 /404.html` – for every "not found" error, deliver `/404.html`. With a local path, Apache keeps the status code 404, so browsers and crawlers learn that the page does not exist. With a full `https://` URL, Apache would send a redirect instead, and the error status would be lost.
- `ErrorDocument 403 /404.html` – "forbidden" gets the same page, for example a folder without an `index.html` when the server does not list folders. The visitor sees the site's own page instead of Apache's; the status stays 403.

**The manifest's type.**

- `AddType application/manifest+json .webmanifest` – about the `Content-Type` header. A web server sends every file with a media type that tells the browser what it is receiving, and Apache picks that type from a table of file extensions. `.webmanifest` is a young extension; a server whose table lacks it sends the manifest with a generic type, or with none. `application/manifest+json` is the type the Web App Manifest specification registers for these files. Browsers are forgiving and read a manifest under a generic type as well; the line makes the server state correctly what the file is.

**One address.** The site answers under one address only: `https://peterstieg.com/`, the one every canonical tag names – and each page under one path.

- `<IfModule mod_rewrite.c>` – the lines inside apply only if Apache has loaded the module. Without the wrapper, a missing module would turn every request into a 500 error; with it, the block is skipped.
- `RewriteEngine On` – switches rewriting on for this directory and below.
- `RewriteCond %{HTTP_HOST} ^www\. [NC,OR]` – the host the browser asked for starts with `www.`. `NC` – no case: `WWW.` counts too. `OR` – this condition or the next one; conditions are joined by AND otherwise.
- `RewriteCond %{SERVER_PORT} !=443` – the request did not arrive on port 443, the HTTPS port: it came over plain `http://`. The port is the check IONOS recommends for its hosting.
- `RewriteRule ^ https://peterstieg.com%{REQUEST_URI} [R=301,L]` – `^` matches every path; the target is the one address with the requested path appended, and Apache carries the query string over. `R=301` – a permanent redirect: browsers and search engines may remember it and move links to the new address. `L` – last rule, stop here.
- Result: `http://www.peterstieg.com/de/` reaches `https://peterstieg.com/de/` in one step, not via `https://www.…` first. Search engines see one host, and nothing is served over plain HTTP.
- `RewriteCond %{THE_REQUEST} \s/((de/)?)index\.html[?\s]` – the start pages answer under their folder only. `THE_REQUEST` is the request line exactly as the browser sent it, `GET /de/index.html HTTP/2.0`; `\s/` the space and slash before the path, `((de/)?)` an optional `de/`, captured, `[?\s]` a query string or the space before the protocol right after `.html`. Why not test the path itself: when a visitor asks for `/`, Apache looks up `index.html` on its own (`DirectoryIndex`) and runs the rules again for that internal step – a rule on the path would send `/` to `/`, forever. The request line still says `/`, so it doesn't match.
- `RewriteRule ^ https://peterstieg.com/%1 [R=301,L]` – `%1` is the first group of the last matching condition: `de/` or nothing. `/index.html` → `/`, `/de/index.html?utm_source=x` → `/de/?utm_source=x` – the query string comes along. One address per page means one line per page in the statistics and in search, and the links on the site name the folders anyway.
- `RewriteRule ^(impressum|datenschutz)\.html$ https://peterstieg.com/de/$1.html [R=301,L]` – the German legal pages moved to `de/` on 22.11.2026, next to the German start page. In `.htaccess` the path is matched without its leading slash, so `^impressum\.html$` means `/impressum.html` exactly; `$1` is what the group caught. Every link, bookmark and search result to the old addresses lands on the new ones – the Haushaltsbuch, which links `../impressum.html` and `../datenschutz.html`, included. The old files may still lie on the server: the rule runs first, so they are never served.
- Tested on a local Apache: `/index.html` and `/de/index.html` answer 301 to their folders, the old legal addresses 301 to `de/`, `/` and `/de/` 200 without a loop.

**Security headers.** Rules for the browser, sent with every response. A static site has no login and no form, so the risks are small; the headers close what is left and cost nothing.

- `Header always set` – `set` replaces a header of the same name; `always` sends it with error and redirect responses too (the 404 page, the 301), not only with successful ones.
- `Strict-Transport-Security "max-age=31536000"` – HSTS: for a year after a visit, the browser goes to `https://peterstieg.com` directly, even when someone types `http://`. The redirect above then never sees that request, and nobody on the network can intercept it before the switch to HTTPS. Browsers take the header only over HTTPS. Without `includeSubDomains` it covers peterstieg.com alone, not its subdomains.
- `X-Content-Type-Options "nosniff"` – the browser takes a file for what its `Content-Type` says and does not guess from the content. A file that claims to be text is never run as a script.
- `X-Frame-Options "DENY"` – no other site may show these pages in a frame, so nobody can lay an invisible copy over a page of their own to catch clicks (clickjacking).
- `Referrer-Policy "strict-origin-when-cross-origin"` – another site learns only `https://peterstieg.com/` as the origin of a visit, not the page; pages of this site get the full address, and nothing goes from HTTPS to HTTP. Current browsers use this as their default; the header makes it the rule for all.
- `Permissions-Policy "camera=(), microphone=(), geolocation=()"` – the empty list `()` allows these features to no one: neither the page nor anything embedded in it can ask for camera, microphone or location.
- `Content-Security-Policy-Report-Only` – the content security policy: where the page may load what from.
  - `default-src 'self'` – everything from this server and nowhere else: fonts, `torch.json`, the manifest, the prefetched pages. The directives after it narrow it further.
  - `script-src 'self' 'sha256-…' 'sha256-…'` – `site.js`, and two inline scripts, each named by the SHA-256 of its content: the boot script and the speculation rules. Any other inline script, an injected one included, does not match. The JSON-LD block is data and never runs, so the policy does not cover it. `build.py` writes the two hashes at build time (`csp_hash()`, 01-build).
  - `style-src 'self'` – `site.css` and no inline style. The pages carry no `style` attribute since the logo's inline fills became classes. What `site.js` sets through `element.style` – the docking transforms, the minimap's bars – is not covered: the policy governs styles in the markup, not those set by script.
  - `img-src 'self'` – images from this server: the icons. The inline SVGs are part of the HTML, not images loaded.
  - `object-src 'none'` – no plugins. `base-uri 'none'` – no `<base>` that could redirect the relative links. `form-action 'none'` – no form may send anywhere. `frame-ancestors 'none'` – the policy's version of `X-Frame-Options`.
  - **Report-only:** the browser checks the policy and reports each violation in the console, but blocks nothing. A mistake in the policy cannot break the live site while it is being tested. Tested on a local Apache: no violation on all eight pages, with torch, keys card, theme switch and minimap used. Once the live site shows none either, the header's name becomes `Content-Security-Policy`, and the policy blocks.

**How long browsers keep what.**

- `<IfModule mod_headers.c>` – the same safeguard for the module that sets response headers; the security block above has its own.
- `<FilesMatch "\.(css|js|woff2)$">` – a regular expression on the file name: names that end in `.css`, `.js` or `.woff2`.
- `Cache-Control "public, max-age=31536000, immutable"` – `public`: any cache may store the file. `max-age=31536000`: fresh for 31,536,000 seconds – 365 × 24 × 60 × 60, one year. `immutable`: no check with the server even when the visitor reloads. Safe for exactly these files: the stylesheet and the script change their address when they change (`?v=`, see "Font preload and stylesheet"), and the font files never change.
- `<FilesMatch "\.(html|json)$">` with `no-cache` – despite its name, not "do not store" but "store, and ask before every use". The browser sends what it knows about its copy (`If-Modified-Since`, `If-None-Match`); if nothing changed, the server answers `304 Not Modified` without the file. Pages and `torch.json` – which has no fingerprint – are therefore always current, and an unchanged one costs a short answer.
- Files neither block names – icons, `og-image.png`, `sitemap.xml`, `robots.txt`, the manifest – get no header from here; browsers then estimate a lifetime themselves from the file's age.

**Compression.**

- `<IfModule mod_deflate.c>` – the module that compresses responses on the fly.
- `AddOutputFilterByType DEFLATE …` – compress responses of these media types: HTML, CSS, JavaScript (under both names in use), JSON, SVG and the manifest. Only when the browser announces that it can unpack (`Accept-Encoding: gzip` – every current browser does); the answer then carries `Content-Encoding: gzip`.
- Text compresses well. Measured on a local Apache: the start page 32 → 8 KB, `site.js` 34 → 12 KB, `site.css` 26 → 7 KB. PNG, ICO and WOFF2 are compressed formats already, so they are not on the list; SVG is text, so it is.

```apache
# a missing address under /de/: the German 404
ErrorDocument 404 /de/404.html
```

- `site/de/.htaccess` – Apache reads the `.htaccess` files from the root down to the folder of the requested file, and a later one overrides an earlier one directive by directive. For every address under `/de/`, this line replaces the root's `ErrorDocument 404`; everything else comes from the root's file – the rewrite rules too, as long as this file starts no `RewriteEngine` of its own. A 403 under `/de/` still shows the English `/404.html`.
- Only Apache and compatible servers read `.htaccess`, and only if the host allows overrides. GitHub Pages ignores it; it serves only the forward page from the repository root ([chapter 5](05-forward.md)).
- The leading dot makes it a hidden file on Unix systems; some FTP clients and file managers do not show it. Since `site/` is uploaded by hand (see `decisions.md`), check that both arrived.

### `robots.txt`

```text
User-agent: *
Allow: /

Sitemap: https://peterstieg.com/sitemap.xml
```

- Well-behaved crawlers fetch `/robots.txt` before anything else.
- `User-agent: *` – the rules below apply to every crawler.
- `Allow: /` – everything may be crawled. An empty file would mean the same; the explicit line documents the intent.
- `Sitemap:` – the absolute URL of the sitemap. This line stands outside the user-agent rules and applies to all crawlers.
- `robots.txt` controls crawling, not indexing. To keep a page out of search results, a crawler must be allowed to fetch it and read its `noindex` – that is why the legal pages are not blocked here. A page blocked in `robots.txt` can still appear in results as a bare URL if other sites link to it.

### `sitemap.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">
<url><loc>https://peterstieg.com/</loc><lastmod>…</lastmod>
<xhtml:link rel="alternate" hreflang="en" href="https://peterstieg.com/"/><xhtml:link rel="alternate" hreflang="de" href="https://peterstieg.com/de/"/></url>
<url><loc>https://peterstieg.com/de/</loc><lastmod>…</lastmod>
<xhtml:link rel="alternate" hreflang="en" href="https://peterstieg.com/"/><xhtml:link rel="alternate" hreflang="de" href="https://peterstieg.com/de/"/></url>
</urlset>
```

- `<?xml …?>` – XML declaration: version and encoding.
- `<urlset xmlns="…sitemap/0.9">` – the root element of the sitemap protocol. `xmlns:xhtml="…"` declares the prefix `xhtml:`, so the file may borrow the `<link>` element from XHTML.
- `<url><loc>` – one entry per page that should be found: only the two start pages. The legal pages and the 404 pages carry `noindex`, so they are left out.
- `<lastmod>` – the build date (`date.today()` in `build.py`), as `YYYY-MM-DD`. It changes with every build, even when no text changed. Google uses `lastmod` only from sites where it proves consistently accurate.
- `<xhtml:link rel="alternate" hreflang="…">` – the same language pairing as the `<link>` tags in the head, delivered a second way. Each entry lists every version including itself, as the head does. The `x-default` from the head is not repeated here; the head already declares it.

### The legal pages

```html
<html lang="en">
…
<meta name="color-scheme" content="light dark">
<script>…</script>
<script type="speculationrules">…</script>
<title>Peter Stieg › Legal notice</title>
<meta name="description" content="Legal notice for peterstieg.com">
…
<link rel="canonical" href="https://peterstieg.com/legal-notice.html">
<link rel="alternate" hreflang="en" href="https://peterstieg.com/legal-notice.html">
<link rel="alternate" hreflang="de" href="https://peterstieg.com/de/impressum.html">
<link rel="alternate" hreflang="x-default" href="https://peterstieg.com/legal-notice.html">
…
<meta name="robots" content="noindex, follow">
</head>
<body>
<a class="skip" href="#main">Skip to content</a>
…
<a class="home" href="./">…</a>
…
<span class="langs" role="group" aria-label="Language"><span aria-current="page" title="English">EN</span> <a href="de/impressum.html" hreflang="de" lang="de" title="Deutsch">DE</a></span>
…
<main id="main" data-torch="…">
<div class="wrap legal">
<div class="body" id="legal-notice">
<h1>Legal notice</h1>
<p class="muted">Translation – the German <a href="de/impressum.html" hreflang="de" lang="de">Impressum</a> is legally binding.</p>
<h2>Information pursuant to § 5 DDG</h2>
<address>…</address>
…
</div>
</div>
</main>
```

- Four pages, each in its language's folder: `de/impressum.html` and `de/datenschutz.html` in German, legally binding, next to the German start page; `legal-notice.html` and `privacy.html` in English, translations, in the root. The same structure as the start pages and the 404s; the German pair sat in the root until 22.11.2026, and `.htaccess` forwards the old addresses. The German pages load stylesheet, script and icons with `../`, like `de/index.html`.
- The head starts as on the start pages: colour scheme, boot script, speculation rules – `head()` writes all three for every page.
- `<title>` and description name the page: "Peter Stieg › Legal notice" – the path from the name to the page, the name first as on the start pages –, "Legal notice for peterstieg.com"; German "Peter Stieg › Impressum", "Impressum von peterstieg.com".
- `canonical` – the page's own address. The `alternate` links pair it with its counterpart in the other language, by the same rules as the start pages: both pages of a pair list both, x-default is the English one.
- `<meta name="robots" content="noindex, follow">` – "do not show this page in search results, but do follow its links". `follow` is the default; it is written out for clarity. Why `noindex`: legal pages answer no search query, and the legal notice carries a full postal address that should not turn up when someone searches the name.
- The header: the logo, linking to the start page of the page's language – `./` in both languages, as each legal page shares its start page's folder; the four menu links, leading to the sections of that start page (`./#profile`, German `./#profil`); the language switch, leading to the same page in the other language – here `de/impressum.html`, and back `../legal-notice.html`; the theme buttons.
- `data-torch` – the torch works here too. `<div class="body" id="legal-notice">` – the file name as id: the torch's second level finds the line of `build.py` that wrote each element by its place in the body – `#legal-notice > :nth-child(4)` is the `<address>` (chapter 1, `torch_map()`).
- `<p class="muted">Translation – …</p>` – the English pages say what they are and link the German original. On that link, `hreflang="de"` says the target is German, `lang="de"` that the link text is a German word.
- `<address>` – contact information for the owner of the page: the right element for a legal notice. Its lines – name, street, postcode and city, country – are separated by `<br>`, the textbook case for that element; on the English pages the country reads "Germany". Browsers set `<address>` in italics by default; the CSS resets that.
- The privacy pages have the same structure with more `<h2>` sections and a dated line – `<p class="muted">Stand: November 2026</p>`, in English "As of November 2026 · Translation – …". The date is fixed text in `build.py` and needs a manual update in both languages when the policy changes.
- Two of those sections describe what no line of the pages does: "Reichweitenmessung mit IONOS WebAnalytics" – the statistics IONOS draws from the server logs, without cookies or script – and "Haushaltsbuch", the tool at `/haushaltsbuch/`, which reads bank statements in the browser and keeps language and rules in `localStorage` (chapter 1, legal pages).
- The body ends with its last section. The logo and the language switch lead on.

### `site.webmanifest`

```json
{
  "name": "Peter Stieg",
  "short_name": "PS",
  "icons": [
    {
      "src": "icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ],
  "theme_color": "#F7F6F3",
  "background_color": "#F7F6F3",
  "display": "browser"
}
```

A web app manifest: JSON that tells the browser what the site is called and which icons it has, for the moment someone adds the page to a home screen. Android reads it; iOS takes the `apple-touch-icon` instead. Like the icons, the file is not written by `build.py`; it comes with the favicon set from `src/monogram/` (see `favicon.svg` below).

- `name`, `short_name` – the full name, and a short one for places with little room, such as the label under a home-screen icon.
- `icons` – two PNGs, 192 and 512 px, the pair of sizes Android and Chrome ask for: the smaller one for the home screen, the larger one for bigger surfaces such as a splash screen. Both show the paper PS on a full-bleed bordeaux square, inside the central circle that survives any mask.
- `src` – resolved against the manifest's own URL, not the page's. `icon-192.png` therefore points to the site root for the German page as well, although that page sits one folder deeper.
- `"purpose": "any maskable"` – "any": the icon may be shown as it is. "maskable": it has enough margin that the platform may cut it to its own shape, a circle or a rounded square, without cutting into the letters. One file for both is a compromise: Chrome's DevTools advise against combining the two values, because an icon padded for masking looks small where it is shown unmasked. Here the bordeaux ground fills the whole square and the letters stay inside the safe zone – a circle of 80 % of the side, which every mask keeps – so the icon works masked and unmasked alike.
- `theme_color`, `background_color` – both the paper white `#F7F6F3`, `--paper` in light mode. The first tints the browser frame of a page opened from the home screen, the second fills the screen while it starts. A manifest has no media queries, so both stay light; for the browser frame, the `theme-color` tags in the head handle dark mode, and they take precedence over the manifest. Bordeaux would match the icons but tint the whole browser bar.
- `"display": "browser"` – the icon opens the site in an ordinary browser tab, with its address bar, as a bookmark would. The site is a page to read, not an app; the manifest is there for the name and the icons.
- No `start_url` – without one, the start URL is the page that linked the manifest. An icon added from `/de/` opens the German page.

### `favicon.svg`

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="-173.5 -963.1 1403.2 1403.2" role="img" aria-label="PS">
<circle cx="528.1" cy="-261.5" r="701.6" fill="#7A1A2C"/>
<g fill="#F7F6F3"><path d="M44 119.4 202 62.4V-232H301Q381.3 -232 445.9 -247.4L573 -573.8Q569 -579.7 564.5 -585Q525 -632 456.5 -650Q388 -668 301 -668H44V119.4ZM202 -363V-535H306Q343 -535 372.5 -528.5Q402 -522 419.5 -503.5Q437 -485 437 -450Q437 -415 419.5 -396Q402 -377 372.5 -370Q343 -363 306 -363Z"/><path d="M730.2 145Q782.2 145 832.2 130.5…L490.6 -224.4…Z"/></g>
</svg>
```

The PS monogram: P and S from Atkinson Hyperlegible Bold, the site's own font. The outlines are read from the font file, not redrawn. The S slides under the P's bowl, a slash at the angle of the font's own `/` divides the two, the S steps down by one bar, and the P's stem ends in a slanted cut. `src/monogram/README.md` documents the construction with all its measurements; the header logo `>_ P/S` uses the same P and S. As an icon, the mark stands in paper on a bordeaux disc. The file is not written by `build.py`: the generator `src/monogram/source/ps_monogram.py` makes the whole favicon set – this SVG, `favicon.ico`, the touch and manifest icons and `site.webmanifest`. No page links this file (see "Icons" above); it is the vector version of what `favicon.ico` shows in pixels.

- `xmlns="http://www.w3.org/2000/svg"` – required in a standalone SVG file. Inline SVG inside HTML gets the namespace from the HTML parser, which is why the icons in the page do without it.
- `viewBox="-173.5 -963.1 1403.2 1403.2"` – coordinates in font units, as in the header logo: 1000 units to the em, the P 668 units tall (the font's cap height), negative y above the baseline because SVG's y axis points down. The viewBox is the square around the disc, so the disc touches all four edges.
- `<circle cx="528.1" cy="-261.5" r="701.6" fill="#7A1A2C"/>` – the disc in Bordeaux, `--accent` in light mode. Its centre is the centre of the mark's bounding box. The mark is 968 units wide and takes 69 % of the disc's width: 968 ÷ 0.69 = 1403, the diameter. The avatar uses 60 %; at 16 px every pixel of letter counts more than the margin.
- `role="img"` and `aria-label="PS"` – name the drawing for assistive technology wherever the SVG is shown as a document of its own, for instance when the file is opened directly.
- `<g fill="#F7F6F3">` – a group that passes its fill to both letters: the paper colour, `--paper` in light mode. The letters are drawn on the disc, not cut out of it – cut out, a dark tab would show through and the letters would vanish again. No `prefers-color-scheme` rule: the disc brings its own ground, so one version reads on light and dark tab strips.
- Two `<path>` elements: the P and the S. Their commands: `M` move, `L` line, `H` and `V` horizontal and vertical lines, `Q` a quadratic Bézier curve, `Z` close the shape. `Q` is the curve type TrueType fonts store, so the font's points carry over one to one.
- `M44 119.4 202 62.4` – the P begins at its foot: a straight cut across the stem, 158 units wide (one stem) and rising 57 – about 20°, close to the angle of the `>` in the prompt.
- `L573 -573.8` – the right edge of the P's bowl, cut along the slash at 68.7°. In the S, `L490.6 -224.4` is the slash's other edge: parallel, 50 units away. That gap divides the two letters; 50 units is also the space the font itself leaves between P and S.
- `M202 -363V-535H306…Z` – a second outline inside the first path: the counter, the hole in the P's bowl. It runs the other way round from the outer outline, so the default fill rule (`nonzero`) leaves it empty – the way fonts mark their holes. On the disc, the counter shows the bordeaux beneath.
- Small sizes: a vector drawing scaled to 16 px lands its edges between pixels, and the browser smooths them into grey. That is why the pages link `favicon.ico` instead. Its 16 and 32 px images are drawn by hand on the pixel grid (`src/monogram/source/favicons.py`, `FAVICONS_DISC`): stems and bars of whole pixels, a clear one-pixel channel where the slash divides P and S, and the disc's rim antialiased into the alpha channel so it blends with any tab colour. At 16 px the mark is 11 × 10 pixels. The 48 px image is the vector drawing, with the P's stem and top moved onto whole pixels.

---

## Try it

1. **Source vs DOM.** Open https://peterstieg.com/ and press Ctrl+U (view-source). Find the comment and the theme boot script. Then open DevTools (F12) → Elements and compare: `<html>` now has `class="js"`, both theme buttons have `aria-pressed="false"` until one is clicked, and on a wide screen `.minimap` is full of `span.mm-bar`. Click the moon and check `<html data-theme="dark">`, `<meta name="color-scheme" content="dark">` and, under Application → Local Storage, the key `theme`; click it again, and the attribute and the key are gone and the meta tag reads `light dark` again; Application → Manifest shows the name and the two icons from `site.webmanifest`. Finally press Ctrl+Shift+P, run "Disable JavaScript" and reload: theme buttons gone, motto static, the jump control visible from the start with up and the section list but without down.
2. **Accessibility tree.** In Elements, select a `span.arr` and open the Accessibility pane: the SVG is not in the tree, the only thing below the span is the text "to" from its `.sr-only` span. Select a theme button and click it – watch "pressed" flip. Select the footnote link "1" and find its description "Sources". Select the LinkedIn link under Contact: its name is "LinkedIn (opens in a new tab)", and the ↗'s SVG is not in the tree. Scroll to 2010–2014, open "Six positions" and watch the attribute `open` appear on `<details class="more">`. Then open the Network panel, filter by "Font" and reload: the two preloaded fonts start early, the italic only after `site.css` has been read.
3. **Link preview and structured data.** Paste https://peterstieg.com/ into LinkedIn's Post Inspector (https://www.linkedin.com/post-inspector/) and compare title, description and image with the `og:` tags; repeat with https://peterstieg.com/de/. The Inspector fetches fresh, which also refreshes LinkedIn's cached card. Then paste the URL into https://validator.schema.org/ and find the Person with its `sameAs` and `hasCredential` entries.

## Key terms

- **Accessibility tree** – the browser's version of the page for assistive technology: roles, names and states, derived from the HTML. `aria-hidden="true"` removes an element from it; `.sr-only` keeps text in it while hiding it from the screen.
- **Accessible name** – what a screen reader calls an element: a link's text, a button's `aria-label`, a region's heading via `aria-labelledby`.
- **Landmark** – a major page area a screen reader can jump to: banner (`<header>`), navigation (`<nav>`), main (`<main>`), region (a named `<section>`), contentinfo (`<footer>`).
- **Canonical URL** – the one official address of a page, declared with `<link rel="canonical">`, so search engines merge its variants.
- **hreflang** – an attribute that pairs language versions of a page, so search engines show each searcher the right one; `x-default` is the fallback.
- **Open Graph** – `og:` meta tags that platforms such as LinkedIn read to build link previews.
- **JSON-LD** – structured data as JSON in a `<script type="application/ld+json">` block, using the schema.org vocabulary; read by crawlers, never executed.
- **Preload** – `<link rel="preload">`: fetch a resource early, before the browser would discover it. Fonts need `as="font"` and `crossorigin`.
- **defer** – a script attribute: download in parallel, execute after parsing, in source order.
- **No-break space** – U+00A0, written `&nbsp;`: looks like a space, forbids a line break at that point.
- **Popover** – an element with the `popover` attribute: hidden until a button with `popovertarget` (or a script) opens it, shown in the top layer above everything else, closed by a click outside or Esc (light dismiss).
- **Disclosure** – content that opens and closes under a visible label; in HTML, `<details>` with its `<summary>`.
- **Web app manifest** – a JSON file, linked with `<link rel="manifest">`, that gives the site a name and icons for home screens.
- **color-scheme** – the colour schemes a page supports, as a meta tag or a CSS property; the browser draws its own parts – scrollbars, canvas, form controls – to match.
- **Speculation rules** – JSON in a `<script type="speculationrules">` that lets Chrome and Edge prefetch or prerender likely next pages.
- **Security headers** – HTTP response headers that restrict what the browser does with a page: HSTS, `nosniff`, frame and referrer rules, permissions, and the content security policy, which names where scripts, styles and other resources may come from.

---

[Previous: build.py](01-build.md) · [Next: CSS](03-css.md)
