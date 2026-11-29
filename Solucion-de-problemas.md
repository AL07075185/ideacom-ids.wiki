# Solución de problemas

## Agente

| Síntoma | Causa probable | Solución |
|---|---|---|
| El log dice `Código de alta inválido o sitio inactivo` | `codigo.alta` incorrecto, regenerado o sitio desactivado | Copia el código vigente de *Administración → Sitios* y reinicia el agente |
| El agente no arranca y menciona HTTPS | `perfil=produccion` con una `api.url` que empieza con `http://` | Usa `https://` en `api.url` |
| `Sin comunicación con el servidor … Causa probable: API no disponible` | El servidor no respondió (mantenimiento, sin servicio) | Revisa `https://ids.ideacom.mx/ids-web/`; el agente guarda los eventos y los envía al reconectar |
| `Causa probable: sin red local` o `sin internet` | Cable, wifi o módem del equipo | Revisa la red del equipo; al volver se registra el periodo sin comunicación |
| El equipo sigue **Pendiente** | Falta aprobarlo | *Dispositivos → Pendientes de aprobar → palomita verde* |
| Dos equipos se pisan entre sí | Se copió la carpeta `datos` de un equipo a otro | Detén el agente del equipo copiado, borra su carpeta `datos` y vuelve a arrancarlo; aprueba el nuevo registro |
| Windows: el instalador dice que no encuentra `javaw.exe` | Java no está en el `PATH` | Usa `-JavaHome "C:\ruta\al\jdk"` |
| Windows: el agente no corre tras reiniciar | La tarea se deshabilitó | *Programador de tareas → ideacom IDS agente → Habilitar / Ejecutar*; revisa `datos\agente.0.log` |
| Linux: `systemctl is-active ids-agente` no dice `active` | Ruta de Java o permisos | `journalctl -u ids-agente -n 50`; confirma `which java` = `/usr/bin/java` y `chown -R ids-agente: /opt/ids-agente` |

### ¿Por qué un apagado de Windows aparece primero como desconexión?

Al apagar Windows, el Programador de tareas termina el agente sin dejarlo avisar. El servidor no recibe latidos y, a los 3 minutos, marca **Desconectado**. Al volver a encender, el agente lee el registro de eventos de Windows:

- **6006 o 1074** (apagado normal): envía el aviso con la hora real y el servidor reclasifica la desconexión como **Apagado**; deja de contar como caída.
- **6008** (apagado inesperado): la desconexión se mantiene, porque sí fue una falla.

En Linux el aviso de apagado se envía en el momento, gracias a `TimeoutStopSec` del servicio.

## Panel

| Síntoma | Solución |
|---|---|
| No puedo entrar | Revisa correo y contraseña; si sigue, el administrador puede cambiarla o reactivar tu usuario |
| La sesión se cierra sola | Dura 8 horas (`sesion.horas`); vuelve a entrar |
| No veo un equipo | Como usuario solo ves los equipos donde eres responsable |
| El reporte dice que el ticket no es válido | El enlace es de un solo uso; vuelve a presionar **Reporte** |
| El mapa sale vacío o sin líneas | Llena *Conectado a* en cada equipo |
| No carga el estilo del panel o el mapa | El navegador necesita salida a internet para Bootstrap y vis-network (CDN) |

## Servidor

```bash
systemctl status glassfish mysql nginx
sudo tail -n 100 /opt/glassfish8/glassfish/domains/domain1/logs/server.log
sudo tail -n 50 /var/log/nginx/error.log
sudo -u glassfish -H /opt/glassfish8/bin/asadmin ping-connection-pool idsPool
sudo certbot certificates
```

| Síntoma | Solución |
|---|---|
| `502 Bad Gateway` | GlassFish está detenido o arrancando: `sudo systemctl restart glassfish` y espera 30 s |
| `ping-connection-pool` falla | MySQL detenido o contraseña del alias incorrecta |
| Horas distintas en los logs | El servidor está en UTC a propósito; para verlo en hora local: `TZ=America/Monterrey journalctl -u glassfish` |
| Certificado por vencer | `sudo certbot renew`; revisa que `certbot.timer` esté activo |
