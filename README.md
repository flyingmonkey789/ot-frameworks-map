# OT/ICS Cybersecurity Frameworks Map

An interactive globe of the laws, regulations, directives and frameworks that govern OT and industrial control system security in 197 countries.

Live site: https://flyingmonkey789.github.io/ot-frameworks-map/

## How it works

The whole site is `index.html`, with no build step. Open it in a browser to preview changes. The globe loads d3, topojson-client and datamaps from jsDelivr, so it needs an internet connection.

To edit an entry, find the country's three-letter code in `index.html`. Each entry has these fields:

| Field | Meaning |
| --- | --- |
| `n` | Title |
| `k` | Status: `M` mandatory, `P` phasing in, `X` proposed, `V` voluntary |
| `s` | Who it applies to |
| `d` | Description |
| `u` | Link to the source document |

## Sources

Country research draws on the [Cybersecurity Database](https://www.cybersecuritydatabase.org/en/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), summaries rewritten) and the [UNIDIR Cyber Policy Portal](https://cyberpolicyportal.unidir.org/).

Last reviewed in December 2026. Check the official text before relying on any entry.

Maintained by [Kamden Schewitz](https://www.linkedin.com/in/kschewitz).
