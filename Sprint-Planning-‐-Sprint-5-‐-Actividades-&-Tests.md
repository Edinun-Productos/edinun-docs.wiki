**Fecha:** 23/02/2026
**Sprint:** 5 de 6 (Release 2/3)

---

## 1. Sprint Goal

> **"Actividades Educativas & Tests Físicos (Rúbrica)"**: Construir el catálogo de actividades educativas (opción múltiple, verdadero/falso y emparejar) creado por editores, con asignación por parte del docente a sus paralelos para que los estudiantes las visualicen; y el módulo de tests físicos con datos base predefinidos del currículo nacional, carrusel de ejercicios y vista de rúbrica, dejando listo el andamiaje para el cronómetro en vivo del Sprint 6.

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

### Nro. HU15 Título: Actividades Educativas MVP (Opción Múltiple + Verdadero/Falso + Emparejar)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 13 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como editor EDINUN, quiero crear actividades educativas organizadas por categoría (Conocimiento, Vida Saludable, Prácticas Deportivas) con preguntas de opción múltiple, verdadero/falso y emparejar. Como docente, quiero navegar el catálogo de actividades y asignarlas a mis paralelos para que mis estudiantes las vean y resuelvan desde su pantalla. |

#### Flujo de negocio

```
Editor EDINUN ──(crea)──► Catálogo de Actividades ──(asigna)──► Paralelo del Docente ──(ve/resuelve)──► Estudiante
```

#### Criterios de aceptación HU-15

| Escenario | Descripción |
| :--- | :--- |
| **Crear Actividad (Solo Editor)** | **Dado** que un usuario con rol Editor accede al módulo <br> **cuando** completa el formulario (título, descripción, categoría, tipo, nivel educativo, preguntas con opciones y respuesta correcta) <br> **entonces** la actividad se guarda en el catálogo con `createdByType = EDINUN` y queda disponible para ser asignada por cualquier docente de ese nivel educativo. |
| **Catálogo por Categorías** | **Dado** que el docente hace clic en la pestaña "Actividades" <br> **cuando** la vista se carga <br> **entonces** se muestran 3 secciones: Conocimiento/Trivia, Vida Saludable, Prácticas Deportivas, con las actividades disponibles para su nivel educativo. |
| **Filtrado por Nivel Educativo** | **Dado** que el docente está en la pestaña Actividades <br> **cuando** las actividades se cargan <br> **entonces** solo se muestran las actividades cuyo `educationLevel` coincide con el del curso actual del docente. |
| **Asignar Actividad al Paralelo** | **Dado** que el docente ve una actividad en el catálogo <br> **cuando** hace clic en "Asignar" <br> **entonces** la actividad se vincula a su paralelo y los estudiantes matriculados podrán verla en su pantalla. |
| **Resolver Opción Múltiple** | **Dado** que el docente (o estudiante) abre una actividad asignada de tipo "Opción Múltiple" <br> **cuando** se abre la vista de resolución <br> **entonces** puede navegar por las preguntas, seleccionar una opción por pregunta, ver feedback inmediato (correcto/incorrecto), y al finalizar ver su puntaje total. |
| **Resolver Verdadero/Falso** | **Dado** que el docente (o estudiante) abre una actividad asignada de tipo "Verdadero o Falso" <br> **cuando** se abre la vista de resolución <br> **entonces** puede navegar por las afirmaciones, seleccionar Verdadero o Falso en cada una, ver feedback inmediato, y al finalizar ver su puntaje total. |
| **Resolver Emparejar** | **Dado** que el docente (o estudiante) abre una actividad asignada de tipo "Emparejar" <br> **cuando** se abre la vista de resolución <br> **entonces** puede hacer clic para conectar los pares, ver feedback de aciertos/errores, y al finalizar ver su puntaje total. |

#### Tareas HU15

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Crear modelos Prisma `Activity`, `ActivityQuestion` y `ParallelActivity` (tabla de asignación) con enums `ActivityCategory`, `ActivityType` (MULTIPLE_CHOICE, TRUE_FALSE, MATCHING), `CreatorType`. Migración de base de datos. | 2.5H |
| 2 | Endpoint `GET /ecosystem/activities?educationLevel=X` — Listar catálogo de actividades filtradas por nivel educativo. Incluir preguntas y estado de asignación por paralelo. | 2.0H |
| 3 | Endpoint `POST /ecosystem/activities` — Crear actividad con preguntas. Restringido a rol Editor. Validación de tipo, categoría y opciones. | 2.5H |
| 4 | Endpoint `POST /ecosystem/courses/:courseId/parallels/:parallelId/activities/:activityId/assign` — Asignar actividad del catálogo al paralelo. Endpoint `DELETE` para desasignar. | 1.5H |
| 5 | Endpoint `GET /ecosystem/courses/:courseId/parallels/:parallelId/activities` — Listar actividades asignadas a un paralelo (lo que ve el estudiante). | 1.0H |
| 6 | Frontend: Componente `ActivityGrid` — Vista principal con 3 secciones por categoría. Cards de actividad con badge 🏢 EDINUN. Loading, empty y error states. Botón "Asignar" por actividad. | 3.0H |
| 7 | Frontend: Componente `ActivityCard` — Card con título, tipo (badge), categoría, nro. de preguntas, estado de asignación (asignada/no asignada), botón "Jugar" o "Asignar". | 1.5H |
| 8 | Frontend: Vista `SolveActivityView` — Resolver actividad de opción múltiple. Navegación por preguntas (anterior/siguiente). Selección de respuesta. Feedback visual correcto/incorrecto. Pantalla de resultado final con puntaje. | 4.0H |
| 9 | Frontend: Lógica de verdadero/falso dentro de `SolveActivityView` — Dos botones (V/F) por afirmación. Reutiliza la navegación y puntaje de opción múltiple. | 1.5H |
| 10 | Frontend: Lógica de emparejar dentro de `SolveActivityView` — Mecánica de selección de pares (click-to-match). Feedback visual de aciertos/errores. Puntaje. | 3.0H |
| 11 | Frontend: Modal `CreateActivityModal` — Formulario para crear actividad (visible solo para editores): título, descripción, categoría, tipo, nivel educativo, preguntas dinámicas (añadir/eliminar preguntas, opciones, marcar correcta). POST al backend. | 3.0H |
| **Total** | | **25.5H** |

---

### Nro. HU16 Tests Físicos EF

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 6 SP (parte 1 de 13 SP totales) |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como docente, quiero ver los tests físicos predefinidos del currículo nacional organizados por nivel educativo, con sus ejercicios/estaciones detallados en un carrusel visual con parámetros graduados por grado, para planificar las evaluaciones físicas de mis estudiantes. La creación de tests por docentes/editores se habilitará en un sprint posterior. |

#### Datos base (Fuente: esquema de test.docx)

| Nivel | Tests Predefinidos |
| :--- | :--- |
| **2do–4to EGB** (Elemental) | Velocidad 20m, Salto Longitud (sin carrera), Resistencia Reto 5min, Lanzamiento Pelota Tenis |
| **5to–7mo EGB** (Media) | Velocidad 30m (salida baja), Flexibilidad Sit & Reach, Abdominales 30s, Agilidad 10x5m |
| **8vo–10mo EGB** (Superior) | Velocidad 50m/60m, Resistencia Cooper 12min, Salto Vertical Sargent, Fuerza Brazos Push-ups |

#### Criterios de aceptación HU-16 (Parte 1)

| Escenario | Descripción |
| :--- | :--- |
| **Listado de Tests** | **Dado** que el docente hace clic en la pestaña "Tests" <br> **cuando** la vista se carga <br> **entonces** se muestra un listado de tests predefinidos filtrados por el nivel educativo del curso, cada uno con nombre, descripción y número de ejercicios. |
| **Carrusel de Ejercicios** | **Dado** que el docente selecciona un test <br> **cuando** se abre la vista detalle <br> **entonces** se muestra un carrusel horizontal con cards de ejercicios, cada una con: ícono, nombre del ejercicio, botón "Ver Instrucciones" (acordeón con descripción y destreza curricular), parámetro objetivo por grado, y botón "comenzar". |
| **Vista Rúbrica con Parámetros Graduados** | **Dado** que el docente ve la vista detalle de un test <br> **cuando** revisa las cards <br> **entonces** cada ejercicio muestra los parámetros objetivo graduados por grado (ej: "2do EGB: 20m en < 6 seg, 3ro EGB: < 5.5 seg, 4to EGB: < 5.0 seg"). |
| **Tests Predefinidos via Seed** | **Dado** que la base de datos se inicializa <br> **cuando** se ejecuta la migración/seed <br> **entonces** existen 3 tests base (uno por nivel) con sus 4 ejercicios cada uno, con descripciones, metas y adaptaciones curriculares extraídas del documento "esquema de test.docx". |
| **Navegación al Cronómetro** | **Dado** que el docente hace clic en "comenzar" en un ejercicio <br> **cuando** se activa la navegación <br> **entonces** se muestra un placeholder de "Cronómetro — Próximamente Sprint 6" (la implementación real es de HU16 parte 2). |

#### Tareas HU16 (Parte 1)

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Crear modelos Prisma `EfTest`, `TestExercise`, `TestScore` con relaciones. Migración de base de datos. | 2.0H |
| 2 | Endpoint `GET /ecosystem/courses/:courseId/parallels/:parallelId/tests` — Listar tests filtrados por `educationLevel`. Incluir ejercicios y último score por alumno si existe. | 2.0H |
| 3 | Seed de tests curriculares: script que carga los 3 tests base (Elemental, Media, Superior) con 4 ejercicios cada uno, con descripción, destreza, parámetros graduados y adaptaciones del documento "esquema de test.docx". | 2.5H |
| 4 | Frontend: Componente `TestListView` — Listado de tests como cards. Filtrado por nivel. Loading/empty/error states. | 2.0H |
| 5 | Frontend: Componente `TestCarousel` — Carrusel horizontal de `ExerciseCard`. Flechas de navegación ← →. Responsive. | 2.0H |
| 6 | Frontend: Componente `ExerciseCard` — Card con ícono/emoji, nombre, acordeón "Ver Instrucciones" (descripción + destreza + parámetros graduados), objetivo, botón "comenzar" (placeholder Sprint 6). | 2.0H |
| 7 | Integración: Conectar tab "Tests" en `ParallelView` → `TestListView` → `TestCarousel`. Reemplazar placeholder actual. | 1.0H |
| **Total** | | **13.5H** |

---

## 5. Resumen y Compromiso

| Historia de Usuario | Título | Story Points | Horas Estimadas |
| :--- | :--- | :--- | :--- |
| HU15 | Actividades Educativas MVP (Opción Múltiple + V/F + Emparejar) | 13 SP | 25.5 H |
| HU16 (Parte 1) | Tests Físicos EF — Seed Curricular + Carrusel + Rúbrica | 6 SP | 13.5 H |
| **Total Sprint** | | **19 SP** | **39.0 H** |

> **Análisis de Viabilidad:**
> * **Capacidad Disponible:** 40 Horas (5 días laborables).
> * **Trabajo Estimado:** 39.0 Horas.
> * **Holgura:** ~1.0 Hora (2.5%).
>
> El equipo se compromete a entregar estos 19 Puntos de Historia. El margen de 1 hora es ajustado pero viable considerando que la arquitectura base (rutas, hooks, estilos, módulo ecosystem) ya está construida desde el Sprint 4 y los patterns de modales, CRUD y servicio se replican directamente. Verdadero/Falso (1.5h) reutiliza la infraestructura de Opción Múltiple con adaptación mínima. Los modelos Prisma y endpoints siguen la misma estructura que `students` y `courses`. Si surgiera un imprevisto, la mecánica de "Emparejar" (tarea HU15-10, 3h) podría simplificarse a un placeholder con solo Opción Múltiple y V/F funcionales, moviendo Emparejar al Sprint 6 sin afectar el Sprint Goal.
