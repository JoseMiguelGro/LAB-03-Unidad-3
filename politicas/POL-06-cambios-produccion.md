# POL-06 — Política de Gestión de Cambios en Producción

* **Objetivo:** Eliminar modificaciones no autorizadas en la estructura, configuración o controles de auditoría del ambiente de producción (definido en la Unidad I como el entorno operativo que soporta datos reales y procesos de negocio de Comercializadora Norte).
* **Alcance:** Todo cambio de esquema (`DDL`), parámetros del servidor (`ALTER SYSTEM`), privilegios o estado de disparadores en los servidores de producción.
* **Regla:** Antes de aplicar un cambio en producción, debe existir un folio registrado y aprobado por el Comité de cambios en `gobierno.solicitudes_cambio` con ventana de mantenimiento definida. Durante la ejecución, el DBA operará exclusivamente dentro de dicha ventana manteniendo activa la bitácora del servidor (`log_statement = 'mod'`), quedando prohibido desactivar disparadores de auditoría. Después del cambio, se actualizará el diccionario/catálogo y se conciliará la bitácora contra los folios aprobados.
* **Responsable:** Decide: Comité de cambios / Ejecuta: DBA / Concilia: Auditoría Interna.
* **Excepciones:** Cambios de emergencia para contener incidentes activos de seguridad o caída del servicio, los cuales deberán documentarse en `gobierno.solicitudes_cambio` a más tardar al siguiente día hábil.
* **Evidencia:** Tabla `gobierno.solicitudes_cambio` (`CAM-2026-014`), reporte de conciliación (`evidencias/06-conciliacion.md`) y bitácora del servidor (`evidencias/E5-bitacora-postgresql.log`).
* **Revisión:** Anual.
