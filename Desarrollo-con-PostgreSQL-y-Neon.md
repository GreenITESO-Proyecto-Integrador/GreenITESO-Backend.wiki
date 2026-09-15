# Desarrollo con PostgreSQL y Neon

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

## Primera vez

Cada integrante utiliza PostgreSQL18 local en Docker. No necesita cuenta Neon, credenciales compartidas ni acceso a producción para programar o ejecutar pruebas.

```bash
git clone https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend.git
cd GreenITESO-Backend
git checkout dev
cp .env.example .env
make compose-up
```

Conserva esa terminal abierta. En otra terminal, desde el mismo repositorio:

```bash
make migrate
make test
```

Requisitos: Docker en ejecución y Docker Compose (plugin `docker compose` o binario `docker-compose`), Git y Make. Cambia APP_PORT/POSTGRES_PORT en `.env` si esos puertos están ocupados. `dev` incluye las tablas del núcleo de dominio. Aún faltan los servicios de negocio y login; el catálogo de demostración permanece en PR33 como borrador local. No interpretar el servidor base como producto completo.

[Guía completa, comandos y solución de problemas](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/dev/docs/database-development.md).

## Ambientes y conexiones

- Local/CI: PostgreSQL18 desechable, sin secretos cloud.
- Dev desplegado, staging y production: ramas Neon separadas. El runtime usa URL pooled con rol app; las migraciones usan URL directa con rol migrador.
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
Windows/WSL2 no se ensayó directamente: la ejecución verificada fue macOS con
contenedores Linux. Los recuentos y tiempos son una referencia de esta revisión.

Para empezar a programar, clona `dev`. No existe una rama Git `staging`; la rama
Neon staging es independiente de Git. No se aplicaron migraciones cloud ni se
habilitó GCP para preparar el video. El seed oficial, la recuperación y el
pipeline de despliegue siguen separados del ejercicio local.
