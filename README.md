# notara-app

The marketing, support and privacy site for **Notara**, an iPhone and iPad app
that scans printed sheet music into MusicXML. Published with GitHub Pages and
linked from Notara's App Store listing.

The app itself lives in a separate repository, beside Pianeer.

This site is a sibling of [pianeer-app.github.io](https://pianeer-app.github.io/)
and was built from it: same stylesheet, same page structure, same checks. A
change worth making to one is usually worth copying across by hand — the two
repos share no code on purpose, because a shared dependency between two static
sites costs more than it saves.

## What's here

| File | Purpose | App Store field |
| --- | --- | --- |
| `index.html` | Marketing landing page | **Marketing URL** |
| `support.html` | FAQ and contact details | **Support URL** |
| `privacy.html` | Privacy policy | **Privacy Policy URL** |
| `assets/css/style.css` | The entire stylesheet | — |
| `assets/img/screens/` | Web-optimised screenshots | — |
| `manual-shots/` | Original full-resolution captures (source of truth) | — |

## Where the copy comes from

None of the text on these pages was written for the website. It is the app's
own wording, copied across, so the site, the App Store screenshots and the app
itself say the same things:

| On the site | Source in the app repo |
| --- | --- |
| The six feature headings, and the price heading | The five App Store panel titles and subtitles in `notara/tools/make_appstore_screenshots.py` (`PANELS`) |
| The hero paragraph, the credits, the closing note on the support page | Notara's About screen, `notara/App/AboutView.swift` |
| The price section, and the Notara Pro answers | The paywall and the product description, `notara/App/NotaraPro.swift` |
| Screenshot captions, and most support answers | The app's own labels and footnotes — `ScanView.swift`, `PageReviewView.swift`, `ScoreEditorView.swift`, `ScoreLibrary.swift` |
| The camera and Bluetooth paragraphs in the privacy policy | `NSCameraUsageDescription` and `NSBluetoothAlwaysUsageDescription` in `Notara-Info.plist` |

Keep it that way. When a string changes in the app, change it here; when the
two disagree, the app is right. Each page carries a comment at the top saying
the same thing.

## Stack

Static HTML and one hand-written CSS file. Deliberately no framework, no build
step, no package manager and **no web fonts** — the pages use the system font
stack, so they render in Apple's own typefaces on Apple devices and load with
zero blocking third-party requests. The only JavaScript on any page is a
one-liner that fills in the copyright year.

There is nothing to compile. Edit a file, commit, and GitHub Pages serves it.

- Fully responsive, down to small phones.
- **Light only**, matching the app. A complete dark palette is written and
  working but switched off: it is gated behind `:root[data-theme="dark"]`, an
  attribute nothing sets. Search `DARK-THEME` in `assets/css/style.css` — the
  comment there says how to turn it back on.
- Respects `prefers-reduced-motion`.
- `.nojekyll` is present so GitHub Pages serves the files as-is.

## Local preview

No server is strictly needed — `open index.html` works. To check it over HTTP:

```bash
make serve
```

Then visit <http://localhost:8000>.

## Checks

There is no compiler to catch a typo, so `tools/check.py` does it instead.
Standard library Python only — no Node, no npm, nothing to install:

```bash
make check
```

It verifies, across all three pages:

1. Tag balance and nesting, with a real HTML5-aware parser.
2. Every referenced stylesheet, script and image exists on disk.
3. Every internal link resolves to a file that exists.
4. Every `#anchor` resolves, including cross-page ones like `./#pricing`.
5. Every `<img>` has `alt` and explicit `width`/`height` (no layout shift).
6. Each page has exactly one `<h1>`, a `<title>` and a meta description.
7. The hand-duplicated nav and footer have not drifted apart.
8. The stylesheet and the markup agree: no class without a rule, no rule
   without a user.

`.github/workflows/check.yml` runs the same script on every push, so a broken
link cannot reach the App Store listing unnoticed.

## Before the app goes live

Three things are placeholders until Notara is approved.

**1. The App Store links.** Search the HTML for `APPSTORE_URL`:

```bash
grep -rn "APPSTORE_URL" .
```

Each marked `<a>` currently points at `#pricing` and reads "Coming soon to the
App Store". Replace the `href` with the real listing URL and change the small
line above the button from "Coming soon to the" to "Download on the". Also
update the "Coming soon" button in the nav bar of `index.html`.

Use the **storefront-neutral** form — `https://apps.apple.com/app/<slug>/id<APP_ID>`,
with no country segment. Apple redirects each visitor to their own country's
store; a `/se/` or `/us/` URL sends everyone to one storefront, which most of
them cannot buy from. This is what `pianeer-app.github.io` does.

**2. Apple's official badge.** The store buttons are plain, unbranded links
styled to look like a store button — they do *not* reproduce Apple's badge
artwork. Once the app is live, download the official "Download on the App Store"
badge from
[Apple's marketing resources](https://developer.apple.com/app-store/marketing/guidelines/)
and swap it into the `.appstore` element, which is sized for it. Apple requires
their own artwork rather than a lookalike.

**3. The canonical URL.** Each page has a `<link rel="canonical">` pointing at
`https://notara-app.github.io/`. If you set up a custom domain, update all
three (and add a `CNAME` file).

## Publishing

This is a GitHub Pages **organisation site**, which constrains the repo name:
it must be `<org>.github.io` exactly, so under the `notara-app` org the repo
has to be called **`notara-app.github.io`**. That is what puts the site at the
root of the domain rather than in a subdirectory.

The `notara-app` organisation does not exist yet — create it first, then:

```bash
git remote add origin git@github.com:notara-app/notara-app.github.io.git
git push -u origin main
```

Then Settings → Pages → *Source: Deploy from a branch* → branch `main`, folder
`/ (root)`. The site appears at `https://notara-app.github.io/` within a
minute or so.

The three App Store URLs are then:

| Field | URL |
| --- | --- |
| Marketing | `https://notara-app.github.io/` |
| Support | `https://notara-app.github.io/support.html` |
| Privacy Policy | `https://notara-app.github.io/privacy.html` |

## Updating the screenshots

`manual-shots/` holds the original captures, copied from the app repo's
`notara/appstore/screenshots-raw/`, which `make -C notara shots` writes.
The one exception is `ipad-13/01-camera.png`, the document camera, which the
simulator cannot show: a photo taken on an iPad, copied from the app repo's
`notara/appstore/photos/ipad-13/camera.png`. It is an 11-inch iPad's screen,
so it is narrower than the other iPad shots; the gallery keeps each image's
own shape. There is no iPhone counterpart, so the iPhone strip has one fewer.
`assets/img/screens/` holds resized, compressed copies for the web — nothing on
the site points at the originals. To regenerate one after a new capture:

```bash
sips --resampleWidth 1050 -s format jpeg -s formatOptions 86 manual-shots/iphone-6.9/NEW.png --out assets/img/screens/iphone-editor.jpg
```

Use `--resampleWidth 1050` for iPhone shots and `--resampleWidth 1500` for iPad.
At the widest the gallery goes, it draws a phone shot 396 CSS px wide and a
tablet shot 570, so those are about 2.6x what is displayed — the headroom a
retina screen needs.

**The two hero images are separate, smaller files**, `ipad-review-hero.jpg`
(900px) and `iphone-home-hero.jpg` (440px). They are the only two screenshots
that load before first paint, and the hero never draws them above 410 and 150
CSS px, so there is no reason to make someone download the gallery-sized
copies to see the top of the page. The gallery's own copies of those two
screens are the full-size ones.

**Use `--resampleWidth`, not `-Z`.** `-Z` fits the *longest* side, so on a
portrait screenshot it sets the height and leaves the width about 45% of what
you asked for, which silently ships soft images to every retina screen.

Screenshots that are mostly sheet music sometimes come out smaller as PNG than
as JPEG. Try both, keep the smaller file, and update the `<img src>` extension
to match — at the current widths JPEG wins on every one of them.

Then update that `<img>`'s `width` and `height` to the new file's real pixel
size. They are what reserves the space before the image loads, so a stale pair
is a layout shift:

```bash
sips -g pixelWidth -g pixelHeight assets/img/screens/iphone-home.jpg
```

**Notation is the thing to check, and the fix is not here.** A device screen
is drawn about five times smaller on this page than it is on the device, and a
staff line that is 2 px on an iPhone does not survive that. No pixel width
rescues it, because the detail is gone before the downscale. The zoom has to
go up in the app, when the shot is taken.

That is done, per shot, in the walk's own `ScreenshotTests.swift`
(`OMR_EDIT_STATE`'s `scale=`): 1.4 for the editor, 1.6 for review and tempo,
1.7 and 1.8 where a page photo shares the screen, 2.0 for line review. The
comment there explains why they differ — the editor multiplies the staff down
by 0.8 for two panes and 0.62 for an icons-only toolbar, and zooming past
about 1.5 empties the editor rather than filling it. If a new capture looks
soft here, change it there and re-run `make -C notara shots`.

Only portrait captures are used on the site. The gallery sizes every shot by
height, so a landscape iPad shot would come out far wider than the rest of the
strip; `screenshots-raw/` has `-landscape` variants of every screen if that
ever changes.
