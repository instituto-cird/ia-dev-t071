# AI_USAGE.md · Registro de uso de IA

> Este archivo documenta el **origen** del trabajo: qué hizo la IA, qué hizo la persona y cómo se verificó. Se completa en cada laboratorio. En las revisiones y en la defensa final se puede preguntar por cualquier entrada. El formato es un criterio del programa.

## Cuándo registrar

**Se registra cuando hubo una decisión, no cuando hubo un autocompletado.**

Se registra si:
- El pedido se reescribió tres veces o más hasta obtener el resultado
- La salida no funcionó al primer intento y hubo que depurarla
- Se aceptó un diseño que la persona no había pensado antes
- Se **rechazó** una sugerencia (por seguridad, rendimiento o corrección)
- La IA **inventó** algo (librería, función, dato) y se detectó
- Un agente modificó varios archivos o ejecutó comandos
- Se usó IA para diagnosticar un error

No hace falta registrar el autocompletado de un `import`, de un nombre de variable o de un bloque que la persona iba a escribir de todos modos.

> **Regla práctica:** si dentro de tres meses no se va a recordar por qué el código quedó así, se registra.

## Niveles de autonomía

Se usan los cinco niveles de Feng, McDonald y Zhang (2025), definidos por el rol de la persona frente al agente: **1 operador** (la persona planifica y ejecuta; la IA sugiere a pedido) · **2 colaborador** (trabajo compartido; la persona puede tomar el control) · **3 consultor** (el agente planifica y ejecuta; la persona orienta en momentos clave) · **4 aprobador** (el agente trabaja solo; la persona destraba bloqueos y aprueba acciones importantes) · **5 observador** (la persona solo revisa el registro o detiene al agente).

Fuente: Feng, K. J. K., McDonald, D. W. y Zhang, A. X. (2025). *Levels of Autonomy for AI Agents*. arXiv:2506.12469. Preprint sin revisión por pares.

---

## Entradas

### Entrada 000 · Lab 0 · Onboarding

| Campo | Detalle |
|---|---|
| Fecha | 2026-11-13 |
| Herramienta | Claude Code (en Visual Studio Code) |
| Nivel de autonomía | 1 operador |
| Para qué se usó | Diagnosticar errores |
| Qué hizo la IA | Sugirió a pedido cómo diagnosticar errores |
| Qué hubo que corregir o rehacer | Nada |
| Cómo se verificó | CI |
| Qué decisión fue propia | Revisé las sugerencias y decidí qué cambios aplicar |
| Commit o PR | #1 |

<!-- Copiar el bloque de la entrada para cada nueva (001, 002…) -->

### Entrada 002 · M2 · Criterios de reembolso parcial

**Mi hipótesis antes de pedir:** 

Creo que, si pido "agregar reembolsos parciales" sin más, el agente estaría rellenando lo que falta con supuestos propios o inventando valores no indicados, a fin de obtener un resultado más preciso, tendría que brindar un mejor contexto.

| Campo | Detalle |
|---|---|
| Fecha | 2026-12-02 |
| Herramienta | Claude |
| Nivel de autonomía | 2 (colaborador) |
| Para qué se usó | Redactar los criterios de reembolso parcial (EARS, escenarios, métrica, guardrail y preguntas abiertas)| 
| Qué hizo la IA | Me guió en los requisitos EARS y propuso escenarios, métrica, guardrail y preguntas abiertas. Propuso la segunda prueba (`test_aprueba_reembolso_dentro_del_saldo`, incluido el campo `monto_devuelto`) |
| Qué hubo que corregir o rehacer | La métrica contaba rechazos y no reembolsos pagados en exceso. Unifiqué el verbo en los escenarios |
| Cómo se verificó | Revisión manual de los montos de cada escenario contra los requisitos |
| Qué decisión fue propia | Usar pago no procesado como estado que impide el reembolso; incluir los reembolsos en curso en el saldo; verificar primero el estado y después el saldo; código PAYMENT_NOT_PROCESSED; guardrail sobre pagos |
| Commit o PR | Rama m2/criterios-reembolso |

**Pez de colores:** chat nuevo de Claude (herramienta), solo con `criterios_reembolso.md` adjunto.

- Qué entendió distinto: supuso que el pago no procesado se verifica antes que el saldo (la spec no fijaba el orden) y dedujo la fórmula del saldo reembolsable a partir de los escenarios. Además señaló huecos: sin código ni escenario para pago no procesado, sin caso límite (monto igual al saldo), montos cero o negativos y pedidos simultáneos.
- Cantidad de diferencias: 2 de interpretación y 4 huecos.
- Qué cambié en la spec: definí el saldo reembolsable incluyendo los reembolsos en curso, fijé el orden de verificación (estado antes que saldo), agregué el código PAYMENT_NOT_PROCESSED, agregué el escenario 3 (monto igual al saldo) y las preguntas 4 (monto cero o negativo) y 5 (liberación del saldo reservado si un reembolso en curso falla).
- Autoría: Claude propuso la segunda prueba. Claude insertó la plantilla con huecos y propuso la redacción de las definiciones, del escenario 3 y de las preguntas 4 y 5; las decisiones fueron mías. Claude también aplicó estas correcciones en AI_USAGE.md con mi autorización.

---

## Resumen por laboratorio

Al cerrar cada laboratorio se completa una fila. Al final del programa, cada participante tiene sus propios números de **autonomía** y **retrabajo**, dos métricas que aparecen en descripciones de puestos de equipos que trabajan con agentes (revisadas por el programa en 2026, uso interno).

| Lab | Entradas | Nivel más usado | Parte hecha por el agente (aprox. %) | Parte que hubo que rehacer (aprox. %) |
|---|---|---|---|---|
| Lab 0 | | | | |
| Lab 1 | | | | |
| Lab 2 | | | | |
| Lab 3 | | | | |
| Lab 4 | | | | |
