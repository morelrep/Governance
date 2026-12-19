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

## Next Steps

### 1. Transfer 13 Repositories from `febr3s` to `morelrep`

12 of 13 repositories were transferred on **2026-12-18** via `gh api --method POST repos/febr3s/<repo>/transfer -f new_owner=morelrep`. Only `zotero-skin` remains under `febr3s` pending collision resolution.

| Done | Repository | Language | Fork | Description | Transfer URL | Notes |
| :---: | --- | --- | :---: | --- | --- | --- |
| [x] | `MOREL-layout` | HTML | No | MOREL layout | https://github.com/febr3s/MOREL-layout/transfer | Transferred via `gh api` |
| [x] | `name_extractor` | Python | No | Python script to generate an index of places from a digitized book | https://github.com/febr3s/name_extractor/transfer | Transferred via `gh api` |
| [x] | `primerosl_scraper` | HTML | No | A scraper to store records for the digital collection Primeros Libros de las Américas | https://github.com/febr3s/primerosl_scraper/transfer | Transferred via `gh api` |
| [x] | `Bolivar_scraper` | Python | No | *(none)* | https://github.com/febr3s/Bolivar_scraper/transfer | Transferred via `gh api` |
| [x] | `description-extractor` | Python | No | *(none)* | https://github.com/febr3s/description-extractor/transfer | Transferred via `gh api` |
| [x] | `wa-gbAPI-gatekeeping` | Python | No | Working around Google Books API gatekeeping | https://github.com/febr3s/wa-gbAPI-gatekeeping/transfer | Transferred via `gh api` |
| [x] | `zotero-uploader` | JavaScript | No | Script to upload attachments to Archive.org using Zotero | https://github.com/febr3s/zotero-uploader/transfer | Transferred via `gh api` |
| [ ] | `zotero-skin` | JavaScript | No | *(none)* | https://github.com/febr3s/zotero-skin/transfer | **Name collision:** `morelrep/zotero-skin` already exists (`lang=-`, already tagged). Compare and resolve before transferring. |
| [x] | `wiki-retriever` | Python | No | *(none)* | https://github.com/febr3s/wiki-retriever/transfer | Transferred via `gh api` |
| [x] | `github-automator` | JavaScript | No | *(none)* | https://github.com/febr3s/github-automator/transfer | Transferred via `gh api` |
| [x] | `post_generator` | Python | No | *(none)* | https://github.com/febr3s/post_generator/transfer | Transferred via `gh api` |
| [x] | `BibAV_backup` | — | No | Automatic backup for the group library behind bibav.org | https://github.com/febr3s/BibAV_backup/transfer | Transferred via `gh api` |
| [x] | `LinkedArt` | XSLT | Yes | Transforming IMA objects, creators, and exhibitions data to the Linked Art data model. | https://github.com/febr3s/LinkedArt/transfer | Transferred via `gh api` |

### 2. Apply Topics & Clean Up Organization Inventory
- [ ] Resolve the `zotero-skin` collision (`febr3s/zotero-skin` vs. `morelrep/zotero-skin`) and transfer/consolidate as appropriate. <!-- febr3s/zotero-skin is the correct repo, use that -->
- [ ] Decide on and apply topics for all **14** currently untagged active repos: `medios-resistencia`, `Governance`, and the 12 newly transferred repositories (`BibAV_backup`, `Bolivar_scraper`, `LinkedArt`, `MOREL-layout`, `description-extractor`, `github-automator`, `name_extractor`, `post_generator`, `primerosl_scraper`, `wa-gbAPI-gatekeeping`, `wiki-retriever`, `zotero-uploader`) using the 3-layer taxonomy (`role`, `lifecycle`, `domain`). <!-- Answered in the prompt -->
- [ ] Confirm status of `BibAVe` (deleted, renamed, or moved elsewhere) and update [repos.txt](repos.txt) accordingly. <!-- Deleted -->
- [ ] Update local git remotes (`git remote set-url origin https://github.com/morelrep/<repo>.git`) for any transferred repos cloned locally. <!-- I'll do it as needed -->
- [ ] Archive remaining active `legacy` repos (`morel-local-generator`, `morel-no-code-generator`) if ready.<!-- To my understanding, archiving them affects the fork tree to which they belong -->
- [ ] Optionally remove the 4 extra topics on archived `morel-theme-generator`. <!-- What? -->
- [ ] Optionally create `morelrep/.github/profile/README.md` with an overview table of the consolidated organization (deciding whether to omit private `store-guides`). <!-- Awesome, but later -->

### 3. Proceed to Prioridad 1.1 ("Preparar el repositorio")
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
