# Desarrollo con PostgreSQL y Neon


**Datos mock — actualización 2026-10-02:** [Datos de prueba locales y login mock](Datos-de-prueba-locales) explica el login ya fusionado y el ejemplo mínimo local. El paquete demo #33 sigue sin fusionar.
Estado al 2026-09-11: implementación local en [PR29](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/29), fusionada en `dev`. Los comandos siguientes corresponden a `dev`. El núcleo del esquema aprobado ([PR31](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/31)) y el smoke check de solo lectura ([PR32](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/32)) también están fusionados en `dev`.

## Recorrido para clase

El [recorrido reproducible, con todos los comandos](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-walkthrough.md)
cubre arranque local, creación de una categoría sintética, cambio de modelo,
migración, consulta, pruebas y detención de servicios conservando los datos.
Usa una copia local; el campo de ejemplo no es un cambio aprobado del esquema.

[PR47](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/47)
corrige la limpieza de las pruebas de migraciones para que agregar un campo
nuevo no deje el esquema de pruebas en una versión antigua. Actualiza `dev`
antes de empezar; el recorrido no necesita parches locales adicionales.

## Preparar Mac, Linux o Windows

Los comandos de esta guía son los mismos en los tres sistemas; cambia la preparación:

| Sistema | Preparación |
| --- | --- |
| **macOS** | Usa Terminal. Instala Git y Make (disponibles con las herramientas de línea de comandos de Xcode: `xcode-select --install`) y abre Docker Desktop. |
| **Linux** | Usa tu terminal. Instala Git, Make y Docker Engine con el plugin Docker Compose, o Docker Desktop. Tu usuario debe poder ejecutar `docker info`. |
| **Windows** | Usa una terminal de **WSL 2** con Git y Make instalados dentro de WSL. Abre Docker Desktop y activa la integración con esa distribución. Ejecuta los comandos dentro de WSL. |

Comprueba antes de clonar:

```sh
git --version
make --version
docker compose version
docker info
```

Si `docker info` falla, inicia Docker y revisa su integración/permisos antes de continuar. Si sólo tienes el binario `docker-compose`, comprueba `docker-compose version` y úsalo en lugar de `docker compose` en los comandos explícitos. Los targets `make` detectan ambos.

No necesitas instalar Python ni PostgreSQL en tu computadora: corren en contenedores. Tampoco necesitas cuenta, API key ni credenciales de Neon para desarrollar localmente. La primera construcción necesita Internet para descargar imágenes y dependencias.

El recorrido completo se validó en **macOS con contenedores Linux**. No se ejecutó una prueba completa en Windows/WSL2 ni en un host Linux; esto no equivale a una validación en los tres sistemas.

## Primera vez

Cada integrante utiliza PostgreSQL 18 local en Docker, con datos independientes de los ambientes compartidos.

```sh
git clone -b dev https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend.git
cd GreenITESO-Backend
make init-local
```

`make init-local` crea `.env` si no existe y conserva una configuración previa. **Antes de arrancar**, revisa los puertos en `.env`: si 8000 o 5432 están ocupados, cambia `APP_PORT` y/o `POSTGRES_PORT` por puertos libres (por ejemplo, 18480 y 15492).

```sh
make compose-up
```

Conserva esa terminal abierta. En otra terminal, entra al mismo repositorio:

```sh
make migrate
make db-smoke
make test
```

Espera `DB_SMOKE OK`. En el ensayo documentado pasaron 28 pruebas; el número puede crecer. `ssl_cliente: inactivo` es esperado en esta base local. El servidor base todavía no incluye el producto completo, login ni un catálogo precargado.

## Al volver a trabajar

Inicia Docker y ejecuta `make compose-up` desde el repositorio. Después de actualizar tu rama con los cambios del equipo, ejecuta `make migrate` desde una segunda terminal y comprueba `make db-smoke` y `make test`.

Para detener los servicios:

```sh
make compose-down
```

Los datos permanecen en el volumen local. No uses `down -v` ni borres el volumen para actualizar el esquema.

## Seguir el video y practicar

El video breve a **1.5×** contiene el mismo recorrido validado, con audio y subtítulos acelerados juntos. Puedes pausarlo y copiar los comandos del [recorrido completo](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-walkthrough.md): incluye la categoría de ejemplo, el cambio de modelo, la migración, la consulta y cómo cerrar el ejercicio sin dejar modelo y base descoordinados. El archivo de video se comparte por separado; no está alojado en esta wiki.

El ejemplo es local: no envíes su campo `display_order` como cambio aprobado del esquema. La guía explica cómo conservar el ejercicio completo o revertirlo de forma segura.

[Más detalles y solución de problemas](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-development.md).

## Ambientes y conexiones

- Local/CI: PostgreSQL18 desechable, sin secretos cloud.
- Neon tiene ramas dev, staging y production separadas; esto no significa que los servicios cloud estén desplegados. El runtime usa URL pooled con rol app; las migraciones usan URL directa con rol migrador.
- Settings requieren `DJANGO_ENV`, `DJANGO_DEPLOYED`, `DJANGO_CONNECTION_ROLE`, clave Django, hosts y URL. Fallan al inicio si falta configuración.
- La zona horaria es America/Mexico_City y los timestamps son conscientes de zona. El comportamiento del límite diario está pendiente de ratificar P10 e implementar el servicio.

## Al cambiar un modelo

1. Coordina ownership: E2 accounts (usuario/perfil/clanes), E1 actions (catálogo/registros/contribuciones), E3 campaigns.
2. Genera y revisa la migración en tu rama local; incluye archivo de migración en el mismo PR que el modelo.
3. Aplica localmente y ejecuta tests PostgreSQL y `make makemigrations-check`.
4. Si aparecen dos hojas compatibles, revisa ambas y agrega una migración merge. No borres/re-escribas migraciones ya aplicadas ni uses `--fake` para ocultar el problema.

[Ensayo reproducible de conflicto y resolución](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/migration-conflict-rehearsal.md): probado con PostgreSQL18; ambas columnas y migraciones de datos sobreviven al merge. La comunicación de este flujo a los tres equipos sigue pendiente.

## Qué hará CI/CD

CI valida modelos/migraciones y pruebas contra PostgreSQL18. El [pipeline propuesto en PR30](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/30) construye en dev y promueve el mismo digest a staging/production. Un Cloud Run Job aplica las migraciones antes de actualizar el servicio; si falla, no se despliega la nueva revisión. No hay migración inversa automática.

Este pipeline permanece en borrador: faltan configuración GCP, secretos e identidades y pruebas reales de despliegue. El esquema del diagrama 9 ya fue aprobado por Fernando. Las migraciones deben ser compatibles con la versión anterior que sigue atendiendo tráfico (expand/contract).

## Actualizar un checkout del borrador anterior

Ejecuta `make migrate` después de actualizar tu rama. Las migraciones conservan filas existentes y convierten `validation_mode=DECLARATIVE_BUTTON` a `validation_type=NONE`; `PHOTO` permanece igual. La FK física de Mission pasa a `action_master_id` y la relación Python sigue llamándose `action`. No borres el volumen local para actualizar el esquema.

El comando `db_smoke` verifica conectividad, migraciones y lecturas ORM dentro de una transacción de solo lectura. Consulta [la guía del comando](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-smoke.md). La evidencia publicada del 2026-09-12 registró en Neon dev/staging 21 tablas y 31 migraciones por rama, sin migraciones pendientes, db_smoke correcto con rol app pooled y grants verificados después de migrar. No se repitió la verificación SQL en la revisión de onboarding del 2026-09-14. Se ejecutó desde contenedores locales; Cloud Run y production siguen pendientes. [Evidencia del bootstrap](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/main/neon-db/docs/evidence/neon-schema-2026-09-11.md).


## Despliegues mientras GCP está pendiente

[PR35](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/35)
está fusionado: los despliegues automáticos se omiten mientras
`CLOUD_DEPLOYMENT_ENABLED` no sea `true`; los tests y linters siguen ejecutándose.
Activar la variable requiere primero completar la configuración GCP y revisar
el pipeline de PR30. El guard de configuración sigue protegiendo un despliegue
habilitado pero incompleto.

El 2026-09-14 la API lista GitHub Environments `dev`, `preprod`, `staging` y
`production` (además de `copilot`, herramienta). `preprod` existe también como
rama Git con workflow legacy. El listado Neon CLI confirma sólo `dev`, `staging`
y `production`: no hay rama Neon preprod. Un Environment de GitHub no demuestra
que exista un despliegue GCP. Hay que alinear callers y destinos antes de activar CD.


## Convención de nombres de tablas

[PR46](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/46)
está fusionado en `dev`: todas las tablas de dominio siguen
`<app>_<entidad_en_snake_case>`, por ejemplo `accounts_user_profile`,
`actions_action_log` y `campaigns_user_mission_progress`.
[Mapa completo](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-development.md#nombres-canónicos-de-tablas).

Después de actualizar tu checkout, ejecuta `make migrate`. Las migraciones
renombran las tablas existentes conservando filas y relaciones; no borres el
volumen ni recrees la base. El código anterior no es compatible con una base
ya renombrada: actualiza código y migraciones juntos. Las tablas internas de
Django y las relaciones automáticas de permisos mantienen sus nombres.

La evidencia publicada del 2026-09-12 registró los renombres aplicados en Neon
dev/staging, conservando 21 tablas y sus permisos, con 31 migraciones por
ambiente. Es evidencia fechada; no una nueva consulta SQL del estado cloud actual.
[Evidencia](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Infra/blob/main/neon-db/docs/evidence/domain-table-names-2026-09-12.md).


## Preparación para clase — 2026-09-14

La corrección de tests y guía de PR47/48 están en `dev` y fueron promovidas a
`preprod` por [PR49](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/49).
Ambas ramas tienen el mismo contenido de archivos. Los tests y linters del
[merge en preprod](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/actions/runs/34929441282)
pasaron; el deploy se omitió por la configuración opt-in.

El ensayo del [recorrido](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-walkthrough.md)
desde clon público y base nueva pasó 28 tests antes del cambio de ejemplo,
después de migrarlo y después de revertirlo. La fila sintética se conservó.
La guía incluye los comandos de seed/consulta y el cierre seguro del ejercicio.
Windows/WSL2 y un host Linux no se ensayaron directamente: la ejecución verificada fue macOS con
contenedores Linux. Los recuentos y tiempos son una referencia de esta revisión.

Para empezar a programar, clona `dev`. No existe una rama Git `staging`; la rama
Neon staging es independiente de Git. No se aplicaron migraciones cloud ni se
habilitó GCP para preparar el video. El seed oficial, la recuperación y el
pipeline de despliegue siguen separados del ejercicio local.
