# Pruebas

ideacom IDS se prueba en tres niveles: **pruebas unitarias JUnit** (automáticas, en cada cambio), **validación funcional** con equipos reales o máquinas virtuales, y la **integración continua** en Drone CI.

## 1. Ejecutar las pruebas JUnit manualmente

Desde la raíz del repositorio:

```bash
mvn -B clean verify                  # compila y ejecuta las 55 pruebas de todos los módulos
mvn -B test -pl ids-common           # solo un módulo
mvn -B test -pl ids-api -am -Dtest=PasswordHasherTest -Dsurefire.failIfNoSpecifiedTests=false   # solo una clase
```

Al final debe aparecer `BUILD SUCCESS`. Los reportes de cada clase quedan en `<módulo>/target/surefire-reports/`.

| Módulo | Clases de prueba | Pruebas | Qué verifican |
|---|---|---|---|
| `ids-common` | `ReglasEstadoTest`, `DisponibilidadCalculadoraTest`, `FechasTest` | 20 | Transiciones de estado, cálculo de disponibilidad (los apagados no cuentan como caída), fechas en UTC |
| `ids-agente` | `ConfigAgenteTest`, `ApagadoWindowsTest`, `JsonTest`, `BufferEventosTest`, `RecolectorTest` | 18 | Configuración (producción exige HTTPS), eventos de apagado de Windows, JSON, eventos pendientes sin conexión, inventario |
| `ids-api` | `CsvTest`, `PasswordHasherTest`, `TokensTest`, `ReporteServicioTest` | 17 | CSV, hash PBKDF2 de contraseñas, tokens, ticket de un solo uso del reporte |

`ids-web` no tiene pruebas Java porque solo contiene HTML, CSS y JavaScript.

## 2. Integración continua (Drone CI)

Cada push y cada pull request ejecutan el pipeline de `.drone.yml`:

```yaml
kind: pipeline
type: docker
name: compilar-y-probar
trigger:
  event: [push, pull_request]
steps:
  - name: pruebas-junit
    image: maven:3.9-eclipse-temurin-21
    commands:
      - java -version
      - mvn -B -V clean verify
```

El resultado aparece en el pull request como los chequeos `continuous-integration/drone/push` y `continuous-integration/drone/pr`. **Un pull request no se fusiona si Drone no está en verde.**

![Ejecuciones en Drone CI](imagenes/drone-builds.png)

Para reproducir el pipeline en tu máquina exactamente como lo corre Drone:

```bash
docker run --rm -v "$PWD":/src -w /src maven:3.9-eclipse-temurin-21 mvn -B -V clean verify
```

## 3. Pruebas funcionales con máquinas virtuales

Para probar los cambios de estado sin afectar equipos reales, usa una VM con el agente y **dos adaptadores de red**:

- **Red interna o solo-anfitrión**: simula la LAN; el agente apunta al servidor con `api.url=http://<IP del anfitrión>:8080/ids-api/api/v1`.
- **NAT**: simula la salida a internet.

| Acción en la VM | Resultado esperado en el panel |
|---|---|
| Arrancar la VM con el agente instalado por primera vez | Alta **PENDIENTE**; al aprobarla, **En línea** |
| Desconectar el adaptador NAT | **Sin internet** en el siguiente latido |
| Volver a conectar NAT | **En línea**, evento *Internet restablecido* |
| Apagado normal | **Apagado**, sin contar como caída |
| Apagado forzado o desconectar la red interna | **Desconectado** después de unos 3 minutos (3 latidos perdidos) |
| Reconectar | Evento *Reconexión* y, si hubo corte, *Periodo sin comunicación* con inicio, fin y causa |

En Windows el aviso de apagado llega al volver a encender: el agente lee el registro de eventos (6006, 1074 o 6008) y corrige la desconexión. Ver [Solución de problemas](Solucion-de-problemas).

## 4. Validación realizada en producción (v1.1.0-rc.1)

| Requerimiento | Prueba | Resultado |
|---|---|---|
| RF-AG-06 Aviso de arranque y apagado | Apagado normal de un equipo Windows y encendido | Registrado como **Apagado**, sin contar como caída |
| RF-DT-01 Reporte de disponibilidad | Generar el reporte de 24 h, imprimir a PDF y recargar la pestaña | Reporte correcto; la recarga se rechaza (ticket de un solo uso) |
| Alta de agente en Linux | Instalación como servicio systemd en Linux Lite 8.2 | Registro, aprobación y latidos correctos |
