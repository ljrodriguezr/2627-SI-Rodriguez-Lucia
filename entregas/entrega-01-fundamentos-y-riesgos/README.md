# Entrega 01 — Fundamentos y Riesgos

- **Carpeta:** `entregas/entrega-01-fundamentos-y-riesgos/`
- **Estado:** Secciones 1, 2 y 3 generadas, informe consolidado recuperado y materiales de exposición preparados. Pendientes: grabar el video, insertar su enlace, confirmar Anexo 2 y plantilla oficial UEA, revisión final y publicación en GitHub.
- **Organización seleccionada:** **AMAZONTECH S.A.S.** (**AMAZONTECH**), completamente ficticia (28 empleados, 180 clientes digitales activos, 7 áreas funcionales, 3 perfiles de TI).
- **Alcance en la metodología incremental:** **Secciones 1, 2 y 3** de la [Guía de Prácticas #01](../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf).

## Avances Documentales Registrados

| Archivo | Alcance cubierto | Estado |
| --- | --- | :---: |
| [evidencias/01_contexto_organizacional.md](evidencias/01_contexto_organizacional.md) | Numerales **1.1 y 1.2**: descripción general, actividad económica, estructura (28 empleados / 7 áreas / 3 perfiles TI), usuarios internos y externos (180 clientes digitales), servicios, sistemas, conectividad lógica y necesidades de seguridad. | Completado (aprobado) |
| [evidencias/02_inventario_y_clasificacion_activos_cid.md](evidencias/02_inventario_y_clasificacion_activos_cid.md) | Numerales **1.3 y 1.4**: inventario de **25 activos** (`ACT-01` a `ACT-25`) en las 9 categorías obligatorias, clasificación CID (escala 1–3), total `C+I+D`, criticidad y justificación individual (⚪ Juicio del analista). | Completado (aprobado) |
| [evidencias/03_diagrama_general_entorno_inicial.md](evidencias/03_diagrama_general_entorno_inicial.md) | Numeral **1.5**: diagrama general del entorno tecnológico inicial en Mermaid, mapeo de `ACT-01` a `ACT-25`, controles existentes vs. pendientes y explicación técnica. | Completado (aprobado) |
| [evidencias/diagrama_infraestructura_amazontech.drawio](evidencias/diagrama_infraestructura_amazontech.drawio) | Numeral **1.5**: versión editable del diagrama de infraestructura en Draw.io. | Completado (aprobado) |
| [evidencias/diagrama_infraestructura_amazontech.png](evidencias/diagrama_infraestructura_amazontech.png) | Numeral **1.5**: versión visual PNG de alta resolución con leyenda y advertencia académica. | Completado (aprobado) |
| [documento/SECCION_02_FUNDAMENTOS_SEGURIDAD.md](documento/SECCION_02_FUNDAMENTOS_SEGURIDAD.md) | **Sección 2 (2.1–2.3, 2.5 y bibliografía APA 7)**: los 8 fundamentos aplicados a AMAZONTECH, estándares verificados (ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0 y CIS Controls v8 IG1), 12 medidas físicas y lógicas (existentes vs. propuestas), justificación preliminar y referencias oficiales. | Completado (aprobado) |
| [documento/SECCION_03_GESTION_DE_RIESGOS.md](documento/SECCION_03_GESTION_DE_RIESGOS.md) | **Sección 3 (3.1–3.4)**: 13 amenazas internas/externas, 7 perfiles de atacantes, metodología 5×5, resumen de 30 riesgos (`R-01` a `R-30`), mapa de calor en Markdown, priorización y riesgo prioritario para video (`R-01`). | Generado (revisión final pendiente) |
| [evidencias/04_tablas_controles_y_matriz_riesgos.md](evidencias/04_tablas_controles_y_matriz_riesgos.md) | Numeral **2.4** (tabla relacional de 25 activos conservada intacta) + **3.3** (matriz de **30 riesgos** con 16 columnas, mapa de calor 5×5 y resumen estadístico). | Generado (revisión final pendiente) |
| [evidencias/06_mapa_calor_riesgos.png](evidencias/06_mapa_calor_riesgos.png) | Mapa de calor 5×5 en PNG de alta calidad con todos los IDs de riesgo (`R-01` a `R-30`), leyenda, ejes y riesgo prioritario `R-01★`. | Generado (revisión final pendiente) |
| [evidencias/07_plan_tratamiento_riesgos.md](evidencias/07_plan_tratamiento_riesgos.md) | Hoja de ruta en 3 horizontes (0–30 días, 1–3 meses y 3–6 meses), costos académicos estimados (`$6,800 USD`), KPIs, beneficios y riesgo inicial vs. residual estimado. | Generado (revisión final pendiente) |
| [evidencias/matriz_riesgos_amazontech.xlsx](evidencias/matriz_riesgos_amazontech.xlsx) | Matriz editable en Excel con 3 hojas (`Matriz_Riesgos`, `Mapa_Calor_5x5`, `Resumen`) y fórmulas dinámicas (`P×I`, clasificación y conteos). | Generado (revisión final pendiente) |
| [evidencias/05_registro_procedencia_datos.md](evidencias/05_registro_procedencia_datos.md) | Convención de etiquetas (`🟢`, `🟣`, `🟢🟣`, `⚪`), trazabilidad de datos ficticios y plausibilidad, juicios del analista y fuentes públicas verificadas. | Completado (aprobado) |

### Documentos pendientes de incorporación externa
- **Anexo 2:** no disponible en el repositorio (sin contenido inventado).
- **Plantilla oficial del Formato UEA:** no disponible en el repositorio (pendiente para el informe formal consolidado).

## Secciones de la Guía Cubiertas

### Sección 1. Caracterización del entorno organizacional y activos de información
- **1.1.** Selección del entorno organizacional ficticio o realista. *(Completado — AMAZONTECH)*
- **1.2.** Descripción del contexto general. *(Completado — ver `evidencias/01_contexto_organizacional.md`)*
- **1.3.** Identificación de los principales activos de información. *(Completado — 25 activos en `evidencias/02_inventario_y_clasificacion_activos_cid.md`)*
- **1.4.** Clasificación de activos según criterios CID. *(Completado — escala 1–3 y criticidad en `evidencias/02_inventario_y_clasificacion_activos_cid.md`)*
- **1.5.** Diagrama general del entorno tecnológico (Mermaid, Draw.io editable y PNG de alta resolución). *(Completado)*

### Sección 2. Análisis de fundamentos, modelos y estándares de seguridad informática
- **2.1.** Conceptos básicos aplicados al escenario (8 fundamentos). *(Completado — aprobado)*
- **2.2.** Relación con modelos o estándares de seguridad (ISO/IEC 27001:2022, ISO/IEC 27002:2022, NIST CSF 2.0 y CIS Controls v8 IG1). *(Completado — aprobado)*
- **2.3.** Identificación de medidas de seguridad física y lógica (12 medidas diferenciando existentes vs. propuestas). *(Completado — aprobado)*
- **2.4.** Tabla relacional de 25 activos mapeada a estándares. *(Completado — aprobado)*

### Sección 3. Gestión del riesgo, amenazas y vulnerabilidades
- **3.1.** Identificación de 13 amenazas internas y externas. *(Completado — ver `documento/SECCION_03_GESTION_DE_RIESGOS.md`)*
- **3.2.** Caracterización conceptual de 7 perfiles de atacantes. *(Completado — ver `documento/SECCION_03_GESTION_DE_RIESGOS.md`)*
- **3.3.** Matriz básica de riesgos 5×5 (**30 riesgos: `R-01` a `R-30`** — **6 Críticos, 14 Altos, 8 Moderados, 2 Bajos**) y mapa de calor (Markdown, PNG y Excel). *(Generado — revisión final pendiente)*
- **3.4.** Priorización definitiva de riesgos, riesgo prioritario para el video (`R-01★`) y plan de tratamiento en 3 horizontes (0–30 días, 1–3 meses, 3–6 meses). *(Completado — ver `evidencias/07_plan_tratamiento_riesgos.md`)*

## Estructura de Carpetas

- [documento/](documento/): Informe de avance en formato UEA correspondiente a las secciones 1, 2 y 3.
- [presentacion/](presentacion/): Diapositivas de apoyo para la exposición de la Entrega 01.
- [guion-video/](guion-video/): Guion cronometrado para la grabación del avance.
- [evidencias/](evidencias/): Diagrama general del entorno, tablas relacionales y matriz de riesgos.


## Informe consolidado y materiales de exposición

| Material | Enlace | Estado |
|---|---|---|
| Informe PDF (52 páginas) | [INFORME_AVANCE_01.pdf](documento/INFORME_AVANCE_01.pdf) | Generado, formato provisional |
| Informe Word | [INFORME_AVANCE_01.docx](documento/INFORME_AVANCE_01.docx) | Editable |
| Informe Markdown | [INFORME_AVANCE_01.md](documento/INFORME_AVANCE_01.md) | Fuente |
| Diez diapositivas | [PDF](presentacion/DIAPOSITIVAS_AVANCE_01.pdf) / [Markdown (Marp)](presentacion/DIAPOSITIVAS_AVANCE_01.md) | Generado |
| Guion cronometrado | [Markdown](guion-video/GUION_EXPOSICION_AVANCE_01.md) / [PDF](guion-video/GUION_EXPOSICION_AVANCE_01.pdf) | Duración prevista 6:05 |
| Video | **[PEGAR ENLACE REAL AQUÍ DESPUÉS DE GRABAR]** | Pendiente |

## Correspondencia con la rúbrica

| Criterio | Puntos máximos | Evidencia |
|---|---:|---|
| Organización, activos y diagrama | 2 | EV-01 a EV-05 |
| Fundamentos, estándares y controles | 1 | Sección 2 y EV-07 |
| Gestión de riesgos y priorización | 3 | EV-07, EV-09, EV-10, Excel |
| Informe y evidencias | 1 | Informe PDF/Word y anexos |
| Diapositivas y guion | 1 | Presentación PDF y guion Markdown |
| Video | 1 | Pendiente de grabación y enlace |
| Organización del repositorio | 1 | Verificar publicación, acceso público y enlaces |

Los puntos son máximos de la rúbrica, no una calificación otorgada.

## Lista de comprobación antes de enviar en el EVA

- [x] Materiales de las secciones 1–3 en las carpetas correspondientes.
- [x] Informe, presentación y guion disponibles.
- [ ] Revisar el informe completo, especialmente las tablas densas, y confirmar formato UEA/Anexo 2.
- [ ] Grabar un video real de 5 a 7 minutos y sustituir el marcador de enlace.
- [ ] Verificar acceso al video para el docente.
- [ ] Actualizar Graphify cuando esté disponible.
- [ ] Revisar datos sensibles y referencias; publicar cambios en GitHub.
- [ ] Abrir la carpeta de Entrega 01 en una ventana de incógnito.
- [ ] Entregar únicamente enlace directo de GitHub en el EVA y confirmar el estado de envío.
