# Proposal

## Why

En la ventana del presentador, el panel de notas pinta su contenido con un tamaño de letra
**fijo** (`FONT_SIZE_BODY = 14.` en `src/gpui_ui/theme.rs`), tanto en la vista Markdown
(`note_element`) como en el editor (`TextElement`/`editor_frame`). El presentador no puede
adaptarlo a sus necesidades: notas largas en pantallas grandes, distancia al monitor o
problemas de visión obligan a acercarse o a ampliar toda la interfaz.

El issue #75 pide poder **aumentar y reducir** el tamaño de letra de las notas, con un rango
acotado y **persistencia entre sesiones**, siguiendo el patrón que ya usan el tema
(`<config_dir>/theme`) y el ancho del panel (`<config_dir>/notes_width`) en
`src/gpui_ui/config.rs`.

## What Changes

- Se añaden tokens en `src/gpui_ui/theme.rs`: `NOTES_FONT_SIZE_DEFAULT` (= `FONT_SIZE_BODY`),
  `NOTES_FONT_SIZE_MIN` (10.), `NOTES_FONT_SIZE_MAX` (28.) y `NOTES_FONT_SIZE_STEP` (1.).
- La ventana de presentador gana estado `notes_font_size: f32`, inicializado desde la
  preferencia y con `NOTES_FONT_SIZE_DEFAULT` como respaldo.
- Se añaden dos funciones puras en `src/gpui_ui/presenter.rs`:
  `clamp_notes_font_size(size)` y `notes_font_size_after_step(current, delta)`.
- La cabecera del panel de notas muestra dos controles, **A−** (`notes-font-smaller`) y
  **A+** (`notes-font-larger`), que ajustan el tamaño en un paso y lo persisten. En los
  límites, el control correspondiente se muestra deshabilitado (`control_disabled`).
- El tamaño se aplica a la **vista Markdown** (cuerpo, listas, código y títulos, estos
  escalados proporcionalmente a partir de los tokens) y al **editor** (tamaño de fuente y
  alto de línea).
- La **persistencia** replica el patrón del ancho del panel en `src/gpui_ui/config.rs`:
  `load_notes_font_size_from` / `save_notes_font_size_to` sobre
  `<config_dir>/notes_font_size`. Los valores ausentes, no numéricos o **fuera de rango**
  ⇒ tamaño por defecto al cargar; el guardado recorta (sanea) al rango válido antes de
  escribir.

## Capabilities

### New Capabilities

- `gpui-ui`: se amplía con el requisito «Tamaño de letra de las notas configurable»
  (controles A−/A+, rango, aplicación a vista y editor, persistencia).

### Modified Capabilities

- Ninguna. El ancho del panel, el render de páginas, la audiencia y el esquema SQLite no
  cambian.

## Impact

- `src/gpui_ui/theme.rs`: constantes de tamaño de letra de las notas.
- `src/gpui_ui/config.rs`: carga/guardado de la preferencia `notes_font_size`.
- `src/gpui_ui/presenter.rs`: estado, funciones puras, controles A−/A+, paso del tamaño a
  `note_element` y a `TextElement`/`editor_frame`.
- Sin cambios de esquema SQLite ni del `.typ`. Issue: #75.
