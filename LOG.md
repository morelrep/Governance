# MOREL Repository Consolidation Log

## Context & Goal

Before proceeding to **Prioridad 1.1 ("Preparar el repositorio")** in [README.md](README.md) (auditing the main repo, adding the 4 essential community files, discussion channels, templates, `CITATION.cff`, etc.), all MOREL-related repositories are being consolidated and organized inside the **`morelrep`** GitHub organization.

---

## 2026-12-18 — Organization Audit & Topic Taxonomy Verification

### Completed
- Adopted a **3-layer GitHub Repository Topic taxonomy** (instead of renaming repos):
  1. **Role (1-2 per repo):** `core`, `collection`, `module`, `script`, `fork`, `meta`
  2. **Lifecycle Stage (1 per repo):** `production`, `development`, `pilot`, `planning`, `legacy`
  3. **Domain / Ecosystem (2–5 per repo):** `cultural-heritage`, `digital-heritage`, `digital-archive`, `digital-humanities`, `glam`, `collections`, `metadata`, `zotero`, `zotero-plugin`, `nodejs`, `open-source`, `governance`
- Applied topics across 17 repositories in `morelrep`.
- Verified live state with `gh repo list morelrep`: **18 repositories total** (14 active, 4 archived).

### Current Snapshot (`morelrep`)

**Active (14)**

| Repository | Visibility | Fork | Language | Topics |
| --- | --- | --- | --- | --- |
| `medios-resistencia` | PUBLIC | Yes (`morel-no-code-generator`) | HTML | *(untagged)* |
| `BibAV` | PUBLIC | Yes | HTML | `collection`, `collections`, `cultural-heritage`, `digital-humanities`, `production` |
| `dariah` | PUBLIC | Yes | HTML | `collection`, `cultural-heritage`, `digital-humanities`, `pilot` |
| `early-books` | PUBLIC | No | HTML | `collection`, `cultural-heritage`, `digital-humanities`, `pilot` |
| `queridogeneral` | PUBLIC | Yes | HTML | `collection`, `cultural-heritage`, `digital-humanities`, `pilot` |
| `morel-no-code-generator-dev` | PUBLIC | Yes | HTML | `core`, `cultural-heritage`, `digital-archive`, `digital-heritage`, `glam`, `production` |
| `morelcoop.github.io` | PUBLIC | No | HTML | `core`, `cultural-heritage`, `digital-archive`, `digital-heritage`, `glam`, `production` |
| `morelrep.github.io` | PUBLIC | No | HTML | `core`, `cultural-heritage`, `digital-archive`, `digital-heritage`, `glam`, `production` |
| `morel-local-generator` | PUBLIC | Yes | HTML | `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `morel-no-code-generator` | PUBLIC | Yes | HTML | `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `about` | PUBLIC | Yes | CSS | `cultural-heritage`, `fork`, `planning` |
| `zotero-viaf-reconciler` | PUBLIC | No | Python | `cultural-heritage`, `metadata`, `production`, `script` |
| `zotero-skin` | PUBLIC | No | — | `digital-humanities`, `module`, `nodejs`, `production`, `zotero`, `zotero-plugin` |
| `store-guides` | PRIVATE | No | — | `governance`, `meta`, `open-source`, `production` |

**Archived (4)**

| Repository | Visibility | Fork | Language | Topics |
| --- | --- | --- | --- | --- |
| `morel-theme-generator` | PUBLIC | No | HTML | `content-management`, `digital-humanities`, `metadata`, `zotero`, `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `morel-theme` | PUBLIC | No | HTML | `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `morel-theme-generator-test` | PUBLIC | Yes | HTML | `core`, `cultural-heritage`, `digital-heritage`, `legacy` |
| `content-creator` | PUBLIC | No | Python | `cultural-heritage`, `digital-heritage`, `legacy`, `module` |

### Findings / Open Items
- **`BibAVe` not found:** Listed in `repos.txt` / handoff, but `morelrep/BibAVe` could not be resolved via GitHub API (organization currently has **18** repos, not 19).
- **1 untagged repo remains in `morelrep`:** `medios-resistencia` (course readings & interventions for *"Medios desde la resistencia"*, semester 1-2026; forked from `morelrep/morel-no-code-generator`).
- **2 active `legacy` repos remain unarchived:** `morel-local-generator` and `morel-no-code-generator`.
- **Extra topics on archived `morel-theme-generator`:** Still includes `content-management`, `digital-humanities`, `metadata`, and `zotero`.
- **Private / missing org repos:** `store-guides` is private; `morelrep/.github` does not exist yet.

---

## 2026-12-18 (Evening) — Transfer of 12 Repositories via `gh api`

### Completed
- Verified `gh auth status` (`febr3s` logged in with scopes: `gist`, `read:org`, `repo`, `workflow`).
- Tested transfer on `febr3s/MOREL-layout` → verified at `morelrep/MOREL-layout` (`PUBLIC`, active).
- Batch-transferred the remaining 11 non-colliding repos via `POST /repos/febr3s/<repo>/transfer` (`new_owner=morelrep`), all exiting `0`:
  - `name_extractor`, `primerosl_scraper`, `Bolivar_scraper`, `description-extractor`, `wa-gbAPI-gatekeeping`, `zotero-uploader`, `wiki-retriever`, `github-automator`, `post_generator`, `BibAV_backup`, `LinkedArt`
- Verified `morelrep` inventory: **31 repositories total** (**27 active**, **4 archived**).

### New Findings
- **`Governance` repository present:** An additional untagged active repo (`Governance`) now appears in `morelrep`, bringing the untagged active count to **14**.
- **`zotero-skin` untouched:** Left `febr3s/zotero-skin` untransferred to avoid colliding with the existing `morelrep/zotero-skin`.

---

## 2026-12-19 — `zotero-skin` Resolution, Topic Tagging & Inventory Update

### Completed
- **Resolved `zotero-skin` collision non-destructively** (token lacks `delete_repo` scope):
  - Inspected both repos: `morelrep/zotero-skin` (pushed `2026-06-03`) only contained `.gitignore`, `LICENSE`, `README.md`; `febr3s/zotero-skin` (pushed `2026-09-17`) contained the actual JavaScript project (`.gitignore`, `README.md`, `plan`, `research`, `zotero-skin`).
  - Renamed `morelrep/zotero-skin` → `morelrep/zotero-skin-old` and archived it (preserving `LICENSE` / old `README.md`).
  - Transferred `febr3s/zotero-skin` → `morelrep/zotero-skin`.
  - Applied the preserved description (`Zotero Custom Layout Plugin for MOREL fields`) and topics (`module`, `production`, `zotero`, `zotero-plugin`, `nodejs`, `digital-humanities`) to `morelrep/zotero-skin`.
- **Applied 3-layer topics to 10 repositories:**
  - `BibAV_backup`: `meta`, `collection`, `production`, `cultural-heritage`, `digital-humanities`, `zotero`
  - `Bolivar_scraper`: `script`, `collection`, `pilot`, `cultural-heritage`, `digital-humanities`, `zotero`
  - `MOREL-layout`: `core`, `legacy`, `cultural-heritage`, `digital-heritage`, `zotero`
  - `description-extractor`: `script`, `pilot`, `zotero`, `zotero-plugin`, `glam`
  - `github-automator`: `module`, `pilot`, `zotero`, `zotero-plugin`, `nodejs`, `glam`
  - `post_generator`: `script`, `pilot`, `cultural-heritage`, `digital-humanities`, `zotero`
  - `primerosl_scraper`: `module`, `collection`, `planning`, `cultural-heritage`, `digital-humanities`
  - `wa-gbAPI-gatekeeping`: `script`, `pilot`, `cultural-heritage`, `digital-humanities`, `zotero`
  - `wiki-retriever`: `script`, `pilot`, `cultural-heritage`, `digital-humanities`, `zotero`
  - `zotero-uploader`: `script`, `pilot`, `cultural-heritage`, `digital-humanities`, `zotero`, `zotero-plugin`
- **`BibAVe` confirmed deleted** (already removed from [repos.txt](repos.txt)).
- **Inspected legacy fork trees** (left unarchived pending confirmation):
  - `morel-local-generator`: fork of already-archived `morel-theme-generator`; `0` forks.
  - `morel-no-code-generator`: fork of already-archived `morel-theme-generator`; `10` direct forks (including `morelrep/BibAV`, `morelrep/dariah`, `morelrep/queridogeneral`).
  - Note: GitHub archiving makes a repo read-only (blocks pushes/issues/PRs to that repo) but does **not** delete or break downstream forks—existing forks remain writable and independent.

### Current Inventory Check (`morelrep`)
- **30 repositories total** (**25 active**, **5 archived**):
  - Archived (5): `morel-theme-generator`, `morel-theme`, `morel-theme-generator-test`, `content-creator`, `zotero-skin-old`.
  - Untagged active (1): `medios-resistencia`.
- **Moved / missing since 2026-12-18 evening:**
  - `name_extractor` is now back at `febr3s/name_extractor`.
  - `LinkedArt` is no longer present under `morelrep` (could not be resolved via GraphQL).

---

## 2026-12-21 — `Governance` Tagged, `medios-resistencia` Transferred & `morel-local-generator` Archived

### Completed
- Tagged `morelrep/Governance` (`PUBLIC`, active) with `governance`, `meta`, `open-source`, `production`.
- Verified `morelrep/medios-resistencia` was detached from the `morel-no-code-generator` fork tree (`isFork: false`, `parent: null`), then transferred it to **`febr3s/medios-resistencia`** (`PUBLIC`, active) via `POST /repos/morelrep/medios-resistencia/transfer`.
- Archived `morelrep/morel-local-generator` (`isArchived: true`, `forkCount: 0`). Left `morelrep/morel-no-code-generator` active (`isArchived: false`, `forkCount: 10`) because it still holds current install instructions.
- Updated topics on `morelrep/zotero-uploader` (`pilot` → `development`) and `morelrep/wiki-retriever` (`pilot` → `planning`, added `collection`).
- Archived `morelrep/early-books` (`isArchived: true`).
- Verified `morelrep` now has **29 repositories total** (**22 active**, **7 archived**) — **0 untagged repositories remain**.

---

## Next Steps

### 1. Transfer 13 Repositories from `febr3s` to `morelrep`

All 13 transfers were executed via `gh api --method POST repos/febr3s/<repo>/transfer -f new_owner=morelrep` (12 on **2026-12-18**, `zotero-skin` on **2026-12-19**).

| Done | Repository | Language | Fork | Description | Transfer URL | Notes |
| :---: | --- | --- | :---: | --- | --- | --- |
| [x] | `MOREL-layout` | HTML | No | MOREL layout | https://github.com/febr3s/MOREL-layout/transfer | Transferred & tagged |
| [x] | `name_extractor` | Python | No | Python script to generate an index of places from a digitized book | https://github.com/febr3s/name_extractor/transfer | Transferred 2026-12-18; currently resolves to `febr3s/name_extractor` |
| [x] | `primerosl_scraper` | HTML | No | A scraper to store records for the digital collection Primeros Libros de las Américas | https://github.com/febr3s/primerosl_scraper/transfer | Transferred & tagged |
| [x] | `Bolivar_scraper` | Python | No | *(none)* | https://github.com/febr3s/Bolivar_scraper/transfer | Transferred & tagged |
| [x] | `description-extractor` | Python | No | *(none)* | https://github.com/febr3s/description-extractor/transfer | Transferred & tagged |
| [x] | `wa-gbAPI-gatekeeping` | Python | No | Working around Google Books API gatekeeping | https://github.com/febr3s/wa-gbAPI-gatekeeping/transfer | Transferred & tagged |
| [x] | `zotero-uploader` | JavaScript | No | Script to upload attachments to Archive.org using Zotero | https://github.com/febr3s/zotero-uploader/transfer | Transferred & tagged |
| [x] | `zotero-skin` | JavaScript | No | Zotero Custom Layout Plugin for MOREL fields | https://github.com/febr3s/zotero-skin/transfer | Transferred & tagged; previous placeholder archived as `morelrep/zotero-skin-old` |
| [x] | `wiki-retriever` | Python | No | *(none)* | https://github.com/febr3s/wiki-retriever/transfer | Transferred & tagged |
| [x] | `github-automator` | JavaScript | No | *(none)* | https://github.com/febr3s/github-automator/transfer | Transferred & tagged |
| [x] | `post_generator` | Python | No | *(none)* | https://github.com/febr3s/post_generator/transfer | Transferred & tagged |
| [x] | `BibAV_backup` | — | No | Automatic backup for the group library behind bibav.org | https://github.com/febr3s/BibAV_backup/transfer | Transferred & tagged |
| [x] | `LinkedArt` | XSLT | Yes | Transforming IMA objects, creators, and exhibitions data to the Linked Art data model. | https://github.com/febr3s/LinkedArt/transfer | Transferred 2026-12-18; no longer present in `morelrep` |

### 2. Apply Topics & Clean Up Organization Inventory
- [x] Resolve the `zotero-skin` collision (`febr3s/zotero-skin` moved to `morelrep/zotero-skin`; old placeholder renamed to `morelrep/zotero-skin-old` and archived — optionally copy `LICENSE` and delete the archived repo in GitHub UI later).
- [x] Apply topics to the 10 specified repos (`BibAV_backup`, `Bolivar_scraper`, `MOREL-layout`, `description-extractor`, `github-automator`, `post_generator`, `primerosl_scraper`, `wa-gbAPI-gatekeeping`, `wiki-retriever`, `zotero-uploader`).
- [x] Apply topics to `morelrep/Governance` (`governance`, `meta`, `open-source`, `production`).
- [x] Transferred detached `morelrep/medios-resistencia` → `febr3s/medios-resistencia`. (**0** untagged repos remain in `morelrep`.)
- [x] Confirm status of `BibAVe` (deleted; removed from [repos.txt](repos.txt)).
- [ ] Update local git remotes as needed (`git remote set-url origin https://github.com/morelrep/<repo>.git`) — *user will handle as needed*.
- [x] Archive `morelrep/morel-local-generator` (`forkCount: 0`).
- [ ] Consolidate install instructions from `morelrep/morel-no-code-generator` (current target of `morelrep.github.io`) into canonical core in development **`morel-no-code-generator-dev`**, then decide on redirecting `morelrep.github.io` and archiving `morel-no-code-generator`.
- [ ] *(Optional)* Review pre-existing extra topics on archived `morel-theme-generator` (`content-management`, `digital-humanities`, `metadata`, `zotero`) — *safe to leave as-is*.

### 3. Org Profile README, Ecosystem Index & Priorities Reorganization (Before Prioridad 1.1)
- [ ] Review and publish bilingual draft [org-profile-README.md](org-profile-README.md) (updated 2026-12-21 with all review comments applied in Spanish & English; comments removed) to `morelrep/.github/profile/README.md`.
- [ ] Follow the reorganized **Prioridad 0** checklist in [README.md](README.md) (upload companion repo for `github-automator`, rename `wa-gbAPI-gatekeeping`, retire `Governance` & `about`, set up Zenodo / `CITATION.cff` / `codemeta.json` soon, and plan the **MkDocs** portal inspired by [GLAM Workbench](https://glam-workbench.net/)).

### 4. Proceed to Prioridad 1.1 ("Preparar el repositorio")
Once the organization is consolidated and tagged, move on to **Prioridad 1** in [README.md](README.md):
- [ ] `0.` Audit the main repository.
- [ ] `1.` Add the 4 essential community files (`LICENSE`, `README.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`).
- [ ] Continue with discussion channels, homepage redesign, issue/PR templates, `good first issue` / no-code tasks, citation metadata (`CITATION.cff`, `codemeta.json`, Zenodo), and discovery portals.

---

## Reference Command

Verify all repositories in `morelrep` split into Active vs. Archived and sorted by topics:

```bash
gh repo list morelrep --limit 100 --json name,isArchived,repositoryTopics --jq '
  def rows($archived):
    [ .[] | select(.isArchived == $archived) ]
    | sort_by([(.repositoryTopics // [])[].name], .name)[]
    | "\(.name)\t[\([(.repositoryTopics // [])[].name] | join(", "))]";
  "=== ACTIVE REPOSITORIES ===",
  rows(false),
  "",
  "=== ARCHIVED REPOSITORIES ===",
  rows(true)
' | column -t -s $'\t'
```
