# Diagrama General del Entorno Tecnológico Inicial — AMAZONTECH (Sección 1.5)

> [!WARNING]
> **Modelo académico de una organización ficticia. No representa la infraestructura real de ninguna empresa.**

- **Proyecto:** Guía de Prácticas #01 — Seguridad Informática (`UEA-L-UFPTI-015`) 🟢
- **Organización:** **AMAZONTECH S.A.S.** (**AMAZONTECH**), completamente ficticia 🟣
- **Alcance:** Numeral **1.5** — Diagrama general del entorno tecnológico inicial (sin diseño de red final ni controles avanzados de Secciones 2–8). 🟢
- **Coherencia verificada:** **25 activos** (`ACT-01` a `ACT-25`) · **28 empleados** · **7 áreas funcionales** · **3 perfiles de TI** · **180 clientes digitales activos** · **28 estaciones/portátiles** (`14 + 8 + 6`) + **8 dispositivos móviles** (`3 + 5`). 🟣
- **Origen de los datos de infraestructura:** **🟣 Dato ficticio generado** (sin contraseñas, tokens, datos personales ni direcciones IP reales).
- **Archivos complementarios en esta misma carpeta:**
  - Versión editable Draw.io: [diagrama_infraestructura_amazontech.drawio](diagrama_infraestructura_amazontech.drawio)
  - Versión visual PNG: [diagrama_infraestructura_amazontech.png](diagrama_infraestructura_amazontech.png)

---

## 1. Diagrama General del Entorno Tecnológico (Mermaid) 🟣

```mermaid
flowchart TB
    WARN["⚠️ Modelo académico de una organización ficticia. No representa la infraestructura real de ninguna empresa. (🟣 Datos ficticios generados)"]

    subgraph EXT["🌐 Exterior y Usuarios Externos (🟣)"]
        CLI["👥 180 Clientes Digitales Activos<br/>Catálogo, pedidos y garantías"]
        VIS["👤 Visitantes y Proveedores<br/>Solo lectura pública / correo"]
    end

    subgraph PER["🛡️ Conectividad Externa y Perímetro (🟣)"]
        INET["Conexión a Internet Empresarial<br/>(Enlace único simulado, sin IP real)"]
        RTR["Router Principal / Firewall Lógico<br/><b>ACT-18</b> · Crítico (8)<br/>[✓ NAT/filtrado básico]<br/>[! Sin IDS/IPS ni DMZ]"]
    end

    subgraph CLOUD["☁️ Servicios en la Nube (🟣)"]
        CMAIL["Correo Corporativo y Suite Ofimática<br/><b>ACT-24</b> · Alto (7)<br/>[! Pendiente: MFA y DLP]"]
        CBKP["Almacenamiento y Respaldo Externo<br/><b>ACT-25</b> · Crítico (9)<br/>[✓ Copias periódicas básicas]<br/>[! Sin pruebas de restauración]"]
    end

    subgraph NET["🔌 Núcleo de Red Interna — LAN y Wi-Fi (🟣)"]
        SW["Switch Principal Administrable y Cableado LAN<br/><b>ACT-19</b> · Alto (6)<br/>[! Pendiente: VLANs/ACLs estrictas y Port-Security]"]
        WCORP["Puntos de Acceso — Red Wi-Fi Corporativa<br/><b>ACT-20</b> · Alto (6)<br/>[✓ Acceso con clave]<br/>[! Pendiente: WPA3/802.1X]"]
        WGUEST["Red Wi-Fi de Invitados<br/><b>ACT-21</b> · Bajo (3)<br/>[✓ Aislamiento lógico básico]"]
    end

    subgraph SRV["🖥️ Zona de Servidores, Aplicaciones, Autenticación y Datos (🟣)"]
        subgraph SRVAPP["ACT-04 · Servidor de Aplicaciones Web e Internas · Crítico (8)"]
            WEB["Portal Web Comercial<br/><b>ACT-08</b> · Alto (7)"]
            ADM["Panel Administrativo Web<br/><b>ACT-09</b> · Crítico (8)"]
            ERP["ERP, Inventario y Facturación<br/><b>ACT-10</b> · Crítico (8)"]
            HDK["Mesa de Ayuda (Tickets)<br/><b>ACT-11</b> · Alto (6)"]
        end

        subgraph SRVDB["ACT-05 · Servidor de BD y Archivos Internos · Crítico (9)"]
            DB1[("BD Principal DB_AMAZONTECH<br/><b>ACT-06</b> · Crítico (9)")]
            DB2[("BD Tickets y Garantías<br/><b>ACT-07</b> · Alto (6)")]
        end

        subgraph AUTH["Sistemas de Autenticación [! Pendiente: MFA y RBAC formal]"]
            AUTH1["Auth Centralizada Interna (28 emp.)<br/><b>ACT-12</b> · Crítico (9)<br/>[✓ Usuario/clave básico]"]
            AUTH2["Auth y Sesiones Portal Web (180 cli.)<br/><b>ACT-13</b> · Crítico (8)<br/>[✓ Usuario/clave básico]"]
        end

        subgraph INFO["Información Sensible [! Pendiente: cifrado en reposo y auditoría]"]
            INF1["Datos 180 Clientes<br/><b>ACT-14</b> · Crítico (8)"]
            INF2["Expedientes / Nómina 28 emp.<br/><b>ACT-15</b> · Alto (7)"]
            INF3["Finanzas y Facturación<br/><b>ACT-16</b> · Crítico (8)"]
            INF4["Doc. Técnica y Configs<br/><b>ACT-17</b> · Medio (5)"]
        end
    end

    subgraph AREAS["🏢 Siete Áreas Departamentales — 28 Empleados (🟣)"]
        GG["Gerencia General (2)<br/>2 portátiles · <b>ACT-02</b>"]
        AF["Administración y Finanzas (4)<br/>4 escritorios · <b>ACT-01</b>"]
        TH["Talento Humano (2)<br/>2 escritorios · <b>ACT-01</b>"]
        VC["Ventas y Atención al Cliente (6)<br/>5 escritorios <b>ACT-01</b> · 1 portátil <b>ACT-02</b>"]
        ST["Soporte Técnico y Operaciones (7)<br/>3 portátiles <b>ACT-02</b> · 4 est. taller <b>ACT-03</b>"]
        LI["Logística e Inventario (4)<br/>2 escritorios <b>ACT-01</b> · 2 est. bodega <b>ACT-03</b>"]
        TI["Tecnologías de la Información — TI (3)<br/>Coord. TI/Seg. · Admin Sist./Redes · Soporte<br/>1 escritorio <b>ACT-01</b> · 2 portátiles <b>ACT-02</b>"]
    end

    subgraph MOB["📱 Dispositivos Móviles Corporativos (🟣)"]
        TAB["3 Tablets Bodega / Taller<br/><b>ACT-22</b> · Medio (5)<br/>[! Sin MDM]"]
        PHN["5 Teléfonos Corporativos<br/><b>ACT-23</b> · Medio (5)<br/>[! Sin cifrado/MDM verificado]"]
    end

    %% Conexiones principales
    CLI -. "HTTPS previsto / Solicitudes" .-> INET
    VIS -. "Navegación pública" .-> INET
    INET --- RTR
    RTR -. "Tráfico saliente nube" .-> CMAIL
    RTR -. "Copias de respaldo" .-> CBKP
    RTR --- SW

    SW --- WCORP
    SW --- WGUEST
    SW --- SRVAPP
    SW --- SRVDB
    SW --- AUTH
    SW --- GG
    SW --- AF
    SW --- TH
    SW --- VC
    SW --- ST
    SW --- LI
    SW --- TI

    WCORP -. "Wi-Fi corp." .-> TAB
    WCORP -. "Wi-Fi corp." .-> PHN
    WCORP -. "Wi-Fi corp. (portátiles)" .-> TI
    WGUEST -. "Acceso invitados (aislado)" .-> VIS

    SRVAPP --- SRVDB
    SRVAPP --- AUTH
    SRVDB --- INFO
    SRVDB -. "Respaldo periódico" .-> CBKP

    classDef warn fill:#fff3cd,stroke:#b45309,color:#7c2d12,stroke-width:2px;
    classDef crit fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d,stroke-width:2px;
    classDef high fill:#ffedd5,stroke:#c2410c,color:#7c2d1d,stroke-width:1.5px;
    classDef med fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e,stroke-width:1.5px;
    classDef low fill:#dcfce7,stroke:#15803d,color:#14532d,stroke-width:1.5px;
    classDef area fill:#f8fafc,stroke:#475569,color:#0f172a,stroke-width:1.2px;

    class WARN warn;
    class RTR,CBKP,ADM,ERP,DB1,AUTH1,AUTH2,INF1,INF3 crit;
    class CMAIL,SW,WCORP,WEB,HDK,DB2,INF2 high;
    class INF4,TAB,PHN med;
    class WGUEST low;
    class GG,AF,TH,VC,ST,LI,TI,CLI,VIS,INET area;
```

### Leyenda del Diagrama 🟢🟣

- **Criticidad CID (según [02_inventario_y_clasificacion_activos_cid.md](02_inventario_y_clasificacion_activos_cid.md)):**
  - **Rojo (`Crítico`, 8–9):** `ACT-04`, `ACT-05`, `ACT-06`, `ACT-09`, `ACT-10`, `ACT-12`, `ACT-13`, `ACT-14`, `ACT-16`, `ACT-18`, `ACT-25`.
  - **Naranja (`Alto`, 6–7):** `ACT-01`, `ACT-02`, `ACT-07`, `ACT-08`, `ACT-11`, `ACT-15`, `ACT-19`, `ACT-20`, `ACT-24`.
  - **Azul claro (`Medio`, 4–5):** `ACT-03`, `ACT-17`, `ACT-22`, `ACT-23`.
  - **Verde (`Bajo`, 3):** `ACT-21`.
- **Estado de controles:** `[✓]` Control básico existente en el escenario inicial · `[!]` Control todavía no implementado (pendiente para Secciones 2–8).
- **Tipos de línea:** Línea continua (`---`) = conectividad LAN cableada o enlace lógico interno · Línea discontinua (`-. .->`) = tráfico externo, Wi-Fi o respaldo.

---

## 2. Mapeo Completo de los 25 Activos en el Diagrama 🟣

| Categoría | Identificadores | Ubicación lógica en el diagrama |
| --- | --- | --- |
| Equipos informáticos | `ACT-01`, `ACT-02`, `ACT-03` | Distribuidos en las 7 áreas departamentales (`14 + 8 + 6 = 28` puestos para `28` empleados). |
| Servidores | `ACT-04`, `ACT-05` | Zona de Servidores, Aplicaciones y Datos (sede única). |
| Bases de datos | `ACT-06`, `ACT-07` | Alojadas en el servidor `ACT-05`. |
| Aplicaciones web | `ACT-08`, `ACT-09`, `ACT-10`, `ACT-11` | Alojadas en el servidor `ACT-04`. |
| Sistemas de autenticación | `ACT-12`, `ACT-13` | Bloque de Sistemas de Autenticación vinculado a usuarios y aplicaciones. |
| Información sensible | `ACT-14`, `ACT-15`, `ACT-16`, `ACT-17` | Repositorios lógicos asociados a `ACT-05` / `ACT-06` y gestión de TI. |
| Redes LAN y Wi-Fi | `ACT-18`, `ACT-19`, `ACT-20`, `ACT-21` | Perímetro (`ACT-18`) y Núcleo de Red Interna (`ACT-19` a `ACT-21`). |
| Dispositivos móviles | `ACT-22`, `ACT-23` | Zona de Dispositivos Móviles conectados mediante Wi-Fi corporativa (`ACT-20`). |
| Servicios en la nube | `ACT-24`, `ACT-25` | Zona de Servicios en la Nube accesibles a través del router/firewall (`ACT-18`). |

---

## 3. Estado de Controles de Seguridad en el Escenario Inicial 🟣⚪

### Controles existentes (básicos)
1. **Filtrado perimetral básico y NAT** en el router principal (`ACT-18`). 🟣
2. **Aislamiento lógico básico** de la red Wi-Fi de invitados (`ACT-21`) respecto de la red corporativa. 🟣
3. **Autenticación básica por usuario y contraseña** en el directorio interno (`ACT-12`) y en el portal web (`ACT-13`). 🟣
4. **Copias de seguridad periódicas** hacia almacenamiento externo en la nube (`ACT-25`). 🟣
5. **Control de acceso físico elemental** (cerradura estándar en el espacio donde se ubican los servidores `ACT-04` y `ACT-05`). 🟣

### Controles todavía no implementados (brechas iniciales)
1. **Segmentación interna avanzada:** VLANs funcionales diferenciadas, ACLs internas estrictas y seguridad de puertos (`port-security`) en el switch principal (`ACT-19`). ⚪
2. **Zona desmilitarizada (DMZ):** separación física o lógica dedicada para el servidor de aplicaciones expuesto (`ACT-04`) respecto de la base de datos (`ACT-05`) y la LAN de usuarios. ⚪
3. **Autenticación multifactor (MFA):** aún no habilitada para los 3 perfiles privilegiados de TI, el panel administrativo (`ACT-09`), el correo en la nube (`ACT-24`) ni los respaldos (`ACT-25`). ⚪
4. **Cifrado y endurecimiento (*hardening*):** cifrado en reposo de bases de datos y portátiles (`ACT-02`, `ACT-06`), verificación de TLS/HTTPS de extremo a extremo, actualización/WPA3 en Wi-Fi corporativa (`ACT-20`) y *hardening* de servidores y SGBD. ⚪
5. **Protección específica web y de bases de datos:** WAF/revisión OWASP, control reforzado de sesiones, mínimo privilegio estricto, auditoría de consultas y separación entre ambientes de desarrollo y producción. ⚪
6. **Monitoreo centralizado y registro de eventos:** ausencia de plataforma SIEM/recolección centralizada de logs (p. ej., Wazuh), alertas automatizadas e IDS/IPS perimetral. ⚪
7. **Gestión de dispositivos móviles (MDM):** sin administración centralizada, borrado remoto ni políticas obligatorias de cifrado para tablets (`ACT-22`) y teléfonos corporativos (`ACT-23`). ⚪
8. **Gobernanza y continuidad formal:** ausencia de pruebas documentadas de restauración de respaldos (`ACT-25`), políticas formales de seguridad de usuarios, capacitación contra *phishing* y plan documentado de respuesta ante incidentes. ⚪

---

## 4. Explicación Técnica de la Infraestructura

### 4.1. Funcionamiento de la infraestructura 🟣
La infraestructura de **AMAZONTECH** opera bajo un esquema centralizado de sede única en Puyo, Pastaza. Toda comunicación externa —tanto las solicitudes de los **180 clientes digitales activos** hacia el Portal Web (`ACT-08`) como el consumo saliente de los **28 empleados** hacia correo/ofimática (`ACT-24`) y respaldos externos (`ACT-25`)— atraviesa un único enlace a internet simulado y un router principal con firewall lógico (`ACT-18`).

En el plano interno, el switch principal administrable (`ACT-19`) interconecta los puestos de trabajo de las **siete áreas departamentales** (`14` estaciones de escritorio `ACT-01`, `8` portátiles `ACT-02` y `6` estaciones técnicas de taller/bodega `ACT-03`), los puntos de acceso inalámbricos (`ACT-20` corporativa para portátiles y `8` dispositivos móviles `ACT-22`/`ACT-23`; `ACT-21` invitados aislada) y el bloque de servidores locales. El servidor `ACT-04` ejecuta los sistemas web y de gestión (`ACT-08` a `ACT-11`), mientras que `ACT-05` concentra las bases de datos (`ACT-06` y `ACT-07`) y los archivos internos asociados a los cuatro grupos de información sensible (`ACT-14` a `ACT-17`). El acceso de empleados y clientes se gestiona mediante `ACT-12` y `ACT-13`.

### 4.2. Necesidades de seguridad ⚪
- **Protección del perímetro y separación de zonas:** dado que el portal comercial (`ACT-08`) atiende usuarios externos, se requiere aislar los servicios expuestos de la red interna y de la base de datos principal (`ACT-06`).
- **Control de identidades y privilegios:** los 3 perfiles de TI y el personal comercial con acceso al panel administrativo (`ACT-09`) y al ERP (`ACT-10`) demandan mecanismos de autenticación más fuertes y trazabilidad por usuario.
- **Resguardo de datos personales y financieros:** la coexistencia de registros de 180 clientes (`ACT-14`), nómina de 28 empleados (`ACT-15`) y documentación contable (`ACT-16`) exige confidencialidad, integridad y respaldo verificable.
- **Continuidad operativa:** al depender de un único enlace y de dos servidores locales, se necesitan procedimientos de recuperación y copias externas confiables (`ACT-25`).

### 4.3. Principales limitaciones del entorno inicial ⚪
- **Puntos únicos de falla (SPOF):** un solo enlace a internet, un router principal (`ACT-18`), un switch principal (`ACT-19`) y un único servidor por rol (`ACT-04`, `ACT-05`) implican que la falla de cualquiera de estos componentes puede detener servicios críticos.
- **Segmentación lógica incompleta:** sin DMZ ni VLANs/ACLs implementadas aún, un incidente originado en un equipo de usuario o en el portal web podría propagarse lateralmente hacia la base de datos y las carpetas sensibles.
- **Concentración de funciones en TI:** contar únicamente con **3 perfiles técnicos** limita la segregación estricta de tareas entre administración, operación y auditoría de seguridad, así como la capacidad de respuesta continua.
- **Falta de visibilidad y validación de controles:** la ausencia de monitoreo centralizado de logs y de pruebas formales de restauración impide detectar eventos anómalos oportunamente y confirmar que los respaldos (`ACT-25`) sean recuperables ante un incidente grave.
- **Alcance estrictamente conceptual:** por tratarse de un modelo académico inicial, no incluye direccionamiento IP real ni configuraciones productivas; estos aspectos se abordarán conceptualmente y en entorno simulado en las siguientes secciones de la guía.
