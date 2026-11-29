# Arquitectura

ideacom IDS sigue una arquitectura de **microservicios**: la API (`ids-api.war`) y el panel (`ids-web.war`) se despliegan por separado en GlassFish y se comunican por **REST/JSON sobre HTTPS**. El agente corre en cada equipo y solo hace conexiones salientes.

## Arquitectura en producción

```mermaid
flowchart TB
  subgraph LAN["<b>Red del cliente u oficina de ideacom</b>"]
    W["PC Windows 10/11<br/><b>ids-agente.jar</b><br/>Java 21 · tarea programada"]
    L["Servidor Linux / VM<br/><b>ids-agente.jar</b><br/>servicio systemd"]
    NV["NVR · switch · impresora<br/>alta manual en el panel<br/>(sin agente)"]
  end
  subgraph USR["<b>Usuarios de ideacom</b>"]
    B["Navegador web<br/><b>Administrador / Usuario</b><br/>panel ids-web"]
  end
  subgraph EXT["<b>Servicios externos</b>"]
    CF["<b>Cloudflare DNS</b><br/>ids.ideacom.mx<br/>registro A → IP estática<br/>modo DNS only"]
    LE["<b>Let's Encrypt</b><br/>certificado TLS<br/>renovación con certbot"]
  end
  subgraph AWS["<b>AWS Lightsail · ids-produccion</b> · Ohio · Ubuntu 24.04 LTS · 2 vCPU · 4 GB · 80 GB SSD · IP estática"]
    FW["<b>Firewall</b><br/>Lightsail + ufw + fail2ban<br/>entrada solo 22 · 80 · 443"]
    NG["<b>Servidor web: Nginx</b><br/>:443 TLS 1.3 · :80 → 443<br/>proxy inverso · encabezados de seguridad"]
    subgraph GF["<b>Servidor de aplicación: GlassFish 8.0.5</b> · Java 21 · 127.0.0.1:8080"]
      WW["<b>ids-web.war</b> · /ids-web<br/>HTML · JavaScript · Bootstrap 5"]
      WA["<b>ids-api.war</b> · /ids-api/api/v1<br/>JAX-RS · JPA · detector de desconexiones<br/>reporte JSP · seguridad por token"]
      PL["Pool <b>idsPool</b> → jdbc/idsDS<br/>contraseña como password alias"]
    end
    MY[("<b>MySQL 8.0</b><br/>ideacom_ids · UTC<br/>127.0.0.1:3306")]
    BK["<b>Respaldos</b><br/>mysqldump diario (14 días)<br/>snapshots de Lightsail"]
  end

  W -- "HTTPS :443<br/>latido cada 60 s" --> FW
  L -- "HTTPS :443<br/>latido cada 60 s" --> FW
  B -- "HTTPS :443" --> FW
  CF -. "nombre → IP" .-> FW
  LE -. "certificado TLS" .-> NG
  FW --> NG
  NG -- "/ids-web/" --> WW
  NG -- "/ids-api/" --> WA
  WA --> PL
  PL -- "JDBC" --> MY
  MY -.-> BK
```

### Flujo

1. El **agente** se registra con el código de alta del sitio y recibe un token propio. Después envía un **latido cada 60 s** con su estado, IP e indicador de internet.
2. Los agentes y el navegador del personal de soporte llegan a `ids.ideacom.mx`, que **Cloudflare DNS** resuelve a la IP estática del servidor.
3. El **firewall** solo deja pasar 22, 80 y 443. **Nginx** termina TLS con el certificado de **Let's Encrypt** y reenvía `/ids-web/` al panel y `/ids-api/` a la API.
4. La **API** valida el token, aplica la máquina de estados y guarda todo en **MySQL** por el pool `jdbc/idsDS`. Un **detector** revisa cada 30 s qué equipos dejaron de reportar.
5. GlassFish y MySQL escuchan solo en `127.0.0.1`: no se pueden alcanzar desde internet.

### Componentes

| Componente | Tecnología | Ubicación |
|---|---|---|
| Servidor virtual | AWS Lightsail · Ubuntu 24.04 · 2 vCPU · 4 GB | Ohio, IP estática |
| Servidor web | Nginx + Certbot | :80 y :443 públicos |
| Servidor de aplicación | Eclipse GlassFish 8.0.5 · Jakarta EE 11 · OpenJDK 21 | 127.0.0.1:8080 |
| Base de datos | MySQL 8.0 (UTC, utf8mb4) | 127.0.0.1:3306 |
| API | `ids-api.war`: JAX-RS, JPA, CDI, EJB timer, Servlet + JSP | `/ids-api/api/v1` |
| Panel | `ids-web.war`: HTML, JavaScript, Bootstrap 5, vis-network | `/ids-web` |
| Agente | `ids-agente.jar`: Java estándar sin dependencias | Equipos monitoreados |
| Común | `ids-common.jar`: reglas de estado y disponibilidad | Dentro de la API y el agente |

### Máquina de estados

| Estado actual | Ocurre | Nuevo estado |
|---|---|---|
| Desconocido, Apagado, Desconectado | Llega un latido | En línea o Sin internet |
| En línea | Latido sin internet | Sin internet |
| Sin internet | Latido con internet | En línea |
| En línea, Sin internet | El agente avisa apagado | Apagado |
| En línea, Sin internet | 3 latidos perdidos (≈ 3 min) | Desconectado |

**Disponibilidad** = tiempo (En línea + Sin internet) / tiempo (En línea + Sin internet + Desconectado). Un apagado avisado no cuenta como caída.

Detalle completo en [docs/api-y-reglas.md](https://github.com/AL07075185/ideacom-ids/blob/develop/docs/api-y-reglas.md) y [docs/modelo-datos.md](https://github.com/AL07075185/ideacom-ids/blob/develop/docs/modelo-datos.md).

## Cadena de desarrollo, integración y despliegue

```mermaid
flowchart LR
  DEV["<b>Desarrollador</b><br/>Fedora: git + GitHub CLI (gh)<br/>Windows: compilación y pruebas<br/>locales con Maven y GlassFish"]

  subgraph GH["<b>GitHub</b>"]
    ACAD["<b>AL07075185/ideacom-ids</b> · público<br/>MVP v1.1 completo autorizado por ideacom<br/>master · develop · feature/* · fix/*<br/>issues · milestones Beta, RC, GA y Roadmap<br/>releases v1.1.0-beta, v1.1.0-rc.1, v1.1.0 · wiki"]
    PRIV["<b>ideacom-dev/ids-web</b> · privado<br/>núcleo del código, propiedad de ideacom<br/>ramas master y develop · tag v1.1.0<br/>configuración real en deploy/produccion"]
  end

  ZB["<b>Zube</b> · administración del proyecto<br/>Entrada → Backlog → Por hacer →<br/>En proceso → En revisión → Terminado<br/>Sprint 1 (Fase III) · Sprint 2 (Fase IV)"]
  TUN["<b>Cloudflare Tunnel</b><br/>drone.ideacom.mx<br/>HTTPS sin abrir puertos"]

  subgraph VM["<b>VM Ubuntu · Docker Compose</b>"]
    DS["<b>Drone server 2</b><br/>recibe webhooks y reporta estados"]
    DR["<b>Drone runner (docker)</b><br/>maven:3.9-eclipse-temurin-21<br/>mvn -B clean verify · 55 pruebas JUnit"]
  end

  VPS["<b>Servidor de producción (AWS Lightsail)</b><br/>actualizar-ids.sh &lt;tag&gt;<br/>respaldo → git fetch del tag →<br/>mvn package → asadmin deploy"]

  DEV -- "rama por tarea<br/>+ pull request" --> ACAD
  DEV -- "push a develop" --> PRIV
  ACAD -- "sincroniza issues,<br/>PR y estados" --> ZB
  ACAD -- "webhook push / PR" --> TUN
  TUN --> DS
  DS --> DR
  DS -. "status checks<br/>drone/push · drone/pr" .-> ACAD
  ACAD -- "tags de versión" --> VPS
```

- El código principal vive en el repositorio **privado** de ideacom; el **académico** contiene el MVP v1.1 completo, autorizado por ideacom, con issues, milestones, releases y esta wiki.
- Cada pull request dispara **Drone CI** (55 pruebas JUnit); el resultado regresa como chequeo del pull request.
- **Zube** refleja issues y pull requests en el tablero Kanban.
- Cada versión etiquetada se despliega en el servidor con respaldo previo de la base.

## Seguridad por capa

| Capa | Medida |
|---|---|
| Red | Firewall de Lightsail + ufw (22, 80, 443) + fail2ban |
| Transporte | HTTPS obligatorio, TLS 1.3, HSTS; el agente en producción rechaza URL sin HTTPS |
| Superficie | GlassFish, su consola y MySQL solo en localhost; Nginx publica solo `/ids-web/` y `/ids-api/` |
| Aplicación | Contraseñas PBKDF2 con sal; tokens guardados como hash SHA-256; roles; alta de agentes con código y aprobación |
| Datos | Usuario de base con permisos mínimos; contraseña como password alias; respaldos diarios y snapshots |
| Repositorio | Sin credenciales ni datos reales; licencia propietaria de ideacom |
