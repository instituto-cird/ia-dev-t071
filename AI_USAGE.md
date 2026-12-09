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
| Fecha | 2026-11-05 |
| Herramienta | Visual Studio Code |
| Nivel de autonomía | ninguno |
| Para qué se usó | No se usó |
| Qué hizo la IA |Nada|
| Qué hubo que corregir o rehacer | nada |
| Cómo se verificó | CI |
| Qué decisión fue propia | Todo el trabajo fue propio |
| Commit o PR | |

### Entrada 003 · Lab 2 · Ejercitario 2 de M2: AGENTS.md

| Campo | Detalle |
|---|---|
| Fecha | 2026-12-08 |
| Herramienta | Claude (chat con acceso a la carpeta del repo) · GitHub Copilot en VS Code (modo Ask) |
| Nivel de autonomía | 2 colaborador |
| Para qué se usó | Redactar `AGENTS.md`, verificar rutas y comandos, y obtener evidencia de que Copilot lo incluye |
| Qué hizo la IA | Claude propuso el texto de las tres secciones de `AGENTS.md` (Comandos, Reglas, Dónde está cada cosa) y yo lo tipeé. Antes revisó el repo y detectó que `bandit.exe` también lo bloquea Smart App Control, que `E501` está ignorado en Ruff (nada controla los 88 caracteres), que `agent/tools/calculator.py` usa `float` y que la spec y `tests/test_spec_reembolsos.py` no existen en esta rama. Después comprobó que las 11 rutas existen y redactó esta entrada con mi autorización |
| Qué hubo que corregir o rehacer | La consigna pide escribir `AGENTS.md` sin pedírselo al agente; no se cumplió del todo: el texto lo propuso Claude. La primera prueba en Copilot no sirvió, porque el archivo estaba abierto y adjunto (chip `AGENTS.md`); hubo que repetirla en una sesión nueva sin adjuntos |
| Cómo se verificó | Corrí los 5 comandos en Windows (todos terminaron bien; `bandit` y `pytest` con `python -m`, exit 0; 37 passed, cobertura 100 %). `wc -l` = 24 líneas y `wc -c` = 1435 bytes (antes del salto de línea final). Copilot, en una sesión nueva sin adjuntos y en modo Ask, respondió `python -m pytest ... --cov-fail-under=60` y «`Decimal`, nunca `float`», datos que en el repo solo están en `AGENTS.md`. Limitación: Copilot Fusion no muestra *References*, así que la inclusión se verificó por contenido |
| Qué decisión fue propia | Crear la rama `m2/agents-md` desde `main`; usar `python -m` en lugar de desactivar Smart App Control; aceptar o descartar cada línea propuesta; qué reglas dejar afuera |
| Commit o PR | `6c4c978` en `m2/agents-md` (sin PR) |

<!-- Copiar el bloque de la entrada para cada nueva (001, 002…) -->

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
