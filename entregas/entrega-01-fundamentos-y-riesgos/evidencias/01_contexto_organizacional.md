# Contexto Organizacional de AMAZONTECH (Sección 1.1 y 1.2)

- **Proyecto:** Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`) 🟢
- **Institución:** Universidad Estatal Amazónica (UEA) 🟢
- **Entrega:** Entrega 01 — Fundamentos y Riesgos (alcance actual: Sección 1, numerales 1.1–1.4; el diagrama del numeral 1.5 y las Secciones 2 y 3 se desarrollarán posteriormente) 🟢
- **Organización analizada:** **AMAZONTECH S.A.S.** (nombre comercial: **AMAZONTECH**), empresa completamente ficticia 🟣
- **Naturaleza de la actividad:** Exclusivamente documental y académica en entorno controlado; no involucra sistemas reales, escaneos ni pruebas activas. 🟢
- **Documentos pendientes de incorporación:** Anexo 2 y plantilla oficial del Formato UEA para el Componente de Aplicación y Experimentación (no se inventa su contenido). 🟢

## Convención de Etiquetas de Trazabilidad

| Etiqueta | Significado | Aplicación en este documento |
| :---: | --- | --- |
| 🟢 | **Público verificado** | Datos extraídos de la guía oficial `Guia_Practicas_01_Seguridad_Informatica.pdf` o de fuentes normativas/técnicas públicas verificables. |
| 🟣 | **Dato ficticio generado** | Todos los datos internos de la organización ficticia AMAZONTECH (estructura, personal, clientes, sistemas, servicios, volúmenes y arquitectura lógica). |
| 🟢🟣 | **Dato mixto** | Combinación de conceptos, tecnologías o estándares reales con parámetros o escenarios ficticios adaptados a AMAZONTECH. |
| ⚪ | **Juicio del analista** | Interpretaciones, criterios de necesidad de protección, valoraciones técnicas y recomendaciones propias del análisis académico. |

---

## 1.1. Selección del Entorno Organizacional

Se selecciona a **AMAZONTECH S.A.S.** (**AMAZONTECH**) como entorno organizacional ficticio de estudio 🟣, correspondiente a la categoría de *pequeña empresa tecnológica* contemplada en el numeral 1.1 de la Guía de Prácticas #01 🟢. La empresa se concibe exclusivamente con fines académicos, sin relación con personas, marcas registradas, instalaciones ni redes reales 🟣.

No se incluyen contraseñas, tokens, datos personales, direcciones IP reales ni información confidencial o reservada 🟢.

---

## 1.2. Contexto General de AMAZONTECH

### 1.2.1. Descripción General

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

### 1.2.2. Actividad Económica

AMAZONTECH se dedica a dos líneas principales de negocio 🟣:

1. **Comercialización de tecnología:** venta al por menor y a pequeñas empresas locales de computadores, periféricos, componentes, accesorios de red y suministros informáticos, tanto en mostrador como mediante solicitudes en línea en su portal web. 🟣
2. **Servicios de soporte técnico y mantenimiento:** diagnóstico en taller, instalación de equipos, configuración básica de software y redes locales, y mantenimiento preventivo y correctivo para clientes particulares y corporativos locales. 🟣

### 1.2.3. Estructura Organizacional

La organización adopta una estructura jerárquica y funcional plana, acorde con una pequeña empresa de 28 empleados 🟣, encabezada por la Gerencia General y apoyada por seis áreas funcionales adicionales (siete áreas en total) 🟣:

```mermaid
flowchart TD
    GG["Gerencia General (2)"]
    AF["Administración y Finanzas (4)"]
    TH["Talento Humano (2)"]
    VC["Ventas y Atención al Cliente (6)"]
    ST["Soporte Técnico y Operaciones (7)"]
    LI["Logística e Inventario (4)"]
    TI["Tecnologías de la Información - TI (3)"]

    GG --> AF
    GG --> TH
    GG --> VC
    GG --> ST
    GG --> LI
    GG --> TI
```

**Composición de los tres perfiles del área de TI (3 empleados):** 🟣

1. **Coordinador de TI y Seguridad (1):** supervisión tecnológica, gestión de proveedores de servicios en la nube, definición de lineamientos internos de seguridad y aprobación de cambios mayores. 🟣
2. **Administrador de Sistemas y Redes (1):** administración del servidor de aplicaciones, servidor de base de datos, respaldos, router/firewall, switch LAN, puntos de acceso Wi-Fi y control de accesos. 🟣
3. **Técnico de Soporte y Mesa de Ayuda (1):** atención de incidentes internos de los 28 empleados, soporte de estaciones de trabajo, gestión operativa de tickets y mantenimiento preventivo del equipamiento interno. 🟣

> **Nota sobre segregación de funciones:** Dado el tamaño reducido del equipo de TI (3 perfiles) 🟣, existe concentración de responsabilidades administrativas y técnicas, lo cual constituye una condición organizacional relevante para la gestión posterior de riesgos y controles ⚪.

### 1.2.4. Usuarios Internos y Externos

| Tipo de usuario | Grupo / Perfil | Cantidad aproximada | Nivel de interacción tecnológica | Origen |
| --- | --- | :---: | --- | :---: |
| **Interno (no privilegiado)** | Gerencia, Administración y Finanzas, Talento Humano, Ventas, Soporte Técnico y Logística | 25 empleados | Uso diario de estaciones/portátiles, correo, ofimática, ERP ligero, mesa de ayuda y red corporativa (LAN o Wi-Fi). | 🟣 |
| **Interno (privilegiado)** | Área de Tecnologías de la Información (TI) | 3 empleados | Administración de infraestructura, servidores, base de datos, cuentas de usuario, respaldos y configuración de red. | 🟣 |
| **Total de usuarios internos** | **7 áreas funcionales** | **28 empleados** | Acceso autenticado según rol funcional. | 🟣 |
| **Externo (registrado)** | Clientes digitales activos del portal web | 180 clientes | Consulta de catálogo, registro y autenticación, realización de solicitudes/pedidos y seguimiento de garantías o tickets. | 🟣 |
| **Externo (no autenticado)** | Visitantes ocasionales del catálogo público | Variable (no cuantificado) | Navegación de solo lectura sobre productos y datos informativos públicos del portal web. | 🟣 |
| **Externo (comercial/terceros)** | Proveedores y entidades aliadas | Variable (ocasional) | Intercambio documental mediante correo corporativo; sin acceso directo a la red LAN ni a los sistemas internos. | 🟣 |

### 1.2.5. Departamentos y Funciones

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

### 1.2.6. Servicios Tecnológicos Utilizados

1. **Correo corporativo y ofimática colaborativa en la nube:** mensajería interna y externa, calendarios, documentos compartidos y hojas de cálculo administrativas. 🟢🟣
2. **Portal web comercial:** publicación de catálogo de productos, registro de clientes, recepción de pedidos en línea y panel administrativo interno. 🟢🟣
3. **Gestión interna de inventario y facturación:** operación del ERP ligero para el control de existencias, compras, ventas y facturación local. 🟢🟣
4. **Mesa de ayuda (gestión de tickets):** registro y seguimiento de solicitudes de soporte técnico de clientes externos e incidentes internos. 🟢🟣
5. **Almacenamiento y respaldo externo en la nube:** repositorio secundario destinado a copias de seguridad de la base de datos principal y documentación institucional crítica. 🟢🟣
6. **Almacenamiento compartido local:** carpetas internas en servidor local para intercambio controlado de documentación administrativa y operativa entre áreas. 🟣
7. **Conectividad local e inalámbrica:** red LAN cableada para puestos fijos y servidores, red Wi-Fi corporativa para equipos portátiles/móviles de trabajo y red Wi-Fi de invitados separada para clientes en tienda. 🟢🟣

### 1.2.7. Sistemas Informáticos Principales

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

### 1.2.8. Conectividad Interna y Externa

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

### 1.2.9. Necesidades de Seguridad Informática

A partir del perfil operativo de AMAZONTECH y en concordancia con los principios rectores de la Guía de Prácticas #01 🟢, se identifican las siguientes necesidades prioritarias de protección ⚪:

1. **Protección de la confidencialidad de datos personales y corporativos:** resguardar la información de los 180 clientes digitales activos, los expedientes laborales/nómina de los 28 empleados, los registros financieros y las configuraciones internas, atendiendo el deber general de protección de datos personales vigente en el país 🟢⚪.
2. **Preservación de la integridad de la información operativa y comercial:** evitar alteraciones no autorizadas o errores en precios, inventario, pedidos en línea, facturación, registros contables y bitácoras de soporte técnico ⚪.
3. **Continuidad y disponibilidad de servicios críticos:** garantizar que el portal web, el ERP ligero, la base de datos principal, el correo corporativo y la conectividad LAN/Wi-Fi se mantengan operativos durante la jornada comercial y en la atención digital ⚪.
4. **Control de acceso y trazabilidad con equipo de TI reducido:** establecer autenticación robusta, separación de roles (usuarios operativos frente a los 3 perfiles privilegiados de TI) y registros de actividad que permitan auditar cambios críticos y mitigar el riesgo derivado de la concentración de funciones ⚪.
5. **Respaldo y capacidad de recuperación ante fallos:** asegurar copias de seguridad periódicas en la nube, protección lógica del entorno frente a fallos de configuración o pérdidas accidentales y capacidad de restauración básica del servicio ⚪.
6. **Seguridad proporcional al tamaño PYME:** implementar medidas técnicas y organizativas sostenibles para una empresa de 28 empleados y 3 técnicos de TI, priorizando primero los activos más críticos ⚪.

---

## Nota de Alcance

Este documento completa exclusivamente los numerales **1.1 y 1.2** de la Guía de Prácticas #01. El inventario detallado y la clasificación CID (numerales **1.3 y 1.4**) se encuentran en [02_inventario_y_clasificacion_activos_cid.md](02_inventario_y_clasificacion_activos_cid.md), y la trazabilidad de datos en [05_registro_procedencia_datos.md](05_registro_procedencia_datos.md). El diagrama general del entorno tecnológico (**1.5**) y las **Secciones 2 y 3** permanecen pendientes para la siguiente iteración.
