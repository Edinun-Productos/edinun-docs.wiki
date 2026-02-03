**Versión:** 1.0.0
**Última Actualización:** 03/02/2026
**Rol:** Tech Lead & Single Developer Strategy

---

## 1. Filosofía del Proyecto
Este no es un proyecto académico; es un **Producto Corporativo**.
* **Mentalidad:** "Corporate First". Todo código debe ser mantenible, seguro y escalable.
* **Seguridad:** Enfoque **Zero Trust**. Nunca confiamos en el cliente; todo se valida en el backend.
* **Calidad:** Es preferible retrasar una tarea un día que subir código que rompa Producción.

---

## 2. Arquitectura de Repositorios
Operamos bajo una estrategia de **Multi-repo** para garantizar el desacoplamiento de servicios.

| Repositorio | Tecnología | Propósito |
| :--- | :--- | :--- |
| **`edinun-backend`** | NestJS (Node.js) | API Restful, TypeORM, Lógica de Negocio, Auth. |
| **`edinun-frontend`** | Next.js (React) | Interfaz de Usuario, Dashboard Docente, Server Actions. |
| **`edinun-docs`** | Markdown/Wiki | Documentación administrativa y de producto. |

---

## 3. Estrategia de Ramas (Gitflow Simplificado)

Utilizamos un modelo estricto de 3 niveles.

### `develop` (Rama Default / Integración)
* **Estado:** Default Branch. Punto de entrada principal.
* **Propósito:** Contiene el trabajo integrado del Sprint actual.
* **Comportamiento:** Al fusionar aquí, los Issues vinculados (`closes #ID`) se cierran automáticamente.
* **Regla:** Es el punto de partida obligatorio para crear cualquier rama `feature`.

### `main` (Producción)
* **Estado:** Inmutable. Espejo de lo que está en vivo.
* **Protección:** Máxima. Solo recibe cambios mediante Pull Request desde `develop` al final de un ciclo de release o hotfix crítico.

### `feature/HUxx-nombre-corto` (Trabajo)
* **Estado:** Volátil y Temporal.
* **Ciclo de Vida:** Se crea desde `develop` -> Se trabaja -> Se fusiona (Squash) -> **SE ELIMINA INMEDIATAMENTE**.

---

## 4. Flujo de Trabajo Atómico (The Workflow)

Cada tarea técnica (Issue) sigue este ciclo de vida inquebrantable:

1.  **Selección:** Mover el Issue a "In Progress" en el Board.
2.  **Rama:** Crear la rama desde `develop` (que es la default):
    ```bash
    git checkout develop
    git pull origin develop
    git checkout -b feature/HU01-nombre-tarea
    ```
3.  **Código:** Desarrollar la solución.
4.  **Commit:** Usar **Conventional Commits** (`feat: ...`).
5.  **Push:** Subir la rama al remoto.
6.  **Pull Request (PR):**
    * Crear PR de `feature/...` hacia `develop`.
    * Usar palabras clave mágicas: `closes #NumeroDeIssue` en la descripción.
    * Revisar que pasen los checks.
    * Realizar **Squash and Merge**.
7.  **Limpieza (Importante):**
    * Una vez fusionado, **eliminar la rama remota** (botón "Delete branch" en GitHub).
    * En local, volver a develop y borrar la rama vieja:
      ```bash
      git checkout develop
      git pull
      git branch -d feature/HU01-nombre-tarea
      ```
---

## 5. Estándares de Commit (Conventional Commits)

Nuestros commits deben contar una historia clara. Estructura obligatoria:

`tipo(alcance): descripción breve (closes #NroIssue)`

### Tipos permitidos:
* **`feat`**: Una nueva funcionalidad (ej. Login, Nuevo Endpoint).
* **`fix`**: Corrección de un bug.
* **`chore`**: Tareas de mantenimiento, configuración, limpieza (sin cambios en código productivo).
* **`docs`**: Cambios solo en documentación.
* **`refactor`**: Cambio de código que no arregla bugs ni añade features (limpieza).

### Ejemplos Reales:
* ✅ `feat(auth): implement jwt strategy and guards (closes #4)`
* ✅ `fix(ui): correct padding in mobile dashboard (closes #12)`
* ✅ `chore(repo): init nestjs project structure (closes #1)`
* ❌ `avances` (Prohibido)
* ❌ `subiendo cambios` (Prohibido)

---

## 6. Políticas de Seguridad (Security Rulesets)

1.  **Secretos:** Prohibido subir archivos `.env` o credenciales. GitHub Push Protection está activo.
2.  **Dependencias:** Dependabot está activo. Las vulnerabilidades críticas deben resolverse en menos de 24h.
3.  **Force Push:** Deshabilitado en ramas protegidas (`main`, `develop`).
4.  **Code Owners:** El Tech Lead es el único autorizado para aprobar cambios críticos en infraestructura.

---

## 7. Definition of Done (DoD)

Una tarea se considera terminada solo cuando:
1.  [ ] El código compila sin errores.
2.  [ ] No hay errores de Linter (`npm run lint`).
3.  [ ] Se ha realizado un Commit siguiendo el estándar.
4.  [ ] El código está fusionado en `develop`.
5.  [ ] El Issue asociado en GitHub/Jira está cerrado.

---
*Documento propiedad del equipo de tecnología de EDINUN.*