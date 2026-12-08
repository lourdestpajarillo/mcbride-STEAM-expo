# McBride STEAM Expo – Website Assets

Hosted files for the McBride High School STEAM Expo website (Google Sites). Served with GitHub Pages and embedded into the site, so updating a file here updates the live site.

Live site: https://www.mcbridesteamexpo.com

## Web address for these files

These files are served at **https://assets.mcbridesteamexpo.com** (a custom domain for GitHub Pages). Use that address for every embed and image on the site.

- DNS: a CNAME record at Porkbun, `assets` → `lourdestpajarillo.github.io`.
- GitHub: Settings → Pages → Custom domain is `assets.mcbridesteamexpo.com`, with Enforce HTTPS on. The `CNAME` file in this repo holds the same value; don't delete it.
- The old `lourdestpajarillo.github.io/mcbride-STEAM-expo/...` links forward to the new address.

**When handing the site off:** transfer this repo to the new owner's GitHub account, then change the Porkbun CNAME to point at `<new-owner>.github.io` and re-enter the custom domain in the repo's Pages settings. The links on the site don't need to change.

## What's here

| File / folder | Purpose |
|---|---|
| `banner.html` | One file that draws every page banner (title, subtitle, and the Home banner). |
| `promo.html` / `promo.mp4` | Promo video player (Home page). Replace `promo.mp4` with a new video of the same name to update it; the thumbnail is `site-images/promo-poster.jpg`. Plays inline on phones, unlike a Drive embed. |
| `sponsor-tiers.html` | Sponsor tier list with a colored circle for each tier (Sponsors page). Edit the `TIERS` list at the top. |
| `sponsor-wall.html` | Sponsor logo grid (Sponsors page). Add one line per sponsor to the `SPONSORS` list; logos go in `site-images/` as `sponsor-<name>.png`. |
| `CNAME` | Custom domain for GitHub Pages (`assets.mcbridesteamexpo.com`). Don't edit or delete. |
| `logo.png` | School/Expo logo used on the Home banner. |
| `site-images/` | Card images used on the Home, Students, and Volunteers pages, plus sponsor logos (`sponsor-<name>.png`) used by `sponsor-wall.html` `instagram-qr.png` (Instagram follow QR code on the Contact page), and `form-banner.png` (header image for the Google Forms, showing April 16, 2027). |

## How the banners work

`banner.html` picks the banner from the `page` value in the URL:

```
https://assets.mcbridesteamexpo.com/banner.html?page=about
```

Valid values: `home`, `about`, `students`, `rules`, `sign-up`, `research-grants`, `sponsors`, `volunteers`, `organizers`, `judges`, `event-day`, `volunteer-hours`, `newsroom`, `contact`. A missing or unknown value shows the Home banner.

In Google Sites, add each banner with **Insert → Embed → By URL** and paste the matching link. The wavy navy background is a section background image set in Sites; the embed is transparent and sits on top of it.

## Updating a banner

1. Edit the `PAGES` list near the top of `banner.html` (title, highlighted letter, subtitle). `highlight` counts letters from 1, skipping spaces.
2. Commit to `main`. GitHub Pages republishes within a minute or two.
3. Reload the page in Sites. No change to the embed is needed.

## Sponsors page embeds

Both are added in Google Sites with **Insert → Embed → By URL**:

```
https://assets.mcbridesteamexpo.com/sponsor-tiers.html
https://assets.mcbridesteamexpo.com/sponsor-wall.html
```

### Sponsor tiers (`sponsor-tiers.html`)

- Edit the `TIERS` list at the top. Each line is `[name, description, circle fill color, circle border color]`.
- Desktop shows the tier name above its description; phones show them on one line to save space.
- Google Sites keeps an embed box at the same shape (width to height) on every screen, so the box grows on wide screens and shrinks on phones. If the list is taller than the box, it shrinks itself to fit instead of being cut off. If you add tiers or longer descriptions, make the embed box taller in Sites.

### Sponsor wall (`sponsor-wall.html`)

- Add one line per sponsor to the `SPONSORS` list: `[name, logo file, tile, website link]`.
- Put the logo in `site-images/` as `sponsor-<name>.png` (transparent PNG works best).
- `tile`: `'dark'` (navy tile) for white logos, `'light'` (white tile) for dark or color logos.
- The website link opens in a new tab; use `''` for no link.
- Logos are centered and wrap into rows as more sponsors are added. Make the embed box taller in Sites when a new row is needed.

After a change, commit to `main`. GitHub Pages can take a few minutes to update, and browsers may show the old version for up to about 10 minutes.

## Images

Reference images with their Pages URL, for example:

```
https://assets.mcbridesteamexpo.com/site-images/students.png
```

Google Sites keeps its own copy of images you upload directly, so re-upload there if you replace a file.

## Brand

- Navy `#0C2252`, royal blue `#1F4FA8`, gold `#F2C52B`
- STEAM tiles: S `#2F6FE0`, T `#23843A`, E `#D4501B`, A `#6A32A0`, M `#B81F2C`
- Fonts: Archivo Black, Graduate, Montserrat (Google Fonts)

## Hosting

GitHub Pages, branch `main`, folder `/ (root)` (Settings → Pages).
