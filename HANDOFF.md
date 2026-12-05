# Handoff — typshow — 2026-12-05

## Objetivo
Nada pendiente. `v0.7.0` publicada y `main`/`development` sincronizadas.

## Estado
- PR #76 (issue #75) fusionado: tamaño de letra de las notas (A−/A+, 10–28, persistencia en `<config_dir>/notes_font_size`, vista Markdown y editor con el mismo tamaño, títulos escalados).
- PR #77 fusionado: cambio de OpenSpec archivado, `openspec/specs/gpui-ui/spec.md` actualizado, `plans/PLAN-015-ARCHIVED.md`, `docs/notas-tamano-letra.md`.
- PR #78 fusionado: release `development` → `main` (merge `5917af2`).
- `release-prepare` en verde: `Cargo.toml`/`.vampus.yml` → 0.7.0, `CHANGELOG.md` regenerado, tag `v0.7.0`, `development` sincronizada (`d4ab2ae`).
- `release` en verde (4/4 jobs): binarios `x86_64`/`aarch64-unknown-linux-gnu` y GitHub Release `typshow v0.7.0`.
- Verificación previa: 282 unit + 4 integración en verde, `clippy -D warnings` y `fmt --check` limpios.

## Pendiente
- Ninguno funcional.
- Crates.io sigue sin publicar: el paso `cargo publish` falla al verificar el manifest porque `gpui`/`gpui_platform` son dependencias git (no están en crates.io). El workflow lo marca `continue-on-error: true` a propósito y el job figura en verde. Además el nombre `typshow` en crates.io está ocupado por un crate ajeno (0.1.10).
- El job CI del PR de release (`development`, run 47572012615) no se esperó antes del merge; los checks equivalentes ya estaban en verde en #76 y #77.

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