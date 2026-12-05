# Tasks

## 0. Preparación

- [x] 0.1 Rama `feature/notas-tamano-letra` desde `development`; issue #75 referenciado.

## 1. Tokens del tamaño de letra (RED → GREEN) — `theme.rs`

- [x] 1.1 Test (RED): `NOTES_FONT_SIZE_MIN < NOTES_FONT_SIZE_DEFAULT < NOTES_FONT_SIZE_MAX`, `NOTES_FONT_SIZE_DEFAULT == FONT_SIZE_BODY` y `NOTES_FONT_SIZE_STEP > 0.` ⇒ `tokens_tamano_letra_notas`.
- [x] 1.2 GREEN: declarar los cuatro tokens en `theme.rs`; `cargo test` en verde.

## 2. Lógica pura (RED → GREEN) — `presenter.rs`

- [x] 2.1 Test (RED): `clamp_notes_font_size` recorta por debajo del mínimo y por encima del máximo y deja pasar los intermedios ⇒ `clamp_tamano_letra`.
- [x] 2.2 Test (RED): `notes_font_size_after_step(current, delta)` suma el paso y recorta en ambos sentidos ⇒ `tamano_tras_paso`.
- [x] 2.3 GREEN: implementar ambas funciones puras; `cargo test` en verde.

## 3. Persistencia del tamaño (RED → GREEN) — `config.rs`

- [x] 3.1 Test (RED): `save_notes_font_size_to`/`load_notes_font_size_from` hacen round-trip de un valor válido ⇒ `round_trip_tamano_letra`.
- [x] 3.2 Test (RED): fichero ausente ⇒ `None` ⇒ `tamano_letra_ausente_none`.
- [x] 3.3 Test (RED): contenido no numérico o no finito ⇒ `None` ⇒ `tamano_letra_invalido_none`.
- [x] 3.4 Test (RED): valor fuera de rango (alto/bajo) ⇒ `None` al cargar (cae al tamaño por defecto), NO se recorta ⇒ `tamano_letra_fuera_de_rango_none`.
- [x] 3.5 Test (RED): `save_notes_font_size_to` recorta antes de escribir y crea el directorio padre ⇒ `tamano_letra_recorta_y_crea_dir`.
- [x] 3.6 GREEN: `NOTES_FONT_SIZE_FILE`, `notes_font_size_path`, `load_notes_font_size_from`, `save_notes_font_size_to`; `cargo test` en verde.

## 4. Estado y arranque (RED → GREEN) — `presenter.rs`

- [x] 4.1 Test (RED): `PresenterView` inicializa `notes_font_size` desde la preferencia cuando existe y desde `NOTES_FONT_SIZE_DEFAULT` cuando no ⇒ `arranque_tamano_letra`.
- [x] 4.2 GREEN: campos `notes_font_size` y `notes_font_size_path`; constructor interno `new_with_paths` (el actual `new_with` delega con la ruta por defecto de fuente); `cargo test` en verde.

## 5. Controles A−/A+ y aplicación en la vista (RED → GREEN) — `presenter.rs`

- [x] 5.1 Test (RED): `note_element` usa el tamaño recibido para cuerpo, listas y código, y escala los títulos manteniendo H1 > H2 > cuerpo ⇒ `vista_usa_tamano_de_estado`.
- [x] 5.2 Test (RED): el ajuste desde los controles sanea, actualiza el estado y persiste ⇒ `controles_ajustan_y_persisten`.
- [x] 5.3 GREEN: controles `notes-font-smaller`/`notes-font-larger` en la cabecera (deshabilitados en los límites), métodos de ajuste con persistencia, `note_element_with_size(el, p, size)`; `cargo test` en verde.

## 6. Aplicación al editor (RED → GREEN) — `presenter.rs`

- [x] 6.1 Test (RED): el estilo del editor se construye con el tamaño de estado y su alto de línea es proporcional ⇒ `editor_usa_tamano_de_estado`.
- [x] 6.2 GREEN: `TextElement` recibe `font_size`; `editor_frame` y `request_layout` derivan fuente y alto de línea del tamaño; `cargo test` en verde.

## 7. Cierre

- [x] 7.1 Auditoría `@rust-reviewer` (arquitectura, tests, clippy) y remediación de hallazgos.
- [x] 7.2 `cargo fmt --all -- --check`, `cargo clippy --all-targets -- -D warnings` y `cargo test` limpios.
- [x] 7.3 Verificación manual sobre una presentación real: A+/A−, límites, persistencia tras reiniciar y edición con el tamaño elegido.
- [x] 7.4 `docs/notas-tamano-letra.md` creada; el change se archivará al mergear.
