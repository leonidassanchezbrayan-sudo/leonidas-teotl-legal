# Registro y seguimiento de gestiones de cobranza

Toda gestión de cobranza (correo, llamada, notificación) se registra aquí
o en el sistema de seguimiento que la reemplace, usando el mismo formato.

## Formato de bitácora

| Fecha | Expediente | Deudor | Etapa | Medio | Plantilla/Detalle | Destinatario / CC | Resultado | Responsable |
|---|---|---|---|---|---|---|---|---|
| 2026-09-18 | EJ-0001 | Ejemplo, S.A. | 1 | Correo | 01-primer-aviso.md | contacto@ejemplo.com | Entregado | (nombre) |

Columnas obligatorias:

- **Fecha**: fecha real del envío, no la fecha de captura del registro.
- **Expediente**: identificador único del caso.
- **Etapa**: 1, 2, 3 o 4, según [01-proceso-cobranza.md](01-proceso-cobranza.md).
- **Medio**: correo, llamada, notificación notarial, etc.
- **Resultado**: entregado, rebotado, respondido, sin respuesta.
- **Responsable**: quien ejecutó la gestión.

## Reglas

1. No se borran renglones. Si un dato estaba mal, se agrega una nota
   nueva corrigiendo, para conservar el historial completo.
2. La bitácora de cada expediente es la fuente para armar el expediente
   prejudicial/judicial (Etapa 4): debe poder demostrar cuántos avisos se
   dieron, cuándo, y por qué medio.
3. Antes de escalar de etapa, revisar la bitácora del expediente para
   confirmar que sí se cumplió el plazo de espera de la etapa anterior.
