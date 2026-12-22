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

## Prioridad 0: Consolidar el ecosistema, la organización y la citabilidad (En curso / Hacer ahora)

Antes de promocionar o abrir contribuciones externas, el ecosistema `morelrep` debe quedar ordenado bajo un índice claro, sin repositorios obsoletos ni nombres ambiguos, y con metadatos de citación activos.

0. **Completar la consolidación de repositorios en `morelrep`:**
   * [ ] **Subir el repositorio complementario** con el que se forma el plugin de Zotero junto a [`github-automator`](https://github.com/morelrep/github-automator). <!-- Listo, aquí https://github.com/morelrep/MOREL-constructor-plugin -->
   * [ ] **Renombrar [`wa-gbAPI-gatekeeping`](https://github.com/morelrep/wa-gbAPI-gatekeeping)** a un nombre más descriptivo. <!-- Dale, lo llamaremos MOREL-patrimonia -->
   * [ ] **Renombrar [`morel-no-code-generator`](https://github.com/morelrep/morel-no-code-generator)** (p. ej. a `MOREL-constructor` / `morel-constructor`) y actualizar su dirección, nombre y referencias en [org-profile-README.md] <!-- MOREL-constructor -->(org-profile-README.md) y en el resto de la documentación.
   * [ ] **Retirar/eliminar repositorios obsoletos o temporales:** `Governance` (absorbido por el README de la organización), `about` y (opcionalmente) `zotero-skin-old` (tras revisar si hace falta copiar `LICENSE` a `zotero-skin`). <!-- Dale -->
   * [ ] **Consolidar el núcleo y las instrucciones de instalación:** migrar las instrucciones vigentes de `morel-no-code-generator` (destino actual de `morelrep.github.io`) hacia el núcleo canónico en construcción (`morel-no-code-generator-dev`) y definir cuándo actualizar la redirección de `morelrep.github.io` y archivar `morel-no-code-generator`. <!-- Not yet -->
   * [ ] **Ajustar etiqueta de `primerosl_scraper` si aplica** (ya clasificado como `script` + `collection`, reflejado en el índice). <!-- Dale -->
1. **Publicar el README de la organización y planificar el índice MkDocs:**
   * [ ] Revisar y publicar el borrador bilingüe [org-profile-README.md](org-profile-README.md) (español primero con enlace `#english-version`) en `morelrep/.github/profile/README.md`. <!-- Dale -->
   * [ ] Diseñar el portal índice del ecosistema en **MkDocs** inspirado en [GLAM Workbench](https://glam-workbench.net/). <!-- Not yet -->
2. **Activar citación académica y DOIs persistentes *(Adelantado — Crucial para HD)*:**
   * [ ] **Integración GitHub → [Zenodo](https://zenodo.org/)** para generar DOIs persistentes en los repositorios clave / releases etiquetados *(hacer pronto)*. <!-- Not yet -->
   * [ ] Añadir **`CITATION.cff`** ([Citation File Format](https://citation-file-format.github.io/)) con ORCIDs y roles para activar *"Cite this repository"*.
   * [ ] Añadir **`codemeta.json`** ([CodeMeta](https://codemeta.github.io/)) para interoperabilidad legible por máquina.

## Prioridad 1: Preparar el repositorio principal, optimizar visibilidad y capacidad de respuesta

Promocionar un proyecto antes de contar con esta base desperdicia la atención inicial (las estrellas o visitas no se convertirán en *forks* ni *pull requests*).

3. **Auditar el repo principal (`morel-no-code-generator-dev`):**
   * Limpiar archivos temporales/accidentales, revisar rutas de configuración y actualizar referencias/URLs antiguas (`febr3s/...` → `morelrep/...`).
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
   * La taxonomía de 3 capas de [GitHub Topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics) ya está aplicada en los 29 repositorios de `morelrep` (mantenerla sincronizada con nuevos repositorios como el complemento de `github-automator` y renombrados como `wa-gbAPI-gatekeeping`).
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

## Prioridad 3: Formalizar el impacto académico y monitorear la salud del proyecto (Continuo)

13. **Publicar un artículo revisado por pares sobre el software o herramienta *(Específico de HD, una vez estable)***:
    * Enviar un artículo de software a **[JOSS](https://joss.theoj.org/)** o un artículo de herramienta/datos al **[Journal of Open Humanities Data (JOHD)](https://openhumanitiesdata.metajnl.com/)** (o a **[DHQ](http://www.digitalhumanities.org/dhq/)** para evaluaciones académicas). La revisión por pares mejora la calidad del código y las pruebas, y ofrece a quienes contribuyen un producto académico formal.
14. **Medir participación accionable, no solo métricas de vanidad** ([CHAOSS](https://chaoss.community/), [GitHub Insights](https://docs.github.com/en/repositories/viewing-activity-and-data-for-your-repository)):
    * **Inspeccionar *forks* activos e interés:** Usar **GitHub Insights → Forks** (o `GET /repos/{owner}/{repo}/forks?sort=stargazers` / `newest`) para identificar *forks* con *commits* activos, estrellas o mejoras divergentes que valga la pena invitar de regreso al repositorio principal.
    * **Seguir la evolución de estrellas y contribuyentes:** Usar **Insights → Contributors / Traffic**, `GET /repos/{owner}/{repo}/stargazers` (con `Accept: application/vnd.github.star+json` para obtener fechas) y **[Star History](https://star-history.com/)** para identificar qué lanzamientos, tutoriales o charlas impulsaron picos de crecimiento.
    * **Monitorear señales de sostenibilidad:** Seguir las **[CHAOSS Starter Health Metrics](https://chaoss.community/)** (*Time to First Response*, *Change Request Closure Ratio*, *Contributor Absence / Bus Factor*, *Release Frequency*) y los datos de dependencias de **[Ecosyste.ms](https://ecosyste.ms/)** para detectar cuellos de botella en el mantenimiento a tiempo.

# Medidas de seguridad

- Dónde almacenar los secretos y los passwords
- Separar producción de uso (?)
- Limitar las dependencias (?)
- Hacer auditoría de lo que puede generar riesgos