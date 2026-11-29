# Requerimientos

## Servidor (producción)

| Componente | Versión | Uso |
|---|---|---|
| Servidor virtual | Linux de 64 bits; probado en **Ubuntu 24.04 LTS** | Aloja todo el lado del servidor |
| Memoria | 2 GB mínimo, **4 GB recomendado** (más 2 GB de swap) | GlassFish, MySQL y la compilación |
| Disco | 20 GB mínimo | Sistema, base de datos y respaldos |
| Java | **JDK 21** (OpenJDK, Eclipse Temurin o Amazon Corretto) | GlassFish y la compilación |
| Servidor de aplicación | **Eclipse GlassFish 8.0** (Jakarta EE 11) | Ejecuta `ids-api.war` e `ids-web.war` |
| Base de datos | **MySQL 8.0** o MariaDB 10.6+ | Base `ideacom_ids` |
| Driver JDBC | MySQL Connector/J 9.x | Conexión de GlassFish a MySQL |
| Servidor web | **Nginx** | HTTPS y proxy inverso |
| Certificado | Certbot (Let's Encrypt) | TLS gratuito con renovación automática |
| Red | Dominio o subdominio apuntando a una IP fija; puertos 80 y 443 abiertos | Acceso de usuarios y agentes |

En producción, ideacom IDS corre en **AWS Lightsail** (2 vCPU, 4 GB, 80 GB SSD) con el subdominio `ids.ideacom.mx`. Ver [Instalación en producción](Instalacion-en-produccion).

## Equipos monitoreados (agente)

| Sistema | Requisitos |
|---|---|
| Windows 10 / 11 / Server | **Java 21 o superior** (basta el JRE, por ejemplo Eclipse Temurin), PowerShell, permisos de administrador para instalar |
| Linux (systemd) | **Java 21 o superior** (`openjdk-21-jre-headless`), `sudo` |
| Red | Salida HTTPS (puerto 443) hacia el servidor. El agente **no abre puertos** en el equipo |
| Recursos | Unos 25 a 64 MB de memoria; consumo de CPU prácticamente nulo |

Los equipos que no admiten agente (switches, routers, cámaras, NVR, impresoras) se dan de alta a mano en el panel.

## Ambiente de desarrollo

| Herramienta | Versión |
|---|---|
| JDK | 21 |
| Maven | 3.8 o superior (el CI usa 3.9) |
| GlassFish | 8.0 (local) |
| MySQL o MariaDB | 8.0 / 10.6+ (local) |
| git | Cualquier versión reciente |
| IDE (opcional) | NetBeans, IntelliJ IDEA o VS Code con soporte para Maven |

## Navegador para el panel

Cualquier navegador actual: Chrome, Edge, Firefox o Safari. El panel usa Bootstrap 5 y funciona también en tableta.

## Paquetes y librerías

El proyecto usa pocas dependencias, todas administradas por Maven:

| Módulo | Dependencias |
|---|---|
| `ids-api` | Jakarta EE 11 API: JAX-RS, JPA, CDI, Servlet, JSP y JSTL (las provee GlassFish) |
| `ids-web` | Ninguna en Java. En el navegador: Bootstrap 5.3, Bootstrap Icons 1.11 y vis-network 9.1, que se cargan desde CDN (el navegador necesita salida a internet) |
| `ids-agente` | **Ninguna**: solo Java estándar |
| `ids-common` | Ninguna |
| Pruebas | JUnit 5.11 |
