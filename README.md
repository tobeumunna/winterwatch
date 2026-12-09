# Winter Watch

Decision support for a fictional Cavan County roads team: which routes to grit tonight, when trucks should leave, and which route should move up a priority next winter. The tool recommends; the Duty Engineer decides.

Live: https://tobeumunna.github.io/winterwatch/

- `index.html`: the whole page (HTML, CSS and JavaScript, served by GitHub Pages). The gritting rules from the Winter Service Plan run in the browser on fresh data every time.
- AI questions go through a Cloudflare Worker relay (shared with River Watch) that holds the Groq key as a secret and only accepts requests from this site, so no key is in this repository or the page. Visitors can optionally add their own key for another provider; it stays in their browser.
- `worker.js`: a stand-alone relay for running Winter Watch with its own Worker and provider instead.

Data: BDAIB Winter Watch pack (`tonight.csv`, `routes.csv`, `plan.md`, `history.csv`). Forecast: [Open-Meteo](https://open-meteo.com/) (CC BY 4.0).

Header photo: "Gritter lorry, Omagh" by Kenneth Allen, [Geograph / Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Gritter_lorry,_Omagh_-_geograph.org.uk_-_6752879.jpg), [CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/).
