---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  section { font-family: Arial, sans-serif; color: #142C45; background: #F5F8FC; padding: 45px 62px; font-size: 30px; }
  h1 { color: #123456; font-size: 43px; }
  h2 { color: #087D82; font-size: 29px; }
  strong { color: #123456; }
  footer { color: #536879; font-size: 15px; }
---

# Fundamentos de seguridad y gestión de riesgos

## AMAZONTECH S.A.S.

Universidad Estatal Amazónica

Seguridad Informática · UEA-L-UFPTI-015

Práctica experimental · Entrega 01

Lucía Rodríguez · Modalidad individual

Caso ficticio · Diciembre de 2026

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->

---

# AMAZONTECH: entorno organizacional

## Una pequeña empresa tecnológica y comercial ficticia en Puyo, Pastaza.

- 28 empleados
- 7 áreas funcionales
- 3 perfiles de TI
- 180 clientes digitales activos
- Comercialización de tecnología y soporte técnico.
- Portal comercial, inventario y facturación, mesa de ayuda y base de datos.

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->

---

# 25 activos clasificados por criticidad

## Clasificación CID: confidencialidad, integridad y disponibilidad.

- Crítico: 11 (44 %)
- Alto: 9 (36 %)
- Medio: 4 (16 %)
- Bajo: 1 (4 %)
- Cada dimensión se valora de 1 a 3. Total = C + I + D.
- ACT-06: base de datos principal, CID 9/9.

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->

---

# Arquitectura tecnológica inicial

## Modelo académico ficticio: usuarios, conectividad, sistemas y controles.

<!-- _class: lead -->
![w:760](../evidencias/diagrama_infraestructura_amazontech.png)

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->

---

# Fundamentos y estándares aplicados

## Ocho fundamentos orientan la selección de controles.

- Confidencialidad, integridad, disponibilidad.
- Autenticación, autorización, trazabilidad, no repudio y continuidad.
- ISO/IEC 27001:2022: gestión de seguridad.
- ISO/IEC 27002:2022: controles de seguridad.
- NIST CSF 2.0: gestión del riesgo.
- CIS Controls v8 IG1: salvaguardas esenciales.

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->

---

# Controles que deben fortalecerse

## Medidas propuestas; no implementadas ni verificadas mediante pruebas.

- Accesos: MFA, cuentas individuales y permisos por rol.
- Recuperación: respaldos 3-2-1 y pruebas de restauración.
- Infraestructura: segmentación, actualización, EDR y cifrado.
- Personas: capacitación y control de acceso físico.
- Monitoreo: registros de eventos y respuesta a incidentes.

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->

---

# 30 riesgos: 20 con prioridad alta o crítica

## Matriz de probabilidad e impacto de 1 a 5. Nivel = P × I.

![bg right:55% contain](../evidencias/06_mapa_calor_riesgos.png)

- Crítico: 6
- Alto: 14
- Moderado: 8
- Bajo: 2

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->

---

# R-01: ransomware en la base de datos

## Riesgo prioritario sobre ACT-06, la base de datos principal.

- Inicial: 4 × 5 = 20 (crítico).
- Vulnerabilidad: ausencia de copia aislada/inmutable verificada, pruebas de restauración y segmentación.
- Impacto: paralización de ventas, inventario y facturación.
- Mitigación: respaldo 3-2-1, EDR y segmentación.
- Residual estimado: 2 × 4 = 8 (moderado).
- Indicador: respaldos diarios exitosos y prueba de restauración validada.

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->

---

# Plan de tratamiento en seis meses

## Presupuesto académico estimado: USD 6.800, no corresponde a gastos reales.

- 0–30 días: USD 1.750. MFA, respaldos y protección básica.
- 1–3 meses: USD 3.700. Segmentación, roles y fortalecimiento de sistemas.
- 3–6 meses: USD 1.350. Monitoreo, documentación y continuidad.
- Resultado residual estimado: 0 críticos, 0 altos, 9 moderados y 21 bajos.

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->

---

# Conclusiones y próximas acciones

## La prioridad es proteger la operación y recuperar información de manera verificable.

- El inventario permite enfocar recursos en activos críticos.
- Los estándares sustentan controles proporcionales al tamaño de la empresa.
- El riesgo R-01 requiere respaldos aislados y pruebas de recuperación.
- El riesgo residual exige seguimiento y reevaluación.
- La práctica fue documental; no se efectuaron escaneos ni ataques.

<!-- _footer: "Caso académico ficticio | Entrega 01 · AMAZONTECH" -->
