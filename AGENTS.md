# AGENTS.md — LegacyPay (ia-dev-abenitez6)

## Comandos
- Instalar: `uv sync --all-groups`
- Estilo: `uv run --frozen ruff check .`
- Tipos: `uv run --frozen mypy app/ --ignore-missing-imports`
- Seguridad: `uv run --frozen python -m bandit -r app/ -ll -q`
- Pruebas: `uv run --frozen python -m pytest -q --cov=app --cov-fail-under=60`
- En Windows, `pytest` y `bandit` se llaman con `python -m`: Smart App Control bloquea los `.exe` (error 4551). En CI (Linux) se usan directos.
- Una tarea está terminada cuando pasan estilo, tipos, seguridad y pruebas.

## Reglas
- Montos de dinero con `Decimal`, nunca `float`. `agent/tools/calculator.py` usa `float`: no tomarlo como ejemplo para montos.
- No leer, mostrar ni modificar `.env`. Como referencia, usar `.env.example`.
- No agregar dependencias sin explicar por qué. Respetar `exclude-newer` de `pyproject.toml`.
- Pagos y reembolsos: cambios chicos y con prueba. Los revisa una persona.

## Dónde está cada cosa
- API: `app/main.py` (FastAPI). Mock del LLM: `app/mock_llm.py`
- Agente y herramientas: `agent/core.py`, `agent/tools/`
- Pruebas: `tests/`
- Operación: `docs/RUNBOOK_TROUBLESHOOTING.md`, `docs/VERIFY_SETUP.md`
- Uso de IA: `AI_USAGE.md`
- Planificado (rama `m2/criterios-reembolso`, sin fusionar): spec `docs/spec/criterios_reembolso.md` y pruebas `tests/test_spec_reembolsos.py`
- Planificado: decisiones de arquitectura en `docs/adr/`
