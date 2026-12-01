# TENELEVENMEDIA — website

Portfolio site for the TENELEVENMEDIA web design studio. It's a static site (plain HTML, CSS and JS) with no build step, so it runs on any static host.

## What's on the page

The homepage plays like a film as you scroll. One fixed WebGL canvas (Three.js) sits behind the page, and the scroll position drives a camera through seven chapters:

| Chapter | What plays |
| --- | --- |
| **Intro** | A liquid chrome core with orbit rings in front of a giant `TENELEVEN` wordmark |
| **Studio** | The core burns away into about 40,000 particles that stream into a spiralling tunnel while the paragraph lights up word by word |
| **Rhythm** | The particles settle into glowing sound wave ridgelines |
| **Work** | A corridor of floating, curved project screens. Each site scrolls inside its screen as you fly past; click a screen or its caption to visit |
| **Services** | The particles assemble a browser window, a torus knot, the ✺ mark and a shield, one per service |
| **Process** | A dial that fills step by step and lands on **Live** |
| **Contact** | The core re-forms, molten orange, between the two lines of "Let's make something loud." |

There's a timeline along the bottom like a video player: drag or click it to jump, or press **Play** and the page scrolls itself through the whole film (about 71 seconds). Any scroll, swipe or key press hands control back, and so does anything else that moves the page meanwhile (a screen reader's scroll gesture, a tap on a phone's status bar). The menu links fast forward to their chapter.

- **Scrolling** is the browser's own (no smooth-scroll library). Text is tied straight to the scrollbar; the 3D catches up over about a tenth of a second so it moves fluidly.
- **Touch screens** (phones and tablets, in the film): one quick flick used to carry the browser's momentum across several chapters, so people who flicked skipped most of the film. Now a drag still moves the page with your finger, but letting go with a flick glides on to the next *moment* and stops there: the studio sentence fully lit, the sound waves, each project, each service, each process step, and Contact. One flick is one moment, like a carousel, so even moments closer together than a thumb swipe (the process steps) can't be skipped. A slow release only coasts a little and never past a moment, a tap stops a glide where it is, and two finger pinch zoom, pull to refresh at the very top and the still page are left to the browser. The moments are listed in `momentTimes()` in `js/main.js`.
- **Phones and slower machines** get fewer particles and a lower resolution automatically, and the resolution drops further if frames start running slow.
- **Performance:** the GPU's work grows with the canvas's pixel count, so the 3D is capped at about 3.2 million pixels (`PIXEL_BUDGET` in `js/scene.js`): on big or Retina screens it renders at a slightly lower pixel ratio, which is hard to see because the text is HTML and stays sharp. The background sky is drawn at a quarter size each way and stretched (`SKY_DIV`), because it's soft noise with no fine detail. Antialiasing (MSAA) is only on for small canvases, where it's cheap and visible. If the typical frame still takes longer than 1/50 s, the page steps the 3D's resolution down (`frameTimes` in `js/main.js`). Screenshots are decoded off the main thread and sent to the GPU one per frame, so flying through the work chapter doesn't stutter.
- **Tuning:** `DURATION` (Play length), `FOLLOW` (how quickly the 3D catches up with the scrollbar) and `GLIDE_BASE` / `GLIDE_PER_SCREEN` / `GLIDE_MAX` (how long a flick's glide takes: a base plus a time per screen it travels, so project to project is about half a second and Intro to Studio about 1.7 seconds) are at the top of `js/main.js`. The camera path, colours and timing for each chapter are keyframes in `build()` in `js/scene.js`. The project screens are spaced evenly down a corridor, and the stage where Services, Process and Contact play sits a fixed distance past the last one (`stageFor()` at the top of `js/scene.js`), so adding projects makes the corridor longer without any screen ending up in Services.

### Accessibility (WCAG 2.2 AA)

The site is built to meet WCAG 2.2 level AA, the standard ADA claims are usually measured against:

- **Motion switch** in the nav turns the 3D off (or on) for anyone, and the choice is remembered. Without a choice, the system *reduce motion* setting decides. With motion off, the same content shows as a still page that scrolls normally, with a grid of project screenshots. Browsers without WebGL 2 get the still page too.
- **Zoom and small windows:** if the film's layout doesn't fit (200% zoom, phone in landscape, very short windows), the page switches to the still version automatically, so nothing is clipped and nothing scrolls sideways.
- **Keyboard:** every link and control is reachable with Tab and shows a focus ring. Focusing something in a faded out chapter brings that chapter on screen. The timeline is a real slider (arrow keys, Page Up/Down) and Play can be paused.
- **Screen readers:** one `h1`, an `h2` for every chapter, the studio paragraph read as one sentence, links that say where they go and that they open a new tab, and the 3D canvas hidden from assistive tech.
- **Contrast:** all text meets 4.5:1 (3:1 for large text), measured against the pixels actually rendered behind it, including the 3D. Small orange text uses the lighter `--accent-text`, and text over the film has a soft dark halo.

**How it was checked:** axe-core (WCAG 2.0, 2.1 and 2.2 A/AA rules) at every chapter on desktop and phone, in the film and the still page; a contrast check of every visible piece of text against a screenshot of what's behind it; a Tab walk confirming each stop is visible, unobscured and ringed; zoom/reflow at 320px wide, 200% and 400%; and tests of the Motion switch, the remembered setting and the slider. All passed. Automated tools can't cover everything, so before advertising formal compliance have it tested with VoiceOver and NVDA by a person (ideally an outside audit).

**WAVE:** WebAIM's WAVE checks contrast from CSS colours, including text that is hidden at the moment, and it counts an element's own `opacity` against its text. So fades are always put on a wrapper (a chapter, `.panel`, `.step__more`, `.work__intro`), never on the element that directly holds the text. That keeps every piece of text at full contrast whenever it's shown, and WAVE reports 0 contrast errors.

When editing: keep new text above 4.5:1 (use `--bone-dim` or brighter for small grey text, `--accent-text` for small orange text), fade wrappers rather than text elements, and don't hide content behind `opacity: 0` without checking it with the keyboard.

## Version 1 (`/v1/`, password protected)

The previous design (GSAP horizontal gallery, liquid gradient hero, stacking service cards) is kept at **www.tenelevenmedia.com/v1/** behind a password. It still loads the current `js/projects.js` and screenshots, so it always shows today's project list.

The page is encrypted, not just hidden: `v1/index.html` holds version 1 as AES-256-GCM encrypted data (key from the password via PBKDF2, 600,000 rounds) plus a small unlock form, and the browser decrypts it only when the right password is entered. The password is never stored anywhere.

To change the password (or rebuild after changing the shared files version 1 uses):

```bash
PASSWORD='your new password' npm run lock-v1
```

then commit the new `v1/index.html`. Use at least 12 characters (a long passphrase is best). The script rebuilds version 1 from git commit `4140d2b`, the last commit where it was the homepage.

Keep in mind: this keeps version 1 off the public site and out of search engines, but its source code is still in this repository's git history, which anyone can browse while the repository is public. For real privacy, make the repository private (GitHub Pages from a private repo needs a paid GitHub plan).

The old preview address `/next/` now redirects to the homepage.

## Adding your projects

Selected work is managed in the **TENELEVEN admin dashboard** (repository `tenelevenmedia-admin`, at admin.tenelevenmedia.com), on its **Portfolio** page. The portfolio there is your projects tagged `portfolio`, shown as thumbnails or a list, in the order the site shows them:

- **+ Websites** (or the + tile): paste addresses (one per line, or separated by spaces or commas), give each a title and category, and they're added as launched projects at the top.
- **Edit**: the title, address, category (no dashes), cover colour and screenshot setting, or ask for a new screenshot.
- **Replace**: put a client's new site (or a project you already have) in an old one's place, with its title and category; the old one leaves the site.
- **Remove**: take a site off; the project stays in the dashboard.
- Drag ⠿ to reorder.

Each site shows whether it's **on the site**, has **changes going out** at the next update, or **goes live** at the next update, read from `js/portfolio.json`.

### How it gets onto the site

`.github/workflows/portfolio.yml` ("Portfolio sync") runs `scripts/sync-portfolio.mjs` every 30 minutes (or now: Actions → Portfolio sync → Run workflow), which:

1. reads the portfolio from the dashboard's database (`portfolio_feed()`, callable with the public key; it returns only what the site already shows: id, title, address, category, colour, screenshot setting and version),
2. rewrites `window.PROJECTS` in `js/projects.js` (everything above it, including `window.SITE`, is left alone),
3. takes screenshots of new projects, renamed ones, ones whose address changed or that replaced another, and ones marked for a new screenshot (`scripts/screenshot.mjs`, with each project's own capture setting),
4. writes `js/portfolio.json`, which the dashboard reads to show what's live,
5. commits to `main` as "TENELEVEN portfolio", which publishes through GitHub Pages.

It refuses to empty the portfolio, checks every entry (titles, addresses, no dashes in categories) before writing anything, and leaves the site untouched if the database can't be reached. A screenshot that fails is retried at the next run; until then the project shows its colour cover.

The workflow has the database's public address and publishable key built in; repository variables `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` (Settings → Secrets and variables → Actions → Variables) take precedence if you ever move it. Changes made to `js/projects.js` by hand are replaced at the next sync: make them in the dashboard.

GitHub pauses scheduled workflows in a repository with no activity for 60 days; if that happens, open Actions → Portfolio sync → Enable workflow.

Run it locally with `SUPABASE_URL=… SUPABASE_PUBLISHABLE_KEY=… node scripts/sync-portfolio.mjs` (add `--plan` to see what would change without writing anything).

### The project list

```js
window.SITE = {
  email: "hello@tenelevenmedia.com",
  timezone: "America/Los_Angeles",   // used by "Studio time" in the footer (PST/PDT)
  socials: [ { label: "Instagram", url: "https://instagram.com/..." }, ... ],
};

window.PROJECTS = [                // written by the sync
  {
    "title": "Client Name",
    "url": "https://client-site.com/",
    "category": "Ecommerce",
    "year": "2026",                // optional; left out to hide years
    "accent": "#ff4d1f",           // colour of the generated cover / hover glow
    "capture": "stitch"            // optional, see screenshots below
  },
  ...
];
```

The project screens, captions, the project count and the 01 to 09 index are all built from this list.

## Screenshots of each site

Until a project has a screenshot, it gets a generated cover in its `accent` colour, so the site never looks empty. To capture real screenshots automatically:

```bash
npm install
npx playwright install chromium
npm run shots                 # captures every project
npm run shots -- --only client-name   # just one (slug = title in kebab-case), or several: --only a,b
npm run shots -- --viewport           # first screen only instead of full page
npm run shots -- --only client-name --stitch   # if a capture has blank gaps (see below)
npm run shots -- --only client-name --reduced-motion   # if a site pins sections (see below)
```

This saves JPEGs to `assets/work/` and writes `js/screenshots.js`, which the site picks up automatically. Each capture also gets a `-poster.jpg` copy cropped to the top of the page: the 3D screens show that light image, and on desktops the full-page capture (up to 4800px tall by default) loads as the camera approaches and scrolls inside the screen as you fly past.

Some sites, often Webflow builds, hide sections again once you scroll past them, so those sections come out blank in a full-page capture. `--stitch` fixes that by capturing one screen at a time and joining them.

Sites that pin sections in place while you scroll (Scent and Story is one) come out with blank gaps in a normal capture and doubled sections when stitched. `--reduced-motion` loads the site with the system "reduce motion" setting on, which on sites that support it shows every section in place with no pinning. If a site ignores that setting, the capture comes out the same as a normal one. If photos far down the page come out as blank boxes, add `--stitch` as well, so every part of the page is captured on screen (that's how Scent and Story was captured).

In the dashboard, a site's **Screenshot** setting (Normal, Stitched, Reduced motion, or both) becomes its `capture` value, so the sync captures each site the way it needs.

To use your own image instead, save it over the project's files in `assets/work/` (`<slug>.jpg` and `<slug>-poster.jpg`, as Starlight Hospice's are); the sync keeps them until the project asks for a new screenshot or its address changes.

## Running locally

```bash
npm run dev        # http://localhost:3000
# or
python3 -m http.server 3000
```

Opening `index.html` straight from the file system mostly works, but a local server is closer to the real hosting.

## Deploying

The site is static, so any of these work:

- **GitHub Pages:** go to Settings → Pages → Deploy from branch → `main` / root. The `.nojekyll` file is already there, and the `CNAME` file sets the custom domain to `www.tenelevenmedia.com`.
- **Netlify / Vercel / Cloudflare Pages:** import the repo with no build command and `/` as the output folder.

### Custom domain and Cloudflare (www.tenelevenmedia.com)

The domain is registered at Squarespace, but its DNS is hosted on **Cloudflare** (zone `tenelevenmedia.com`, Free plan), so visitors reach the site through Cloudflare, which sits in front of GitHub Pages. In Squarespace → Domains → tenelevenmedia.com → DNS → **Nameservers**, the domain uses custom nameservers:

- `kira.ns.cloudflare.com`
- `viddy.ns.cloudflare.com`

**Edit DNS records in the Cloudflare dashboard, not Squarespace.** Once the nameservers point at Cloudflare, records in Squarespace are ignored.

| Type | Name | Value | Proxy |
| --- | --- | --- | --- |
| A | `@` | `185.199.108.153` | Proxied |
| A | `@` | `185.199.109.153` | Proxied |
| A | `@` | `185.199.110.153` | Proxied |
| A | `@` | `185.199.111.153` | Proxied |
| CNAME | `www` | `henrymosk1011.github.io` | Proxied |
| CNAME | `admin` | `90f10a1126c7f10e.vercel-dns-017.com` | DNS only |
| CNAME | `autodiscover` | `autodiscover.outlook.com` | DNS only |
| CNAME | `tw2anempjciq` | `gv-hb7sxd7sx7agzf.dv.googlehosted.com` | DNS only |
| MX | `@` | `tenelevenmedia-com.mail.protection.outlook.com` (priority 0) | DNS only |
| TXT | `@` | `v=spf1 include:spf.protection.outlook.com -all` | DNS only |

- **Proxy:** only the website records are proxied (orange cloud). `admin` is the Vercel dashboard and stays DNS only, since Vercel issues its own certificate and doesn't want a proxy in front. The `MX`, `autodiscover` and SPF records run the Microsoft 365 email. The `tw2anempjciq` CNAME is a Google verification record. New records should be DNS only unless they're for this website.
- **SSL/TLS:** the encryption mode is **Automatic**: it starts on Full, and Cloudflare moves it to Full (strict) once it has checked GitHub's certificate. Never pick **Flexible**: GitHub Pages enforces HTTPS, so Flexible causes an endless redirect loop. Always Use HTTPS is on and the minimum TLS version is 1.2.
- **GitHub:** Settings → Pages keeps the custom domain `www.tenelevenmedia.com` (the `CNAME` file on `main`) with **Enforce HTTPS** ticked. Its DNS check may show a warning because the records point at Cloudflare's addresses; the site keeps working. The bare `tenelevenmedia.com` redirects to `www`.
- **No analytics script:** Cloudflare Web Analytics is turned off for the zone (Web Analytics → Manage site, or the zone's RUM setting), so Cloudflare doesn't inject its `static.cloudflareinsights.com` beacon. The only third-party requests the site makes are Google Fonts.
- **Caching:** Cloudflare follows GitHub Pages' 10 minute `cache-control`, so changes (including portfolio syncs) show within about 10 minutes, as before. To show a change at once: Cloudflare → Caching → Configuration → Purge Everything.
- **DNSSEC:** Cloudflare signs the zone (DNS → Settings → DNSSEC), and its DS record is entered at Squarespace → DNS → DNSSEC. If DNS ever moves to another host, remove the DS record at Squarespace first and wait a day before changing the nameservers, or the domain stops resolving.

### Search engines

- **`sitemap.xml`** lists the one public page, `https://www.tenelevenmedia.com/`. If the site ever gets more public pages, add a `<url>` for each. Submit it in Google Search Console → Sitemaps as `sitemap.xml`.
- **`robots.txt`** allows everything and points to the sitemap. `/v1/`, `/next/` and `/unsubscribe/` stay out of search results through their own `noindex` tag. Don't add `Disallow` lines for them, because Google can't see the `noindex` on a page it isn't allowed to read.
- **Cloudflare's managed robots.txt** is on for the zone. It adds a block of content signal comments to the top of the `robots.txt` served from this repo, so the live file is longer than the one here. Cloudflare caches `robots.txt` for about 4 hours, so an edit can take that long to show unless you purge the cache.

## Customising

- **Colours:** the CSS variables at the top of `css/style.css` (`--ink`, `--bone`, `--accent`, `--violet`, `--accent-text`). The 3D colours are in `PAL` at the top of `js/scene.js`, and each chapter's particle and sky colours are keyframes in `build()`.
- **Fonts:** [Geist](https://fonts.google.com/specimen/Geist) for display and body, [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) for italic accents, and [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) for labels. They're loaded from Google Fonts in `index.html`. To try another typeface, change the family in that `<link>` and the `--f-display` variable in `css/style.css`.
- **Copy:** all text lives in `index.html`. The site copy is written without dashes, so keep it that way when editing, including in project categories.

## Files

```
index.html            page markup and copy
css/style.css         all styles
js/projects.js        ← email, socials; the project list (written by the sync)
js/screenshots.js     auto-generated screenshot map
js/portfolio.json     what the site shows, for the admin dashboard (written by the sync)
js/main.js            scroll, timeline, Motion switch, chapter text
js/scene.js           the 3D film (Three.js scene, shaders, camera keyframes)
js/timeline.js        timing shared by the page and the 3D
vendor/three/         Three.js 0.185 (self-hosted)
vendor/gsap*.js       GSAP 3.13 + ScrollTrigger, used by version 1
v1/index.html         version 1, encrypted (built by scripts/lock-v1.mjs)
next/index.html       redirect from the old preview address
scripts/screenshot.mjs  Playwright screenshot capture
scripts/sync-portfolio.mjs  portfolio sync from the admin dashboard
.github/workflows/portfolio.yml  runs the sync every 30 minutes and on demand
scripts/lock-v1.mjs   builds the password protected version 1
assets/               favicon, project screenshots
CNAME                 custom domain for GitHub Pages
robots.txt            crawl rules and the sitemap's address
sitemap.xml           the pages for search engines to index
```

Three.js is MIT licensed. GSAP is used under the [GreenSock standard license](https://gsap.com/standard-license) (free, including for commercial sites).
