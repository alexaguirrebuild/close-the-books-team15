<img src=".github/assets/banner.png" alt="Close the Books: conciliación bancaria explicable. Claude Code Hackathon, La Nave, Madrid, noviembre de 2026" width="100%">

<div align="center">

[![Claude Code Hackathon](https://img.shields.io/badge/Claude%20Code%20Hackathon-La%20Nave%20%C2%B7%20Madrid%202026-3DDC97?style=for-the-badge&labelColor=0B1220)](#equipo)
[![Python](https://img.shields.io/badge/Python-3.11%2B%20sin%20dependencias-3DDC97?style=for-the-badge&logo=python&logoColor=white&labelColor=0B1220)](bankrec)
[![Nota final](https://img.shields.io/badge/nota%20final-93%2F100-3DDC97?style=for-the-badge&labelColor=0B1220)](#resultados-medidos)
[![License MIT](https://img.shields.io/badge/licencia-MIT-3DDC97?style=for-the-badge&labelColor=0B1220)](LICENSE)

</div>

---

Cada mañana un tesorero abre el extracto y se encuentra cientos de líneas como `TRANSF SIN CONCEPTO`. Tiene que decidir a qué factura corresponde cada una, y si sobra o falta dinero, por qué.

**Close the Books concilia cada movimiento bancario con sus facturas y explica el porqué de cada asignación.** Cada fila sale con la regla que la decidió y su evidencia: referencia, contraparte, remesa, aviso de pago o cláusula del PDF. Lo que no sabe, lo marca para revisión en vez de forzarlo.

Reto del Claude Code Hackathon (La Nave, Madrid, 7 de noviembre de 2026) sobre los datos de Grupo Valtermia, una empresa ficticia del reto.

## Cómo decide

```mermaid
flowchart LR
    B["🏦 Movimiento bancario"] --> P["1 · Políticas escritas<br/>→ reglas que citan su apartado"]
    P --> T["2 · Reglas no escritas<br/>aprendidas de 4 años de TRAIN<br/>IBAN, alias, homónimos"]
    T --> E["3 · Estado por partida<br/>saldo abierto, plazos, devoluciones"]
    E --> X{"¿Confianza alta?"}
    X -->|"sí"| OK["✅ Asignado<br/>regla + evidencia en explain.csv"]
    X -->|"no"| H["🟡 A revisión humana<br/>UI con correcciones"]
```

| Pieza | Qué hace |
|---|---|
| [`bankrec/engine.py`](bankrec/engine.py) | Motor de casación: políticas convertidas en reglas, estado por partida |
| [`bankrec/remittance.py`](bankrec/remittance.py) · [`pdfclauses.py`](bankrec/pdfclauses.py) | Lee avisos de pago y cláusulas de las facturas en PDF |
| [`bankrec/diff.py`](bankrec/diff.py) | QA por segmento: dónde acierta y dónde no |
| [`bankrec/ui.py`](bankrec/ui.py) | Cola de revisión para el contable: corrige y re-exporta sin tocar el motor |
| [`scripts/gate.py`](scripts/gate.py) · [`submit.py`](scripts/submit.py) | Valida en local antes de cualquier envío |

## Resultados medidos

Puntuación oficial del reto: `100 × (0,5 · F1 + 0,3 · acierto + 0,2 · macro-F1 de excepciones)`.

| Medición | Nota |
|---|---|
| Holdout de TRAIN (ene-jun 2025), primera versión | 71,74 |
| Holdout tras la última ronda de mejoras (7-nov, 08:40) | **82,33** |
| Envío LIVE | 590.949 filas sobre 203.083 movimientos, validado en local |
| **Envío FINAL puntuado por la organización** | **93** |

La nota final la da el evaluador oficial sobre el envío único del día. Detalle de las mediciones previas y de lo que todavía fallaba, en [`docs/TRASPASO.md`](docs/TRASPASO.md).

## Cómo se trabajó

Equipo pequeño y tres agentes: **Claude Code** como orquestador, **Codex** para probar variantes en paralelo y **Antigravity** para leer los PDF y los avisos a escala. Las reglas para personas y agentes están en [`AGENTS.md`](AGENTS.md).

## Arrancar en 2 minutos

```
git clone https://github.com/alexaguirrebuild/close-the-books-team15 && cd close-the-books-team15
python scripts/download.py live train-lite      # o copia data/ de un compañero (pendrive) si el WiFi va lento
python -m bankrec.run --phase sample            # genera y puntúa con el evaluador oficial
```

Python 3.11 o superior, sin instalar nada. Opcional para PDF y xlsx: `pip install pypdf openpyxl`.

## Dónde está cada cosa

- `AGENTS.md`: reglas del proyecto para personas y agentes. **Léelo primero.**
- `docs/PLAN_DIA.md`: horario, reparto, protocolo de envíos y checklist FINAL.
- `docs/HERRAMIENTAS.md`: Claude, Codex y Antigravity, y quién hace qué.
- `docs/POLICIES.md`: las reglas con las que se etiquetó. Mandan sobre todo lo demás.
- `bankrec/`: el motor. `python -m bankrec.diff --segment <seg>` es la herramienta de QA.
- `scripts/submit.py`: el único camino para enviar. Valida en local y pide confirmación.

## Seguridad

El token del equipo va **solo** en `.env` (copia `.env.example`). Antes de cada commit pasa gitleaks:

```
git config core.hooksPath .githooks
```

## Equipo

Equipo 15 del Claude Code Hackathon, con [Alex Aguirre](https://github.com/alexaguirrebuild).

## Licencia

MIT. Ver [LICENSE](LICENSE).
