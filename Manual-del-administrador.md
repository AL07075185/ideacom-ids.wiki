# Manual del administrador

El administrador (rol **ADMIN**) tiene todo lo del [Manual de usuario](Manual-de-usuario) más el control de equipos, sitios, usuarios y datos. Esta página explica esas tareas.

> Algunas capturas se tomaron en el ambiente de pruebas. Los correos y códigos de alta están difuminados a propósito.

## 1. Primera configuración

Después de instalar el sistema:

1. Entra con el administrador de prueba (`admin@domain.local` / `Admin123!`).
2. En **Administración → Usuarios**, crea tu usuario con rol **ADMIN** y una contraseña fuerte.
3. Cierra sesión, entra con tu usuario y **desactiva** `admin@domain.local`.
4. En **Administración → Sitios**, crea tus sitios o renombra el de prueba, y **regenera el código de alta**: `IDS-DEMO-2026` está publicado en el repositorio.
5. Revisa los **departamentos**.

Ya en operación, el dashboard del administrador muestra todos los equipos y los eventos de todos los sitios:

![Dashboard del administrador en producción](imagenes/panel-dashboard.png)

## 2. Aprobar equipos nuevos

Cuando un agente arranca por primera vez, el equipo se registra solo y queda **PENDIENTE**. Mientras no se apruebe, el servidor no lo vigila. Así nadie puede meter equipos solo con conocer el código de alta.

1. En **Dispositivos**, filtra por **Pendientes de aprobar**.

![Equipo pendiente de aprobación](imagenes/alta-01-pendiente.png)

2. Con el **lápiz**, completa los datos administrativos: nombre visible, tipo, departamento, **responsable**, **conectado a** (para el mapa) y ubicación. Los datos técnicos (IP, sistema, hardware) los actualiza el agente.

![Editar el equipo antes de aprobarlo](imagenes/alta-02-editar.png)

3. Presiona la **palomita verde** para aprobarlo, o el botón amarillo para **rechazarlo** (el agente de ese equipo ya no podrá registrarse).

![Equipos aprobados](imagenes/alta-03-aprobado.png)

4. Abre el **ojo** para confirmar el inventario y los primeros eventos.

![Detalle del equipo Linux recién aprobado](imagenes/alta-04-detalle.png)

## 3. Administrar dispositivos

![Lista completa de dispositivos](imagenes/panel-dispositivos.png)

| Botón | Acción |
|---|---|
| Ojo | Ver detalle, historial y disponibilidad |
| Lápiz | Editar nombre, tipo, departamento, responsable, conexión, ubicación y notas |
| Bote | Dar de baja el equipo: se borra con su historial de eventos; sus incidencias se conservan |
| Palomita / círculo | Aprobar / rechazar (solo equipos pendientes) |

El **responsable** decide qué usuario de soporte ve el equipo.

### Equipos sin agente

Switches, routers, cámaras, NVR e impresoras no pueden llevar agente. Agrégalos con **+ Equipo sin agente** para que aparezcan en el inventario y en el mapa. Se muestran con el estado **Sin agente**.

![Agregar equipo sin agente](imagenes/admin-equipo-sin-agente.png)

### Importar dispositivos

**Importar** carga muchos equipos a la vez desde un **CSV** (por ejemplo, guardado desde Excel) o un **JSON** con el formato de la exportación. Descarga la **plantilla CSV** desde la misma ventana.

1. **Elegir archivo** → **Revisar archivo**.

![Importar dispositivos](imagenes/admin-importar-01.png)

2. Revisa la **vista previa**: cuántas filas son nuevas, cuántas actualizan un equipo existente y cuáles tienen error. Si un equipo ya existe (misma MAC en el sitio, o mismo nombre si no tiene MAC) se **actualiza** en lugar de duplicarse.
3. Presiona **Importar**.

![Vista previa de la importación](imagenes/admin-importar-02-vista-previa.png)

## 4. Incidencias

![Incidencias vistas por el administrador](imagenes/panel-incidencias.png)

El administrador ve todas las incidencias y, desde la misma lista, cambia el **estado** (ABIERTA, EN_PROCESO, CERRADA) y la **asignación** a un usuario de soporte. Usa el filtro para ver solo las abiertas, en proceso o cerradas, y **Exportar** para descargarlas en CSV o JSON.

## 5. Sitios, códigos de alta y departamentos

![Sitios con sus códigos de alta y departamentos](imagenes/admin-sitios-departamentos.png)

- **Sitio**: un lugar físico (oficina, cliente). Cada sitio tiene su **código de alta**, que va en el `agente.properties` de sus equipos.
- **Regenerar código** (flechas circulares): crea un código nuevo. Úsalo si el código se filtró; los equipos ya registrados **no se ven afectados**, porque usan su propio token.
- **Activo**: si lo apagas, el sitio ya no acepta registros nuevos.
- **Departamentos**: catálogo para clasificar los equipos (Sistemas, Finanzas, Recepción…).

## 6. Usuarios

![Usuarios (correos difuminados)](imagenes/admin-usuarios.png)

- **Crear usuario**: nombre, correo, contraseña (mínimo 8 caracteres, con letra y número) y rol.
- **Rol**: cámbialo desde la lista (ADMIN o USUARIO).
- **Activo**: desactiva a quien ya no deba entrar, en lugar de borrarlo; su historial se conserva.
- **Contraseña**: asigna una nueva cuando alguien la olvide.

No puedes desactivarte a ti mismo; por eso siempre debe haber otro administrador activo.

## 7. Respaldo y restauración

![Respaldo y restauración](imagenes/admin-respaldo.png)

### Descargar respaldo

**Descargar respaldo** genera un archivo JSON con sitios, departamentos, usuarios, dispositivos, incidencias y configuración. Marca **Incluir historial de eventos** si también quieres los eventos (el archivo es más grande).

> El respaldo contiene las **contraseñas cifradas** de los usuarios. Guárdalo en un lugar seguro y **nunca lo subas a GitHub**.

Este respaldo sirve para pasar los datos a otra instalación (por ejemplo, del ambiente local a AWS). En el servidor de producción, además, la base se respalda sola cada noche y AWS toma un snapshot diario (ver [Instalación en producción](Instalacion-en-produccion#9-respaldos)).

### Restaurar

1. **Elegir archivo** con un respaldo JSON y presiona **Restaurar**.
2. El sistema muestra qué contiene y pide confirmación.

![Confirmación de restauración](imagenes/admin-restaurar.png)

La restauración **fusiona**: actualiza lo que ya existe y crea lo nuevo; **no borra nada**. Los agentes se vuelven a registrar solos y el sistema los reconoce por su MAC.

## 8. Buenas prácticas

- Asigna un **responsable** a cada equipo; si no, ningún usuario de soporte lo verá.
- Llena **Conectado a** en cada equipo para que el mapa refleje la red real.
- Regenera el código de alta si se compartió por error.
- Descarga un respaldo antes de importaciones grandes o de actualizar la versión.
- Revisa periódicamente los equipos **Desconectados** y los **Pendientes de aprobar**.
