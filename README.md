# PEAKT0P GitHub Pages homepage

Static landing page for https://peakt0p.github.io/

## Files
- `index.html` — responsive landing page (English/Russian).
- No build system or external dependencies required.

## Automatic release display
The page requests:
`https://api.github.com/repos/PEAKT0P/MD-UV390-firmware/releases?per_page=30`

It selects the newest published pre-release (fallback: newest published release), displays the tag, date, attached asset links and a short hash parsed from the tag when present. New releases appear on page visits without rebuilding GitHub Pages.

The page does not require a GitHub token. The public API has an unauthenticated rate limit; the page falls back to the Releases page if the API is unavailable.

## Deploy
Copy `index.html` to the root of the `PEAKT0P/PEAKT0P.github.io` repository and publish from `main` / root using GitHub Pages.
