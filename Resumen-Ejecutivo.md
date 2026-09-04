# 🌿 Visión General de GreenITESO: Dinámica, Flujos y Gobernanza

Este documento explica cómo funciona **GreenITESO**, qué hace cada módulo y cómo nos organizaremos como equipo para desarrollarla durante las **16 semanas del proyecto**.

## 🎯 1. ¿Qué es GreenITESO y cuál es su objetivo?

GreenITESO es una **aplicación web móvil (PWA)** enfocada en la comunidad del ITESO (estudiantes, profesores y colaboradores) para promover hábitos sustentables en el campus mediante **gamificación (puntos, niveles, medallas y rankings)** y **comunicación social**.

La meta es sencilla: transformar acciones individuales cotidianas (como traer tu termo, usar bici o separar basura) en **impacto ambiental medible** (kilos de $\text{CO}_2$ evitados, litros de agua ahorrados) y en **competencia sana entre carreras y grupos de amigos**.

## 👤 2. Roles: ¿Quién es quién en el sistema?

Para no confundirnos durante el desarrollo, dividimos los roles en dos niveles:

### A. Roles Globales (En toda la aplicación)

- **Estudiante / Colaborador (Usuario estándar):** Cualquier persona con correo `@iteso.mx`. Es el usuario principal que registra sus acciones, gana puntos, se une a clanes y participa en retos.
- **Administrador de Sustentabilidad ITESO (Sustentabilidad ITESO):** Personal autorizado que administra el catálogo de acciones, aprueba o rechaza evidencias fotográficas dudosas, crea campañas globales para todo el campus y consulta métricas de impacto.

### B. Roles Contextuales (Dentro de un Clan o Grupo)

- **Líder de Clan:** Cualquier estudiante o colaborador puede crear un grupo privado y convertirse en su Líder. Un Líder puede aceptar/rechazar miembros en su grupo y crear **Retos/Campañas internas** exclusivas para sus amigos.
- **Miembro de Clan:** Pertenencia estándar dentro de un grupo privado.

> **Importante:** Un usuario siempre es **Estudiante** a nivel global, pero puede ser **Líder** en su clan de amigos ("Las Ranas") y **Miembro** en el clan de su carrera (ej. "Ingeniería de Software").
> 

## 🔄 3. La Dinámica de la App: Paso a Paso (Flujo de Usuario)

### Paso 1: Registro e Identidad

- El usuario entra desde su celular e inicia sesión simulando su cuenta institucional `@iteso.mx`.
- En su primer ingreso, el sistema lo asigna automáticamente al **Clan Institucional** de su carrera o departamento (ejemplo: *Ingeniería de Software*).
- Si lo desea, el usuario puede crear o unirse a un **Clan Privado** (grupo de amigos, asociación o proyecto) mediante un código de invitación.

### Paso 2: Registrar una Acción Ecológica

Cuando el usuario realiza una actividad sustentable en el campus, abre la app y la registra:

1. **Acciones Directas (Declarativas):** Para hábitos sencillos (ej. *"Usé las escaleras en lugar del elevador"*), basta con presionar un botón. Los puntos se le otorgan al instante.
2. **Acciones con Foto (Evidencia):** Para hábitos que requieren prueba (ej. *"Compré comida con mi contenedor reutilizable"*), el usuario sube una foto desde su celular. Recibe los puntos de inmediato con estatus "Pendiente de revisión". Si el Administrador detecta que la foto no es válida, le resta los puntos y le notifica el motivo.
3. **Escaneo de Código QR (Eventos en campus):** En conferencias, talleres o ferias ambientales, el staff proyecta un código QR dinámico (que cambia cada 30 segundos). El alumno lo escanea con la app y gana puntos por su asistencia.

### Paso 3: ¿A dónde van los puntos? (Multiplicador de Impacto)

Cuando ganas, por ejemplo, **50 puntos** por usar tu bicicleta:

- Te suman a ti en tu **Perfil Individual**.
- Le suman al **Clan de tu Carrera** (para subir en el ranking de ITESO).
- Le suman a tu **Clan Privado Activo** (para competir contra los clanes de tus amigos).
- Si hay una **Campaña o Misión Activa** (ej. *"Haz 5 viajes en bici este mes"*), se suma 1 avance hacia tu meta.

### Paso 4: Rankings, Medallas y Recompensas

- **Tabla de Posiciones (Leaderboards):** Puedes ver quién lidera en el campus: ¿Qué carrera es la más sustentable? ¿Qué clan privado va en primer lugar? ¿Quiénes son los alumnos con más puntos?
- **Insignias y Nivel:** Conforme acumulas puntos y cumples hitos, desbloqueas medallas en tu perfil (ej. *"Héroe del Agua"*, *"Bicicletero Frecuente"*).
- **Métricas de Impacto:** En la pantalla principal ves tu contribución real: *"Has evitado 12 kg de $\text{CO}_2$ este mes"*.

## 🔔 4. La Red de Comunicación y Notificaciones

Para mantener a la comunidad activa y motivada, la comunicación está presente en casi todos los módulos de la app:

### A. Feed Social Interno

- Cuando un usuario registra una acción y decide compartirla, aparece en la sección de **Novedades/Feed**.
- Los compañeros de clan pueden ver las fotos de las acciones cumplidas, motivarse mutuamente y comentar/reaccionar.

### B. Sistema de Notificaciones (In-App y Correo)

Los usuarios reciben alertas en la campana de la app y por correo electrónico en los siguientes eventos:

- **Módulo de Auditoría:** *"Tu evidencia para 'Contenedor Reutilizable' fue rechazada. Motivo: La foto no es clara."*
- **Módulo de Clanes:** *"¡Carlos te ha invitado a unirte al clan 'Eco Warriors'!"* o *"Alguien solicita unirse a tu clan"*.
- **Módulo de Campañas:** *"¡Faltan 3 días para que termine el 'Reto Cero Plásticos'! Te faltan 2 acciones para completarlo."*
- **Gamificación:** *"¡Felicidades! Has desbloqueado la medalla 'Guardián Verde'."*

## 🛠️ 5. Resumen de Gobernanza y Organización (SPMP)

Para coordinar a las **18 personas** durante las **16 semanas**, el trabajo está dividido en **3 Equipos Especializados**:

```mermaid
graph TD
    Root["<b>PROYECTO GREENITESO</b><br/>(18 Integrantes / 16 Semanas)"]

    E1["<b>EQUIPO 1</b><br/>Gamificación & Puntos<hr/>• Catálogo de Acciones<br/>• Acreditación Puntos<br/>• Rankings & Medallas<br/>• Validador QR (Beta)"]
    E2["<b>EQUIPO 2</b><br/>Identidad & Clanes<hr/>• Login OAuth ITESO<br/>• Perfil de Usuario<br/>• Gestión de Clanes<br/>• Seguridad & Roles"]
    E3["<b>EQUIPO 3</b><br/>Campañas & Impacto<hr/>• Campañas & Misiones<br/>• Feed Social<br/>• Notificaciones<br/>• Dashboard Impacto"]

    Root --> E1
    Root --> E2
    Root --> E3

```

### ¿Cómo nos organizamos semana a semana?

- **Semana 1 - 3 (Inicio - Fase Actual):** Nos pusimos de acuerdo en requerimientos, arquitectura de datos y contratos de API REST para hablar el mismo idioma.
- **Semana 4 (Setup):** Creamos los repositorios en Git, configuramos el servidor y preparamos la plantilla de React PWA + Django.
- **Semanas 5 - 6 (Desarrollo Core):** Cada equipo construye sus funciones principales (Login, Catálogo de Acciones, Campañas).
- **Semanas 7 - 8 (Integración y MVP):** Unimos las piezas de los 3 equipos para tener una versión funcional navegable.
- **Semana 9 (Primera Entrega Evaluada):** Demostración del MVP funcionando ante el profesor/sponsor.
- **Semanas 10 - 13 (Evolución y Beta):** Agregamos el escáner QR, refinamos el Feed Social, notificaciones y paneles de impacto.
- **Semana 13 (Segunda Entrega Evaluada):** Presentación de la versión Beta.
- **Semanas 14 - 16 (Cierre y Estabilización):** Pruebas de carga, corregimos detalles de diseño en móviles y entregamos el producto final.

### En resumen:

> **GreenITESO** es una app donde el usuario entra con su correo institucional, realiza hábitos sustentables, gana puntos para sí mismo y para sus equipos (carrera y amigos), ve su impacto en el campus y se motiva mediante retos y notificaciones. Todo construido sobre un diseño técnico limpio (**React PWA + Django REST + PostgreSQL**).
