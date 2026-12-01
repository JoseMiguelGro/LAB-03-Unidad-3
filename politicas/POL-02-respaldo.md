# POL-02 — Política de Respaldo de Datos y Auditoría

* **Objetivo:** Evitar la pérdida irreversible de información operativa y de los registros de auditoría ante fallos de hardware, errores humanos o corrupción de contenedores.
* **Alcance:** Bases de datos `comercial` (incluyendo los esquemas `public`, `auditoria` y `gobierno` en PostgreSQL y colecciones en MongoDB) y archivos de bitácora exportados.
* **Regla:** La base de datos `comercial` y sus esquemas de auditoría deben respaldarse diariamente de forma automatizada, almacenando las copias fuera del servidor que aloja el motor. El DBA verificará mensualmente la integridad y restaurabilidad de los respaldos mediante pruebas controladas en un ambiente aislado. *El procedimiento técnico se definirá en la Unidad V.*
* **Responsable:** Decide: Gerencia de TI y Propietarios de datos / Ejecuta y verifica: DBA.
* **Excepciones:** Ninguna para ambientes de producción; en desarrollo pueden omitirse respaldos diarios si no existen datos reales o de cumplimiento.
* **Evidencia:** Registro de verificación de integridad (actualmente no existe registro automatizado de respaldos; se implementará en la Unidad V; como control parcial actual existen los hashes `evidencias/E5-bitacora-postgresql.sha256`).
* **Revisión:** Anual.
