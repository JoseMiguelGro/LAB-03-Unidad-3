# POL-01 — Política de Control de Acceso

* **Objetivo:** Reducir el riesgo de accesos no autorizados, uso de cuentas compartidas sin trazabilidad y acumulación de privilegios innecesarios sobre la base de datos `comercial`.
* **Alcance:** Todos los roles, usuarios humanos, cuentas de aplicación y servicios que acceden a los servidores PostgreSQL 16 y MongoDB 7 en ambientes de pruebas y producción.
* **Regla:** Todo otorgamiento o modificación de privilegios (`GRANT`, `REVOKE`, `CREATE ROLE`) requiere una solicitud aprobada por el propietario del dato correspondiente antes de su ejecución. Las conexiones por red deben exigir autenticación cifrada (`scram-sha-256`), quedando prohibido el método `trust`. El DBA y Auditoría Interna revisarán trimestralmente los privilegios vigentes contra la matriz de roles autorizados.
* **Responsable:** Decide: Gerencia Comercial (sobre datos de clientes) y Auditoría Interna (sobre esquemas de auditoría) / Ejecuta: DBA.
* **Excepciones:** Accesos de emergencia ante incidentes críticos en producción, autorizados verbalmente por la Gerencia de TI y regularizados mediante solicitud escrita en un plazo máximo de 24 horas hábiles.
* **Evidencia:** Líneas `statement: GRANT/REVOKE` en `evidencias/E5-bitacora-postgresql.log`, reporte de privilegios vigentes (`evidencias/E2-privilegios.txt`) e instantáneas de privilegios en MongoDB (`auditoria.instantaneas_privilegios`).
* **Revisión:** Semestral o tras cambios mayores en la estructura de roles.
