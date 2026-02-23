**Fecha:** 23/02/2026
**Sprint:** 5 de 6 (Release 2/3)

---

## 1. Sprint Goal

> **"Actividades Educativas & Tests Físicos (Rúbrica)"**: Construir el sistema de actividades educativas propias (opción múltiple y emparejar) organizadas por categoría, con seed de contenido EDINUN, y la primera parte del módulo de tests físicos incluyendo modelos, carrusel de ejercicios y vista de rúbrica, dejando listo el andamiaje para el cronómetro en vivo del Sprint 6.

## 2. Detalles del Sprint

* **Fecha Inicio:** Lunes, 2 de marzo 2026
* **Fecha Fin:** Viernes, 6 de marzo 2026
* **Duración:** 5 días laborables

## 3. Capacidad del Equipo (Single Dev)

| Rol | Disponibilidad | Horas Efectivas/Día | Total Horas Sprint |
| :--- | :--- | :--- | :--- |
| **Fullstack Dev** | 5 Días (Lun–Vie) | 8.0 Horas | **40 Horas** |

---

## 4. Sprint Backlog (Selección)

Se han seleccionado las historias **HU15** y **HU16 (parte 1)** para cumplir con el objetivo de "Actividades & Tests".

### Nro. HU15 Título: Actividades Educativas MVP (Opción Múltiple + Emparejar)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 13 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como docente, quiero ver actividades educativas organizadas por categoría (Conocimiento, Vida Saludable, Prácticas Deportivas), resolver actividades de opción múltiple y emparejar con mis estudiantes, y crear mis propias actividades, para complementar el trabajo físico con contenido pedagógico dentro de la plataforma. |

#### Criterios de aceptación HU-15

| Escenario | Descripción |
| :--- | :--- |
| **Vista por Categorías** | **Dado** que el docente hace clic en la pestaña "Actividades" <br> **cuando** la vista se carga <br> **entonces** se muestran 3 secciones horizontales: Conocimiento/Trivia, Vida Saludable, Prácticas Deportivas, cada una con sus cards de actividades correspondientes. |
| **Filtrado por Nivel Educativo** | **Dado** que el docente está en la pestaña Actividades <br> **cuando** las actividades se cargan <br> **entonces** solo se muestran las actividades cuyo `educationLevel` coincide con el del curso actual del docente. |
| **Resolver Opción Múltiple** | **Dado** que el docente hace clic en una actividad de tipo "Opción Múltiple" <br> **cuando** se abre la vista de resolución <br> **entonces** puede navegar por las preguntas, seleccionar una opción por pregunta, ver feedback inmediato (correcto/incorrecto), y al finalizar ver su puntaje total. |
| **Resolver Emparejar** | **Dado** que el docente hace clic en una actividad de tipo "Emparejar" <br> **cuando** se abre la vista de resolución <br> **entonces** puede arrastrar o hacer clic para conectar los pares, ver feedback de aciertos/errores, y al finalizar ver su puntaje total. |
| **Crear Actividad (Docente)** | **Dado** que el docente hace clic en "Crear Actividad" <br> **cuando** completa el formulario (título, descripción, categoría, tipo, preguntas con opciones y respuesta correcta) <br> **entonces** la actividad se guarda y aparece en la lista filtrada por su nivel educativo, marcada como creada por el docente. |
| **Actividades EDINUN (Seed)** | **Dado** que el sistema se inicializa <br> **cuando** el seed se ejecuta <br> **entonces** existen actividades pre-creadas por EDINUN Editorial para cada nivel educativo y categoría, listas para que el docente las use. |
| **Modelo Dual de Creación** | **Dado** que se visualizan las actividades <br> **cuando** hay actividades de EDINUN y del docente <br> **entonces** ambas aparecen en la misma vista, diferenciadas visualmente por un badge (🏢 EDINUN / 👩‍🏫 Docente). |

#### Tareas HU15

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Crear modelos Prisma `Activity` y `ActivityQuestion` con enums `ActivityCategory`, `ActivityType`, `CreatorType`. Migración de base de datos. | 2.0H |
| 2 | Endpoint `GET /ecosystem/courses/:courseId/parallels/:parallelId/activities` — Listar actividades filtradas por `educationLevel` del curso. Incluir preguntas. | 2.0H |
| 3 | Endpoint `POST /ecosystem/courses/:courseId/parallels/:parallelId/activities` — Crear actividad con preguntas (solo docente). Validación de tipo, categoría y opciones. | 2.5H |
| 4 | Endpoint `DELETE /ecosystem/courses/:courseId/parallels/:parallelId/activities/:activityId` — Eliminar actividad (solo si es del docente, no de EDINUN). | 1.0H |
| 5 | Seed de actividades EDINUN: al menos 2 actividades por categoría × por nivel educativo (EGB Elemental, EGB Media, EGB Superior, BGU). Preguntas con opciones y respuestas correctas. | 2.0H |
| 6 | Frontend: Componente `ActivityGrid` — Vista principal con 3 secciones por categoría. Scroll horizontal de cards por sección. Loading, empty y error states. Botón "Crear Actividad". | 3.0H |
| 7 | Frontend: Componente `ActivityCard` — Card de actividad con título, tipo (badge), categoría, creador (EDINUN/Docente), nro. de preguntas, botón "Jugar". | 1.5H |
| 8 | Frontend: Vista `SolveActivityView` — Resolver actividad de opción múltiple. Navegación por preguntas (anterior/siguiente). Selección de respuesta. Feedback visual correcto/incorrecto. Pantalla de resultado final con puntaje. | 4.0H |
| 9 | Frontend: Lógica de emparejar dentro de `SolveActivityView` — Mecánica de selección de pares (click-to-match). Feedback visual de aciertos/errores. Puntaje. | 3.0H |
| 10 | Frontend: Modal `CreateActivityModal` — Formulario para crear actividad: título, descripción, categoría, tipo, preguntas dinámicas (añadir/eliminar preguntas, opciones, marcar correcta). POST al backend. | 3.0H |
| **Total** | | **24.0H** |

---

### Nro. HU16 (Parte 1) Título: Tests Físicos EF — Modelos + Carrusel + Rúbrica

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 6 SP (parte 1 de 13 SP totales) |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como docente, quiero ver un listado de tests físicos disponibles para mi nivel educativo con sus ejercicios/estaciones detallados en una rúbrica visual, para planificar las evaluaciones físicas de mis estudiantes. |

#### Criterios de aceptación HU-16 (Parte 1)

| Escenario | Descripción |
| :--- | :--- |
| **Listado de Tests** | **Dado** que el docente hace clic en la pestaña "Tests" <br> **cuando** la vista se carga <br> **entonces** se muestra un listado de tests disponibles filtrados por nivel educativo, cada uno con nombre, descripción, creador y número de ejercicios. |
| **Carrusel de Ejercicios** | **Dado** que el docente selecciona un test <br> **cuando** se abre la vista detalle <br> **entonces** se muestra un carrusel horizontal con cards de ejercicios, cada una con: ilustración/ícono, nombre del ejercicio, botón "Ver Instrucciones" (acordeón), último resultado, objetivo (maxScore), y botón "comenzar". |
| **Vista Rúbrica** | **Dado** que el docente ve la vista detalle de un test <br> **cuando** revisa las cards <br> **entonces** cada ejercicio muestra su puntaje máximo y la unidad de medida (puntos, repeticiones, segundos). |
| **Tests EDINUN Pre-creados** | **Dado** que el sistema tiene seed <br> **cuando** se ejecuta el seed de tests <br> **entonces** existen tests pre-creados por EDINUN (ej: "Evaluación T1", "Evaluación T2") con ejercicios definidos por nivel educativo. |
| **Navegación al Cronómetro** | **Dado** que el docente hace clic en "comenzar" en un ejercicio <br> **cuando** se activa la navegación <br> **entonces** se muestra un placeholder de "Cronómetro — Próximamente Sprint 6" (la implementación real es de HU16 parte 2). |

#### Tareas HU16 (Parte 1)

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Crear modelos Prisma `EfTest`, `TestExercise`, `TestScore` con relaciones. Migración de base de datos. | 2.0H |
| 2 | Endpoint `GET /ecosystem/courses/:courseId/parallels/:parallelId/tests` — Listar tests filtrados por `educationLevel`. Incluir ejercicios y último score por alumno si existe. | 2.0H |
| 3 | Endpoint `POST /ecosystem/courses/:courseId/parallels/:parallelId/tests` — Crear test con ejercicios (solo docente). | 1.5H |
| 4 | Seed de tests EDINUN: al menos 2 tests por nivel educativo con 3–5 ejercicios cada uno (abdominales, saltos, coordinación, etc.). | 1.5H |
| 5 | Frontend: Componente `TestListView` — Listado de tests como cards. Filtrado por nivel. Botón "Ver Rúbrica". Loading/empty/error states. | 2.0H |
| 6 | Frontend: Componente `TestCarousel` — Carrusel horizontal de `ExerciseCard`. Flechas de navegación ← →. Responsive. | 2.0H |
| 7 | Frontend: Componente `ExerciseCard` — Card con ícono/emoji, nombre, acordeón "Ver Instrucciones", último resultado, objetivo, botón "comenzar" (placeholder Sprint 6). | 2.0H |
| 8 | Integración: Conectar tab "Tests" en `ParallelView` → `TestListView` → `TestCarousel`. Reemplazar placeholder actual. | 1.0H |
| **Total** | | **14.0H** |
