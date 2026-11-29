# Contribución

ideacom IDS usa un flujo con dos ramas principales y **una rama por cada cambio**. Todo cambio entra a `develop` por **pull request**, con Drone CI en verde. El resumen también está en [CONTRIBUTING.md](https://github.com/AL07075185/ideacom-ids/blob/develop/CONTRIBUTING.md).

| Rama | Contenido |
|---|---|
| `master` | Solo versiones liberadas, marcadas con etiquetas (`v1.1.0-beta`, `v1.1.0-rc.1`, `v1.1.0`) |
| `develop` | Integración del trabajo en curso; rama por defecto |
| `feature/…`, `fix/…`, `docs/…` | Una rama por issue; se integra a `develop` con pull request |

## 1. Clonar el repositorio

```bash
git clone https://github.com/AL07075185/ideacom-ids.git
cd ideacom-ids
git checkout develop
```

Si no tienes permiso de escritura, primero haz un **fork** en GitHub y clona tu copia.

## 2. Elegir o crear un issue

Todo cambio parte de un issue. Si no existe, créalo con una de las plantillas: **Requerimiento**, **Tarea** o **Error**. Llena las secciones **Descripción**, **Análisis** y **Solución**, y asigna etiquetas (tipo, elemento y prioridad) y milestone.

## 3. Crear una rama desde develop

| Tipo de cambio | Nombre |
|---|---|
| Funcionalidad nueva | `feature/<id>-<descripcion-corta>`, por ejemplo `feature/rf-pw-06-mapa` |
| Corrección | `fix/<id>-<descripcion-corta>` |
| Documentación | `docs/<tema>` |

```bash
git checkout develop && git pull
git checkout -b feature/rf-pw-06-mapa
```

## 4. Programar, probar y hacer commit

```bash
mvn -B clean verify          # todas las pruebas deben pasar
git add -A
git commit -m "Agrega el color por estado al mapa de red (RF-PW-06)"
git push -u origin feature/rf-pw-06-mapa
```

Reglas:
- Mensajes de commit en español y en imperativo.
- Nunca subas credenciales, `agente.properties` reales, la carpeta `datos` del agente, respaldos JSON, carpetas `target/` ni datos de clientes.
- Si agregas lógica de negocio, agrega su prueba JUnit.

## 5. Enviar el pull request a develop

Desde GitHub (**Compare & pull request**) o con la CLI:

```bash
gh pr create --base develop --fill
```

La plantilla del pull request pide:
- qué cambia y por qué;
- la lista de cambios;
- `Closes #<número>` con los issues que cierra, para que se cierren solos al fusionar;
- la casilla de pruebas: `mvn -B clean verify` en verde y sin credenciales.

## 6. Esperar la revisión y el merge

1. **Drone CI** compila y ejecuta las pruebas en el push y en el pull request. Los dos chequeos deben quedar en verde.
2. El cambio se revisa; si hay comentarios, corrige en la misma rama y vuelve a hacer push.
3. Se fusiona con **Merge pull request**. El issue se cierra y Zube mueve la tarjeta a **Terminado**.

![Pull requests con los chequeos de Drone](imagenes/pull-requests.png)

## 7. Liberar una versión (mantenedores)

1. Pull request de `develop` a `master` con el milestone de la etapa (Beta, RC o GA), con Drone en verde.
2. Etiqueta anotada sobre `master` y release en GitHub con los WAR y el JAR adjuntos:

```bash
git checkout master && git pull
git tag -a v1.2.0 -m "ideacom IDS v1.2.0" && git push origin v1.2.0
gh release create v1.2.0 --verify-tag --generate-notes ids-api/target/ids-api.war ids-web/target/ids-web.war ids-agente/target/ids-agente.jar
```

3. Actualiza `develop` con `master` (`git merge --ff-only origin/master`).

## Herramientas del proyecto

| Herramienta | Para qué |
|---|---|
| GitHub Issues y Milestones | Requerimientos, tareas y etapas |
| Zube | Tablero Kanban y sprints sincronizados con los issues |
| Drone CI | Compilación y pruebas JUnit en cada push y pull request |
