# Software Design Document (SDD) — GreenITESO

**Proyecto:** GreenITESO · Plataforma de Gamificación e Impacto Ambiental

**Curso:** Proyecto Integrador de Desarrollo de Software (Otoño 2026)

**Estatus:** Versión 1.0 — Especificación Técnica de Arquitectura y Contratos API REST (Sincronizado con SRS v2.7, ERD v2.3 y SPMP v1.0)

**Stack de Tecnología:** Backend Python (Django REST Framework) | Frontend React + Vite (PWA Mobile-First) | Base de Datos PostgreSQL

## 1. Arquitectura General y Decisiones Técnicas

### 1.1 Patrón Arquitectónico

GreenITESO utiliza una arquitectura desacoplada **SPA/PWA + API RESTful**:

- **Backend:** Monolito modular en Django REST Framework (DRF) estructurado en 3 aplicaciones internas (`apps.identity`, `apps.actions`, `apps.campaigns`).
- **Frontend:** Single Page Application en React empaquetada con Vite, estructurada como PWA instalable con almacenamiento local de Application Shell.
- **Base de Datos:** PostgreSQL con ORM de Django y soporte de transacciones ACID (`django.db.transaction.atomic()`).

### 1.2 Seguridad, Autenticación y JWT

- **Autenticación Institucional:** Simulación de OAuth 2.0 para el dominio `@iteso.mx` en entornos de desarrollo/evaluación.
- **Manejo de Tokens:** JSON Web Tokens (JWT) emitidos por `djangorestframework-simplejwt`.
- **Almacenamiento en Cliente:** Encabezado HTTP `Authorization: Bearer <access_token>`. El token se almacena en `localStorage` de la PWA.
- **Expiración:** Token de acceso de 60 minutos; token de refresco de 7 días.

### 1.3 Almacenamiento de Multimedia y Archivos

- **Evidencias Fotográficas:** Carga de imágenes ($\le 5\text{ MB}$) mediante peticiones `multipart/form-data`.
- **Abstracción:** Uso de `django-storages` para abstraer el almacenamiento en AWS S3 o Azure Blob Storage sin cambiar código de aplicación.

## 2. Estándar Global de Manejo de Errores y Respuestas API

Todas las respuestas de error en la API REST de GreenITESO siguen una estructura uniforme en formato JSON:

### 2.1 Estructura del Payload de Error

```
{
  "error": {
    "code": "LIMIT_EXCEEDED",
    "message": "Has alcanzado el límite diario permitido para esta acción sustentable.",
    "details": {
      "daily_limit": 1,
      "reset_at": "2026-09-01T00:00:00Z"
    }
  }
}
```

### 2.2 Códigos HTTP y Códigos de Negocio

- **400 Bad Request (`VALIDATION_ERROR`):** Datos de entrada inválidos o faltantes.
- **401 Unauthorized (`UNAUTHENTICATED`):** Token JWT no proporcionado o expirado.
- **403 Forbidden (`PERMISSION_DENIED`):** El usuario no tiene el rol necesario (`User.role` o `ClanMembership.role`).
- **404 Not Found (`RESOURCE_NOT_FOUND`):** El recurso solicitado no existe.
- **429 Too Many Requests (`LIMIT_EXCEEDED`):** Límite diario de acción alcanzado (`BR-05`).
- **500 Internal Server Error (`SERVER_ERROR`):** Error no controlado en el servidor.

## 3. Especificación de Contratos de API REST (`/api/v1/`)

### 3.1 Módulo 1: Identidad, Accesos y Clanes (Equipo 2)

#### 1. Autenticación Simulación OAuth `@iteso.mx`

- **Endpoint:** `POST /api/v1/auth/login/`
- **Descripción:** Valida credenciales o token simulado de correo `@iteso.mx` y retorna JWT.
- **Request Body:**

JSON

```
{
  "email": "estudiante@iteso.mx",
  "provider_token": "simulated_oauth_token_12345"
}
```

- **Response (200 OK):**

JSON

```
{
  "access": "eyJhbGciOi...",
  "refresh": "eyJhbGciOi...",
  "user": {
    "id": "a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11",
    "email": "estudiante@iteso.mx",
    "first_name": "Ana",
    "last_name": "García",
    "role": "STUDENT"
  }
}
```

#### 2. Consultar Perfil Ecológico del Usuario

- **Endpoint:** `GET /api/v1/profile/me/`
- **Headers:** `Authorization: Bearer <token>`
- **Response (200 OK):**

JSON

```
{
  "user_id": "a0eebc99-9c0b-4ef8-bb6d-6bb9bd380a11",
  "total_points": 450,
  "current_streak": 5,
  "institutional_clan": {
    "id": 1,
    "name": "Ingeniería de Software"
  },
  "active_private_clan": {
    "id": 12,
    "name": "Las Ranas"
  }
}
```

#### 3. Seleccionar Clan Privado Activo

- **Endpoint:** `PATCH /api/v1/profile/active-clan/`
- **Request Body:**

JSON

```
{
  "clan_id": 12
}
```

- **Response (200 OK):**

JSON

```
{
  "message": "Clan privado activo actualizado exitosamente.",
  "active_private_clan_id": 12
}
```

#### 4. Crear Clan Privado

- **Endpoint:** `POST /api/v1/clans/`
- **Descripción:** Crea un clan privado. Asigna automáticamente el rol contextual `LEADER` al creador en `ClanMembership`.
- **Request Body:**

JSON

```
{
  "name": "Eco Warriors",
  "description": "Grupo de impacto de campus central",
  "privacy": "PUBLIC",
  "access_code": ""
}
```

- **Response (201 Created):**

JSON

```
{
  "id": 45,
  "name": "Eco Warriors",
  "type": "PRIVATE",
  "privacy": "PUBLIC",
  "total_points": 0,
  "created_at": "2026-09-01T10:00:00Z"
}
```

#### 5. Unirse a un Clan Privado

- **Endpoint:** `POST /api/v1/clans/{clan_id}/join/`
- **Request Body (Opcional si es código de acceso):**

JSON

```
{
  "access_code": "ECO2026"
}
```

- **Response (200 OK):**

JSON

```
{
  "message": "Te has unido al clan exitosamente.",
  "role": "MEMBER"
}
```

### 3.2 Módulo 2: Catálogo de Acciones, Puntos y Gamificación (Equipo 1)

#### 1. Listar Catálogo Maestro de Acciones

- **Endpoint:** `GET /api/v1/actions/`
- **Response (200 OK):**

JSON

```
[
  {
    "id": 10,
    "name": "Uso de Bicicleta",
    "category": "Movilidad Verde",
    "points": 50,
    "validation_type": "DECLARATIVE_BUTTON",
    "daily_limit": 1,
    "co2_kg_factor": "1.250",
    "water_liters_factor": "0.000",
    "plastic_kg_factor": "0.000"
  }
]
```

#### 2. Registrar Ejecución de Acción (Declarativa o Fotográfica)

- **Endpoint:** `POST /api/v1/actions/logs/`
- **Content-Type:** `multipart/form-data`
- **Form Parameters:**
    - `action_id`: 10
    - `evidence_photo`: (archivo binario, opcional según `validation_type`)
    - `is_shared_publicly`: `true`
- **Response (201 Created):**

JSON

```
{
  "id": 1050,
  "action_name": "Uso de Bicicleta",
  "points_awarded": 50,
  "validation_status": "APPROVED",
  "created_at": "2026-09-01T14:30:00Z",
  "user_total_points": 500
}
```

#### 3. Escanear Token de Código QR (Fase Beta)

- **Endpoint:** `POST /api/v1/qr/scan/`
- **Descripción:** Procesa el escaneo de un QR dinámico expuesto con caducidad de $30\text{ s}$.
- **Request Body:**

JSON

```
{
  "token": "qr_token_hash_987654321"
}
```

- **Response (200 OK):**

JSON

```
{
  "message": "Asistencia a evento verde validada exitosamente.",
  "action_name": "Asistencia a Taller de Compostaje",
  "points_awarded": 100
}
```

#### 4. Consultar Rankings / Leaderboards

- **Endpoint:** `GET /api/v1/rankings/?type=INSTITUTIONAL`
- **Query Parameters:** `type` = `INDIVIDUAL` | `PRIVATE_CLAN` | `INSTITUTIONAL`
- **Response (200 OK):**

JSON

```
{
  "ranking_type": "INSTITUTIONAL",
  "results": [
    {
      "rank": 1,
      "clan_name": "Ingeniería de Software",
      "total_points": 15400
    },
    {
      "rank": 2,
      "clan_name": "Arquitectura",
      "total_points": 12300
    }
  ]
}
```

### 3.3 Módulo 3: Campañas, Feed, Comunicaciones y Dashboards (Equipo 3)

#### 1. Listar Campañas Activas y Misiones

- **Endpoint:** `GET /api/v1/campaigns/?status=IN_PROGRESS`
- **Response (200 OK):**

JSON

```
[
  {
    "id": 5,
    "title": "Reto Cero Plásticos ITESO",
    "type": "GLOBAL",
    "status": "IN_PROGRESS",
    "start_date": "2026-09-01T00:00:00Z",
    "end_date": "2026-09-30T23:59:59Z",
    "missions": [
      {
        "id": 12,
        "action_name": "Uso de Termo Reutilizable",
        "target_count": 10,
        "user_current_count": 4,
        "is_completed": false
      }
    ]
  }
]
```

#### 2. Crear Campaña de Clan (Por Líder de Clan)

- **Endpoint:** `POST /api/v1/campaigns/`
- **Descripción:** Permite a un usuario con `ClanMembership.role == 'LEADER'` crear una campaña para su clan.
- **Request Body:**

JSON

```
{
  "title": "Torneo Interno Reciclaje Ranas",
  "target_clan_id": 12,
  "start_date": "2026-09-05T00:00:00Z",
  "end_date": "2026-09-20T23:59:59Z",
  "missions": [
    {
      "action_id": 14,
      "target_count": 5
    }
  ]
}
```

- **Response (201 Created):**

JSON

```
{
  "id": 18,
  "title": "Torneo Interno Reciclaje Ranas",
  "status": "PROMOTION",
  "created_at": "2026-09-01T16:00:00Z"
}
```

#### 3. Consultar Dashboard ITESO Impact (Métricas Campus)

- **Endpoint:** `GET /api/v1/dashboards/iteso-impact/`
- **Response (200 OK):**

JSON

```
{
  "total_co2_kg_avoided": 3450.75,
  "total_water_liters_saved": 12800.0,
  "total_plastic_kg_avoided": 450.2,
  "total_actions_logged": 8920
}
```

#### 4. Panel de Auditoría de Fotografías (Admin)

- **Endpoint:** `POST /api/v1/admin/audit/{action_log_id}/`
- **Descripción:** Permite al Admin aprobar o rechazar una evidencia. Si se rechaza, descuenta atómicamente los puntos (`FR-VAL-02`).
- **Request Body:**

JSON

```
{
  "status": "REJECTED",
  "rejection_reason": "La imagen no muestra un termo reutilizable claro."
}
```

- **Response (200 OK):**

JSON

```
{
  "message": "Auditoría registrada. Puntos deducidos y notificación emitida.",
  "action_log_id": 1050,
  "deducted_points": 50
}
```

## 4. Diagrama de Flujo del Proceso Atómico de Acreditación de Puntos

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuario (React PWA)
    participant API as Django REST API
    participant DB as PostgreSQL (Transaction Block)

    U->>API: POST /api/v1/actions/logs/ (Acción ID, Evidencia)
    API->>DB: Verificar Límite Diario (BR-05)
    alt Límite Excedido
        DB-->>API: Conteo diario >= límite
        API-->>U: 429 Too Many Requests (LIMIT_EXCEEDED)
    else Límite Permitido
        API->>DB: BEGIN TRANSACTION (ACID)
        DB->>DB: INSERT INTO ActionLog (...)
        DB->>DB: UPDATE UserProfile SET total_points += X
        DB->>DB: UPDATE Clan SET total_points += X (Institucional)
        DB->>DB: UPDATE Clan SET total_points += X (Privado Activo)
        DB->>DB: UPDATE UserMissionProgress SET current_count += 1 (BR-09)
        API->>DB: COMMIT TRANSACTION
        API-->>U: 201 Created (Puntos sumados exitosamente)
    end
```