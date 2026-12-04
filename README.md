# ResearchMatch with ORCID

**Finds new research collaborators aligned with any ORCID profile, using topic-vector cosine similarity over OpenAlex data and excluding existing co-authors**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Live app](https://img.shields.io/badge/Live-researchmatch--chi.vercel.app-2ea44f)](https://researchmatch-chi.vercel.app)

## What this is

A browser tool: you enter an ORCID iD, and the app returns a ranked list of researchers whose OpenAlex topic profile is close to that person and who are not already co-authors on works indexed by OpenAlex. Filters (after the search) let you restrict the list by region, topic focus and minimum h-index (any, 5+, 10+, 20+ or 40+).

Live app: [researchmatch-chi.vercel.app](https://researchmatch-chi.vercel.app)

The "Try an example" link runs the author's ORCID iD (`0000-0003-2548-1237`).

## Method

Implemented in `index.html` (client) and `api/openalex/[...path].js` (Vercel proxy to `https://api.openalex.org`).

1. **Resolve the profile.** The ORCID iD is checked against the pattern `0000-0000-0000-000X`. The app queries OpenAlex `GET /authors?filter=orcid:…` and uses the first result. The current employer is also requested from the public ORCID API (`/employments`). Email addresses are never requested or shown.
2. **Exclude existing co-authors.** Up to 100 of the author's OpenAlex works (`per_page=100`, one page, `select=authorships`) are read; every co-author id on those works, and the author herself, is excluded.
3. **Build a candidate pool.** All of the author's OpenAlex research topics are used. OpenAlex `GET /authors` is filtered by `topics.id` (those topic ids, combined with `|`), sorted by `cited_by_count` descending, `per_page=200`, three pages — a pool of up to 600 authors.
4. **Score.** Each author's topics are turned into a weight vector (`topic id → count`). Similarity is cosine similarity between those vectors. Scores are stored as a percentage (`round(sim × 100)`). Authors with score 0 are dropped; the top 48 remain.
5. **Refine display.** For candidates that have an ORCID iD, the app requests the current institution from ORCID (six requests at a time). Affiliation prefers the ORCID employer when present; otherwise it uses the OpenAlex affiliation with the most publication years, then the most recent (the code comments this as a workaround for OpenAlex disambiguation quirks).

## Data sources

- [OpenAlex](https://openalex.org) (authors, works, topics, citation counts, h-index)
- [ORCID](https://orcid.org) public API v3.0 (employment)

OpenAlex is reached only through the serverless proxy, so an API key can sit in the Vercel environment variable `OPENALEX_API_KEY` and never in the browser. Without a key the proxy still works, subject to OpenAlex's free allowance per IP (the repo note says 100 credits/day). Responses are cached by the proxy (`s-maxage=3600`, `stale-while-revalidate=86400`).

## How to run

This is a Vercel project: a static `index.html` plus one serverless function under `api/`.

1. Place `index.html` and the whole `api/` folder at the repository root (they already are).
2. Create a free OpenAlex key at [openalex.org/settings/api](https://openalex.org/settings/api).
3. In the Vercel project, set `OPENALEX_API_KEY` for Production and Preview, then redeploy.

`README-proxy.txt` in the repository has the same steps. There is no `vercel.json` in the repo; Vercel should detect the `/api` function from the file path. A local static server alone is not enough, because the browser calls `/api/openalex`.

For local development use the Vercel CLI (`npx vercel dev`), which serves both `index.html` and the `/api` function.

## Limitations

- Co-authors are taken from at most 100 OpenAlex works, so older or very large publication lists may be incomplete; people already co-authors only on further works can still appear.
- The candidate pool is at most 600 authors, drawn from OpenAlex's most-cited authors in the profile's topics, not an exhaustive search of the topic.
- At most 48 matches are shown.
- Profiles with no OpenAlex author, or with no indexed topics, cannot be matched.
- The app does not display or store email addresses, including those a researcher has made public on ORCID; institution names can be stale or missing.
- OpenAlex rate limits (HTTP 429) and a missing or invalid API key (HTTP 401/403) are handled with an on-page message, but will interrupt a search.
- This is a topical-similarity helper, not a claim that two people should work together.

## How to cite

Metadata in [`CITATION.cff`](CITATION.cff). The live app does not yet display a citation line.

Cunha, D. R. (2026). ResearchMatch with ORCID: collaborator finder using OpenAlex topic similarity. https://researchmatch-chi.vercel.app

## Licence

[MIT](LICENSE) © 2026 Darliane Ribeiro Cunha. OpenAlex and ORCID data remain under their own terms.
