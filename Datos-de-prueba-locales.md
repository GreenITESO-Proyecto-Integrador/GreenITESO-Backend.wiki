# Datos de prueba locales y login mock

Comprobado el **2026-10-02**, sobre Backend `dev` en [`c8e7385`](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/tree/c8e73855b294746d16c17f7179e07f427f40ba02).

## Disponibilidad

| Recurso | Estado | Qué puede usar el equipo |
| --- | --- | --- |
| Login mock local | [PR #124](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/124) fusionada | Crear usuarios ficticios y obtener JWT para probar la API sin Microsoft. |
| Catálogo mínimo local | Modelos/API en `dev`; ejemplo manual comprobado abajo | Una categoría y una acción sintéticas. No vienen precargadas. |
| Paquete completo de catálogo/datos demo | [PR #33](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/pull/33) abierta y **sin fusionar**; un check de Django tests fallido sobre `a8e0807` | `bootstrap_dev` y el importador todavía no están en `dev`. La fixture canónica APPROVED sigue pendiente de aprobación de Producto/E2. |
| Datos en entorno compartido/cloud | No comprobados en esta revisión | Esta guía no anuncia datos disponibles en Neon ni en un backend desplegado. |

**Sí se puede trabajar con usuarios mock y un catálogo mínimo local. El paquete demo completo todavía no está fusionado.** Cada compañero crea sus filas en su propio PostgreSQL; una rama Git no transporta datos.

## Arranque local

Requisitos: Git, Docker con Compose y `make`. Windows puede usar WSL2 con integración de Docker.

```sh
git clone -b dev https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend.git
cd GreenITESO-Backend
make init-local
make compose-up
```

Si ya tienes un clon, actualiza tu rama con `dev` preservando tus cambios. Revisa `.env`: `init-local` conserva el archivo existente. Usa `DJANGO_ENV=dev`, `DJANGO_DEPLOYED=false`, `DJANGO_CONNECTION_ROLE=app` y `MICROSOFT_AUTH_MODE=mock`, con PostgreSQL local como en `.env.example`. Cambia `APP_PORT` y `POSTGRES_PORT` si están ocupados.

En otra terminal dentro del repositorio:

```sh
make migrate
make makemigrations-check
```

Mock se rechaza en ambientes desplegados, staging/production y con un host de base distinto de `localhost`, `127.0.0.1`, `::1` o `db`. No requiere credenciales Microsoft/Neon.

## Usuarios ficticios

Con el puerto predeterminado 8000:

```sh
curl -sS -X POST http://127.0.0.1:8000/api/v1/auth/login/ \
  -H 'Content-Type: application/json' \
  -d '{"id_token":"mock:mock-alumna01@iteso.mx","access_token":""}'

curl -sS -X POST http://127.0.0.1:8000/api/v1/auth/login/ \
  -H 'Content-Type: application/json' \
  -d '{"id_token":"mock:mock-alumno02@iteso.mx","access_token":""}'
```

La respuesta contiene `access`, `refresh`, `user` y `created`. Sustituye `TU_ACCESS` por el valor de `access` recibido localmente; no publiques tokens en wiki, commits o comentarios.

```sh
curl -sS http://127.0.0.1:8000/api/v1/users/me/ \
  -H 'Authorization: Bearer TU_ACCESS'
curl -sS http://127.0.0.1:8000/api/v1/profile/me/ \
  -H 'Authorization: Bearer TU_ACCESS'
```

Repetir el login con el mismo email conserva su usuario y devuelve `created: false`. En una configuración nueva estos personajes tienen rol `STUDENT`; los claims mock no conceden permisos de administrador. No uses datos personales reales. Los usuarios `demo-XX@example.invalid` previstos por #33 no pueden iniciar sesión por este endpoint: exige `@iteso.mx`.

## Catálogo mínimo sintético

**Los 10 puntos siguientes son ficticios para desarrollo, no un catálogo aprobado ni una decisión de Producto.** Ejecuta solo en tu base local:

```sh
docker compose exec -T app python app/manage.py shell <<'PY'
from green_iteso.actions.models import ActionCategory, ActionMaster
category, _ = ActionCategory.objects.get_or_create(
    code="DEV_MOCK_WIKI", defaults={"name": "Pruebas locales"}
)
action, created = ActionMaster.objects.get_or_create(
    code="DEV_MOCK_WIKI_NONE",
    defaults={
        "category": category,
        "name": "Acción sintética local",
        "description": "Ejemplo ficticio para desarrollo; no es catálogo aprobado.",
        "points": 10,
        "daily_limit": 1,
        "validation_type": ActionMaster.ValidationType.NONE,
        "is_active": True,
    },
)
print(action.code, action.points, action.validation_type, "created=", created)
PY
```

Si tu instalación usa el binario separado, sustituye `docker compose` por `docker-compose`. Repetir este ejemplo conserva filas y ediciones existentes, sin duplicarlas.

```sh
curl -sS http://127.0.0.1:8000/api/v1/actions/ \
  -H 'Authorization: Bearer TU_ACCESS'
```

En una base nueva incluye `DEV_MOCK_WIKI_NONE`, con 10 puntos y validación `NONE`. Sirve para probar lectura de catálogo y perfil; **no crea clanes, membresías, campañas, misiones, badges, registros ni saldos**. Registrar acciones requiere además configurar el clan institucional del perfil; ese recorrido no está resuelto por este ejemplo. Para el paquete completo, seguir #33.

## Verificación y cierre

Se aplicaron las migraciones en PostgreSQL 18 vacío y se ejecutó Django con Python 3.14. Por HTTP se comprobaron dos primeros logins (`created: true`), repetición con el mismo ID (`created: false`) y respuestas 200 de usuario, perfil y catálogo. El ejemplo de catálogo se ejecutó dos veces: creación y repetición sin duplicados. Pasaron **26 pruebas** de proveedor mock, endpoint de login y restricciones de configuración.

La configuración de Compose pasó `docker-compose config --quiet`. El ensayo HTTP usó Python local y PostgreSQL en contenedor; no se reconstruyó toda la imagen Compose. Windows/WSL2 no se ensayó directamente.

```sh
make compose-down
```

Detiene servicios y conserva el volumen. No borres el volumen de otro checkout.

Fuentes: [autenticación local](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/c8e73855b294746d16c17f7179e07f427f40ba02/docs/auth-microsoft-entra.md#desarrollo-local-sin-un-registro-real), [configuración](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/c8e73855b294746d16c17f7179e07f427f40ba02/.env.example), [modelos de catálogo](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/c8e73855b294746d16c17f7179e07f427f40ba02/app/green_iteso/actions/models.py), [recorrido de base de datos](https://github.com/GreenITESO-Proyecto-Integrador/GreenITESO-Backend/blob/c8e73855b294746d16c17f7179e07f427f40ba02/docs/database-walkthrough.md).
