# Roadmap

La versión **1.1.0** cubre el monitoreo con agente, el panel, las incidencias, los reportes y la portabilidad de datos. Las funciones siguientes quedaron **fuera del alcance de la versión 1**. Cada una es un issue con las etiquetas `roadmap` y `fuera-de-alcance` en el milestone **Roadmap** ([ver issues](https://github.com/AL07075185/ideacom-ids/issues?q=label%3Aroadmap)).

| ID | Función | Descripción | Estimado |
|---|---|---|---|
| [RM-01](https://github.com/AL07075185/ideacom-ids/issues/55) | Agente sonda (`ids-sonda`) | Módulo que barre la subred, descubre equipos y vigila por ICMP o TCP los que no admiten agente (cámaras, NVR, switches, impresoras) | 16 h |
| [RM-02](https://github.com/AL07075185/ideacom-ids/issues/56) | Notificaciones | Avisos por correo o Telegram al detectar una desconexión | 8 h |
| [RM-03](https://github.com/AL07075185/ideacom-ids/issues/57) | Topología automática | Construir el mapa de red con LLDP o SNMP | 16 h |
| [RM-04](https://github.com/AL07075185/ideacom-ids/issues/58) | Rol de técnico | Usuario que solo atiende las incidencias que tiene asignadas | 6 h |
| [RM-05](https://github.com/AL07075185/ideacom-ids/issues/59) | Instalador con Java incluido | Instalador del agente con su propio runtime (`jpackage` o `jlink`) y registro como servicio de Windows | 8 h |
| [RM-06](https://github.com/AL07075185/ideacom-ids/issues/60) | Respaldos automáticos | Respaldos programados de la base de datos desde la aplicación | 4 h |
| [RM-07](https://github.com/AL07075185/ideacom-ids/issues/61) | Agente en contenedor | Imagen Docker del agente para servidores en la nube | 4 h |

**Total estimado:** 62 horas.

## Versiones

| Versión | Fecha | Contenido |
|---|---|---|
| v1.1.0-beta | 25/11/2026 | MVP completo integrado, CI en verde y desplegado en AWS con HTTPS |
| v1.1.0-rc.1 | 25/11/2026 | Ajustes menores; validado con equipos reales |
| **v1.1.0** | 26/11/2026 | Versión final (GA) |

El producto es propiedad de ideacom y su evolución continúa en el repositorio privado de la empresa.
