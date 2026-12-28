# Sección 3 — Gestión del Riesgo, Amenazas, Vulnerabilidades y Priorización

- **Proyecto:** Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`) 🟢
- **Institución:** Universidad Estatal Amazónica (UEA) 🟢
- **Organización analizada:** **AMAZONTECH S.A.S.** (**AMAZONTECH**), completamente ficticia (28 empleados, 7 áreas, 3 perfiles de TI, 180 clientes digitales activos, 25 activos `ACT-01` a `ACT-25`). 🟣
- **Alcance:** Exclusivamente **Sección 3 (numerales 3.1, 3.2, 3.3 y 3.4)** de la [Guía de Prácticas #01](../../../guia/Guia_Practicas_01_Seguridad_Informatica.pdf). 🟢
- **Advertencia ética y académica:** Todos los riesgos son **escenarios hipotéticos** evaluados documentalmente; **no representan incidentes reales** ni se ejecutaron pruebas, escaneos o ataques contra sistemas. Sin direcciones IP reales, contraseñas, tokens ni datos personales. 🟢
- **Convención de etiquetas:** 🟢 Público verificado · 🟣 Dato ficticio generado · 🟢🟣 Dato mixto · ⚪ Juicio del analista.

---

## 3.1. Identificación de Amenazas Internas y Externas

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

## 3.2. Caracterización de Perfiles de Atacantes (Conceptual)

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

## 3.3. Metodología de Evaluación de Riesgos (Matriz 5 × 5)

Se aplica una evaluación cuantitativa-cualitativa basada en la fórmula: **`NR = Probabilidad × Impacto`** (rango de **1 a 25**) 🟢⚪:

### Escala de Probabilidad (`P`)
| Valor | Nivel | Criterio concreto para AMAZONTECH |
| :-: | :---: | --- |
| **1** | **Muy baja** | Evento excepcional; requeriría condiciones poco probables o cuenta con controles sólidos o alta fiabilidad del proveedor. |
| **2** | **Baja** | Poco frecuente; podría ocurrir de forma ocasional en un horizonte de varios años dadas las condiciones actuales. |
| **3** | **Media** | Plausible dentro del año operativo; existen vulnerabilidades conocidas sin control formalizado en la PYME. |
| **4** | **Alta** | Frecuente o muy plausible en pocos meses; ausencia de controles esenciales en activos expuestos o críticos. |
| **5** | **Muy alta** | Casi seguro que se materialice en el corto plazo; vector masivo habitual sin barreras preventivas básicas (p. ej., correo sin MFA). |

### Escala de Impacto (`I`)
| Valor | Nivel | Criterio concreto para AMAZONTECH |
| :-: | :---: | --- |
| **1** | **Insignificante** | Efecto mínimo o imperceptible en la operación, sin fuga ni pérdida de datos relevantes. |
| **2** | **Menor** | Afectación acotada a un equipo o servicio secundario; reproceso leve, reversible en pocas horas. |
| **3** | **Moderado** | Interrupción parcial de un área o inconsistencias operativas que toman hasta un día en resolverse. |
| **4** | **Grave** | Impacto económico, reputacional o de privacidad relevante; caída de servicio principal o afectación a múltiples áreas/clientes. |
| **5** | **Muy grave** | Parálisis crítica del negocio, pérdida irreversible de datos maestros, fuga masiva de información sensible o consecuencias legales severas. |

### Rangos de Clasificación (`NR = P × I`)
- **16 a 25 — 🔴 Crítico:** atención inmediata y contención prioritaria.
- **10 a 15 — 🟠 Alto:** tratamiento prioritario a corto o mediano plazo.
- **5 a 9 — 🟡 Moderado:** controles preventivos, correctivos o de monitoreo planificados.
- **1 a 4 — 🟢 Bajo:** seguimiento periódico, aceptación documentada o transferencia menor.

### Estrategias de Tratamiento
- **Mitigar:** aplicar controles técnicos, físicos u organizativos para reducir probabilidad y/o impacto.
- **Transferir:** trasladar parte de las consecuencias económicas o de servicio mediante acuerdos SLA contractuales o pólizas.
- **Evitar:** eliminar la actividad o práctica riesgosa (p. ej., prohibir conectar equipos de clientes en reparación a la LAN).
- **Aceptar:** asumir formalmente un riesgo bajo cuando el costo de mitigación adicional supera su beneficio, manteniendo vigilancia.

---

## 3.4. Resumen de Resultados de la Matriz de Riesgos (30 Riesgos: `R-01` a `R-30`)

La matriz completa de **16 columnas** se encuentra en [evidencias/04_tablas_controles_y_matriz_riesgos.md](../evidencias/04_tablas_controles_y_matriz_riesgos.md) y en formato editable Excel ([evidencias/matriz_riesgos_amazontech.xlsx](../evidencias/matriz_riesgos_amazontech.xlsx)).

| Clasificación | Rango `NR` | Riesgos iniciales | % | Riesgos residuales estimados | % |
| :---: | :-: | :-: | :-: | :-: | :-: |
| 🔴 **Crítico** | 16 – 25 | **6** | 20.0 % | **0** | 0.0 % |
| 🟠 **Alto** | 10 – 15 | **14** | 46.7 % | **0** | 0.0 % |
| 🟡 **Moderado** | 5 – 9 | **8** | 26.7 % | **9** | 30.0 % |
| 🟢 **Bajo** | 1 – 4 | **2** | 6.7 % | **21** | 70.0 % |
| **Total** | **1 – 25** | **30** | **100 %** | **30** | **100 %** |

---

## 3.5. Mapa de Calor 5 × 5 (Tabla Equivalente en Markdown)

![Mapa de Calor de Riesgos 5x5](../evidencias/06_mapa_calor_riesgos.png)

| Probabilidad ↓ \ Impacto → | **1 — Insignificante** | **2 — Menor** | **3 — Moderado** | **4 — Grave** | **5 — Muy grave** |
| --- | :---: | :---: | :---: | :---: | :---: |
| **5 — Muy alta** | 🟡 **5** (Moderado)<br>— | 🟠 **10** (Alto)<br>— | 🟠 **15** (Alto)<br>— | 🔴 **20** (Crítico)<br>R-04 | 🔴 **25** (Crítico)<br>— |
| **4 — Alta** | 🟢 **4** (Bajo)<br>— | 🟡 **8** (Moderado)<br>— | 🟠 **12** (Alto)<br>R-10, R-11, R-18 | 🔴 **16** (Crítico)<br>R-03, R-05, R-07 | 🔴 **20** (Crítico)<br>R-01, R-02 |
| **3 — Media** | 🟢 **3** (Bajo)<br>— | 🟡 **6** (Moderado)<br>R-25, R-26 | 🟡 **9** (Moderado)<br>R-21, R-22, R-23, R-24 | 🟠 **12** (Alto)<br>R-12, R-13, R-14, R-15, R-16, R-20 | 🟠 **15** (Alto)<br>R-06, R-08, R-09, R-19 |
| **2 — Baja** | 🟢 **2** (Bajo)<br>— | 🟢 **4** (Bajo)<br>R-28 | 🟡 **6** (Moderado)<br>R-27 | 🟡 **8** (Moderado)<br>R-30 | 🟠 **10** (Alto)<br>R-17 |
| **1 — Muy baja** | 🟢 **1** (Bajo)<br>— | 🟢 **2** (Bajo)<br>— | 🟢 **3** (Bajo)<br>— | 🟢 **4** (Bajo)<br>R-29 | 🟡 **5** (Moderado)<br>— |

---

## 3.6. Priorización de Riesgos y Riesgo Prioritario para el Video

### Ordenamiento por prioridad (mayor a menor nivel de riesgo) ⚪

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

### ★ Riesgo Prioritario Seleccionado para el Video Explicativo

- **Riesgo seleccionado:** **`R-01` — Ransomware sobre la base de datos principal `DB_AMAZONTECH` (`ACT-06`)**
- **Valoración inicial:** **Probabilidad = 4 (Alta) × Impacto = 5 (Muy grave) = `NR 20` (Crítico)**
- **Justificación de selección:**
  1. Alcanza el **nivel máximo observado (`20/25`)** junto con `R-02` y `R-04`, pero impacta directamente el activo **más crítico (`ACT-06`, CID 9/9)** y tiene impacto **5 (Muy grave)**.
  2. Permite ilustrar en el video cómo se conectan la **Sección 1** (activo crítico `DB_AMAZONTECH` y falta de DMZ/segmentación), la **Sección 2** (controles ISO 27002 `8.13`, CIS IG1 `11.1–11.4` y NIST `PR.DS-11`) y la **Sección 3** (riesgo inicial `20 Crítico` → riesgo residual `8 Moderado` mediante respaldos 3-2-1 inmutables, EDR y segmentación).
  3. Tiene alto valor pedagógico para una PYME con 3 perfiles de TI porque demuestra que la prevención y la recuperación verificable superan cualquier improvisación ante incidentes.

### Criterios de atención inmediata vs. planificada
- **Atención inmediata (0–30 días):** los **6 riesgos críticos** (salvo remediaciones estructurales de red que arrancan de inmediato y cierran en 1–3 meses como `R-05` y `R-07`) y los controles rápidos de alto impacto (`R-06`, `R-11`, `R-12`, `R-13`, `R-14`, `R-18`, `R-22`).
- **Plan de tratamiento completo (3 horizontes, riesgo residual y presupuesto académico):** ver [evidencias/07_plan_tratamiento_riesgos.md](../evidencias/07_plan_tratamiento_riesgos.md).
