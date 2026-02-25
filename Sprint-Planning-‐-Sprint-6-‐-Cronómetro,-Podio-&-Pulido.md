**Fecha:** 25/02/2026
**Sprint:** 6 de 6 (Release 2/3)

---

## 1. Sprint Goal

> **"Cronómetro en Vivo, Podio & Cierre de Release"**: Completar la ejecución de tests físicos con el registro de scores por estudiante (guardado en BD), implementar la pestaña Podio con curva de distribución (Gauss) y ranking de rendimiento del paralelo, y cerrar el Release 2 con QA de flujo completo y despliegue a producción.

## 2. Detalles del Sprint

* **Fecha Inicio:** Miércoles, 25 de febrero 2026
* **Fecha Fin:** Miércoles, 4 de marzo 2026
* **Duración:** 6 días laborables

## 3. Capacidad del Equipo (Single Dev)

| Rol | Disponibilidad | Horas Efectivas/Día | Total Horas Sprint |
| :--- | :--- | :--- | :--- |
| **Fullstack Dev** | 6 Días (Mié–Mié) | 8.0 Horas | **48 Horas** |

---

## 4. Sprint Backlog (Selección)

Se han seleccionado las historias **HU16 (parte 2)** y **HU17** para cumplir con el objetivo de "Cronómetro, Podio & Cierre de Release".

### Estado de arrastre del Sprint 5

El Sprint 5 entregó exitosamente HU15 (Actividades Educativas) incluyendo un tipo adicional no planificado originalmente (Pregunta Abierta con palabras clave), y HU16 parte 1 (seed curricular, carrusel de ejercicios, vista de rúbrica). Además, se adelantó sustancialmente la **HU16 parte 2**: la vista de ejecución en vivo (`TestApplyView`) con el cronómetro de alta precisión, lista de alumnos seleccionable, y el flujo completo de seleccionar → iniciar → detener → guardar ya está construida en frontend. Lo que resta es:
- Conectar el guardado del score al **endpoint POST** de registro de scores (persistencia en BD).
- Endpoint de **historial de scores** por ejercicio por alumno (para mostrar "Último Resultado" real).
- **Manejo de entrada numérica** (para tests de tipo repeticiones/distancia, no solo cronómetro).

---

### Nro. HU16 (Parte 2) — Tests Físicos: Scoring & Persistencia

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 7 SP (restante de 13 SP totales) |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como docente, quiero que al ejecutar un test físico con el cronómetro, el tiempo/puntaje registrado se guarde en la base de datos vinculado al estudiante y al ejercicio, y que al volver a la vista del carrusel pueda ver el último resultado real de cada alumno. |

#### Criterios de aceptación HU-16 (Parte 2)

| Escenario | Descripción |
| :--- | :--- |
| **Guardar Score Cronometrado** | **Dado** que el docente detiene el cronómetro en la vista de ejecución <br> **cuando** hace clic en "Guardar" <br> **entonces** el tiempo se persiste en la tabla `TestScore` vinculado al `enrollmentId` del alumno y al `exerciseId`, y se muestra un toast de confirmación. |
| **Guardar Score Numérico** | **Dado** que el docente ejecuta un test de tipo repeticiones o distancia <br> **cuando** ingresa el valor numérico y hace clic en "Guardar" <br> **entonces** el valor se persiste en `TestScore` con el campo `score` y la unidad correspondiente. |
| **Último Resultado en Carrusel** | **Dado** que un alumno ya tiene un score registrado para un ejercicio <br> **cuando** el docente vuelve a la vista del carrusel de ejercicios <br> **entonces** la card del ejercicio muestra el "Último Resultado" real del alumno en lugar del placeholder. |
| **Historial de Scores** | **Dado** que un alumno tiene múltiples intentos de un ejercicio <br> **cuando** el docente ve la vista de ejecución <br> **entonces** puede ver el historial de intentos previos del alumno para ese ejercicio. |
| **Navegación Fluida** | **Dado** que el docente guarda un score <br> **cuando** la operación se confirma <br> **entonces** puede navegar automáticamente al siguiente alumno o volver al carrusel sin perder estado. |

#### Tareas HU16 (Parte 2)

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Backend: Endpoint `POST /ecosystem/tests/:testId/exercises/:exerciseId/scores` — Registrar score de un alumno. Validar que el enrollment pertenezca al paralelo del test. Upsert (actualizar si ya existe un score previo, o crear nuevo). | 2.0H |
| 2 | Backend: Endpoint `GET /ecosystem/tests/:testId/exercises/:exerciseId/scores?parallelId=X` — Obtener scores de todos los alumnos de un paralelo para un ejercicio. Incluir datos del alumno (nombre, avatar). | 1.5H |
| 3 | Backend: Endpoint `GET /ecosystem/tests/:testId/scores/summary?parallelId=X` — Resumen de último score por alumno por ejercicio (alimenta el "Último Resultado" del carrusel). | 1.5H |
| 4 | Frontend: Conectar `TestApplyView` al endpoint POST de scores. Integrar llamada al guardar (cronómetro y numérico). Mostrar toast de éxito/error. Actualizar estado local del alumno como "completado". | 2.5H |
| 5 | Frontend: Mostrar "Último Resultado" real en las cards del carrusel (`ExerciseCard`) consultando el endpoint de resumen de scores. | 1.5H |
| 6 | Frontend: Mini historial en la vista de ejecución — al seleccionar un alumno, mostrar sus intentos previos del ejercicio (tiempo/valor y fecha). | 1.5H |
| **Total** | | **10.5H** |

---

### Nro. HU17 — Podio / Rankings con Curva de Campana

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 8 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como docente, quiero ver un ranking de rendimiento de los estudiantes de mi paralelo basado en los resultados de los tests físicos, con una curva de distribución (campana de Gauss) que me permita identificar alumnos destacados, promedio y los que necesitan atención, y poder editar scores manualmente si es necesario. |

#### Criterios de aceptación HU-17

| Escenario | Descripción |
| :--- | :--- |
| **Vista Podio con Ranking** | **Dado** que el docente hace clic en la pestaña "Podio" <br> **cuando** la vista se carga <br> **entonces** se muestra una lista de estudiantes ordenada por rendimiento global (promedio de todos los tests), con: posición, avatar, nombre, puntaje promedio, y badge de estado (destacado / promedio / por mejorar). |
| **Curva de Distribución** | **Dado** que hay al menos 5 estudiantes con scores registrados <br> **cuando** la vista Podio se renderiza <br> **entonces** se muestra un gráfico de distribución (curva de campana) con el rendimiento del paralelo, incluyendo líneas de referencia para el promedio y el umbral mínimo. |
| **Selector de Test** | **Dado** que el paralelo tiene múltiples tests disponibles <br> **cuando** el docente interactúa con el selector <br> **entonces** puede filtrar el ranking y la curva por test individual o ver el promedio global de todos los tests. |
| **Estado Vacío** | **Dado** que no hay scores registrados <br> **cuando** la vista Podio se carga <br> **entonces** se muestra un empty state invitando al docente a completar tests con sus estudiantes para habilitar el ranking. |
| **Edición Manual de Score** | **Dado** que el docente necesita corregir un score <br> **cuando** hace clic en el ícono de edición junto a un estudiante <br> **entonces** puede modificar el puntaje manualmente y el ranking se recalcula. |

#### Tareas HU17

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Backend: Endpoint `GET /ecosystem/courses/:courseId/parallels/:parallelId/rankings` — Agregación de scores: promedio por estudiante (todos los tests o filtrado por testId), ranking ordenado, distribución estadística (media, desviación estándar, min, max). | 3.0H |
| 2 | Backend: Endpoint `PATCH /ecosystem/tests/scores/:scoreId` — Editar score manualmente. Validar permisos (solo docente del paralelo). | 1.0H |
| 3 | Frontend: Instalar `recharts`. Componente `PodioView` con layout: gráfico arriba, ranking abajo. Reemplazar placeholder actual en `ParallelView`. | 1.5H |
| 4 | Frontend: Gráfico de distribución (Curva de Campana) con `recharts` — `AreaChart` con curva gaussiana calculada a partir de los datos del endpoint. Líneas de referencia: promedio (amarillo) y umbral mínimo (rojo). Tooltip con detalle al hover. | 3.5H |
| 5 | Frontend: Componente `RankingList` — Lista ordenada con: posición (#1, #2…), avatar, nombre completo, puntaje promedio, badge de estado (🟢 Destacado / 🟡 Promedio / 🔴 Por mejorar basado en desviación estándar), botón editar score. | 2.5H |
| 6 | Frontend: Selector de test (dropdown/pills) para filtrar el ranking por test individual o "Global". Loading, empty y error states. | 1.5H |
| 7 | Frontend: Modal/inline edit de scores — al hacer clic en editar, input numérico inline con botón guardar. PATCH al backend. Recalcular ranking local. | 1.5H |
| **Total** | | **14.5H** |

---

### QA & Cierre de Release

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Prueba de flujo completo E2E: Navegación Dashboard → Curso → Paralelo → ESTUDIANTES (CRUD + compartir) → ACTIVIDADES (crear + resolver 4 tipos) → TESTS (carrusel + cronómetro + guardar score) → PODIO (ranking + curva). Documentar bugs encontrados. | 3.0H |
| 2 | Fix de bugs encontrados en QA. Ajustes de responsividad. Validaciones faltantes. Edge cases (0 estudiantes, 0 scores, tests sin ejercicios). | 3.0H |
| 3 | Build optimization: `npm run build` sin errores en ambos repos. Verificar bundle size. | 1.5H |
| 4 | Despliegue a producción: Vercel (frontend) + AWS App Runner (backend). Migración de base de datos en producción. Smoke test post-deploy. | 2.5H |
| 5 | Documentación de release: Changelog, features completados vs. planificados, features diferidos a Release 3. | 1.0H |
| **Total** | | **11.0H** |

---

## 5. Resumen y Compromiso

| Historia de Usuario | Título | Story Points | Horas Estimadas |
| :--- | :--- | :--- | :--- |
| HU16 (Parte 2) | Tests Físicos — Scoring, Persistencia & Historial | 7 SP | 10.5 H |
| HU17 | Podio / Rankings con Curva de Campana | 8 SP | 14.5 H |
| QA & Deploy | Cierre de Release 2 — QA, Fixes & Despliegue | — | 11.0 H |
| **Total Sprint** | | **15 SP** | **36.0 H** |

> **Análisis de Viabilidad:**
> * **Capacidad Disponible:** 48 Horas (6 días laborables).
> * **Trabajo Estimado:** 36.0 Horas.
> * **Holgura:** ~12.0 Horas (25%).
>
> El equipo se compromete a entregar estos 15 Puntos de Historia y cerrar el Release 2. El margen de 12 horas (25%) es holgado y permite absorber imprevistos, refinamientos de UI, y tareas de QA adicionales. La HU16 parte 2 se beneficia significativamente del trabajo adelantado en Sprint 5: la vista `TestApplyView` con cronómetro y lista de alumnos ya está funcional, lo que reduce las tareas restantes a conectar la persistencia (endpoints + integración frontend). La HU17 (Podio) es feature nuevo pero sigue patterns ya establecidos (endpoint de agregación + componente frontend con librería de gráficos). Si surgiera un imprevisto, la edición manual de scores (HU17 tarea 7, 1.5h) y el historial de intentos (HU16 tarea 6, 1.5h) podrían simplificarse sin afectar el Sprint Goal.
