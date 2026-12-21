# Instrucciones del proyecto

- Toda lógica de fechas, calendarios, comparaciones de "hoy" y visualización de horas debe usar la zona horaria de Colombia: `America/Bogota`.
- Las claves de fecha para citas se manejan como `YYYY-MM-DD` (`dateKey`) salvo compatibilidad explícita con datos legados.
- Permisos Firestore: médicos pueden crear/actualizar inventario y movimientos (salida por venta), y crear facturas. Admin y operador también tienen estos permisos.
- Facturación POS: permite buscar paciente por cédula/nombre; si no se encuentra, permite escribir nombre libre.
- Impresión: POS tiene ticket térmico y factura carta; historial clínico tiene PDF completo y prescripción sola.
- Landing page (`landing.html`) lee su configuración dinámica desde Firestore `config/siteConfig`. Solo admin y médicos pueden editarla desde `admin.html`.
- Archivos publicitarios (imágenes/videos) se almacenan en Firebase Storage bajo `promos/`; tienen lectura pública y escritura solo para admin/médico.
- `admin.html` requiere autenticación con rol `admin` o `medico` y `active: true`.
- Página pública `ecografias.html` (landing de ecografías con Meta Pixel): carga videos por tipo (`abdominal`, `transvaginal`, `prostata`) desde Firestore `siteMedia` con `kind: "eco"` + campo `ecografia`. Los archivos se suben a Firebase Storage en `ecografias/{tipo}/` (sin límite de tamaño; el doc guarda `url` de descarga y `storagePath`) y los videos por URL/YouTube van directo a Firestore. También lee RTDB `siteMedia/eco` por compatibilidad con videos antiguos en base64. Se administran desde el tab "Ecografías" de `admin.html`. Enlazada desde `landing.html` (nav, tarjeta de servicios, footer) y `ecoalfa.html` (footer).
