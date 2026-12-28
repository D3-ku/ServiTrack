# ServiTrack — Notas de arquitectura

## Estado actual
- Fase 1: Diseño de Base de Datos (en progreso)
- Modalidad: Desarrollo individual (mentoría con Gemini y Claude; no generar módulos completos ni código listo para copiar/pegar salvo pedido explícito o ejemplo mínimo).
- Infraestructura extra: Obsidian (bóveda local sobre `docs/` o proyecto) y servidor Debian (respaldo/staging pendiente de configurar).

## Alcance (MVP)
- Clientes: registro rápido, contacto, dirección y notas.
- Materiales: catálogo con precios de referencia y carga rápida al presupuestar.
- Presupuestos y trabajos: cálculo automático de materiales + mano de obra, vista compartible para el cliente.
- Estados y pagos: estados del trabajo (por confirmar) y cobros (pendiente, seña, pagado).
- Agenda: organización por días para evitar superposiciones.

## Stack y entorno
- Frontend: HTML5, CSS3
- Backend: PHP
- Base de datos: MySQL / SQL (administración con SQLyog)
- Entorno: Linux Mint, VS Code, Git & GitHub, Obsidian, servidor Debian (pendiente)

## Reglas de sincronización
- Fuente de verdad: `README.md`, `docs/proyecto.md` y (cuando exista) `sql/schema.sql`.
- Al cerrar una decisión en Obsidian, actualizar `docs/proyecto.md` y re-subir el resumen al cuaderno de Gemini y a Project Knowledge de Claude.
- El servidor Debian queda marcado como "por confirmar" en rutas/servicios hasta su configuración.

## Decisiones cerradas
- (Completar a medida que se cierren tablas, relaciones, estados y rutas).

## Convenciones
- Código y BD en español; tablas y columnas en `snake_case` (ej: `fecha_creacion`).
- Consultas preparadas y separación entre lógica y vista.
- Trabajo en ramas `feat/<modulo>` sobre `main`.
