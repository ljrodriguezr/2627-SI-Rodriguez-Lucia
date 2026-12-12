# 2627-SI-Rodriguez-Lucia

Repositorio del componente práctico-experimental de la asignatura **Seguridad Informática** de la **Universidad Estatal Amazónica (UEA)**.

## Datos del Proyecto

| Campo | Detalle |
| --- | --- |
| **Universidad** | Universidad Estatal Amazónica (UEA) |
| **Carrera (según guía)** | Ingeniería en Telecomunicaciones e Informática |
| **Estudiante** | Lucía Rodríguez |
| **Asignatura** | Seguridad Informática |
| **Código de Asignatura** | `UEA-L-UFPTI-015` |
| **Repositorio** | `2627-SI-Rodriguez-Lucia` |
| **Documento base** | [Guia_Practicas_01_Seguridad_Informatica.pdf](guia/Guia_Practicas_01_Seguridad_Informatica.pdf) |

### Ficha Técnica de la Guía (según el PDF)

- **Documento:** Guía de Prácticas del Componente Práctico - Experimental (`N° Práctica: 1`).
- **Unidad de Organización Curricular / Campo de estudio:** Profesional / Profesional.
- **Nombre de la Unidad (encabezado):** Unidad N° 4.- Seguridad en Redes LAN e Inalámbricas *(en la Introducción y Observaciones se indica que la práctica consolida contenidos de todas las unidades de la asignatura, desde la semana 1 hasta la 15)*.
- **Título de la práctica:** *Guía de Prácticas #01: Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado.*
- **Tipo de práctica:** Prácticas experimentales de escritorio.
- **Duración:** 32 horas.
- **Periodo Académico / Ambiente:** No especificados (campos en blanco en el PDF original).

---

## Estado Actual del Proyecto

- **Estado:** Análisis de la guía completado, hoja de ruta documentada y estructura de 4 entregas incrementales creada dentro de [entregas/](entregas/README.md). **No se ha generado contenido técnico ni se han ejecutado todavía las actividades prácticas.**
- **Definición de la organización:** **Pendiente.** Aún no se ha definido la empresa o entidad (real o ficticia) con la que se trabajará en la Sección 1 y a lo largo de toda la práctica.

---

## Objetivos de la Práctica

### Objetivo declarado en la Guía

Desarrollar la Guía de Prácticas #01 que tributa al aprendizaje integral de la asignatura Seguridad Informática, orientado a:

1. Describir los conceptos, objetivos, modelos, estándares y componentes de la seguridad informática.
2. Aplicar principios relevantes de seguridad en el diseño de sistemas web seguros.
3. Evaluar amenazas y riesgos en sistemas informáticos y bases de datos.
4. Diseñar soluciones de seguridad para redes de computadores, LAN e inalámbricas, mediante el uso de herramientas digitales, simuladores, laboratorios virtuales y análisis técnico en entornos controlados.

### Propósito y Principios Rectores

De acuerdo con la introducción del documento, las medidas de seguridad analizadas y diseñadas deben orientarse a proteger componentes físicos y lógicos de tecnologías de la información, sistemas web, bases de datos y redes LAN e inalámbricas, considerando los principios de:

- **Confidencialidad**
- **Integridad**
- **Disponibilidad**
- **Trazabilidad**
- **Continuidad de los servicios tecnológicos**

---

## Requisitos Generales y Normas de Presentación

### Modalidad y Escenarios de Aprendizaje

- **Modalidad de trabajo:** Individual o grupal (máximo **3 personas**).
- **Escenarios primarios:** Escenarios correspondientes al lugar donde vive el estudiante y/o cercano, que cuenten con fuente primaria de información.
- **Escenarios secundarios:** Escenarios de escritorio (virtuales) que fortalezcan la investigación.
- **Horizonte temporal:** Desarrollo progresivo en todas las unidades desde la **semana 1 hasta la semana 15**; presentación final al finalizar la **semana 16** mediante el **Aula Virtual (Moodle)** de la asignatura.

### Formato Obligatorio del Informe (Formato UEA)

La guía exige presentar el informe en el **Formato de la UEA establecido para el Componente de Aplicación y Experimentación**, incluyendo los siguientes apartados:

1. **Introducción:** Fundamentación teórica (conceptualizaciones), antecedentes y justificación del tema. Debe incluir citas bibliográficas de autores con **no más de 5 años de publicación**.
2. **Desarrollo:** Detalle de las actividades ejecutadas, escenarios utilizados (escritorio, espacios abiertos, instalaciones), ubicación, características relevantes y explicación de los procedimientos realizados.
3. **Resultados:** Resultados obtenidos de la investigación, indagación o aplicación, explicados en función de cada actividad establecida en la guía.
4. **Conclusiones:** Hallazgos o resultados más relevantes redactados de forma precisa, concisa y clara a partir del objetivo de la actividad.
5. **Bibliografía:** Referencias basadas en la documentación recabada, redactadas bajo la **Norma APA 7ma. Edición** (solo en casos excepcionales se permiten referencias mayores a 5 años de antigüedad).
6. **Anexos:** Fotografías, capturas de pantalla o enlaces necesarios para evidenciar el trabajo realizado.

---

## Restricciones Éticas, Académicas y Legales

La guía establece de forma reiterada límites estrictos de actuación:

- Todo el trabajo debe desarrollarse bajo **principios éticos, académicos y legales**.
- Está **estrictamente prohibido** realizar pruebas, escaneos, accesos o intervenciones sobre **sistemas reales que no cuenten con autorización expresa**.
- Los laboratorios de seguridad web (OWASP Juice Shop, DVWA, WebGoat u equivalentes) y herramientas de revisión (OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación) deben usarse **únicamente con fines educativos** y dentro de **entornos propios, simulados o autorizados**.
- La observación y captura de tráfico de red (Wireshark, simuladores o registros) debe realizarse **exclusivamente en un entorno propio, simulado o autorizado**.

---

## Análisis Detallado de las Nueve Secciones de la Guía

### 1. Caracterización del entorno organizacional y activos de información

- **1.1. Selección del entorno:** Elegir un entorno organizacional ficticio o realista (institución educativa, empresa comercial, entidad pública, clínica, cooperativa, oficina administrativa, campus académico o pequeña empresa tecnológica). *(Actualmente pendiente de definición).*
- **1.2. Contexto general:** Describir nombre ficticio de la organización, actividad principal, número aproximado de usuarios, áreas o departamentos, servicios tecnológicos utilizados, sistemas de información principales, conectividad interna/externa y necesidades de protección.
- **1.3. Identificación de activos de información:** Equipos informáticos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes LAN e inalámbricas, dispositivos móviles y servicios en la nube (si aplica).
- **1.4. Clasificación de activos:** Valorar su importancia para la organización según criterios de confidencialidad, integridad y disponibilidad.
- **1.5. Diagrama general del entorno tecnológico:** Elaborar un diagrama (Draw.io, Lucidchart, Visio, PowerPoint, Canva o similares) que incluya usuarios, áreas, red LAN, red inalámbrica, servidores, base de datos, aplicación web, conexión a internet y elementos de seguridad existentes o propuestos.

### 2. Análisis de fundamentos, modelos y estándares de seguridad informática

- **2.1. Conceptos básicos aplicados al escenario:** Confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad de servicios.
- **2.2. Modelos y estándares:** Relacionar el escenario con ISO/IEC 27001, ISO/IEC 27002, Marco de Ciberseguridad NIST, buenas prácticas de gestión de riesgos y políticas internas de seguridad.
- **2.3. Medidas de seguridad física y lógica:** Control de acceso físico, protección de equipos, copias de seguridad, antivirus o EDR, actualización de sistemas, gestión de contraseñas, políticas de usuarios, registro de eventos, segmentación de red y cifrado de información.
- **2.4. Tabla relacional:** Elaborar una tabla que relacione **activo, amenaza, vulnerabilidad, impacto y control de seguridad recomendado**.

### 3. Gestión del riesgo, amenazas y vulnerabilidades

- **3.1. Amenazas internas y externas:** Analizar malware, phishing, accesos no autorizados, pérdida de información, robo de credenciales, ingeniería social, errores humanos, fallas de configuración, ataques a servicios web, ataques a bases de datos e interceptación en redes inalámbricas.
- **3.2. Perfil de posibles atacantes:** Caracterizar usuario interno negligente, usuario interno malintencionado, atacante externo, ciberdelincuente, bot automatizado, competidor desleal y actor oportunista.
- **3.3. Matriz básica de riesgos:** Incluir activo afectado, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y medida de tratamiento recomendada.
- **3.4. Priorización de riesgos:** Justificar cuáles riesgos requieren atención inmediata y cuáles pueden gestionarse mediante controles preventivos, correctivos o de monitoreo.

### 4. Seguridad para sistemas web

- **4.1. Escenario de aplicación web:** Definir una aplicación relacionada con la organización (portal institucional, sistema de matrículas, tienda en línea, sistema de citas, intranet, panel administrativo, API de servicios o sistema de consulta de información).
- **4.2. Arquitectura web propuesta:** Describir cliente, servidor web, servidor de aplicaciones, base de datos, autenticación de usuarios, control de sesiones, API (si aplica), conexión segura mediante HTTPS y roles de usuarios.
- **4.3. Superficie de ataque:** Identificar formularios de inicio de sesión y registro, panel administrativo, parámetros de URL, subida de archivos, API, cookies, sesiones y conexión con base de datos.
- **4.4. Vulnerabilidades críticas (referencia OWASP):** Analizar inyección, fallas de autenticación, control de acceso roto, exposición de datos sensibles, configuración insegura, Cross-Site Scripting (XSS), componentes vulnerables y fallas de registro y monitoreo.
- **4.5. Entorno de práctica controlado:** Utilizar, si está disponible, OWASP Juice Shop, DVWA, WebGoat u otro laboratorio académico equivalente (estrictamente educativo y autorizado).
- **4.6. Revisión básica de seguridad:** Aplicar revisión usando OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales; adjuntar capturas de pantalla y explicar hallazgos de forma general sin actuar sobre sistemas reales no autorizados.
- **4.7. Controles de desarrollo seguro:** Validación de entradas, consultas preparadas, control de autenticación, gestión segura de sesiones, control de roles y permisos, protección de cookies, uso de HTTPS, manejo seguro de errores, registro/monitoreo de eventos y protección de API.

### 5. Seguridad en bases de datos

- **5.1. Definición de la base de datos:** Relacionada con el escenario organizacional (usuarios, clientes, estudiantes, productos, transacciones, historiales, inventario o registros administrativos).
- **5.2. Activos, amenazas y riesgos:** Información sensible, credenciales, datos personales, registros financieros, información académica, historiales o transacciones y configuraciones críticas.
- **5.3. Esquema básico de control de acceso:** Usuarios administradores, operativos y de consulta; roles y privilegios; principio de mínimo privilegio y restricción de permisos innecesarios.
- **5.4. Controles básicos (implementados o descritos según disponibilidad):** En MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin o equivalente: creación de usuarios, asignación de privilegios, revocación de permisos, contraseñas seguras, copias de seguridad, restauración básica y registro de accesos o auditoría.
- **5.5. Análisis preventivo de inyección SQL:** Explicación conceptual de cómo se produce la vulnerabilidad y medidas de mitigación (validación de entradas, consultas preparadas, procedimientos almacenados seguros, control de errores, limitación de privilegios y monitoreo de consultas sospechosas).
- **5.6. Controles avanzados de protección:** Cifrado de datos sensibles, integridad de registros, auditoría, monitoreo, respaldo periódico, recuperación ante fallos, hardening del motor de base de datos y separación de ambientes de desarrollo y producción.

### 6. Seguridad en redes LAN e inalámbricas

- **6.1. Diseño o simulación LAN:** Utilizar Cisco Packet Tracer, GNS3, EVE-NG, Draw.io u otra herramienta equivalente.
- **6.2. Componentes de la topología (según alcance):** Router, switch, equipos finales, servidor, punto de acceso inalámbrico, segmentos de red, VLAN (si aplica), firewall o reglas de filtrado y conexión a internet simulada.
- **6.3. Amenazas y problemáticas LAN:** Acceso no autorizado, conexiones no controladas, puertos inseguros, falta de segmentación, tráfico no monitoreado, contraseñas débiles, equipos sin actualización, configuraciones por defecto y propagación de malware.
- **6.4. Controles en la red LAN:** Segmentación mediante VLAN, listas de control de acceso (ACL), contraseñas seguras, desactivación de servicios innecesarios, seguridad de puertos, monitoreo de tráfico, registro de eventos y buenas prácticas de hardening.
- **6.5. Diseño o análisis de red inalámbrica segura:** SSID, autenticación, cifrado WPA2 o WPA3, contraseña robusta, separación de red de invitados, ubicación de puntos de acceso, control de cobertura, actualización de firmware y desactivación de configuraciones inseguras.
- **6.6. Comparativa inalámbrica (insegura vs. segura):** Explicar riesgos asociados a redes abiertas, cifrado débil, contraseñas compartidas, WPS habilitado o falta de segmentación.

### 7. Análisis de tráfico, monitoreo y evidencias técnicas

- **7.1. Herramientas de observación:** Utilizar Wireshark, herramientas internas del simulador, registros de sistema o equivalentes en un entorno propio, simulado o autorizado.
- **7.2. Tráfico básico a capturar o analizar:** ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP, tráfico de autenticación (si aplica) y tráfico generado por pruebas internas del simulador.
- **7.3. Interpretación básica:** Documentar dirección origen, dirección destino, protocolo, tipo de paquete, puerto utilizado, posible riesgo asociado y recomendación de seguridad.
- **7.4. Monitoreo y revisión de logs (cuando sea posible):** Complementar con Wazuh, registros del sistema operativo, eventos del servidor web, logs de base de datos o herramientas equivalentes.
- **7.5. Evidencias:** Presentar capturas de pantalla claras y explicación técnica de las evidencias obtenidas.

### 8. Propuesta integral de seguridad informática

- **8.1. Integración:** Consolidar los resultados de las secciones anteriores en una propuesta para la organización seleccionada.
- **8.2. Contenido mínimo de la propuesta:**
  - Descripción del escenario e inventario básico de activos.
  - Matriz de riesgos.
  - Controles físicos y controles lógicos.
  - Controles para aplicación web, base de datos, red LAN y red inalámbrica.
  - Políticas básicas de seguridad.
  - Recomendaciones de monitoreo, respaldo y recuperación.
  - Plan básico de respuesta ante incidentes.
- **8.3. Diagrama final de la solución:** Representar la solución integral indicando los principales controles incorporados.
- **8.4. Justificación por principios:** Explicar cómo la propuesta contribuye a la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad de los servicios tecnológicos.

### 9. Presentación final del proyecto

- **9.1. Informe final:** Redactado en el formato correspondiente de la Universidad Estatal Amazónica.
- **9.2. Video o exposición virtual (10 a 15 minutos):** Debe mostrar:
  1. Escenario organizacional seleccionado.
  2. Activos de información identificados.
  3. Matriz de riesgos.
  4. Análisis de seguridad web.
  5. Análisis de seguridad en base de datos.
  6. Diseño o simulación de seguridad LAN e inalámbrica.
  7. Evidencias de herramientas utilizadas.
  8. Propuesta integral de seguridad.
  9. Conclusiones generales.
- **9.3. Anexos obligatorios:** Diagramas, capturas de pantalla, matrices de riesgo, tablas de controles, evidencias de simuladores, evidencias de herramientas de análisis y **enlace del video con permisos de acceso habilitados**.

---

## Herramientas Recomendadas en la Guía

> **Nota:** La tabla *"Herramientas a utilizar (N° / HERRAMIENTA / CANTIDAD)"* al final de la página 7 aparece vacía en el PDF original. Las herramientas siguientes son las citadas explícitamente en la Introducción y en las Secciones 1 a 7 de la guía (siempre sustituibles por herramientas equivalentes en entornos controlados):

| Categoría | Herramientas mencionadas en el PDF |
| --- | --- |
| **Diagramación y presentación** | Draw.io, Lucidchart, Visio, PowerPoint, Canva |
| **Simulación y topologías de red** | Cisco Packet Tracer, GNS3, EVE-NG *(y Draw.io para diagramas)* |
| **Laboratorios web controlados** | OWASP Juice Shop, DVWA, WebGoat |
| **Análisis y revisión de seguridad web** | OWASP ZAP, Burp Suite Community, herramientas del navegador, listas de verificación manuales |
| **Gestión de bases de datos** | MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin |
| **Análisis de tráfico de red** | Wireshark, herramientas internas del simulador, registros de sistema |
| **Auditoría, monitoreo y logs** | Wazuh, registros del sistema operativo, eventos del servidor web, logs de base de datos |
| **Entorno de pruebas académicas** | Kali Linux *(mencionado en la Introducción)* |

---

## Criterios de Evaluación y Entregables

> **Nota sobre criterios de evaluación:** El PDF no incluye una rúbrica numérica ni ponderación porcentual. Los criterios de cumplimiento se expresan en los apartados **Orientaciones generales**, **Principales resultados**, **Conclusiones** y **Observaciones** de la guía.

### Criterios de Desempeño y Logro Esperados

1. **Dominio conceptual y normativo:** Describir conceptos, objetivos, modelos, estándares y componentes de seguridad informática aplicables a una organización.
2. **Seguridad web:** Aplicar principios de diseño seguro en sistemas web (autenticación, autorización, gestión de sesiones, exposición de datos y protección de APIs).
3. **Seguridad en bases de datos:** Evaluar amenazas y riesgos, proponiendo control de acceso, gestión de privilegios, prevención de inyección SQL, respaldo, recuperación, auditoría, cifrado y hardening.
4. **Seguridad en redes LAN e inalámbricas:** Diseñar soluciones considerando segmentación, control de acceso, monitoreo, cifrado inalámbrico, protección de servicios y buenas prácticas de configuración.
5. **Integración y rigor documental:** Integrar todos los componentes en una propuesta coherente respaldada por matrices, diagramas, capturas, análisis técnico, conclusiones, evidencias, citas recientes (<= 5 años), formato UEA y Norma APA 7ma. Edición.
6. **Responsabilidad ética y legal:** Mantener toda experimentación dentro de escenarios controlados, propios, simulados o autorizados.

### Entregables Finales (Semana 16 - Aula Virtual Moodle)

1. **Informe Final de la Práctica #01** en el formato institucional de la UEA (con Introducción, Desarrollo, Resultados, Conclusiones, Bibliografía APA 7ma. Edición y Anexos).
2. **Video o exposición virtual de 10 a 15 minutos**, compartido mediante enlace con permisos de acceso habilitados dentro de los anexos del informe.
3. **Paquete de evidencias técnicas en anexos:** diagramas (inicial y final), tablas de activos y controles, matriz de riesgos, capturas de herramientas web y de tráfico/logs, y evidencias de simuladores de red y bases de datos.

---

## Metodología de Entregas Incrementales

El desarrollo de la guía se organiza dentro de [entregas/](entregas/README.md) en **4 entregas parciales e incrementales** alineadas con los cuatro bloques de la Guía de Prácticas #01:

| Entrega | Carpeta | Secciones cubiertas | Estado |
| --- | --- | --- | --- |
| **Entrega 01** | [entrega-01-fundamentos-y-riesgos](entregas/entrega-01-fundamentos-y-riesgos/README.md) | Secciones **1, 2 y 3** | Pendiente |
| **Entrega 02** | [entrega-02-seguridad-web](entregas/entrega-02-seguridad-web/README.md) | Acumulado anterior + Sección **4** | Pendiente |
| **Entrega 03** | [entrega-03-seguridad-bases-datos](entregas/entrega-03-seguridad-bases-datos/README.md) | Acumulado anterior + Sección **5** | Pendiente |
| **Entrega 04** | [entrega-04-redes-y-propuesta-final](entregas/entrega-04-redes-y-propuesta-final/README.md) | Acumulado anterior + Secciones **6, 7, 8 y 9** | Pendiente |

Cada carpeta de entrega contiene cuatro subcarpetas registradas con `.gitkeep`: `documento/` (informe de avance en formato UEA), `presentacion/` (diapositivas de apoyo), `guion-video/` (guion cronometrado) y `evidencias/` (diagramas, matrices, scripts y capturas).

---

## Hoja de Ruta del Proyecto

| Fase | Alcance según la Guía | Entrega asociada | Estado |
| --- | --- | --- | --- |
| **Fase 0 — Análisis, planificación y estructura** | Guardar la guía oficial, analizar requisitos, restricciones, secciones, herramientas y estructurar las 4 entregas incrementales. | Repositorio base y [entregas/](entregas/README.md) | Completado |
| **Fase 1 — Definición de la organización (Sección 1)** | Definir la empresa real o ficticia, caracterizar su contexto, identificar/clasificar activos (CID) y crear diagrama general del entorno. | Entrega 01 | **Pendiente (bloqueado hasta definir empresa)** |
| **Fase 2 — Fundamentos, estándares y riesgos (Secciones 2 y 3)** | Aplicar principios y estándares (ISO 27001/27002, NIST), definir controles físicos/lógicos, perfilar atacantes y construir la matriz de riesgos priorizada. | Entrega 01 | Pendiente |
| **Fase 3 — Seguridad en sistemas web (Sección 4)** | Definir aplicación y arquitectura web, superficie de ataque, análisis OWASP, revisión en entorno controlado (ZAP/Burp/navegador) y controles de desarrollo seguro. | Entrega 02 | Pendiente |
| **Fase 4 — Seguridad en bases de datos (Sección 5)** | Modelar BD, control de acceso por mínimo privilegio, controles básicos en SGBD, análisis preventivo de SQLi y controles avanzados. | Entrega 03 | Pendiente |
| **Fase 5 — Seguridad en redes LAN e inalámbricas (Sección 6)** | Diseñar/simular topología LAN (Packet Tracer/GNS3/EVE-NG/Draw.io), controles LAN, red inalámbrica segura (WPA2/WPA3) y comparativa insegura vs. segura. | Entrega 04 | Pendiente |
| **Fase 6 — Análisis de tráfico y monitoreo (Sección 7)** | Capturar/analizar tráfico básico (ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP) en Wireshark/simulador y revisar logs (p. ej. Wazuh/SO/web/BD). | Entrega 04 | Pendiente |
| **Fase 7 — Propuesta integral de seguridad (Sección 8)** | Integrar controles, políticas, monitoreo, respaldo/recuperación, plan básico de incidentes, diagrama final y justificación por principios. | Entrega 04 | Pendiente |
| **Fase 8 — Informe UEA, anexos y video (Sección 9)** | Redactar informe final en formato UEA (APA 7ma. Ed.), compilar anexos, grabar video de 10–15 min y entregar en Moodle (Semana 16). | Entrega 04 | Pendiente |

---

## Estructura Actual del Repositorio

```text
2627-SI-Rodriguez-Lucia/
├── README.md
├── guia/
│   └── Guia_Practicas_01_Seguridad_Informatica.pdf
└── entregas/
    ├── README.md
    ├── entrega-01-fundamentos-y-riesgos/
    │   ├── README.md
    │   ├── documento/.gitkeep
    │   ├── evidencias/.gitkeep
    │   ├── guion-video/.gitkeep
    │   └── presentacion/.gitkeep
    ├── entrega-02-seguridad-web/
    │   ├── README.md
    │   ├── documento/.gitkeep
    │   ├── evidencias/.gitkeep
    │   ├── guion-video/.gitkeep
    │   └── presentacion/.gitkeep
    ├── entrega-03-seguridad-bases-datos/
    │   ├── README.md
    │   ├── documento/.gitkeep
    │   ├── evidencias/.gitkeep
    │   ├── guion-video/.gitkeep
    │   └── presentacion/.gitkeep
    └── entrega-04-redes-y-propuesta-final/
        ├── README.md
        ├── documento/.gitkeep
        ├── evidencias/.gitkeep
        ├── guion-video/.gitkeep
        └── presentacion/.gitkeep
```
