# Manual de usuario

Esta guía es para el personal de soporte que **consulta** el estado de los equipos y **levanta incidencias**. Las tareas del administrador (aprobar equipos, usuarios, sitios, respaldos) están en el [Manual del administrador](Manual-del-administrador).

> Algunas capturas se tomaron en el ambiente de pruebas; las pantallas son las mismas en producción.

## 1. Entrar al sistema

1. Abre **https://ids.ideacom.mx** en tu navegador.
2. Escribe el correo y la contraseña que te dio el administrador y presiona **Entrar**.

![Inicio de sesión](imagenes/panel-login.png)

La sesión dura 8 horas. Para salir, usa **Salir** en la esquina superior derecha. Si olvidas tu contraseña, pídele al administrador que la cambie.

## 2. Qué ves según tu rol

| | Usuario (soporte) | Administrador |
|---|---|---|
| Menú | Dashboard, Dispositivos, Mapa, Incidencias | Lo mismo más **Administración** |
| Equipos | Solo los equipos donde eres **responsable** | Todos |
| Incidencias | Las que levantaste o tienes asignadas; las consultas | Todas; cambia estado, prioridad y asignación |
| Exportar y reporte | Sí | Sí |

Tu nombre y tu rol (**USUARIO** o **ADMIN**) aparecen junto al botón **Salir**.

## 3. Dashboard

Es la pantalla de inicio: el estado general de los equipos y los últimos eventos. Se actualiza solo cada 30 segundos.

![Dashboard del usuario de soporte](imagenes/usuario-dashboard.png)

| Tarjeta | Significado |
|---|---|
| **Equipos aprobados** | Cuántos equipos se monitorean |
| **En línea** | Reportan con normalidad |
| **Sin internet** | Reportan al servidor, pero el equipo no tiene salida a internet |
| **Desconectados** | Dejaron de reportar sin avisar (≈ 3 minutos sin latido): posible falla, corte de luz o de red |
| **Apagados** | Se apagaron de forma normal; **no cuenta como falla** |
| **Disponibilidad 24 h** | Porcentaje del tiempo que los equipos estuvieron disponibles en el último día |
| **Incidencias abiertas** | Reportes pendientes de atender |

### Estados de un equipo

| Estado | Color | Qué hacer |
|---|---|---|
| En línea | Verde | Nada |
| Sin internet | Amarillo | Revisar el módem o la salida a internet del sitio |
| Apagado | Gris | Nada, salvo que el equipo deba estar encendido |
| Desconectado | Rojo | Revisar energía, cable o red; levantar incidencia si sigue así |
| Sin agente | Azul claro | Equipo dado de alta a mano (switch, router, impresora); no reporta solo |
| Sin reportar | Gris claro | Aprobado, pero aún no envía su primer latido |

## 4. Dispositivos

Lista de los equipos con su estado, tipo, IP, sistema operativo, departamento, responsable y último reporte.

![Dispositivos del usuario de soporte](imagenes/usuario-dispositivos.png)

- Usa el **filtro** y el **buscador** (nombre, IP o MAC) para encontrar un equipo.
- **Exportar** descarga la lista en CSV (para Excel) o JSON.
- El botón del **ojo** abre el detalle.

### Detalle de un equipo

![Detalle del equipo con su historial](imagenes/panel-detalle-historial.png)

- **A la izquierda**, el inventario que envía el agente: hostname, IP, MAC, sistema, procesador, memoria, disco, versión del agente, departamento, responsable y ubicación.
- **A la derecha**, el **historial**: arranques, apagados normales, desconexiones inesperadas, reconexiones y periodos sin comunicación con su causa (sin red local, sin internet o servidor no disponible).
- Abajo, la **disponibilidad** de 24 horas y 7 días.
- **Historial 30 días (CSV)** descarga los eventos del último mes para Excel:

![Historial exportado a CSV](imagenes/panel-historial-csv.png)

- **Levantar incidencia** abre el formulario con el equipo ya seleccionado.

## 5. Mapa de red

Muestra cómo se conectan los equipos: cada línea sale del campo *Conectado a* de un dispositivo. El color de cada equipo es su estado actual y la leyenda está arriba a la derecha.

![Mapa lógico de red](imagenes/panel-mapa.png)

- **Árbol** ordena los equipos por niveles; **Libre** permite moverlos con el ratón.
- Haz clic en un equipo para ver su resumen en el panel derecho.
- Los rombos son equipos de red (routers, switches) dados de alta sin agente.

## 6. Incidencias

Una incidencia es un reporte de un problema en un equipo.

![Incidencias del usuario de soporte](imagenes/usuario-incidencias.png)

### Levantar una incidencia

1. Desde **Incidencias → Levantar incidencia**, o desde el detalle del equipo.
2. Escribe un **título** claro, elige el **dispositivo** y la **prioridad** (BAJA, MEDIA o ALTA).
3. En **Descripción** explica qué pasa. Si la levantas desde un equipo desconectado, el sistema propone el último evento.
4. Presiona **Enviar**.

![Formulario de nueva incidencia](imagenes/panel-nueva-incidencia.png)

Solo puedes levantar incidencias de los equipos donde eres responsable. Las incidencias pasan por tres estados: **ABIERTA → EN_PROCESO → CERRADA**; el administrador las asigna y cambia su estado.

## 7. Reporte de disponibilidad

El botón **Reporte** (arriba a la derecha) abre un reporte listo para imprimir:

![Reporte de disponibilidad](imagenes/panel-reporte.png)

1. Elige el **periodo** (24 horas, 7 días o 30 días) y el **sitio**, y presiona **Actualizar**.
2. Presiona **Imprimir o guardar PDF**.

Incluye el resumen (equipos, disponibilidad promedio, desconexiones y tiempo sin servicio), la disponibilidad por equipo, las incidencias abiertas y las fallas y apagados del periodo. Los **apagados normales no cuentan** como falla.

Por seguridad, el enlace del reporte se puede abrir una sola vez; si cierras la pestaña, vuelve a presionar **Reporte**.

## Preguntas frecuentes

**Un equipo aparece desconectado, pero está encendido.** Revisa su cable o wifi y que tenga internet. Si el equipo funciona y sigue desconectado, avisa al administrador para revisar el agente.

**Apagué un equipo Windows y salió como desconectado.** Es normal por unos minutos: Windows no deja avisar al agente en el momento. Cuando el equipo se vuelve a encender, el agente lee el registro de Windows y lo corrige a **Apagado**.

**No veo un equipo que debería ver.** Solo ves los equipos donde eres responsable. Pide al administrador que te asigne.
