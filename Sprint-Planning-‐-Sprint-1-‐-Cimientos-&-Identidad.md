**Fecha:** 03/02/2026
**Sprint:** 1 de 3 (Release 1/3)

---

## 1. Sprint Goal

> **"Infraestructura & Identidad Diferenciada"**: Desplegar la arquitectura base en la nube (Vercel/AWS) y habilitar el sistema de **Registro Diferenciado**, permitiendo que el sistema reconozca a Docentes (vía código institucional) y Estudiantes, sentando las bases de datos para el modelo de "Vitrina".

## 2. Detalles del Sprint

* **Fecha Inicio:** Martes, 03 de febrero 2026
* **Fecha Fin:** Martes, 10 de febrero 2026
* **Duración:** 6 días hábiles (1.2 semanas)

## 3. Capacidad del Equipo (Single Dev)

| Rol | Disponibilidad | Horas Efectivas/Día | Total Horas Sprint |
| :--- | :--- | :--- | :--- |
| **Fullstack Dev** | 6 Días | 8.0 Horas | **48 Horas** |

---

## 4. Sprint Backlog (Selección)

Se han seleccionado las historias **HU01** y **HU02** para cumplir con el objetivo de "Identidad Institucional".

### Nro. HU01 Título: Infraestructura & Estructura Institucional

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 13 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como administrador del sistema, quiero que la plataforma cuente con una base de datos operativa y las tablas de instituciones configuradas, para soportar el registro de docentes mediante códigos oficiales de EDINUN. |

#### Criterios de aceptación HU-01

| Escenario | Descripción |
| :--- | :--- |
| **Conexión a Base de Datos** | **Dado** que el backend inicia su ejecución <br> **cuando** intenta conectar con Supabase mediante las variables de entorno configuradas <br> **entonces** la conexión se establece exitosamente y permite consultas a la tabla `institutions`. |
| **Health Check del API** | **Dado** que el backend está desplegado <br> **cuando** se realiza una petición GET al endpoint `/api/health` <br> **entonces** el sistema responde con un estado 200 OK y el mensaje "Service Available". |
| **Migración Institucional** | **Dado** que se ejecuta el script de inicialización <br> **cuando** el ORM interactúa con la BD <br> **entonces** se crean las tablas `profiles` e `institutions` con el campo `registry_code` único. |
| **Pipeline CI/CD** | **Dado** que se hace un push a la rama `main` <br> **cuando** GitHub Actions detecta el cambio <br> **entonces** se ejecuta el build y el despliegue automático de la arquitectura base. |

#### Tareas HU01

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Inicialización del proyecto NestJS (Backend) y NextJS (Frontend). | 2.0H |
| 2 | Configuración de proyecto en Supabase y esquema de seguridad. | 1.0H |
| 3 | Configuración de variables de entorno y validación con Zod. | 1.5H |
| 4 | Configuración de Prisma/TypeORM y modelos `profiles` e `institutions`. | 2.5H |
| 5 | Creación del `HealthController` y documentación inicial Swagger. | 1.5H |
| 6 | Configuración de Pipeline CI/CD en GitHub Actions hacia Vercel/AWS. | 4.0H |
| 7 | Script SQL inicial DDL y Carga de Códigos Institucionales (Seed). | 3.5H |
| 8 | Configuración de Linter y Prettier para el Monorepo. | 2.0H |
| **Total** | | **18.0H** |

---

### Nro. HU02 Título: Registro Diferenciado & Login

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 13 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como nuevo usuario, quiero registrarme como Docente (usando mi código institucional) o Estudiante, para ser reconocido por el sistema con el rol correcto en el Dashboard. |

#### Criterios de aceptación HU-02

| Escenario | Descripción |
| :--- | :--- |
| **Validación de Docente** | **Dado** que el usuario selecciona rol "Docente" <br> **cuando** ingresa un `registry_code` inexistente <br> **entonces** el sistema bloquea el registro y muestra "Código institucional inválido". |
| **Registro de Estudiante** | **Dado** que el usuario selecciona rol "Estudiante" <br> **cuando** completa email y contraseña <br> **entonces** el sistema permite el registro directo y asigna el rol `student`. |
| **Inicio de Sesión** | **Dado** que el usuario está registrado <br> **cuando** ingresa sus credenciales válidas <br> **entonces** el sistema genera un token JWT y lo reconoce según su rol. |
| **Seguridad de Password** | **Dado** que un usuario crea su cuenta <br> **cuando** el sistema guarda la información <br> **entonces** la contraseña debe estar encriptada mediante Hashing (Bcrypt). |
| **Acceso Demo** | **Dado** que es un entorno de pruebas <br> **cuando** se usa el botón "Acceso Docente Demo" <br> **entonces** el sistema loguea automáticamente a un perfil vinculado a una institución real. |

#### Tareas HU02

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Maquetación de `RegisterPage.tsx` con Toggle de roles (Docente/Estudiante). | 3.0H |
| 2 | Componente de formulario con validación de Código Institucional. | 2.5H |
| 3 | Servicio Backend `AuthService` (Lógica de validación de códigos + Roles). | 3.5H |
| 4 | Endpoint `POST /api/auth/register` y `POST /api/auth/login`. | 2.0H |
| 5 | Implementación de Hashing de contraseñas y manejo de JWT. | 2.0H |
| 6 | Lógica de persistencia de sesión en Cookies (HttpOnly). | 1.5H |
| 7 | Integración de `AuthGuard` para protección de rutas del Dashboard. | 2.0H |
| 8 | Pruebas de flujo de registro (Docente vs Estudiante) y manejo de errores. | 2.0H |
| **Total** | | **18.5H** |

---

## 5. Resumen y Compromiso

| Historia de Usuario | Título | Story Points | Horas Estimadas |
| :--- | :--- | :--- | :--- |
| HU01 | Infraestructura & Estructura Institucional | 13 SP | 18.0 H |
| HU02 | Registro Diferenciado & Login | 13 SP | 18.5 H |
| **Total Sprint** | | **26 SP** | **36.5 H** |

> **Análisis de Viabilidad:**
> * **Capacidad Disponible:** 48 Horas (6 días laborables).
> * **Trabajo Estimado:** 36.5 Horas.
> * **Holgura:** ~11.5 Horas (24%).
>
> El equipo se compromete a entregar estos 26 Puntos de Historia. El margen de 11.5 horas es ideal para resolver cualquier inconveniente técnico con el despliegue inicial y asegurar que la validación de códigos institucionales funcione correctamente desde el primer día.