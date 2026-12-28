# Fundamentos de seguridad informática, análisis del entorno organizacional y gestión de riesgos de AMAZONTECH

**UNIVERSIDAD ESTATAL AMAZÓNICA (UEA)**  
*Carrera de Ingeniería en Telecomunicaciones e Informática (según guía oficial)*

| Dato de Carátula | Detalle |
| --- | --- |
| **Asignatura** | Seguridad Informática |
| **Código** | `UEA-L-UFPTI-015` |
| **Práctica** | Guía de Prácticas #01 (`N° Práctica: 1`) — Prácticas experimentales de escritorio (32 horas) |
| **Actividad** | Práctica Experimental — Entrega 01 (Secciones 1, 2 y 3) |
| **Estudiante** | Lucía Rodríguez |
| **Modalidad** | Individual |
| **Empresa ficticia** | AMAZONTECH S.A.S. (AMAZONTECH) |
| **Periodo Académico** | *Pendiente (campo en blanco en la guía oficial)* |
| **Ambiente / Docente** | *Pendiente (no especificado en la guía oficial)* |
| **Fecha de elaboración** | Diciembre de 2026 |

> **Advertencia académica:** *Modelo académico de una organización ficticia. No representa la infraestructura real de ninguna empresa.* Los escenarios, riesgos y costos estimados corresponden a una simulación educativa sin ejecución de pruebas ni ataques contra sistemas reales.

> **Nota de formato:** Elaborado provisionalmente en papel **A4**, tipografía **Times New Roman 12 pt**, márgenes de **2,54 cm**, interlineado **1,5** y texto **justificado**, mientras se incorpora la **plantilla oficial del Formato UEA** y el **Anexo 2** (ambos pendientes en el repositorio).

<!-- PAGE_BREAK -->

## Datos Informativos

| Campo | Información | Origen |
| --- | --- | :---: |
| **Institución** | Universidad Estatal Amazónica (UEA) | 🟢 |
| **Unidad de Organización Curricular / Campo** | Profesional / Profesional | 🟢 |
| **Asignatura y código** | Seguridad Informática (`UEA-L-UFPTI-015`) | 🟢 |
| **Documento base** | `guia/Guia_Practicas_01_Seguridad_Informatica.pdf` (Unidad N° 4 en encabezado; consolida semanas 1 a 15) | 🟢 |
| **Repositorio del proyecto** | `2627-SI-Rodriguez-Lucia` | 🟢 |
| **Entrega documentada** | Entrega 01 — Fundamentos y Riesgos (Secciones 1, 2 y 3) | 🟢 |
| **Entorno organizacional** | **AMAZONTECH S.A.S.** (sede única ficticia en Puyo, Pastaza; 28 empleados, 7 áreas, 3 perfiles TI, 180 clientes digitales) | 🟣 |
| **Estado de documentos externos** | Anexo 2 y plantilla oficial del Formato UEA: **pendientes de incorporación** | 🟢 |
| **Cumplimiento ético y legal** | Actividad exclusivamente documental; sin contraseñas, tokens, datos personales, IPs reales ni pruebas activas | 🟢 |

### Convención de Etiquetas de Trazabilidad

| Etiqueta | Significado |
| :---: | --- |
| 🟢 (`[Verif.]`) | **Público verificado:** guía oficial UEA, normativa, estándares técnicos y fuentes públicas verificables. |
| 🟣 (`[Fict.]`) | **Dato ficticio generado:** atributos internos de la organización ficticia AMAZONTECH. |
| 🟢🟣 (`[Mixto]`) | **Dato mixto:** estándares o tecnologías reales combinados con parámetros ficticios del caso. |
| ⚪ (`[Analista]`) | **Juicio del analista:** valoraciones CID, análisis de amenazas, puntuaciones de riesgo `P × I`, priorización y estimaciones académicas. |

## Índice de Contenidos

- **1.** Introducción
- **2.** Objetivos (General y Específicos)
- **3.** Metodología de Trabajo
- **4.** Desarrollo
  - **4.1.** Sección 1: Caracterización del Entorno Organizacional y Activos de Información
  - **4.2.** Sección 2: Fundamentos, Modelos, Estándares y Controles de Seguridad Informática
  - **4.3.** Sección 3: Gestión del Riesgo, Amenazas, Vulnerabilidades y Priorización
- **5.** Resultados Obtenidos
- **6.** Conclusiones Parciales
- **7.** Recomendaciones
- **8.** Referencias Bibliográficas (APA 7.ª Edición)
- **9.** Anexos (Anexo A: Índice de Evidencias · Anexo B: Anexo 2 pendiente · Anexo C: Plantilla UEA pendiente)

**Lista de Figuras:** **Figura 1.** Diagrama general del entorno tecnológico inicial de AMAZONTECH (Sección 1.5). **Figura 2.** Mapa de calor de riesgos 5 × 5 de AMAZONTECH (Sección 3.3).

<!-- PAGE_BREAK -->

## 1. Introducción

La seguridad de la información constituye un pilar esencial para la operación de las organizaciones contemporáneas, independientemente de su tamaño o sector económico. En un entorno en el que las pequeñas y medianas empresas (PYMEs) dependen cada vez más de portales web comerciales, bases de datos relacionales, redes locales e inalámbricas y servicios en la nube, la protección de la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad del servicio requiere enfoques estructurados basados en estándares reconocidos (ISO/IEC, 2022a, 2022b; NIST, 2024).

Para organizaciones con recursos humanos y presupuestarios acotados, marcos como **CIS Controls v8** proponen grupos de implementación graduales —en particular el Grupo de Implementación 1 (`IG1`), enfocado en ciberhigiene esencial— que permiten priorizar salvaguardas de alto impacto antes de abordar controles avanzados (Center for Internet Security [CIS], 2021). Asimismo, el **Marco de Ciberseguridad NIST CSF 2.0** organiza los resultados esperados en seis funciones complementarias (*Govern, Identify, Protect, Detect, Respond, Recover*), facilitando la alineación entre dirección y operación técnica (NIST, 2024). En el contexto ecuatoriano, el tratamiento de datos personales de clientes y empleados se enmarca además en la **Ley Orgánica de Protección de Datos Personales (LOPDP)**, publicada en 2021 como excepción normativa vigente que aplica de forma proporcional a toda entidad (Asamblea Nacional del Ecuador, 2021).

El presente informe consolida la **Entrega 01** del componente práctico-experimental de la asignatura **Seguridad Informática (`UEA-L-UFPTI-015`)** de la Universidad Estatal Amazónica. En ella se desarrollan de forma exclusivamente documental las **Secciones 1, 2 y 3** de la Guía de Prácticas #01 sobre **AMAZONTECH S.A.S.**, una pequeña empresa tecnológica completamente ficticia ubicada en Puyo, Pastaza, con 28 empleados, 7 áreas funcionales, 3 perfiles de TI y 180 clientes digitales activos. Toda la información organizacional fue generada únicamente con fines académicos y no se ejecutaron pruebas, escaneos ni ataques sobre sistemas reales.

## 2. Objetivos

### 2.1. Objetivo General

Caracterizar el entorno organizacional y tecnológico de la empresa ficticia **AMAZONTECH**, analizar los fundamentos, estándares y controles de seguridad informática aplicables, y evaluar sus riesgos mediante una matriz 5 × 5 priorizada y un plan de tratamiento proporcional, como base documental para las entregas incrementales posteriores de la Guía de Prácticas #01.

### 2.2. Objetivos Específicos

1. Documentar el contexto operativo, la estructura organizacional, los servicios, sistemas, conectividad lógica e inventario de **25 activos de información** (`ACT-01` a `ACT-25`) distribuidos en las nueve categorías exigidas, junto con su clasificación CID y el diagrama general del entorno tecnológico inicial (Sección 1).
2. Aplicar los ocho fundamentos de seguridad informática al escenario de AMAZONTECH, relacionándolos con **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022**, **NIST CSF 2.0** y **CIS Controls v8 (IG1)**, y proponer medidas físicas y lógicas diferenciando lo existente básico de lo pendiente (Sección 2).
3. Identificar las principales amenazas internas y externas y caracterizar conceptualmente los siete perfiles de atacantes aplicables a la organización, sin incluir procedimientos de explotación (Sección 3.1 y 3.2).
4. Evaluar **30 escenarios de riesgo hipotéticos** (`R-01` a `R-30`) con una metodología 5 × 5 (`NR = P × I`), representarlos en un mapa de calor, priorizarlos identificando el riesgo central para exposición en video y formular un plan de tratamiento en tres horizontes con riesgo residual estimado (Sección 3.3 y 3.4).

## 3. Metodología de Trabajo

El desarrollo de la Entrega 01 sigue un enfoque **documental, descriptivo, cualitativo-cuantitativo e incremental**, ejecutado estrictamente en escritorio y en entorno académico controlado:

- **Fuentes y trazabilidad:** Cada afirmación se distingue mediante cuatro etiquetas (`🟢` público verificado, `🟣` dato ficticio generado, `🟢🟣` dato mixto y `⚪` juicio del analista). Los códigos de controles y fechas de estándares se verificaron en publicaciones oficiales.
- **Clasificación de activos (Sección 1):** Escala CID de **1 (Bajo)** a **3 (Alto)**, donde `Total = C + I + D` determina la criticidad: **Crítico (8–9)**, **Alto (6–7)**, **Medio (4–5)** y **Bajo (3)**.
- **Mapeo normativo (Sección 2):** Vinculación individual de los 25 activos con controles oficiales de ISO/IEC 27002:2022, CIS Controls v8 (etiquetando explícitamente `IG1` e `IG2`) y NIST CSF 2.0.
- **Evaluación de riesgos (Sección 3):** Matriz **5 × 5** (`Probabilidad 1–5 × Impacto 1–5 = NR 1–25`), clasificando **Crítico (16–25)**, **Alto (10–15)**, **Moderado (5–9)** y **Bajo (1–4)**, con cuatro estrategias de tratamiento (*Mitigar, Transferir, Evitar, Aceptar*).
- **Control ético y de privacidad:** No se emplearon direcciones IP reales, contraseñas, tokens, datos personales reales ni herramientas activas de escaneo o explotación. La información se consolida directamente desde las evidencias aprobadas en `evidencias/` y `documento/` sin alterar cifras ni resultados.

<!-- PAGE_BREAK -->

## 4. Desarrollo

### 4.1. Sección 1 — Caracterización del Entorno Organizacional y Activos de Información

#### 1.1. Selección del Entorno Organizacional

Se selecciona a **AMAZONTECH S.A.S.** (**AMAZONTECH**) como entorno organizacional ficticio de estudio 🟣, correspondiente a la categoría de *pequeña empresa tecnológica* contemplada en el numeral 1.1 de la Guía de Prácticas #01 🟢. La empresa se concibe exclusivamente con fines académicos, sin relación con personas, marcas registradas, instalaciones ni redes reales 🟣.

No se incluyen contraseñas, tokens, datos personales, direcciones IP reales ni información confidencial o reservada 🟢.

---

#### 1.2. Contexto General de AMAZONTECH

##### 1.2.1. Descripción General

| Atributo | Descripción | Origen |
| --- | --- | :---: |
| **Razón social ficticia** | AMAZONTECH S.A.S. | 🟣 |
| **Nombre comercial** | AMAZONTECH | 🟣 |
| **Sector y tamaño** | Pequeña empresa (PYME) del sector tecnológico y comercial | 🟣 |
| **Ubicación ficticia** | Sede única ubicada en una zona comercial ficticia de la ciudad de Puyo, provincia de Pastaza, Ecuador (sin dirección ni coordenadas reales) | 🟣 |
| **Modalidad operativa** | Atención presencial en local comercial y taller técnico, complementada con un canal digital básico (portal web comercial y soporte mediante tickets) | 🟣 |
| **Personal interno** | 28 empleados distribuidos en 7 áreas funcionales | 🟣 |
| **Clientes digitales activos** | 180 clientes activos con cuenta registrada en el portal web | 🟣 |
| **Equipo de TI** | 3 perfiles técnicos dedicados (sin nombres ni datos personales) | 🟣 |
| **Alcance del entorno** | Sede única, sin sucursales remotas ni enlaces WAN entre oficinas | 🟣 |

Según los criterios oficiales de clasificación empresarial utilizados en Ecuador para la categoría de *pequeña empresa* (entre 10 y 49 trabajadores) 🟢, el tamaño ficticio de 28 empleados resulta consistente con la realidad operativa de una PYME tecnológica regional ⚪.

##### 1.2.2. Actividad Económica

AMAZONTECH se dedica a dos líneas principales de negocio 🟣:

1. **Comercialización de tecnología:** venta al por menor y a pequeñas empresas locales de computadores, periféricos, componentes, accesorios de red y suministros informáticos, tanto en mostrador como mediante solicitudes en línea en su portal web. 🟣
2. **Servicios de soporte técnico y mantenimiento:** diagnóstico en taller, instalación de equipos, configuración básica de software y redes locales, y mantenimiento preventivo y correctivo para clientes particulares y corporativos locales. 🟣

##### 1.2.3. Estructura Organizacional

La organización adopta una estructura jerárquica y funcional plana, acorde con una pequeña empresa de 28 empleados 🟣, encabezada por la Gerencia General y apoyada por seis áreas funcionales adicionales (siete áreas en total) 🟣:

**Estructura jerárquica:** Gerencia General (2) supervisa directamente seis áreas funcionales: Administración y Finanzas (4), Talento Humano (2), Ventas y Atención al Cliente (6), Soporte Técnico y Operaciones (7), Logística e Inventario (4) y Tecnologías de la Información — TI (3). **Total: 28 empleados.**

**Composición de los tres perfiles del área de TI (3 empleados):** 🟣

1. **Coordinador de TI y Seguridad (1):** supervisión tecnológica, gestión de proveedores de servicios en la nube, definición de lineamientos internos de seguridad y aprobación de cambios mayores. 🟣
2. **Administrador de Sistemas y Redes (1):** administración del servidor de aplicaciones, servidor de base de datos, respaldos, router/firewall, switch LAN, puntos de acceso Wi-Fi y control de accesos. 🟣
3. **Técnico de Soporte y Mesa de Ayuda (1):** atención de incidentes internos de los 28 empleados, soporte de estaciones de trabajo, gestión operativa de tickets y mantenimiento preventivo del equipamiento interno. 🟣

> **Nota sobre segregación de funciones:** Dado el tamaño reducido del equipo de TI (3 perfiles) 🟣, existe concentración de responsabilidades administrativas y técnicas, lo cual constituye una condición organizacional relevante para la gestión posterior de riesgos y controles ⚪.

##### 1.2.4. Usuarios Internos y Externos

| Tipo de usuario | Grupo / Perfil | Cantidad aproximada | Nivel de interacción tecnológica | Origen |
| --- | --- | :---: | --- | :---: |
| **Interno (no privilegiado)** | Gerencia, Administración y Finanzas, Talento Humano, Ventas, Soporte Técnico y Logística | 25 empleados | Uso diario de estaciones/portátiles, correo, ofimática, ERP ligero, mesa de ayuda y red corporativa (LAN o Wi-Fi). | 🟣 |
| **Interno (privilegiado)** | Área de Tecnologías de la Información (TI) | 3 empleados | Administración de infraestructura, servidores, base de datos, cuentas de usuario, respaldos y configuración de red. | 🟣 |
| **Total de usuarios internos** | **7 áreas funcionales** | **28 empleados** | Acceso autenticado según rol funcional. | 🟣 |
| **Externo (registrado)** | Clientes digitales activos del portal web | 180 clientes | Consulta de catálogo, registro y autenticación, realización de solicitudes/pedidos y seguimiento de garantías o tickets. | 🟣 |
| **Externo (no autenticado)** | Visitantes ocasionales del catálogo público | Variable (no cuantificado) | Navegación de solo lectura sobre productos y datos informativos públicos del portal web. | 🟣 |
| **Externo (comercial/terceros)** | Proveedores y entidades aliadas | Variable (ocasional) | Intercambio documental mediante correo corporativo; sin acceso directo a la red LAN ni a los sistemas internos. | 🟣 |

##### 1.2.5. Departamentos y Funciones

| N.° | Área o departamento | Personal | Funciones principales | Información clave gestionada | Origen |
| :-: | --- | :-: | --- | --- | :-: |
| 1 | **Gerencia General** | 2 | Dirección estratégica, toma de decisiones, firma de contratos, relación con proveedores clave y seguimiento financiero global. *(1 Gerente General, 1 Asistente de Gerencia).* | Contratos, acuerdos comerciales, reportes ejecutivos y presupuestos. | 🟣 |
| 2 | **Administración y Finanzas** | 4 | Contabilidad general, facturación, cuentas por cobrar y pagar, conciliaciones y cumplimiento tributario. *(1 Jefe Administrativo-Financiero, 1 Contador, 1 Asistente Contable, 1 Responsable de Tesorería/Facturación).* | Registros contables, comprobantes fiscales, movimientos financieros y estados de cuenta internos. | 🟣 |
| 3 | **Talento Humano** | 2 | Selección, contratación, gestión de expedientes laborales, control de asistencia y cálculo de nómina. *(1 Responsable de TH, 1 Asistente de TH).* | Expedientes de los 28 empleados, registros de asistencia y nómina. | 🟣 |
| 4 | **Ventas y Atención al Cliente** | 6 | Atención en mostrador y canal digital, cotizaciones, gestión de pedidos del portal web, seguimiento comercial y posventa. *(1 Coordinador Comercial, 3 Asesores Presenciales, 2 Ejecutivos Digitales).* | Datos comerciales de clientes, historial de pedidos, catálogo y precios. | 🟣 |
| 5 | **Soporte Técnico y Operaciones** | 7 | Recepción de equipos, diagnóstico, reparación, instalación en sitio y atención de garantías mediante tickets. *(1 Supervisor, 4 Técnicos de Mantenimiento/Campo, 2 Técnicos de Diagnóstico en Taller).* | Órdenes de servicio, tickets, bitácoras de intervención e información técnica de garantías. | 🟣 |
| 6 | **Logística e Inventario** | 4 | Recepción de mercadería, control de stock en bodega, preparación de entregas y despacho local. *(1 Coordinador de Bodega, 2 Auxiliares de Inventario, 1 Responsable de Despachos).* | Existencias de inventario, movimientos de bodega y guías de despacho. | 🟣 |
| 7 | **Tecnologías de la Información (TI)** | 3 | Operación de servidores, bases de datos, portal web, redes LAN/Wi-Fi, gestión de cuentas, respaldos y seguridad informática básica. *(1 Coordinador de TI y Seguridad, 1 Administrador de Sistemas y Redes, 1 Técnico de Soporte y Mesa de Ayuda).* | Configuraciones de sistemas y red, logs técnicos, cuentas, políticas de acceso y copias de seguridad. | 🟣 |
| — | **Total organizacional** | **28** | Operación integral de la PYME tecnológica. | — | 🟣 |

##### 1.2.6. Servicios Tecnológicos Utilizados

1. **Correo corporativo y ofimática colaborativa en la nube:** mensajería interna y externa, calendarios, documentos compartidos y hojas de cálculo administrativas. 🟢🟣
2. **Portal web comercial:** publicación de catálogo de productos, registro de clientes, recepción de pedidos en línea y panel administrativo interno. 🟢🟣
3. **Gestión interna de inventario y facturación:** operación del ERP ligero para el control de existencias, compras, ventas y facturación local. 🟢🟣
4. **Mesa de ayuda (gestión de tickets):** registro y seguimiento de solicitudes de soporte técnico de clientes externos e incidentes internos. 🟢🟣
5. **Almacenamiento y respaldo externo en la nube:** repositorio secundario destinado a copias de seguridad de la base de datos principal y documentación institucional crítica. 🟢🟣
6. **Almacenamiento compartido local:** carpetas internas en servidor local para intercambio controlado de documentación administrativa y operativa entre áreas. 🟣
7. **Conectividad local e inalámbrica:** red LAN cableada para puestos fijos y servidores, red Wi-Fi corporativa para equipos portátiles/móviles de trabajo y red Wi-Fi de invitados separada para clientes en tienda. 🟢🟣

##### 1.2.7. Sistemas Informáticos Principales

| Sistema | Tipo / Despliegue | Usuarios principales | Función principal | Origen |
| --- | --- | --- | --- | :---: |
| **Portal Web AMAZONTECH** | Aplicación web orientada al cliente (alojada en servidor local simulado) | 180 clientes digitales activos y visitantes públicos | Exhibición de catálogo, creación de cuentas, solicitud de pedidos y consulta de estado de garantías. | 🟣 |
| **Panel Administrativo Web** | Módulo interno restringido de la aplicación web | Ventas (gestión comercial) y TI (soporte técnico) | Administración de productos, precios, stock visible, validación de pedidos y gestión de cuentas web. | 🟣 |
| **Sistema ERP, Inventario y Facturación Ligero** | Aplicación web interna | Administración y Finanzas, Logística, Ventas y Gerencia | Control de compras, inventario en bodega, ventas, emisión y archivo de comprobantes internos. | 🟣 |
| **Plataforma de Mesa de Ayuda (Tickets)** | Aplicación web interna | Soporte Técnico, TI y consultas de Ventas | Apertura, asignación, seguimiento y cierre de órdenes de taller, garantías e incidentes internos. | 🟣 |
| **Sistema de Autenticación Centralizada** | Servicio interno de identidad y control de acceso | 28 empleados (perfiles diferenciados) | Validación de identidad para acceso a red/servicios internos y aplicación básica de roles y permisos. | 🟣 |
| **Módulo de Autenticación y Sesiones Web** | Componente de control de acceso del portal | 180 clientes digitales y personal autorizado | Registro, inicio de sesión, gestión de sesiones y autorización por rol en el portal y panel administrativo. | 🟣 |
| **Base de Datos Relacional Principal (`DB_AMAZONTECH`)** | Motor relacional local (p. ej., PostgreSQL o MySQL/MariaDB por definir en la Sección 5) | Sistemas web internos y administración de TI | Almacenamiento estructurado de clientes, productos, inventario, pedidos, facturación y registros operativos. | 🟢🟣 |
| **Base de Datos de Tickets y Registros de Taller** | Repositorio relacional secundario o esquema lógico separado | Plataforma de Mesa de Ayuda y TI | Historial de órdenes técnicas, diagnósticos, garantías y bitácoras básicas de atención. | 🟣 |

##### 1.2.8. Conectividad Interna y Externa

La infraestructura de red se describe de forma **lógica y conceptual**, sin incluir direcciones IP reales, credenciales ni parámetros sensibles 🟢🟣:

- **Conectividad interna (LAN cableada):** 🟣
  - Basada en un **switch principal administrable** con cableado estructurado hacia las oficinas administrativas, mostrador de ventas, taller de soporte, bodega y área técnica de servidores. 🟣
  - Se proyecta una **segmentación lógica por funciones** (administración/finanzas/TH, ventas/soporte/logística, servidores internos y gestión de TI), cuyo diseño detallado y simulación corresponden a la Sección 6. 🟢🟣
- **Conectividad interna (red inalámbrica Wi-Fi):** 🟣
  - Puntos de acceso inalámbricos distribuidos en la sede única que ofrecen dos entornos lógicos diferenciados: una **red Wi-Fi corporativa** (para portátiles, tablets de inventario/taller y teléfonos corporativos) y una **red Wi-Fi de invitados** (aislada para clientes en sala de espera o atención presencial). 🟣
- **Conectividad externa:** 🟣
  - Un **único enlace a internet empresarial** (simulado en este proyecto) terminado en un **router perimetral con funciones de firewall lógico**. 🟣
  - **Tráfico entrante previsto:** publicación controlada del Portal Web AMAZONTECH orientado a los 180 clientes digitales mediante comunicación cifrada prevista (HTTPS). 🟢🟣
  - **Tráfico saliente:** acceso de los usuarios internos hacia servicios en la nube (correo corporativo, suite ofimática y repositorio de respaldos externos), además de actualizaciones de software. 🟢🟣
  - No existen sedes adicionales ni interconexiones VPN entre oficinas. 🟣

##### 1.2.9. Necesidades de Seguridad Informática

A partir del perfil operativo de AMAZONTECH y en concordancia con los principios rectores de la Guía de Prácticas #01 🟢, se identifican las siguientes necesidades prioritarias de protección ⚪:

1. **Protección de la confidencialidad de datos personales y corporativos:** resguardar la información de los 180 clientes digitales activos, los expedientes laborales/nómina de los 28 empleados, los registros financieros y las configuraciones internas, atendiendo el deber general de protección de datos personales vigente en el país 🟢⚪.
2. **Preservación de la integridad de la información operativa y comercial:** evitar alteraciones no autorizadas o errores en precios, inventario, pedidos en línea, facturación, registros contables y bitácoras de soporte técnico ⚪.
3. **Continuidad y disponibilidad de servicios críticos:** garantizar que el portal web, el ERP ligero, la base de datos principal, el correo corporativo y la conectividad LAN/Wi-Fi se mantengan operativos durante la jornada comercial y en la atención digital ⚪.
4. **Control de acceso y trazabilidad con equipo de TI reducido:** establecer autenticación robusta, separación de roles (usuarios operativos frente a los 3 perfiles privilegiados de TI) y registros de actividad que permitan auditar cambios críticos y mitigar el riesgo derivado de la concentración de funciones ⚪.
5. **Respaldo y capacidad de recuperación ante fallos:** asegurar copias de seguridad periódicas en la nube, protección lógica del entorno frente a fallos de configuración o pérdidas accidentales y capacidad de restauración básica del servicio ⚪.
6. **Seguridad proporcional al tamaño PYME:** implementar medidas técnicas y organizativas sostenibles para una empresa de 28 empleados y 3 técnicos de TI, priorizando primero los activos más críticos ⚪.

<!-- LANDSCAPE_START -->
#### 1.3 y 1.4. Inventario de Activos y Clasificación CID (25 Activos)
##### Metodología de Clasificación CID (1.4)

###### Escala de Valoración por Dimensión 🟢⚪

| Valor | Nivel | Confidencialidad (C) | Integridad (I) | Disponibilidad (D) |
| :-: | --- | --- | --- | --- |
| **1** | **Bajo** | Información pública o de bajo impacto si se divulga. | Alteración menor o fácilmente reversible sin efecto operativo relevante. | Interrupción tolerable por un periodo prolongado sin detener el negocio. |
| **2** | **Medio** | Información interna cuya divulgación causa afectación operativa o reputacional moderada. | Alteración que genera reprocesos, inconsistencias temporales o pérdida parcial de confianza. | Interrupción que afecta parcialmente la productividad o el servicio al cliente. |
| **3** | **Alto** | Información sensible o crítica cuya exposición implica impacto grave legal, financiero o de seguridad. | Alteración o corrupción que compromete transacciones, registros oficiales o controles de seguridad. | Interrupción que paraliza procesos esenciales, ventas o la operación tecnológica. |

###### Regla de Criticidad Total 🟢⚪

El puntaje total se calcula como la suma directa: **`Total = C + I + D`** (rango posible de **3 a 9**).

| Rango (`C + I + D`) | Nivel de Criticidad | Criterio de atención preliminar |
| :-: | :---: | --- |
| **8 a 9** | **Crítico** | Activos esenciales para la continuidad, seguridad de accesos o cumplimiento; requieren prioridad máxima de protección. |
| **6 a 7** | **Alto** | Activos relevantes para la operación diaria o que contienen información interna sensible; requieren controles robustos. |
| **4 a 5** | **Medio** | Activos de soporte operativo con exposición o impacto acotado; requieren controles estándar de higiene de seguridad. |
| **3** | **Bajo** | Activos aislados o de impacto mínimo sobre los procesos institucionales; requieren controles básicos de aislamiento. |

###### Coherencia de Equipos con la Plantilla (28 Empleados) 🟣

| Tipo de equipo | Cantidad ficticia | Asignación por área |
| --- | :-: | --- |
| Estaciones de escritorio administrativas (`ACT-01`) | 14 | Administración y Finanzas (4), Talento Humano (2), Ventas (5), Logística (2), TI — Mesa de Ayuda (1) |
| Computadores portátiles corporativos (`ACT-02`) | 8 | Gerencia General (2), Ventas externo (1), Soporte Técnico supervisor/campo (3), TI — Coordinador y Admin (2) |
| Estaciones técnicas de taller y bodega (`ACT-03`) | 6 | Soporte Técnico — diagnóstico/taller (4), Logística — bodega/despachos (2) |
| **Total de puestos de trabajo** | **28** | Coincide exactamente con los **28 empleados** de las 7 áreas funcionales. |

---

##### Tabla Maestra: Inventario de Activos y Clasificación CID

> **Nota sobre origen del dato:** En todas las filas, la existencia, cantidad y descripción funcional del activo corresponden a un **dato ficticio generado (🟣)**, mientras que las puntuaciones **C, I, D**, el **Total**, la **Criticidad** y la **Justificación** corresponden al **juicio del analista (⚪)**.

| ID | Categoría | Activo | Propietario funcional | Confidencialidad (C) | Integridad (I) | Disponibilidad (D) | Total | Criticidad | Justificación | Origen del dato |
| --- | --- | --- | --- | :-: | :-: | :-: | :-: | :---: | --- | :---: |
| `ACT-01` | Equipos informáticos | Estaciones de trabajo de escritorio de oficinas administrativas (14 unidades) | Administración, Ventas, Talento Humano, Logística y TI | 2 | 2 | 2 | **6** | **Alto** | Acceden a documentos internos, correo y ERP; no deben almacenar copias maestras locales, pero su indisponibilidad simultánea o compromiso afecta la operación diaria administrativa y comercial. | 🟣 Activo / ⚪ CID |
| `ACT-02` | Equipos informáticos | Computadores portátiles corporativos (8 unidades para Gerencia, Ventas, Soporte y TI) | Gerencia General / TI | 3 | 2 | 2 | **7** | **Alto** | Por su movilidad fuera de la sede y uso por perfiles directivos y técnicos de TI, manejan información sensible y accesos privilegiados; pérdida o robo representa alto riesgo de exposición. | 🟣 Activo / ⚪ CID |
| `ACT-03` | Equipos informáticos | Estaciones técnicas de taller, bodega y diagnóstico (6 unidades) | Soporte Técnico y Logística | 1 | 2 | 2 | **5** | **Medio** | Se destinan a pruebas de hardware, diagnóstico y consulta operativa básica sin almacenar datos personales maestros; requieren integridad de herramientas y disponibilidad moderada para atender órdenes. | 🟣 Activo / ⚪ CID |
| `ACT-04` | Servidores | Servidor de aplicaciones web y servicios internos (Portal Web, ERP ligero y Mesa de Ayuda) | TI | 2 | 3 | 3 | **8** | **Crítico** | Aloja los sistemas operativos centrales de venta, inventario y soporte; su alteración compromete la lógica de negocio y su caída interrumpe la atención tanto interna como digital. | 🟣 Activo / ⚪ CID |
| `ACT-05` | Servidores | Servidor de base de datos relacional y archivos compartidos internos | TI | 3 | 3 | 3 | **9** | **Crítico** | Concentra el motor transaccional y las carpetas compartidas de las áreas; un compromiso afecta simultáneamente la confidencialidad, exactitud y continuidad de prácticamente toda la organización. | 🟣 Activo / ⚪ CID |
| `ACT-06` | Bases de datos | Base de datos relacional principal (`DB_AMAZONTECH`: clientes, productos, inventario, pedidos y facturación) | Administración y Finanzas / TI | 3 | 3 | 3 | **9** | **Crítico** | Es el núcleo informativo del negocio; alberga datos personales y comerciales críticos, saldos de stock y registros contables cuya pérdida, fuga o manipulación paralizaría la operación. | 🟣 Activo / ⚪ CID |
| `ACT-07` | Bases de datos | Base de datos de tickets de soporte, garantías y bitácoras de taller | Soporte Técnico y Operaciones | 2 | 2 | 2 | **6** | **Alto** | Registra historiales de reparación, reclamos y garantías; contiene datos de contacto y trazabilidad operativa cuya alteración o indisponibilidad genera reclamos y pérdida de control técnico. | 🟣 Activo / ⚪ CID |
| `ACT-08` | Aplicaciones web | Portal Web AMAZONTECH (catálogo público, carrito y seguimiento de pedidos para 180 clientes) | Ventas y Atención al Cliente | 2 | 3 | 2 | **7** | **Alto** | Aunque el catálogo es público, gestiona consultas de pedidos autenticados; la alteración de precios o pedidos tiene impacto alto (I=3). Una caída breve puede mitigarse temporalmente con atención en tienda o teléfono (D=2). | 🟣 Activo / ⚪ CID |
| `ACT-09` | Aplicaciones web | Panel administrativo del Portal Web (gestión de catálogo, precios, pedidos y cuentas) | Ventas y Atención al Cliente / TI | 3 | 3 | 2 | **8** | **Crítico** | Ofrece capacidades administrativas sobre precios, inventario visible y cuentas de clientes; un acceso no autorizado permite fraude o modificación masiva de datos. | 🟣 Activo / ⚪ CID |
| `ACT-10` | Aplicaciones web | Sistema interno de ERP, inventario y facturación ligera | Administración y Finanzas / Logística | 3 | 3 | 2 | **8** | **Crítico** | Controla compras, existencias y facturación interna; maneja datos comerciales y financieros sensibles cuya alteración compromete cierres contables y trazabilidad de bodega. | 🟣 Activo / ⚪ CID |
| `ACT-11` | Aplicaciones web | Plataforma web de Mesa de Ayuda y registro de tickets | Soporte Técnico y Operaciones | 2 | 2 | 2 | **6** | **Alto** | Coordina el flujo diario de soporte externo e interno; su compromiso afecta la atención oportuna de garantías y la trazabilidad de incidentes de los usuarios. | 🟣 Activo / ⚪ CID |
| `ACT-12` | Sistemas de autenticación | Servicio centralizado de autenticación interna y directorio de usuarios (28 empleados) | TI | 3 | 3 | 3 | **9** | **Crítico** | Gobierna la verificación de identidad y los permisos del personal, incluidos los 3 perfiles privilegiados; su compromiso otorga acceso transversal a los recursos internos. | 🟣 Activo / ⚪ CID |
| `ACT-13` | Sistemas de autenticación | Módulo de autenticación, sesiones y control de roles del Portal Web (180 clientes y administradores) | TI | 3 | 3 | 2 | **8** | **Crítico** | Protege las cuentas de los 180 clientes digitales y separa los roles comerciales de los administrativos; fallos en su integridad o confidencialidad derivan en suplantación de identidad. | 🟣 Activo / ⚪ CID |
| `ACT-14` | Información sensible | Registros personales y comerciales de los 180 clientes digitales activos | Ventas y Atención al Cliente | 3 | 3 | 2 | **8** | **Crítico** | Constituye información personal sujeta a obligaciones de protección; su divulgación ocasiona daño reputacional y legal, mientras que su alteración distorsiona entregas y facturación. | 🟣 Activo / ⚪ CID |
| `ACT-15` | Información sensible | Expedientes laborales, registros de asistencia y nómina de los 28 empleados | Talento Humano | 3 | 3 | 1 | **7** | **Alto** | Incluye datos laborales y remunerativos altamente confidenciales y críticos en exactitud para pagos; sin embargo, no requiere operación continua en tiempo real durante la venta diaria (D=1). | 🟣 Activo / ⚪ CID |
| `ACT-16` | Información sensible | Registros financieros, contables, comprobantes fiscales y documentación legal interna | Administración y Finanzas / Gerencia | 3 | 3 | 2 | **8** | **Crítico** | Respalda las obligaciones tributarias, auditorías y toma de decisiones ejecutivas; su fuga o manipulación conlleva pérdidas económicas e incumplimientos normativos. | 🟣 Activo / ⚪ CID |
| `ACT-17` | Información sensible | Documentación técnica interna, manuales de procedimientos y configuraciones base (sin credenciales en texto plano) | TI | 2 | 2 | 1 | **5** | **Medio** | Su exposición facilita el reconocimiento de la arquitectura interna por terceros, pero no expone datos personales ni detiene la operación inmediata si se pierde temporalmente acceso. | 🟣 Activo / ⚪ CID |
| `ACT-18` | Redes LAN y Wi-Fi | Router perimetral / Firewall lógico y enlace a internet empresarial | TI | 2 | 3 | 3 | **8** | **Crítico** | Constituye el único punto de conexión externa y filtrado perimetral de la sede; una regla alterada expone la red interna y su indisponibilidad aísla los servicios en la nube y el portal web. | 🟣 Activo / ⚪ CID |
| `ACT-19` | Redes LAN y Wi-Fi | Switch principal administrable y cableado estructurado de la red LAN interna | TI | 1 | 2 | 3 | **6** | **Alto** | Transporta la conectividad interna cableada; la integridad de su configuración de segmentación es relevante y su fallo físico o lógico detiene el trabajo de las estaciones fijas y servidores. | 🟣 Activo / ⚪ CID |
| `ACT-20` | Redes LAN y Wi-Fi | Puntos de acceso inalámbricos y red Wi-Fi corporativa | TI | 2 | 2 | 2 | **6** | **Alto** | Provee acceso inalámbrico a portátiles y equipos móviles corporativos; si se configura sin controles adecuados facilita accesos no autorizados o interceptación local. | 🟣 Activo / ⚪ CID |
| `ACT-21` | Redes LAN y Wi-Fi | Red Wi-Fi de invitados (segmento lógico aislado para clientes en sede) | TI | 1 | 1 | 1 | **3** | **Bajo** | Al permanecer aislada de los activos corporativos y destinarse solo a cortesía para visitantes, su impacto directo en la confidencialidad, integridad y operación del negocio es bajo. | 🟣 Activo / ⚪ CID |
| `ACT-22` | Dispositivos móviles | Tablets corporativas para verificación de inventario y recepción en taller (3 unidades) | Logística / Soporte Técnico | 2 | 2 | 1 | **5** | **Medio** | Apoyan el conteo de bodega y recepción de equipos en sitio con datos operativos acotados; en caso de indisponibilidad, las tareas pueden continuarse temporalmente en estación fija. | 🟣 Activo / ⚪ CID |
| `ACT-23` | Dispositivos móviles | Teléfonos móviles corporativos de coordinación, despachos y soporte (5 unidades) | Gerencia / Soporte / Logística | 2 | 1 | 2 | **5** | **Medio** | Facilitan la comunicación comercial y logística; contienen contactos y mensajería interna de confidencialidad media, pero no procesan transacciones maestras ni alteran directamente la BD. | 🟣 Activo / ⚪ CID |
| `ACT-24` | Servicios en la nube | Servicio de correo electrónico corporativo y suite ofimática colaborativa en la nube | TI / Gerencia General | 3 | 2 | 2 | **7** | **Alto** | Canal principal de comunicación con clientes y proveedores y soporte de documentos internos; su compromiso habilita suplantación y fuga de información sensible de múltiples áreas. | 🟣 Activo / ⚪ CID |
| `ACT-25` | Servicios en la nube | Servicio de almacenamiento y respaldo externo en la nube (copias de seguridad de BD y archivos críticos) | TI | 3 | 3 | 3 | **9** | **Crítico** | Garantiza la recuperación ante incidentes graves, corrupción o pérdida física en sede; si los respaldos se filtran, alteran o eliminan, la empresa pierde su última línea de continuidad. | 🟣 Activo / ⚪ CID |

---

##### Resumen Estadístico de la Clasificación CID

###### Distribución por Nivel de Criticidad ⚪

| Nivel de Criticidad | Rango | Cantidad de activos | Porcentaje | Identificadores incluidos |
| :---: | :-: | :-: | :-: | --- |
| **Crítico** | 8 – 9 | **11** | 44 % | `ACT-04`, `ACT-05`, `ACT-06`, `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-16`, `ACT-18`, `ACT-25` |
| **Alto** | 6 – 7 | **9** | 36 % | `ACT-01`, `ACT-02`, `ACT-07`, `ACT-08`, `ACT-11`, `ACT-15`, `ACT-19`, `ACT-20`, `ACT-24` |
| **Medio** | 4 – 5 | **4** | 16 % | `ACT-03`, `ACT-17`, `ACT-22`, `ACT-23` |
| **Bajo** | 3 | **1** | 4 % | `ACT-21` |
| **Total** | **3 – 9** | **25** | **100 %** | `ACT-01` a `ACT-25` |

###### Cobertura de las Nueve Categorías Obligatorias 🟢🟣

| N.° | Categoría exigida por la guía | Activos asociados | Cantidad | Criticidad máxima |
| :-: | --- | --- | :-: | :---: |
| 1 | Equipos informáticos | `ACT-01`, `ACT-02`, `ACT-03` | 3 | Alto (7) |
| 2 | Servidores | `ACT-04`, `ACT-05` | 2 | Crítico (9) |
| 3 | Bases de datos | `ACT-06`, `ACT-07` | 2 | Crítico (9) |
| 4 | Aplicaciones web | `ACT-08`, `ACT-09`, `ACT-10`, `ACT-11` | 4 | Crítico (8) |
| 5 | Sistemas de autenticación | `ACT-12`, `ACT-13` | 2 | Crítico (9) |
| 6 | Información sensible | `ACT-14`, `ACT-15`, `ACT-16`, `ACT-17` | 4 | Crítico (8) |
| 7 | Redes LAN y Wi-Fi | `ACT-18`, `ACT-19`, `ACT-20`, `ACT-21` | 4 | Crítico (8) |
| 8 | Dispositivos móviles | `ACT-22`, `ACT-23` | 2 | Medio (5) |
| 9 | Servicios en la nube | `ACT-24`, `ACT-25` | 2 | Crítico (9) |
| — | **Total general** | **`ACT-01` a `ACT-25`** | **25** | **Crítico (9)** |

###### Lectura Analítica Preliminar ⚪

- Los activos con puntaje máximo (**9/9**) se concentran en cuatro pilares estructurales: servidor de BD/archivos (`ACT-05`), base de datos principal (`ACT-06`), autenticación centralizada (`ACT-12`) y respaldo externo en la nube (`ACT-25`). Esto evidencia que la protección de identidades, datos maestros y copias de recuperación debe encabezar el diseño de controles en fases posteriores.
- Las aplicaciones web expuestas o administrativas (`ACT-08`, `ACT-09`, `ACT-10`) y el perímetro de red (`ACT-18`) representan los principales puntos de interfaz entre usuarios internos, los 180 clientes digitales y el núcleo de datos.
- La inclusión explícita de un activo **Bajo** (`ACT-21`, Wi-Fi de invitados aislada) presupone la existencia lógica de separación respecto de la red corporativa; si dicha segmentación fallara en un entorno real, su impacto indirecto sobre los demás activos aumentaría.
<!-- LANDSCAPE_END -->

#### 4.1.4. Diagrama General del Entorno Tecnológico Inicial (1.5)

![Figura 1 — Diagrama general del entorno tecnológico inicial de AMAZONTECH](../evidencias/diagrama_infraestructura_amazontech.png)

* **Figura 1.** *Diagrama general del entorno tecnológico inicial de AMAZONTECH.* **Descripción:** Representación lógica de la sede única ficticia que integra usuarios externos (180 clientes digitales), conexión a internet simulada, perímetro (`ACT-18`), nube (`ACT-24`, `ACT-25`), red LAN/Wi-Fi (`ACT-19` a `ACT-21`), zona de servidores/aplicaciones/BD/autenticación (`ACT-04` a `ACT-17`), las siete áreas funcionales (28 empleados / 28 equipos `ACT-01` a `ACT-03`) y dispositivos móviles (`ACT-22`, `ACT-23`), diferenciando controles básicos existentes `[✓]` y pendientes `[!]`. **Fuente:** Elaboración propia (🟣 modelo académico de una organización ficticia; no representa la infraestructura real de ninguna empresa).

###### 1.5.1. Estado de Controles de Seguridad en el Escenario Inicial 🟣⚪

###### Controles existentes (básicos)
1. **Filtrado perimetral básico y NAT** en el router principal (`ACT-18`). 🟣
2. **Aislamiento lógico básico** de la red Wi-Fi de invitados (`ACT-21`) respecto de la red corporativa. 🟣
3. **Autenticación básica por usuario y contraseña** en el directorio interno (`ACT-12`) y en el portal web (`ACT-13`). 🟣
4. **Copias de seguridad periódicas** hacia almacenamiento externo en la nube (`ACT-25`). 🟣
5. **Control de acceso físico elemental** (cerradura estándar en el espacio donde se ubican los servidores `ACT-04` y `ACT-05`). 🟣

###### Controles todavía no implementados (brechas iniciales)
1. **Segmentación interna avanzada:** VLANs funcionales diferenciadas, ACLs internas estrictas y seguridad de puertos (`port-security`) en el switch principal (`ACT-19`). ⚪
2. **Zona desmilitarizada (DMZ):** separación física o lógica dedicada para el servidor de aplicaciones expuesto (`ACT-04`) respecto de la base de datos (`ACT-05`) y la LAN de usuarios. ⚪
3. **Autenticación multifactor (MFA):** aún no habilitada para los 3 perfiles privilegiados de TI, el panel administrativo (`ACT-09`), el correo en la nube (`ACT-24`) ni los respaldos (`ACT-25`). ⚪
4. **Cifrado y endurecimiento (*hardening*):** cifrado en reposo de bases de datos y portátiles (`ACT-02`, `ACT-06`), verificación de TLS/HTTPS de extremo a extremo, actualización/WPA3 en Wi-Fi corporativa (`ACT-20`) y *hardening* de servidores y SGBD. ⚪
5. **Protección específica web y de bases de datos:** WAF/revisión OWASP, control reforzado de sesiones, mínimo privilegio estricto, auditoría de consultas y separación entre ambientes de desarrollo y producción. ⚪
6. **Monitoreo centralizado y registro de eventos:** ausencia de plataforma SIEM/recolección centralizada de logs (p. ej., Wazuh), alertas automatizadas e IDS/IPS perimetral. ⚪
7. **Gestión de dispositivos móviles (MDM):** sin administración centralizada, borrado remoto ni políticas obligatorias de cifrado para tablets (`ACT-22`) y teléfonos corporativos (`ACT-23`). ⚪
8. **Gobernanza y continuidad formal:** ausencia de pruebas documentadas de restauración de respaldos (`ACT-25`), políticas formales de seguridad de usuarios, capacitación contra *phishing* y plan documentado de respuesta ante incidentes. ⚪

---

###### 1.5.2. Explicación Técnica de la Infraestructura

###### 1.5.2.1. Funcionamiento de la infraestructura 🟣
La infraestructura de **AMAZONTECH** opera bajo un esquema centralizado de sede única en Puyo, Pastaza. Toda comunicación externa —tanto las solicitudes de los **180 clientes digitales activos** hacia el Portal Web (`ACT-08`) como el consumo saliente de los **28 empleados** hacia correo/ofimática (`ACT-24`) y respaldos externos (`ACT-25`)— atraviesa un único enlace a internet simulado y un router principal con firewall lógico (`ACT-18`).

En el plano interno, el switch principal administrable (`ACT-19`) interconecta los puestos de trabajo de las **siete áreas departamentales** (`14` estaciones de escritorio `ACT-01`, `8` portátiles `ACT-02` y `6` estaciones técnicas de taller/bodega `ACT-03`), los puntos de acceso inalámbricos (`ACT-20` corporativa para portátiles y `8` dispositivos móviles `ACT-22`/`ACT-23`; `ACT-21` invitados aislada) y el bloque de servidores locales. El servidor `ACT-04` ejecuta los sistemas web y de gestión (`ACT-08` a `ACT-11`), mientras que `ACT-05` concentra las bases de datos (`ACT-06` y `ACT-07`) y los archivos internos asociados a los cuatro grupos de información sensible (`ACT-14` a `ACT-17`). El acceso de empleados y clientes se gestiona mediante `ACT-12` y `ACT-13`.

###### 1.5.2.2. Necesidades de seguridad ⚪
- **Protección del perímetro y separación de zonas:** dado que el portal comercial (`ACT-08`) atiende usuarios externos, se requiere aislar los servicios expuestos de la red interna y de la base de datos principal (`ACT-06`).
- **Control de identidades y privilegios:** los 3 perfiles de TI y el personal comercial con acceso al panel administrativo (`ACT-09`) y al ERP (`ACT-10`) demandan mecanismos de autenticación más fuertes y trazabilidad por usuario.
- **Resguardo de datos personales y financieros:** la coexistencia de registros de 180 clientes (`ACT-14`), nómina de 28 empleados (`ACT-15`) y documentación contable (`ACT-16`) exige confidencialidad, integridad y respaldo verificable.
- **Continuidad operativa:** al depender de un único enlace y de dos servidores locales, se necesitan procedimientos de recuperación y copias externas confiables (`ACT-25`).

###### 1.5.2.3. Principales limitaciones del entorno inicial ⚪
- **Puntos únicos de falla (SPOF):** un solo enlace a internet, un router principal (`ACT-18`), un switch principal (`ACT-19`) y un único servidor por rol (`ACT-04`, `ACT-05`) implican que la falla de cualquiera de estos componentes puede detener servicios críticos.
- **Segmentación lógica incompleta:** sin DMZ ni VLANs/ACLs implementadas aún, un incidente originado en un equipo de usuario o en el portal web podría propagarse lateralmente hacia la base de datos y las carpetas sensibles.
- **Concentración de funciones en TI:** contar únicamente con **3 perfiles técnicos** limita la segregación estricta de tareas entre administración, operación y auditoría de seguridad, así como la capacidad de respuesta continua.
- **Falta de visibilidad y validación de controles:** la ausencia de monitoreo centralizado de logs y de pruebas formales de restauración impide detectar eventos anómalos oportunamente y confirmar que los respaldos (`ACT-25`) sean recuperables ante un incidente grave.
- **Alcance estrictamente conceptual:** por tratarse de un modelo académico inicial, no incluye direccionamiento IP real ni configuraciones productivas; estos aspectos se abordarán conceptualmente y en entorno simulado en las siguientes secciones de la guía.

#### 4.1.5. Registro de Procedencia de Datos

###### 1.6.1. Registro de Datos Ficticios Generados (🟣) y Justificación de Plausibilidad

Todos los atributos internos de **AMAZONTECH** fueron generados con fines estrictamente educativos, evitando datos personales, contraseñas, tokens, direcciones IP reales o información reservada.

| ID | Conjunto de datos generado | Etiqueta | Documentos donde aparece | Por qué es plausible en el contexto académico |
| :-: | --- | :-: | --- | --- |
| `DF-01` | Nombre comercial **AMAZONTECH** y razón social ficticia **AMAZONTECH S.A.S.** | 🟣 | `01`, `02` | Denominación comercial coherente con una empresa tecnológica de la región amazónica ecuatoriana, claramente diferenciada como caso ficticio y acorde con la figura societaria S.A.S. empleada por emprendimientos y pymes en Ecuador. |
| `DF-02` | Ubicación ficticia en una zona comercial no especificada de **Puyo, Pastaza, Ecuador** (sede única, sin dirección ni coordenadas reales) | 🟣 | `01` | Resulta pertinente y cercana al entorno territorial de la Universidad Estatal Amazónica (Puyo), sin exponer ubicaciones reales ni instalaciones de terceros. |
| `DF-03` | Plantilla de **28 empleados** organizada en **7 áreas funcionales** | 🟣 | `01`, `02` | Se ubica cómodamente dentro del rango oficial ecuatoriano de **pequeña empresa** (10 a 49 trabajadores) 🟢. La distribución de personal (Gerencia 2, Admin/Finanzas 4, TH 2, Ventas 6, Soporte 7, Logística 4 y TI 3) refleja el peso operativo real de una firma comercial y de servicios técnicos. |
| `DF-04` | Equipo de TI compuesto por **3 perfiles** (Coordinador de TI y Seguridad, Administrador de Sistemas y Redes, Técnico de Soporte y Mesa de Ayuda) | 🟣 | `01`, `02` | Representa aproximadamente el 10,7 % de la plantilla (3 de 28), proporción realista para una pequeña empresa de base tecnológica que mantiene operación web, ERP ligero y taller de soporte. |
| `DF-05` | Cartera de **180 clientes digitales activos** registrados en el portal web | 🟣 | `01`, `02` | Es una base de usuarios coherente con el alcance local/regional de una PYME de tecnología en una ciudad intermedia, suficiente para justificar controles de autenticación, roles y protección de datos personales sin exagerar la escala. |
| `DF-06` | Flota de **28 equipos informáticos** (14 de escritorio, 8 portátiles, 6 estaciones técnicas de taller/bodega), además de **3 tablets** y **5 teléfonos móviles corporativos** | 🟣 | `02` | Guarda consistencia exacta 1:1 con los 28 puestos de trabajo y refleja las necesidades reales de movilidad en Gerencia, Ventas externas, Soporte de campo y control de bodega. |
| `DF-07` | Dos servidores locales lógicos (`ACT-04` aplicaciones web/internas, `ACT-05` BD/archivos) y dos bases de datos (`DB_AMAZONTECH` y BD de tickets) | 🟣 | `01`, `02` | Responde a una separación lógica básica habitual en pequeñas empresas que no cuentan con un centro de datos extenso, pero sí requieren aislar el plano de aplicación del plano de almacenamiento de datos. |
| `DF-08` | Aplicaciones web y sistemas: Portal Web, Panel Administrativo, ERP/Inventario ligero, Mesa de Ayuda y módulos de autenticación | 🟣 | `01`, `02` | Cubre exactamente el tipo de sistemas requeridos por las Secciones 4 y 5 de la Guía de Prácticas #01, permitiendo mantener coherencia incremental desde la Entrega 01 hasta la Entrega 04. |
| `DF-09` | Topología lógica conceptual (router/firewall, switch principal administrable, puntos de acceso Wi-Fi corporativo y de invitados, enlace único a internet) | 🟣 | `01`, `02` | Refleja la infraestructura mínima plausible de una PYME en sede única y prepara la base documental para la simulación LAN e inalámbrica de la Sección 6, sin utilizar direcciones IP reales. |
| `DF-10` | Servicios en la nube de correo/ofimática colaborativa y respaldo externo (`ACT-24`, `ACT-25`) | 🟣 | `01`, `02` | Es práctica estándar en pequeñas empresas delegar correo y copias fuera de sede en proveedores externos para reducir costos de operación y contar con respaldo externo. |

---

###### 1.6.2. Registro de Datos Mixtos (🟢🟣)

| ID | Elemento | Componente público verificado (🟢) | Componente ficticio del caso (🟣) |
| :-: | --- | --- | --- |
| `DM-01` | Categorización de servicios tecnológicos y sistemas | Conceptos técnicos estándar de aplicaciones web HTTPS, motores relacionales (PostgreSQL/MySQL/MariaDB), correo en la nube, respaldo externo y redes LAN/Wi-Fi. | Su adopción específica, nombre (`DB_AMAZONTECH`, `Portal Web AMAZONTECH`) y dimensionamiento dentro de la sede única de AMAZONTECH. |
| `DM-02` | Alineación conceptual de la necesidad de protección | Principios rectores exigidos por la guía (Confidencialidad, Integridad, Disponibilidad, Trazabilidad y Continuidad) y deber legal de protección de datos en Ecuador. | Aplicación concreta a los 180 clientes digitales, 28 empleados y procesos comerciales de AMAZONTECH. |

---

###### 1.6.3. Registro de Juicios del Analista (⚪)

| ID | Elemento analizado | Documentos donde aparece | Naturaleza del juicio |
| :-: | --- | --- | --- |
| `JA-01` | Necesidades de seguridad informática (1.2.9) | `01` | Priorización cualitativa basada en la exposición de datos personales, integridad comercial, continuidad de servicio y tamaño reducido del equipo de TI. |
| `JA-02` | Escala CID (1–3) y rangos de criticidad (3, 4–5, 6–7, 8–9) | `02` | Parametrización metodológica solicitada para la Entrega 01 que permite comparar de forma homogénea los 25 activos. |
| `JA-03` | Puntuaciones `C`, `I`, `D`, totales, niveles de criticidad y justificaciones individuales de `ACT-01` a `ACT-25` | `02` | Valoración técnica propia de impacto ante divulgación, alteración o interrupción de cada activo en una PYME tecnológica. |
| `JA-04` | Evaluación de plausibilidad de los datos ficticios | `05` | Criterio académico que sustenta la coherencia interna del escenario (relación empleados/equipos, proporción de TI y arquitectura proporcional). |

---

###### 1.6.4. Fuentes Públicas Verificadas (🟢)

> **Criterio de vigencia:** La Guía de Prácticas #01 indica que las citas bibliográficas deben tener preferentemente **no más de 5 años de antigüedad** (respecto a diciembre de 2026: publicaciones desde fines de 2021 a 2026), admitiendo excepciones justificadas.

| ID | Fuente / Documento | Fecha / Vigencia | Uso en la Sección 1 | Observación de verificación |
| :-: | --- | :-: | --- | --- |
| `FP-01` | Universidad Estatal Amazónica (UEA). *Guía de Prácticas del Componente Práctico-Experimental — Práctica #01: Seguridad Informática (`UEA-L-UFPTI-015`)*. Archivo local: `guia/Guia_Practicas_01_Seguridad_Informatica.pdf`. | Documento oficial del repositorio | Define las 9 secciones, las 9 categorías de activos, los principios rectores, las restricciones éticas y la exigencia de citas ≤ 5 años y Norma APA 7.ª ed. | Verificado directamente en el repositorio (8 páginas). Campos `Periodo Académico`, `Ambiente` y tabla `Herramientas a utilizar` figuran en blanco en el PDF original. |
| `FP-02` | ISO/IEC. (2022a). *ISO/IEC 27002:2022 — Information security, cybersecurity and privacy protection — Information security controls*. | 15 de febrero de 2022 (≤ 5 años) | Referencia marco para el concepto de inventario de activos, propietarios y controles proporcionales (a profundizar en la Sección 2). | Fecha oficial ISO/IEC verificada. |
| `FP-03` | ISO/IEC. (2022b). *ISO/IEC 27001:2022 — Information security, cybersecurity and privacy protection — Information security management systems — Requirements*. | 25 de octubre de 2022 (≤ 5 años) | Referencia marco de gestión de seguridad de la información aplicable a contextos organizacionales (a profundizar en la Sección 2). | Fecha oficial ISO/IEC verificada. |
| `FP-04` | National Institute of Standards and Technology (NIST). (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29). | 26 de febrero de 2024 (≤ 5 años) | Marco de referencia de ciberseguridad organizacional (mencionado en la guía y base contextual para entregas posteriores). | Fecha oficial NIST verificada. |
| `FP-05` | Instituto Nacional de Estadística y Censos (INEC) / normativa COPCI y Resolución 1260 de la Comunidad Andina (CAN) — criterios de clasificación de empresas en Ecuador. | Normativa y metodología oficial vigente | Respalda la plausibilidad de clasificar una empresa de **28 empleados** dentro del estrato **pequeña empresa** (10 a 49 trabajadores). | Umbral oficial armonizado en Ecuador verificado (sin atribuir ventas ficticias exactas). |
| `FP-06` | Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales (LOPDP)*, Quinto Suplemento del Registro Oficial N.° 459. | 26 de mayo de 2021 *(excepción legal vigente > 5 años)* | Sustenta la necesidad regulatoria de proteger los datos personales de los 180 clientes digitales y 28 empleados, aplicando proporcionalidad según tamaño y volumen de datos. | Fecha de publicación oficial verificada; incluida como excepción normativa vigente prevista por la guía. |

---

###### 1.6.5. Documentos Requeridos Pendientes de Incorporación

Los siguientes documentos oficiales **no existen actualmente en el repositorio**, por lo que se registran como pendientes y **no se ha inventado su contenido**:

1. **Anexo 2:** pendiente de verificación/carga en caso de haber sido proporcionado por la cátedra. 🟢
2. **Plantilla oficial del Formato UEA** (Componente de Aplicación y Experimentación): pendiente de incorporación para el volcado formal del informe final en `.docx` o formato institucional exigido. 🟢

---

###### 1.6.6. Verificación de Restricciones Éticas y de Privacidad

- ¿Se incluyen contraseñas o tokens reales o de ejemplo reutilizables? **No.** 🟢
- ¿Se incluyen datos personales reales (cédulas, teléfonos, correos o nombres de empleados/clientes)? **No.** 🟢
- ¿Se incluyen direcciones IP reales o de infraestructura existente? **No.** 🟢
- ¿Se realizaron pruebas, escaneos o accesos sobre sistemas reales? **No.** 🟢

<!-- PAGE_BREAK -->

### 4.2. Sección 2 — Fundamentos, Modelos, Estándares y Controles de Seguridad Informática

#### 2.1. Fundamentos de Seguridad Informática Aplicados a AMAZONTECH

A continuación se desarrollan los **ocho conceptos fundamentales** exigidos por el numeral 2.1 de la Guía de Prácticas #01 🟢, adaptados al contexto operativo de AMAZONTECH 🟣:

##### 1. Confidencialidad
- **Definición 🟢:** Propiedad por la cual la información no se pone a disposición ni se divulga a personas, entidades o procesos no autorizados (alineado con la tríada CID y los principios de la guía UEA).
- **Importancia para AMAZONTECH ⚪:** Es crítica debido al tratamiento de datos personales y comerciales de 180 clientes digitales, expedientes laborales y nómina de 28 empleados, registros financieros y configuraciones técnicas internas, además de la obligación legal de protección de datos personales en Ecuador 🟢.
- **Ejemplo práctico aplicado 🟣:** Evitar que un asesor de ventas consulte la nómina de Talento Humano (`ACT-15`) o que un tercero acceda a las direcciones y pedidos de los 180 clientes digitales (`ACT-14`) mediante consultas no autorizadas al portal web.
- **Activos relacionados 🟣:** `ACT-02`, `ACT-05`, `ACT-06`, `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-15`, `ACT-16`, `ACT-17`, `ACT-24`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Control de acceso por roles (mínimo privilegio), cifrado de información en tránsito (HTTPS/TLS) y en reposo (discos portátiles, BD y respaldos), autenticación robusta (MFA) y clasificación interna de información.

##### 2. Integridad
- **Definición 🟢:** Propiedad de exactitud y completitud de la información y de los métodos de procesamiento, previniendo modificaciones, inserciones o eliminaciones no autorizadas o accidentales.
- **Importancia para AMAZONTECH ⚪:** La exactitud de precios, inventario, comprobantes fiscales, pedidos en línea y copias de seguridad sostiene la confianza comercial, los cierres contables y la validez de las operaciones en taller y bodega.
- **Ejemplo práctico aplicado 🟣:** Impedir que un error humano o una manipulación indebida en el panel administrativo (`ACT-09`) o en el ERP (`ACT-10`) altere los precios del catálogo web (`ACT-08`) o los saldos de existencias en `DB_AMAZONTECH` (`ACT-06`).
- **Activos relacionados 🟣:** `ACT-04`, `ACT-05`, `ACT-06`, `ACT-07`, `ACT-08`, `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-15`, `ACT-16`, `ACT-18`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Validación de entradas en aplicaciones web, consultas parametrizadas hacia la BD, control de cambios en configuraciones, sumas de verificación en respaldos y permisos de escritura restringidos según rol.

##### 3. Disponibilidad
- **Definición 🟢:** Propiedad de que la información y los servicios tecnológicos sean accesibles y utilizables a demanda por parte de entidades autorizadas cuando lo requieran.
- **Importancia para AMAZONTECH ⚪:** Aunque una caída breve del portal web puede atenderse temporalmente en tienda o teléfono, la indisponibilidad prolongada de la base de datos principal, del ERP, del switch LAN o del enlace a internet paraliza ventas, facturación, soporte y acceso a la nube.
- **Ejemplo práctico aplicado 🟣:** Mantener operativo el servidor de base de datos (`ACT-05`), el switch LAN (`ACT-19`) y el router/firewall (`ACT-18`) durante la jornada comercial en Puyo, y disponer de copias en la nube (`ACT-25`) para restaurar el servicio tras una falla de hardware o corte eléctrico.
- **Activos relacionados 🟣:** `ACT-04`, `ACT-05`, `ACT-06`, `ACT-08`, `ACT-10`, `ACT-12`, `ACT-18`, `ACT-19`, `ACT-20`, `ACT-24`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Protección eléctrica (UPS), mantenimiento y parches planificados, copias de seguridad automatizadas e independientes, monitoreo básico de salud y procedimientos documentados de recuperación.

##### 4. Autenticación
- **Definición 🟢:** Mecanismo mediante el cual un sistema verifica que una persona, servicio o dispositivo es realmente quien afirma ser, antes de conceder acceso.
- **Importancia para AMAZONTECH ⚪:** Permite distinguir con fiabilidad entre los 25 empleados operativos, los 3 perfiles privilegiados de TI y los 180 clientes digitales registrados, reduciendo el riesgo de suplantación o uso indebido de credenciales robadas.
- **Ejemplo práctico aplicado 🟣:** Exigir credenciales únicas y un segundo factor (MFA) para que el Coordinador de TI o el Administrador de Sistemas y Redes ingresen al panel administrativo (`ACT-09`), al correo corporativo (`ACT-24`) o al repositorio de respaldos (`ACT-25`).
- **Activos relacionados 🟣:** `ACT-01`, `ACT-02`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-20`, `ACT-24`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Contraseñas únicas y robustas, MFA en aplicaciones expuestas y accesos administrativos, bloqueo automático de sesiones inactivas, eliminación de cuentas genéricas/por defecto y gestión segura de sesiones web.

##### 5. Autorización
- **Definición 🟢:** Proceso de determinar qué recursos y acciones concretas puede ejecutar una entidad ya autenticada, conforme a políticas de acceso y privilegios asignados.
- **Importancia para AMAZONTECH ⚪:** Evita accesos transversales indebidos entre las siete áreas funcionales y limita el alcance de un eventual compromiso de cuenta o error humano (principio de mínimo privilegio).
- **Ejemplo práctico aplicado 🟣:** Restringir a los auxiliares de Logística al registro de movimientos de bodega en el ERP (`ACT-10`), impidiendo que modifiquen cuentas de usuario o parámetros de facturación reservados a Administración y Finanzas o TI.
- **Activos relacionados 🟣:** `ACT-06`, `ACT-07`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-15`, `ACT-16`.
- **Medidas de protección recomendadas 🟢🟣:** Control de acceso basado en roles (RBAC), cuentas administrativas dedicadas para los 3 perfiles de TI (separadas de sus cuentas diarias), revisión periódica de permisos y revocación inmediata ante bajas o cambios de puesto.

##### 6. Trazabilidad
- **Definición 🟢:** Capacidad de registrar, conservar y reconstruir cronológicamente las acciones realizadas por usuarios, servicios o sistemas sobre un activo de información.
- **Importancia para AMAZONTECH ⚪:** Al existir solo 3 perfiles técnicos de TI con responsabilidades amplias, los registros de auditoría actúan como control compensatorio esencial para investigar errores, cambios no autorizados o incidentes de seguridad.
- **Ejemplo práctico aplicado 🟣:** Registrar en logs quién cambió el precio de un producto en el panel administrativo (`ACT-09`), quién accedió a la base de datos `DB_AMAZONTECH` (`ACT-06`) y qué reglas de filtrado se modificaron en el router/firewall (`ACT-18`).
- **Activos relacionados 🟣:** `ACT-04`, `ACT-05`, `ACT-06`, `ACT-07`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-18`, `ACT-19`, `ACT-24`.
- **Medidas de protección recomendadas 🟢🟣:** Generación y centralización básica de registros de auditoría (SO, web, BD, autenticación y red), sincronización horaria, protección contra borrado accidental de logs y revisión periódica por parte de la Coordinación de TI.

##### 7. No repudio
- **Definición 🟢:** Garantía de que el autor de una acción, transacción o comunicación no pueda negar posteriormente haberla ejecutado, sustentada en evidencia verificable y vinculada a su identidad.
- **Importancia para AMAZONTECH ⚪:** Resulta determinante en operaciones con impacto económico, contractual o de control interno (aprobación de compras, facturación, cambios de configuración y atención de garantías).
- **Ejemplo práctico aplicado 🟣:** Impedir el uso de cuentas compartidas en ventas o facturación de modo que cada comprobante emitido en el ERP (`ACT-10`), cada orden cerrada en la mesa de ayuda (`ACT-11`) y cada cambio administrativo en `ACT-09` quede vinculado inequívocamente a una cuenta individual nominativa.
- **Activos relacionados 🟣:** `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-16`, `ACT-24`.
- **Medidas de protección recomendadas 🟢🟣:** Prohibición de credenciales compartidas, cuentas nominales individuales, registros de auditoría protegidos con marca temporal y resguardo de comprobantes y autorizaciones formales de cambios.

##### 8. Continuidad del servicio
- **Definición 🟢:** Capacidad de la organización para mantener o restablecer oportunamente la prestación de sus servicios tecnológicos esenciales frente a interrupciones, fallos técnicos o incidentes graves.
- **Importancia para AMAZONTECH ⚪:** Al operar en sede única con un enlace a internet, un router (`ACT-18`), un switch (`ACT-19`) y dos servidores locales (`ACT-04`, `ACT-05`), cualquier fallo físico o lógico grave puede interrumpir las operaciones si no existen respaldos probados y planes de contingencia simples.
- **Ejemplo práctico aplicado 🟣:** Contar con un procedimiento básico que permita restaurar `DB_AMAZONTECH` (`ACT-06`) y los archivos críticos desde el respaldo aislado en la nube (`ACT-25`), además de protocolos alternativos manuales temporales para registrar ventas y órdenes de taller durante una caída.
- **Activos relacionados 🟣:** `ACT-04`, `ACT-05`, `ACT-06`, `ACT-08`, `ACT-10`, `ACT-18`, `ACT-19`, `ACT-24`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Plan básico de recuperación y continuidad TIC proporcional a PYME, respaldos automatizados con copia aislada/inmutable, pruebas periódicas de restauración, protección eléctrica (UPS) y contactos de soporte de proveedores.

---

#### 2.2. Estándares y Marcos de Seguridad Aplicados a AMAZONTECH

> **Aclaración metodológica y de veracidad 🟢:** **AMAZONTECH no posee ni afirma certificación alguna** en ISO/IEC 27001 ni en otros esquemas. Los estándares siguientes se utilizan exclusivamente como **referentes académicos verificados** para estructurar el análisis y diseño de controles proporcionales al tamaño de la empresa.

##### 2.2.1. ISO/IEC 27001:2022 🟢
- **Referencia oficial:** *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (publicada el **25 de octubre de 2022**).
- **Alcance estructural:** Establece los requisitos para planificar, implementar, mantener y mejorar continuamente un Sistema de Gestión de Seguridad de la Información (SGSI) basado en la gestión de riesgos, incorporando en su **Anexo A** un catálogo alineado con los **93 controles** de ISO/IEC 27002:2022.
- **Aplicación a AMAZONTECH 🟢🟣:** Se emplea como **marco de gobierno proporcional** (no como proyecto de certificación inmediata) para ordenar el alcance organizacional (Sección 1), vincular la clasificación de los 25 activos con controles pertinentes (Sección 2), orientar la evaluación de riesgos (Sección 3) y sustentar políticas básicas y mejora continua (Sección 8).
- **Contribución a la protección:** Aporta un ciclo sistemático que evita aplicar medidas técnicas aisladas sin respaldo organizacional, alineando las decisiones de seguridad con la Gerencia General y los tres perfiles de TI.

##### 2.2.2. ISO/IEC 27002:2022 🟢
- **Referencia oficial:** *Information security, cybersecurity and privacy protection — Information security controls* (publicada el **15 de febrero de 2022**).
- **Alcance estructural:** Organiza **93 controles** en **cuatro temas**: **Organizacionales** (cláusula 5: 37 controles), **Personas** (cláusula 6: 8 controles), **Físicos** (cláusula 7: 14 controles) y **Tecnológicos** (cláusula 8: 34 controles).
- **Aplicación a AMAZONTECH 🟢🟣:** Funciona como guía práctica para seleccionar controles concretos aplicables a los activos inventariados, tales como clasificación de la información (`5.12`), control de acceso (`5.15`), información de autenticación (`5.17`), derechos de acceso (`5.18`), servicios en la nube (`5.23`), preparación TIC para continuidad (`5.30`), concienciación y formación (`6.3`), perímetros/acceso físico y protección de equipos (`7.1`, `7.2`, `7.8`), dispositivos de usuario final (`8.1`), privilegios (`8.2`), autenticación segura (`8.5`), antimalware (`8.7`), vulnerabilidades (`8.8`), gestión de configuración (`8.9`), respaldos (`8.13`), registro y monitoreo (`8.15`, `8.16`), instalación de software (`8.19`), seguridad y segregación de redes (`8.20`, `8.21`, `8.22`), filtrado web (`8.23`), criptografía (`8.24`), seguridad de aplicaciones (`8.26`) y codificación segura (`8.28`).
- **Contribución a la protección:** Ofrece una taxonomía clara que cubre tanto medidas técnicas como humanas y físicas, permitiendo mapear con precisión cada activo (`ACT-01` a `ACT-25`) en la tabla relacional del numeral 2.4.

##### 2.2.3. NIST Cybersecurity Framework (CSF) 2.0 🟢
- **Referencia oficial:** *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29, publicado el **26 de febrero de 2024**).
- **Alcance estructural:** Organiza los resultados de ciberseguridad en **seis funciones principales**:
  1. **Govern (`GV`):** gobernanza, estrategia, políticas y prioridades de riesgo (p. ej., `GV.PO-01`).
  2. **Identify (`ID`):** inventario de hardware, software, flujos de red, datos y criticidad (p. ej., `ID.AM-01`, `ID.AM-02`, `ID.AM-03`, `ID.AM-05`, `ID.AM-07`).
  3. **Protect (`PR`):** identidades y accesos (`PR.AA`), concienciación (`PR.AT`), seguridad de datos (`PR.DS`), seguridad de plataformas (`PR.PS`) y resiliencia de infraestructura (`PR.IR`).
  4. **Detect (`DE`):** monitoreo continuo de redes, hardware, software y entornos de ejecución (p. ej., `DE.CM-01`, `DE.CM-09`).
  5. **Respond (`RS`):** respuesta y contención ante incidentes (a integrar en el plan básico de la Sección 8).
  6. **Recover (`RC`):** recuperación de servicios y ejecución de planes de restauración (p. ej., `RC.RP-01`).
- **Aplicación a AMAZONTECH 🟢🟣:** Facilita comunicar de forma ejecutiva (para Gerencia General) y técnica (para los 3 perfiles de TI) qué resultados busca cada control sobre los 25 activos a lo largo de todo el ciclo de vida del riesgo, desde la prevención hasta la recuperación.

##### 2.2.4. CIS Controls v8 — Grupo de Implementación IG1 🟢
- **Referencia oficial:** Center for Internet Security (CIS), *CIS Critical Security Controls Version 8* (publicada el **18 de mayo de 2021**; se señala que existe una actualización menor editorial v8.1 en 2024, aunque en este documento se trabaja estrictamente con la numeración de **v8**).
- **Alcance estructural:** Comprende **18 controles** y **153 salvaguardas** agrupadas en tres grupos de implementación (`IG1`, `IG2`, `IG3`). El **Grupo de Implementación 1 (IG1)** agrupa **56 salvaguardas** de **ciberhigiene esencial**, especialmente diseñadas para pequeñas y medianas empresas con personal de TI limitado y experiencia técnica acotada.
- **Aplicación a AMAZONTECH 🟢🟣:** Es el referente operativo más directamente ejecutable para una empresa de **28 empleados y 3 perfiles de TI**, priorizando acciones de alto impacto y baja complejidad: inventario de activos y software (`1.1`, `2.1`), gestión/ACL de datos y cifrado en equipos finales (`3.1`, `3.3`, `3.6`), configuración segura, bloqueo de sesión, firewalls de host y cuentas por defecto (`4.1`–`4.7`), cuentas únicas y separación admin (`5.1`–`5.4`), procesos de alta/baja y MFA (`6.1`–`6.5`), parches (`7.1`–`7.4`), logs (`8.1`–`8.2`), filtrado DNS (`9.2`), antimalware (`10.1`), recuperación de datos y copia aislada (`11.1`–`11.4`), actualización de infraestructura de red (`12.1`) y concienciación del personal (`14.1`, `14.2`, `14.4`, `14.6`).
- **Aclaración de alcance IG2 🟢:** En la tabla relacional del numeral 2.4, cuando se citan controles complementarios orientados a madurez intermedia —como cifrado en tránsito (`3.10`), deshabilitación de servicios innecesarios (`4.8`), arquitectura de red segura/segmentación (`12.2`) o desarrollo seguro (`16.1`)—, se etiquetan explícitamente como **`(IG2)`** para no confundirlos con el núcleo base **IG1**.

##### Síntesis comparativa de uso en AMAZONTECH 🟢🟣⚪

| Estándar / Marco | Rol principal en el proyecto | Nivel de adopción sugerido para AMAZONTECH |
| --- | --- | --- |
| **ISO/IEC 27001:2022** | Estructura de gobierno y gestión del riesgo | Referencia conceptual (sin certificación). |
| **ISO/IEC 27002:2022** | Catálogo detallado de controles (físicos, org., personas, técnicos) | Selección selectiva y proporcional según activos críticos. |
| **NIST CSF 2.0** | Enfoque por resultados (`GV`, `ID`, `PR`, `DE`, `RS`, `RC`) | Comunicación ejecutiva y alineación por ciclo de vida. |
| **CIS Controls v8 (IG1)** | Hoja de ruta práctica de ciberhigiene esencial | **Base operativa prioritaria** para el equipo de 3 TI (con hitos puntuales IG2 en fases futuras). |

---

#### 2.3. Medidas de Seguridad Física y Lógica para AMAZONTECH

Se proponen **12 medidas de seguridad** proporcionales a una pequeña empresa tecnológica de **28 empleados y 3 perfiles de TI**, diferenciando con rigor lo **existente (básico inicial)** de lo **propuesto / no implementado** 🟣⚪:

| ID | Medida | Tipo | Estado actual en AMAZONTECH (🟣) | Acción existente vs. propuesta (🟢🟣) | Activos cubiertos | Referencias oficiales (🟢) |
| :-: | --- | :---: | :---: | --- | --- | --- |
| `M-01` | **Control de acceso físico** | Física | **Parcial (básico)** | **Existente:** cerradura estándar en el área de servidores.<br>**Propuesto:** registro manual de ingresos al cuarto técnico, acceso exclusivo a los 3 perfiles de TI, acompañamiento de visitas y política de escritorio limpio. | `ACT-04`, `ACT-05`, `ACT-18`, `ACT-19`, `ACT-15`, `ACT-16` | ISO 27002: `7.1`, `7.2` · NIST: `PR.IR-01` |
| `M-02` | **Protección física y ambiental de equipos** | Física | **No implementado (formalmente)** | **Existente:** ubicación interior estándar en sede.<br>**Propuesto:** unidades UPS para servidores/router/switch, protección eléctrica y ventilación básica, cable de seguridad/resguardo para portátiles (`ACT-02`) y control de almacenamiento en taller/bodega. | `ACT-01`, `ACT-02`, `ACT-03`, `ACT-04`, `ACT-05`, `ACT-18`, `ACT-19` | ISO 27002: `7.8` · NIST: `PR.IR-02`, `PR.IR-03` |
| `M-03` | **Copias de seguridad y recuperación** | Lógica / Org. | **Parcial (básico)** | **Existente:** copias periódicas básicas hacia la nube (`ACT-25`).<br>**Propuesto:** automatización programada (esquema 3-2-1 proporcional), copia aislada o con versionado inmutable frente a *ransomware*, cifrado de respaldos y pruebas trimestrales documentadas de restauración. | `ACT-05`, `ACT-06`, `ACT-07`, `ACT-14`, `ACT-15`, `ACT-16`, `ACT-25` | ISO 27002: `8.13`, `5.29`, `5.30` · CIS v8: `11.1`, `11.2`, `11.3`, `11.4` (IG1) · NIST: `PR.DS-11`, `RC.RP-01` |
| `M-04` | **Autenticación multifactor (MFA) y contraseñas** | Lógica | **Parcial (básico)** | **Existente:** autenticación por usuario y contraseña en sistemas (`ACT-12`, `ACT-13`).<br>**Propuesto:** MFA obligatorio en panel administrativo (`ACT-09`), correo/ofimática nube (`ACT-24`), respaldos (`ACT-25`) y accesos privilegiados de TI; contraseñas únicas y largas gestionadas con gestor institucional. | `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-24`, `ACT-25` | ISO 27002: `5.17`, `8.5` · CIS v8: `5.2`, `6.3`, `6.4`, `6.5` (IG1) · NIST: `PR.AA-01`, `PR.AA-03` |
| `M-05` | **Gestión de permisos y privilegio mínimo** | Lógica / Org. | **No implementado (formalmente)** | **Existente:** asignación básica informal de cuentas.<br>**Propuesto:** inventario formal de cuentas, perfiles RBAC por departamento, cuentas administrativas dedicadas para los 3 TI (separadas de su uso diario), desactivación de cuentas inactivas y proceso de alta/baja inmediata. | `ACT-06`, `ACT-07`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-15`, `ACT-16` | ISO 27002: `5.15`, `5.18`, `8.2` · CIS v8: `5.1`, `5.3`, `5.4`, `6.1`, `6.2` (IG1) · NIST: `PR.AA-05` |
| `M-06` | **Segmentación de redes LAN y Wi-Fi** | Lógica | **Parcial (básico)** | **Existente:** NAT/filtrado básico en router (`ACT-18`) y aislamiento lógico básico de Wi-Fi de invitados (`ACT-21`).<br>**Propuesto:** VLANs por función (administración, operación, servidores, gestión TI), ACLs internas, DMZ lógica para el portal web, seguridad de puertos y WPA3/clave robusta con rotación en Wi-Fi corporativa. | `ACT-18`, `ACT-19`, `ACT-20`, `ACT-21`, `ACT-04`, `ACT-05` | ISO 27002: `8.20`, `8.21`, `8.22` · CIS v8: `4.2` (IG1), `12.2` (IG2) · NIST: `ID.AM-03`, `PR.IR-01` |
| `M-07` | **Actualización de sistemas y parches** | Lógica | **No implementado (formalmente)** | **Existente:** actualizaciones manuales eventuales.<br>**Propuesto:** ciclo mensual (o inmediato ante fallas críticas) de parches de SO, aplicaciones, motores de BD y firmware de router/switch/AP; retiro de software sin soporte. | `ACT-01` a `ACT-05`, `ACT-08` a `ACT-11`, `ACT-18` a `ACT-20`, `ACT-22`, `ACT-23` | ISO 27002: `8.8`, `8.19` · CIS v8: `7.1`, `7.2`, `7.3`, `7.4`, `12.1` (IG1) · NIST: `PR.PS-02` |
| `M-08` | **Cifrado de información** | Lógica | **No implementado (verificado)** | **Existente:** cifrado previsto a nivel de diseño en portal web (pendiente de verificación).<br>**Propuesto:** HTTPS/TLS vigente en portal, panel admin y accesos de gestión; cifrado de disco completo en los 8 portátiles (`ACT-02`); cifrado de campos sensibles/respaldos en `ACT-06` y `ACT-25`. | `ACT-02`, `ACT-06`, `ACT-08`, `ACT-09`, `ACT-14`, `ACT-15`, `ACT-16`, `ACT-25` | ISO 27002: `8.24` · CIS v8: `3.6`, `11.3` (IG1), `3.10` (IG2) · NIST: `PR.DS-01`, `PR.DS-02` |
| `M-09` | **Capacitación y concienciación del personal** | Org. / Personas | **No implementado** | **Existente:** sin programa estructurado.<br>**Propuesto:** sesiones breves semestrales para los 28 empleados sobre *phishing*, ingeniería social, uso seguro de correo/contraseñas, manejo adecuado de datos personales y canal interno para reportar incidentes. | Todos los usuarios internos (`28 empleados`) y activos `ACT-01`, `ACT-02`, `ACT-14`, `ACT-15`, `ACT-16`, `ACT-24` | ISO 27002: `6.3` · CIS v8: `14.1`, `14.2`, `14.4`, `14.6` (IG1) · NIST: `PR.AT-01` |
| `M-10` | **Registro y monitoreo de eventos (logs)** | Lógica | **No implementado** | **Existente:** registros locales aislados no revisados sistemáticamente.<br>**Propuesto:** habilitar y centralizar logs básicos de router, servidores, autenticación, panel admin y BD (p. ej., solución ligera tipo Wazuh o colector syslog en entorno controlado) con revisión semanal por TI. | `ACT-04`, `ACT-05`, `ACT-06`, `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-18`, `ACT-19` | ISO 27002: `8.15`, `8.16` · CIS v8: `8.1`, `8.2` (IG1) · NIST: `PR.PS-04`, `DE.CM-01`, `DE.CM-09` |
| `M-11` | **Antimalware, filtrado DNS y endurecimiento (*hardening*)** | Lógica | **No implementado (estandarizado)** | **Existente:** protecciones por defecto variables según equipo.<br>**Propuesto:** antimalware/EDR gestionado en equipos y servidores, firewall de host, filtrado DNS básico, bloqueo automático de sesión, cambio de cuentas por defecto y deshabilitación de servicios innecesarios. | `ACT-01`, `ACT-02`, `ACT-03`, `ACT-04`, `ACT-05`, `ACT-18` | ISO 27002: `8.1`, `8.7`, `8.9`, `8.23` · CIS v8: `4.1`, `4.3`, `4.4`, `4.5`, `4.7`, `9.2`, `10.1` (IG1), `4.8` (IG2) · NIST: `PR.PS-01`, `PR.PS-05` |
| `M-12` | **Gobierno básico de nube y dispositivos móviles** | Lógica / Org. | **No implementado (formalmente)** | **Existente:** uso de nube sin revisión formal de seguridad y 8 móviles sin MDM.<br>**Propuesto:** política de uso aceptable de nube/correo, revisión de configuración compartida y permisos de proveedor, bloqueo por PIN/biometría, cifrado de dispositivo y borrado remoto básico para las 3 tablets y 5 teléfonos. | `ACT-22`, `ACT-23`, `ACT-24`, `ACT-25` | ISO 27002: `5.23`, `8.1` · CIS v8: `3.6`, `4.3`, `6.3` (IG1) · NIST: `GV.PO-01`, `PR.DS-01` |

---

<!-- LANDSCAPE_START -->
#### 2.4. Tabla Relacional de Seguridad (25 Activos)
###### Tabla Relacional de Seguridad (25 Activos: `ACT-01` a `ACT-25`)

> **Nota sobre grupos CIS Controls v8:** Todos los controles marcados **`(IG1)`** pertenecen al Grupo de Implementación 1 (ciberhigiene esencial, 56 salvaguardas). Cuando una salvaguarda complementaria corresponde a madurez intermedia se etiqueta explícitamente como **`(IG2)`**.

| ID del activo | Nombre del activo | Amenaza | Vulnerabilidad | Impacto potencial | Control recomendado | Control ISO/IEC 27002:2022 | Referencia CIS Controls v8 | Función y subcategoría NIST CSF 2.0 | Origen del dato |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | :---: |
| `ACT-01` | Estaciones de trabajo de escritorio de oficinas administrativas (14 unidades) | Infección por *malware* o acceso indebido en puesto de trabajo | Parches desactualizados, antimalware no estandarizado y sesiones sin bloqueo automático | Pérdida de productividad administrativa, exposición de sesiones abiertas y propagación lateral en LAN | Antimalware gestionado, firewall de host, bloqueo automático de sesión y actualización mensual de SO/software | `8.1` User endpoint devices; `8.7` Protection against malware; `8.8` Management of technical vulnerabilities | `4.3` Automatic Session Locking (IG1); `4.5` Firewall on End-User Devices (IG1); `7.3` Automated OS Patch Mgmt (IG1); `10.1` Anti-Malware (IG1) | `PR.PS-02` Software maintenance; `PR.PS-05` Prevent unauthorized software | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-02` | Computadores portátiles corporativos (8 unidades) | Robo, pérdida física o acceso no autorizado fuera de la sede | Ausencia de cifrado de disco completo y acceso remoto sin MFA | Divulgación de información directiva, comercial o configuraciones técnicas privilegiadas | Cifrado de disco completo, resguardo físico, bloqueo automático, VPN/acceso remoto con MFA y antimalware | `8.1` User endpoint devices; `8.24` Use of cryptography; `7.8` Equipment siting and protection | `3.6` Encrypt Data on End-User Devices (IG1); `6.4` MFA for Remote Network Access (IG1); `4.3` Automatic Session Locking (IG1) | `PR.DS-01` Data-at-rest protected; `PR.AA-03` Authentication | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-03` | Estaciones técnicas de taller, bodega y diagnóstico (6 unidades) | Infección cruzada por medios externos o instalación de software no autorizado | Uso intensivo para diagnóstico de equipos de clientes sin aislamiento ni control de aplicaciones | Propagación de código malicioso hacia la LAN corporativa y alteración de herramientas de taller | Segmentación respecto de redes críticas, prohibición de software no autorizado, antimalware y parches periódicos | `8.7` Protection against malware; `8.19` Installation of software on operational systems; `8.22` Segregation of networks | `2.1` Inventory of Software (IG1); `10.1` Anti-Malware (IG1); `12.2` Secure Network Architecture (IG2) | `PR.PS-05` Unauthorized software prevented; `PR.IR-01` Networks protected | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-04` | Servidor de aplicaciones web y servicios internos | Explotación de vulnerabilidades del SO/servidor web o caída del equipo | Ausencia de DMZ, *hardening* formal, firewall de servidor y UPS dedicado | Indisponibilidad simultánea del portal, ERP y mesa de ayuda; posible compromiso de la lógica de negocio | *Hardening* de SO/servicios, firewall local, DMZ lógica, parches oportunos, UPS y monitoreo de logs | `8.8` Management of technical vulnerabilities; `8.9` Configuration management; `7.8` Equipment siting and protection | `4.1` Secure Config Process (IG1); `4.4` Firewall on Servers (IG1); `4.8` Disable Unnecessary Services (IG2); `7.3` OS Patching (IG1) | `PR.PS-01` Config management; `PR.IR-02` Environmental threats; `DE.CM-09` Runtime monitoring | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-05` | Servidor de base de datos relacional y archivos internos | Compromiso del servidor, *ransomware* o falla física grave | Acceso físico con cerradura estándar sin registro, sin cifrado en reposo ni auditoría centralizada | Pérdida, fuga o secuestro de las bases maestras y carpetas compartidas de toda la empresa | Control físico restringido a TI, UPS, firewall local, *hardening*, cifrado, logs centralizados y respaldo aislado | `7.2` Physical entry; `8.9` Configuration management; `8.13` Information backup; `8.15` Logging | `4.4` Firewall on Servers (IG1); `8.2` Collect Audit Logs (IG1); `11.4` Isolated Recovery Data (IG1) | `PR.IR-01` Logical access; `PR.DS-01` Data-at-rest; `DE.CM-09` Monitoring | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-06` | Base de datos relacional principal (`DB_AMAZONTECH`) | Inyección SQL, acceso privilegiado indebido o corrupción lógica | Falta de mínimo privilegio estricto, auditoría de consultas y separación dev/prod | Fuga o alteración masiva de clientes, inventario, pedidos y facturación; paralización operativa | Mínimo privilegio en SGBD, consultas parametrizadas, cifrado de datos sensibles, auditoría y copias verificadas | `5.15` Access control; `8.2` Privileged access rights; `8.24` Use of cryptography; `8.28` Secure coding | `3.3` Configure Data ACLs (IG1); `11.2` Automated Backups (IG1); `11.3` Protect Recovery Data (IG1); `16.1` Secure App Dev (IG2) | `PR.AA-05` Least privilege; `PR.DS-01` Data-at-rest; `PR.DS-11` Backups | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-07` | Base de datos de tickets de soporte y garantías | Acceso no autorizado, borrado accidental o alteración de bitácoras | Permisos amplios de edición y ausencia de trazabilidad de cambios | Pérdida de historial de garantías, reclamos de clientes y dificultad para auditar intervenciones | Separación de roles (lectura/edición/admin), respaldo periódico automático y registro de cambios | `5.18` Access rights; `8.13` Information backup; `8.15` Logging | `3.3` Configure Data ACLs (IG1); `8.2` Collect Audit Logs (IG1); `11.2` Automated Backups (IG1) | `PR.AA-05` Permissions managed; `PR.DS-11` Backups; `PR.PS-04` Log records | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-08` | Portal Web AMAZONTECH (catálogo, carrito y seguimiento de pedidos) | Ataques a servicios web (inyección, XSS) o tráfico interceptado | Ausencia de revisión OWASP, WAF y verificación formal de HTTPS/TLS | Manipulación de pedidos o precios, robo de sesiones de clientes y pérdida de reputación | HTTPS/TLS verificado, validación de entradas, cabeceras seguras, parches web y lista de verificación OWASP | `8.26` Application security requirements; `8.28` Secure coding; `8.24` Use of cryptography | `3.10` Encrypt Data in Transit (IG2); `7.4` Application Patch Mgmt (IG1); `16.1` Secure App Dev (IG2) | `PR.DS-02` Data-in-transit; `PR.PS-02` Software maintenance | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-09` | Panel administrativo del Portal Web | Toma de cuenta administrativa o escalamiento de privilegios | Ausencia de MFA, exposición sin restricciones de origen y falta de alertas | Fraude comercial, modificación masiva de catálogo/precios y acceso indebido a cuentas de clientes | MFA obligatorio, acceso restringido a red/perfiles autorizados, cuentas nominales y auditoría de acciones | `8.2` Privileged access rights; `8.5` Secure authentication; `8.15` Logging | `5.4` Dedicated Admin Accounts (IG1); `6.3` MFA External Apps (IG1); `6.5` MFA Admin Access (IG1) | `PR.AA-03` Authentication; `PR.AA-05` Least privilege; `PR.PS-04` Logging | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-10` | Sistema interno de ERP, inventario y facturación ligera | Alteración fraudulenta o accidental de stock, compras o comprobantes | Falta de segregación granular de roles y ausencia de control estricto de cambios | Inconsistencias financieras, descuadre de inventario y sanciones o pérdidas económicas | Roles RBAC por área (Ventas/Logística/Finanzas), cuentas individuales (no repudio), parches y logs | `5.15` Access control; `8.15` Logging; `8.8` Management of technical vulnerabilities | `5.1` Inventory of Accounts (IG1); `6.1` Access Granting Process (IG1); `7.4` Application Patch Mgmt (IG1) | `PR.AA-05` Separation of duties; `PR.PS-04` Logs for monitoring | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-11` | Plataforma web de Mesa de Ayuda (tickets) | Acceso indebido a información de soporte o indisponibilidad operativa | Actualizaciones manuales irregulares y permisos no revisados | Retraso en garantías e incidentes internos; exposición de datos de contacto de clientes | Control de acceso por perfil técnico, actualización programada y respaldo incluido en ciclo diario | `5.18` Access rights; `8.8` Technical vulnerabilities; `8.13` Information backup | `6.2` Access Revoking Process (IG1); `7.4` Application Patch Mgmt (IG1); `11.2` Automated Backups (IG1) | `PR.AA-05` Permissions reviewed; `PR.PS-02` Software maintained | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-12` | Servicio centralizado de autenticación interna (28 empleados) | Robo o reutilización de credenciales, fuerza bruta o compromiso de cuenta TI | Sin MFA ni política formal de contraseñas únicas y cuentas inactivas | Acceso transversal no autorizado a todos los sistemas y datos internos de la empresa | Contraseñas únicas y robustas, MFA para privilegiados, cuentas admin dedicadas y baja automática de inactivos | `5.17` Authentication information; `8.2` Privileged access rights; `8.5` Secure authentication | `5.2` Unique Passwords (IG1); `5.3` Disable Dormant Accounts (IG1); `5.4` Dedicated Admin Accounts (IG1); `6.5` MFA Admin (IG1) | `PR.AA-01` Identities managed; `PR.AA-03` Authentication | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-13` | Módulo de autenticación, sesiones y roles del Portal Web (180 clientes) | Secuestro de sesiones, *credential stuffing* o control de acceso roto | Controles básicos usuario/clave sin bloqueo de intentos ni MFA para roles admin | Suplantación de cuentas de clientes y acceso indebido a datos de terceros | Gestión segura de sesiones/cookies, límite de intentos, *hashing* robusto, HTTPS y MFA para administradores | `8.5` Secure authentication; `8.26` Application security requirements; `5.15` Access control | `5.2` Unique Passwords (IG1); `6.3` MFA External Apps (IG1); `16.1` Secure App Dev (IG2) | `PR.AA-02` Identity proofing/binding; `PR.AA-03` Authentication | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-14` | Registros personales y comerciales de 180 clientes digitales | Exfiltración, divulgación no autorizada o modificación indebida | Falta de clasificación formal, cifrado en reposo y capacitación en manejo de datos | Daño reputacional, pérdida de clientes y posibles consecuencias legales por protección de datos | Clasificación de datos, mínimo privilegio, cifrado en tránsito/reposo y formación sobre manejo de datos | `5.12` Classification of information; `8.24` Use of cryptography; `6.3` Security awareness & training | `3.1` Data Mgmt Process (IG1); `3.3` Configure Data ACLs (IG1); `14.4` Data Handling Training (IG1) | `ID.AM-07` Data inventory; `PR.DS-01` Data-at-rest; `PR.AT-01` Training | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-15` | Expedientes laborales, asistencia y nómina de 28 empleados | Acceso interno indebido o fuga por error humano/correo | Permisos amplios en carpetas compartidas y falta de cifrado de archivos | Vulneración de privacidad laboral, conflictos internos e incumplimiento normativo | Acceso exclusivo de Talento Humano y Gerencia, cifrado de respaldos/archivos y política de manejo seguro | `5.12` Classification of information; `5.15` Access control; `8.24` Use of cryptography | `3.3` Configure Data ACLs (IG1); `11.3` Protect Recovery Data (IG1); `14.4` Data Handling Training (IG1) | `PR.AA-05` Least privilege; `PR.DS-01` Data-at-rest | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-16` | Registros financieros, contables y comprobantes fiscales | Manipulación contable, pérdida de documentos o fraude por correo | Falta de trazabilidad estricta y controles débiles sobre autorizaciones de cambios | Pérdidas económicas directas, errores tributarios y pérdida de respaldo legal | Accesos nominales (no repudio), auditoría de modificaciones, respaldos aislados y capacitación anti-*phishing* | `5.15` Access control; `8.13` Information backup; `8.15` Logging | `3.1` Data Mgmt Process (IG1); `8.2` Collect Audit Logs (IG1); `11.4` Isolated Recovery Data (IG1) | `PR.DS-01` Data-at-rest; `PR.DS-11` Backups; `PR.PS-04` Logging | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-17` | Documentación técnica interna y configuraciones base | Divulgación que facilite reconocimiento técnico o desactualización | Almacenamiento sin control de versiones ni clasificación interna | Facilita planificación de ataques dirigidos y retrasa recuperación ante fallas | Control de acceso exclusivo de TI, prohibición de credenciales en texto plano e inventario actualizado | `5.12` Classification of information; `8.9` Configuration management | `1.1` Enterprise Asset Inventory (IG1); `4.1` Secure Config Process (IG1) | `ID.AM-01` Hardware inventory; `ID.AM-02` Software/service inventory; `PR.PS-01` Config mgmt | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-18` | Router perimetral / Firewall lógico y enlace a internet | Ataques externos, mala configuración de reglas o caída del enlace único | Sin IDS/IPS, DMZ ni monitoreo de logs; punto único de falla | Exposición de servicios internos, interrupción de nube y caída del portal web | Reglas de mínimo tráfico, cambio de cuentas por defecto, firmware al día, UPS, filtrado DNS y logs | `8.20` Network security; `8.21` Security of network services; `8.23` Web filtering | `4.2` Secure Network Config (IG1); `4.7` Manage Default Accounts (IG1); `9.2` DNS Filtering (IG1); `12.1` Network Up-to-Date (IG1) | `PR.IR-01` Networks protected; `DE.CM-01` Network monitoring | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-19` | Switch principal administrable y cableado estructurado LAN | Conexión de equipos no autorizados, propagación lateral o fallo físico | Sin VLANs/ACLs estrictas ni seguridad de puertos implementadas | Intercepción interna, afectación simultánea de varias áreas y caída total de LAN | Segmentación VLAN por áreas/servidores, ACLs internas, seguridad de puertos, firmware actualizado y gestión cifrada | `8.20` Network security; `8.22` Segregation of networks; `8.9` Configuration management | `4.2` Secure Network Config (IG1); `4.6` Securely Manage Assets (IG1); `12.1` Network Up-to-Date (IG1); `12.2` Secure Network Arch. (IG2) | `ID.AM-03` Data flows; `PR.IR-01` Network logical access | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-20` | Puntos de acceso inalámbricos y red Wi-Fi corporativa | Acceso inalámbrico no autorizado o interceptación de tráfico | Uso de clave compartida sin WPA3/802.1X ni actualización programada de firmware | Intrusión a la red corporativa y exposición de sesiones de portátiles y móviles | Cifrado WPA2/WPA3 robusto, rotación de credenciales, firmware actualizado y separación estricta de invitados | `8.20` Network security; `8.22` Segregation of networks; `8.24` Use of cryptography | `4.2` Secure Network Config (IG1); `12.1` Network Up-to-Date (IG1); `12.2` Secure Network Arch. (IG2) | `PR.DS-02` Data-in-transit; `PR.IR-01` Networks protected | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-21` | Red Wi-Fi de invitados (segmento lógico aislado) | Uso abusivo del ancho de banda o intento de salto hacia red corporativa | Posible fallo de configuración de aislamiento si no se verifica periódicamente | Riesgo bajo mientras siga aislada; afectación menor de disponibilidad si se satura | Mantener aislamiento lógico verificado, filtrado DNS/web básico y clave/portal temporal | `8.22` Segregation of networks; `8.23` Web filtering | `4.2` Secure Network Config (IG1); `9.2` DNS Filtering (IG1) | `PR.IR-01` Networks protected; `DE.CM-01` Network monitoring | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-22` | Tablets corporativas de verificación e inventario (3 unidades) | Pérdida, robo o acceso indebido en bodega/taller | Falta de MDM, cifrado obligatorio y bloqueo/borrado remoto | Exposición de datos operativos de inventario y órdenes de taller | Bloqueo por PIN/biometría, cifrado del dispositivo, parches automáticos y procedimiento de reporte por pérdida | `8.1` User endpoint devices; `8.24` Use of cryptography | `3.6` Encrypt End-User Devices (IG1); `4.3` Automatic Session Locking (IG1); `7.4` App Patch Mgmt (IG1) | `PR.DS-01` Data-at-rest; `PR.PS-02` Software maintenance | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-23` | Teléfonos móviles corporativos (5 unidades) | Extravío, *smishing* o fuga de contactos y mensajería interna | Sin políticas de seguridad móvil ni borrado remoto | Suplantación comercial básica, pérdida de contactos y exposición de mensajes de coordinación | Bloqueo automático, cifrado nativo, MFA en cuentas vinculadas y capacitación ante ingeniería social | `8.1` User endpoint devices; `6.3` Security awareness & training | `3.6` Encrypt End-User Devices (IG1); `4.3` Automatic Session Locking (IG1); `14.2` Social Engineering Training (IG1) | `PR.DS-01` Data-at-rest; `PR.AT-01` User awareness | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-24` | Servicio de correo corporativo y suite ofimática en la nube | *Phishing*, robo de credenciales o compartición accidental de archivos | Ausencia de MFA obligatorio y políticas de compartición/seguridad en nube | Compromiso de correo empresarial, fraude a clientes/proveedores y fuga de documentos | MFA obligatorio, revisión de permisos de compartición, filtrado básico y capacitación anti-*phishing* | `5.23` Cloud services security; `8.5` Secure authentication; `6.3` Security awareness & training | `6.3` MFA External Apps (IG1); `14.2` Social Engineering Training (IG1); `14.6` Reporting Incidents (IG1) | `GV.PO-01` Cybersecurity policy; `PR.AA-03` Authentication; `PR.AT-01` Training | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |
| `ACT-25` | Servicio de almacenamiento y respaldo externo en la nube | Eliminación maliciosa, acceso indebido o respaldo corrupto no recuperable | Falta de MFA en consola nube, copia inmutable y pruebas de restauración | Pérdida irreversible de continuidad ante *ransomware*, incendio o fallo grave en sede | MFA administrativo, cifrado de copias, instancia aislada/versionada y pruebas trimestrales de restauración | `5.23` Cloud services security; `8.13` Information backup; `5.30` ICT readiness for continuity | `11.1` Data Recovery Process (IG1); `11.2` Automated Backups (IG1); `11.3` Protect Recovery Data (IG1); `11.4` Isolated Recovery Data (IG1) | `PR.DS-11` Backups created/tested; `RC.RP-01` Recovery plan executed | 🟣 Activo / 🟢 Códigos / ⚪ Análisis |

---
<!-- LANDSCAPE_END -->

#### 2.5. Justificación de los Controles Prioritarios

Dado que AMAZONTECH dispone de un equipo reducido de **3 perfiles de TI** 🟣 y recursos propios de una pequeña empresa, no es viable desplegar todas las medidas simultáneamente. La selección preliminar prioriza los controles en tres oleadas lógicas según **criticidad del activo**, **consecuencias potenciales**, **costo estimado relativo** (sin inventar cotizaciones comerciales), **esfuerzo de implementación**, **recursos humanos disponibles** y **beneficios esperados** ⚪:

##### Oleada 1 — Prioridad Inmediata (Quick Wins y Activos Críticos CID 8–9)
1. **MFA, cuentas únicas y separación de privilegios (`M-04`, `M-05`):** protege `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-24` y `ACT-25`. **Costo relativo:** bajo (muchas plataformas de nube y sistemas incluyen MFA nativo). **Esfuerzo:** bajo–medio. **RR. HH.:** Coordinador de TI y Administrador de Sistemas. **Beneficio:** reduce drásticamente el riesgo de toma de cuentas administrativas y robo de credenciales, que constituye uno de los vectores más frecuentes en pymes.
2. **Fortalecimiento de respaldos y prueba de restauración (`M-03`):** protege `ACT-05`, `ACT-06`, `ACT-14`, `ACT-16` y `ACT-25`. **Costo relativo:** bajo–medio (aprovecha el servicio de nube ya existente añadiendo copia aislada/versionado). **Esfuerzo:** medio. **RR. HH.:** Administrador de Sistemas. **Beneficio:** asegura continuidad y recuperación real frente a fallos graves o *ransomware*.
3. **Actualización de sistemas, antimalware y *hardening* básico (`M-07`, `M-11`):** protege servidores, equipos y perímetro (`ACT-01`–`ACT-05`, `ACT-18`). **Costo relativo:** bajo–medio. **Esfuerzo:** medio (requiere calendario mensual). **RR. HH.:** Técnico de Soporte (estaciones) y Administrador de Sistemas (servidores/red). **Beneficio:** cierra vulnerabilidades conocidas antes de que sean explotadas de forma automatizada.
4. **Cifrado de tránsito y de dispositivos portátiles (`M-08`):** protege `ACT-02`, `ACT-08`, `ACT-09`, `ACT-14` y `ACT-16`. **Costo relativo:** bajo (certificados TLS estándar y cifrado nativo del SO en los 8 portátiles). **Esfuerzo:** bajo–medio. **Beneficio:** protege los datos de los 180 clientes en tránsito y evita exposición si se pierde un portátil.

##### Oleada 2 — Prioridad Corto Plazo (Estructural y de Red)
5. **Segmentación lógica de red LAN/Wi-Fi y DMZ (`M-06`):** protege `ACT-04`, `ACT-05`, `ACT-18`–`ACT-21`. **Costo relativo:** bajo–medio (si el switch `ACT-19` es administrable) a medio (si requiere reemplazo de APs). **Esfuerzo:** medio–alto (planificación y ventanas de mantenimiento). **Beneficio:** frena propagación lateral entre áreas, invitados y servidores críticos.
6. **Capacitación básica del personal (`M-09`):** cubre los **28 empleados**. **Costo relativo:** bajo. **Esfuerzo:** bajo (charlas internas semestrales). **Beneficio:** reduce errores humanos y susceptibilidad al *phishing*.
7. **Control de acceso físico y protección ambiental básica (`M-01`, `M-02`):** protege `ACT-04`, `ACT-05`, `ACT-18` y `ACT-19`. **Costo relativo:** bajo–medio (registro de acceso y UPS básicos). **Esfuerzo:** bajo. **Beneficio:** mitiga cortes eléctricos, acceso físico indebido y pérdida de hardware.

##### Oleada 3 — Prioridad Mediano Plazo (Visibilidad y Madurez)
8. **Registro y monitoreo centralizado de eventos (`M-10`) y gestión formal de móviles/nube (`M-12`):** **Costo relativo:** medio (tiempo de configuración y operación continua). **Esfuerzo:** medio–alto (carga significativa para solo 3 personas de TI, mitigada usando herramientas de código abierto en fases posteriores como la Sección 7). **Beneficio:** aporta trazabilidad, detección temprana y control sobre dispositivos móviles.

> **Condición de revisión ⚪:** Esta priorización es **preliminar**. **La valoración definitiva de prioridad se revisará y ajustará cuando se complete la matriz de riesgos de la Sección 3**, incorporando las estimaciones formales de probabilidad, impacto y nivel de riesgo por amenaza.

---

<!-- PAGE_BREAK -->

### 4.3. Sección 3 — Gestión del Riesgo, Amenazas, Vulnerabilidades y Priorización

#### 3.1. Identificación de Amenazas Internas y Externas

Se analizan las **13 amenazas clave** aplicables al entorno organizacional de AMAZONTECH 🟢🟣⚪:

| N.° | Amenaza | Origen típico | Activos afectados (`ACT-xx`) | Vulnerabilidades asociadas | Posibles consecuencias |
| :-: | --- | :---: | --- | --- | --- |
| 1 | **Malware** | Externa / Interna | `ACT-01`, `ACT-02`, `ACT-03`, `ACT-04` | Parches irregulares, antimalware no estandarizado y conexión de equipos de taller sin aislamiento. | Lentitud o inutilización de puestos, propagación lateral en LAN y robo de información local. |
| 2 | **Ransomware** | Externa | `ACT-04`, `ACT-05`, `ACT-06`, `ACT-25` | Falta de copias inmutables probadas, ausencia de EDR y red plana sin segmentación de BD. | Cifrado malicioso de bases maestras y archivos compartidos, parálisis comercial y pérdida de datos. |
| 3 | **Phishing** | Externa | `ACT-24`, `ACT-12`, `ACT-13`, `ACT-01` | Correo nube sin MFA obligatorio y falta de formación periódica contra engaños digitales. | Robo de credenciales, suplantación ante clientes/proveedores y puerta de entrada a malware. |
| 4 | **Accesos no autorizados** | Externa / Interna | `ACT-05`, `ACT-09`, `ACT-15`, `ACT-17`, `ACT-19`, `ACT-21` | Sin MFA admin, permisos amplios en carpetas, falta de VLANs/ACLs/Port-Security y control físico básico. | Consulta o alteración indebida de nómina, precios, cuentas o infraestructura interna. |
| 5 | **Pérdida de información** | Interna / Externa | `ACT-02`, `ACT-14`, `ACT-22`, `ACT-25` | Portátiles/tablets sin cifrado ni MDM, falta de pruebas de restauración e inmutabilidad en nube. | Pérdida irreversible de registros críticos, daño reputacional e incumplimiento de protección de datos. |
| 6 | **Robo de credenciales** | Externa / Interna | `ACT-12`, `ACT-13`, `ACT-09`, `ACT-24` | Contraseñas reutilizadas o débiles, ausencia de MFA y sin bloqueo ante intentos repetidos. | Toma de cuentas privilegiadas o de clientes, fraude comercial y acceso transversal. |
| 7 | **Ingeniería social** | Externa | `ACT-16`, `ACT-23`, `ACT-24` | Sin verificación doble en pagos ni guía anti-*smishing* / manipulación telefónica. | Fraudes financieros, divulgación involuntaria de información sensible y suplantación. |
| 8 | **Errores humanos** | Interna | `ACT-07`, `ACT-10`, `ACT-15`, `ACT-16` | Permisos amplios, falta de segregación de funciones y validaciones insuficientes en ERP/tickets. | Borrado accidental de bitácoras, descuadres de stock/facturación y envíos erróneos de archivos. |
| 9 | **Configuraciones inseguras** | Interna | `ACT-04`, `ACT-11`, `ACT-18`, `ACT-19` | Ausencia de *hardening*, cuentas por defecto, servicios innecesarios y falta de revisión de reglas. | Exposición innecesaria de servicios internos, brechas de red y fallos de disponibilidad. |
| 10 | **Ataques contra aplicaciones web** | Externa | `ACT-08`, `ACT-09`, `ACT-13` | Falta de revisión OWASP, WAF, validación estricta de entradas y verificación formal HTTPS/TLS. | Manipulación de pedidos/precios, inyección, XSS o secuestro de sesiones de los 180 clientes. |
| 11 | **Riesgos de seguridad en bases de datos** | Externa / Interna | `ACT-06`, `ACT-07`, `ACT-05` | Privilegios excesivos en SGBD, sin auditoría de consultas ni separación entre ambientes. | Exfiltración masiva, alteración de integridad transaccional o corrupción lógica de `DB_AMAZONTECH`. |
| 12 | **Interceptación de comunicaciones inalámbricas** | Externa | `ACT-20`, `ACT-21`, `ACT-02`, `ACT-22` | Clave compartida sin WPA3/802.1X ni rotación periódica de credenciales Wi-Fi. | Captura de tráfico no cifrado, acceso no autorizado a la red corporativa o salto desde invitados. |
| 13 | **Fallos eléctricos y tecnológicos** | Física / Externa | `ACT-04`, `ACT-05`, `ACT-18`, `ACT-25` | Sin UPS administrable, enlace único ISP sin SLA formal y dependencia de proveedor externo nube. | Interrupción de servicios críticos, corrupción de discos o indisponibilidad temporal del portal y correo. |

---

#### 3.2. Caracterización de Perfiles de Atacantes (Conceptual)

Análisis conceptual sin procedimientos de explotación ni pruebas reales 🟢⚪:

| Perfil | Motivación y capacidad | Posibles riesgos asociados en AMAZONTECH |
| --- | --- | --- |
| **Usuario interno negligente** | Sin intención maliciosa; actúa por desconocimiento, prisa o descuido (error humano, clic en *phishing*). | `R-04`, `R-10`, `R-14`, `R-23`, `R-25` |
| **Usuario interno malintencionado** | Intención deliberada de daño, fraude o lucro abusando de accesos legítimos (empleado o ex empleado). | `R-02`, `R-05`, `R-10`, `R-17` |
| **Atacante externo** | Individuo que busca comprometer servicios expuestos a internet para acceder, alterar o extraer información. | `R-03`, `R-07`, `R-12`, `R-16` |
| **Ciberdelincuente** | Actor con motivación económica organizada (*ransomware*, robo de credenciales, fraude de correo). | `R-01`, `R-02`, `R-04`, `R-13`, `R-19` |
| **Bot automatizado** | Programas que rastrean masivamente internet buscando formularios, contraseñas débiles o fallas conocidas. | `R-03`, `R-07`, `R-11`, `R-12` |
| **Competidor desleal** | Interés en obtener listas de precios, cartera de clientes o afectar la reputación y disponibilidad comercial. | `R-09`, `R-14`, `R-16`, `R-27` |
| **Atacante oportunista** | Aprovecha descuidos evidentes (Wi-Fi débil, equipo perdido, puerto libre en sede) sin ataque dirigido complejo. | `R-14`, `R-15`, `R-16`, `R-22`, `R-28` |

---

#### 3.3. Metodología de Evaluación de Riesgos (Matriz 5 × 5)

Se aplica una evaluación cuantitativa-cualitativa basada en la fórmula: **`NR = Probabilidad × Impacto`** (rango de **1 a 25**) 🟢⚪:

##### Escala de Probabilidad (`P`)
| Valor | Nivel | Criterio concreto para AMAZONTECH |
| :-: | :---: | --- |
| **1** | **Muy baja** | Evento excepcional; requeriría condiciones poco probables o cuenta con controles sólidos o alta fiabilidad del proveedor. |
| **2** | **Baja** | Poco frecuente; podría ocurrir de forma ocasional en un horizonte de varios años dadas las condiciones actuales. |
| **3** | **Media** | Plausible dentro del año operativo; existen vulnerabilidades conocidas sin control formalizado en la PYME. |
| **4** | **Alta** | Frecuente o muy plausible en pocos meses; ausencia de controles esenciales en activos expuestos o críticos. |
| **5** | **Muy alta** | Casi seguro que se materialice en el corto plazo; vector masivo habitual sin barreras preventivas básicas (p. ej., correo sin MFA). |

##### Escala de Impacto (`I`)
| Valor | Nivel | Criterio concreto para AMAZONTECH |
| :-: | :---: | --- |
| **1** | **Insignificante** | Efecto mínimo o imperceptible en la operación, sin fuga ni pérdida de datos relevantes. |
| **2** | **Menor** | Afectación acotada a un equipo o servicio secundario; reproceso leve, reversible en pocas horas. |
| **3** | **Moderado** | Interrupción parcial de un área o inconsistencias operativas que toman hasta un día en resolverse. |
| **4** | **Grave** | Impacto económico, reputacional o de privacidad relevante; caída de servicio principal o afectación a múltiples áreas/clientes. |
| **5** | **Muy grave** | Parálisis crítica del negocio, pérdida irreversible de datos maestros, fuga masiva de información sensible o consecuencias legales severas. |

##### Rangos de Clasificación (`NR = P × I`)
- **16 a 25 — 🔴 Crítico:** atención inmediata y contención prioritaria.
- **10 a 15 — 🟠 Alto:** tratamiento prioritario a corto o mediano plazo.
- **5 a 9 — 🟡 Moderado:** controles preventivos, correctivos o de monitoreo planificados.
- **1 a 4 — 🟢 Bajo:** seguimiento periódico, aceptación documentada o transferencia menor.

##### Estrategias de Tratamiento
- **Mitigar:** aplicar controles técnicos, físicos u organizativos para reducir probabilidad y/o impacto.
- **Transferir:** trasladar parte de las consecuencias económicas o de servicio mediante acuerdos SLA contractuales o pólizas.
- **Evitar:** eliminar la actividad o práctica riesgosa (p. ej., prohibir conectar equipos de clientes en reparación a la LAN).
- **Aceptar:** asumir formalmente un riesgo bajo cuando el costo de mitigación adicional supera su beneficio, manteniendo vigilancia.

---

<!-- LANDSCAPE_START -->
#### 3.3. Matriz Básica de Riesgos (30 Riesgos: `R-01` a `R-30`)
| ID del riesgo | ID del activo | Nombre del activo | Amenaza | Vulnerabilidad | Probabilidad | Justificación de la probabilidad | Impacto | Justificación del impacto | Nivel de riesgo (P×I) | Clasificación | Tratamiento | Medida de seguridad propuesta | Responsable funcional | Plazo de implementación | Origen del dato |
| --- | --- | --- | --- | --- | :-: | --- | :-: | --- | :-: | :---: | :---: | --- | --- | :---: | :---: |
| `R-01` | `ACT-06` | Base de datos relacional principal (DB_AMAZONTECH) | Ransomware | Falta de copia aislada/inmutable verificada, pruebas de restauración y segmentación entre usuarios y BD | 4 | Alta frecuencia del ransomware contra pymes con equipos conectados y sin segmentación ni EDR estandarizado. | 5 | Cifrado o secuestro de DB_AMAZONTECH paralizaría ventas, inventario y facturación con pérdida crítica de datos. | **20** | **Crítico** | Mitigar | Respaldos 3-2-1 automatizados con copia inmutable en nube (M-03), EDR básico (M-11) y segmentación LAN/BD (M-06) | Coordinador de TI y Admin. de Sistemas | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-02` | `ACT-12` | Servicio centralizado de autenticación interna (28 emp.) | Robo de credenciales | Ausencia de MFA obligatorio, política de contraseñas únicas y cuentas administrativas separadas | 4 | Las cuentas internas con solo usuario/clave son objetivo frecuente ante phishing o reutilización de contraseñas. | 5 | Comprometer el directorio interno otorga acceso transversal a los 28 puestos y sistemas críticos, incluidos los 3 perfiles TI. | **20** | **Crítico** | Mitigar | Implementar MFA en cuentas privilegiadas, gestor de contraseñas únicas y cuentas admin dedicadas (M-04, M-05) | Coordinador de TI y Seguridad | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-03` | `ACT-09` | Panel administrativo del Portal Web | Accesos no autorizados | Panel administrativo web sin MFA, sin restricción de origen ni alertas de sesión | 4 | Los paneles de administración web atraen intentos continuos de bots automatizados y fuerza bruta. | 4 | Alteración masiva de precios, pedidos o cuentas de los 180 clientes digitales con impacto comercial directo. | **16** | **Crítico** | Mitigar | MFA administrativo obligatorio, restricción de acceso, cuentas nominales y revisión de logs de acceso (M-04, M-05, M-10) | Admin. de Sistemas y Redes / Ventas | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-04` | `ACT-24` | Servicio de correo corporativo y suite ofimática en nube | Phishing | Correo corporativo en nube sin MFA obligatorio ni capacitación periódica anti-phishing | 5 | El correo es el vector externo más común y automatizado contra pymes sin formación ni segundo factor. | 4 | Compromiso del correo permite fraude a clientes/proveedores, fuga de documentos y escalamiento hacia otros servicios. | **20** | **Crítico** | Mitigar | MFA obligatorio en 28 cuentas de correo/nube, filtrado básico y taller anti-phishing inicial (M-04, M-09, M-12) | Coordinador de TI / Talento Humano | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-05` | `ACT-05` | Servidor de base de datos relacional y archivos internos | Accesos no autorizados | Red LAN sin VLANs/ACLs estrictas ni DMZ; acceso físico con cerradura estándar sin registro | 4 | Sin segmentación lógica interna, cualquier equipo comprometido de las 7 áreas alcanza directamente el servidor BD. | 4 | Exposición simultánea de bases maestras y carpetas compartidas administrativas de toda la empresa. | **16** | **Crítico** | Mitigar | Segmentación VLAN para zona de servidores, ACLs de filtrado, firewall de host y bitácora física (M-01, M-06, M-11) | Admin. de Sistemas y Redes | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-06` | `ACT-25` | Servicio de almacenamiento y respaldo externo en la nube | Pérdida de información | Copias en nube sin inmutabilidad, sin MFA en consola ni pruebas documentadas de restauración | 3 | Posibilidad media de borrado accidental, corrupción silenciosa o acceso indebido a la consola de respaldos. | 5 | Sin respaldo íntegro recuperable, un incidente grave produciría pérdida irreversible de datos y cierre operativo. | **15** | **Alto** | Mitigar | Habilitar MFA y versionado inmutable en consola nube + calendario trimestral de pruebas de restauración (M-03, M-04) | Coordinador de TI y Seguridad | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-07` | `ACT-08` | Portal Web AMAZONTECH (catálogo y pedidos) | Ataques contra aplicaciones web | Ausencia de revisión OWASP, WAF y verificación formal de validación de entradas y HTTPS | 4 | Al estar expuesto a 180 clientes y visitantes públicos, recibe escaneos constantes de bots oportunistas. | 4 | Manipulación de pedidos, inyección, XSS o pérdida de confianza de los clientes en el canal digital. | **16** | **Crítico** | Mitigar | Validación de entradas, consultas parametrizadas, TLS vigente y lista de verificación OWASP en entorno controlado (M-08, M-07) | Admin. de Sistemas y Redes / TI | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-08` | `ACT-04` | Servidor de aplicaciones web y servicios internos | Configuraciones inseguras | Servidor de aplicaciones sin hardening formal, servicios innecesarios activos ni DMZ lógica | 3 | Frecuente en entornos PYME administrados por un equipo pequeño sin línea base documentada. | 5 | Caída o compromiso simultáneo del portal web, ERP ligero y mesa de ayuda. | **15** | **Alto** | Mitigar | Aplicar línea base de hardening, firewall local, deshabilitar servicios innecesarios y DMZ lógica (M-06, M-07, M-11) | Admin. de Sistemas y Redes | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-09` | `ACT-14` | Registros personales y comerciales de 180 clientes digitales | Pérdida de información | Datos de 180 clientes sin cifrado en reposo, ACLs granulares ni formación en LOPDP | 3 | Exposición plausible por envío erróneo, extracción indebida o compromiso de aplicación sin cifrado. | 5 | Daño reputacional severo y eventuales consecuencias legales bajo normativa de protección de datos personales. | **15** | **Alto** | Mitigar | Clasificación de datos, permisos mínimos, cifrado en tránsito/reposo y capacitación de manejo seguro (M-05, M-08, M-09) | Ventas / Coordinador de TI | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-10` | `ACT-10` | Sistema interno de ERP, inventario y facturación ligera | Errores humanos | Falta de segregación granular de roles y controles de validación en inventario y facturación | 4 | Alta probabilidad de digitación errónea o eliminación accidental en operación diaria de Ventas y Logística. | 3 | Descuadres de stock, errores de facturación y reprocesos administrativos moderados. | **12** | **Alto** | Mitigar | Perfiles RBAC por departamento, cuentas nominales, validaciones de formulario y logs de cambios (M-05, M-10) | Administración y Finanzas / Logística | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-11` | `ACT-13` | Módulo de autenticación y sesiones del Portal Web (180 cli.) | Robo de credenciales | Módulo web de clientes sin límite de intentos ni protección reforzada de cookies/sesiones | 4 | Bots automatizados ejecutan pruebas de relleno de credenciales de forma permanente contra portales públicos. | 3 | Suplantación de cuentas de clientes digitales y acceso indebido a pedidos propios. | **12** | **Alto** | Mitigar | Límite de intentos, hashing robusto, protección de cookies, TLS y opción MFA para cuentas críticas (M-04, M-08) | Admin. de Sistemas y Redes | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-12` | `ACT-18` | Router perimetral / Firewall lógico y enlace a internet | Configuraciones inseguras | Router/firewall sin IDS/IPS, revisión de cuentas por defecto ni monitoreo de eventos | 3 | Cambios manuales sin bitácora o firmware pendiente suelen dejar reglas permisivas en el perímetro. | 4 | Exposición de servicios internos a internet o bloqueo accidental del tráfico comercial. | **12** | **Alto** | Mitigar | Hardening perimetral, cambio de credenciales por defecto, reglas de mínimo privilegio, DNS seguro y firmware al día (M-06, M-07, M-11) | Admin. de Sistemas y Redes | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-13` | `ACT-16` | Registros financieros, contables y comprobantes fiscales | Ingeniería social | Ausencia de doble verificación en pagos/cambios y falta de capacitación contra engaños | 3 | Las áreas contables y gerenciales son blanco frecuente de suplantación de proveedores o directivos. | 4 | Transferencias erróneas, fraude financiero o alteración de comprobantes internos. | **12** | **Alto** | Mitigar | Procedimiento de doble confirmación fuera de banda y capacitación en ingeniería social (M-09, M-05) | Administración y Finanzas / Gerencia | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-14` | `ACT-02` | Computadores portátiles corporativos (8 uds.) | Pérdida de información | 8 portátiles corporativos móviles sin cifrado de disco completo ni bloqueo remoto | 3 | Equipos usados en Gerencia, Ventas externas, Soporte de campo y TI tienen mayor riesgo de extravío o hurto. | 4 | Exposición directa de documentos directivos, datos comerciales o configuraciones privilegiadas. | **12** | **Alto** | Mitigar | Activar cifrado nativo de disco completo, bloqueo automático y resguardo físico/candados (M-02, M-08) | Técnico de Soporte / Coordinador de TI | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-15` | `ACT-19` | Switch principal administrable y cableado LAN | Accesos no autorizados | Switch principal sin VLANs estrictas, ACLs ni seguridad de puertos (port-security) | 3 | En sede con visitantes y taller, un puerto de red libre sin control permite conexión física no autorizada. | 4 | Interceptación interna de tráfico o propagación lateral entre áreas y servidores. | **12** | **Alto** | Mitigar | Configurar VLANs por función, desactivar puertos no usados, Port-Security y gestión cifrada (M-06) | Admin. de Sistemas y Redes | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-16` | `ACT-20` | Puntos de acceso y red Wi-Fi corporativa | Interceptación de comunicaciones inalámbricas | Wi-Fi corporativa con clave compartida sin WPA3/802.1X ni rotación periódica | 3 | Cobertura inalámbrica accesible desde zonas adyacentes aumenta riesgo de escucha o acceso indebido. | 4 | Intrusión en la red corporativa y posible interceptación de sesiones de portátiles y móviles. | **12** | **Alto** | Mitigar | Migrar a WPA2/WPA3 robusto, rotar claves ante bajas, actualizar firmware y aislar invitados (M-06, M-07) | Admin. de Sistemas y Redes | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-17` | `ACT-15` | Expedientes laborales y nómina de 28 empleados | Accesos no autorizados | Expedientes laborales y nómina en carpetas compartidas sin cifrado ni permisos estrictos | 2 | Equipo pequeño de confianza reduce frecuencia, aunque el error o usuario malintencionado sigue siendo posible. | 5 | Afectación grave a la privacidad de los 28 empleados, conflictos internos y sanciones legales. | **10** | **Alto** | Mitigar | Restringir acceso exclusivamente a TH y Gerencia, cifrar archivos sensibles y auditar lecturas (M-05, M-08) | Talento Humano / Coordinador de TI | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-18` | `ACT-01` | Estaciones de trabajo de escritorio administrativas (14 uds.) | Malware | 14 estaciones administrativas con parches irregulares y antimalware no estandarizado | 4 | Uso diario intensivo de navegador, descargas y correo facilita infecciones oportunistas. | 3 | Interrupción de labores administrativas y riesgo de salto de infección hacia servidores. | **12** | **Alto** | Mitigar | Estandarizar antimalware/EDR gestionado, firewall de host, parches mensuales y bloqueo automático (M-07, M-11) | Técnico de Soporte y Mesa de Ayuda | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-19` | `ACT-06` | Base de datos relacional principal (DB_AMAZONTECH) | Riesgos de seguridad en bases de datos | Privilegios excesivos en SGBD, falta de auditoría de consultas y separación dev/prod | 3 | Las malas prácticas de acceso y validación en BD son habituales si no existe revisión técnica formal. | 5 | Extracción o modificación masiva de clientes, precios, pedidos e historial contable. | **15** | **Alto** | Mitigar | Mínimo privilegio en SGBD, cuentas por rol, consultas preparadas y habilitación de auditoría básica (M-05, M-10) | Admin. de Sistemas y Redes | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-20` | `ACT-04` | Servidor de aplicaciones web y servicios internos | Fallos eléctricos y tecnológicos | Ausencia de UPS dedicado y protección eléctrica en servidor de aplicaciones | 3 | En ciudades intermedias ocurren variaciones de voltaje o cortes breves periódicos. | 4 | Apagados abruptos, daño de hardware o corrupción de servicios web y ERP. | **12** | **Alto** | Mitigar | Instalar unidad UPS adecuada para rack/servidores/router/switch y revisión eléctrica básica (M-02) | Admin. de Sistemas y Redes | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-21` | `ACT-18` | Router perimetral / Firewall lógico y enlace a internet | Fallos eléctricos y tecnológicos | Dependencia de un único proveedor de internet sin SLA formal de recuperación ni respaldo | 3 | Posibles caídas externas del enlace de ISP durante la jornada comercial. | 3 | Interrupción temporal de correo en nube, respaldos y acceso externo al portal web. | **9** | **Moderado** | Transferir | Contratar plan empresarial con SLA de disponibilidad y soporte prioritario (opción contingencia móvil 4G/5G de respaldo) | Coordinador de TI / Gerencia General | 3 a 6 meses | 🟣 Activo / ⚪ Valoración |
| `R-22` | `ACT-03` | Estaciones técnicas de taller y bodega (6 uds.) | Malware | Posible conexión directa de equipos de clientes en reparación a la red LAN corporativa | 3 | Los equipos que ingresan al taller pueden traer malware o configuraciones inseguras. | 3 | Contaminación cruzada de las estaciones de taller/bodega o de la LAN interna. | **9** | **Moderado** | Evitar | Prohibir la conexión de equipos en diagnóstico a la LAN corporativa; usar banco de pruebas aislado/sin acceso interno | Supervisor de Soporte Técnico / TI | 0 a 30 días | 🟣 Activo / ⚪ Valoración |
| `R-23` | `ACT-07` | Base de datos de tickets de soporte y garantías | Errores humanos | Permisos amplios de edición en BD de tickets y garantías sin historial de cambios | 3 | Manipulación diaria por 7 integrantes de Soporte Técnico aumenta probabilidad de borrado accidental. | 3 | Pérdida de trazabilidad de reparaciones y reclamos de garantía. | **9** | **Moderado** | Mitigar | Separar roles de lectura/edición/eliminación, incluir BD en respaldo automático y habilitar logs (M-03, M-05, M-10) | Soporte Técnico / Admin. de Sistemas | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-24` | `ACT-11` | Plataforma web de Mesa de Ayuda (tickets) | Configuraciones inseguras | Plataforma de Mesa de Ayuda con parches manuales eventuales y sin revisión de cuentas | 3 | Mantenimiento reactivo típico cuando el equipo TI prioriza otras incidencias. | 3 | Indisponibilidad temporal del registro de soporte o acceso no autorizado a datos de contacto. | **9** | **Moderado** | Mitigar | Calendario mensual de parches, revisión semestral de cuentas y recolección básica de logs (M-05, M-07, M-10) | Técnico de Soporte y Mesa de Ayuda | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
| `R-25` | `ACT-22` | Tablets corporativas de inventario y taller (3 uds.) | Pérdida de información | 3 tablets corporativas sin MDM, cifrado obligatorio ni borrado remoto | 3 | Uso en movimiento entre bodega y taller incrementa probabilidad de extravío o golpe. | 2 | Exposición acotada de conteos de inventario y órdenes de recepción sin datos maestros. | **6** | **Moderado** | Mitigar | PIN/biometría obligatorios, cifrado nativo, MDM básico y procedimiento de reporte de pérdida (M-12) | Logística / Técnico de Soporte | 3 a 6 meses | 🟣 Activo / ⚪ Valoración |
| `R-26` | `ACT-23` | Teléfonos móviles corporativos (5 uds.) | Ingeniería social | 5 teléfonos corporativos sin política móvil formal ni MFA en apps vinculadas | 3 | Mensajes smishing o llamadas engañosas afectan con frecuencia a líneas de atención comercial y soporte. | 2 | Pérdida de contactos o suplantación menor en mensajería de coordinación. | **6** | **Moderado** | Mitigar | Bloqueo automático, MFA en apps corporativas, MDM básico y guía breve anti-smishing (M-09, M-12) | Coordinador de TI / Gerencia | 3 a 6 meses | 🟣 Activo / ⚪ Valoración |
| `R-27` | `ACT-17` | Documentación técnica interna y configuraciones base | Accesos no autorizados | Documentación técnica sin control de versiones ni clasificación interna formal | 2 | Acceso restringido informalmente a TI limita la exposición externa frecuente. | 3 | Divulgación de la arquitectura lógica facilitaría reconocimiento previo por atacantes. | **6** | **Moderado** | Mitigar | Repositorio controlado solo para TI, sin credenciales en texto plano y revisión semestral (M-05, M-10) | Coordinador de TI y Seguridad | 3 a 6 meses | 🟣 Activo / ⚪ Valoración |
| `R-28` | `ACT-21` | Red Wi-Fi de invitados (segmento lógico aislado) | Accesos no autorizados | Wi-Fi de invitados sin límite de ancho de banda ni portal temporal | 2 | Red de cortesía aislada con baja probabilidad de afectar procesos internos si se mantiene separada. | 2 | Saturación menor de ancho de banda sin compromiso de datos corporativos. | **4** | **Bajo** | Aceptar | Aceptar el riesgo residual menor verificando semestralmente el aislamiento lógico respecto a la LAN corporativa | Admin. de Sistemas y Redes | 3 a 6 meses | 🟣 Activo / ⚪ Valoración |
| `R-29` | `ACT-25` | Servicio de almacenamiento y respaldo externo en la nube | Fallos eléctricos y tecnológicos | Dependencia de disponibilidad del proveedor de almacenamiento externo en nube | 1 | Proveedores reconocidos de nube ofrecen alta disponibilidad general; cortes prolongados son poco frecuentes. | 4 | Indisponibilidad temporal de las copias externas si coincide con un incidente en sede. | **4** | **Bajo** | Transferir | Establecer acuerdos SLA/contractuales con el proveedor nube y conservar copia local aislada complementaria | Coordinador de TI / Gerencia General | 3 a 6 meses | 🟣 Activo / ⚪ Valoración |
| `R-30` | `ACT-05` | Servidor de base de datos relacional y archivos internos | Fallos eléctricos y tecnológicos | Ausencia de monitoreo térmico/energético y respaldo UPS en servidor BD | 2 | Sede única con ventilación básica puede sufrir sobrecalentamiento o fallos de energía. | 4 | Daño físico de discos o interrupción crítica del servidor de base de datos. | **8** | **Moderado** | Mitigar | Conectar servidor BD al UPS administrable, mejorar ventilación y revisar salud de discos mensualmente (M-02) | Admin. de Sistemas y Redes | 1 a 3 meses | 🟣 Activo / ⚪ Valoración |
<!-- LANDSCAPE_END -->

#### 4.3.5. Mapa de Calor 5 × 5 y Priorización de Riesgos (3.3 y 3.4)

![Figura 2 — Mapa de calor de riesgos 5x5 de AMAZONTECH](../evidencias/06_mapa_calor_riesgos.png)

* **Figura 2.** *Mapa de calor de riesgos 5 × 5 de AMAZONTECH.* **Descripción:** Distribución visual de los 30 riesgos iniciales hipotéticos (`R-01` a `R-30`) sobre la matriz Probabilidad × Impacto, diferenciando los niveles Crítico (rojo), Alto (naranja), Moderado (amarillo) y Bajo (verde), la distribución por tratamiento y el riesgo prioritario para video (`R-01★`). **Fuente:** Elaboración propia basada en la matriz de riesgos de la Sección 3 (🟣 datos ficticios / ⚪ juicio del analista).

###### Tabla Equivalente del Mapa de Calor 5 × 5 (Tabla Equivalente en Markdown)

| Probabilidad ↓ \ Impacto → | **1 — Insignificante** | **2 — Menor** | **3 — Moderado** | **4 — Grave** | **5 — Muy grave** |
| --- | :---: | :---: | :---: | :---: | :---: |
| **5 — Muy alta** | 🟡 **5** (Moderado)<br>— | 🟠 **10** (Alto)<br>— | 🟠 **15** (Alto)<br>— | 🔴 **20** (Crítico)<br>R-04 | 🔴 **25** (Crítico)<br>— |
| **4 — Alta** | 🟢 **4** (Bajo)<br>— | 🟡 **8** (Moderado)<br>— | 🟠 **12** (Alto)<br>R-10, R-11, R-18 | 🔴 **16** (Crítico)<br>R-03, R-05, R-07 | 🔴 **20** (Crítico)<br>R-01, R-02 |
| **3 — Media** | 🟢 **3** (Bajo)<br>— | 🟡 **6** (Moderado)<br>R-25, R-26 | 🟡 **9** (Moderado)<br>R-21, R-22, R-23, R-24 | 🟠 **12** (Alto)<br>R-12, R-13, R-14, R-15, R-16, R-20 | 🟠 **15** (Alto)<br>R-06, R-08, R-09, R-19 |
| **2 — Baja** | 🟢 **2** (Bajo)<br>— | 🟢 **4** (Bajo)<br>R-28 | 🟡 **6** (Moderado)<br>R-27 | 🟡 **8** (Moderado)<br>R-30 | 🟠 **10** (Alto)<br>R-17 |
| **1 — Muy baja** | 🟢 **1** (Bajo)<br>— | 🟢 **2** (Bajo)<br>— | 🟢 **3** (Bajo)<br>— | 🟢 **4** (Bajo)<br>R-29 | 🟡 **5** (Moderado)<br>— |

---

###### Ordenamiento por Prioridad y Riesgo Prioritario para el Video

###### Ordenamiento por prioridad (mayor a menor nivel de riesgo) ⚪

| Orden | Riesgo | Activo (CID) | P × I = NR | Clasificación | Tratamiento | Plazo | Costo est. (USD)* | Esfuerzo |
| :-: | :-: | --- | :-: | :---: | :---: | :---: | :-: | :---: |
| 1 | `R-01` ★ | `ACT-06` (Crítico 9) | 4 × 5 = **20** | **Crítico** | Mitigar | 0 a 30 días | $300 | Medio |
| 2 | `R-02` | `ACT-12` (Crítico 9) | 4 × 5 = **20** | **Crítico** | Mitigar | 0 a 30 días | $180 | Medio |
| 3 | `R-04` | `ACT-24` (Alto 7) | 5 × 4 = **20** | **Crítico** | Mitigar | 0 a 30 días | $220 | Medio |
| 4 | `R-05` | `ACT-05` (Crítico 9) | 4 × 4 = **16** | **Crítico** | Mitigar | 1 a 3 meses | $650 | Medio–Alto |
| 5 | `R-03` | `ACT-09` (Crítico 8) | 4 × 4 = **16** | **Crítico** | Mitigar | 0 a 30 días | $120 | Bajo |
| 6 | `R-07` | `ACT-08` (Alto 7) | 4 × 4 = **16** | **Crítico** | Mitigar | 1 a 3 meses | $400 | Medio–Alto |
| 7 | `R-06` | `ACT-25` (Crítico 9) | 3 × 5 = **15** | **Alto** | Mitigar | 0 a 30 días | $150 | Bajo |
| 8 | `R-19` | `ACT-06` (Crítico 9) | 3 × 5 = **15** | **Alto** | Mitigar | 1 a 3 meses | $200 | Medio |
| 9 | `R-08` | `ACT-04` (Crítico 8) | 3 × 5 = **15** | **Alto** | Mitigar | 1 a 3 meses | $450 | Medio–Alto |
| 10 | `R-09` | `ACT-14` (Crítico 8) | 3 × 5 = **15** | **Alto** | Mitigar | 1 a 3 meses | $200 | Medio |
| 11 | `R-12` | `ACT-18` (Crítico 8) | 3 × 4 = **12** | **Alto** | Mitigar | 0 a 30 días | $80 | Bajo |
| 12 | `R-13` | `ACT-16` (Crítico 8) | 3 × 4 = **12** | **Alto** | Mitigar | 0 a 30 días | $80 | Bajo |
| 13 | `R-20` | `ACT-04` (Crítico 8) | 3 × 4 = **12** | **Alto** | Mitigar | 1 a 3 meses | $500 | Medio–Alto |
| 14 | `R-14` | `ACT-02` (Alto 7) | 3 × 4 = **12** | **Alto** | Mitigar | 0 a 30 días | $120 | Bajo |
| 15 | `R-15` | `ACT-19` (Alto 6) | 3 × 4 = **12** | **Alto** | Mitigar | 1 a 3 meses | $350 | Medio |
| 16 | `R-16` | `ACT-20` (Alto 6) | 3 × 4 = **12** | **Alto** | Mitigar | 1 a 3 meses | $250 | Medio |
| 17 | `R-10` | `ACT-10` (Crítico 8) | 4 × 3 = **12** | **Alto** | Mitigar | 1 a 3 meses | $150 | Bajo |
| 18 | `R-11` | `ACT-13` (Crítico 8) | 4 × 3 = **12** | **Alto** | Mitigar | 0 a 30 días | $100 | Bajo |
| 19 | `R-18` | `ACT-01` (Alto 6) | 4 × 3 = **12** | **Alto** | Mitigar | 0 a 30 días | $350 | Medio |
| 20 | `R-17` | `ACT-15` (Alto 7) | 2 × 5 = **10** | **Alto** | Mitigar | 1 a 3 meses | $100 | Bajo |
| 21 | `R-21` | `ACT-18` (Crítico 8) | 3 × 3 = **9** | **Moderado** | Transferir | 3 a 6 meses | $240 | Medio |
| 22 | `R-23` | `ACT-07` (Alto 6) | 3 × 3 = **9** | **Moderado** | Mitigar | 1 a 3 meses | $100 | Bajo |
| 23 | `R-24` | `ACT-11` (Alto 6) | 3 × 3 = **9** | **Moderado** | Mitigar | 1 a 3 meses | $100 | Bajo |
| 24 | `R-22` | `ACT-03` (Medio 5) | 3 × 3 = **9** | **Moderado** | Evitar | 0 a 30 días | $50 | Bajo |
| 25 | `R-30` | `ACT-05` (Crítico 9) | 2 × 4 = **8** | **Moderado** | Mitigar | 1 a 3 meses | $250 | Medio |
| 26 | `R-27` | `ACT-17` (Medio 5) | 2 × 3 = **6** | **Moderado** | Mitigar | 3 a 6 meses | $100 | Bajo |
| 27 | `R-25` | `ACT-22` (Medio 5) | 3 × 2 = **6** | **Moderado** | Mitigar | 3 a 6 meses | $180 | Medio |
| 28 | `R-26` | `ACT-23` (Medio 5) | 3 × 2 = **6** | **Moderado** | Mitigar | 3 a 6 meses | $150 | Bajo |
| 29 | `R-29` | `ACT-25` (Crítico 9) | 1 × 4 = **4** | **Bajo** | Transferir | 3 a 6 meses | $120 | Bajo |
| 30 | `R-28` | `ACT-21` (Bajo 3) | 2 × 2 = **4** | **Bajo** | Aceptar | 3 a 6 meses | $0 | Bajo |

*\*Todos los costos son **estimaciones académicas referenciales en USD**, no gastos reales ni cotizaciones comerciales.*

###### Riesgo Prioritario Seleccionado para el Video Explicativo (R-01)

- **Riesgo seleccionado:** **`R-01` — Ransomware sobre la base de datos principal `DB_AMAZONTECH` (`ACT-06`)**
- **Valoración inicial:** **Probabilidad = 4 (Alta) × Impacto = 5 (Muy grave) = `NR 20` (Crítico)**
- **Justificación de selección:**
  1. Alcanza el **nivel máximo observado (`20/25`)** junto con `R-02` y `R-04`, pero impacta directamente el activo **más crítico (`ACT-06`, CID 9/9)** y tiene impacto **5 (Muy grave)**.
  2. Permite ilustrar en el video cómo se conectan la **Sección 1** (activo crítico `DB_AMAZONTECH` y falta de DMZ/segmentación), la **Sección 2** (controles ISO 27002 `8.13`, CIS IG1 `11.1–11.4` y NIST `PR.DS-11`) y la **Sección 3** (riesgo inicial `20 Crítico` → riesgo residual `8 Moderado` mediante respaldos 3-2-1 inmutables, EDR y segmentación).
  3. Tiene alto valor pedagógico para una PYME con 3 perfiles de TI porque demuestra que la prevención y la recuperación verificable superan cualquier improvisación ante incidentes.

<!-- LANDSCAPE_START -->
#### 3.4. Plan de Tratamiento y Riesgo Residual Estimado (3 Horizontes)
###### 1. Resumen Presupuestario Académico y Reducción de Riesgo

| Horizonte temporal | Enfoque principal | Costo estimado (USD)* | % del total |
| --- | --- | :-: | :-: |
| **Corto plazo (0 a 30 días)** | Contención inmediata (*quick wins*): MFA, respaldos inmutables, contraseñas únicas, TLS/cifrado portátiles, política taller y antimalware básico. | **$1,750** | 25.7 % |
| **Mediano plazo (1 a 3 meses)** | Controles estructurales: VLANs/ACLs/DMZ lógica, *hardening*, UPS, revisión OWASP/BD, roles RBAC y protección física. | **$3,700** | 54.4 % |
| **Largo plazo (3 a 6 meses)** | Madurez y sostenibilidad: SIEM/logs ligero (Wazuh), SLA ISP/nube, gestión básica de móviles, documentación y simulacro anual. | **$1,350** | 19.9 % |
| **Total estimado (6 meses)** | **Programa integral PYME (priorizando herramientas nativas y software libre)** | **$6,800** | **100 %** |

###### Evolución del perfil de riesgo (Inicial vs. Residual estimado) ⚪
| Nivel de riesgo | Inicial (sin plan) | Residual estimado (tras 6 meses) | Variación |
| :---: | :-: | :-: | :-: |
| 🔴 **Crítico (16–25)** | **6** | **0** | −6 (100 % mitigados fuera de nivel crítico) |
| 🟠 **Alto (10–15)** | **14** | **0** | −14 (100 % reducidos a Moderado o Bajo) |
| 🟡 **Moderado (5–9)** | **8** | **9** | Monitoreo continuo y control formal |
| 🟢 **Bajo (1–4)** | **2** | **21** | Riesgos residuales asumibles / gestionados |

---

###### 2. Horizonte 1 — Corto Plazo (0 a 30 días) · *$1,750 USD est.*

| Riesgo | Activo | Tratamiento | Medida propuesta | Riesgo inicial (`P×I=NR`) | Riesgo residual est. (`P×I=NR`) | Costo est. (USD)* | Responsable | Indicador de cumplimiento (KPI) | Beneficio esperado |
| :-: | :-: | :-: | --- | :-: | :-: | :-: | --- | --- | --- |
| `R-01` | `ACT-06` | Mitigar | Respaldos 3-2-1 automatizados con copia inmutable en nube (M-03), EDR básico (M-11) y segmentación LAN/BD (M-06) | 4×5=**20** (Crítico) | 2×4=**8** (Moderado) | $300 | Coordinador de TI y Admin. de Sistemas | 100 % de respaldos diarios exitosos y 1 prueba de restauración validada | Recuperación garantizada sin pago de rescate y continuidad del negocio |
| `R-02` | `ACT-12` | Mitigar | Implementar MFA en cuentas privilegiadas, gestor de contraseñas únicas y cuentas admin dedicadas (M-04, M-05) | 4×5=**20** (Crítico) | 2×4=**8** (Moderado) | $180 | Coordinador de TI y Seguridad | 100 % de cuentas privilegiadas con MFA y cuentas separadas | Reducción drástica de toma de cuentas y acceso transversal |
| `R-04` | `ACT-24` | Mitigar | MFA obligatorio en 28 cuentas de correo/nube, filtrado básico y taller anti-phishing inicial (M-04, M-09, M-12) | 5×4=**20** (Crítico) | 2×3=**6** (Moderado) | $220 | Coordinador de TI / Talento Humano | 100 % de cuentas nube con MFA y ≥90 % del personal capacitado | Menor tasa de clics engañosos y bloqueo de accesos con clave robada |
| `R-03` | `ACT-09` | Mitigar | MFA administrativo obligatorio, restricción de acceso, cuentas nominales y revisión de logs de acceso (M-04, M-05, M-10) | 4×4=**16** (Crítico) | 2×3=**6** (Moderado) | $120 | Admin. de Sistemas y Redes / Ventas | 100 % de accesos admin con MFA y registros activos | Prevención de fraude en catálogo y trazabilidad nominal de cambios |
| `R-06` | `ACT-25` | Mitigar | Habilitar MFA y versionado inmutable en consola nube + calendario trimestral de pruebas de restauración (M-03, M-04) | 3×5=**15** (Alto) | 1×4=**4** (Bajo) | $150 | Coordinador de TI y Seguridad | MFA activo y ≥1 prueba de restauración trimestral documentada | Fiabilidad comprobada de la última línea de recuperación |
| `R-12` | `ACT-18` | Mitigar | Hardening perimetral, cambio de credenciales por defecto, reglas de mínimo privilegio, DNS seguro y firmware al día (M-06, M-07, M-11) | 3×4=**12** (Alto) | 2×3=**6** (Moderado) | $80 | Admin. de Sistemas y Redes | 0 cuentas por defecto y revisión mensual de reglas documentada | Perímetro endurecido y menor exposición externa |
| `R-13` | `ACT-16` | Mitigar | Procedimiento de doble confirmación fuera de banda y capacitación en ingeniería social (M-09, M-05) | 3×4=**12** (Alto) | 2×3=**6** (Moderado) | $80 | Administración y Finanzas / Gerencia | 100 % de pagos relevantes con doble verificación y personal formado | Prevención de fraude económico por manipulación humana |
| `R-14` | `ACT-02` | Mitigar | Activar cifrado nativo de disco completo, bloqueo automático y resguardo físico/candados (M-02, M-08) | 3×4=**12** (Alto) | 2×2=**4** (Bajo) | $120 | Técnico de Soporte / Coordinador de TI | 8/8 portátiles con cifrado de disco verificado | Ilegibilidad de datos ante robo o pérdida física |
| `R-11` | `ACT-13` | Mitigar | Límite de intentos, hashing robusto, protección de cookies, TLS y opción MFA para cuentas críticas (M-04, M-08) | 4×3=**12** (Alto) | 2×2=**4** (Bajo) | $100 | Admin. de Sistemas y Redes | Política de bloqueo temporal y cabeceras de sesión seguras activas | Protección de los 180 clientes frente a suplantación |
| `R-18` | `ACT-01` | Mitigar | Estandarizar antimalware/EDR gestionado, firewall de host, parches mensuales y bloqueo automático (M-07, M-11) | 4×3=**12** (Alto) | 2×2=**4** (Bajo) | $350 | Técnico de Soporte y Mesa de Ayuda | 14/14 estaciones con antimalware actualizado y parches al día | Menor incidencia de malware y operación estable |
| `R-22` | `ACT-03` | Evitar | Prohibir la conexión de equipos en diagnóstico a la LAN corporativa; usar banco de pruebas aislado/sin acceso interno | 3×3=**9** (Moderado) | 1×2=**2** (Bajo) | $50 | Supervisor de Soporte Técnico / TI | Política firmada por Soporte y 0 conexiones de clientes en LAN | Eliminación del vector de contagio directo desde taller |

---

###### 3. Horizonte 2 — Mediano Plazo (1 a 3 meses) · *$3,700 USD est.*

| Riesgo | Activo | Tratamiento | Medida propuesta | Riesgo inicial (`P×I=NR`) | Riesgo residual est. (`P×I=NR`) | Costo est. (USD)* | Responsable | Indicador de cumplimiento (KPI) | Beneficio esperado |
| :-: | :-: | :-: | --- | :-: | :-: | :-: | --- | --- | --- |
| `R-05` | `ACT-05` | Mitigar | Segmentación VLAN para zona de servidores, ACLs de filtrado, firewall de host y bitácora física (M-01, M-06, M-11) | 4×4=**16** (Crítico) | 2×3=**6** (Moderado) | $650 | Admin. de Sistemas y Redes | VLAN de servidores operativa con ACLs verificadas y registro físico | Contención de movimiento lateral y acceso exclusivo de TI |
| `R-07` | `ACT-08` | Mitigar | Validación de entradas, consultas parametrizadas, TLS vigente y lista de verificación OWASP en entorno controlado (M-08, M-07) | 4×4=**16** (Crítico) | 2×3=**6** (Moderado) | $400 | Admin. de Sistemas y Redes / TI | Checklist OWASP aplicado y HTTPS/TLS activo en 100 % de rutas | Reducción de vulnerabilidades web explotables y protección de sesiones |
| `R-19` | `ACT-06` | Mitigar | Mínimo privilegio en SGBD, cuentas por rol, consultas preparadas y habilitación de auditoría básica (M-05, M-10) | 3×5=**15** (Alto) | 1×4=**4** (Bajo) | $200 | Admin. de Sistemas y Redes | 0 cuentas de app con rol superusuario y auditoría habilitada | Limitación efectiva del daño ante fallos o ataques a BD |
| `R-08` | `ACT-04` | Mitigar | Aplicar línea base de hardening, firewall local, deshabilitar servicios innecesarios y DMZ lógica (M-06, M-07, M-11) | 3×5=**15** (Alto) | 2×3=**6** (Moderado) | $450 | Admin. de Sistemas y Redes | 100 % de servicios no usados deshabilitados y parches al día | Menor superficie de ataque y mayor estabilidad del servidor |
| `R-09` | `ACT-14` | Mitigar | Clasificación de datos, permisos mínimos, cifrado en tránsito/reposo y capacitación de manejo seguro (M-05, M-08, M-09) | 3×5=**15** (Alto) | 1×4=**4** (Bajo) | $200 | Ventas / Coordinador de TI | 100 % de accesos revisados y personal capacitado en protección de datos | Cumplimiento preventivo y resguardo de privacidad de clientes |
| `R-20` | `ACT-04` | Mitigar | Instalar unidad UPS adecuada para rack/servidores/router/switch y revisión eléctrica básica (M-02) | 3×4=**12** (Alto) | 2×2=**4** (Bajo) | $500 | Admin. de Sistemas y Redes | UPS instalado con prueba de autonomía semestral | Apagado ordenado y continuidad ante microcortes |
| `R-15` | `ACT-19` | Mitigar | Configurar VLANs por función, desactivar puertos no usados, Port-Security y gestión cifrada (M-06) | 3×4=**12** (Alto) | 1×3=**3** (Bajo) | $350 | Admin. de Sistemas y Redes | 100 % de puertos inactivos deshabilitados y VLANs operativas | Control físico-lógico de conexiones internas |
| `R-16` | `ACT-20` | Mitigar | Migrar a WPA2/WPA3 robusto, rotar claves ante bajas, actualizar firmware y aislar invitados (M-06, M-07) | 3×4=**12** (Alto) | 1×3=**3** (Bajo) | $250 | Admin. de Sistemas y Redes | Cifrado WPA2/WPA3 activo y firmware actualizado en APs | Acceso inalámbrico confiable y menor riesgo de intrusión |
| `R-10` | `ACT-10` | Mitigar | Perfiles RBAC por departamento, cuentas nominales, validaciones de formulario y logs de cambios (M-05, M-10) | 4×3=**12** (Alto) | 2×2=**4** (Bajo) | $150 | Administración y Finanzas / Logística | 100 % de usuarios con rol mínimo y registros de cambio activos | Exactitud contable/inventario y reducción de reprocesos |
| `R-17` | `ACT-15` | Mitigar | Restringir acceso exclusivamente a TH y Gerencia, cifrar archivos sensibles y auditar lecturas (M-05, M-08) | 2×5=**10** (Alto) | 1×4=**4** (Bajo) | $100 | Talento Humano / Coordinador de TI | 100 % de permisos de carpeta TH limitados a personal autorizado | Resguardo confidencial de nómina y expedientes |
| `R-23` | `ACT-07` | Mitigar | Separar roles de lectura/edición/eliminación, incluir BD en respaldo automático y habilitar logs (M-03, M-05, M-10) | 3×3=**9** (Moderado) | 2×2=**4** (Bajo) | $100 | Soporte Técnico / Admin. de Sistemas | Roles separados y respaldo diario verificado de BD tickets | Integridad del historial técnico y menor disputa con clientes |
| `R-24` | `ACT-11` | Mitigar | Calendario mensual de parches, revisión semestral de cuentas y recolección básica de logs (M-05, M-07, M-10) | 3×3=**9** (Moderado) | 1×2=**2** (Bajo) | $100 | Técnico de Soporte y Mesa de Ayuda | Ciclo de parcheo mensual cumplido y cuentas revisadas | Operación confiable del sistema de atención |
| `R-30` | `ACT-05` | Mitigar | Conectar servidor BD al UPS administrable, mejorar ventilación y revisar salud de discos mensualmente (M-02) | 2×4=**8** (Moderado) | 1×3=**3** (Bajo) | $250 | Admin. de Sistemas y Redes | Revisión mensual de UPS, temperatura y estado SMART de discos | Mayor vida útil del hardware y menor riesgo de parada abrupta |

---

###### 4. Horizonte 3 — Largo Plazo (3 a 6 meses) · *$1,350 USD est.*

| Riesgo | Activo | Tratamiento | Medida propuesta | Riesgo inicial (`P×I=NR`) | Riesgo residual est. (`P×I=NR`) | Costo est. (USD)* | Responsable | Indicador de cumplimiento (KPI) | Beneficio esperado |
| :-: | :-: | :-: | --- | :-: | :-: | :-: | --- | --- | --- |
| `R-21` | `ACT-18` | Transferir | Contratar plan empresarial con SLA de disponibilidad y soporte prioritario (opción contingencia móvil 4G/5G de respaldo) | 3×3=**9** (Moderado) | 2×2=**4** (Bajo) | $240 | Coordinador de TI / Gerencia General | Contrato SLA firmado y revisión anual de tiempo de caída | Transferencia parcial del riesgo de corte prolongado del proveedor |
| `R-27` | `ACT-17` | Mitigar | Repositorio controlado solo para TI, sin credenciales en texto plano y revisión semestral (M-05, M-10) | 2×3=**6** (Moderado) | 1×2=**2** (Bajo) | $100 | Coordinador de TI y Seguridad | 100 % de docs técnicos clasificados y sin claves en claro | Protección de información arquitectónica interna |
| `R-25` | `ACT-22` | Mitigar | PIN/biometría obligatorios, cifrado nativo, MDM básico y procedimiento de reporte de pérdida (M-12) | 3×2=**6** (Moderado) | 1×2=**2** (Bajo) | $180 | Logística / Técnico de Soporte | 3/3 tablets enroladas con bloqueo y cifrado activo | Control básico ante extravío sin sobrecargar a TI |
| `R-26` | `ACT-23` | Mitigar | Bloqueo automático, MFA en apps corporativas, MDM básico y guía breve anti-smishing (M-09, M-12) | 3×2=**6** (Moderado) | 1×2=**2** (Bajo) | $150 | Coordinador de TI / Gerencia | 5/5 teléfonos con bloqueo y MFA en cuentas corporativas | Menor exposición a fraudes móviles y pérdida de datos |
| `R-29` | `ACT-25` | Transferir | Establecer acuerdos SLA/contractuales con el proveedor nube y conservar copia local aislada complementaria | 1×4=**4** (Bajo) | 1×3=**3** (Bajo) | $120 | Coordinador de TI / Gerencia General | SLA del proveedor documentado y revisado anualmente | Respaldo contractual y delimitación clara de responsabilidades |
| `R-28` | `ACT-21` | Aceptar | Aceptar el riesgo residual menor verificando semestralmente el aislamiento lógico respecto a la LAN corporativa | 2×2=**4** (Bajo) | 2×2=**4** (Bajo) | $0 | Admin. de Sistemas y Redes | Verificación semestral de aislamiento VLAN invitados | Ahorro de recursos priorizando activos de mayor criticidad |
| `R-01, R-02, R-03, R-05, R-08, R-12, R-19` | Transversal | Mitigar | Implementación de colector de logs / SIEM ligero de código abierto (p. ej., Wazuh en entorno controlado) — M-10 | Crítico/Alto | Reducción transversal | $450 | Admin. de Sistemas y Redes | ≥80 % de servidores y equipos de red enviando logs | Detección temprana y trazabilidad transversal |
| `R-01, R-06, R-21` | Transversal | Mitigar | Simulacro anual de incidente/recuperación y documentación del plan básico de respuesta | Crítico/Alto | Reducción transversal | $110 | Coordinador de TI y Gerencia | 1 simulacro documentado y lecciones aprendidas | Capacidad real de reacción y continuidad |

---
<!-- LANDSCAPE_END -->

<!-- PAGE_BREAK -->

## 5. Resultados Obtenidos

> **Aclaración metodológica:** Todos los datos de **AMAZONTECH**, sus activos, las puntuaciones CID, las valoraciones de riesgo `P × I` y los costos en dólares corresponden a una **simulación académica ficticia** (`🟣`/`⚪`). **No representan incidentes reales, mediciones en producción ni controles efectivamente implementados.**

### 5.1. Resumen Cuantitativo Consolidado

| Dimensión analizada | Resultado obtenido | Desglose exacto |
| --- | --- | --- |
| **Perfil organizacional (🟣)** | Sede única ficticia (Puyo, Pastaza) | **28** empleados · **7** áreas · **3** perfiles TI · **180** clientes digitales activos · **28** puestos (`14 + 8 + 6`) + **8** móviles (`3 + 5`) |
| **Activos por criticidad CID (⚪)** | **25 activos** (`ACT-01` a `ACT-25`) en **9** categorías | **Crítico (8–9):** 11 (44 %) · **Alto (6–7):** 9 (36 %) · **Medio (4–5):** 4 (16 %) · **Bajo (3):** 1 (4 %) |
| **Riesgos iniciales 5 × 5 (⚪)** | **30 riesgos** (`R-01` a `R-30`) | **Crítico (16–25):** 6 (20,0 %) · **Alto (10–15):** 14 (46,7 %) · **Moderado (5–9):** 8 (26,7 %) · **Bajo (1–4):** 2 (6,7 %) |
| **Riesgos residuales estimados (⚪)** | Proyección tras 6 meses de plan | **Crítico:** 0 (0 %) · **Alto:** 0 (0 %) · **Moderado:** 9 (30,0 %) · **Bajo:** 21 (70,0 %) |
| **Estrategias de tratamiento (⚪)** | 4 estrategias aplicadas | **Mitigar:** 26 · **Transferir:** 2 (`R-21`, `R-29`) · **Evitar:** 1 (`R-22`) · **Aceptar:** 1 (`R-28`) |
| **Riesgo prioritario (video) (⚪)** | **R-01*** — Ransomware en `DB_AMAZONTECH` (`ACT-06`) | Inicial: `P=4 × I=5 =` **NR 20 (Crítico)** → Residual est.: `P=2 × I=4 =` **NR 8 (Moderado)** |
| **Controles recomendados (🟢🟣)** | **12 medidas** (`M-01` a `M-12`) | Alineadas con **ISO/IEC 27002:2022**, **CIS Controls v8** (`IG1` base + hitos `IG2`) y **NIST CSF 2.0**; se diferencian medidas básicas existentes (`M-01`, `M-03`, `M-04`, `M-06` parciales) de las propuestas no implementadas |
| **Plan de tratamiento (⚪)** | **3 horizontes (6 meses)** | Corto (0–30 días): **$1.750 USD** · Mediano (1–3 meses): **$3.700 USD** · Largo (3–6 meses): **$1.350 USD** · **Total est.: $6.800 USD** *(estimación académica)* |

## 6. Conclusiones Parciales

1. La caracterización documental de **AMAZONTECH** demostró que el **80 % de los activos inventariados (20 de 25)** se concentra en niveles **Crítico (11)** y **Alto (9)**, sobresaliendo cuatro pilares con puntaje máximo **9/9**: servidor de base de datos y archivos (`ACT-05`), base de datos principal `DB_AMAZONTECH` (`ACT-06`), autenticación centralizada interna (`ACT-12`) y respaldo externo en la nube (`ACT-25`). Esto evidencia que la continuidad comercial depende de un núcleo reducido de componentes altamente interconectados.
2. El análisis frente a **ISO/IEC 27001:2022**, **ISO/IEC 27002:2022**, **NIST CSF 2.0** y **CIS Controls v8 (IG1)** permitió definir **12 medidas físicas y lógicas** proporcionales a una pequeña empresa de 28 empleados y solo 3 perfiles de TI, diferenciando con claridad los controles básicos ya supuestos en el diseño inicial de aquellos todavía no implementados.
3. La evaluación mediante matriz **5 × 5** identificó **30 escenarios hipotéticos de riesgo**, de los cuales **20 (66,7 %)** se ubican inicialmente en rangos **Crítico (6)** y **Alto (14)** debido principalmente a la ausencia de autenticación multifactor, segmentación de red/DMZ, *hardening*, monitoreo de eventos y pruebas formales de restauración. El riesgo **`R-01` (ransomware sobre `DB_AMAZONTECH`, NR 20)** sintetiza la mayor amenaza operativa para el negocio simulado.
4. La hoja de ruta en tres horizontes (0–30 días, 1–3 meses y 3–6 meses) ofrece una estrategia escalonada y financieramente plausible (**`$6.800 USD` como estimación académica referencial**) que proyecta reducir la totalidad de riesgos críticos y altos a niveles **Moderado (9)** y **Bajo (21)**. Ningún control planificado se considera ejecutado ni se han efectuado pruebas técnicas reales en esta primera entrega.

## 7. Recomendaciones

1. **Priorizar los controles rápidos de la Oleada 1 (0–30 días)** antes de emprender rediseños complejos, habilitando MFA y contraseñas únicas (`M-04`, `M-05`), fortaleciendo copias inmutables con pruebas de restauración (`M-03`), aplicando la prohibición de conectar equipos de taller a la LAN corporativa (`R-22`) y asegurando el cifrado de los ocho portátiles (`ACT-02`).
2. **Mitigar la concentración de funciones en el equipo reducido de TI (3 perfiles)** mediante cuentas administrativas dedicadas e individuales, bitácoras formales de cambios, doble confirmación financiera en pagos y revisión periódica de permisos por parte de la Coordinación de TI y la Gerencia General.
3. **Articular la Entrega 01 con las actividades técnicas controladas de las siguientes entregas:** usar el escenario del **Portal Web AMAZONTECH (`ACT-08`, `ACT-09`)** para el análisis de seguridad web (Entrega 02 — Sección 4), **`DB_AMAZONTECH` (`ACT-06`)** para los controles en SGBD (Entrega 03 — Sección 5) y la topología lógica de red (**`ACT-18` a `ACT-21`**) para la simulación LAN/Wi-Fi y análisis de tráfico (Entrega 04 — Secciones 6 y 7).
4. **Completar los documentos institucionales pendientes** antes del cierre final de la asignatura en semana 16: incorporar el **Anexo 2** (en caso de haber sido provisto por la cátedra) y volcar el contenido definitivo a la **plantilla oficial del Formato UEA**, manteniendo la verificación de citas recientes (≤ 5 años) y normas APA 7.ª edición.

## 8. Referencias Bibliográficas

- Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales*. Quinto Suplemento del Registro Oficial N.° 459, 26 de mayo de 2021. https://www.spdp.gob.ec/ *(Excepción normativa legal vigente)*
- Center for Internet Security (CIS). (2021). *CIS Critical Security Controls Version 8*. https://www.cisecurity.org/controls/v8
- International Organization for Standardization & International Electrotechnical Commission. (2022a). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC 27002:2022). https://www.iso.org/standard/75652.html
- International Organization for Standardization & International Electrotechnical Commission. (2022b). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC 27001:2022). https://www.iso.org/standard/27001
- National Institute of Standards and Technology (NIST). (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST Cybersecurity White Paper CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29
- Universidad Estatal Amazónica (UEA). (s. f.). *Guía de Prácticas del Componente Práctico-Experimental — Práctica #01: Seguridad Informática (UEA-L-UFPTI-015)* [Documento interno del curso]. Repositorio `2627-SI-Rodriguez-Lucia` (`guia/Guia_Practicas_01_Seguridad_Informatica.pdf`).

## 9. Anexos

### Anexo A. Índice de Evidencias Digitales y Archivos Editables de la Entrega 01

| Código | Archivo en el repositorio | Descripción |
| :-: | --- | --- |
| `EV-01` | `evidencias/01_contexto_organizacional.md` | Contexto organizacional completo de AMAZONTECH (Secciones 1.1 y 1.2). |
| `EV-02` | `evidencias/02_inventario_y_clasificacion_activos_cid.md` | Inventario de 25 activos (`ACT-01` a `ACT-25`) y clasificación CID (Secciones 1.3 y 1.4). |
| `EV-03` | `evidencias/03_diagrama_general_entorno_inicial.md` | Diagrama en Mermaid, mapeo de activos y explicación técnica (Sección 1.5). |
| `EV-04` | `evidencias/diagrama_infraestructura_amazontech.drawio` | Archivo editable de la **Figura 1** en formato Draw.io (`XML` validado). |
| `EV-05` | `evidencias/diagrama_infraestructura_amazontech.png` | Imagen PNG de alta resolución de la **Figura 1** (`3720 × 2420` px). |
| `EV-06` | `documento/SECCION_02_FUNDAMENTOS_SEGURIDAD.md` | Fundamentos, estándares, 12 medidas físicas/lógicas y justificación (Sección 2). |
| `EV-07` | `evidencias/04_tablas_controles_y_matriz_riesgos.md` | Tabla relacional de 25 activos (2.4) y matriz de 30 riesgos de 16 columnas (3.3). |
| `EV-08` | `documento/SECCION_03_GESTION_DE_RIESGOS.md` | Amenazas, perfiles de atacantes, metodología 5×5 y priorización (Sección 3). |
| `EV-09` | `evidencias/06_mapa_calor_riesgos.png` | Imagen PNG de alta resolución de la **Figura 2** (mapa de calor 5 × 5). |
| `EV-10` | `evidencias/07_plan_tratamiento_riesgos.md` | Plan de tratamiento en 3 horizontes, KPIs, costos estimados y riesgo residual. |
| `EV-11` | `evidencias/matriz_riesgos_amazontech.xlsx` | Libro Excel editable (3 hojas: `Matriz_Riesgos`, `Mapa_Calor_5x5`, `Resumen`) con fórmulas dinámicas. |
| `EV-12` | `evidencias/05_registro_procedencia_datos.md` | Registro de procedencia de datos, plausibilidad y fuentes públicas verificadas. |

### Anexo B. Anexo 2 de la Cátedra

*Pendiente de incorporación.* No se encuentra disponible en el repositorio; no se ha inventado su contenido.

### Anexo C. Plantilla Oficial del Formato UEA

*Pendiente de incorporación.* Este informe utiliza de forma provisional formato académico estándar (papel A4, Times New Roman 12 pt, márgenes de 2,54 cm, interlineado 1,5 y texto justificado) a la espera de la plantilla institucional oficial.
