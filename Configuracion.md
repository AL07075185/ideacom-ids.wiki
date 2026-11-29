# Configuración

## Configuración del producto

### agente.properties

Archivo de texto junto a `ids-agente.jar`. Plantilla: `deploy/agente/agente.properties.ejemplo`.

| Propiedad | Valor por defecto | Descripción |
|---|---|---|
| `api.url` | `http://localhost:8080/ids-api/api/v1` | URL de la API. Producción: `https://ids.ideacom.mx/ids-api/api/v1` |
| `codigo.alta` | `IDS-DEMO-2026` | Código del sitio al que pertenece el equipo (*Administración → Sitios*) |
| `perfil` | `local` | `local` o `produccion`. En `produccion` el agente exige HTTPS |
| `intervalo.segundos` | `60` | Intervalo inicial del latido; el servidor puede ajustarlo en cada respuesta |
| `timeout.ms` | `5000` | Tiempo máximo de espera de cada petición |
| `internet.hosts` | `1.1.1.1:443,8.8.8.8:53` | Destinos TCP para comprobar la salida a internet |
| `datos.dir` | `datos` | Carpeta del token, eventos pendientes y logs |

El agente guarda su estado en `datos/agente-estado.properties` (número de dispositivo, **token**, último contacto). Ese archivo no se edita ni se copia a otro equipo.

### Parámetros del sistema (base de datos)

Están en la tabla `configuracion` y se aplican sin volver a desplegar:

| Clave | Valor | Descripción |
|---|---|---|
| `latido.intervalo.segundos` | `60` | Cada cuántos segundos reporta el agente |
| `latido.umbral` | `3` | Latidos perdidos antes de marcar **Desconectado** (≈ 3 min) |
| `sesion.horas` | `8` | Duración de la sesión del panel |

```sql
UPDATE configuracion SET valor = '120' WHERE clave = 'latido.intervalo.segundos';
```

### Roles

| Rol | Puede |
|---|---|
| **ADMIN** | Todo: aprobar y editar equipos, sitios, departamentos, usuarios, importar, respaldar y restaurar |
| **USUARIO** | Ver solo los equipos donde es responsable, levantar incidencias de ellos, ver las incidencias que creó o tiene asignadas, exportar y generar reportes |

## Configuración de los requerimientos

### GlassFish: `deploy/glassfish/glassfish-resources.xml`

Define el pool `idsPool` y el recurso JNDI `jdbc/idsDS` que usa `ids-api` (desde `persistence.xml`).

```xml
<property name="url" value="jdbc:mysql://localhost:3306/ideacom_ids?useSSL=false&amp;allowPublicKeyRetrieval=true&amp;preserveInstants=false&amp;characterEncoding=UTF-8"/>
<property name="user" value="ids"/>
<property name="password" value="CambiaEstaClave_2026"/>
```

- `preserveInstants=false` hace que las fechas en UTC se guarden tal cual.
- En producción, la contraseña se reemplaza por un *password alias*: `value="${ALIAS=ids-bd}"` (ver [Instalación en producción](Instalacion-en-produccion#5-glassfish-8-como-servicio)).
- Si mueves la base a otro servidor (por ejemplo, Amazon RDS), solo cambia la `url` del pool; el código no cambia.

En producción, GlassFish escucha solo en `127.0.0.1` (listeners `http-listener-1`, `http-listener-2` y `admin-listener`). La consola de administración se abre por túnel SSH: `ssh -L 4848:localhost:4848 servidor` y luego `http://localhost:4848`.

### MySQL: `/etc/mysql/mysql.conf.d/99-ids.cnf`

| Opción | Valor | Motivo |
|---|---|---|
| `bind-address` | `127.0.0.1` | La base no se expone a la red |
| `default-time-zone` | `'+00:00'` | Fechas en UTC |
| `character-set-server` / `collation-server` | `utf8mb4` / `utf8mb4_unicode_ci` | Acentos y caracteres especiales |
| `innodb_buffer_pool_size` | `512M` | Adecuado para un servidor de 4 GB |

El usuario `ids` solo tiene permisos `SELECT, INSERT, UPDATE, DELETE` sobre `ideacom_ids` (`db/crear-usuario-bd.sql`).

### Nginx: `deploy/nginx/ids.conf` e `ids-proxy-headers.inc`

- Publica únicamente `/ids-web/` y `/ids-api/` hacia `127.0.0.1:8080`; la raíz `/` redirige al panel y **cualquier otra ruta devuelve 404**.
- `client_max_body_size 20m` permite subir respaldos e importaciones.
- `ids-proxy-headers.inc` reenvía `Host`, `X-Real-IP`, `X-Forwarded-For` y `X-Forwarded-Proto`.
- Certbot agrega el bloque `listen 443 ssl` y la redirección de HTTP a HTTPS.

### Servicios

| Servicio | Archivo | Arranque |
|---|---|---|
| GlassFish | `/etc/systemd/system/glassfish.service` | `systemctl enable --now glassfish` |
| Agente (Linux) | `/etc/systemd/system/ids-agente.service` | `systemctl enable --now ids-agente` |
| Agente (Windows) | Tarea *ideacom IDS agente* | Al iniciar el sistema, cuenta SYSTEM |
| Respaldo | `/etc/cron.d/ids-respaldo` | Diario, 09:30 UTC |
| Certificado | `certbot.timer` | Automático |
