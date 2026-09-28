# Modelo Entidad-Relación (ER) y Arquitectura de Datos — GreenITESO

**Proyecto:** GreenITESO · Plataforma de Gamificación e Impacto Ambiental

**Curso:** Proyecto Integrador de Desarrollo de Software (Otoño 2026)

**Stack Backend:** Python / Django REST Framework (Django ORM) | Base de Datos: PostgreSQL

**Estatus:** Versión 2.4 — Flujo de aprobación de campañas globales (`approval_status`), unicidad de acción por campaña en misiones y alineación del Módulo 3 con la implementación (Django ORM)

## 1. Visión General de Arquitectura de Datos

El diseño de la base de datos de GreenITESO se rige bajo principios de **consistencia transaccional ACID** para el cómputo de puntos e impacto ecológico, **separación de dominios por equipo** y **preservación de integridad referencial mediante borrado lógico** (*soft delete*).

### 1.1 Mapeo de Propiedad de Datos por Equipo

- **Módulo 1 (Equipo 2 — Identidad & Clanes):** `User` (Django Base), `UserProfile`, `Clan`, `ClanMembership`.
- **Módulo 2 (Equipo 1 — Acciones & Gamificación):** `ActionCategory`, `ActionMaster`, `ActionLog`, `Badge`, `UserBadge`, `QRCodeToken`.
- **Módulo 3 (Equipo 3 — Campañas & Dashboards):** `Campaign`, `Mission`, `CampaignParticipant`, `UserMissionProgress`, `Post`, `Notification`.

## 2. Definición Detallada de Entidades por Módulo

### 2.1 Módulo 1: Identidad, Accesos y Clanes (Equipo 2)

#### `User` (Modelo Estándar / Extendible de Django)

Representa la cuenta de acceso institucional autenticada mediante OAuth `@iteso.mx`.

- `id` (PK, BigAutoField/UUID): Identificador único.
- nickname
- `email` (VarChar 255, Unique, Not Null): Correo institucional `@iteso.mx`.
- `first_name` (VarChar 150): Nombre del usuario.
- `last_name` (VarChar 150): Apellidos del usuario.
- `role` (Enum/VarChar 20, Default: `STUDENT`): **Rol Global del Sistema:** `STUDENT` (Estudiante), `STAFF` (Profesor/Colaborador), `ADMIN` (Administrador de Sustentabilidad ITESO).
- `is_active` (Boolean, Default: True): Estado de la cuenta.
- `date_joined` (DateTime): Fecha de registro.

#### `UserProfile` (Perfil Ecológico)

Extensión del usuario para métricas acumuladas, rachas y selecciones activas.

- `id` (PK, BigAutoField): Identificador del perfil.
- `user_id` (FK `User`, OneToOne, Unique, OnDelete: CASCADE): Relación directa con la cuenta de usuario.
- `institutional_clan_id` (FK `Clan`, Nullable, OnDelete: SET_NULL): Clan obligatorio según carrera/departamento (ej. *Ingeniería de Software*).
- `active_private_clan_id` (FK `Clan`, Nullable, OnDelete: SET_NULL): Clan privado activo seleccionado para recibir puntos de registros libres fuera de campaña (`BR-03`).
- `total_points` (BigInteger, Default: 0): Puntos individuales acumulados históricamente.
- `available_points` (BigInteger, Default: 0): Representa el saldo actual que el usuario puede gastar. Aumenta junto con total_points al hacer una acción, pero este sí disminuye al canjear recompensas.
- `current_streak` (Integer, Default: 0): Días consecutivos registrando al menos 1 acción sustentable.
- `last_action_date` (Date, Nullable): Última fecha en que el usuario registró una acción para cómputo de racha.

#### `Clan` (Facciones Institucionales y Privadas)

Representa los grupos organizados para colaboración y rankings.

- `id` (PK, BigAutoField): Identificador del clan.
- `name` (VarChar 100, Unique): Nombre del clan (ej. *Las Ranas*, *Ingeniería de Software*).
- `description` (Text, Nullable): Descripción o propósito del clan.
- `avatar_url` (VarChar 500, Nullable): Ruta de la imagen o avatar del clan.
- `type` (Enum/VarChar 20, Not Null): Tipo de clan: `INSTITUTIONAL` (Fijo/Carrera/Departamento) o `PRIVATE` (Creado por usuarios).
- `privacy` (Enum/VarChar 20, Default: `PUBLIC`): Visibilidad: `PUBLIC` o `PRIVATE_INVITE`.
- `total_points` (BigInteger, Default: 0): Marcador acumulado de puntos aportados por sus integrantes.
- `created_by_id` (FK `User`, Nullable, OnDelete: SET_NULL): Creador del clan privado.
- `is_deleted` (Boolean, Default: False): **Soft Delete** para preservar historial de puntos (`BR-10`).
- `created_at` (DateTime): Fecha de creación.

#### `ClanMembership` (Membresías y Roles Contextuales de Clanes)

Tabla intermedia que controla la pertenencia de un usuario a múltiples clanes privados (máximo 5) y a 1 clan institucional (`BR-04`), así como su jerarquía interna dentro de cada clan.

- `id` (PK, BigAutoField): Identificador de la membresía.
- `user_id` (FK `User`, OnDelete: CASCADE): Usuario integrante.
- `clan_id` (FK `Clan`, OnDelete: CASCADE): Clan asociado.
- `role` (Enum/VarChar 20, Default: `MEMBER`): **Rol Contextual en el Clan:** `LEADER` (Líder/Creador del clan con facultades para gestionar miembros y crear campañas de clan) o `MEMBER` (Integrante regular).
- `joined_at` (DateTime): Fecha de ingreso.
- *Restricción de Unicidad:* Unique Constraint (`user_id`, `clan_id`).

### 2.2 Módulo 2: Catálogo de Acciones, Puntos y Gamificación (Equipo 1)

#### `ActionCategory` (Categorías de Acciones)

Clasificación temática de las acciones sustentables.

- `id` (PK, AutoField): Identificador de categoría.
- `name` (VarChar 100, Unique): Nombre (ej. *Movilidad Verde*, *Reciclaje*, *Ahorro Energético*).
- `icon` (VarChar 100): Nombre o identificador del icono de UI.
- `description` (Text, Nullable): Explicación de la categoría.

#### `ActionMaster` (Catálogo Maestro de Acciones)

Definición inmutable de las acciones sustentables autorizadas exclusivamente por el Admin global (`BR-02`).

- `id` (PK, BigAutoField): Identificador de la acción base.
- `category_id` (FK `ActionCategory`, OnDelete: PROTECT): Categoría a la que pertenece.
- `name` (VarChar 150, Unique): Nombre de la acción (ej. *Uso de Bicicleta*, *Termo Reutilizable*).
- `description` (Text): Descripción de las reglas de ejecución.
- `points` (Integer, Not Null, Min: 1): Puntos asignados en el catálogo maestro.
- `validation_type` (Enum/VarChar 20, Not Null): Tipo de validación: `DECLARATIVE_BUTTON`, `PHOTO`.
- `daily_limit` (Integer, Default: 1): Límite máximo de ejecuciones permitidas en 24 horas (`BR-05`).
- `co2_kg_factor` (Decimal 8,3, Default: 0.000): Coeficiente de $\text{kg de CO}_2$ evitado por ejecución.
- `water_liters_factor` (Decimal 8,3, Default: 0.000): Coeficiente de litros de agua ahorrados por ejecución.
- `plastic_kg_factor` (Decimal 8,3, Default: 0.000): Coeficiente de $\text{kg de plástico}$ evitado por ejecución.
- `is_active` (Boolean, Default: True): Disponibilidad en el catálogo.

#### `ActionLog` (Bitácora de Registro de Acciones)

Registro histórico atómico de cada acción ejecutada por un usuario.

- `id` (PK, BigAutoField): Identificador único de ejecución.
- `user_id` (FK `User`, OnDelete: CASCADE): Usuario que ejecuta la acción.
- `action_id` (FK `ActionMaster`, OnDelete: PROTECT): Acción base realizada.
- `points_awarded` (Integer, Not Null): Puntos congelados otorgados en el momento del registro.
- `validation_status` (Enum/VarChar 20, Default: `APPROVED`): Estados: `APPROVED`, `PENDING_AUDIT`, `REJECTED`.
- `evidence_photo_url` (VarChar 500, Nullable): URL de la evidencia fotográfica ($\le 5\text{ MB}$).
- `is_shared_publicly` (Boolean, Default: False): Permiso para mostrar la imagen en el Feed Social.
- `rejection_reason` (Text, Nullable): Explicación en caso de que el Admin rechace la evidencia en auditoría.
- `created_at` (DateTime): Estampa de tiempo exacta del registro.

#### `~~QRCodeToken` (Tokens Dinámicos para Validación QR - Beta Semanas 10-13)~~

~~Soporte para generación de códigos QR con caducidad temporal (`FR-VAL-03`).~~

- `~~id` (PK, BigAutoField): Identificador del token.~~
- `~~action_id` (FK `ActionMaster`, OnDelete: CASCADE): Acción vinculada al evento o punto de acopio.~~
- `~~token` (VarChar 100, Unique): Token aleatorio/hash firmado.~~
- `~~expires_at` (DateTime): Fecha y hora de vencimiento (caducidad típica: $30\text{ s}$).~~
- `~~created_by_id` (FK `User`, OnDelete: CASCADE): Admin o coordinador que emite el QR.~~

#### `Badge` (Catálogo de Insignias)

Medallas que se otorgan por cumplimiento de hitos.

- `id` (PK, AutoField): Identificador de insignia.
- `title` (VarChar 100, Unique): Nombre de la medalla (ej. *Ciclista Frecuente*).
- `description` (Text): Criterio para desbloquearla.
- `icon_id` (VarChar 500): Ruta del gráfico/medalla.
- `required_action_count` (Integer, Not Null): Repeticiones necesarias para desbloqueo.
- `action_id` (FK `ActionMaster`, Nullable, OnDelete: SET_NULL): Acción específica requerida (si aplica).

#### `UserBadge` (Insignias Desbloqueadas)

Relación entre usuarios y las insignias obtenidas.

- `id` (PK, BigAutoField): Identificador del otorgamiento.
- `user_id` (FK `User`, OnDelete: CASCADE): Usuario acreedor.
- `badge_id` (FK `Badge`, OnDelete: CASCADE): Insignia otorgada.
- `awarded_at` (DateTime): Fecha de obtención.
- *Restricción de Unicidad:* Unique Constraint (`user_id`, `badge_id`).

### 2.3 Módulo 3: Campañas, Feed y Dashboards (Equipo 3)

#### `Campaign` (Campañas de Sustentabilidad)

Iniciativas temporales que agrupan misiones. Las campañas globales pueden ser creadas directamente por el Admin o **propuestas por usuarios** y sujetas a aprobación (`FR-CAMP-03`).

- `id` (PK, UUID): Identificador de campaña.
- `title` (VarChar 150): Nombre de la campaña.
- `description` (Text, Blank): Detalles y bases.
- `scope` (Enum/VarChar 10, Not Null): Alcance: `GLOBAL` o `PRIVATE`.
- `status` (Enum/VarChar 20, Default: `PROMOTION`): Ciclo de vida: `PROMOTION`, `IN_PROGRESS`, `FINISHED`. **Solo lectura en la API**; se deriva de `start_date`/`end_date` (`FR-CAMP-05`).
- `creator_id` (FK `User`, OnDelete: PROTECT): Usuario creador o proponente.
- `target_clan_id` (FK `Clan`, Nullable, OnDelete: PROTECT): Clan objetivo si `scope = PRIVATE`. Puede ser un clan `PRIVATE` (gestionado por su `LEADER`) o `INSTITUTIONAL` (gestionado exclusivamente por `ADMIN`).
- `start_date` (DateTime): Inicio oficial de la campaña (`En Progreso`).
- `end_date` (DateTime): Cierre y congelamiento de marcadores (`Finalizada`).
- `podium_snapshot` (JSON, Nullable): Fotografía de resultados al cierre de la campaña.
- `approval_status` (Enum/VarChar 10, Default: `APPROVED`): Estado de revisión: `PENDING`, `APPROVED`, `REJECTED`.
- `reviewed_by_id` (FK `User`, Nullable, OnDelete: PROTECT): Admin que aprobó o rechazó la propuesta.
- `reviewed_at` (DateTime, Nullable): Fecha de la revisión.
- `rejection_reason` (Text, Blank): Motivo obligatorio cuando la propuesta es rechazada.
- `created_at` (DateTime): Fecha de publicación.
- *Restricciones (CheckConstraint):*
    - `campaign_end_after_start`: `end_date > start_date`.
    - `campaign_scope_valid`: `scope ∈ {GLOBAL, PRIVATE}`.
    - `campaign_scope_target_clan_consistent`: `GLOBAL` ⇒ `target_clan_id IS NULL`; `PRIVATE` ⇒ `target_clan_id IS NOT NULL`.
    - `campaign_status_valid`: `status ∈ {PROMOTION, IN_PROGRESS, FINISHED}`.
    - `campaign_approval_status_valid`: `approval_status ∈ {PENDING, APPROVED, REJECTED}`.
    - `campaign_private_always_approved`: una campaña `PRIVATE` siempre está `APPROVED` (`BR-06`).
    - `campaign_rejection_has_reason`: si `approval_status = REJECTED`, `rejection_reason` no puede estar vacío.
- *Reglas de negocio del flujo de aprobación:*
    - Una propuesta nace como `approval_status = PENDING`, `scope = GLOBAL`.
    - Mientras está `PENDING` **no avanza de estado** (el cómputo automático de `status` la ignora) y **no es visible** fuera de los endpoints de revisión del Admin; tampoco admite inscripciones.
    - Solo se revisan propuestas `PENDING`. No se puede aprobar una propuesta cuyo `end_date` ya pasó. Al aprobarse, `status` se recalcula según la fecha actual.
    - Las campañas creadas directamente por el Admin o por un Líder de Clan nacen `APPROVED`.

#### `Mission` (Misiones de Campaña)

Estructura que requiere completar una acción del catálogo maestro $N$ veces dentro de una campaña (`FR-CAMP-01`).

- `id` (PK, UUID): Identificador de misión.
- `campaign_id` (FK `Campaign`, OnDelete: PROTECT): Campaña contenedora.
- `action_master_id` (FK `ActionMaster`, OnDelete: PROTECT): Acción base requerida.
- `target_count` (PositiveInteger, Not Null, Min: 1): Meta de repeticiones de la acción $N$.
- *Restricciones:*
    - `mission_target_positive`: `target_count > 0`.
    - `mission_campaign_action_unique`: Unique Constraint (`campaign_id`, `action_master_id`). **Una misma acción no puede aparecer en más de una misión dentro de la misma campaña.**
- *Reglas:* las misiones solo pueden agregarse mientras la campaña está en `PROMOTION` y por quien gestiona la campaña.

#### `CampaignParticipant` (Inscripciones a Campañas)

Registro de usuarios participantes en una campaña determinada.

- `id` (PK, UUID): Identificador de participación.
- `campaign_id` (FK `Campaign`, OnDelete: PROTECT): Campaña.
- `user_id` (FK `User`, OnDelete: PROTECT): Usuario inscrito.
- `joined_at` (DateTime): Fecha de inscripción.
- *Restricción de Unicidad:* `campaign_participant_unique` (`campaign_id`, `user_id`).
- *Reglas:* la inscripción solo es posible en campañas `APPROVED` en estado `PROMOTION`; en campañas `PRIVATE` se requiere pertenecer al clan objetivo.

#### `UserMissionProgress` (Progreso Individual en Misiones)

Seguimiento del avance $N$ de un usuario en cada misión de campaña. El avance se **deriva** de las contribuciones de `ActionLog` no rechazadas (no se captura manualmente).

- `id` (PK, UUID): Identificador de progreso.
- `user_id` (FK `User`, OnDelete: PROTECT): Usuario en progreso.
- `mission_id` (FK `Mission`, OnDelete: PROTECT): Misión en seguimiento.
- `current_count` (PositiveInteger, Default: 0): Acumulado actual, limitado a `target_count`.
- `is_completed` (Boolean, Default: False): Bandera de cumplimiento de meta.
- `updated_at` (DateTime): Última actualización automática.
- *Restricción de Unicidad:* `user_mission_progress_unique` (`user_id`, `mission_id`).

#### `Post` (Publicaciones del Feed Social)

Publicaciones oficiales, hitos de la comunidad e imágenes compartidas.

- `id` (PK, BigAutoField): Identificador del post.
- `author_id` (FK `User`, Nullable, OnDelete: SET_NULL): Autor (Null si es un evento automático del sistema).
- `post_type` (Enum/VarChar 30, Not Null): Tipo: `OFFICIAL_ANNOUNCEMENT`, `COMMUNITY_MILESTONE`, `SHARED_EVIDENCE`.
- `content` (Text): Mensaje o texto descriptivo.
- `image_url` (VarChar 500, Nullable): Imagen asociada.
- `~~action_log_id` (FK `ActionLog`, Nullable, OnDelete: SET_NULL): Acción referenciada si es evidencia compartida.~~
- badgeUserID
- `created_at` (DateTime): Fecha de publicación.

#### `Notification` (Notificaciones del Sistema)

Alertas dirigidas a usuarios específicos.

- `id` (PK, BigAutoField): Identificador de notificación.
- `user_id` (FK `User`, OnDelete: CASCADE): Destinatario.
- `title` (VarChar 150): Título corto de la alerta.
- `message` (Text): Explicación del aviso (ej. *Tu evidencia fotográfica fue rechazada y se reajustaron los puntos*).
- `notification_type` (Enum/VarChar 30, Not Null): Categoría: `AUDIT_REJECT`, `BADGE_EARNED`, `CAMPAIGN_INVITE`.
- `is_read` (Boolean, Default: False): Estado de lectura.
- `created_at` (DateTime): Fecha de emisión.

## 3. Reglas de Transacciones ACID, Integridad e Índices

### 3.1 Acreditación Atómica de Puntos (`BR-03`)

Toda inserción exitosa en `ActionLog` debe encapsularse en un bloque `django.db.transaction.atomic()` que ejecute:

1. `INSERT INTO ActionLog (...)`
2. `UPDATE UserProfile SET total_points = total_points + X ... WHERE user_id = ...`
3. `UPDATE Clan SET total_points = total_points + X ... WHERE id = institutional_clan_id`
4. `UPDATE Clan SET total_points = total_points + X ... WHERE id = active_private_clan_id` (si aplica).
5. Actualización masiva de `UserMissionProgress` en misiones coincidentes de campañas activas (`BR-09`).

### 3.2 Reversión Atómica por Rechazo de Auditoría (`FR-VAL-02`)

Cuando un Administrador cambia el `validation_status` de un `ActionLog` a `REJECTED`:

1. `UPDATE ActionLog SET validation_status = 'REJECTED', rejection_reason = ...`
2. Deducción atómica correspondiente de `UserProfile.total_points` y de los marcadores agregados en `Clan.total_points`.
3. Reversión equivalente en los conteos de `UserMissionProgress` asociados.
4. `INSERT INTO Notification (...)` notificando al usuario el motivo del rechazo.

### 3.3 Índices Recomendados para Rendimiento (`NFR-PERF-01`)

- `ActionLog(user_id, created_at)`: Optimiza la validación del límite diario (`BR-05`).
- `UserMissionProgress(user_id, mission_id)`: Agiliza la actualización automática de avance (`BR-09`).
- `Campaign(status, start_date, end_date)` — `campaign_window_idx`: Acelera las consultas de campañas activas y la transición automática de estados.

## 4. Diagrama Entidad-Relación Conceptual (Sintaxis Mermaid)

```mermaid
erDiagram
    USER ||--o| USER_PROFILE : "tiene"
    USER ||--o{ CLAN_MEMBERSHIP : "pertenece_a"
    CLAN ||--o{ CLAN_MEMBERSHIP : "agrupa"
    USER ||--o{ ACTION_LOG : "registra"
    ACTION_CATEGORY ||--o{ ACTION_MASTER : "clasifica"
    ACTION_MASTER ||--o{ ACTION_LOG : "instancia"
    ACTION_MASTER ||--o{ MISSION : "define_meta_en"
    ACTION_MASTER ||--o{ BADGE : "desbloquea"
    USER ||--o{ USER_BADGE : "obtiene"
    BADGE ||--o{ USER_BADGE : "otorgada_en"
    CAMPAIGN ||--o{ MISSION : "contiene"
    CAMPAIGN ||--o{ CAMPAIGN_PARTICIPANT : "inscribe"
    USER ||--o{ CAMPAIGN_PARTICIPANT : "participa_en"
    USER ||--o{ USER_MISSION_PROGRESS : "registra_avance"
    MISSION ||--o{ USER_MISSION_PROGRESS : "mide_avance"
    USER ||--o{ POST : "publica"
    ACTION_LOG ||--o| POST : "referenciado_en"
    USER ||--o{ NOTIFICATION : "recibe"
```