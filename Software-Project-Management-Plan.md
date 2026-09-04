# Software Project Management Plan (SPMP) — GreenITESO

**Proyecto:** GreenITESO · Plataforma de Gamificación e Impacto Ambiental

**Curso:** Proyecto Integrador de Desarrollo de Software (Otoño 2026)

**Duración Total:** 16 Semanas

**Estatus Actual:** Cierre de Semana 2 (Fase de Inicio / Análisis de Requerimientos Completado)

**Organización:** 18 Integrantes (3 Equipos de 6 personas)

**Stack Principal:** Django REST Framework (Backend) | React + Vite PWA (Frontend) | PostgreSQL (DB)

## 1. Visión General del Proyecto y Objetivos

### 1.1 Propósito y Objetivos del Proyecto

El propósito de este proyecto es desarrollar **GreenITESO**, una Progressive Web App (PWA) Mobile-First destinada a incentivar y visibilizar hábitos sustentables dentro de la comunidad ITESO mediante gamificación, clanes y medición de impacto ecológico real.

**Objetivos Clave:**

1. **Entregar un producto funcional integrado** en 3 hitos evaluables (Semanas 9, 13 y 16).
2. **Garantizar la consistencia transaccional** de puntos y marcadores entre perfiles individuales, clanes privados y clanes institucionales.
3. **Establecer una arquitectura desacoplada** (Django REST + React Vite PWA) con un proceso continuo de integración CI/CD entre 3 equipos de desarrollo.

### 1.2 Estado Actual

Nos encontramos al **cierre de la Semana 2**. Se ha completado el alineamiento de la visión, el kickoff del proyecto y la especificación detallada de requerimientos de software (SRS v2.5).

## 2. Organización del Proyecto y Estructura de Equipos

### 2.1 Distribución Funcional por Equipos (3 Módulos de 6 personas)

- **Equipo 1 — Módulo de Acciones, Puntos y Gamificación**
    - *Dominio:* Catálogo Maestro de Acciones, motor de cálculo de puntos, reglas anti-fraude, validaciones (Botón, Foto, QR), motor de Badges/Insignias y Leaderboards.
    - *Entregables Principales:* API de acciones/validaciones, lógica de transacciones ACID en Django para puntos, algoritmos de cálculo de impacto ecológico ($\text{CO}_2$, agua, plástico).
- **Equipo 2 — Módulo de Identidad, Accesos y Clanes**
    - *Dominio:* Autenticación OAuth 2.0 `@iteso.mx`, Gestión de Perfiles Ecológicos, Clanes Institucionales (Carreras/Departamentos) y Clanes Privados (creación, miembros, borrado lógico).
    - *Entregables Principales:* API de usuarios/JWT, gestión de membresías de clanes, lógica de atribución de Clan Privado Activo y borrado lógico (*soft delete*).
- **Equipo 3 — Módulo de Campañas, Feed, Comunicaciones y Dashboards**
    - *Dominio:* Misiones y Campañas (Globales y Privadas), ciclo de vida automático de campañas, Feed Social de noticias/hitos, Dashboard ITESO Impact y Panel de Administración/Auditoría.
    - *Entregables Principales:* API de campañas y misiones, motor del feed social, vistas agregadas de impacto institucional y panel de moderación para Admins.

### 2.2 Roles Transversales Recomendados (Asignados dentro de los 18 integrantes)

Para evitar fricción en la integración, se asignan roles transversales distribuidos entre los 3 equipos:

- **1 Lead Architect / DevOps:** Coordina el diseño de la base de datos unificada, los contratos OpenAPI y la configuración de CI/CD.
- **3 Team Leads / Scrum Masters (1 por equipo):** Facilitan el avance diario, velan por el cumplimiento del sprint y coordinan dependencias entre módulos.
- **3 Lead QAs / Testers (1 por equipo):** Supervisan las pruebas unitarias en Django/React y las pruebas de integración E2E.

## 3. Calendario Detallado de 16 Semanas y Entregables

### 3.1 Cronograma Semanal y Matriz de Hitos

| Semana | Fase | Objetivo Principal | Entregable / Resultado Esperado |
| --- | --- | --- | --- |
| **1** | Inicio | Kickoff y alineamiento funcional | Equipos estructurados, visión acordada. |
| **2** | Inicio | Análisis de Requerimientos | SRS v2.7 completado y validado. |
| **3** | Inicio | Arquitectura y Modelo de Datos | Modelo Entidad-Relación y Contratos OpenAPI 3.0. |
| **4** | Planeación | Setup Técnico y Pipelines CI/CD | Repositorios listos, linters, ambientes Staging en Django/Vite. |
| **5** | Desarrollo | Sprint 1: Funcionalidades Core | Auth OAuth `@iteso.mx`, CRUD Acciones Maestro, CRUD Campañas. |
| **6** | Desarrollo | Sprint 2: Incremento Funcional | CRUD Clanes, Registro libre de acciones, propagación automática. |
| **7** | Integración | Integración Inter-equipos | Pipeline unificado, APIs integradas en Staging. |
| **8** | MVP | Congelamiento de Código MVP 1.0 | Pruebas E2E, corrección de bugs bloqueantes. |
| **9** | **Entrega 1** | **Demostración y Evaluación MVP 1.0** | **Primera Entrega Evaluada (MVP funcional).** |
| **10** | Transición | Reorganización y Deuda Técnica | Refactorización de queries ORM, plan de mejora de arquitectura. |
| **11** | Mejora | Desarrollo Beta: QR y Moderación | Escaneo QR dinámico ($30\text{ s}$), auditoría de fotos con resta atómica. |
| **12** | Evolución | Desarrollo Beta: Dashboards e Impacto | Dashboard ITESO Impact ($\text{CO}_2$, agua), Feed Social dinámico. |
| **13** | **Entrega 2** | **Pruebas UAT y Evaluación Beta 1.5** | **Segunda Entrega Evaluada (Beta estable).** |
| **14** | Cierre | Preparación de Versión Prefinal | Reportes en PDF/Excel, hardening de seguridad JWT. |
| **15** | Cierre | Estabilización y Calidad | Pruebas de Carga/Estrés, caché PWA, documentación final. |
| **16** | **Entrega 3** | **Demostración Final y Retrospectiva** | **Tercera Entrega Evaluada (Producto Final en Producción).** |

## 4. Gestión de Riesgos y Planes de Mitigación

| ID | Riesgo Identificado | Impacto | Probabilidad | Estrategia de Mitigación |
| --- | --- | --- | --- | --- |
| **R-01** | **Desalineación en Contratos API** entre los 3 equipos que impida la integración. | Alto | Alta | Congelar la especificación OpenAPI (Swagger) en la Semana 3 antes de escribir código de negocio. |
| **R-02** | **Desincronización de Puntos** al acreditar a Perfil, Clan Privado y Carrera simultáneamente. | Alto | Media | Uso obligatorio de `django.db.transaction.atomic()` y pruebas unitarias de concurrencia en Django. |
| **R-03** | **Retrasos por PWA/Servicio Offline** complejo durante las entregas. | Medio | Media | `NFR-PWA-01` acota el alcance offline exclusivamente al caché del *Application Shell* (sin cola offline en MVP). |
| **R-04** | **Cuello de Botella en Auditoría de Fotos** para el flujo del usuario. | Medio | Alta | La acreditación en MVP es inmediata con bandera `PENDIENTE_AUDITORIA`. Si el Admin rechaza, el sistema resta puntos automáticamente de forma posterior (`FR-VAL-02`). |

## 5. Estrategia de Calidad, Git Flow y Definition of Done (DoD)

### 5.1 Estrategia de Git y Branching

- **`main` / `production`:** Código estable en producción (despliegues finales).
- **`staging`:** Rama de integración continua donde se prueban las características unificadas de los 3 equipos.
- **`feature/{equipo}-{funcionalidad}`:** Ramas de trabajo individual (ej. `feature/eq1-action-validation`, `feature/eq2-oauth-iteso`).

### 5.2 Definition of Done (DoD) para Historias de Usuario

Una Historia de Usuario se considera completamente **TERMINADA** cuando:

1. El código cumple con los Criterios de Aceptación especificados en el SRS v2.5.
2. Cuenta con pruebas unitarias en backend (cobertura $> 70\%$ en modelos/vistas críticas de Django).
3. Pasa exitosamente los Linters de código y no presenta errores de consola en la PWA en dispositivos móviles.
4. Ha sido revisada y aprobada mediante Pull Request (PR) por al menos un integrante de otro módulo.
5. Los contratos API expuestos están actualizados en Swagger/OpenAPI.