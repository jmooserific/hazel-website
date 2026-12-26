# hazelpuzzle.com

Three static pages. Plain HTML and CSS, no build step, no JavaScript, and no
request to any other domain except the one Safari makes for the Smart App
Banner. The privacy page claims that, exception included, so it has to keep
being true. Don't add a font host, an analytics snippet, or a CDN link without
rewriting that page first.

Served by GitHub Pages from the repository root. `CNAME` holds the domain;
`.nojekyll` keeps Jekyll out of the way.

## Routes

| Route | File | Used by |
|---|---|---|
| `/` | `index.html` | — |
| `/privacy/` | `privacy/index.html` | App Store Connect, Privacy Policy URL |
| `/support/` | `support/index.html` | App Store Connect, Support URL |

Directory indexes rather than `privacy.html`, so the extensionless URL works on
GitHub Pages, Cloudflare Pages, Netlify and anything else without host-specific
rewrite rules. `/privacy` (no trailing slash) redirects to `/privacy/`; both are
safe to paste into App Store Connect, and neither should move once they're in
there.

Every internal link is relative, so the site works from any mount point — the
domain root, a `user.github.io/repo/` project page, or a local server pointed at
a parent directory. The only absolute URLs are the two Open Graph tags, which
have to be absolute for a crawler to resolve them, and the
App Store link. An outbound link is not a request: nothing is fetched from that
host unless a reader clicks, so the privacy page's claim holds.

## Working on it locally

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000/>. A server rather than `file://`: the routes
are directories, and browsers won't resolve `privacy/` to `privacy/index.html`
over `file://`, so cross-page links break there even though the CSS and images
load fine.

## The landing page

Wordmark, video, App Store badge, a few sentences, then two short recordings of
the app, all flush left on one shared edge. Paragraphs are never centered. It's
short on purpose: the App Store listing carries the detail and the screenshots.
Plenty of visitors are friends on Android who can't install Hazel, though, and
the recordings are there so the page shows them the app. The sentences follow
the listing (`docs/app-store/listing.md` in the app repo), so when that changes,
check them, along with the meta description and the Open Graph tags.

The badge should be on screen without scrolling on a phone and on a laptop.
That is what sets the video's height cap in `assets/site.css`.

## Where the design came from

Nothing here is an invented palette. The tokens in `assets/site.css` are the
shipped app's, and each is commented with its source:

- Colors, rules and the image radius — `docs/design/design_handoff_home_view/README.md`
  and `Joinery/Home/HomeTray.swift` (`TrayPalette`) in the app repo.
- The accent — `AccentColor.colorset`, Marigold `#E8A200`. The app gives it
  one value for both appearances, so the site does too.
- The paper — `Ground.colorset`, the app's table (`#B0A28C` light, `#9A8E7B`
  dark), kept at its own OKLCH hue and moved in lightness: up to L 0.96 for
  `#F9F1E3`, down to L 0.21 for `#1B1812`. The table's own values sit in the
  middle, where no text color reads well on them; a page is mostly text.
- Dark mode's text takes the app's "text on felt" colors.
- The secondary ink tiers are the one place the site overrides the app. On
  the light paper the app's 0.45 is 2.8:1, so `--ink-2` and `--ink-3` are
  raised to 0.70 and 0.62 (6.3:1 and 4.8:1). Every text color on both papers
  clears 4.5:1; keep it that way if either paper moves.

If a token here ever disagrees with the app, the app wins, except where it
would take text below 4.5:1.

The app is called Hazel, but its repo (`../Hazel`) keeps `Joinery` as the
internal name of its targets, module and source folder, so paths into it like
`Joinery/Home/` are correct as written.

## Assets

| File | What it is |
|---|---|
| `assets/og.jpg` | The video's first frame at 1200×630, for link previews. |
| `assets/apple-touch-icon.png`, `assets/favicon.png` | The app icon, exported from `AppIcon.icon` by Icon Composer's `ictool`. See *Regenerating the icon*. |
| *(inline in `index.html`)* | The wordmark, outlined. Same string, face, per-pair kern table and gradient ink as `Joinery/Home/HomeWordmark.swift`. |
| `assets/hazel-header.mp4` | A van Gogh being cut in Freeform by the app's own drawing code, then sliding off the table. A 15.6 s seamless loop, 1920×824, silent. |
| `assets/hazel-header-poster.jpg` | Its first frame: shown while it loads, and in its place with Reduce Motion on. |
| `assets/preview-make.mp4`, `assets/preview-close.mp4` | The two English iPhone previews from the App Store listing, 720×1560, with the app's sound: choosing a painting and watching the cut, and the last five pieces going in. |
| `assets/preview-make-poster.jpg`, `assets/preview-close-poster.jpg` | A frame of each, at 14 s and 11.5 s. |

### Regenerating the icon

The icon's background is a blended image (`AppIcon.icon/Assets/bg.png`) and the
piece has Liquid Glass on it, so there is no SVG version. Both PNGs come from
Icon Composer's own renderer. The `ictool` on the `PATH` is `actool` under
another name. The one that exports is inside Icon Composer:

```bash
ICTOOL="$(xcode-select -p)/../Applications/Icon Composer.app/Contents/Executables/ictool"
"$ICTOOL" ../Hazel/AppIcon.icon --export-image --output-file /tmp/icon.png \
  --platform iOS --rendition Default --width 1024 --height 1024 --scale 1
SRGB='/System/Library/ColorSync/Profiles/sRGB Profile.icc'
sips --matchTo "$SRGB" /tmp/icon.png --out /tmp/icon-srgb.png
sips --matchTo "$SRGB" ../Hazel/AppIcon.icon/Assets/bg.png --out /tmp/bg-srgb.png
magick /tmp/bg-srgb.png /tmp/icon-srgb.png -composite -resize 180x180 -strip assets/apple-touch-icon.png
magick /tmp/icon-srgb.png -resize 32x32 -strip assets/favicon.png
```

The export comes out masked to the squircle with transparent corners. That is
right for the favicon, which a browser draws as it is. The touch icon goes over
`bg.png` first, because iOS applies its own mask and would fill transparent
corners with black. Both are converted from Display P3 to sRGB before `-strip`,
because `-strip` discards the
profile and P3 values read as sRGB look muddy.

### Regenerating the wordmark

`tools/wordmark-export` rebuilds the logotype from the app's kern table. It is
outlines, not live text, for two reasons: the kerning is a *per-pair* table
(the z's open diagonals leave the most air, so `a`→`z` and `z`→`e` close
hardest, while the stem-facing pairs `H`→`a` and `e`→`l` ease), which no single `letter-spacing` can express; and
SF Pro can't be shipped as a webfont, so live text would fall back to Segoe UI
or Roboto off Apple platforms and the SF-tuned kerning would land on the wrong
letterforms.

```bash
swiftc -O tools/wordmark-export/main.swift -o /tmp/wordmark && /tmp/wordmark
```

Paste the output over the `<svg>` inside `<h1 class="wordmark">`, swapping its
`role="img" aria-label="Hazel"` for `aria-hidden="true" focusable="false"`: the
`<h1>` holds the word as visually-hidden text, so the heading still has real
text in it.

It fills with the app's gradient ink, gold at the H to chestnut at the l. The
stops are `var(--wordmark-ink-start)` and `var(--wordmark-ink-end)`, set in
`assets/site.css` from the app's `WordmarkInkStart` and `WordmarkInkEnd`
colorsets — 80% alpha on light, full strength on dark — so a change to the
colors there is an edit to those four values, not a re-run.

Re-run this if `HomeWordmark.kernEm` changes in the app.

### The header video

The same loop as the header on the App Store product page. The app repo renders
it at 3840×1646 with `docs/app-store/make-header.sh`, into
`final/header/hazel-header.mp4` under its output folder. From that file:

```bash
ffmpeg -i hazel-header.mp4 -frames:v 936 -vf "scale=1920:824" -an \
  -c:v libx264 -profile:v high -crf 28 -preset slow -pix_fmt yuv420p \
  -colorspace bt709 -color_primaries bt709 -color_trc bt709 \
  -movflags +faststart assets/hazel-header.mp4
ffmpeg -i assets/hazel-header.mp4 -frames:v 1 -q:v 4 assets/hazel-header-poster.jpg
ffmpeg -i assets/hazel-header.mp4 -frames:v 1 -vf "scale=-2:630,crop=1200:630" -q:v 3 assets/og.jpg
```

`width` and `height` on the `<video>` and the `aspect-ratio` in
`assets/site.css` match the file.

It autoplays, so everyone who visits downloads it: about 5MB. Keep it near
that. It is silent and `muted`, because browsers refuse to autoplay anything
else. The `media` query on its `<source>` keeps it from loading with Reduce
Motion on, and `controls` lets anyone pause it, both without a script. On a
phone it is cropped to 4:3 in CSS, because the full frame at that width is a
strip.

MP4 only: every browser plays H.264. Self-hosted, no player library and no
script, or the privacy page stops being true.

### The iPhone previews

The App Store previews, 886×1920 as uploaded, scaled down. In the listing's
preview folder `iphone-1.mp4` is `close` and `iphone-2.mp4` is `make`; the page
runs them the other way round, since making a puzzle comes first. For `make`
(`close` is the same, with its poster at 11.5):

```bash
ffmpeg -i iphone-2.mp4 -vf scale=720:1560,setsar=1 -c:v libx264 -profile:v high \
  -crf 24 -preset slow -pix_fmt yuv420p -c:a copy -movflags +faststart assets/preview-make.mp4
ffmpeg -ss 14 -i iphone-2.mp4 -frames:v 1 -vf scale=720:1560 -q:v 4 assets/preview-make-poster.jpg
```

They carry sound and play only when asked, and `preload="none"` means a visit
fetches just the posters. On a phone they sit in a CSS scroll-snap row; there is
no carousel script.

## The App Store link

It appears once, under the video. It is Apple's "Download on the App Store"
badge, as supplied by Apple
Marketing Tools (toolbox.marketingtools.apple.com): `assets/app-store-black.svg`
on light and `assets/app-store-white.svg` on dark, switched by a `<picture>`
media query. Apple's rules are to use it unmodified, at least 40px tall, with a
quarter of its height in clear space around it. It's drawn at 56px with 14px of
padding. If a second badge ever appears on the page, neither of them is the
action any more.

All three pages also carry a Smart App Banner
(`<meta name="apple-itunes-app" content="app-id=6802787791">`). The page doesn't
fetch anything for it, but Safari on iOS and iPadOS asks Apple for the app's
name, icon and rating to draw it. That's the one request to another domain, and
the privacy page's "This website" section says so. Remove the tag and that
sentence together, or neither.

## Things this site deliberately doesn't have

No newsletter, no roadmap, no "coming soon", no press kit, no analytics, and no
cookie banner (there are no cookies to consent to).
