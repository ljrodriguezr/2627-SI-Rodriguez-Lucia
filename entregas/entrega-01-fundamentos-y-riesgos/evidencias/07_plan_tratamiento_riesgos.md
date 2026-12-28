# Plan de Tratamiento de Riesgos — AMAZONTECH (Entrega 01)

> [!IMPORTANT]
> **Todos los costos en dólares (USD), plazos y valores de riesgo residual son estimaciones académicas referenciales**, elaboradas para una pequeña empresa ficticia de 28 empleados y 3 perfiles de TI. **No representan gastos reales, presupuestos aprobados ni cotizaciones comerciales.**

- **Proyecto:** Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`) 🟢
- **Organización:** **AMAZONTECH S.A.S.** (**AMAZONTECH**), completamente ficticia 🟣
- **Referencia:** Matriz de 30 riesgos (`R-01` a `R-30`) en [04_tablas_controles_y_matriz_riesgos.md](04_tablas_controles_y_matriz_riesgos.md) y [../documento/SECCION_03_GESTION_DE_RIESGOS.md](../documento/SECCION_03_GESTION_DE_RIESGOS.md).
- **Origen de estimaciones:** **⚪ Juicio del analista** aplicado sobre datos ficticios **🟣**.

---

## 1. Resumen Presupuestario Académico y Reducción de Riesgo

| Horizonte temporal | Enfoque principal | Costo estimado (USD)* | % del total |
| --- | --- | :-: | :-: |
| **Corto plazo (0 a 30 días)** | Contención inmediata (*quick wins*): MFA, respaldos inmutables, contraseñas únicas, TLS/cifrado portátiles, política taller y antimalware básico. | **$1,750** | 25.7 % |
| **Mediano plazo (1 a 3 meses)** | Controles estructurales: VLANs/ACLs/DMZ lógica, *hardening*, UPS, revisión OWASP/BD, roles RBAC y protección física. | **$3,700** | 54.4 % |
| **Largo plazo (3 a 6 meses)** | Madurez y sostenibilidad: SIEM/logs ligero (Wazuh), SLA ISP/nube, gestión básica de móviles, documentación y simulacro anual. | **$1,350** | 19.9 % |
| **Total estimado (6 meses)** | **Programa integral PYME (priorizando herramientas nativas y software libre)** | **$6,800** | **100 %** |

### Evolución del perfil de riesgo (Inicial vs. Residual estimado) ⚪
| Nivel de riesgo | Inicial (sin plan) | Residual estimado (tras 6 meses) | Variación |
| :---: | :-: | :-: | :-: |
| 🔴 **Crítico (16–25)** | **6** | **0** | −6 (100 % mitigados fuera de nivel crítico) |
| 🟠 **Alto (10–15)** | **14** | **0** | −14 (100 % reducidos a Moderado o Bajo) |
| 🟡 **Moderado (5–9)** | **8** | **9** | Monitoreo continuo y control formal |
| 🟢 **Bajo (1–4)** | **2** | **21** | Riesgos residuales asumibles / gestionados |

---

## 2. Horizonte 1 — Corto Plazo (0 a 30 días) · *$1,750 USD est.*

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

## 3. Horizonte 2 — Mediano Plazo (1 a 3 meses) · *$3,700 USD est.*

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

## 4. Horizonte 3 — Largo Plazo (3 a 6 meses) · *$1,350 USD est.*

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

## 5. Revisión de Priorización Respecto a la Sección 2 ⚪

Tal como se estableció en el numeral 2.5 de [../documento/SECCION_02_FUNDAMENTOS_SEGURIDAD.md](../documento/SECCION_02_FUNDAMENTOS_SEGURIDAD.md), al integrar la matriz de riesgos de la Sección 3 se **confirma y afina** la prioridad:
- **`M-04` (MFA y contraseñas)** y **`M-03` (respaldos inmutables y probados)** se confirman en **Oleada 1 (0–30 días)** por cubrir directamente `R-01` (NR 20), `R-02` (NR 20), `R-04` (NR 20), `R-03` (NR 16) y `R-06` (NR 15).
- La política de **evitar** la conexión de equipos de clientes en reparación a la LAN corporativa (`R-22`, `ACT-03`) asciende a **corto plazo (0–30 días)** por su bajo costo (`$50` est.) y eliminación inmediata de un vector de contagio.
- La **segmentación VLAN/DMZ (`M-06`)**, el ***hardening* (`M-11`)** y la **protección eléctrica UPS (`M-02`)** se mantienen en **mediano plazo (1–3 meses)** debido al esfuerzo de planificación compatible con los 3 perfiles de TI.
- El **monitoreo centralizado SIEM (`M-10`)**, el **MDM básico (`M-12`)** y los **acuerdos SLA (`R-21`, `R-29`)** se consolidan en **largo plazo (3–6 meses)**.
