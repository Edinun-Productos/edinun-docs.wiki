# Guía de Contribución

Cómo trabaja el equipo de EDINUN Conecta. Aplica a los repositorios del proyecto.

## Flujo de ramas (Gitflow simplificado)
Tres niveles:
- **`main`** — producción (estable, protegida).
- **`develop`** — integración del trabajo en curso (rama por defecto).
- **`feature/…`** (o `fix/…`, `chore/…`, `docs/…`) — una rama por unidad de trabajo, que se abre desde `develop` y vuelve a `develop` por Pull Request.

Nunca se hace push directo a `main` o `develop`: siempre vía PR con revisión.

## Conventional Commits
Formato de los mensajes:
```
tipo(scope): descripción breve
```
Tipos: `feat` (nueva funcionalidad), `fix` (corrección), `chore` (mantenimiento/config), `docs` (documentación), `refactor` (reestructura sin cambio de comportamiento).

Ejemplos:
- `feat(student): agrega tablero del estudiante`
- `fix(podio): corrige render con datos vacíos`

## Pull Requests
- Título claro (mismo estilo que el commit).
- Descripción de **qué** cambia y **por qué**, con pasos de validación.
- Se integra con **Squash & Merge** (un commit limpio por PR).

## Definition of Done
Una tarea está terminada cuando: el código compila sin errores, pasa el linter, el commit sigue Conventional Commits, está fusionado en `develop`, y el issue asociado queda cerrado.

## Seguridad al contribuir
- **Nunca** commitear credenciales, `.env` ni secretos (hay protección de push activa).
- Variables sensibles van por configuración de entorno, no en el código.
- Toda validación crítica se hace también en el servidor.
