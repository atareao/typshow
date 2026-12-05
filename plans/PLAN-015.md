# PLAN-015 — Tamaño de letra configurable en el panel de notas

- Issue: #75
- Change OpenSpec: `openspec/changes/notas-tamano-letra/`
- Rama: `feature/notas-tamano-letra` (desde `development`)

## Objetivo

Que el presentador pueda ajustar el tamaño de letra de las notas (vista Markdown y editor)
con A−/A+, dentro de un rango acotado, y que la preferencia persista entre sesiones.

## Mapa arquitectónico

- `src/gpui_ui/theme.rs` — tokens de diseño: `NOTES_FONT_SIZE_DEFAULT`, `NOTES_FONT_SIZE_MIN`,
  `NOTES_FONT_SIZE_MAX`, `NOTES_FONT_SIZE_STEP`.
- `src/gpui_ui/config.rs` — preferencias XDG: `notes_font_size` (mismo patrón que `theme` y
  `notes_width`; carga descarta valores inválidos, guardado recorta).
- `src/gpui_ui/presenter.rs` — estado `PresenterView.notes_font_size`; funciones puras
  `clamp_notes_font_size` y `notes_font_size_after_step`; controles en la cabecera del panel;
  `note_element` (vista Markdown) y `TextElement`/`editor_frame` (editor).
- Sin cambios en `notes.rs`, `notes_db.rs`, `deck.rs`, `audience.rs` ni en el esquema SQLite.

## Decisiones de diseño

1. **Tamaño absoluto en píxeles, no factor de escala.** El estado guarda el tamaño del cuerpo
   (`f32` px). Los títulos se derivan proporcionalmente con los tokens existentes
   (`FONT_SIZE_TITLE / FONT_SIZE_BODY`, `FONT_SIZE_SUBTITLE / FONT_SIZE_BODY`), de modo que
   la jerarquía visual se mantiene al ampliar o reducir.
2. **Paso discreto de 1 px** con rango [10, 28]; los controles se deshabilitan en los
   límites en lugar de quedarse pulsables sin efecto.
3. **Persistencia inmediata por pulsación** (no al cerrar): el ajuste es idempotente y el
   guardado es barato, igual que el ancho se persiste al soltar el asa.
4. **Carga estricta, guardado saneado**, coherente con `notes_width`: un valor fuera de
   rango en disco se descarta (se usa el default), nunca se recorta al cargar.
5. **El rótulo «Notas» de la cabecera es chrome**, no contenido de la nota: no escala.

## Tareas

1. Tokens en `theme.rs` + test de invariantes.
2. Funciones puras `clamp_notes_font_size` / `notes_font_size_after_step` + tests.
3. Persistencia en `config.rs` (`NOTES_FONT_SIZE_FILE`, `notes_font_size_path`,
   `load_notes_font_size_from`, `save_notes_font_size_to`) + tests (round-trip, ausente,
   inválido, fuera de rango, recorte al guardar).
4. Estado y arranque: `notes_font_size` / `notes_font_size_path`, constructor
   `new_with_paths` para inyectar rutas en tests; `new_with` conserva su firma.
5. Controles A−/A+ (`notes-font-smaller`, `notes-font-larger`) en la cabecera; métodos de
   ajuste que sanean, repintan y persisten; `note_element` recibe el tamaño.
6. Editor: `TextElement { font_size }`; `editor_frame`/`request_layout` derivan fuente y
   alto de línea del tamaño (el alto de línea de `TextStyle` es proporcional al tamaño).
7. Auditoría, verificación manual, doc y archivo del change.

## Verificación

- `cargo test` (unitarios + integración) en verde.
- `cargo clippy --all-targets -- -D warnings` y `cargo fmt --all -- --check` limpios.
- Manual sobre presentación real: A+/A− visibles, límites deshabilitados, persistencia tras
  reiniciar, edición y vista con el mismo tamaño.

## Riesgos

- **Geometría del editor**: el alto de línea debe derivarse del mismo `TextStyle` que la
  fuente; si se mezcla `window.line_height()` con un tamaño distinto, el cursor y la
  selección quedan desalineados.
- **Títulos**: escalar solo el cuerpo dejaría los títulos sin cambios; hay que escalarlos
  proporcionalmente y comprobar que H1 > H2 > cuerpo.
- **Verificar sobre datos reales**, no solo con tests: abrir una presentación con notas
  largas y comprobar recortes/solapes en vista y edición.
