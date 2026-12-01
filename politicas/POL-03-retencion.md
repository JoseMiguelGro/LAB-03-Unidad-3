# POL-03 — Política de Retención y Conservación

* **Objetivo:** Garantizar que la evidencia de auditoría permanezca disponible durante el tiempo necesario para investigaciones y revisiones, equilibrando el cumplimiento fiscal con la protección de datos personales.
* **Alcance:** Datos personales en `public.clientes`, registros históricos en `auditoria.cambios_clientes`, bitácoras de PostgreSQL/MongoDB y solicitudes de cambio.
* **Regla:** Los registros de `auditoria.cambios_clientes` y las bitácoras exportadas de cambios de privilegios y estructura se conservarán un mínimo de 1 año (sujeto a confirmación del área jurídica respecto a obligaciones fiscales frente a derechos de cancelación). Al vencer el plazo autorizado, los registros que contengan datos personales serán anonimizados o eliminados de forma segura previa autorización conjunta del Propietario del dato y Auditoría Interna.
* **Responsable:** Decide: Área Jurídica, Auditoría Interna y Gerencia Comercial / Ejecuta: DBA.
* **Excepciones:** Cuando exista una investigación forense, auditoría en curso o requerimiento legal activo, se suspenderá toda depuración hasta el cierre formal del caso.
* **Evidencia:** Matriz de conservación (`evidencias/05-conservacion.md`), bitácoras exportadas con hash (`evidencias/E5-bitacora-postgresql.sha256`) y actas de depuración (actualmente no existe acta de depuración ejecutada).
* **Revisión:** Anual.
