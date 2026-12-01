# Evidencia 02 — Propietarios, custodios y usuarios (Actividad 2)

## Matriz ampliada de responsables

| Conjunto de datos | Propietario | Custodio | Usuarios autorizados | Quién aprueba accesos | Quién aprueba correcciones |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `comercial.public.clientes` (PostgreSQL) | Gerencia Comercial | DBA | `app_ventas` (SELECT, UPDATE), `soporte_ana` (SELECT) | Gerencia Comercial | Gerencia Comercial |
| `auditoria.cambios_clientes` (PostgreSQL) | Auditoría Interna | DBA (solo administración técnica; sin borrado) | Auditoría Interna (SELECT), función `SECURITY DEFINER` (INSERT) | Auditoría Interna | Inmutable (no se corrige) |
| Bitácora de PostgreSQL (`dba.bitacora`) | Seguridad de la Información / Auditoría Interna | DBA | DBA y Auditoría Interna (previo enmascaramiento de secretos) | Seguridad de la Información | Inmutable (no se altera) |
| `comercial.clientes` (MongoDB) | Gerencia Comercial | DBA | Aplicación de tienda y analítica | Gerencia Comercial | Gerencia Comercial |
| `comercial.system.profile` (MongoDB) | Auditoría Interna / Seguridad | DBA | Auditoría Interna y DBA | Auditoría Interna | Inmutable (se exporta con hash) |

## Respuestas a las preguntas

1. **¿Por qué el propietario de `auditoria.cambios_clientes` no debería ser el mismo que opera `clientes`?**  
   Por el principio de **separación de funciones**: si quien opera o administra `clientes` también gobierna su auditoría, podría alterar o eliminar registros para encubrir modificaciones no autorizadas.
2. **¿Quién debería poder leer las bitácoras y la vista `dba.bitacora`?**  
   Únicamente personal autorizado de **Seguridad de la Información**, **Auditoría Interna** y el **DBA** bajo estricta confidencialidad, ya que como se comprobó en el LAB-01 (Actividad 6), las sentencias SQL registradas pueden exponer contraseñas en texto claro o datos personales (RFC, correos).
3. **¿Qué ocurre con la responsabilidad sobre un dato cuando nadie la tiene asignada?**  
   Se produce un vacío de gobierno: nadie valida si un cambio fue legítimo, nadie autoriza correcciones y nadie responde ante inconsistencias o incidentes, tal como ocurrió al inicio de la unidad con el RFC alterado de María García sin que existiera evidencia ni responsable claro.
