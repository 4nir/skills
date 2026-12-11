# Working on this library

Everything needed to continue this catalogue lives in the repo. If you are an agent picking this up cold, read this file, then `catalog.tsv`, then `sources.tsv`.

## The files

| File | What it is |
| --- | --- |
| `catalog.tsv` | The source of truth. One row per entry: `area`, `mode`, `key`, `source`, `lic`, `size`, `what`, `when`, `why`. |
| `sources.tsv` | Provenance. One row per repo ever added: `area`, `repo`, `vendored` or `link-only`, `licence`, pinned commit. |
| `INDEX.md` | Generated. Never edit by hand; run `python3 build-index.py`. |
| `LOCAL-CHANGES.md` | Generated. Lists every file whose example credential was replaced. Run `python3 tools/update-local-changes.py`. |
| `build-index.py` | Renders INDEX.md from catalog.tsv. Area titles, section notes and the "pick by task" table live at the top of this script. |
| `sync.sh` | Re-pulls every vendored row at its latest commit. |
| `tools/add-candidate.py` | Verifies, clones and records a batch of candidate repos. |
| `tools/update-local-changes.py` | Redacts credential-shaped strings and rewrites LOCAL-CHANGES.md. |

`catalog.tsv` plus `sources.tsv` is enough to rebuild everything except the copied files themselves, which `sync.sh` fetches from the pinned repos.

## Adding an entry

1. Find a candidate repo. Prefer actively maintained, real skill packs or real collections: a repo of `SKILL.md` files, a curated list, or a directory of specs. Not a framework, not a dead repo, not a duplicate of a table already here.
2. Verify it: repo resolves, licence, size, last push date, and what it actually contains (count `SKILL.md`, look at the skill names). `tools/add-candidate.py` does this.
3. Decide `mode`:
   - `vendored` when the licence allows redistribution (MIT, Apache-2.0, CC0-1.0, BSD-2/3, ISC, Unlicense), the repo is 40 MB or smaller, and it is a pack or a list rather than a running service.
   - `link-only` otherwise, with a short `why`: no licence file, copyleft, too large, or it is a server you install from its own repo.
4. Clone it into the area folder with the script; it prunes files over 2 MB and drops `.git`.
5. Add the `catalog.tsv` row with a real `what` (name the skills, count them) and a `when` that answers "what am I about to do that needs this".
6. Run `python3 tools/update-local-changes.py`, then `python3 build-index.py`.
7. Commit and push. One batch per push, with the batch's contents in the commit message.

## Rules that do not change

- No copies of unlicensed, GPL or AGPL material. Link it and say why in the `why` column.
- No dead repos: anything last pushed before mid-2025 stays out, however popular.
- No duplicate tables. A second list is only worth a row if it curates differently.
- Every row needs a licence and a size. "Unknown" is not an entry.
- Never edit a copied file except through `tools/update-local-changes.py`. That script exists because GitHub refuses pushes containing credential-shaped strings; it replaces the literal with a placeholder and records the file.
- Keep `INDEX.md` generated. If a table needs a new column, change `build-index.py` and rebuild.

## Areas

`general`, `android`, `ios`, `flutter`, `web`, `languages`, `backend`, `databases`, `design`, `testing`, `release-ci`, `apis`, `mcp`, `data-ml`, `security`, `gamedev`, `desktop`. New areas are added by extending the `AREAS` list in `build-index.py` and using the same key in `catalog.tsv`.

## Where to look next

Areas that are still thin: payments, maps and geolocation, media (audio, video, image), auth and identity, email and messaging, devops and infrastructure as code, observability, React Native and Expo, Compose Multiplatform, Figma and design-to-code, Rust and Go web frameworks, and per-domain API collections. The searches that worked are `topic:agent-skills`, `topic:claude-skills`, `"<stack> skills agent in:name,description"`, `topic:mcp-server`, `awesome <domain> in:name,description`, and `topic:public-apis`.
