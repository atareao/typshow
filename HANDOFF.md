# Handoff — typshow — 2026-12-05

## Objetivo
Nada pendiente de la feature «tamaño de letra de las notas»: **PR #76 fusionada** en `development`. Solo falta el PR de cierre (archivo de OpenSpec + plan + este handoff) y, cuando se decida, la release.

## Estado
- `development` contiene el merge de PR #76 (issue #75): A−/A+ en el panel de notas, rango 10–28, persistencia en `<config_dir>/notes_font_size`, vista Markdown y editor con el mismo tamaño, títulos escalados.
- Change `notas-tamano-letra` **archivado** en `openspec/changes/archive/2026-12-05-notas-tamano-letra/`; requisito aplicado a `openspec/specs/gpui-ui/spec.md`.
- `plans/PLAN-015-ARCHIVED.md`; doc en `docs/notas-tamano-letra.md`.
- `cargo test`: **282 unit + 4 integración**; `clippy -D warnings` y `fmt --check` limpios; CI del PR en verde (24m33s).
- Auditoría `@rust-reviewer`: APROBADA; verificación visual real con fixture aislado (14 → 28 px, persistencia y restauración).

## Pendiente
- Fusionar el PR de cierre (`chore/cierre-75-notas-tamano-letra`) si aún está abierto.
- Release cuando proceda: PR `development` → `main` (release-prepare + release workflows).

## Punto de partida
```bash
git checkout development && git pull origin development
cargo test && cargo clippy --all-targets -- -D warnings && cargo fmt --all -- --check
```

## Riesgos y notas
- El editor de notas no hace wrapping de líneas (previo): con 28 px hay scroll horizontal.
- El editor del título queda fijo en `FONT_SIZE_BODY` por altura de control.
- Preferencia `<config_dir>/notes_font_size`: carga estricta (fuera de rango ⇒ default) y guardado recortado.
- Pruebas manuales: copiar `.typ` + `.typshow.db` (+ `-wal`/`-shm`) a un directorio temporal; nunca usar datos reales.
- `@backend-dev` es el implementador fiable; verificar siempre con CLI.

## Metodología / reglas
SDD (OpenSpec) + TDD: issue → `openspec/changes/<feature>/` → aprobar spec → RED/GREEN/REFACTOR → `openspec archive` al mergear. Rama `feature/*` desde `development`; PR a `development`; conventional + gitmoji. Plan en `plans/PLAN-<NNN>.md` (**siguiente libre: 016**). Doc en `docs/<feature>.md`.
