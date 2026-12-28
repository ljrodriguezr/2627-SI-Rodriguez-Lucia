# Inventario de Activos y Clasificación CID — AMAZONTECH (Sección 1.3 y 1.4)

- **Proyecto:** Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`) 🟢
- **Organización analizada:** **AMAZONTECH S.A.S.** (**AMAZONTECH**), completamente ficticia 🟣
- **Alcance:** Numerales **1.3** (identificación de activos) y **1.4** (clasificación según criterios de Confidencialidad, Integridad y Disponibilidad) de la guía oficial. 🟢
- **Total de activos inventariados:** **25 activos** (`ACT-01` a `ACT-25`), distribuidos en las **9 categorías obligatorias** de la guía. 🟢🟣
- **Restricción de seguridad:** No contiene contraseñas, tokens, datos personales, direcciones IP reales ni información reservada. 🟢

## Convención de Etiquetas

- 🟢 **Público verificado:** estructura de categorías y criterios CID definidos en la Guía de Prácticas #01.
- 🟣 **Dato ficticio generado:** existencia, cantidad, nombre funcional, alcance y propietario de cada activo interno de AMAZONTECH.
- ⚪ **Juicio del analista:** **todas** las valoraciones de Confidencialidad (C), Integridad (I), Disponibilidad (D), el cálculo de criticidad y las justificaciones individuales.

---

## Metodología de Clasificación CID (1.4)

### Escala de Valoración por Dimensión 🟢⚪

| Valor | Nivel | Confidencialidad (C) | Integridad (I) | Disponibilidad (D) |
| :-: | --- | --- | --- | --- |
| **1** | **Bajo** | Información pública o de bajo impacto si se divulga. | Alteración menor o fácilmente reversible sin efecto operativo relevante. | Interrupción tolerable por un periodo prolongado sin detener el negocio. |
| **2** | **Medio** | Información interna cuya divulgación causa afectación operativa o reputacional moderada. | Alteración que genera reprocesos, inconsistencias temporales o pérdida parcial de confianza. | Interrupción que afecta parcialmente la productividad o el servicio al cliente. |
| **3** | **Alto** | Información sensible o crítica cuya exposición implica impacto grave legal, financiero o de seguridad. | Alteración o corrupción que compromete transacciones, registros oficiales o controles de seguridad. | Interrupción que paraliza procesos esenciales, ventas o la operación tecnológica. |

### Regla de Criticidad Total 🟢⚪

El puntaje total se calcula como la suma directa: **`Total = C + I + D`** (rango posible de **3 a 9**).

| Rango (`C + I + D`) | Nivel de Criticidad | Criterio de atención preliminar |
| :-: | :---: | --- |
| **8 a 9** | **Crítico** | Activos esenciales para la continuidad, seguridad de accesos o cumplimiento; requieren prioridad máxima de protección. |
| **6 a 7** | **Alto** | Activos relevantes para la operación diaria o que contienen información interna sensible; requieren controles robustos. |
| **4 a 5** | **Medio** | Activos de soporte operativo con exposición o impacto acotado; requieren controles estándar de higiene de seguridad. |
| **3** | **Bajo** | Activos aislados o de impacto mínimo sobre los procesos institucionales; requieren controles básicos de aislamiento. |

### Coherencia de Equipos con la Plantilla (28 Empleados) 🟣

| Tipo de equipo | Cantidad ficticia | Asignación por área |
| --- | :-: | --- |
| Estaciones de escritorio administrativas (`ACT-01`) | 14 | Administración y Finanzas (4), Talento Humano (2), Ventas (5), Logística (2), TI — Mesa de Ayuda (1) |
| Computadores portátiles corporativos (`ACT-02`) | 8 | Gerencia General (2), Ventas externo (1), Soporte Técnico supervisor/campo (3), TI — Coordinador y Admin (2) |
| Estaciones técnicas de taller y bodega (`ACT-03`) | 6 | Soporte Técnico — diagnóstico/taller (4), Logística — bodega/despachos (2) |
| **Total de puestos de trabajo** | **28** | Coincide exactamente con los **28 empleados** de las 7 áreas funcionales. |

---

## Tabla Maestra: Inventario de Activos y Clasificación CID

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

## Resumen Estadístico de la Clasificación CID

### Distribución por Nivel de Criticidad ⚪

| Nivel de Criticidad | Rango | Cantidad de activos | Porcentaje | Identificadores incluidos |
| :---: | :-: | :-: | :-: | --- |
| **Crítico** | 8 – 9 | **11** | 44 % | `ACT-04`, `ACT-05`, `ACT-06`, `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-16`, `ACT-18`, `ACT-25` |
| **Alto** | 6 – 7 | **9** | 36 % | `ACT-01`, `ACT-02`, `ACT-07`, `ACT-08`, `ACT-11`, `ACT-15`, `ACT-19`, `ACT-20`, `ACT-24` |
| **Medio** | 4 – 5 | **4** | 16 % | `ACT-03`, `ACT-17`, `ACT-22`, `ACT-23` |
| **Bajo** | 3 | **1** | 4 % | `ACT-21` |
| **Total** | **3 – 9** | **25** | **100 %** | `ACT-01` a `ACT-25` |

### Cobertura de las Nueve Categorías Obligatorias 🟢🟣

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

### Lectura Analítica Preliminar ⚪

- Los activos con puntaje máximo (**9/9**) se concentran en cuatro pilares estructurales: servidor de BD/archivos (`ACT-05`), base de datos principal (`ACT-06`), autenticación centralizada (`ACT-12`) y respaldo externo en la nube (`ACT-25`). Esto evidencia que la protección de identidades, datos maestros y copias de recuperación debe encabezar el diseño de controles en fases posteriores.
- Las aplicaciones web expuestas o administrativas (`ACT-08`, `ACT-09`, `ACT-10`) y el perímetro de red (`ACT-18`) representan los principales puntos de interfaz entre usuarios internos, los 180 clientes digitales y el núcleo de datos.
- La inclusión explícita de un activo **Bajo** (`ACT-21`, Wi-Fi de invitados aislada) presupone la existencia lógica de separación respecto de la red corporativa; si dicha segmentación fallara en un entorno real, su impacto indirecto sobre los demás activos aumentaría.
