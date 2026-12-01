# POL-05 — Política de Uso y Protección de Datos Sensibles

* **Objetivo:** Proteger la confidencialidad de los datos personales identificativos y fiscales de los clientes (`rfc`, `correo`, `telefono`, `codigo_postal`) contra exposiciones accidentales o consultas indebidas.
* **Alcance:** Columnas clasificadas como confidenciales/personales en `public.clientes`, `auditoria.cambios_clientes`, colecciones de MongoDB y archivos de bitácora exportados.
* **Regla:** El acceso a datos personales en claro está restringido exclusivamente a roles operativos con finalidad justificada (`app_ventas` para facturación/ventas), aplicando enmascaramiento para perfiles de consulta como soporte (`soporte_ana`). Toda modificación sobre `clientes` debe auditarse mediante disparador activo, y queda estrictamente prohibido exportar o compartir bitácoras sin haber retirado previamente contraseñas o secretos en texto claro.
* **Responsable:** Decide: Gerencia Comercial y Seguridad de la Información / Ejecuta: DBA y Desarrollo.
* **Excepciones:** Extracciones completas para requerimientos legales o auditoría interna formal, autorizadas por el Área Jurídica y entregadas bajo cifrado.
* **Evidencia:** Diccionario de datos (`evidencias/diccionario-clientes.csv`), disparador activo (`evidencias/E3-disparadores.txt`) y bitácora sanitizada con `<REDACTED>` (`evidencias/E5-bitacora-postgresql.log`).
* **Revisión:** Semestral.
