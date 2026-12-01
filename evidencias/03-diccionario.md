# Evidencia 03 — Diccionario de datos operativo (Actividad 3)

El diccionario técnico extraído del motor se encuentra en `evidencias/diccionario-clientes.csv`.

## Diccionario ampliado de negocio y control (`public.clientes`)

| Columna | Clasificación (Unidad II) | Finalidad | Control aplicado | ¿Cambios auditados? | Regla de calidad |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `id` | Interna | Identificador único del cliente | Llave primaria (`BIGSERIAL`) | Sí, LAB-01 Parte B | No nulo, único, autoincremental |
| `nombre` | Dato personal | Identificación del cliente | Acceso restringido por rol | Sí, LAB-01 Parte B | `NOT NULL`, longitud <= 120 |
| `correo` | Dato personal | Notificaciones y contacto | Acceso restringido por rol | Sí, LAB-01 Parte B | `NOT NULL`, formato de email válido, único |
| `telefono` | Dato personal | Contacto comercial y soporte | Acceso restringido por rol | Sí, LAB-01 Parte B | 10 dígitos numéricos |
| `rfc` | Dato personal sensible | Facturación fiscal | Vista enmascarada para soporte (U2) | Sí, LAB-01 Parte B | Formato SAT (12-13 caracteres alfanuméricos) |
| `edad` | Dato personal | Analítica demográfica | Acceso restringido por rol | Sí, LAB-01 Parte B | Rango válido entre 18 y 120 años |
| `ciudad` | General / Ubicación | Segmentación geográfica | Acceso restringido por rol | Sí, LAB-01 Parte B | Catálogo de ciudades válidas |
| `codigo_postal` | Dato personal (domicilio) | Logística y facturación | Acceso restringido por rol | Sí, LAB-01 Parte B | 5 dígitos numéricos |
| `fecha_alta` | Interna | Control de antigüedad | `DEFAULT CURRENT_DATE` | Sí, LAB-01 Parte B | Fecha válida no futura |
| `segmento` | Interna / Comercial | Clasificación de atención | Acceso restringido por rol | Sí, LAB-01 Parte B | Valores permitidos (`regular`, `vip`, etc.) |
| `canal_alta` | Interna / Comercial | Trazabilidad de origen | Creada bajo `CAM-2026-014` | Sí, LAB-01 Parte B | Valores de canal autorizados |

## Respuestas a las preguntas

1. **¿Qué ventaja tiene guardar el significado en `COMMENT` en lugar de solo en un documento aparte?**  
   Los metadatos viajan junto con la base de datos dentro de los catálogos del sistema (`pg_description`), evitando que la documentación quede desactualizada o separada de la estructura real cuando cambian las tablas.
2. **¿Quedaron registrados los `COMMENT` en la bitácora? ¿Con qué nivel de `log_statement`?**  
   Sí, quedaron registrados en `dba.bitacora` porque PostgreSQL clasifica `COMMENT` dentro de las sentencias de definición (`ddl`), y el parámetro `log_statement` estaba configurado en `'mod'` (que incluye tanto `ddl` como modificaciones de datos).
3. **¿Qué información del diccionario debe mantenerse fuera del motor? ¿Por qué?**  
   Los detalles detallados de arquitectura de controles, procedimientos de respuesta a incidentes, matriz completa de riesgos y criterios legales de retención, para no exponer información estratégica de seguridad a cualquier usuario con permiso de lectura sobre los metadatos del catálogo.
