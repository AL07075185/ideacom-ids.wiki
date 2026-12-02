# ideacom IDS — Wiki

**IDS (Infrastructure & Device Status)** es el sistema de monitoreo de disponibilidad de dispositivos de **ideacom**. Un agente ligero instalado en cada equipo se registra solo y envía un latido cada 60 segundos a una API REST en la nube. El servidor detecta desconexiones, apagados y pérdidas de internet, guarda el historial, calcula la disponibilidad y lo muestra en un panel web con dashboard, mapa de red, incidencias y reportes.

> Versión actual: **v1.1.0** (GA, 26/11/2026) · Producción: https://ids.ideacom.mx · Código: [repositorio académico](https://github.com/AL07075185/ideacom-ids) · Video: [demostración en YouTube](https://www.youtube.com/watch?v=T6Isa3ZUkC0)

![Arquitectura en producción](imagenes/arquitectura-produccion.png)

## ¿Por dónde empiezo?

| Si eres… | Lee |
|---|---|
| Usuario de soporte que consulta el estado de los equipos | [Manual de usuario](Manual-de-usuario) |
| Administrador del sistema | [Manual del administrador](Manual-del-administrador) |
| Técnico que instala el agente en un equipo | [Instalación del agente](Instalacion-del-agente) |
| Desarrollador que quiere compilar o probar el código | [Ambiente de desarrollo](Instalacion-del-ambiente-de-desarrollo) y [Pruebas](Pruebas) |
| Responsable de infraestructura | [Requerimientos](Requerimientos), [Instalación en producción](Instalacion-en-produccion) y [Configuración](Configuracion) |
| Persona que quiere colaborar | [Contribución](Contribucion) |

## Contenido

1. [Requerimientos](Requerimientos): servidores, versiones de Java, base de datos y paquetes.
2. Instalación
   - [Ambiente de desarrollo](Instalacion-del-ambiente-de-desarrollo)
   - [Pruebas manuales y automáticas](Pruebas)
   - [Producción en la nube (AWS)](Instalacion-en-produccion)
   - [Agente en Windows y Linux](Instalacion-del-agente)
3. [Configuración](Configuracion): archivos del producto y de sus requerimientos.
4. Uso
   - [Manual de usuario](Manual-de-usuario)
   - [Manual del administrador](Manual-del-administrador)
5. [Contribución](Contribucion): clonar, crear rama, pull request y merge.
6. [Roadmap](Roadmap): lo que viene después de la versión 1.
7. [Arquitectura](Arquitectura): componentes, flujo y cadena de desarrollo.
8. [Solución de problemas](Solucion-de-problemas)

## Módulos

| Módulo | Artefacto | Función |
|---|---|---|
| `ids-agente` | `ids-agente.jar` | Se instala en cada equipo: registro, inventario, latido y avisos de arranque y apagado |
| `ids-api` | `ids-api.war` | API REST, máquina de estados, detector de desconexiones, exportación y reporte |
| `ids-web` | `ids-web.war` | Panel web para soporte y administración |
| `ids-common` | `ids-common.jar` | Reglas de estado y cálculo de disponibilidad compartidos |

Los WAR y el JAR de cada versión están adjuntos en [Releases](https://github.com/AL07075185/ideacom-ids/releases).

---
© 2026 ideacom. Todos los derechos reservados. Proyecto integrador del certificado *Desarrollo de proyectos con Java*, Universidad Tecmilenio.
