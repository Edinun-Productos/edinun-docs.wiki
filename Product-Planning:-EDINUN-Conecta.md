> **Redactado por:** Estefano Proaño
> **Fecha:** 02 de Febrero del 2026 
> **Proyecto:** EDINUN Conecta - Ecosistema Phygital

## Áreas de Valor

| **Área** | **Subcategoría** | **Justificación** |
| :--- | :--- | :--- |
| **Diferenciador** | *Phygital Hub* (Vitrina) | A diferencia de plataformas cerradas, centralizamos nodos externos e internos en una "Vitrina" de acceso público que motiva al usuario a validar su material físico para desbloquear la interacción digital. |
| **Habilitador** | *Operational Efficiency* | Abrir la capacidad para que docentes como **Edwin** gestionen cientos de alumnos en múltiples paralelos de forma automatizada, eliminando el registro manual uno a uno. |
| **Condiciones de entrada** | *Security & Compliance* | Proporcionar un entorno **Zero Trust** donde la identidad institucional (Docente) y la validación de material original (Libro) sean el requisito mínimo para interactuar. |

---

## Visión del Producto

**PARA** instituciones y docentes que luchan con la gestión de recursos dispersos y alumnos sin material original.
**QUE** necesitan optimizar la administración de sus cursos y centralizar el acceso a múltiples plataformas educativas.
**EL** producto **EDINUN Conecta**
**ES UNA** plataforma centralizada de gestión educativa y validación de recursos "Phygital".
**QUE** faciltia a docentes la administración masiva de paralelos y recursos, mientras permite a los estudiantes acceder a todo su ecosistema digital con una sola identidad.
**A DIFERENCIA DE** herramientas dispersas y fragmentadas (Excel, WhatsApp y links sueltos) que generan carga administrativa y piratería.
**NUESTRO PRODUCTO** brinda un ecosistema unificado que valida en tiempo real la autenticidad del material físico para habilitar experiencias digitales sin fricción.

---

## Product Backlog Alto Nivel (Épicas)

| Nro. | Título Épicas | Historia de usuario |
| :--- | :--- | :--- |
| **EP01** | **Identidad Institucional** | COMO **Edwin** (Docente), QUIERO registrarme con mi código institucional, PARA asegurar que mi cuenta esté vinculada a mi escuela y materiales oficiales. |
| **EP02** | **Hub de Servicios (Vitrina)** | COMO **Abigail** (Estudiante), QUIERO ver todos mis módulos (Blink, EF, etc.) en un solo sitio, PARA no tener que recordar múltiples usuarios y contraseñas. |
| **EP03** | **Gestión de Paralelos** | COMO **Edwin**, QUIERO crear múltiples paralelos (A, B, C) bajo un mismo nivel, PARA administrar a mis 200+ alumnos de forma organizada. |
| **EP04** | **Validación Phygital** | COMO administrador, QUIERO validar códigos de libros vía API de EDIHub, PARA garantizar que solo usuarios con material original accedan a los módulos internos. |
| **EP05** | **Matriculación Ágil** | COMO **Abigail**, QUIERO unirme a la clase de mi profesor escaneando un código o usando un PIN, PARA no depender de procesos administrativos lentos. |
| **EP06** | **Onboarding Masivo** | COMO **Edwin**, QUIERO cargar mi lista de estudiantes mediante un archivo (CSV/Excel), PARA no perder 20 minutos de mi clase registrando alumnos uno por uno. |
| **EP07** | **Analítica de Uso** | COMO institución, QUIERO ver reportes de activación de licencias y uso de nodos, PARA medir el impacto de la plataforma en el aprendizaje. |

---

## Product Roadmap

| | **Release 1: "Vitrina & Acceso"** | **Release 2: "Automatización Operativa"** | **Release 3: "Ecosistema & Escala"** |
| :--- | :--- | :--- | :--- |
| **Market Map** | Lanzar el Hub centralizado con redirección segura a nodos externos y registro diferenciado por roles. | Activar módulos internos (EF/Socioemocional) mediante validación de códigos de libro y creación de paralelos. | Escalar la plataforma con carga masiva de alumnos, analítica avanzada y notificaciones de expiración. |
| **Feature/Benefit map (MVP)** | Dashboard de Nodos (Hub). Modo Invitado (Solo lectura). Registro institucional (Docente). Registro simple (Estudiante). | Validación vía API EDIHub. CRUD de Cursos/Paralelos. Generación de Códigos de Invitación. Unirse a clase (Estudiante). | Carga Masiva (CSV). Reportes de progreso. Gestión de perfiles avanzados. Notificaciones Push/Email. |
| **Architecture map** | Frontend Next.js + Supabase Auth. | Backend NestJS + API Integración. | Workers para carga masiva + Microservicios de Analítica. |

---

**Última actualización:** 28 de octubre de 2025  
**Responsable:** Estefano Proaño