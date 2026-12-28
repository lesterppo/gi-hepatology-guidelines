# Gastroenterology & Hepatology Guidelines

A standalone, server-free page listing guidelines from 25 gastroenterology
and hepatology societies (ACG, AGA, BSG, EASL, AASLD, ASGE, ESGE, ECCO,
APASL, WGO, EUREOS and others).

**Live page:** https://lesterppo.github.io/gi-hepatology-guidelines/

## How it works

- One self-contained `index.html` — no backend, no build step, no accounts.
- On open it fetches the all-years guideline set once from Europe PMC
  (plus NASPGHAN, INASL and AGA directly from their own society sites —
  AGA's WordPress clinical-guidance index supplements the snapshot and
  cannot replace it), caches the last live data in
  the browser, and then runs topic search, time window, society/type
  filters and sorting locally with zero refetching. Fetching runs four
  societies at a time with one 1,000-record page per society (25 Europe
  PMC requests total) and merges each society in as it arrives; the
  embedded snapshot / cached set is on screen instantly meanwhile.
- If live fetching is blocked (offline, in-app browser, API down), it
  falls back to an embedded snapshot: 1,950 documents (1,242 Europe
  PMC-indexed, refreshed 28 Dec 2026, + 708 society-site-only from the
  21 Dec 2026 society-listing capture, 544 society listings matched to
  indexed records as official links).
- Society queries also search society name/acronym in abstract and
  affiliations (guidance term in title), so joint guidelines that name
  their societies only in the abstract — e.g. the 2026 European
  eosinophilic oesophagitis guidelines (EUREOS/EAACI/ESPGHAN/ESP) —
  are captured, with explicit-attribution precision filters keeping
  secondary literature about guidelines out.
- Topic search understands concepts, not loose words: "hepatitis B"
  (or HBV) does not match autoimmune or acute viral hepatitis;
  abbreviations expand both ways (UC, HCC, IBD, MASLD/NAFLD, GERD,
  C. difficile, EoE…); title matches rank above incidental abstract mentions,
  and non-guideline documents (news, strategy, policy…) rank below
  guidelines. Cards badge legitimate full-text routes where known:
  PMC full text, society-hosted PDF, society listing, DOI.
- Per card: Save (bookmarks kept on this device only), Copy citation and
  Share. A "Saved" toggle and a "Free full text only" filter sit with the
  other filters; the current view is encoded in the URL hash, so a search
  can be shared as a link (Export → Copy link to this view).
- Exports: copy citations, CSV, BibTeX and RIS (EndNote/Zotero) of the
  full filtered set.
- Returning visitors get a "new since your last visit" banner with a
  Show-new filter (device-local only, seeded silently on first visit);
  cached data older than 14 days is labelled stale.

## Data sources

Europe PMC (PubMed + PMC), and the societies' own guideline listings.
Full texts are linked, never copied; paywalls and publisher access
controls are respected — no CAPTCHA solving, no credentials.

## Licence

MIT — see [LICENSE](LICENSE). Guideline metadata and abstracts remain
the property of their respective societies and publishers.

## Credits

Improvements in Dec 2026 were developed in collaboration with Gemini
Task mode, which audited the page as end user and engineer, then read
the code, implemented its own changes in its VM (new-since-last-visit,
merge/search memoisation, cache hardening, ranking and accessibility
fixes) and returned a patch that was reviewed line by line and
deep-tested before publication.
