**Estado:** Aprobado para Ejecución
**Fecha:** 03/02/2026
**Proyecto:** EDINUN Conecta - Escuela Politécnica Nacional
**Sprint:** 1 de 3 (Release 1)

---

## 1. Sprint Goal

> **"Infraestructura & Reconocimiento"**: Desplegar la arquitectura base en la nube (Vercel/AWS) y habilitar el mecanismo de autenticación funcional (Login tradicional + Demo), asegurando que el sistema reconozca a los usuarios (Docentes) mediante credenciales seguras y tokens de sesión.

## 2. Detalles del Sprint

* **Fecha Inicio:** Martes, 03 de febrero 2026
* **Fecha Fin:** Lunes, 16 de febrero 2026
* **Duración:** 10 días hábiles (2 semanas)

## 3. Capacidad del Equipo (Single Dev)

| Rol | Disponibilidad | Horas Efectivas/Día | Total Horas Sprint |
| :--- | :--- | :--- | :--- |
| **Fullstack Dev** | 10 Días | ~5.6 Horas | **56 Horas** |

---

## 4. Sprint Backlog (Selección)

Se han seleccionado las historias **HU01** y **HU02** para cumplir con el objetivo de "Cimientos".

### Nro. HU01 Título: Infraestructura Base (Backend)

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 13 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como administrador del sistema, quiero que la plataforma cuente con una base de datos operativa y un backend desplegado, para soportar las transacciones de los usuarios y asegurar la disponibilidad del servicio. |

#### Criterios de aceptación HU-01

| Escenario | Descripción |
| :--- | :--- |
| **Conexión a Base de Datos** | **Dado** que el backend inicia su ejecución <br> **cuando** intenta conectar con Supabase mediante las variables de entorno configuradas <br> **entonces** la conexión se establece exitosamente y no se registran errores en el log. |
| **Health Check del API** | **Dado** que el backend está desplegado <br> **cuando** se realiza una petición GET al endpoint `/api/health` <br> **entonces** el sistema responde con un estado 200 OK y el mensaje "Service Available". |
| **Migración Inicial** | **Dado** que se ejecuta el script de inicialización <br> **cuando** el ORM interactúa con la base de datos vacía <br> **entonces** se crean las tablas `Usuario` y `Rol` con sus llaves foráneas. |
| **Pipeline CI/CD** | **Dado** que se hace un push a la rama `main` <br> **cuando** GitHub Actions detecta el cambio <br> **entonces** se ejecuta el build y el despliegue automático a Vercel (Front) y AWS/Render (Back). |

#### Tareas HU01

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Inicialización del repositorio Monorepo con Turborepo (Apps: `web`, `api`). | 2.0H |
| 2 | Configuración de proyecto en Supabase y variables de entorno (`.env`). | 1.0H |
| 3 | Configuración de `ConfigModule` en NestJS (Validación Joi/Zod). | 1.5H |
| 4 | Configuración de TypeORM/Prisma y conexión segura SSL. | 2.5H |
| 5 | Creación del `HealthController` y endpoint `/api/health`. | 1.0H |
| 6 | Configuración de Swagger (OpenAPI) para documentación. | 1.5H |
| 7 | Configuración de Pipeline CI/CD en GitHub Actions. | 4.0H |
| 8 | Configuración de Linter (ESLint) y Formatter (Prettier). | 2.0H |
| 9 | Script SQL inicial DDL para tablas `users`, `roles`. | 2.5H |
| **Total** | | **18.0H** |

---

### Nro. HU02 Título: Login funcional

| Sección | Descripción |
| :--- | :--- |
| **Estimación** | 13 SP |
| **Prioridad** | Must Have |
| **Historia de Usuario** | Como usuario registrado (Docente), quiero iniciar sesión utilizando mis credenciales institucionales, para ser reconocido por el sistema y acceder a funcionalidades privadas. |

#### Criterios de aceptación HU-02

| Escenario | Descripción |
| :--- | :--- |
| **Inicio de Sesión Exitoso** | **Dado** que el usuario está en la interfaz "Iniciar Sesión" <br> **cuando** ingresa correo "docente@edinun.edu.ec" y contraseña válida <br> **entonces** el sistema genera un token JWT y redirige al Home. |
| **Validación de Campos Vacíos** | **Dado** que el usuario está en el formulario <br> **cuando** intenta enviar sin correo o contraseña <br> **entonces** el sistema bloquea el envío y muestra "Campos obligatorios". |
| **Credenciales Inválidas** | **Dado** que el usuario ingresa datos erróneos <br> **cuando** hace clic en "Entrar" <br> **entonces** el sistema muestra el error "Credenciales incorrectas" sin revelar qué campo falló. |
| **Botón Demo Tutor** | **Dado** que es un entorno de pruebas <br> **cuando** se hace clic en "Acceso Demo Docente" <br> **entonces** el sistema autocompleta credenciales y loguea automáticamente al usuario seed. |
| **Seguridad de Token** | **Dado** que el login es exitoso <br> **cuando** el servidor responde <br> **entonces** el token se almacena de forma segura (Cookie HttpOnly o memoria) y no en localStorage. |

#### Tareas HU02

| No. | Tarea | Effort-Hours |
| :--- | :--- | :--- |
| 1 | Maquetación de `LoginPage.tsx` (UI limpia, sin Google Auth aún). | 2.0H |
| 2 | Componente `LoginForm` con validaciones de cliente (Zod). | 2.5H |
| 3 | Server Action `loginAction` para comunicación segura con API. | 2.0H |
| 4 | Servicio Backend `AuthService` (Validación de Password + Generación JWT). | 3.0H |
| 5 | Endpoint `POST /api/auth/login` en Controller. | 1.0H |
| 6 | DTOs `LoginInput` y `LoginOutput` con validaciones. | 0.5H |
| 7 | Implementación de Hashing de contraseñas (`bcrypt`). | 1.0H |
| 8 | Creación de SEED de datos (Usuario "Docente" de prueba). | 1.5H |
| 9 | Implementación de `JwtGuard` (Middleware de seguridad). | 2.0H |
| 10 | Integración Front-Back y manejo de errores UI. | 1.5H |
| 11 | Lógica de persistencia de sesión segura. | 1.5H |
| **Total** | | **18.5H** |

---

## 5. Resumen y Compromiso

| Historia de Usuario | Título | Story Points | Horas Estimadas |
| :--- | :--- | :--- | :--- |
| HU01 | Infraestructura Base | 13 SP | 18.0 H |
| HU02 | Login funcional | 13 SP | 18.5 H |
| **Total Sprint** | | **26 SP** | **36.5 H** |

> **Análisis de Viabilidad:**
> * **Capacidad Disponible:** 56 Horas.
> * **Trabajo Estimado:** 36.5 Horas.
> * **Holgura:** ~19.5 Horas (35%).
>
> El equipo se compromete a entregar estos 26 Puntos de Historia, dejando un margen saludable para resolver imprevistos de configuración de AWS/Vercel típicos de la primera semana de proyecto.