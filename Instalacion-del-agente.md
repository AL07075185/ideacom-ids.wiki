# Instalación del agente

El agente (`ids-agente.jar`) se instala en cada equipo que se quiere monitorear. Al arrancar se registra solo con el **código de alta** del sitio, queda **pendiente** hasta que un administrador lo aprueba, y desde entonces envía un latido cada 60 segundos. Solo hace conexiones **salientes** por HTTPS: no abre puertos en el equipo.

## Lo que necesitas

| Archivo | De dónde sale |
|---|---|
| `ids-agente.jar` | [Release v1.1.0](https://github.com/AL07075185/ideacom-ids/releases/tag/v1.1.0) o `ids-agente/target/` al compilar |
| `agente.properties` | Copia de `deploy/agente/agente.properties.ejemplo` |
| Instalador | `deploy/agente/instalar-agente-windows.ps1` (Windows) o `deploy/agente/ids-agente.service` (Linux) |
| Código de alta | Panel → *Administración → Sitios* (lo da el administrador) |
| Java | 21 o superior en el equipo |

## 1. Configurar `agente.properties`

Para producción solo se cambian tres valores:

```properties
api.url=https://ids.ideacom.mx/ids-api/api/v1
codigo.alta=<código del sitio>
perfil=produccion
```

Con `perfil=produccion` el agente **rechaza** cualquier `api.url` que no sea HTTPS. El resto de las opciones se explica en [Configuración](Configuracion#agenteproperties).

![agente.properties en Windows (el código de alta está difuminado)](imagenes/agente-win-02-properties.png)

> **No copies la carpeta `datos` de un equipo a otro.** Ahí el agente guarda su token; si la copias, los dos equipos se harían pasar por el mismo.

---

## 2. Windows

### 2.1 Preparar la carpeta

1. Instala Java 21 o superior; por ejemplo, [Eclipse Temurin](https://adoptium.net/) (basta el JRE).
2. Crea `C:\ids-agente` y copia ahí `ids-agente.jar`, `agente.properties`, `instalar-agente-windows.ps1` y `desinstalar-agente-windows.ps1`.

![Carpeta del agente en Windows](imagenes/agente-win-01-carpeta.png)

### 2.2 Probar en primer plano (opcional)

Antes de instalarlo, confirma que llega al servidor. En una terminal:

```bat
cd C:\ids-agente
java -jar ids-agente.jar
```

Debe mostrar `ideacom IDS agente ... iniciando. API: https://...`. Ciérralo con **Ctrl+C**.

![Prueba manual del agente](imagenes/agente-win-03-prueba.png)

### 2.3 Instalar como tarea en segundo plano

Abre **PowerShell como administrador** y ejecuta:

```powershell
cd C:\ids-agente
powershell -ExecutionPolicy Bypass -File .\instalar-agente-windows.ps1
```

Si Java no está en el `PATH`, indica la carpeta del JDK o JRE:

```powershell
powershell -ExecutionPolicy Bypass -File .\instalar-agente-windows.ps1 -JavaHome "C:\Program Files\Eclipse Adoptium\jdk-21"
```

![Instalación con PowerShell](imagenes/agente-win-04-instalar.png)

El script:
- busca `javaw.exe` (Java sin ventana);
- registra la tarea **ideacom IDS agente** en el Programador de tareas, que se ejecuta **al iniciar el sistema**, con la cuenta **SYSTEM**, privilegios elevados, sin límite de tiempo y con reinicio automático si falla;
- la arranca de inmediato y muestra la ruta del log.

![Tarea en el Programador de tareas](imagenes/agente-win-05-tarea.png)

### 2.4 Verificar

El log queda en `C:\ids-agente\datos\agente.0.log`. La primera vez debe decir `Registrado como dispositivo N (PENDIENTE)`. En la siguiente imagen también se ve cómo el agente informa, al arrancar, que Windows registró un **apagado normal**, y cómo reporta la causa de un periodo sin comunicación.

![Log del agente](imagenes/agente-win-06-log.png)

En `datos\agente-estado.properties` el agente guarda su número de dispositivo y su **token**. No lo compartas.

![Archivo de estado con el token (difuminado)](imagenes/agente-win-07-token.png)

### 2.5 Desinstalar

```powershell
powershell -ExecutionPolicy Bypass -File .\desinstalar-agente-windows.ps1
```

Detiene y elimina la tarea. Después puedes borrar la carpeta y dar de baja el equipo en el panel.

![Desinstalación](imagenes/agente-win-08-desinstalar.png)

---

## 3. Linux (systemd)

Probado en Ubuntu 24.04 y Linux Lite 8.2. Copia al equipo `ids-agente.jar`, `agente.properties` e `ids-agente.service`, y desde esa carpeta:

### 3.1 Java

```bash
sudo apt update && sudo apt install -y openjdk-21-jre-headless
java -version && which java        # el servicio usa /usr/bin/java
```

![Java instalado](imagenes/agente-linux-01-java.png)

### 3.2 Usuario de servicio y carpeta

El agente corre con un usuario de sistema propio, sin shell ni permisos de administrador:

```bash
sudo useradd -r -s /usr/sbin/nologin ids-agente
sudo mkdir -p /opt/ids-agente
sudo cp ids-agente.jar agente.properties /opt/ids-agente/
sudo chown -R ids-agente: /opt/ids-agente
ls -la /opt/ids-agente
```

![Usuario y carpeta del agente](imagenes/agente-linux-02-usuario-carpeta.png)

### 3.3 Servicio

```bash
sudo cp ids-agente.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now ids-agente
sudo journalctl -u ids-agente -f          # Ctrl+C para salir
```

![Servicio iniciado y registrado como pendiente](imagenes/agente-linux-03-servicio.png)

El servicio arranca con el sistema, se reinicia solo si falla y le da 10 segundos al agente para **avisar el apagado** cuando el equipo se apaga normalmente.

### 3.4 Verificar

```bash
systemctl is-active ids-agente          # active
ls /opt/ids-agente/datos                # agente-estado.properties, agente.0.log
```

![Servicio activo](imagenes/agente-linux-04-activo.png)

![Carpeta datos: log y token (difuminado)](imagenes/agente-linux-05-datos.png)

### 3.5 Desinstalar

```bash
sudo systemctl disable --now ids-agente
sudo rm /etc/systemd/system/ids-agente.service && sudo systemctl daemon-reload
sudo rm -rf /opt/ids-agente && sudo userdel ids-agente
```

---

## 4. Aprobar el equipo en el panel

Cuando el agente se registra, el equipo aparece en **Dispositivos** con registro **PENDIENTE**. Un administrador lo revisa, lo completa y lo aprueba. El procedimiento está en el [Manual del administrador](Manual-del-administrador#2-aprobar-equipos-nuevos).

![Equipo nuevo pendiente de aprobación](imagenes/alta-01-pendiente.png)

## 5. Actualizar el agente

Reemplaza solo `ids-agente.jar` y reinicia (en Windows: *Programador de tareas → ideacom IDS agente → Finalizar* y *Ejecutar*; en Linux: `sudo systemctl restart ids-agente`). La carpeta `datos` se conserva, así que el equipo no se vuelve a registrar.
