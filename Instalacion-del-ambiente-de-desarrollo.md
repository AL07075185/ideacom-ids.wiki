# Instalación del ambiente de desarrollo

Esta guía deja ideacom IDS corriendo en tu computadora, con GlassFish y MySQL locales, para programar y probar. Revisa antes los [Requerimientos](Requerimientos).

## 1. Clonar el repositorio

```bash
git clone https://github.com/AL07075185/ideacom-ids.git
cd ideacom-ids
git checkout develop
```

`develop` es la rama de trabajo; `master` solo tiene versiones liberadas.

## 2. Compilar

```bash
mvn -B clean package
```

Compila los cuatro módulos, ejecuta las pruebas JUnit y genera:

| Archivo | Módulo |
|---|---|
| `ids-api/target/ids-api.war` | API REST y reporte |
| `ids-web/target/ids-web.war` | Panel web |
| `ids-agente/target/ids-agente.jar` | Agente |

Para abrirlo en un IDE, abre la carpeta raíz como proyecto Maven (NetBeans: *File → Open Project*; IntelliJ: *Open* sobre el `pom.xml` raíz).

## 3. Base de datos

```bash
mysql -u root -p < db/schema.sql              # crea la base ideacom_ids y sus 9 tablas
mysql -u root -p < db/datos-iniciales.sql     # roles, configuración, administrador y sitio de prueba
mysql -u root -p < db/crear-usuario-bd.sql    # usuario ids con permisos mínimos
```

El usuario `ids` se crea con la contraseña `CambiaEstaClave_2026`. Para desarrollo local está bien; **en producción usa una contraseña aleatoria** (ver [Instalación en producción](Instalacion-en-produccion)).

> Si ya tenías una base creada con una versión anterior al 1.1, ejecuta una sola vez `db/migraciones/001-ipv6-y-acentos.sql`. En una base nueva no hace falta.

## 4. GlassFish

Descarga [GlassFish 8](https://glassfish.org/download_gf8.html) y el driver [MySQL Connector/J](https://dev.mysql.com/downloads/connector/j/). Después ejecuta el script del repositorio, que copia el driver, crea el pool `idsPool` y el recurso `jdbc/idsDS`, y despliega los dos WAR:

```bash
# Linux / macOS
deploy/glassfish/configurar-glassfish.sh /ruta/glassfish8 /ruta/mysql-connector-j-9.x.jar
```

```bat
:: Windows
deploy\glassfish\configurar-glassfish.bat C:\glassfish8 C:\ruta\mysql-connector-j-9.x.jar
```

`asadmin` necesita Java 21 en el `PATH` o en `JAVA_HOME`.

<details>
<summary><b>Alternativa sin script (por ejemplo, GlassFish administrado desde NetBeans)</b></summary>

1. Copia `mysql-connector-j-*.jar` a `glassfish/domains/domain1/lib/` y reinicia GlassFish.
2. En la consola `http://localhost:4848` → *Resources → JDBC → JDBC Connection Pools → New*:
   nombre `idsPool`, tipo `javax.sql.DataSource`, clase `com.mysql.cj.jdbc.MysqlDataSource`.
   En *Additional Properties* agrega `url`, `user` y `password` con los valores de `deploy/glassfish/glassfish-resources.xml`. Presiona **Ping**.
3. *JDBC Resources → New*: `jdbc/idsDS` sobre `idsPool`.
4. Despliega `ids-api.war` e `ids-web.war` (*Applications → Deploy*). Las rutas `/ids-api` e `/ids-web` las fija `WEB-INF/glassfish-web.xml`.
</details>

## 5. Entrar al panel

Abre **http://localhost:8080/ids-web/** y entra con el administrador de prueba:

| Campo | Valor |
|---|---|
| Correo | `admin@domain.local` |
| Contraseña | `Admin123!` |

Cámbiala en *Administración → Usuarios* aunque sea un ambiente local.

## 6. Probar con un agente local

```bash
cp deploy/agente/agente.properties.ejemplo agente.properties
# deja api.url=http://localhost:8080/ids-api/api/v1, codigo.alta=IDS-DEMO-2026 y perfil=local
java -jar ids-agente/target/ids-agente.jar agente.properties
```

El equipo aparece en *Dispositivos* como **PENDIENTE**; apruébalo y empieza a reportar. Para probar desde otras máquinas o VM, revisa [Pruebas](Pruebas#3-pruebas-funcionales-con-máquinas-virtuales).

## Estructura del repositorio

```
ideacom-ids/
├── ids-common/   reglas de estado, cálculo de disponibilidad y DTO compartidos
├── ids-api/      API REST (JAX-RS, JPA, CDI, EJB timer), reporte Servlet + JSP
├── ids-web/      panel web (HTML, JavaScript, Bootstrap)
├── ids-agente/   agente de monitoreo (Java estándar, sin dependencias)
├── db/           esquema, datos iniciales, usuario de la base y migraciones
├── deploy/       GlassFish, Nginx e instaladores del agente
├── docs/         contrato de la API, modelo de datos, roadmap y diagramas
├── .drone.yml    pipeline de integración continua
└── pom.xml       proyecto Maven padre
```

Documentación técnica complementaria en el repositorio:
- [Contrato de la API y reglas de negocio](https://github.com/AL07075185/ideacom-ids/blob/develop/docs/api-y-reglas.md)
- [Modelo de datos](https://github.com/AL07075185/ideacom-ids/blob/develop/docs/modelo-datos.md)
