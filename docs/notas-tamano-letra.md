# Tamaño de letra de las notas

## Qué es

El panel de notas del presentador permite **aumentar y reducir** el tamaño de letra de su
contenido con los controles **A−** y **A+** de la cabecera. El ajuste se aplica a la vista
Markdown y al editor del cuerpo de la nota, y **persiste entre sesiones**.

- Rango: `NOTES_FONT_SIZE_MIN = 10` … `NOTES_FONT_SIZE_MAX = 28` (píxeles).
- Paso: `NOTES_FONT_SIZE_STEP = 1`.
- Valor por defecto: `NOTES_FONT_SIZE_DEFAULT = FONT_SIZE_BODY = 14`.

Issue: #75. Change OpenSpec: `openspec/changes/notas-tamano-letra/`.

## Ficheros implicados

| Fichero | Papel |
|---|---|
| `src/gpui_ui/theme.rs` | Tokens `NOTES_FONT_SIZE_DEFAULT/MIN/MAX/STEP`. |
| `src/gpui_ui/config.rs` | Preferencia `<config_dir>/notes_font_size`: carga estricta y guardado saneado. |
| `src/gpui_ui/presenter.rs` | Estado, funciones puras, controles A−/A+, vista Markdown y editor. |
| `src/gpui_ui/presenter.rs` (tests) | `notes_font_size_tests` y tests de config/theme. |

Sin cambios en `notes.rs`, `notes_db.rs`, `deck.rs`, `audience.rs`, SQLite ni el `.typ`.

## Cómo funciona

1. **Estado.** `PresenterView.notes_font_size` guarda el tamaño del cuerpo en píxeles. Se
   inicializa desde la preferencia (`config::load_notes_font_size_from`) o, si no hay valor
   válido, desde `NOTES_FONT_SIZE_DEFAULT`.
2. **Ajuste.** `adjust_notes_font_size(delta, cx)` aplica
   `notes_font_size_after_step(current, delta)`, que suma el paso y recorta al rango. Si el
   valor no cambia no hace nada; si cambia, actualiza el estado, **persiste** y repinta. En
   los límites, el control correspondiente se pinta con `control_disabled` y no tiene
   handler.
3. **Vista Markdown.** `note_element_with_size(el, palette, size)` usa `note_text_size`:
   párrafos, listas y bloques de código usan `size`; los títulos se escalan con
   `heading_style_at(level, size)` multiplicando la escala del tema por `size / FONT_SIZE_BODY`,
   de modo que se mantiene H1 > H2 > cuerpo.
4. **Editor.** `TextElement.font_size` fija el tamaño; `editor_frame_with_size` construye un
   `TextStyle` con ese `font_size` y deriva de él **tanto la fuente como el alto de línea**
   (`line_height_in_pixels`). Así el cursor, la selección, el subrayado del IME y el
   hit-testing siguen alineados. El editor del **título** se queda en `FONT_SIZE_BODY`
   porque su control tiene altura fija.
5. **Render defensivo.** `notes_font_size_effective()` recorta el estado antes de pintar,
   igual que `notes_panel_width()` hace con el ancho.

## Configuración

- Ruta: `$XDG_CONFIG_HOME/typshow/notes_font_size` o `~/.config/typshow/notes_font_size`.
- Contenido: el número seguido de salto de línea (p. ej. `20\n`).
- **Carga estricta:** fichero ausente, contenido no numérico/no finito o valor fuera de
  `[10, 28]` ⇒ se usa el valor por defecto (no se recorta al cargar).
- **Guardado saneado:** cada ajuste escribe el valor recortado al rango y crea el
  directorio si falta. `NaN`/`∞` al guardar ⇒ valor por defecto.
- No hay variable de entorno específica: se usa el directorio de configuración XDG estándar.

## Cómo usarlo

1. Abre una presentación con notas y muestra el panel **Notas**.
2. Pulsa **A+** para aumentar o **A−** para reducir; el cambio es inmediato en vista y edición.
3. En el mínimo, **A−** aparece deshabilitado; en el máximo, **A+**.
4. El tamaño se guarda en cada pulsación y se restaura al volver a abrir la app.

## Decisiones

- **Tamaño absoluto en píxeles, no factor global:** permite fijar un rango claro y persistir
  un valor legible; los títulos se derivan proporcionalmente.
- **Persistencia inmediata por pulsación:** el guardado es barato e idempotente, y evita
  perder el ajuste si la app se cierra de golpe.
- **Carga estricta / guardado recortado:** mismo contrato que `notes_width`, ya probado.
- **El rótulo «Notas» y el resto del chrome no escalan:** el ajuste es del contenido.
- **El editor del título no escala:** su altura de control es fija (`CONTROL_HEIGHT`).

## Limitaciones y follow-ups

- No hay atajo de teclado ni Ctrl+rueda para el tamaño; solo los botones.
- El editor de notas no hace wrapping de líneas (comportamiento previo); con tamaños grandes
  hay que desplazarse en horizontal.
- El alto de línea del editor escala con la fuente, pero los espaciados del Markdown
  (`SPACING_*`) no.
- Posible mejora futura: recordar el tamaño por presentación en vez de global.

## Verificación

- `cargo test`: 282 unitarios + 4 de integración en verde.
- `cargo clippy --all-targets -- -D warnings` y `cargo fmt --all -- --check` limpios.
- Comprobación visual con una presentación real: 14 px por defecto, cambio en vivo
  persistido, restauración a 28 px desde la preferencia, jerarquía de títulos, listas y
  bloque de código correctos.
