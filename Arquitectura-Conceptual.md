# Arquitectura (Conceptual)

Vista de **alto nivel** de cómo encaja el sistema. Intencionalmente sin detalles de infraestructura, esquema de datos ni endpoints — eso vive en la documentación interna del equipo.

```
   Persona (docente / estudiante / admin)
                 │
                 ▼
        ┌───────────────────┐
        │     Frontend      │   Aplicación web (Next.js / React)
        │  (UI del usuario) │
        └─────────┬─────────┘
                  │  peticiones autenticadas
                  ▼
        ┌───────────────────┐
        │       API         │   Servicios de negocio (NestJS)
        │ (lógica y reglas) │   — valida, aplica permisos, orquesta
        └─────────┬─────────┘
                  │
                  ▼
        ┌───────────────────┐
        │  Base de datos    │   PostgreSQL
        └───────────────────┘
```

## Principios
- **Cliente / servidor separados**: la UI no es la fuente de verdad; toda regla crítica se valida en la API (enfoque *Zero Trust* — no se confía en el cliente).
- **Autenticación por sesión segura**: la sesión se maneja con **cookies seguras (httpOnly)**, no con tokens expuestos en el navegador.
- **Contenido por módulos**: los módulos comparten componentes y paradigma, lo que mantiene la experiencia consistente entre áreas.

## Qué NO está aquí (a propósito)
Topología de despliegue, proveedor de nube, esquema de base de datos, rutas de API y configuración de infraestructura son **internos** y no se publican.
