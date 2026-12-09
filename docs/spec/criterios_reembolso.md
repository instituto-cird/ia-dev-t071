# Criterios · Reembolso parcial

## Definiciones
- Saldo reembolsable: el monto original del pago procesado menos la suma de lo ya reembolsado, considerando los reembolsos completados y los que se encuentran en curso.
- Orden de verificación: primero se verifica que el pago esté procesado y después el saldo. Si el pago no está procesado, se rechaza con PAYMENT_NOT_PROCESSED aunque el monto también supere el saldo.

## Requisitos (EARS)
- Cuando se pida un reembolso parcial que no supere el saldo reembolsable, el sistema deberá devolver exactamente el monto pedido.
- Si el monto pedido supera el saldo reembolsable, entonces el sistema deberá rechazar el reembolso con el código AMOUNT_EXCEEDS_BALANCE.
- Mientras el pago no se haya procesado, el sistema deberá impedir el reembolso con el código PAYMENT_NOT_PROCESSED.

## Escenarios (dado / cuando / entonces)
### Escenario 1
- Dado un pago procesado de 50.000 guaraníes con 0 ya reembolsado.
- Cuando se solicita reembolsar 25.000 guaraníes.
- Entonces se aprueba y se devuelven 25.000 guaraníes.

### Escenario 2
- Dado un pago procesado de 50.000 guaraníes con 40.000 ya reembolsado.
- Cuando se solicita reembolsar 25.000 guaraníes.
- Entonces se rechaza con AMOUNT_EXCEEDS_BALANCE y no se devuelve el dinero.

### Escenario 3
- Dado un pago procesado de 50.000 guaraníes con 40.000 ya reembolsado (completados y en curso).
- Cuando se solicita reembolsar 10.000 guaraníes.
- Entonces se aprueba, se devuelven exactamente 10.000 guaraníes y el saldo reembolsable queda en 0.

## Métrica de resultado
Cantidad de reembolsos pagados que superan el saldo reembolsable: debe ser 0.

## Guardrail
El tiempo de respuesta de pagos no aumenta respecto de la línea base (umbral por definir).

## Preguntas abiertas
1. ¿Qué estados cuentan como no procesados: pendiente, rechazado, anulado?
2. Si el pago está en disputa, ¿se bloquea el reembolso o pasa a revisión de una persona? ¿Quién define esa política?
3. ¿Hay un plazo máximo o un límite de reembolsos parciales por pago?
4. ¿Qué hace el sistema si el monto pedido es cero o negativo?
5. Si un reembolso en curso falla o se cancela, ¿cuándo se libera el saldo que tenía reservado y quién lo libera?