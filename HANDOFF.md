# Handoff — typshow — 2026-12-05

## Objetivo
Feature «tamaño de letra de las notas» implementada y en **PR #76** (issue #75). Pendiente: revisión/merge y archivar el change.

## Estado
- Rama `feature/notas-tamano-letra`, PR #76 → `development`, asignada a atareao.
- Implementación: tokens `NOTES_FONT_SIZE_*`, persistencia `<config_dir>/notes_font_size`, controles A−/A+, vista Markdown + editor (fuente y alto de línea), títulos escalados.
- `cargo test`: **282 unit + 4 integración**; `clippy -D warnings` y `fmt --check` limpios.
- Auditoría `@rust-reviewer`: **APROBADA**; menores aplicados en REFACTOR.
- Verificación visual real con fixture copiado en `/tmp/opencode/manual-typshow` (sin tocar datos del usuario): 14 px por defecto, cambio en vivo persistido y restauración a 28 px.
- Docs: `docs/notas-tamano-letra.md`; plan `plans/PLAN-015.md`; change `openspec/changes/notas-tamano-letra/`.

## Pendiente
- Revisar y mergear PR #76.
- Al mergear: `openspec archive notas-tamano-letra`, renombrar `plans/PLAN-015.md` a `plans/PLAN-015-ARCHIVED.md`; release cuando proceda.

## Punto de partida
```bash
git checkout feature/notas-tamano-letra && git pull
cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --all -- --check
gh pr view 76
```

## Riesgos y notas
- El editor de notas no hace wrapping de líneas (comportamiento previo): con 28 px hay scroll horizontal.
- El editor del título queda fijo en `FONT_SIZE_BODY` porque su control tiene altura fija.
- Preferencia: `<config_dir>/notes_font_size`; carga estricta (fuera de rango ⇒ default) y guardado recortado.
- Para pruebas manuales, copiar el `.typ` **y** su `.typshow.db` (+ `-wal`/`-shm`) a un directorio temporal; no usar los datos reales.
- `@backend-dev` sigue siendo el implementador fiable; verificar siempre con CLI.

## Metodología / reglas
SDD (OpenSpec) + TDD: issue → `openspec/changes/<feature>/` → aprobar spec → RED/GREEN/REFACTOR → `openspec archive` al mergear. Rama `feature/*` desde `development`; PR a `development`; conventional + gitmoji. Plan en `plans/PLAN-<NNN>.md` (**siguiente libre: 016**). Doc en `docs/<feature>.md`.