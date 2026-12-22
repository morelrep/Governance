# MOREL

**Mobile, Open, Resilient Electronic Libraries**

**Español** · [Read in English ↓](#english-version)

---

**MOREL** es una caja de herramientas y proyectos para crear bibliotecas electrónicas móviles, abiertas y resilientes. Sus herramientas se nuclean alrededor del generador de sitios web **MOREL-constructor**, que convierte una colección de **Zotero** en un sitio navegable con listas dinámicas.

- **Filosofía técnica:** basado en principios de *minimal computing*, interoperabilidad y datos abiertos enlazados, el ecosistema articula web semántica, grafos de conocimiento y preservación digital distribuida sin depender de infraestructuras pesadas ni cajas negras.
- **Horizonte político:** busca contribuir a superar la brecha digital, recuperar el patrimonio común de las plataformas privativas y del *gatekeeping* gremial, y asegurar que —en un mundo donde el acceso al conocimiento estará cada vez más mediado por modelos de lenguaje— la cultura latinoamericana tenga una presencia sustancial en los catálogos de autoridades y otras fuentes legibles por los portales de facto del *general intellect*.

```mermaid
flowchart LR
    Z["Zotero\n(colección y metadatos)"] --> E["Extensiones y scripts\n(reconciliación, scraping, respaldo)"]
    E --> C["MOREL-constructor\n(núcleo)"]
    C --> B["Colección digital\n(sitio estático navegable)"] 
```
<!-- Muy bien pero en realidad scraping va antes -->

## Empieza aquí

| Si buscas... | Punto de entrada |
| :--- | :--- |
| **Publicar una colección desde Zotero** | [`morelrep.github.io`](https://github.com/morelrep/morelrep.github.io) *(núcleo canónico en construcción)* · guía vigente en [`morel-no-code-generator`](https://github.com/morelrep/morel-no-code-generator) | <!-- Not really. El núcleo canónico en construcción es no-code-generator-dev; morelrep.github dirige precisamente a no-code-generator -->
| **Explorar bibliotecas creadas con MOREL** | [`BibAV`](https://github.com/morelrep/BibAV) ([bibav.org](http://bibav.org)) · [`queridogeneral`](https://github.com/morelrep/queridogeneral) · [`early-books`](https://github.com/morelrep/early-books) · [`dariah`](https://github.com/morelrep/dariah) | <!-- No. Todas estas menos bibav.org están en etapa de planificación o piloto. Las colecciones creadas con MOREL son bibav, blawit.org, y morel.la -->
| **Extender Zotero o reconciliar metadatos** | [`zotero-skin`](https://github.com/morelrep/zotero-skin) · [`zotero-viaf-reconciler`](https://github.com/morelrep/zotero-viaf-reconciler) · [`zotero-uploader`](https://github.com/morelrep/zotero-uploader) | <!-- todas menos el reconciler están en desarrollo -->
| **Conocer la gobernanza o contribuir** | [`Governance`](https://github.com/morelrep/Governance) | <!-- dado que estamos creando este documento, el repo Governance quedará obsoleto. Esto debería ser más bien una sección de este documento con link interno -->

## Ecosistema MOREL

> Próximamente este índice se ampliará hacia un portal documental completo construido con **MkDocs** (inspirado en [GLAM Workbench](https://glam-workbench.net/)).

### Núcleo (`core`)

| Repositorio | Estado | Descripción |
| :--- | :--- | :--- |
| [`morelrep.github.io`](https://github.com/morelrep/morelrep.github.io) | `production` | Dominio índice y futuro hogar canónico del núcleo y la documentación de MOREL. |
| [`morel-no-code-generator-dev`](https://github.com/morelrep/morel-no-code-generator-dev) | `production` | Generador activo de bibliotecas MOREL (*Mobile Open Resilient Electronic Libraries*). | <!-- Actualiza estas descripciones de acuerdo a los comentarios anteriores y posteriores -->
| [`morelcoop.github.io`](https://github.com/morelrep/morelcoop.github.io) | `production` | Nueva versión de la plataforma MOREL (*Metadatos de Obras para Repositorios Electrónicos Latinoamericanos*). | <!-- Esto en realidad es morel.la: actualmente es una versión rudimentaria de lo que ahora es MOREL; eventualmente será un repositorio que consolidará todos los archivos construidos con MOREL -->
| [`morel-no-code-generator`](https://github.com/morelrep/morel-no-code-generator) | `legacy` | Versión vigente con instrucciones de instalación *(pendientes de migrar a `morelrep.github.io`)*. | <!-- Como te dije, esto es exactamente lo mismo que no-code-generator -->
| [`MOREL-layout`](https://github.com/morelrep/MOREL-layout) | `legacy` | Plantilla / *layout* de referencia para sitios MOREL. | 

### Extensiones y módulos (`module`)

| Repositorio | Estado | Descripción |
| :--- | :--- | :--- |
| [`zotero-skin`](https://github.com/morelrep/zotero-skin) | `production` | Plugin de diseño personalizado de Zotero para campos de MOREL. |
| [`github-automator`](https://github.com/morelrep/github-automator) | `pilot` | Núcleo de plugin en construcción para automatizar la generación de sitios MOREL a partir de Zotero. | <!-- Recuérdame subir el otro repositorio con que se forma el plugin -->

| [`primerosl_scraper`](https://github.com/morelrep/primerosl_scraper) | `planning` | Scraper para almacenar registros de *Primeros Libros de las Américas*. | <!-- Esto es un script, como dice el tag... -->

### Scripts, scrapers y reconciliación de datos (`script`)

| Repositorio | Estado | Descripción |
| :--- | :--- | :--- |
| [`zotero-viaf-reconciler`](https://github.com/morelrep/zotero-viaf-reconciler) | `production` | Reconciliación de metadatos de Zotero con catálogos de autoridades (VIAF). |
| [`zotero-uploader`](https://github.com/morelrep/zotero-uploader) | `pilot` | Script para subir adjuntos a Archive.org desde Zotero. |
| [`wa-gbAPI-gatekeeping`](https://github.com/morelrep/wa-gbAPI-gatekeeping) | `pilot` | Alternativas técnicas frente a las restricciones de la API de Google Books. | <!-- Más específico, por favor. Recuérdame cambiar los nombres de este repo a algo más descriptivo -->
| [`wiki-retriever`](https://github.com/morelrep/wiki-retriever) | `pilot` | Recuperación automatizada de datos desde Wikimedia / Wikidata. |
| [`description-extractor`](https://github.com/morelrep/description-extractor) | `pilot` | Extracción de descripciones bibliográficas para colecciones GLAM / Zotero. |
| [`Bolivar_scraper`](https://github.com/morelrep/Bolivar_scraper) | `pilot` | Recopilación de registros documentales asociados al corpus de Bolívar. |
| [`post_generator`](https://github.com/morelrep/post_generator) | `pilot` | Generación automatizada de entradas/registros para sitios MOREL. | <!-- Not even close to what it really is -->

### Colecciones digitales (`collection`)

| Repositorio | Estado | Descripción |
| :--- | :--- | :--- |
| [`BibAV`](https://github.com/morelrep/BibAV) | `production` | **Biblioteca Abierta Venezolana** — [bibav.org](http://bibav.org) |
| [`BibAV_backup`](https://github.com/morelrep/BibAV_backup) | `production` | Respaldo automático de la biblioteca de grupo detrás de bibav.org. | <!-- Fíjate que algunos repos tienen dos etiquetas de rol, en las que se combina "collection" con algo más, esto es porque me importa diferenciar que algo es dependiente de una colección, pero no es una colección en sí mismo -->
| [`queridogeneral`](https://github.com/morelrep/queridogeneral) | `pilot` | *Las más bellas cartas de amor de Bolívar a Santander*. |
| [`dariah`](https://github.com/morelrep/dariah) | `pilot` | Sitio piloto creado con el generador sin código de MOREL. | <!-- Más específico -->
| [`early-books`](https://github.com/morelrep/early-books) | `pilot` | Colección piloto de impresos tempranos. | <!-- Más específico -->

### Gobernanza y meta (`meta` / `fork`)

| Repositorio | Estado | Descripción |
| :--- | :--- | :--- |
| [`Governance`](https://github.com/morelrep/Governance) | `production` | Documentación de gobernanza y organización abierta de `morelrep`. | <!-- No, será eventualmente eliminado -->
| [`about`](https://github.com/morelrep/about) | `planning` | *Fork* base (tema Jekyll) en evaluación para documentación / presentación. | <!-- No, será eventualmente eliminado -->

<details>
<summary><strong>Archivo histórico (6 repositorios archivados)</strong></summary>

| Repositorio | Etiquetas principales |
| :--- | :--- |
| [`morel-local-generator`](https://github.com/morelrep/morel-local-generator) | `core`, `legacy` |
| [`morel-theme-generator`](https://github.com/morelrep/morel-theme-generator) | `core`, `legacy` |
| [`morel-theme-generator-test`](https://github.com/morelrep/morel-theme-generator-test) | `core`, `legacy` |
| [`morel-theme`](https://github.com/morelrep/morel-theme) | `core`, `legacy` |
| [`content-creator`](https://github.com/morelrep/content-creator) | `module`, `legacy` |
| [`zotero-skin-old`](https://github.com/morelrep/zotero-skin-old) | Versión previa (placeholder) de `zotero-skin` |

</details>

## Cómo navegar la organización (taxonomía de 3 capas)

En lugar de renombrar repositorios, `morelrep` los organiza con **GitHub Topics** en tres capas: <!-- Explica lo que dije de la etiqueta colección combinada con otras -->

1. **Rol:** [`core`](https://github.com/orgs/morelrep/repositories?q=topic%3Acore) · [`collection`](https://github.com/orgs/morelrep/repositories?q=topic%3Acollection) · [`module`](https://github.com/orgs/morelrep/repositories?q=topic%3Amodule) · [`script`](https://github.com/orgs/morelrep/repositories?q=topic%3Ascript) · [`meta`](https://github.com/orgs/morelrep/repositories?q=topic%3Ameta) · [`fork`](https://github.com/orgs/morelrep/repositories?q=topic%3Afork)
2. **Ciclo de vida:** [`production`](https://github.com/orgs/morelrep/repositories?q=topic%3Aproduction) · [`pilot`](https://github.com/orgs/morelrep/repositories?q=topic%3Apilot) · [`planning`](https://github.com/orgs/morelrep/repositories?q=topic%3Aplanning) · [`legacy`](https://github.com/orgs/morelrep/repositories?q=topic%3Alegacy)
3. **Dominio / ecosistema:** [`cultural-heritage`](https://github.com/orgs/morelrep/repositories?q=topic%3Acultural-heritage) · [`digital-heritage`](https://github.com/orgs/morelrep/repositories?q=topic%3Adigital-heritage) · [`digital-humanities`](https://github.com/orgs/morelrep/repositories?q=topic%3Adigital-humanities) · [`digital-archive`](https://github.com/orgs/morelrep/repositories?q=topic%3Adigital-archive) · [`glam`](https://github.com/orgs/morelrep/repositories?q=topic%3Aglam) · [`metadata`](https://github.com/orgs/morelrep/repositories?q=topic%3Ametadata) · [`zotero`](https://github.com/orgs/morelrep/repositories?q=topic%3Azotero)

## Contribuir y citar

Las contribuciones **con y sin código** son bienvenidas: desarrollo, pruebas, documentación, traducciones, curación de colecciones y revisión de metadatos. Consulta [`Governance`](https://github.com/morelrep/Governance) para conocer el estado del proyecto y los canales de participación. <!-- Recuerda poner esto como link interno, y recuérdame generar lo de Zenodo, esto debe hacerse pronto, y al igual que todo lo que te dije que me "recuerdes" debe ir al documento donde están las "prioridades", que deben reorganizarse en función de todo esto -->

*(Próximamente: `CITATION.cff`, `codemeta.json` e integración con Zenodo para citación académica persistente.)*

---

## English version

[↑ Leer en español](#morel)

**MOREL (Mobile, Open, Resilient Electronic Libraries)** is a toolkit and project ecosystem for building mobile, open, and resilient electronic libraries. Its tools revolve around **MOREL-constructor**, a website generator that turns a **Zotero** collection into a navigable static site with dynamic lists.

- **Technical philosophy:** grounded in *minimal computing*, interoperability, and linked open data, the ecosystem connects the semantic web, knowledge graphs, and distributed digital preservation without relying on heavy infrastructure or black-box platforms.
- **Political horizon:** aims to help bridge the digital divide, reclaim the shared commons from proprietary platforms and institutional gatekeeping, and ensure that—in a world where access to knowledge is increasingly mediated by large language models—Latin American culture maintains a substantial presence in authority files and other machine-readable sources feeding the de facto portals of the *general intellect*.

### Quick Start
- **Build a collection from Zotero:** [`morelrep.github.io`](https://github.com/morelrep/morelrep.github.io) *(canonical core home in progress)* · current install guide in [`morel-no-code-generator`](https://github.com/morelrep/morel-no-code-generator)
- **Explore collections built with MOREL:** [`BibAV`](https://github.com/morelrep/BibAV) ([bibav.org](http://bibav.org)), [`queridogeneral`](https://github.com/morelrep/queridogeneral), [`early-books`](https://github.com/morelrep/early-books), [`dariah`](https://github.com/morelrep/dariah)
- **Extend Zotero & reconcile metadata:** [`zotero-skin`](https://github.com/morelrep/zotero-skin), [`zotero-viaf-reconciler`](https://github.com/morelrep/zotero-viaf-reconciler), [`zotero-uploader`](https://github.com/morelrep/zotero-uploader), [`wa-gbAPI-gatekeeping`](https://github.com/morelrep/wa-gbAPI-gatekeeping), [`wiki-retriever`](https://github.com/morelrep/wiki-retriever), [`description-extractor`](https://github.com/morelrep/description-extractor), [`github-automator`](https://github.com/morelrep/github-automator)
- **Governance & contributing:** [`Governance`](https://github.com/morelrep/Governance)

### Repository Taxonomy
Repositories are organized with a 3-layer **GitHub Topic** taxonomy (**Role** · **Lifecycle** · **Domain**) instead of renaming repos—browse the full modular index [above](#ecosistema-morel) or filter directly using the [topic links](#cómo-navegar-la-organización-taxonomía-de-3-capas). A dedicated **MkDocs** ecosystem portal inspired by [GLAM Workbench](https://glam-workbench.net/) is planned.

### Contributing & Citation
Both **code and non-code** contributions are welcome (development, testing, documentation, translations, corpus curation, and metadata review). Citation metadata (`CITATION.cff`, `codemeta.json`, and Zenodo DOIs) will be added in the next phase.
