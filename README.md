# Pickin' On The Dead

One-page site for pickinonthedead.net. Static HTML on GitHub Pages, no build step.

- `index.html`: the whole page.
- `img/`: web-sized photos (JPG plus WebP).
- `CNAME`: custom domain for GitHub Pages.

Tour dates come from the "POTD Tour Dates" Google Sheet (Shows tab: Date, Venue, Location, Ticket Link, Note). The page reads the sheet's Publish to web CSV link, set in `SHEET_CSV_URL` near the bottom of `index.html`. Past shows hide automatically.
