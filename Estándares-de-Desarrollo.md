# Estándares de Desarrollo

**Stack:** Front-end (React) · Back-end (Django + FastAPI) · Python

Este documento define las convenciones de trabajo en equipo para mantener un código limpio, consistente y fácil de mantener a lo largo del proyecto.

---

## 1. Estrategia de ramas

Se usan únicamente **6 tipos de rama**: `main` como rama permanente, `dev` como rama de desarrollo y `feature`, `bugfix`, `hotfix`, `release` como ramas temporales de trabajo.

### 1.1 Rama principal (permanente)

| Rama   | Propósito                                                                   | Protegida |
| ------ | --------------------------------------------------------------------------- | --------- |
| `main` | Código en producción. Solo se actualiza vía Pull Request desde `release/*`. | Sí        |

### 1.2 Ramas de trabajo (temporales)

| Tipo       | Se crea desde | Se fusiona a | Uso                                                                                  |
| ---------- | ------------- | ------------ | ------------------------------------------------------------------------------------ |
| `dev`      | `main`        | `release`    | Rama de desarrollo                                                                   |
| `feature/` | `dev`         | `dev`        | Nueva funcionalidad                                                                  |
| `bugfix/`  | `dev`         | `dev`        | Corrección de errores no urgentes (detectados antes de producción o en curso normal) |
| `hotfix/`  | `main`        | `main`       | Corrección urgente directamente sobre producción                                     |
| `release/` | `dev`         | `main`       | Preparación de una versión (ajustes finales, changelog, versión) antes de publicar   |

### 1.3 Convención de nombres

```
<tipo>/<id-del-ticket>-<nombre-del-ticket>
```

- `<tipo>`: `feature`, `bugfix`, `hotfix` o `release`.
- `<id-del-ticket>`: identificador del ticket en el tablero (Jira, GitHub Issues, etc.), en minúsculas.
- `<nombre-del-ticket>`: descripción corta en `kebab-case` (minúsculas, guiones, sin acentos ni espacios).

**Ejemplos concretos:**

```
feature/geo-123-editar-avatar
feature/geo-145-login-google
bugfix/geo-201-error-invitacion-equipo
hotfix/geo-210-token-expiracion
release/geo-300-v1-2-0
```

### 1.4 Reglas generales

- Nombres de rama siempre en **minúsculas**, separados por guiones (`-`), sin espacios ni acentos.
- Toda rama se integra a `main` mediante **Pull Request** (nunca `push` directo a `main`), con al menos **1 revisión aprobada**.
- Al fusionar, usar **squash merge** para mantener el historial de `main` limpio.
- Borrar la rama remota después del merge.

### 1.4 Convención de commits

```
<id-del-ticket>: <resumen de los cambios>

<descripción de los cambios>
```

- Primera línea: `id-del-ticket` seguido de `:` y un resumen breve en minúsculas (modo imperativo).
- Línea en blanco.
- Cuerpo del commit: descripción más detallada de qué se hizo y por qué.

**Ejemplo:**

```
geo-123: agregar edición de avatar

Se agrega la funcionalidad para que el usuario pueda subir
y recortar una imagen de perfil desde la pantalla de Perfil.
```

---

## 2. Estándares de Python (Back-end: Django + FastAPI)

### 2.1 PEP a seguir

| PEP                        | Qué cubre                                                            | Aplicación                                                            |
| -------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **PEP 8**                  | Estilo de código (indentación, longitud de línea, nombres, espacios) | Obligatorio en todo el proyecto                                       |
| **PEP 257**                | Convenciones para docstrings                                         | Obligatorio en módulos, clases y funciones públicas                   |
| **PEP 484 / 526**          | Type hints (anotaciones de tipo)                                     | Obligatorio en FastAPI (lo requiere Pydantic) y recomendado en Django |
| **PEP 20 (Zen of Python)** | Principios generales de diseño                                       | Guía de referencia                                                    |

**Herramientas recomendadas para automatizar el cumplimiento:**

- `ruff` → formateo, linting y orden de imports en una sola herramienta (reemplaza a `black`, `isort` y `flake8`; regla `I` de `ruff.lint.select` cubre isort).
- Verificación de tipos estáticos: hoy se exige vía la regla `ANN` (flake8-annotations) de ruff. Adoptar `mypy` como chequeo estático real queda como **meta pendiente a futuro**, no está vigente.

### 2.2 Reglas de nombres (naming conventions)

| Elemento                     | Convención                      | Ejemplo                     |
| ---------------------------- | ------------------------------- | --------------------------- |
| Variables y funciones        | `snake_case`                    | `get_user_profile()`        |
| Constantes                   | `UPPER_SNAKE_CASE`              | `MAX_LOGIN_ATTEMPTS = 5`    |
| Clases                       | `PascalCase`                    | `class UserProfile:`        |
| Módulos y paquetes           | `snake_case`, cortos            | `user_profile.py`           |
| Métodos/atributos "privados" | prefijo `_`                     | `_validate_token()`         |
| Routers de FastAPI           | `snake_case` + sufijo `_router` | `auth_router`               |
| Modelos de Django            | `PascalCase` singular           | `class Team(models.Model):` |
| Serializers/Schemas Pydantic | sufijo `Schema` o `Serializer`  | `UserProfileSchema`         |

### 2.3 Docstrings (PEP 257 + estilo Google)

Se recomienda el **estilo Google** por ser legible y compatible con herramientas de documentación automática (Sphinx, mkdocs).

```python
def calcular_impacto_ecologico(habitos: list[Habito], periodo_dias: int) -> float:
    """Calcula el puntaje de impacto ecológico de un usuario.

    Args:
        habitos: Lista de hábitos registrados por el usuario.
        periodo_dias: Número de días a considerar en el cálculo.

    Returns:
        Puntaje de impacto ecológico normalizado entre 0 y 100.

    Raises:
        ValueError: Si `periodo_dias` es menor o igual a 0.
    """
```

**Reglas mínimas:**

- Toda clase y función/método público debe tener docstring (el docstring del módulo/archivo en sí se describe en 2.4).
- Primera línea: resumen breve en modo imperativo (termina en punto).
- Si la función es compleja, agregar secciones `Args`, `Returns`, `Raises`.
- Funciones/métodos privados (`_nombre`) pueden omitir docstring si son triviales, pero se recomienda mantenerlo si la lógica no es obvia.
- Comentarios (`#`) se usan solo para aclarar _por qué_ se hace algo, no _qué_ se hace (el código ya lo dice).

### 2.4 Docstring de encabezado de archivo

Todo archivo Python debe iniciar con un docstring de módulo que incluya: descripción general, equipo responsable y última fecha de modificación.

```python
"""Endpoints y lógica de negocio para el perfil ecológico del usuario.

Equipo: Equipo 2 - Cuenta y Acceso / Perfil Ecológico
Última modificación: 2026-08-27
"""
```

- Va como **primera línea del archivo** (antes de imports).
- Se actualiza la fecha cada vez que el archivo tiene un cambio relevante.

### 2.5 Estructura y type hints

```python
from pydantic import BaseModel


class UserProfileSchema(BaseModel):
    """Esquema de entrada/salida para el perfil de usuario."""
    user_id: int
    display_name: str
    eco_score: float | None = None
```

- Usar type hints en **todas** las funciones públicas y endpoints.
- Preferir `list[str]`, `dict[str, int]` (sintaxis moderna) sobre `List`, `Dict` de `typing`.

---
## 3. Checklist antes de abrir un Pull Request

- [ ] Rama nombrada según convención (`feature/id-nombre`, `bugfix/id-nombre`, etc.)
- [ ] Commits siguen el formato `id-del-ticket: resumen` + descripción
- [ ] Código pasa `ruff check app/`, `ruff format --check app/` y `make test` (backend); `eslint`/`prettier` en frontend
- [ ] Funciones públicas tienen docstrings/JSDoc
- [ ] Archivo tiene docstring de encabezado (descripción, equipo, última modificación)
- [ ] Type hints en el código Python nuevo
- [ ] Pruebas unitarias agregadas o actualizadas
- [ ] PR describe el cambio y referencia el ticket correspondiente