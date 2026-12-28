# Registro de Procedencia de Datos — Entrega 01 (Sección 1)

- **Proyecto:** Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`) 🟢
- **Organización:** **AMAZONTECH S.A.S.** (**AMAZONTECH**), completamente ficticia 🟣
- **Propósito:** Garantizar trazabilidad, transparencia académica y rigor metodológico diferenciando con exactitud qué información proviene de fuentes públicas verificadas, qué datos fueron generados para el caso ficticio y qué elementos constituyen juicio del analista. 🟢⚪

---

## 1. Convención de Etiquetas Aplicada

| Etiqueta | Categoría | Definición |
| :---: | --- | --- |
| 🟢 | **Público verificado** | Datos tomados directamente de la guía oficial del curso o de normativa, estándares y fuentes públicas verificables. |
| 🟣 | **Dato ficticio generado** | Información interna creada exclusivamente para construir el escenario académico AMAZONTECH; no corresponde a ninguna empresa, persona ni infraestructura real. |
| 🟢🟣 | **Dato mixto** | Integración de tecnologías, estándares o servicios reales con parámetros, cantidades o topologías ficticias del escenario. |
| ⚪ | **Juicio del analista** | Criterios de evaluación, clasificaciones CID, niveles de criticidad, estimaciones de plausibilidad y justificaciones técnicas elaboradas por la estudiante/analista. |

---

## 2. Registro de Datos Ficticios Generados (🟣) y Justificación de Plausibilidad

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

## 3. Registro de Datos Mixtos (🟢🟣)

| ID | Elemento | Componente público verificado (🟢) | Componente ficticio del caso (🟣) |
| :-: | --- | --- | --- |
| `DM-01` | Categorización de servicios tecnológicos y sistemas | Conceptos técnicos estándar de aplicaciones web HTTPS, motores relacionales (PostgreSQL/MySQL/MariaDB), correo en la nube, respaldo externo y redes LAN/Wi-Fi. | Su adopción específica, nombre (`DB_AMAZONTECH`, `Portal Web AMAZONTECH`) y dimensionamiento dentro de la sede única de AMAZONTECH. |
| `DM-02` | Alineación conceptual de la necesidad de protección | Principios rectores exigidos por la guía (Confidencialidad, Integridad, Disponibilidad, Trazabilidad y Continuidad) y deber legal de protección de datos en Ecuador. | Aplicación concreta a los 180 clientes digitales, 28 empleados y procesos comerciales de AMAZONTECH. |

---

## 4. Registro de Juicios del Analista (⚪)

| ID | Elemento analizado | Documentos donde aparece | Naturaleza del juicio |
| :-: | --- | --- | --- |
| `JA-01` | Necesidades de seguridad informática (1.2.9) | `01` | Priorización cualitativa basada en la exposición de datos personales, integridad comercial, continuidad de servicio y tamaño reducido del equipo de TI. |
| `JA-02` | Escala CID (1–3) y rangos de criticidad (3, 4–5, 6–7, 8–9) | `02` | Parametrización metodológica solicitada para la Entrega 01 que permite comparar de forma homogénea los 25 activos. |
| `JA-03` | Puntuaciones `C`, `I`, `D`, totales, niveles de criticidad y justificaciones individuales de `ACT-01` a `ACT-25` | `02` | Valoración técnica propia de impacto ante divulgación, alteración o interrupción de cada activo en una PYME tecnológica. |
| `JA-04` | Evaluación de plausibilidad de los datos ficticios | `05` | Criterio académico que sustenta la coherencia interna del escenario (relación empleados/equipos, proporción de TI y arquitectura proporcional). |

---

## 5. Fuentes Públicas Verificadas (🟢)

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

## 6. Documentos Requeridos Pendientes de Incorporación

Los siguientes documentos oficiales **no existen actualmente en el repositorio**, por lo que se registran como pendientes y **no se ha inventado su contenido**:

1. **Anexo 2:** pendiente de verificación/carga en caso de haber sido proporcionado por la cátedra. 🟢
2. **Plantilla oficial del Formato UEA** (Componente de Aplicación y Experimentación): pendiente de incorporación para el volcado formal del informe final en `.docx` o formato institucional exigido. 🟢

---

## 7. Verificación de Restricciones Éticas y de Privacidad

- ¿Se incluyen contraseñas o tokens reales o de ejemplo reutilizables? **No.** 🟢
- ¿Se incluyen datos personales reales (cédulas, teléfonos, correos o nombres de empleados/clientes)? **No.** 🟢
- ¿Se incluyen direcciones IP reales o de infraestructura existente? **No.** 🟢
- ¿Se realizaron pruebas, escaneos o accesos sobre sistemas reales? **No.** 🟢
