# Data sources

Checked by web search on 2026-12-30. "Verified" means seen in search results, not tested by code.

| Source | What it gives | Status |
|---|---|---|
| **Géorisques inspection reports** (`https://www.georisques.gouv.fr/webappReport/ws/installations/inspection/<id>`) | The core documents: site header (name, references, AIOT code), "Contexte et constats", findings, proposed administrative follow-up, deadline, legal basis. Only the publishable part goes online | Individual report pages verified. **No documented bulk download or API found for the reports.** Example: https://www.georisques.gouv.fr/webappReport/ws/installations/inspection/mEDSYj5fjYOaroTBSecK9FuhNcU4D728 |
| **API Géorisques**, installations classées (https://www.data.gouv.fr/dataservices/api-georisques) | Site register: name, location, regime / Seveso status, site ID. CSV variant exists. Data comes from GUNenv | Official listing verified; endpoints and parameters not checked |
| **ARIA database (BARPI)** (https://www.data.gouv.fr/datasets/analyse-recherche-et-information-sur-les-accidents) | 46k-58.5k industrial accidents / incidents (France + abroad). Severity context, site history | Full base on data.gouv.fr, open licence (format and update schedule not checked). Official search export capped at 500 rows. About ARIA: https://aria.developpement-durable.gouv.fr/the-barpi/the-aria-database/?lang=en |
| **SIRENE** (INSEE company register) | Site → company (SIREN/SIRET) | From memory, not checked |
| **Client assets** | Locations to monitor | Invented, realistic portfolio |

Third-party hint: an Apify actor claims to cover ~137k installations with inspection data via the Géorisques API (https://apify.com/vigilant_jasmine/french-icpe-classified-installations.md). Not official; suggests the reports are reachable at scale.

## Go/no-go check (before committing)

1. Can the list of reports for a site be obtained (from the API or the site page), giving report IDs?
2. Is the report text extractable (HTML/PDF text), or scanned?
3. How many reports exist, and over which years?
4. What crawl rate is acceptable (robots.txt, terms)?
