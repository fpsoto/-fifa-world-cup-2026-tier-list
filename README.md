# FIFA World Cup 2026 — Tier List

An interactive drag-and-drop tier list maker for all 48 nations competing at the FIFA World Cup 2026.

![Tier List Preview](https://flagcdn.com/w80/us.png)

## Features

- Drag and drop all 48 qualified nations into S / A / B / C / D / F tiers
- Filter teams by confederation (UEFA, CONMEBOL, CONCACAF, CAF, AFC, OFC)
- National flags sourced automatically for every team
- Export your tier list as a PNG image
- No install, no build step — just open `index.html` in any browser

## Usage

Clone the repo and open `index.html` directly in your browser:

```bash
git clone https://github.com/fmaster-ic/fifa-world-cup-2026-tier-list.git
cd fifa-world-cup-2026-tier-list
start index.html
```

Or serve it locally:

```bash
python -m http.server
# open http://localhost:8000
```

## Teams included

| Confederation | Slots | Nations |
|---|---|---|
| UEFA | 16 | Spain, Germany, France, England, Portugal, Netherlands, Italy, Belgium, Croatia, Serbia, Turkey, Denmark, Austria, Switzerland, Scotland, Poland |
| CAF | 9 | Morocco, Senegal, Nigeria, Cameroon, Egypt, South Africa, Ivory Coast, Mali, Tunisia |
| AFC | 8 | Japan, South Korea, Saudi Arabia, Iran, Australia, Iraq, Jordan, Uzbekistan |
| CONCACAF | 6 | United States, Canada, Mexico, Panama, Honduras, Costa Rica |
| CONMEBOL | 6 | Argentina, Brazil, Uruguay, Colombia, Ecuador, Venezuela |
| OFC | 1 | New Zealand |
| Intercontinental playoff | 2 | Indonesia, Ukraine |

## Tech

Single-file HTML app — no frameworks, no build tools. Uses the [Flag CDN](https://flagcdn.com) for flag images and [html2canvas](https://html2canvas.hertzen.com) for PNG export.
