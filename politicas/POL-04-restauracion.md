# POL-04 — Política de Restauración de Datos

* **Objetivo:** Prevenir la sobrescritura no autorizada de datos productivos, la pérdida de transacciones recientes o la alteración de la trazabilidad durante procesos de recuperación.
* **Alcance:** Todos los conjuntos de datos de `comercial` en PostgreSQL 16 y MongoDB 7, especialmente ante incidentes de corrupción o modificaciones erróneas masivas.
* **Regla:** Ninguna restauración total o parcial sobre el ambiente de producción podrá ejecutarse sin la autorización escrita del Propietario del dato afectado y de la Gerencia de TI. Toda restauración puntual de registros (como la corrección de un RFC erróneo) debe ejecutarse con los mecanismos de auditoría activos para que quede registrado el valor anterior y el restaurado. *El procedimiento técnico se definirá en la Unidad V.*
* **Responsable:** Decide: Gerencia Comercial (Propietario) y Gerencia de TI / Ejecuta: DBA.
* **Excepciones:** Restauraciones en ambientes aislados de pruebas para validar respaldos o investigar incidentes forenses, autorizadas por el DBA líder.
* **Evidencia:** Solicitud aprobada en `gobierno.solicitudes_cambio` y registro del cambio en `auditoria.cambios_clientes` (`evidencias/E4-muestra-auditoria.txt`).
* **Revisión:** Anual.
