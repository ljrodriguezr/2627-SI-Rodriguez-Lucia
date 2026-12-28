# Sección 2 — Fundamentos, Modelos, Estándares y Controles de Seguridad Informática

- **Proyecto:** Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`) 🟢
- **Institución:** Universidad Estatal Amazónica (UEA) 🟢
- **Organización analizada:** **AMAZONTECH S.A.S.** (**AMAZONTECH**), completamente ficticia (28 empleados, 7 áreas funcionales, 3 perfiles de TI, 180 clientes digitales activos, 25 activos `ACT-01` a `ACT-25`). 🟣
- **Alcance:** Exclusivamente **Sección 2 (numerales 2.1, 2.2, 2.3 y 2.4)** de la [Guía de Prácticas #01](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf). La matriz de riesgos de la **Sección 3** aún no se ha desarrollado. 🟢
- **Naturaleza del trabajo:** Documental y académica en entorno controlado. No se ejecutaron pruebas, escaneos ni ataques contra sistemas reales. No se incluyen contraseñas, tokens, datos personales ni direcciones IP reales. 🟢
- **Nota sobre documentos pendientes:** El **Anexo 2** y la **plantilla oficial del Formato UEA** siguen pendientes de incorporación al repositorio (sin contenido inventado). 🟢

## Convención de Etiquetas de Procedencia

| Etiqueta | Significado | Uso en esta sección |
| :---: | --- | --- |
| 🟢 | **Público verificado** | Definiciones, códigos de controles y marcos verificados en fuentes oficiales (guía UEA, ISO/IEC, NIST, CIS, normativa ecuatoriana). |
| 🟣 | **Dato ficticio generado** | Escenarios, ejemplos prácticos, activos, cantidades, roles y estado inicial de AMAZONTECH. |
| 🟢🟣 | **Dato mixto** | Aplicación de estándares y controles reales sobre los activos y condiciones ficticias de AMAZONTECH. |
| ⚪ | **Juicio del analista** | Evaluación de importancia, relación amenaza–control, estimaciones de costo/esfuerzo relativo y priorización preliminar. |

---

## 2.1. Fundamentos de Seguridad Informática Aplicados a AMAZONTECH

A continuación se desarrollan los **ocho conceptos fundamentales** exigidos por el numeral 2.1 de la Guía de Prácticas #01 🟢, adaptados al contexto operativo de AMAZONTECH 🟣:

### 1. Confidencialidad
- **Definición 🟢:** Propiedad por la cual la información no se pone a disposición ni se divulga a personas, entidades o procesos no autorizados (alineado con la tríada CID y los principios de la guía UEA).
- **Importancia para AMAZONTECH ⚪:** Es crítica debido al tratamiento de datos personales y comerciales de 180 clientes digitales, expedientes laborales y nómina de 28 empleados, registros financieros y configuraciones técnicas internas, además de la obligación legal de protección de datos personales en Ecuador 🟢.
- **Ejemplo práctico aplicado 🟣:** Evitar que un asesor de ventas consulte la nómina de Talento Humano (`ACT-15`) o que un tercero acceda a las direcciones y pedidos de los 180 clientes digitales (`ACT-14`) mediante consultas no autorizadas al portal web.
- **Activos relacionados 🟣:** `ACT-02`, `ACT-05`, `ACT-06`, `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-15`, `ACT-16`, `ACT-17`, `ACT-24`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Control de acceso por roles (mínimo privilegio), cifrado de información en tránsito (HTTPS/TLS) y en reposo (discos portátiles, BD y respaldos), autenticación robusta (MFA) y clasificación interna de información.

### 2. Integridad
- **Definición 🟢:** Propiedad de exactitud y completitud de la información y de los métodos de procesamiento, previniendo modificaciones, inserciones o eliminaciones no autorizadas o accidentales.
- **Importancia para AMAZONTECH ⚪:** La exactitud de precios, inventario, comprobantes fiscales, pedidos en línea y copias de seguridad sostiene la confianza comercial, los cierres contables y la validez de las operaciones en taller y bodega.
- **Ejemplo práctico aplicado 🟣:** Impedir que un error humano o una manipulación indebida en el panel administrativo (`ACT-09`) o en el ERP (`ACT-10`) altere los precios del catálogo web (`ACT-08`) o los saldos de existencias en `DB_AMAZONTECH` (`ACT-06`).
- **Activos relacionados 🟣:** `ACT-04`, `ACT-05`, `ACT-06`, `ACT-07`, `ACT-08`, `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-15`, `ACT-16`, `ACT-18`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Validación de entradas en aplicaciones web, consultas parametrizadas hacia la BD, control de cambios en configuraciones, sumas de verificación en respaldos y permisos de escritura restringidos según rol.

### 3. Disponibilidad
- **Definición 🟢:** Propiedad de que la información y los servicios tecnológicos sean accesibles y utilizables a demanda por parte de entidades autorizadas cuando lo requieran.
- **Importancia para AMAZONTECH ⚪:** Aunque una caída breve del portal web puede atenderse temporalmente en tienda o teléfono, la indisponibilidad prolongada de la base de datos principal, del ERP, del switch LAN o del enlace a internet paraliza ventas, facturación, soporte y acceso a la nube.
- **Ejemplo práctico aplicado 🟣:** Mantener operativo el servidor de base de datos (`ACT-05`), el switch LAN (`ACT-19`) y el router/firewall (`ACT-18`) durante la jornada comercial en Puyo, y disponer de copias en la nube (`ACT-25`) para restaurar el servicio tras una falla de hardware o corte eléctrico.
- **Activos relacionados 🟣:** `ACT-04`, `ACT-05`, `ACT-06`, `ACT-08`, `ACT-10`, `ACT-12`, `ACT-18`, `ACT-19`, `ACT-20`, `ACT-24`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Protección eléctrica (UPS), mantenimiento y parches planificados, copias de seguridad automatizadas e independientes, monitoreo básico de salud y procedimientos documentados de recuperación.

### 4. Autenticación
- **Definición 🟢:** Mecanismo mediante el cual un sistema verifica que una persona, servicio o dispositivo es realmente quien afirma ser, antes de conceder acceso.
- **Importancia para AMAZONTECH ⚪:** Permite distinguir con fiabilidad entre los 25 empleados operativos, los 3 perfiles privilegiados de TI y los 180 clientes digitales registrados, reduciendo el riesgo de suplantación o uso indebido de credenciales robadas.
- **Ejemplo práctico aplicado 🟣:** Exigir credenciales únicas y un segundo factor (MFA) para que el Coordinador de TI o el Administrador de Sistemas y Redes ingresen al panel administrativo (`ACT-09`), al correo corporativo (`ACT-24`) o al repositorio de respaldos (`ACT-25`).
- **Activos relacionados 🟣:** `ACT-01`, `ACT-02`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-20`, `ACT-24`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Contraseñas únicas y robustas, MFA en aplicaciones expuestas y accesos administrativos, bloqueo automático de sesiones inactivas, eliminación de cuentas genéricas/por defecto y gestión segura de sesiones web.

### 5. Autorización
- **Definición 🟢:** Proceso de determinar qué recursos y acciones concretas puede ejecutar una entidad ya autenticada, conforme a políticas de acceso y privilegios asignados.
- **Importancia para AMAZONTECH ⚪:** Evita accesos transversales indebidos entre las siete áreas funcionales y limita el alcance de un eventual compromiso de cuenta o error humano (principio de mínimo privilegio).
- **Ejemplo práctico aplicado 🟣:** Restringir a los auxiliares de Logística al registro de movimientos de bodega en el ERP (`ACT-10`), impidiendo que modifiquen cuentas de usuario o parámetros de facturación reservados a Administración y Finanzas o TI.
- **Activos relacionados 🟣:** `ACT-06`, `ACT-07`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-15`, `ACT-16`.
- **Medidas de protección recomendadas 🟢🟣:** Control de acceso basado en roles (RBAC), cuentas administrativas dedicadas para los 3 perfiles de TI (separadas de sus cuentas diarias), revisión periódica de permisos y revocación inmediata ante bajas o cambios de puesto.

### 6. Trazabilidad
- **Definición 🟢:** Capacidad de registrar, conservar y reconstruir cronológicamente las acciones realizadas por usuarios, servicios o sistemas sobre un activo de información.
- **Importancia para AMAZONTECH ⚪:** Al existir solo 3 perfiles técnicos de TI con responsabilidades amplias, los registros de auditoría actúan como control compensatorio esencial para investigar errores, cambios no autorizados o incidentes de seguridad.
- **Ejemplo práctico aplicado 🟣:** Registrar en logs quién cambió el precio de un producto en el panel administrativo (`ACT-09`), quién accedió a la base de datos `DB_AMAZONTECH` (`ACT-06`) y qué reglas de filtrado se modificaron en el router/firewall (`ACT-18`).
- **Activos relacionados 🟣:** `ACT-04`, `ACT-05`, `ACT-06`, `ACT-07`, `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-18`, `ACT-19`, `ACT-24`.
- **Medidas de protección recomendadas 🟢🟣:** Generación y centralización básica de registros de auditoría (SO, web, BD, autenticación y red), sincronización horaria, protección contra borrado accidental de logs y revisión periódica por parte de la Coordinación de TI.

### 7. No repudio
- **Definición 🟢:** Garantía de que el autor de una acción, transacción o comunicación no pueda negar posteriormente haberla ejecutado, sustentada en evidencia verificable y vinculada a su identidad.
- **Importancia para AMAZONTECH ⚪:** Resulta determinante en operaciones con impacto económico, contractual o de control interno (aprobación de compras, facturación, cambios de configuración y atención de garantías).
- **Ejemplo práctico aplicado 🟣:** Impedir el uso de cuentas compartidas en ventas o facturación de modo que cada comprobante emitido en el ERP (`ACT-10`), cada orden cerrada en la mesa de ayuda (`ACT-11`) y cada cambio administrativo en `ACT-09` quede vinculado inequívocamente a una cuenta individual nominativa.
- **Activos relacionados 🟣:** `ACT-09`, `ACT-10`, `ACT-11`, `ACT-12`, `ACT-13`, `ACT-16`, `ACT-24`.
- **Medidas de protección recomendadas 🟢🟣:** Prohibición de credenciales compartidas, cuentas nominales individuales, registros de auditoría protegidos con marca temporal y resguardo de comprobantes y autorizaciones formales de cambios.

### 8. Continuidad del servicio
- **Definición 🟢:** Capacidad de la organización para mantener o restablecer oportunamente la prestación de sus servicios tecnológicos esenciales frente a interrupciones, fallos técnicos o incidentes graves.
- **Importancia para AMAZONTECH ⚪:** Al operar en sede única con un enlace a internet, un router (`ACT-18`), un switch (`ACT-19`) y dos servidores locales (`ACT-04`, `ACT-05`), cualquier fallo físico o lógico grave puede interrumpir las operaciones si no existen respaldos probados y planes de contingencia simples.
- **Ejemplo práctico aplicado 🟣:** Contar con un procedimiento básico que permita restaurar `DB_AMAZONTECH` (`ACT-06`) y los archivos críticos desde el respaldo aislado en la nube (`ACT-25`), además de protocolos alternativos manuales temporales para registrar ventas y órdenes de taller durante una caída.
- **Activos relacionados 🟣:** `ACT-04`, `ACT-05`, `ACT-06`, `ACT-08`, `ACT-10`, `ACT-18`, `ACT-19`, `ACT-24`, `ACT-25`.
- **Medidas de protección recomendadas 🟢🟣:** Plan básico de recuperación y continuidad TIC proporcional a PYME, respaldos automatizados con copia aislada/inmutable, pruebas periódicas de restauración, protección eléctrica (UPS) y contactos de soporte de proveedores.

---

## 2.2. Estándares y Marcos de Seguridad Aplicados a AMAZONTECH

> **Aclaración metodológica y de veracidad 🟢:** **AMAZONTECH no posee ni afirma certificación alguna** en ISO/IEC 27001 ni en otros esquemas. Los estándares siguientes se utilizan exclusivamente como **referentes académicos verificados** para estructurar el análisis y diseño de controles proporcionales al tamaño de la empresa.

### 2.2.1. ISO/IEC 27001:2022 🟢
- **Referencia oficial:** *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (publicada el **25 de octubre de 2022**).
- **Alcance estructural:** Establece los requisitos para planificar, implementar, mantener y mejorar continuamente un Sistema de Gestión de Seguridad de la Información (SGSI) basado en la gestión de riesgos, incorporando en su **Anexo A** un catálogo alineado con los **93 controles** de ISO/IEC 27002:2022.
- **Aplicación a AMAZONTECH 🟢🟣:** Se emplea como **marco de gobierno proporcional** (no como proyecto de certificación inmediata) para ordenar el alcance organizacional (Sección 1), vincular la clasificación de los 25 activos con controles pertinentes (Sección 2), orientar la evaluación de riesgos (Sección 3) y sustentar políticas básicas y mejora continua (Sección 8).
- **Contribución a la protección:** Aporta un ciclo sistemático que evita aplicar medidas técnicas aisladas sin respaldo organizacional, alineando las decisiones de seguridad con la Gerencia General y los tres perfiles de TI.

### 2.2.2. ISO/IEC 27002:2022 🟢
- **Referencia oficial:** *Information security, cybersecurity and privacy protection — Information security controls* (publicada el **15 de febrero de 2022**).
- **Alcance estructural:** Organiza **93 controles** en **cuatro temas**: **Organizacionales** (cláusula 5: 37 controles), **Personas** (cláusula 6: 8 controles), **Físicos** (cláusula 7: 14 controles) y **Tecnológicos** (cláusula 8: 34 controles).
- **Aplicación a AMAZONTECH 🟢🟣:** Funciona como guía práctica para seleccionar controles concretos aplicables a los activos inventariados, tales como clasificación de la información (`5.12`), control de acceso (`5.15`), información de autenticación (`5.17`), derechos de acceso (`5.18`), servicios en la nube (`5.23`), preparación TIC para continuidad (`5.30`), concienciación y formación (`6.3`), perímetros/acceso físico y protección de equipos (`7.1`, `7.2`, `7.8`), dispositivos de usuario final (`8.1`), privilegios (`8.2`), autenticación segura (`8.5`), antimalware (`8.7`), vulnerabilidades (`8.8`), gestión de configuración (`8.9`), respaldos (`8.13`), registro y monitoreo (`8.15`, `8.16`), instalación de software (`8.19`), seguridad y segregación de redes (`8.20`, `8.21`, `8.22`), filtrado web (`8.23`), criptografía (`8.24`), seguridad de aplicaciones (`8.26`) y codificación segura (`8.28`).
- **Contribución a la protección:** Ofrece una taxonomía clara que cubre tanto medidas técnicas como humanas y físicas, permitiendo mapear con precisión cada activo (`ACT-01` a `ACT-25`) en la tabla relacional del numeral 2.4.

### 2.2.3. NIST Cybersecurity Framework (CSF) 2.0 🟢
- **Referencia oficial:** *The NIST Cybersecurity Framework (CSF) 2.0* (NIST CSWP 29, publicado el **26 de febrero de 2024**).
- **Alcance estructural:** Organiza los resultados de ciberseguridad en **seis funciones principales**:
  1. **Govern (`GV`):** gobernanza, estrategia, políticas y prioridades de riesgo (p. ej., `GV.PO-01`).
  2. **Identify (`ID`):** inventario de hardware, software, flujos de red, datos y criticidad (p. ej., `ID.AM-01`, `ID.AM-02`, `ID.AM-03`, `ID.AM-05`, `ID.AM-07`).
  3. **Protect (`PR`):** identidades y accesos (`PR.AA`), concienciación (`PR.AT`), seguridad de datos (`PR.DS`), seguridad de plataformas (`PR.PS`) y resiliencia de infraestructura (`PR.IR`).
  4. **Detect (`DE`):** monitoreo continuo de redes, hardware, software y entornos de ejecución (p. ej., `DE.CM-01`, `DE.CM-09`).
  5. **Respond (`RS`):** respuesta y contención ante incidentes (a integrar en el plan básico de la Sección 8).
  6. **Recover (`RC`):** recuperación de servicios y ejecución de planes de restauración (p. ej., `RC.RP-01`).
- **Aplicación a AMAZONTECH 🟢🟣:** Facilita comunicar de forma ejecutiva (para Gerencia General) y técnica (para los 3 perfiles de TI) qué resultados busca cada control sobre los 25 activos a lo largo de todo el ciclo de vida del riesgo, desde la prevención hasta la recuperación.

### 2.2.4. CIS Controls v8 — Grupo de Implementación IG1 🟢
- **Referencia oficial:** Center for Internet Security (CIS), *CIS Critical Security Controls Version 8* (publicada el **18 de mayo de 2021**; se señala que existe una actualización menor editorial v8.1 en 2024, aunque en este documento se trabaja estrictamente con la numeración de **v8**).
- **Alcance estructural:** Comprende **18 controles** y **153 salvaguardas** agrupadas en tres grupos de implementación (`IG1`, `IG2`, `IG3`). El **Grupo de Implementación 1 (IG1)** agrupa **56 salvaguardas** de **ciberhigiene esencial**, especialmente diseñadas para pequeñas y medianas empresas con personal de TI limitado y experiencia técnica acotada.
- **Aplicación a AMAZONTECH 🟢🟣:** Es el referente operativo más directamente ejecutable para una empresa de **28 empleados y 3 perfiles de TI**, priorizando acciones de alto impacto y baja complejidad: inventario de activos y software (`1.1`, `2.1`), gestión/ACL de datos y cifrado en equipos finales (`3.1`, `3.3`, `3.6`), configuración segura, bloqueo de sesión, firewalls de host y cuentas por defecto (`4.1`–`4.7`), cuentas únicas y separación admin (`5.1`–`5.4`), procesos de alta/baja y MFA (`6.1`–`6.5`), parches (`7.1`–`7.4`), logs (`8.1`–`8.2`), filtrado DNS (`9.2`), antimalware (`10.1`), recuperación de datos y copia aislada (`11.1`–`11.4`), actualización de infraestructura de red (`12.1`) y concienciación del personal (`14.1`, `14.2`, `14.4`, `14.6`).
- **Aclaración de alcance IG2 🟢:** En la tabla relacional del numeral 2.4, cuando se citan controles complementarios orientados a madurez intermedia —como cifrado en tránsito (`3.10`), deshabilitación de servicios innecesarios (`4.8`), arquitectura de red segura/segmentación (`12.2`) o desarrollo seguro (`16.1`)—, se etiquetan explícitamente como **`(IG2)`** para no confundirlos con el núcleo base **IG1**.

### Síntesis comparativa de uso en AMAZONTECH 🟢🟣⚪

| Estándar / Marco | Rol principal en el proyecto | Nivel de adopción sugerido para AMAZONTECH |
| --- | --- | --- |
| **ISO/IEC 27001:2022** | Estructura de gobierno y gestión del riesgo | Referencia conceptual (sin certificación). |
| **ISO/IEC 27002:2022** | Catálogo detallado de controles (físicos, org., personas, técnicos) | Selección selectiva y proporcional según activos críticos. |
| **NIST CSF 2.0** | Enfoque por resultados (`GV`, `ID`, `PR`, `DE`, `RS`, `RC`) | Comunicación ejecutiva y alineación por ciclo de vida. |
| **CIS Controls v8 (IG1)** | Hoja de ruta práctica de ciberhigiene esencial | **Base operativa prioritaria** para el equipo de 3 TI (con hitos puntuales IG2 en fases futuras). |

---

## 2.3. Medidas de Seguridad Física y Lógica para AMAZONTECH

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

## 2.4. Tabla Relacional de Seguridad (Referencia)

La tabla relacional completa que vincula los **25 activos (`ACT-01` a `ACT-25`)** con su amenaza, vulnerabilidad, impacto potencial, control recomendado y mapeo exacto hacia **ISO/IEC 27002:2022**, **CIS Controls v8** y **NIST CSF 2.0** se encuentra documentada en:

- [evidencias/04_tablas_controles_y_matriz_riesgos.md](../evidencias/04_tablas_controles_y_matriz_riesgos.md)

---

## 2.5. Justificación de los Controles Prioritarios

Dado que AMAZONTECH dispone de un equipo reducido de **3 perfiles de TI** 🟣 y recursos propios de una pequeña empresa, no es viable desplegar todas las medidas simultáneamente. La selección preliminar prioriza los controles en tres oleadas lógicas según **criticidad del activo**, **consecuencias potenciales**, **costo estimado relativo** (sin inventar cotizaciones comerciales), **esfuerzo de implementación**, **recursos humanos disponibles** y **beneficios esperados** ⚪:

### Oleada 1 — Prioridad Inmediata (Quick Wins y Activos Críticos CID 8–9)
1. **MFA, cuentas únicas y separación de privilegios (`M-04`, `M-05`):** protege `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-24` y `ACT-25`. **Costo relativo:** bajo (muchas plataformas de nube y sistemas incluyen MFA nativo). **Esfuerzo:** bajo–medio. **RR. HH.:** Coordinador de TI y Administrador de Sistemas. **Beneficio:** reduce drásticamente el riesgo de toma de cuentas administrativas y robo de credenciales, que constituye uno de los vectores más frecuentes en pymes.
2. **Fortalecimiento de respaldos y prueba de restauración (`M-03`):** protege `ACT-05`, `ACT-06`, `ACT-14`, `ACT-16` y `ACT-25`. **Costo relativo:** bajo–medio (aprovecha el servicio de nube ya existente añadiendo copia aislada/versionado). **Esfuerzo:** medio. **RR. HH.:** Administrador de Sistemas. **Beneficio:** asegura continuidad y recuperación real frente a fallos graves o *ransomware*.
3. **Actualización de sistemas, antimalware y *hardening* básico (`M-07`, `M-11`):** protege servidores, equipos y perímetro (`ACT-01`–`ACT-05`, `ACT-18`). **Costo relativo:** bajo–medio. **Esfuerzo:** medio (requiere calendario mensual). **RR. HH.:** Técnico de Soporte (estaciones) y Administrador de Sistemas (servidores/red). **Beneficio:** cierra vulnerabilidades conocidas antes de que sean explotadas de forma automatizada.
4. **Cifrado de tránsito y de dispositivos portátiles (`M-08`):** protege `ACT-02`, `ACT-08`, `ACT-09`, `ACT-14` y `ACT-16`. **Costo relativo:** bajo (certificados TLS estándar y cifrado nativo del SO en los 8 portátiles). **Esfuerzo:** bajo–medio. **Beneficio:** protege los datos de los 180 clientes en tránsito y evita exposición si se pierde un portátil.

### Oleada 2 — Prioridad Corto Plazo (Estructural y de Red)
5. **Segmentación lógica de red LAN/Wi-Fi y DMZ (`M-06`):** protege `ACT-04`, `ACT-05`, `ACT-18`–`ACT-21`. **Costo relativo:** bajo–medio (si el switch `ACT-19` es administrable) a medio (si requiere reemplazo de APs). **Esfuerzo:** medio–alto (planificación y ventanas de mantenimiento). **Beneficio:** frena propagación lateral entre áreas, invitados y servidores críticos.
6. **Capacitación básica del personal (`M-09`):** cubre los **28 empleados**. **Costo relativo:** bajo. **Esfuerzo:** bajo (charlas internas semestrales). **Beneficio:** reduce errores humanos y susceptibilidad al *phishing*.
7. **Control de acceso físico y protección ambiental básica (`M-01`, `M-02`):** protege `ACT-04`, `ACT-05`, `ACT-18` y `ACT-19`. **Costo relativo:** bajo–medio (registro de acceso y UPS básicos). **Esfuerzo:** bajo. **Beneficio:** mitiga cortes eléctricos, acceso físico indebido y pérdida de hardware.

### Oleada 3 — Prioridad Mediano Plazo (Visibilidad y Madurez)
8. **Registro y monitoreo centralizado de eventos (`M-10`) y gestión formal de móviles/nube (`M-12`):** **Costo relativo:** medio (tiempo de configuración y operación continua). **Esfuerzo:** medio–alto (carga significativa para solo 3 personas de TI, mitigada usando herramientas de código abierto en fases posteriores como la Sección 7). **Beneficio:** aporta trazabilidad, detección temprana y control sobre dispositivos móviles.

> **Condición de revisión ⚪:** Esta priorización es **preliminar**. **La valoración definitiva de prioridad se revisará y ajustará cuando se complete la matriz de riesgos de la Sección 3**, incorporando las estimaciones formales de probabilidad, impacto y nivel de riesgo por amenaza.

---

## 2.6. Referencias Bibliográficas (APA 7.ª Edición)

> **Criterio de vigencia:** Se priorizan fuentes oficiales publicadas entre 2021 y 2026 (últimos cinco años respecto a diciembre de 2026). La LOPDP (mayo de 2021) se mantiene como excepción normativa vigente aplicable al contexto ecuatoriano, conforme permite la Guía de Prácticas #01.

- Asamblea Nacional del Ecuador. (2021). *Ley Orgánica de Protección de Datos Personales*. Quinto Suplemento del Registro Oficial N.° 459, 26 de mayo de 2021. https://www.spdp.gob.ec/ *(Excepción normativa legal vigente)*
- Center for Internet Security (CIS). (2021). *CIS Critical Security Controls Version 8*. https://www.cisecurity.org/controls/v8
- International Organization for Standardization & International Electrotechnical Commission. (2022a). *Information security, cybersecurity and privacy protection — Information security controls* (ISO/IEC 27002:2022). https://www.iso.org/standard/75652.html
- International Organization for Standardization & International Electrotechnical Commission. (2022b). *Information security, cybersecurity and privacy protection — Information security management systems — Requirements* (ISO/IEC 27001:2022). https://www.iso.org/standard/27001
- National Institute of Standards and Technology (NIST). (2024). *The NIST Cybersecurity Framework (CSF) 2.0* (NIST Cybersecurity White Paper CSWP 29). U.S. Department of Commerce. https://doi.org/10.6028/NIST.CSWP.29
- Universidad Estatal Amazónica (UEA). (s. f.). *Guía de Prácticas del Componente Práctico-Experimental — Práctica #01: Seguridad Informática (UEA-L-UFPTI-015)* [Documento interno del curso]. Repositorio `2627-SI-Rodriguez-Lucia` (`guia/Guia_Practicas_01_Seguridad_Informatica.pdf`).
