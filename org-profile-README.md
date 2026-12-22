# MOREL

**Mobile, Open, Resilient Electronic Libraries**

**Español** · [Read in English ↓](#english-version)

---

**MOREL** es una caja de herramientas y proyectos para crear bibliotecas electrónicas móviles, abiertas y resilientes. Sus herramientas se nuclean alrededor del generador de sitios web [**MOREL-constructor**](https://morelrep.github.io), que convierte una colección de **Zotero** en un sitio navegable con listas dinámicas.

- **Filosofía técnica:** basado en principios de [*minimal computing*](https://www.proquest.com/openview/606afbf1ceb147dc0c1d83a1fdf970d9/1?pq-origsite=gscholar&cbl=5124193), interoperabilidad y datos abiertos enlazados, el ecosistema se propone articular web semántica, grafos de conocimiento y preservación digital distribuida sin depender de infraestructuras pesadas ni cajas negras.
- **Horizonte político:** busca contribuir a superar la brecha digital, recuperar el patrimonio común de las plataformas privativas y del *gatekeeping* gremial, y asegurar que —en un mundo donde el acceso al conocimiento estará cada vez más mediado por modelos de lenguaje— la cultura latinoamericana tenga una presencia sustancial en los catálogos de autoridades y otras fuentes legibles por los portales de facto del *general intellect*.

```mermaid
flowchart LR
    S["Scraping y recuperación\n(Wikidata, Google Books, catálogos)"] --> Z["Zotero\n(colección y metadatos)"]
    Z --> E["Extensiones y scripts\n(reconciliación, respaldo)"]
    E --> C["MOREL-constructor\n(núcleo)"]
    C --> B["Colección digital\n(sitio estático navegable)"]
```

## Empieza aquí

| Si buscas... | Punto de entrada |
| :--- | :--- |
| **Publicar una colección desde Zotero** | [`morel-no-code-generator-dev`](https://github.com/morelrep/morel-no-code-generator-dev) *(núcleo canónico en construcción)* · versión vigente con guía de instalación en [`morel-no-code-generator`](https://github.com/morelrep/morel-no-code-generator) (adonde redirige actualmente [`morelrep.github.io`](https://github.com/morelrep/morelrep.github.io)) |
| **Explorar bibliotecas creadas con MOREL** | **[bibav.org](https://bibav.org)** ([`BibAV`](https://github.com/morelrep/BibAV)) · **[blawit.org](https://blawit.org)** ([`BLAWiT`](https://blawit.org))· **[morel.la](https://morel.la)** ([`morelcoop.github.io`](https://github.com/morelrep/morelcoop.github.io)) |
| **Extender Zotero o reconciliar metadatos** | [`zotero-viaf-reconciler`](https://github.com/morelrep/zotero-viaf-reconciler) *(en producción)* · en desarrollo: [`zotero-skin`](https://github.com/morelrep/zotero-skin), [`zotero-uploader`](https://github.com/morelrep/zotero-uploader), [`github-automator`](https://github.com/morelrep/github-automator) |
| **Conocer la gobernanza o contribuir** | [Contribuir, gobernanza y citar ↓](#contribuir-gobernanza-y-citar) |

## Ecosistema MOREL

> Próximamente este índice se ampliará hacia un portal documental completo construido con **MkDocs** (inspirado en [GLAM Workbench](https://glam-workbench.net/)).

### Núcleo (`core`)

| Repositorio | Estado | Descripción |
| :--- | :--- | :--- |
| [`morel-no-code-generator-dev`](https://github.com/morelrep/morel-no-code-generator-dev) | `production` | **Núcleo canónico en construcción:** evolución activa del generador de bibliotecas MOREL (*Mobile Open Resilient Electronic Libraries*). |
| [`morelrep.github.io`](https://github.com/morelrep/morelrep.github.io) | `production` | Dominio índice de MOREL; actualmente redirige a `morel-no-code-generator`. |
| [`morel-no-code-generator`](https://github.com/morelrep/morel-no-code-generator) | `legacy` | Versión vigente con instrucciones de instalación (el destino actual de `morelrep.github.io`). |
| [`morelcoop.github.io`](https://github.com/morelrep/morelcoop.github.io) | `production` | Sitio actual de **[morel.la](https://morel.la)**: versión temprana y rudimentaria de MOREL; a futuro consolidará todos los archivos construidos con la plataforma. |
| [`MOREL-layout`](https://github.com/morelrep/MOREL-layout) | `legacy` | Plantilla / *layout* de referencia para sitios MOREL. |

### Extensiones y módulos (`module`)

| Repositorio | Estado | Descripción |
| :--- | :--- | :--- |
| [`zotero-skin`](https://github.com/morelrep/zotero-skin) | `development` | Plugin en desarrollo de diseño personalizado de Zotero para campos de MOREL. |
| [`github-automator`](https://github.com/morelrep/github-automator) | `pilot` | Núcleo de plugin en construcción para automatizar la generación de sitios MOREL a partir de Zotero. |

### Scripts, scrapers y reconciliación de datos (`script`)

| Repositorio | Estado | Rol | Descripción |
| :--- | :--- | :--- | :--- |
| [`zotero-viaf-reconciler`](https://github.com/morelrep/zotero-viaf-reconciler) | `production` | `script` | Reconciliación de metadatos de Zotero con catálogos de autoridades (VIAF). |
| [`wa-gbAPI-gatekeeping`](https://github.com/morelrep/wa-gbAPI-gatekeeping) | `pilot` | `script` | Toolkit en Python que consulta autores en Wikidata según la ley de dominio público de un país, busca sus obras en la API de Google Books, filtra únicamente los PDF descargables y exporta CSV listo para Zotero y MOREL. |
| [`primerosl_scraper`](https://github.com/morelrep/primerosl_scraper) | `planning` | `script` + `collection` | Scraper en Python que extrae más de 23 campos de metadatos desde páginas HTML guardadas de *Primeros Libros de las Américas* ([primeroslibros.org](https://primeroslibros.org)) y los exporta a CSV. |
| [`Bolivar_scraper`](https://github.com/morelrep/Bolivar_scraper) | `pilot` | `script` + `collection` | Script de recopilación de registros documentales asociados al corpus de Bolívar. |
| [`wiki-retriever`](https://github.com/morelrep/wiki-retriever) | `planning` | `script` + `collection` | Recuperación automatizada de datos desde Wikimedia / Wikidata *(dependiente de una colección)*. |
| [`description-extractor`](https://github.com/morelrep/description-extractor) | `pilot` | `script` | Extracción de descripciones bibliográficas para colecciones GLAM / Zotero. |
| [`zotero-uploader`](https://github.com/morelrep/zotero-uploader) | `development` | `script` | Script en desarrollo para subir adjuntos a Archive.org desde Zotero. |
| [`post_generator`](https://github.com/morelrep/post_generator) | `pilot` | `script` | Generador automatizado de clips de video cortos para redes sociales (Instagram/Twitter) a partir de extractos en un CSV de Zotero (*Abstract Note*) con ImageMagick y ffmpeg; programa ciclos de 91 días y envía entregas vía bot de Telegram. |

### Colecciones digitales (`collection`)

> **Publicadas con MOREL:** **[bibav.org](https://bibav.org)** (`BibAV`), **[blawit.org](https://blawit.org)** y **[morel.la](https://morel.la)** (`morelcoop.github.io`). Los demás repositorios listados abajo están en etapa piloto o de planificación.

| Repositorio | Estado | Rol | Descripción |
| :--- | :--- | :--- | :--- |
| [`BibAV`](https://github.com/morelrep/BibAV) | `production` | `collection` | **Biblioteca Abierta Venezolana** — [bibav.org](https://bibav.org). |
| [`queridogeneral`](https://github.com/morelrep/queridogeneral) | `pilot` | `collection` | *Las más bellas cartas de amor de Bolívar a Santander* (en desarrollo / piloto). |
| [`dariah`](https://github.com/morelrep/dariah) | `pilot` | `collection` | Sitio de demostración de MOREL (preparado para DARIAH) para probar la publicación de colecciones desde Zotero con navegación por filtros dinámicos y búsqueda. |
| [`BibAV_backup`](https://github.com/morelrep/BibAV_backup) | `production` | `meta` + `collection` | Respaldo automático de la biblioteca de grupo de Zotero detrás de [bibav.org](https://bibav.org) *(dependiente de la colección, no es una colección en sí misma)*. |

<details>
<summary><strong>Archivo histórico y repositorios en proceso de retiro (7 archivados, 2 por eliminar)</strong></summary>

| Repositorio | Estado | Etiquetas | Nota |
| :--- | :--- | :--- | :--- |
| [`early-books`](https://github.com/morelrep/early-books) | archivado | `collection`, `pilot` | Interfaz piloto de *Early Books of the Americas / Primeros libros de las Américas* (basada en `morel-theme`). |
| [`morel-local-generator`](https://github.com/morelrep/morel-local-generator) | archivado | `core`, `legacy` | Versión local previa del generador de sitios MOREL. |
| [`morel-theme-generator`](https://github.com/morelrep/morel-theme-generator) | archivado | `core`, `legacy` | Versión previa del generador basada en tema Jekyll. |
| [`morel-theme-generator-test`](https://github.com/morelrep/morel-theme-generator-test) | archivado | `core`, `legacy` | Entorno de pruebas de `morel-theme-generator`. |
| [`morel-theme`](https://github.com/morelrep/morel-theme) | archivado | `core`, `legacy` | Tema Jekyll previo de MOREL. |
| [`content-creator`](https://github.com/morelrep/content-creator) | archivado | `module`, `legacy` | Módulo previo de generación de contenido para MOREL. |
| [`zotero-skin-old`](https://github.com/morelrep/zotero-skin-old) | archivado | `module`, `production` | Placeholder previo de `zotero-skin` (conserva `LICENSE` y `README.md` originales). |
| [`Governance`](https://github.com/morelrep/Governance) | por eliminar | `meta`, `production` | Gobernanza consolidada en [Contribuir, gobernanza y citar](#contribuir-gobernanza-y-citar). |
| [`about`](https://github.com/morelrep/about) | por eliminar | `fork`, `planning` | *Fork* de tema Jekyll en desuso. |

</details>

## Cómo navegar la organización (taxonomía de 3 capas)

En lugar de renombrar repositorios, `morelrep` los organiza con **GitHub Topics** en tres capas:

1. **Rol (1–2 por repo):** [`core`](https://github.com/orgs/morelrep/repositories?q=topic%3Acore) · [`collection`](https://github.com/orgs/morelrep/repositories?q=topic%3Acollection) · [`module`](https://github.com/orgs/morelrep/repositories?q=topic%3Amodule) · [`script`](https://github.com/orgs/morelrep/repositories?q=topic%3Ascript) · [`meta`](https://github.com/orgs/morelrep/repositories?q=topic%3Ameta) · [`fork`](https://github.com/orgs/morelrep/repositories?q=topic%3Afork)
   - **Nota sobre `collection` combinada con otro rol:** cuando `collection` aparece **sola**, el repositorio *es* una colección digital (`BibAV`, `queridogeneral`, `dariah`). Cuando se **combina con otro rol** (`meta` + `collection` en `BibAV_backup`, o `script` + `collection` en `Bolivar_scraper`, `primerosl_scraper` y `wiki-retriever`), indica que la herramienta o el respaldo **depende de una colección específica**, pero no constituye una colección en sí mismo.
2. **Ciclo de vida:** [`production`](https://github.com/orgs/morelrep/repositories?q=topic%3Aproduction) · [`development`](https://github.com/orgs/morelrep/repositories?q=topic%3Adevelopment) · [`pilot`](https://github.com/orgs/morelrep/repositories?q=topic%3Apilot) · [`planning`](https://github.com/orgs/morelrep/repositories?q=topic%3Aplanning) · [`legacy`](https://github.com/orgs/morelrep/repositories?q=topic%3Alegacy)
3. **Dominio / ecosistema:** [`cultural-heritage`](https://github.com/orgs/morelrep/repositories?q=topic%3Acultural-heritage) · [`digital-heritage`](https://github.com/orgs/morelrep/repositories?q=topic%3Adigital-heritage) · [`digital-humanities`](https://github.com/orgs/morelrep/repositories?q=topic%3Adigital-humanities) · [`digital-archive`](https://github.com/orgs/morelrep/repositories?q=topic%3Adigital-archive) · [`glam`](https://github.com/orgs/morelrep/repositories?q=topic%3Aglam) · [`metadata`](https://github.com/orgs/morelrep/repositories?q=topic%3Ametadata) · [`zotero`](https://github.com/orgs/morelrep/repositories?q=topic%3Azotero) · [`zotero-plugin`](https://github.com/orgs/morelrep/repositories?q=topic%3Azotero-plugin) · [`nodejs`](https://github.com/orgs/morelrep/repositories?q=topic%3Anodejs)

## Contribuir, gobernanza y citar

Esta sección centraliza la gobernanza de `morelrep` *(reemplazando al repositorio `Governance`, que será retirado)*.

- **Cómo contribuir:** las contribuciones **con y sin código** son bienvenidas — desarrollo, pruebas, documentación, traducciones, curación de colecciones y revisión de metadatos. Para empezar, abre un *issue* o consulta las plantillas y guías en [`morel-no-code-generator-dev`](https://github.com/morelrep/morel-no-code-generator-dev).
- **Gobernanza y transparencia:** la organización opera en abierto siguiendo la [taxonomía de 3 capas](#cómo-navegar-la-organización-taxonomía-de-3-capas); aquí se enlazarán el código de conducta, `CONTRIBUTING.md` y el canal público único de discusión (GitHub Discussions / Issues).
- **Cómo citar:** la configuración de `CITATION.cff`, `codemeta.json` e integración **GitHub → Zenodo** (DOIs persistentes) está priorizada como próximo paso inmediato.

---

## English version

[↑ Leer en español](#morel)

**MOREL (Mobile, Open, Resilient Electronic Libraries)** is a toolkit and project ecosystem for building mobile, open, and resilient electronic libraries. Its tools revolve around [**MOREL-constructor**](https://morelrep.github.io), a website generator that turns a **Zotero** collection into a navigable static site with dynamic lists.

- **Technical philosophy:** grounded in [*minimal computing*](https://www.proquest.com/openview/606afbf1ceb147dc0c1d83a1fdf970d9/1?pq-origsite=gscholar&cbl=5124193), interoperability, and linked open data, the ecosystem connects the semantic web, knowledge graphs, and distributed digital preservation without relying on heavy infrastructure or black-box platforms.
- **Political horizon:** aims to help bridge the digital divide, reclaim the shared commons from proprietary platforms and institutional gatekeeping, and ensure that—in a world where access to knowledge is increasingly mediated by large language models—Latin American culture maintains a substantial presence in authority files and other machine-readable sources feeding the de facto portals of the *general intellect*.

```mermaid
flowchart LR
    S["Scraping & retrieval\n(Wikidata, Google Books, catalogs)"] --> Z["Zotero\n(collection & metadata)"]
    Z --> E["Extensions & scripts\n(reconciliation, backup)"]
    E --> C["MOREL-constructor\n(core)"]
    C --> B["Digital collection\n(navigable static site)"]
```

### Quick Start

| If you want to... | Starting point |
| :--- | :--- |
| **Build a collection from Zotero** | [`morel-no-code-generator-dev`](https://github.com/morelrep/morel-no-code-generator-dev) *(canonical core under construction)* · current working release with install guide in [`morel-no-code-generator`](https://github.com/morelrep/morel-no-code-generator) (where [`morelrep.github.io`](https://github.com/morelrep/morelrep.github.io) currently redirects) |
| **Explore published collections built with MOREL** | **[bibav.org](https://bibav.org)** ([`BibAV`](https://github.com/morelrep/BibAV)) · **[blawit.org](https://blawit.org)** · **[morel.la](https://morel.la)** ([`morelcoop.github.io`](https://github.com/morelrep/morelcoop.github.io)) |
| **Extend Zotero or reconcile metadata** | [`zotero-viaf-reconciler`](https://github.com/morelrep/zotero-viaf-reconciler) *(production)* · in development: [`zotero-skin`](https://github.com/morelrep/zotero-skin), [`zotero-uploader`](https://github.com/morelrep/zotero-uploader), [`github-automator`](https://github.com/morelrep/github-automator) |
| **Governance, contributing & citation** | [Contributing, governance & citation ↓](#contributing-governance--citation) |

### Ecosystem Overview
*(A full **MkDocs** portal inspired by [GLAM Workbench](https://glam-workbench.net/) is planned; see the complete Spanish tables [above](#ecosistema-morel).)*

- **Core:** [`morel-no-code-generator-dev`](https://github.com/morelrep/morel-no-code-generator-dev) *(canonical core under construction)* · [`morelrep.github.io`](https://github.com/morelrep/morelrep.github.io) *(redirects to `morel-no-code-generator`)* · [`morel-no-code-generator`](https://github.com/morelrep/morel-no-code-generator) *(current install guide)* · [`morelcoop.github.io`](https://github.com/morelrep/morelcoop.github.io) *(current [morel.la](https://morel.la) site; future aggregator of MOREL archives)* · [`MOREL-layout`](https://github.com/morelrep/MOREL-layout) *(legacy template)*.
- **Modules (in development):** [`zotero-skin`](https://github.com/morelrep/zotero-skin) *(Zotero custom layout plugin for MOREL fields)* · [`github-automator`](https://github.com/morelrep/github-automator) *(core of a plugin under construction to automate MOREL site generation from Zotero)*.
- **Scripts & scrapers:**
  - [`zotero-viaf-reconciler`](https://github.com/morelrep/zotero-viaf-reconciler) *(production)* — Zotero metadata reconciliation against VIAF authority files.
  - [`wa-gbAPI-gatekeeping`](https://github.com/morelrep/wa-gbAPI-gatekeeping) *(pilot)* — Python toolkit that queries Wikidata for authors matching a country's public-domain term, searches Google Books API, filters for downloadable PDFs, and exports Zotero/MOREL-ready CSVs.
  - [`primerosl_scraper`](https://github.com/morelrep/primerosl_scraper) *(planning; `script` + `collection`)* — Python scraper extracting 23+ metadata fields from saved HTML pages of *Primeros Libros de las Américas* ([primeroslibros.org](https://primeroslibros.org)) to CSV.
  - [`Bolivar_scraper`](https://github.com/morelrep/Bolivar_scraper) *(pilot; `script` + `collection`)* — Scraper collecting records for the Bolívar corpus.
  - [`wiki-retriever`](https://github.com/morelrep/wiki-retriever) *(planning; `script` + `collection`)* — Automated data retrieval from Wikimedia / Wikidata *(collection-dependent)*.
  - [`description-extractor`](https://github.com/morelrep/description-extractor) *(pilot)* — Bibliographic description extraction for GLAM / Zotero collections.
  - [`zotero-uploader`](https://github.com/morelrep/zotero-uploader) *(development)* — Uploads attachments to Archive.org from Zotero.
  - [`post_generator`](https://github.com/morelrep/post_generator) *(pilot)* — Automates short social-media video clips (Instagram/Twitter) from Zotero CSV excerpts (*Abstract Note*) using ImageMagick and ffmpeg, schedules 91-day cycles, and delivers them via a Telegram bot.
- **Collections:**
  - **Published:** [`BibAV`](https://github.com/morelrep/BibAV) ([bibav.org](https://bibav.org)), plus external live sites [blawit.org](https://blawit.org) and [morel.la](https://morel.la) ([`morelcoop.github.io`](https://github.com/morelrep/morelcoop.github.io)).
  - **Pilot / demo:** [`queridogeneral`](https://github.com/morelrep/queridogeneral) *(Bolívar–Santander letters pilot)* · [`dariah`](https://github.com/morelrep/dariah) *(MOREL demo site prepared for DARIAH, testing Zotero-generated collections with dynamic filtering and search)*.
  - **Collection-dependent utility (`meta` + `collection`):** [`BibAV_backup`](https://github.com/morelrep/BibAV_backup) *(automated backup of the Zotero group library behind bibav.org)*.
  - **Archived:** [`early-books`](https://github.com/morelrep/early-books) and 6 other legacy repos (see [collapsed archive above](#ecosistema-morel)).

### Repository Taxonomy
Repositories use a 3-layer **GitHub Topic** taxonomy (**Role** · **Lifecycle** · **Domain**) instead of renaming repos—filter directly via the [topic links above](#cómo-navegar-la-organización-taxonomía-de-3-capas). When **`collection`** appears **alone**, the repo *is* a collection; when paired with another role (e.g., `meta` + `collection` on `BibAV_backup`, or `script` + `collection` on `Bolivar_scraper`, `primerosl_scraper`, and `wiki-retriever`), it marks a tool or backup that **depends on a specific collection** rather than being one itself.

### Contributing, Governance & Citation
This section centralizes `morelrep` governance (replacing the `Governance` repo, which—along with `about`—is slated for removal). Both **code and non-code** contributions are welcome (development, testing, documentation, translations, corpus curation, and metadata review). `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, a single public discussion channel, and **Zenodo / `CITATION.cff` / `codemeta.json`** integration are prioritized next.
