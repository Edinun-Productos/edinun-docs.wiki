Aquí tienes el **Sprint Planning** detallado para el **Sprint 2**, siguiendo el formato y la continuidad de tu planificación del Sprint 1.

---

**Fecha:** 11/02/2026
**Sprint:** 2 de 3 (Release 2/3)

---

## 1. Sprint Goal

> **"Visualización Centralizada & Control de Acceso"**: Construir el Dashboard principal ("La Vitrina") integrando los 4 nodos de servicio y aplicando la **Lógica de Invitado**, asegurando que la interfaz diferencie visual y funcionalmente entre servicios accesibles y módulos bloqueados según el rol del usuario.

## 2. Detalles del Sprint

*   **Fecha Inicio:** Miércoles, 11 de febrero 2026
*   **Fecha Fin:** Miércoles, 18 de febrero 2026
*   **Duración:** 6 días hábiles.

## 3. Capacidad del Equipo (Single Dev)

| Rol | Disponibilidad | Horas Efectivas/Día | Total Horas Sprint |
| :--- | :--- | :--- | :--- |
| **Fullstack Dev** | 6 Días | 8.0 Horas | **48 Horas** |

---

## 4. Sprint Backlog (Selección)

Para este Sprint, nos enfocamos en el **Frontend (UI/UX)** y la **Lógica de Estado** del usuario. Se han seleccionado las historias **HU03, HU04, HU07 y HU06**.

### Nro. HU03 Título: Dashboard Hub "Vitrina" (Layout & Sidebar)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 8 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como usuario autenticado, quiero ver un panel de control limpio con una barra de navegación y un área de bienvenida, para tener un punto de partida claro antes de acceder a los servicios. |

#### Criterios de aceptación HU-03

| Escenario | Descripción |
| :--- | :--- |
| **Estructura Responsiva** | **Dado** que accedo desde un móvil <br> **cuando** cargo el dashboard <br> **entonces** el Sidebar debe colapsar en un menú "hamburguesa" y el contenido adaptarse verticalmente. |
| **Bienvenida Personalizada** | **Dado** que me llamo "Juan" <br> **cuando** entro al sistema <br> **entonces** debo ver un mensaje de saludo dinámico "Hola, Juan". |
| **Persistencia del Layout** | **Dado** que navego entre secciones del Hub <br> **cuando** cambio de ruta <br> **entonces** el Sidebar y el Header no deben recargarse (SPA navigation). |

#### Tareas HU03

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Crear estructura base `DashboardLayout` (Grid CSS + Sidebar fijo). | 3.5H |
| 2 | Componente `Sidebar` con navegación activa (Next/Link) y colapsable. | 3.0H |
| 3 | Integrar datos del usuario (Contexto/Zustand) para el mensaje de Bienvenida. | 2.0H |
| 4 | Ajustes de CSS/Tailwind para Breakpoints móviles. | 2.5H |
| **Total** | | **11.0H** |

---

### Nro. HU04 Título: Cards de Servicios (Nodos)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 5 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como usuario, quiero ver tarjetas claras para Blink, EdiHub, Sice y EF, para identificar rápidamente a qué plataforma deseo entrar. |

#### Criterios de aceptación HU-04

| Escenario | Descripción |
| :--- | :--- |
| **Visualización de Nodos** | **Dado** que estoy en el Home <br> **cuando** carga la página <br> **entonces** veo exactamente 4 tarjetas principales con sus iconos y descripciones. |
| **Interacción Básica** | **Dado** que paso el mouse sobre una tarjeta <br> **cuando** hago hover <br> **entonces** la tarjeta debe elevarse o cambiar de color para indicar interactividad. |

#### Tareas HU04

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Diseño del componente `ServiceCard` (Icono, Título, Descripción, Call to Action). | 3.0H |
| 2 | Recopilación y optimización de assets gráficos (Logos de los 4 nodos). | 1.5H |
| 3 | Implementación de Grid System para las cards (Auto-fill/Auto-fit). | 2.0H |
| 4 | Configuración de array de datos estáticos para los 4 servicios. | 1.0H |
| **Total** | | **7.5H** |

---

### Nro. HU07 Título: Lógica de Invitado (Bloqueo)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 5 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como usuario invitado (sin código institucional), quiero ver los servicios internos bloqueados visualmente, para entender que necesito permisos adicionales para acceder a ellos. |

#### Criterios de aceptación HU-07

| Escenario | Descripción |
| :--- | :--- |
| **Estado Bloqueado** | **Dado** que soy un usuario con rol `guest` <br> **cuando** veo las cards de "Sice" o "EF" <br> **entonces** deben aparecer en escala de grises y con un icono de candado. |
| **Prevención de Click** | **Dado** que una tarjeta está bloqueada <br> **cuando** intento hacer click <br> **entonces** el sistema no realiza ninguna redirección. |
| **Estado Activo** | **Dado** que soy Docente <br> **cuando** veo las mismas cards <br> **entonces** aparecen a todo color y el botón dice "Ingresar". |

#### Tareas HU07

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Definir lógica de permisos: `PermissionsMap` (Rol vs Servicio). | 2.0H |
| 2 | Actualizar `ServiceCard` para aceptar props `isLocked` y `lockedMessage`. | 2.5H |
| 3 | Estilos visuales para estado deshabilitado (Grayscale, cursor not-allowed). | 2.0H |
| 4 | Lógica en el Dashboard para inyectar el estado de bloqueo según el rol del usuario. | 2.0H |
| **Total** | | **8.5H** |

---

### Nro. HU06 Título: Perfil de Usuario & Header

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 5 SP |
| **Prioridad** | Will Have (Adelantado de Sprint 3 por dependencia visual) |
| **Historia de Usuario** | Como usuario, quiero ver mi avatar y rol en la cabecera, y poder cerrar sesión de forma segura. |

#### Criterios de aceptación HU-06

| Escenario | Descripción |
| :--- | :--- |
| **Badge de Rol** | **Dado** que soy estudiante <br> **entonces** veo una etiqueta (Badge) junto a mi foto que dice "Estudiante". |
| **Logout** | **Dado** que despliego el menú de usuario <br> **cuando** hago click en "Cerrar Sesión" <br> **entonces** se elimina la cookie/token y soy redirigido al Login. |

#### Tareas HU06

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Componente `Header` y `UserDropdown`. | 3.0H |
| 2 | Generador de Avatar por iniciales (si no hay foto). | 1.0H |
| 3 | Implementación de función `Logout` (llamada a API + limpieza frontend). | 2.0H |
| 4 | Integración del Header en el Layout principal. | 1.0H |
| **Total** | | **7.0H** |

---

## 5. Resumen y Compromiso

| Historia de Usuario | Título | Story Points | Horas Estimadas |
| :--- | :--- | :--- | :--- |
| HU03 | Dashboard Hub "Vitrina" | 8 SP | 11.0 H |
| HU04 | Cards de Servicios | 5 SP | 7.5 H |
| HU07 | Lógica de Invitado | 5 SP | 8.5 H |
| HU06 | Perfil de Usuario & Header | 5 SP | 7.0 H |
| **Total Sprint** | | **23 SP** | **34.0 H** |

> **Análisis de Viabilidad:**
> *   **Capacidad Disponible:** 48 Horas.
> *   **Trabajo Estimado (Tareas):** 34.0 Horas.
> *   **Holgura (Buffer):** 14.0 Horas (29%).
>
> **Nota del Planning:** Aunque el *Release Plan* original estimaba 46 horas para este bloque (dejando poco margen), al desglosar las tareas técnicas se observa que gran parte de la complejidad backend ya se resolvió en el Sprint 1. El trabajo es mayoritariamente Frontend/Componentes, lo que reduce la estimación real a 34 horas.
>
> **Estrategia:** Se mantiene el buffer de 14 horas para pulir detalles visuales (CSS/Animaciones) que suelen consumir más tiempo del esperado, y para asegurar que la integración de la **HU07 (Lógica de Invitado)** quede robusta antes de conectar las redirecciones finales en el Sprint 3.