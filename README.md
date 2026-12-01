# McBride STEAM Expo – Website Assets

Hosted files for the McBride High School STEAM Expo website (Google Sites). Served with GitHub Pages and embedded into the site, so updating a file here updates the live site.

Live site: https://www.mcbridesteamexpo.com

## What's here

| File / folder | Purpose |
|---|---|
| `banner.html` | One file that draws every page banner (title, subtitle, and the Home banner). |
| `sponsor-tiers.html` | Sponsor tier list with a colored circle for each tier (Sponsors page). Edit the `TIERS` list at the top. |
| `sponsor-wall.html` | Sponsor logo grid (Sponsors page). Add one line per sponsor to the `SPONSORS` list; logos go in `site-images/` as `sponsor-<name>.png`. |
| `logo.png` | School/Expo logo used on the Home banner. |
| `site-images/` | Card images used on the Home, Students, and Volunteers pages. |

## How the banners work

`banner.html` picks the banner from the `page` value in the URL:

```
https://lourdestpajarillo.github.io/mcbride-STEAM-expo/banner.html?page=about
```

Valid values: `home`, `about`, `students`, `rules`, `sign-up`, `research-grants`, `sponsors`, `volunteers`, `organizers`, `judges`, `event-day`, `volunteer-hours`, `newsroom`, `contact`. A missing or unknown value shows the Home banner.

In Google Sites, add each banner with **Insert → Embed → By URL** and paste the matching link. The wavy navy background is a section background image set in Sites; the embed is transparent and sits on top of it.

## Updating a banner

1. Edit the `PAGES` list near the bottom of `banner.html` (title, highlighted letter, subtitle). `highlight` counts letters from 1, skipping spaces.
2. Commit to `main`. GitHub Pages republishes within a minute or two.
3. Reload the page in Sites. No change to the embed is needed.

## Images

Reference images with their Pages URL, for example:

```
https://lourdestpajarillo.github.io/mcbride-STEAM-expo/site-images/students.png
```

Google Sites keeps its own copy of images you upload directly, so re-upload there if you replace a file.

## Brand

- Navy `#0C2252`, royal blue `#1F4FA8`, gold `#F2C52B`
- STEAM tiles: S `#2F6FE0`, T `#23843A`, E `#D4501B`, A `#6A32A0`, M `#B81F2C`
- Fonts: Archivo Black, Graduate, Montserrat (Google Fonts)

## Hosting

GitHub Pages, branch `main`, folder `/ (root)` (Settings → Pages).
