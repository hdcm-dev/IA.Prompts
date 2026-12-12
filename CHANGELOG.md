# Changelog

Registro de cambios del framework de prompting. Formato basado en [Keep a Changelog](https://keepachangelog.com/es/); versionado semántico.

---

## [1.18.1] — 2026-12-12

### Cambiado

- **`PromptFramework/Rules/Rules-Docker-Installer-Guide.md`**: sin el nombre del host ni IP de la red de la casa, porque el repositorio es público. El host pasa a «el host de infraestructura». La reserva DHCP del ejemplo de RC-23 pasa a los marcadores `<IP-reservada-1>` y `<IP-reservada-2>`. El ejemplo de la tabla de formato usa `192.0.2.10`, del rango de documentación (RFC 5737). Las reglas no cambian.

## [1.18.0] — 2026-11-19

### Agregado

- **`PromptFramework/Rules/Rule-Agents.md`, sección «Modelo y esfuerzo por rol»**: el modelo y el esfuerzo de cada subagente se eligen por la naturaleza de su rol (mecánico → script; aplicar lo especificado → tier rápido, esfuerzo bajo; relevar → rápido, medio; escribir → mayor, medio; verificar → mayor, alto; juzgar el conjunto → mayor, máximo), con tiers en lugar de nombres de modelo y una tabla de correspondencia vigente en un solo lugar. Lo mecánico no va a un modelo: lo corre el agente principal una vez y lo entrega. Override por parámetro del prompt y registro del consumo por rol para recalibrar. Origen: medición del indexado de GDA.Core.APP del 2026-11-19 (18 subagentes que heredaban el modelo y el esfuerzo de la sesión: 993 llamadas, 150 M de contexto releído, la mayor parte en listar, contar y recorrer la historia git, que cada uno rehacía).
- **`tools/indexado/inventario.py`**: inventario previo de un indexado (etapa 0) a partir de los archivos versionados de una revisión, sin tocar el árbol de trabajo: totales, primer nivel, binarios por extensión, etiquetas y, con un mapa de dominios, un archivo por dominio con sus archivos, líneas, binarios por nombre e historia git, más los archivos sin dominio.
- **`tools/indexado/verificar_ia_db.py`**: verificación mecánica de una ia-db (etapas 2a y 5): forma, citas `ruta#Lx-Ly` contra la revisión (rotas, fuera de rango, ambiguas, abreviadas, contextuales), remisiones «ver NN §x», patrones de secretos y cobertura de las secciones «Fuentes».
- **`PromptFramework/Profiles/Knowledge-Indexing.md`, «Etapas, modelo y esfuerzo»**: las etapas del indexado con su tier y esfuerzo, el dimensionado por tamaño, las citas autocontenidas como requisito y la línea «Ejecución» en el manifiesto.
- **`Tool-Prompts/Indexado-Documentado/Iniciar-Indexado.md` y `Actualizar-Indexado.md`**: parámetros opcionales `{modelo-verificacion}` y `{esfuerzo}`, ejecución por etapas (incremental en la actualización) y `verificar_ia_db.py` como criterio de finalización.

### Validación

- Prueba A/B sobre tres índices de la ia-db de GDA.Core.APP (dispositivos, CI/CD e impresión), 2026-11-19. A: forma anterior (escritor y verificador heredando modelo y esfuerzo de la sesión, sin inventario). B: esta regla (inventario por script, escritor tier mayor con esfuerzo medio, verificador tier mayor con esfuerzo alto y `verificar_ia_db.py`, citas autocontenidas). Seis jueces ciegos (dos por índice, 25 afirmaciones por versión cada uno, contra el código): B preferida 6 de 6; erróneas 1/150 en ambas; imprecisas 9 (A) contra 4 (B); utilidad 4,5 → 5,0; profundidad 4,0 → 5,0; claridad 4,5 → 4,0 y ausencia de duplicación 4,0 → 3,5 (las rutas completas ensanchan las tablas). Citas comprobables por script: 21 % → 100 %; rotas o fuera de rango: 5 → 0. Consumo: contexto releído −30 % (51,7 M → 36,2 M), salida −17 %, llamadas de los escritores −31 %. Los tres cambios se midieron juntos: la prueba no separa el aporte de cada uno.
- Cierre de la misma base con la regla aplicada: ocho correctores en tier rápido con esfuerzo medio convirtieron 914 citas sueltas en autocontenidas (6,2 M de contexto releído en total); un control de tier mayor con esfuerzo alto muestreó 40 de ellas y no encontró ninguna atada al archivo equivocado. La base quedó con 2927 citas, 100 % comprobables por `verificar_ia_db.py`, y 0 problemas graves.

### Nota

- La versión salta a 1.18.0 porque los pull requests abiertos #5 y #6 reservan la 1.16.0 y la 1.17.0.

---

## [1.15.0] — 2026-10-27

### Agregado

- **`PromptFramework/Rules/Rule-Agents.md`, sección «Decidir, convocar o consultar»**: la carta de cada subagente declara `OBJETIVO`, `DECIDE`, `LÍMITES` y `ZONAS-DEL-USUARIO`. Antes de devolver una pregunta, el subagente mide el cambio: si es aditivo o estructural, si es reversible, si arriesga el objetivo y de quién es la norma. Lo aditivo y reversible lo decide y lo declara; lo complejo va a una mesa; la consulta lleva recomendación y default. La falta de un acceso o un paso prescripto que falla se informan en el momento. Origen: mesa de lógica de decisión del 2026-10-27; el conocimiento completo es `Knowledge-Logica-De-Decision` de IA.Knowledge.Base.

---

## [1.14.0] — 2026-09-23

### Agregado

- **Documentos transversales en `Base/`** — piezas que no son marcos de orquestación (no definen quién se convoca ni cómo se decide) pero en las que cualquier marco puede apoyarse. `Base/README.md` suma la sección «Documentos transversales» con su catálogo.
- **`Base/Medios.md`** — declaración de los medios de observación del entorno: un navegador Chromium sin escritorio en contenedor, que alcanza URLs públicas y servicios internos y devuelve captura y registro de consola, y un dispositivo Android físico por USB, mediado por el contenedor dueño del recurso. Fija la regla de exclusividad (asimétrica entre ambos medios), el alcance y los límites de cada uno, el direccionamiento desde el dispositivo y cómo se cita lo observado según la escala de evidencia de `Mesa-Evaluadora.md` §3. Sin medio declarado, un juicio sobre el comportamiento de una interfaz es conjetura y no funda correcciones.
- **`Base/Estilo-Redaccion-Explicativo.md`** — forma de redactar documentos cuyo propósito es formar criterio: patrón de exposición por pregunta guía, respuesta en una línea y ejemplos contrastados (✅/❌); estructura con definiciones primero, secciones numeradas y citables e índice con glosa; la voz; y la postura, que separa lo verificado de lo razonado y de lo supuesto y declara las ausencias con su motivo. Cierra con anti-patrones, lista de verificación y lo que el documento deliberadamente no cubre. Está escrito aplicándose a sí mismo.
- **`Base/Iniciar-MCP-Con-Chrome.md`** — procedimiento, escrito tras hacerlo funcionar el 2026-09-04, para manejar un Chrome headless desde un agente vía `chrome-devtools-mcp` en un host Linux sin pantalla: comprobaciones previas en orden, configuración `.mcp.json` con perfil aislado, puente cuando el agente no recibe las herramientas y lista de verificación.
- **`Base/OUTPUTs/nuevo.md`** y sus tres capturas — prueba de referencia del procedimiento anterior: ingreso a un sitio con un usuario inventado (navegar, mapear elementos, escribir, hacer clic, capturar) y lectura de la respuesta de la aplicación.

### Pendiente

- `Base/Iniciar-MCP-Con-Chrome.md` no figura todavía en el catálogo de `Base/README.md`.
- `Base/UX-UI.md` se agrega vacío, como marcador; su contenido queda por redactar.

---

## [1.13.0] — 2026-09-01

### Agregado

- **Carpeta `Base/`** — marcos de orquestación de propósito general, fuera de `PromptFramework` porque no son piezas componibles de la jerarquía `Prompt → Profile → RuleSet → Rules`: no fijan el comportamiento de un agente, sino el protocolo de un colectivo de agentes sobre un artefacto. Incluye su `README.md` con la forma de invocación y el catálogo de marcos.
- **Marco `Base/Mesa-Evaluadora.md`** — ciclo cerrado de revisión, veredicto, corrección y verificación sobre la cadena `spec → plan → tareas → código/pruebas`, genérico respecto de lenguaje, framework y herramienta de orquestación. Define: contrato de entrada obligatorio (§2, con `decisiones_cerradas` y presupuesto); escala de evidencia E1–E4 más el nivel C de conjetura, que solo habilita preguntas y nunca parches (§3); coherencia como métrica de cinco condiciones chequeables mecánicamente antes de convocar a nadie (§3, §5.1); panel armado por caso —núcleo permanente de cuatro roles, catálogo variable activado por señal citada con ubicación, y agentes ad hoc con carta de mandato (§4.1)—; informes independientes y a ciegas, con solicitud de convocatoria en caliente para lo que caiga fuera del mandato (§5.2); jurado de cinco jueces con funciones objetivo diferenciadas, voto por hallazgo con fundamento, quórum, veto acotado y perito sin voto (§4.3, §5.3); cuerpo auditor que diseña parches con texto exacto y no aprueba los propios (§4.4, §5.4); reparación en la capa de origen y propagación explícita a los artefactos derivados (§1, §5.5); verificación posterior con reversión automática ante regresión (§5.6).
- **Escalada por excepción y condición de corte** — lista cerrada de siete disparadores de consulta al usuario, con formato obligatorio de escalada (pregunta cerrada, opciones, recomendación fundada y comportamiento por defecto ante ausencia de respuesta) y entrega agrupada al final del ciclo (§6). El ciclo cierra por agotamiento de hallazgos sobre el umbral, rendimientos decrecientes, presupuesto de ciclos o escalada bloqueante, y emite un bloque de cierre que documenta la composición del panel con sus motivos, los hallazgos aplicados y revertidos, la deuda declarada, las escaladas pendientes y las capas a revalidar (§7).
- Completan el documento los esquemas JSON obligatorios de hallazgo, veredicto y parche (§8), la tabla de salvaguardas contra doce fallas típicas de estos sistemas —teatro deliberativo, anclaje, inflación de hallazgos, consenso vacío, parcheo en la capa equivocada, convocatoria inflada, punto ciego, agente ad hoc sin límites (§9)— y el prompt de arranque de diez reglas no negociables (§10).

---

## [1.12.0] — 2026-08-02

### Agregado

- **Normativa documental `Rules/Rules-Docker-Installer-Guide.md`** — reglas constructivas que debe respetar un agente al redactar una guía `*-Docker-Installer-Guide.md` de un contenedor. A diferencia de las `Rule-*` del framework, que fijan comportamiento del agente, este documento fija la **forma del entregable**: 31 reglas (`RC-01`…`RC-31`) agrupadas en identidad (nomenclatura, frontmatter, familias de identificadores), estructura canónica (las 15 secciones y su orden), procedimientos y operación, reglas del relato, evidencia y honestidad epistémica, y convenciones tipográficas. Completan el documento 12 antipatrones (`A-01`…`A-12`), una checklist de validación, la plantilla mínima que resulta de aplicar las reglas, la tabla de evidencias y la sección de datos no verificados.
- Las reglas se derivaron de un **único documento fuente** —`Repos-Docker/Docker.RunnerGitHub/Guides/Runner-GitHub-Docker-Installer-Guide.md`, 742 líneas—, ya que los otros tres `*-Docker-Installer-Guide.md` del workspace están vacíos. Por eso cada regla lleva marca de confianza **Estructural** (se sostiene sola) o **Inferida** (podría ser rasgo del dominio «runner» y no convención del corpus), y la generalidad queda declarada como dato no verificado. Son compatibles con `Rule-Markdown` y `Rule-Evidences`: concretan en una guía de instalación el principio general que aquellas fijan.

### Pendiente

- La normativa no está dada de alta en `Rules/README.md` ni en la Guía Conceptual: no es una regla atómica componible en RuleSets, de modo que su lugar en los catálogos —o una carpeta propia para normativas de tipo documental— queda por definir.

---

## [1.11.1] — 2026-07-19

### Corregido

- **Actualización de rutas pendiente de 1.11.0**: se reescriben todas las referencias a las rutas anteriores en 13 archivos — cabeceras `> **Invocación**` de los cinco Tool-Prompts movidos, `Tool-Prompts/README.md`, `README.md` raíz, `PromptFramework/README.md`, las cuatro guías de `PromptFramework/Guides/` y `Profiles/Knowledge-Indexing.md`. `Tool-Prompts/Indexado/` pasa a `Tool-Prompts/Indexado-Documentado/`, `Software/Documentar-Fuentes-Software.md` a `Indexado-Documentado/Crear-Documentacion-Fuente-Software.md`, `Software/Actualizar-Documentacion.md` a `Indexado-Documentado/Actualizar-Documentacion.md`, `Infra/Documentar-Servidor.md` a `Infra/Crear-Documentacion-Server.md` e `Infra/Revisar-Seguridad.md` a `Infra/Revisar-Seguridad-Server.md`. El repositorio queda sin referencias rotas.
- **Títulos de los archivos renombrados**: el `#` de nivel 1 de `Crear-Documentacion-Fuente-Software.md`, `Crear-Documentacion-Server.md` y `Revisar-Seguridad-Server.md` seguía nombrando el archivo viejo; ahora coincide con el nombre del archivo.

### Cambiado

- **Catálogo `Tool-Prompts/README.md`**: la sección «Indexado» pasa a «Indexado y documentación» y absorbe las filas de `Crear-Documentacion-Fuente-Software` y `Actualizar-Documentacion`, que estaban listadas bajo «Software» pese a haberse movido de carpeta. «Software» queda con `Derivar-Casos-Prueba`. Se redefinen los dominios de ambas carpetas en la tabla de organización y en el árbol de estructura de `PromptFramework/README.md`.
- **Tabla de Tool-Prompts de la Guía Conceptual** (`Guides/Readme.md`): suma la fila de `Infra/Actualizar-Documentacion-Server.md`, que faltaba desde su alta en 1.11.0.

---

## [1.11.0] — 2026-07-19

### Agregado

- **Tool-Prompt `Tool-Prompts/Infra/Actualizar-Documentacion-Server.md`** — sincronizar la documentación existente de un servidor con su estado real: corregir lo que cambió, completar lo que falta, retirar lo que ya no existe y preservar lo válido. Cierra el par crear/actualizar en `Infra/`, en línea con el par ya existente de indexado. Parámetros: `{destino}` (ubicación de la documentación) y `{servidor}` (deducible de la propia documentación). Profile: Infrastructure-Documentation.

### Cambiado

- **Nomenclatura de los Tool-Prompts de `Infra/` por verbo explícito y objeto acotado**: `Documentar-Servidor.md` → `Crear-Documentacion-Server.md` (la invocación pasa a `de {servidor} en {destino}`) y `Revisar-Seguridad.md` → `Revisar-Seguridad-Server.md`. El sufijo `-Server` deja explícito el objeto auditado y evita la ambigüedad con `Seguridad/Auditoria-Seguridad.md`, que audita un portal web desde su URL.
- **Fusión de `Indexado/` y la rama documental de `Software/` en `Tool-Prompts/Indexado-Documentado/`**: la carpeta agrupa el ciclo completo de indexar y documentar fuentes — `Iniciar-Contexto.md`, `Iniciar-Indexado.md`, `Actualizar-Indexado.md`, `Actualizar-Documentacion.md` y `Crear-Documentacion-Fuente-Software.md` (antes `Software/Documentar-Fuentes-Software.md`). `Software/` queda con `Derivar-Casos-Prueba.md`. La carpeta forma parte de la ruta de invocación, que pasa a `/Tool-Prompts/Indexado-Documentado/...`.
- **Catálogo `Tool-Prompts/README.md`**: la tabla de la categoría Infraestructura refleja los nombres nuevos y suma `Actualizar-Documentacion-Server`.

### Pendiente

- El rebase de rutas de esta reorganización quedó incompleto: las cabeceras `> **Invocación**` de los archivos movidos, la tabla de carpetas y las secciones Indexado/Software de `Tool-Prompts/README.md`, el `README.md` raíz, las guías de `PromptFramework/Guides/` y `Profiles/Knowledge-Indexing.md` siguen citando las rutas anteriores. Se resuelve en una entrada posterior.

---

## [1.10.0] — 2026-07-18

### Agregado

- **Profile `Profiles/Study-Guide-Documentation.md`** — construir guías de estudio: cuerpos documentales formativos sobre una temática, organizados como recorrido de aprendizaje y no como colección de fichas. Fija primero el **marco de referencia** en tres ejes (escenarios, contextos y actores) que el Prompt instancia según el tema, y recién después desarrolla un documento por unidad temática, todos con la misma estructura interna (definición → aplicación por escenario → ejemplos → preguntas guía → criterios de calidad → plantilla comentada). Completan el entregable el mapa conceptual de entrada («estoy acá → qué aplico»), los métodos y marcos alternativos del dominio, los anexos y un README con la ruta de lectura sugerida. La temática, el alcance y el destino los aporta el Prompt.
- **RuleSet `RuleSets/RuleSet-Study-Guide.md`** — Documentation + `Rule-Dual-Audience` + `Rule-Narrative-Voice`: el entregable es prosa extensa destinada a que el lector forme criterio, de modo que suma la doble audiencia (humana y de agentes) y la voz de autoría a las reglas de documentación.
- Alta en los tres catálogos: `Profiles/README.md` (tabla, guía de elección y nota de RuleSets), `RuleSets/Readme.md` (tabla y guía de elección) y las tablas de RuleSets y Profiles de la Guía Conceptual (`Guides/Readme.md`).

---

## [1.9.0] — 2026-07-17

### Agregado

- **Rule `Rules/Rule-Narrative-Voice.md`** — regla atómica y reutilizable que ajusta la voz de la prosa de los entregables: técnica y formal, con ritmo y criterio de autoría humana, eliminando los patrones que delatan texto generado en serie (muletillas de relleno, conectores decorativos encadenados, ritmo de frase uniforme, listas donde va prosa, cierres genéricos, restatear el título de la sección). Aplica solo a las zonas de prosa; las zonas estructuradas (frontmatter, IDs, tablas, matrices, anclas) se mantienen rígidas por `Rule-Dual-Audience` / `Rule-Markdown`. Se suma a `RuleSet-Security-Audit`, con alta en `Rules/README.md`, la Guía Conceptual y la sección «Voz y redacción» del Profile `Web-Security-Audit`.
- **Tool-Prompt `Tool-Prompts/Seguridad/Auditoria-Seguridad.md`** — auditoría de seguridad de un sistema web autenticado **desde su URL pública**, no desde el código fuente: reconocimiento de superficie expuesta, mapeo de funcionalidades y controles de acceso con una cuenta autorizada, pruebas por categoría del catálogo OWASP (Top 10 / WSTG) priorizando técnicas pasivas y de solo lectura, análisis de riesgo (severidad, CVSS, impacto) e informe técnico como **un único archivo Markdown** en `{destino}`, con tabla de contenidos al inicio y anexos embebidos al final del mismo documento. Parámetros: `{URL}`, `{Usuario}`, `{Clave}`, `{destino}` (ruta del `.md`).
- **Cadena de framework para auditoría web**: `Rules/Rule-Security-Testing.md` → `RuleSets/RuleSet-Security-Audit.md` → `Profiles/Web-Security-Audit.md`, con alta en los tres catálogos y en la Guía Conceptual. Las restricciones de autorización (alcance, no destructividad, enmascarado de credenciales, no inventar hallazgos) las fija el Profile.

### Cambiado

- **Agrupación de `Tool-Prompts/` en carpetas por dominio**: `Indexado/`, `Software/`, `BasesDatos/`, `Docker/`, `Infra/` y `Seguridad/`. La carpeta pasa a formar parte de la ruta de invocación (`/Tool-Prompts/Indexado/Iniciar-Contexto.md`); se rebasan las cabeceras `> **Invocación**` de los 10 Tool-Prompts movidos y todas las referencias en READMEs, guías y `Profiles/Knowledge-Indexing.md`. La convención de nombres pasa a `[Categoria]/[Verbo]-[Objeto].md` en `Guides/Develop-Guide.md` y `Guides/How-To.md`.
- **`Infra/` y `Seguridad/` se separan por objeto auditado, no por disciplina**: `Infra/Revisar-Seguridad.md` revisa la postura de un servidor o red desde adentro (Infrastructure-Audit); `Seguridad/Auditoria-Seguridad.md` audita un portal web autenticado desde su URL (Web-Security-Audit). Criterio documentado en `Tool-Prompts/README.md`.
- **Catálogo `Tool-Prompts/README.md`**: la tabla única pasa a una tabla por categoría, más una tabla de carpetas con su dominio.

---

## [1.8.1] — 2026-07-16

### Cambiado

- **Base de rutas del framework**: el repositorio se renombró a `IA.Prompts` y se movió bajo `/IA`, por lo que todas las referencias absolutas pasan de `/IA.Prompting.Templates` a `/IA/IA.Prompts` (165 referencias en 41 archivos). La convención sigue siendo la misma: rutas absolutas desde la raíz del workspace, documentada en `Guides/Develop-Guide.md`.
- `PromptFramework/README.md`: la raíz del árbol de estructura y `Tool-Prompts/README.md`: el ejemplo de indexado federado, ambos usan el nombre nuevo `IA.Prompts`.

### Corregido

- **Catálogo de Examples**: `Examples/README.md` listaba 12 ejemplos de los que sólo 2 existían en el repositorio (los prompts reales migraron a los repositorios de su dominio). Se eliminan las 10 filas rotas y el catálogo queda en `Example-Auditoria` y `Example-Mantener-Guias`. Se sincronizan la tabla de Examples de `Guides/Readme.md` y el «Ejemplo 3» de `Guides/User-Guide.md`, que citaban `Example-Documentar-Infra.md` (inexistente). El repositorio queda sin referencias rotas.

---

## [1.8.0] — 2026-07-14

### Agregado

- **Tool-Prompt `Tool-Prompts/Documentar-Fuentes-Software.md`** — evalúa y documenta una pieza de software de cualquier escala (proyecto, solución multi-proyecto, workspace o conjunto de soluciones: librerías, webs, REST APIs, apps móviles, bases de datos, batch) conforme al Marco de Documentación. Estrategia en 5 fases: indexar (`{destino}/ia-db` vía Knowledge-Indexing) → clasificar (`system-map` + `docs-manifest.yaml` con `type` por pieza, Marco §7) → documentar por pieza con subagentes → nivel solución (C4, runtime views, ADRs reconstruidos) → consolidar (gap documental + sincronización de la ia-db). Parámetros: `{origen}`, `{destino}` (default `<origen>.Documentacion`), `{conexiones}` (solo lectura) y `{énfasis}` (flujos QA con datos, snippets/SDD, guías de implementación).
- **Profile `Profiles/Solution-Documentation.md`** (RuleSet Solution-Documentation) — orquestador documental: aplica el Marco como **política raíz** (§2.2), define la estructura de destino (`{destino}/ia-db` + `<nombre>-docs/` según §5.2, con adaptación declarada: la doc de pieza se espeja en `pieces/<pieza>/` porque el origen no se modifica), delega por `type` de pieza en los Profiles especializados (`Knowledge-Indexing`, `Database-Documentation`, `QA-Test-Design`) y fija puntos de control de deriva por fase.
- **Rule `Rules/Rule-Dual-Audience.md`** — documentación de doble audiencia: cara humana (resumen ejecutivo, narrativa de flujos de punta a punta con datos sintéticos, analogías, preguntas guía) y cara agente (frontmatter YAML, IDs estables, anclas predecibles, diagramas como código, bloques `entradas/salidas/validaciones`, snippets con procedencia), con coherencia entre caras (única fuente de verdad).
- **Rule `Rules/Rule-Drift-Control.md`** — control de deriva de agentes: contrato de ejecución (objetivo, alcance, rutas de escritura, presupuesto), **sensores de deriva** (alcance, escritura, objetivo, invención, presupuesto, profundidad) con acción por señal, puntos de control por fase, re-anclaje/corte y reporte de derivas.
- **RuleSet `RuleSets/RuleSet-Solution-Documentation.md`** — Documentation + `Rule-Dual-Audience` + `Rule-Drift-Control`; mantiene el consumo de tokens proporcional (las tareas de documentación simples siguen usando Documentation).
- Todo registrado en `Rules/README.md`, `RuleSets/Readme.md`, `Profiles/README.md`, `Tool-Prompts/README.md`, las tablas de la Guía Conceptual y el uso rápido del README raíz.

### Cambiado

- `Profiles/README.md`: la nota final sobre RuleSets reconoce la excepción de `Solution-Documentation` y su rol de orquestación formalizada.

### Corregido

- `RuleSets/RuleSet-Documentation.md`: la enumeración de Profiles que aplican el RuleSet estaba desactualizada desde 1.7.0 — se agregan `Database-Documentation` y `QA-Test-Design`, y se referencia `RuleSet-Solution-Documentation` como extensión para documentación orquestada.

---

## [1.7.0] — 2026-07-14

### Agregado

- **Profile `Profiles/Database-Documentation.md`** (RuleSet Documentation) — documenta una base de datos de forma regenerable: introspección del esquema real (`information_schema` / catálogo) → diccionario de datos + modelo ER como código dbml, enriquecidos con semántica de negocio, con PII y retención marcadas, **solo lectura y sin credenciales ni datos**. Instancia los `doc_type` `data-dictionary` y `er-model` del manifiesto (Marco §12.2).
- **Profile `Profiles/QA-Test-Design.md`** (RuleSet Documentation) — deriva **casos y datos de prueba desde el modelo de datos**: a partir del diccionario + ER genera una matriz de casos `TC-` trazables a `RF-`/`RNF-` (equivalencia, valores de borde, integridad referencial, casos negativos) y **fixtures sintéticos PII-safe**, con reporte de gaps de cobertura. Consume `Database-Documentation` como fuente; instancia el `doc_type` `test-data-matrix` (Marco §12.2).
- **Tool-Prompts `Tool-Prompts/Documentar-BaseDatos.md` y `Tool-Prompts/Derivar-Casos-Prueba.md`** — invocación de una línea que reutilizan los Profiles anteriores; siguen el núcleo de 5 secciones y la cabecera `> **Invocación**`.
- Los dos Profiles y los dos Tool-Prompts quedan registrados en `Profiles/README.md`, `Tool-Prompts/README.md` y las tablas de la Guía Conceptual.

### Cambiado

- **`Referencias/Marco-Documentacion-Software-v1.md` → v2.2.0** (desde 2.0.0): añade §13 (extracción de piezas de código representativas: transclusión / copia verificada con procedencia), §14 (documentación de BD → diccionario + ER en dbml) y §15 (derivación de casos y datos de prueba desde el modelo de datos, para QA); fichas `A.18 dbml` y `A.19 ISO/IEC/IEEE 29119`; nuevos `doc_type` (`data-dictionary`, `er-model`, `test-data-matrix`) y artefactos en `03-data/`; validaciones de CI (dbml renderizable, frescura de snippets). El checklist operativo pasa a §16. Los Profiles y Tool-Prompts nuevos operacionalizan §14 y §15.

---

## [1.6.0] — 2026-07-14

### Agregado

- **Sección `## Uso por agentes automáticos` en las cinco guías**, adaptada al rol de cada una:
  - `Readme.md` (Guía Conceptual) — cómo el agente resuelve la cadena `Profile → RuleSet → Rules` al recibir un prompt y cuándo consultar la Referencia rápida.
  - `How-To.md` — flujo «De una idea a un Tool-Prompt» en 5 pasos (elegir capa de comportamiento → núcleo de 5 secciones → forma de Tool-Prompt → dónde guardarlo → actualizar artefactos).
  - `User-Guide.md` — validaciones de estructura que el agente aplica antes de ejecutar un prompt (núcleo de 5 secciones, entregables en `Solicitudes`, jerarquía, restricciones explícitas).
  - `Develop-Guide.md` — **checklist único de actualización** por pieza (Rule, RuleSet, Profile, Template, Example, Tool-Prompt): archivo + catálogos + tablas de la Guía Conceptual. Los «Después:» del How-To y los procesos de la propia guía ahora remiten acá.
  - `Token-Optimization.md` — prácticas que el agente aplica por defecto (carga proporcional, ia-db antes que el repositorio, recuperación incremental, sincronización al cierre).
- **`Examples/Example-Mantener-Guias.md`** — prompt de mantenimiento de las guías (agregar las secciones de agentes automáticos y revisar coherencia); referencia `RuleSet-Documentation` directo. Registrado en el catálogo de Examples y en la Guía Conceptual.
- **Carpeta `Referencias/`** — documentación de referencia externa al framework, fuente de características para prompts (no define comportamiento del agente). Incluye su `README.md` de catálogo y `Marco-Documentacion-Software-v1.md` (marco de documentación de soluciones de software multi-proyecto). Enlazada desde el README raíz.

### Cambiado

- **Deduplicación de catálogos**: la tabla de selección de Profiles (duplicada en `How-To.md` y `User-Guide.md`, con descripciones extensas en esta última) y la tabla de Tool-Prompts de `User-Guide.md` se reemplazan por referencias a sus catálogos (`Profiles/README.md` y `Tool-Prompts/README.md`) — un dato vive en un solo lugar.
- `Token-Optimization.md` ya no cita la ia-db de `Discord.Bot.Moderador.Core` como implementación de referencia (ruta externa al repositorio); la resolución es genérica: `<proyecto>/ia-db` o `/ia-db` según `Rule-Indexing.md`.
- Guía Conceptual: descripción de Examples ampliada (distingue `Example-*` pulidos de prompts reales) con enlace al catálogo completo.

### Corregido

- **Restos de «Resultado esperado»** en `User-Guide.md`: la estructura de prompt y los ejemplos completos aún mostraban la sección eliminada en 1.5.0; los entregables quedan dentro de `# Solicitudes`.

---

## [1.5.0] — 2026-07-14

### Cambiado

- **Núcleo de 5 secciones** como estructura canónica de todo prompt: `Contexto · Objetivo · Solicitudes · Restricciones · Framework (Profile)`. Se elimina la sección «Resultado esperado» (los entregables pasan a `Solicitudes` como tareas verificables con ruta) y «Observaciones» queda como nota opcional. Propagado a `Templates/` (con **pregunta guía embebida** por sección), `Tool-Prompts/` y `Examples/`.
- **RuleSets reorganizados como pura lista de Rules**: se quitan las secciones `## Énfasis` y `## Criterios de calidad` (su intención vive en los Profiles). Cada RuleSet carga **solo las Rules que su dominio necesita**, para que el consumo de tokens sea proporcional a la tarea. Nueva composición: Default = `All, Workflow, Evidences, Markdown`; Documentation = Default + `Documentation, Indexing, Agents`; Development = Default + `Agents`; Audit = Default + `Indexing, Agents`.
- **Tool-Prompts normalizados**: los cuatro «clásicos» (`Documentar-Servidor`, `Documentar-Docker`, `Actualizar-Documentacion`, `Revisar-Seguridad`) adoptan la cabecera `> **Invocación**` + tabla de parámetros y el núcleo de 5 secciones, igualando a los operativos de indexado.
- **Examples**: cabecera `> **Uso**` en todos; los `Example-*` reutilizan Profile; los prompts reales de análisis simple pasan a referenciar `RuleSet-Lean`.
- **Guía `Guides/Quick-User-Guide.md` renombrada a `Guides/How-To.md`** y generalizada: además de las frases por sección, incorpora una parte «Extender el framework» con esqueletos copy-paste para crear Rules, RuleSets, Profiles y Tool-Prompts.
- **README raíz** reescrito con el método de trabajo **idea → Tool-Prompt**.

### Agregado

- **`RuleSets/RuleSet-Lean.md`** — tier liviano (`Rule-All` + `Rule-Workflow`) para tareas simples o de análisis rápido.
- **`Templates/README.md`** (antes vacío) y **`Examples/README.md`** — catálogos de sus carpetas.

### Corregido

- **Carpeta fantasma `PromptFramework/Prompts/`**: no existía, pero README, Guía Conceptual y User-Guide la citaban. Se elimina toda referencia; los prompts predefinidos son Tool-Prompts en `/Tool-Prompts/`.

---

## [1.4.0] — 2026-07-12

### Agregado

- **Guía `Guides/Quick-User-Guide.md`** — guía rápida para escribir un prompt leyendo de arriba hacia abajo, sección por sección (`Contexto` → `Objetivo` → `Solicitudes` → `Restricciones` → `Framework` → `Resultado esperado` → `Observaciones`). Cada sección incluye definición, pregunta guía y frases de ejemplo para copiar y adaptar.
- `Templates/README.md` — placeholder de catálogo de la carpeta de Templates.

---

## [1.3.0] — 2026-07-12

### Agregado

- **READMEs de catálogo por carpeta** con tabla de selección rápida (jerarquía `Prompt → Profile → RuleSet → Rules`):
  - `Profiles/README.md` — catálogo de los 7 Profiles con RuleSet asociado y criterio de elección.
  - `RuleSets/Readme.md` — catálogo de los 4 RuleSets, qué extienden y cuándo usarlos.
  - `Rules/README.md` — catálogo de las 7 Rules atómicas y su ámbito de aplicación.
  - `Prompts/README.md` — placeholder de la carpeta de Prompts.
- **Ejemplos** (`/Examples/`):
  - `Consulta-Ciclo-Inicio-Server.md` — comportamiento de Docker ante ciclos de apagado/encendido del host y propuesta de servicio de energía ininterrumpida (UPS/SAI).
  - `Reconfiguracion-IP-Host.md` — reconfiguración de IP propia del contenedor `portainer` siguiendo el modelo de `discord-bot-moderador`.

---

## [1.2.0] — 2026-07-11

### Eliminado

- **`Parameters/`** (`Parameters.md`, `Repositories.md`, `Paths.md`, `Variables.md`): se elimina el sistema de parámetros. El contexto específico de cada proyecto se aporta ahora en el propio prompt; la jerarquía queda en `Prompt → Profile → RuleSet → Rules`.

### Cambiado

- Documentación, Profiles, Templates, Prompts, Examples y Tool-Prompts actualizados: removidas las secciones `## Parameters`/`## Parámetros` y toda referencia a la carpeta `Parameters/` (orden de búsqueda de la ia-db, límites de agentes y exclusiones de indexado ya no la citan).

---

## [1.1.0] — 2026-07-11

### Agregado

- **Tool-Prompts** (`/Tool-Prompts/`): prompts-herramienta de invocación en una línea.
  - `Iniciar-Indexado.md` — genera la base de conocimiento `ia-db` de uno o más proyectos. Modo proyecto (`<proyecto>/ia-db`) y modo workspace federado (`/ia-db` en la raíz, un índice por proyecto, subagentes en paralelo).
  - `Actualizar-Indexado.md` — sincronización incremental de una ia-db a partir de su manifiesto (solo índices afectados).
  - `Iniciar-Contexto.md` — arranque de chat con contexto mínimo (entrada + 1–2 índices del tema); autónomo: no carga Profiles ni RuleSets.
- **Profile `Knowledge-Indexing.md`**: formaliza la técnica ia-db (génesis: ia-db de Discord.Bot.Moderador.Core) con mejoras: entrada única, manifiesto de generación (alcance, fuentes, fecha, versión, prompt generador → base regenerable), federación multi-proyecto, presupuestos de tamaño por índice y exclusiones de escaneo (`.git`, dependencias, artefactos de build, binarios, la propia ia-db, patrones de `.gitignore`).
- **Rule `Rule-Workflow.md`**: ciclo diagnosticar → planificar → ejecutar → validar → reportar, con estructura fija de reporteo (Diagnóstico / Plan / Decisiones / Resultado / Pendientes).
- **Rule `Rule-Agents.md`**: asignación de subagentes autoajustada a la tarea (tabla de dimensionamiento, una responsabilidad por subagente, agregación con verificación).
- **Guía `Guides/Token-Optimization.md`**: principios y prácticas de optimización de consumo de tokens; racional de la técnica ia-db.
- `Parameters/Paths.md`: sección «Framework» con la base parametrizada y campo de exclusiones de indexado adicionales.
- `CHANGELOG.md` (este archivo).

### Cambiado

- **Referencias**: todas las citas de componentes usan rutas absolutas desde la raíz del workspace con base `/IA.Prompting.Templates` (88 referencias en 23 archivos). Convención documentada en `Develop-Guide.md`.
- **Rules condensadas** (1.172 → 309 líneas, −74 %): eliminadas secciones «Principios» redundantes y solapamientos entre reglas; cada concepto vive en una sola regla.
- **Profiles condensados** (1.008 → 327 líneas, −68 %): removido lo ya impuesto por las Rules (evidencias, base de conocimiento, generalidades de diagramas); listas convertidas en tablas por dimensión.
- La cadena por prompt (Profile + RuleSet + Rules) baja de ~1.430 a ~415 líneas (−71 %).
- READMEs y guías actualizados: Tool-Prompts, nuevo Profile, nueva guía y tablas de componentes.

### Eliminado

- `Rules/Rule-Tasks.md` y `Rules/Rule-Execution.md` — fusionadas en `Rule-Workflow.md` (RuleSets y guías actualizados).

---

## [1.0.0] — inicial

- Framework base: Parameters, Rules (7), RuleSets (4), Profiles (6), Templates, Prompts y Examples, con jerarquía Prompt → Profile → RuleSet → Rules.
