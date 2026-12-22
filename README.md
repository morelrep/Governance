Algunas ideas que tengo pensadas:

- Para conseguir usuarios
    - Crear bibliotecas MOREL con grupos Zotero de potenciales usuarios y contribuyentes:
        - Semana HD
        - DARIAH-EU
        - Code4Lib
        - https://www.zotero.org/groups/667230/edition_humboldt_digital_avh-r
        - https://www.zotero.org/groups/2171423/collections_as_data_-_projects_initiatives_readings_tools_datasets
        - https://www.zotero.org/groups/1647219/digital-history-unm
        - https://www.zotero.org/groups/2216280/histria_digital
        - https://www.zotero.org/groups/2486238/artes_digital_scholarship_community
        - https://www.zotero.org/groups/6420230/digital_news_archives_trust
        - https://www.zotero.org/groups/5321746/uerj_o_sabor_do_arquivo_na_era_digital
        - https://www.zotero.org/groups/2470187/digital_material_for_teaching_art_history
        - https://www.zotero.org/groups/30/digital_humanities
        - https://www.zotero.org/groups/2270307/digital_art_history_pk_copy
        - https://www.zotero.org/groups/2270307/digital_art_history_pk_copy
    - Indexar
      - Indexar cada herramienta y proyecto en Zenodo
      - Hacer pull requests con la herramienta a awesome lists in GitHub
      - Glam Lab https://docs.google.com/forms/d/10FbapDkvv5pP3O2DwbYTgDCeB-pfUWV6iy2ad90kQKo/viewform?edit_requested=true (para proyectos)
      - AI4LAM https://ai4lam.org/community-participation-form/
    - Crear un GLAM Lab
    - Postear en LinkedIN a nombre personal
    - Postear en BlueSky a nombre personal
    - Postear en Reddit, en:
        - Zotero
        - GitHub projects
        - Open Source
        - Data Horder
    - Publicar en DH Review
    - Publicar en magazen
    - Campaña "mejor libro latinoamericanista sobre materiales en el dominio público (temprano siglo XX, siglo XIX, colonia)"
    - Documentar proyecto MOREL.la
- Para conseguir contributors
    - Ordenar el flujo de trabajo (Make the repo ready and discoverable)
        - Hacer nueva versión de morel.la
    - Escribir tutorial para programming historian (Targeted outreach)
    - Escribir artículos para JOSS y JOHD
        - Establecer guía

# Encontrando contributors

Basado en guías y fuentes autorizadas de código abierto y Humanidades Digitales (HD), este plan priorizado organiza las acciones por impacto y dependencia —comenzando por la preparación del repositorio, su visibilidad y la atención a la comunidad, para luego avanzar hacia la difusión dirigida y la sostenibilidad a largo plazo.

## Prioridad 0: Consolidar el ecosistema, la organización y la citabilidad (Casi completada)

Antes de promocionar o abrir contribuciones externas, el ecosistema `morelrep` debe quedar ordenado bajo un índice claro, sin repositorios obsoletos ni nombres ambiguos, y con metadatos de citación activos.

0. **Consolidación de repositorios en `morelrep`:**
   * [x] **Subir el repositorio complementario** con el que se forma el plugin de Zotero junto a [`github-automator`](https://github.com/morelrep/github-automator): [`MOREL-constructor-plugin`](https://github.com/morelrep/MOREL-constructor-plugin) *(actualmente **privado** y **sin topics** — revisar visibilidad y etiquetas antes de enlazarlo públicamente)*.
   * [x] **Renombrar `wa-gbAPI-gatekeeping` → [`MOREL-patrimonia`](https://github.com/morelrep/MOREL-patrimonia)**.
   * [x] **Renombrar `morel-no-code-generator` → [`MOREL-constructor`](https://github.com/morelrep/MOREL-constructor)** y actualizar sus referencias en [org-profile-README.md](org-profile-README.md).
   * [x] **Actualizar la redirección en [`morelrep.github.io/index.html`](https://github.com/morelrep/morelrep.github.io)** de `morel-no-code-generator` → `MOREL-constructor` *(corrigiendo también el `<title>` y `<link rel="canonical">` que aún apuntaban a `bob.github.io/repo/`)*.
   * [x] **Ajustar etiqueta de [`primerosl_scraper`](https://github.com/morelrep/primerosl_scraper):** `module` → `script` (conservando `collection`).
1. **README de la organización:**
   * [x] Revisar y publicar el borrador bilingüe [org-profile-README.md](org-profile-README.md) (español primero con enlace `#english-version`) en [`morelrep/.github/profile/README.md`](https://github.com/morelrep/.github/blob/main/profile/README.md).
2. **Citación académica y DOIs persistentes en el core actual (`MOREL-constructor`) *(Crucial para HD)*:**
   * [x] **Publicación en [Zenodo](https://zenodo.org/)** con DOI persistente para el core actual (`MOREL-constructor`). *(La replicación al resto de repositorios quedó reprogramada en Prioridad 2.)*
   * [x] Añadir **`CITATION.cff`** ([Citation File Format](https://citation-file-format.github.io/)) con ORCIDs y roles en el core actual para activar *"Cite this repository"*. *(Replicación al resto reprogramada en Prioridad 2.)*
   * [x] Añadir **`codemeta.json`** ([CodeMeta v3.0](https://codemeta.github.io/)) en [`MOREL-constructor`](https://github.com/morelrep/MOREL-constructor/blob/main/codemeta.json) para interoperabilidad legible por máquina. *(Alineados `LICENSE`, `CITATION.cff` y `codemeta.json` en `LGPL-3.0` y con el DOI de concepto permanente `10.5281/zenodo.17328971`.)*

## Prioridad 1: Preparar el repositorio principal, optimizar visibilidad y capacidad de respuesta

Promocionar un proyecto antes de contar con esta base desperdicia la atención inicial (las estrellas o visitas no se convertirán en *forks* ni *pull requests*).

3. **Consolidar el núcleo y auditar el repo principal (`morel-no-code-generator-dev`):**
   * [ ] **Consolidar el núcleo y las instrucciones de instalación:** migrar las instrucciones vigentes de `MOREL-constructor` hacia el núcleo canónico en construcción (`morel-no-code-generator-dev`) y definir cuándo actualizar la redirección de `morelrep.github.io` y archivar `MOREL-constructor`. *(Reprogramado desde Prioridad 0.)*
   * [ ] **Auditar `morel-no-code-generator-dev`:** limpiar archivos temporales/accidentales, revisar rutas de configuración y actualizar referencias/URLs antiguas (`febr3s/...` → `morelrep/...`).
   * [ ] **Unificar licencia a `LGPL-3.0` en `morel-no-code-generator-dev`:** revisar y reemplazar los archivos duplicados `LICENCE` y `LICENSE.txt` por un único `LICENSE` (`LGPL-3.0`), alineado con `CITATION.cff` y `codemeta.json`.
4. **Incluir los 4 archivos comunitarios esenciales** ([Open Source Guides](https://opensource.guide/), [GitHub Healthy Contributions](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions)):
   * **`LICENSE` de código abierto** (indispensable para que cualquiera pueda hacer un *fork* o reutilizar el código legalmente).
   * **`README.md` claro** que explique *qué* hace la herramienta, *para quién* es, *qué problema* resuelve, qué riesgos tiene, y ofrezca ejemplos rápidos de instalación y uso.
   * **`CONTRIBUTING.md`** detallando cómo ejecutar pruebas, reportar errores y enviar cambios.
   * **`CODE_OF_CONDUCT.md`** para establecer un entorno seguro y acogedor.
5. **Establecer un punto de encuentro único y canal público de discusión** ([Finding Users](https://opensource.guide/finding-users/), [Building Community](https://opensource.guide/building-community/)):
   * Sacar las preguntas y respuestas de correos o mensajes privados y centralizarlas en GitHub Discussions/Issues (o un único foro enlazado) para que las personas nuevas puedan buscar respuestas previas y participar públicamente.
6. **Rediseñar la página principal del proyecto** ([Finding Users](https://opensource.guide/finding-users/)):
   * Consolidar `morelrep.github.io` / `morel.la` como punto de entrada claro y atractivo: comunicar la propuesta de valor en pocos segundos, mostrar casos de uso concretos (`bibav.org`, `blawit.org`, `morel.la`) y enlazar sin fricciones hacia la instalación, la documentación y cómo contribuir.
7. **Reducir la barrera de entrada con plantillas y tareas iniciales acotadas** ([GitHub Templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests), [TODO Group](https://github.com/todogroup/guides)):
   * Añadir plantillas de *Issues* y *Pull Requests* para reducir el intercambio innecesario de mensajes.
   * Etiquetar tareas pequeñas y bien definidas como `good first issue` y `help wanted`.
   * *Consejo para HD:* Crear explícitamente **tareas iniciales sin código** (por ejemplo: conjuntos de datos humanísticos de prueba, mejoras en la documentación, revisión de terminología o esquemas, tutoriales, traducciones) para que especialistas en humanidades y bibliotecología puedan contribuir desde el inicio.
8. **Optimizar la capacidad de respuesta y reconocer todo tipo de contribuciones** ([Building Community](https://opensource.guide/building-community/), [SSI](https://www.software.ac.uk/), [All Contributors](https://allcontributors.org/)):
   * Priorizar un **Tiempo de Primera Respuesta** rápido (*Time to First Response*) ante nuevos *issues* y *PRs*: el silencio inicial es la forma más rápida de perder contribuyentes primerizos.
   * Reconocer públicamente las contribuciones no técnicas (documentación, clasificación de *issues*, datos de ejemplo, comentarios de interfaz) mediante **[All Contributors](https://allcontributors.org/)** y actualizaciones en `CITATION.cff`.
9. **Verificar GitHub Topics y agregadores de tareas para principiantes**:
   * La taxonomía de 3 capas de [GitHub Topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics) ya está aplicada en los 29 repositorios originales (mantenerla sincronizada con nuevos repositorios como [`MOREL-constructor-plugin`](https://github.com/morelrep/MOREL-constructor-plugin) y `morelrep/.github`; `MOREL-patrimonia` ya quedó renombrado).
   * Asegurar que los tickets `good first issue` sigan las convenciones indexadas por **[Good First Issue](https://goodfirstissue.dev/)** y **[Up For Grabs](https://up-for-grabs.net/)** si se buscan contribuciones externas de desarrollo.
10. **Registrar la herramienta en portales de descubrimiento de HD *(Específico de HD)***:
    * Enviar la herramienta y flujos de trabajo de ejemplo al **[SSH Open Marketplace](https://marketplace.sshopencloud.eu/)** (DARIAH/CLARIN/CESSDA).
    * Si está orientada a análisis textual, registrarla en **[TAPoR](https://tapor.ca/)**; si cuenta con respaldo institucional, vincularla al **[Research Software Directory](https://research-software-directory.org/)**.

## Prioridad 2: Difusión dirigida y conversión de usuarios en contribuyentes

Las estrellas y los *forks* crecen cuando se lleva la herramienta a los espacios donde ya trabaja su público objetivo.

11. **Participar directamente en comunidades del dominio —sin hacer spam de enlaces** ([Finding Users](https://opensource.guide/finding-users/)):
    * Responder preguntas activas en comunidades relevantes de desarrollo o investigación y presentar la herramienta donde resuelva genuinamente una necesidad planteada.
    * *Canales específicos de HD:* Enfocarse en **[Code4Lib](https://code4lib.org/)** (el punto de mayor encuentro entre especialistas técnicos de bibliotecas, archivos y museos que hacen *forks* y envían *PRs*), redes y congresos de **[ADHO](https://adho.org/)** / **[ACH](https://ach.org/)**, y grupos de trabajo de **[CLARIN](https://clarin.eu/)** / **[DARIAH](https://dariah.eu/)**.
12. **Publicar un tutorial aplicado de humanidades *(Acción de mayor impacto en HD)***:
    * Redactar un tutorial paso a paso que muestre cómo la herramienta resuelve una pregunta concreta de investigación en humanidades y proponerlo o difundirlo en **[The Programming Historian](https://programminghistorian.org/)** o **[OpenMethods](https://openmethods.dariah.eu/)**. En HD, los tutoriales reproducibles son el principal puente entre el descubrimiento pasivo, la adopción activa y la reutilización.
13. **Replicar el paquete de release y citabilidad de `MOREL-constructor` en el resto del ecosistema** *(Reprogramado desde Prioridad 0)*:
    * Checklist por repositorio (mismo flujo completado en `MOREL-constructor` el `2026-12-22`):
      1. Crear **GitHub Release** etiquetado (`vX.Y.Z`) con notas generadas.
      2. Publicar en **Zenodo** (subida manual del archivo del release) y obtener el **DOI de concepto permanente**.
      3. Añadir **`CITATION.cff`** apuntando al DOI de concepto permanente (no a la URL de una versión puntual).
      4. Generar **`codemeta.json`** (CodeMeta v3.0 JSON-LD) a partir de `CITATION.cff` y metadatos del repo.
      5. Unificar la licencia en un único **`LICENSE`** (`LGPL-3.0`), eliminando duplicados/conflictos (`LICENCE`, `LICENSE.txt`), y verificar detección en GitHub.
    * Repositorios activos pendientes (priorizar `production` y `development` primero):
      * [ ] **Core / plataforma:** `morel-no-code-generator-dev` *(prioritario; también en Prioridad 1)*, `morelcoop.github.io`, `MOREL-layout` *(evaluar si aplica)*
      * [ ] **Módulos:** `zotero-skin` *(copiar/revisar `LICENSE` primero)*, `github-automator`, `MOREL-constructor-plugin` *(cuando pase a público)*
      * [ ] **Scripts y pipelines:** `zotero-viaf-reconciler`, `MOREL-patrimonia`, `primerosl_scraper`, `Bolivar_scraper`, `wiki-retriever`, `description-extractor`, `zotero-uploader`, `post_generator`
      * [ ] **Colecciones / respaldos *(si aplica)*:** `BibAV`, `BibAV_backup`, `queridogeneral`, `dariah`

## Prioridad 3: Formalizar el impacto académico, ecosistema y salud del proyecto (Continuo / Más adelante)

14. **Publicar un artículo revisado por pares sobre el software o herramienta *(Específico de HD, una vez estable)***:
    * Enviar un artículo de software a **[JOSS](https://joss.theoj.org/)** o un artículo de herramienta/datos al **[Journal of Open Humanities Data (JOHD)](https://openhumanitiesdata.metajnl.com/)** (o a **[DHQ](http://www.digitalhumanities.org/dhq/)** para evaluaciones académicas). La revisión por pares mejora la calidad del código y las pruebas, y ofrece a quienes contribuyen un producto académico formal.
15. **Medir participación accionable, no solo métricas de vanidad** ([CHAOSS](https://chaoss.community/), [GitHub Insights](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository)):
    * **Inspeccionar *forks* activos e interés:** Usar **GitHub Insights → Forks** (o `GET /repos/{owner}/{repo}/forks?sort=stargazers` / `newest`) para identificar *forks* con *commits* activos, estrellas o mejoras divergentes que valga la pena invitar de regreso al repositorio principal.
    * **Seguir la evolución de estrellas y contribuyentes:** Usar **Insights → Contributors / Traffic**, `GET /repos/{owner}/{repo}/stargazers` (con `Accept: application/vnd.github.star+json` para obtener fechas) y **[Star History](https://star-history.com/)** para identificar qué lanzamientos, tutoriales o charlas impulsaron picos de crecimiento.
    * **Monitorear señales de sostenibilidad:** Seguir las **[CHAOSS Starter Health Metrics](https://chaoss.community/)** (*Time to First Response*, *Change Request Closure Ratio*, *Contributor Absence / Bus Factor*, *Release Frequency*) y los datos de dependencias de **[Ecosyste.ms](https://ecosyste.ms/)** para detectar cuellos de botella en el mantenimiento a tiempo.
16. **Mantenimiento, indexación en archivos y portal del ecosistema *(Reprogramado — Más adelante)*:**
    * [ ] **Profundizar en la indexación en archivos y registros de software/HD:** evaluar requisitos, metadatos y flujo de envío en [Research Software Directory](https://research-software-directory.org/), [SSH Open Marketplace](https://marketplace.sshopencloud.eu/), [Software Heritage](https://www.softwareheritage.org/), [HAL](https://hal.science/), [TAPoR](https://tapor.ca/), comunidades de Zenodo y rastreadores `schema.org` / JSON-LD (incluida la sincronización de `codemeta.json` con `CITATION.cff`).
    * [ ] **Diseñar el portal índice del ecosistema en MkDocs** inspirado en [GLAM Workbench](https://glam-workbench.net/).
    * [ ] **Eliminar definitivamente repositorios retirados:** `Governance` y `about` *(ya **archivados**; falta borrado manual en GitHub UI o con `gh auth refresh -s delete_repo`)* y `zotero-skin-old` *(copiar primero `LICENSE` hacia `zotero-skin`, que actualmente no tiene archivo `LICENSE`)*.

# Medidas de seguridad

- Dónde almacenar los secretos y los passwords
- Separar producción de uso (?)
- Limitar las dependencias (?)
- Hacer auditoría de lo que puede generar riesgos