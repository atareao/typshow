## ADDED Requirements

### Requirement: Tamaño de letra de las notas configurable

El panel de notas SHALL permitir ajustar el tamaño de letra de su contenido entre
`NOTES_FONT_SIZE_MIN` y `NOTES_FONT_SIZE_MAX` (inclusive), en pasos de
`NOTES_FONT_SIZE_STEP`, mediante dos controles **A−** (`notes-font-smaller`) y **A+**
(`notes-font-larger`) en la cabecera del panel. El tamaño SHALL aplicarse tanto a la vista
Markdown (cuerpo, listas y bloques de código, y títulos escalados proporcionalmente) como
al editor de texto (tamaño de fuente y alto de línea). El tamaño elegido SHALL **persistir
entre sesiones**, restaurándose al arrancar. Sin preferencia válida, el tamaño por defecto
SHALL ser `NOTES_FONT_SIZE_DEFAULT`. Al alcanzar un límite, el control que lo superaría
MUST mostrarse deshabilitado.

#### Scenario: Aumentar el tamaño

- **GIVEN** un tamaño actual menor que `NOTES_FONT_SIZE_MAX`
- **WHEN** el usuario pulsa A+
- **THEN** el tamaño aumenta `NOTES_FONT_SIZE_STEP` y las notas se repintan de inmediato

#### Scenario: Reducir el tamaño

- **GIVEN** un tamaño actual mayor que `NOTES_FONT_SIZE_MIN`
- **WHEN** el usuario pulsa A−
- **THEN** el tamaño disminuye `NOTES_FONT_SIZE_STEP` y las notas se repintan de inmediato

#### Scenario: Límite superior

- **GIVEN** un tamaño actual igual a `NOTES_FONT_SIZE_MAX`
- **WHEN** el panel de notas se muestra
- **THEN** A+ aparece deshabilitado y el tamaño no aumenta

#### Scenario: Límite inferior

- **GIVEN** un tamaño actual igual a `NOTES_FONT_SIZE_MIN`
- **WHEN** el panel de notas se muestra
- **THEN** A− aparece deshabilitado y el tamaño no disminuye

#### Scenario: Aplicación a la vista Markdown

- **GIVEN** una nota con párrafo, lista, bloque de código y títulos de varios niveles
- **WHEN** el tamaño de letra cambia
- **THEN** todos esos elementos se pintan con el nuevo tamaño y los títulos conservan su
  jerarquía (H1 > H2 > cuerpo)

#### Scenario: Aplicación al editor

- **GIVEN** el editor de notas activo
- **WHEN** el tamaño de letra cambia
- **THEN** el texto del editor y su alto de línea usan el nuevo tamaño, sin recortes ni
  solapes

#### Scenario: Persistencia al ajustar

- **GIVEN** un tamaño ajustado distinto del guardado
- **WHEN** el usuario pulsa A+ o A−
- **THEN** el tamaño saneado se escribe en la preferencia de tamaño de letra de las notas

#### Scenario: Restauración al arrancar

- **GIVEN** una preferencia de tamaño de letra guardada y válida
- **WHEN** la app arranca
- **THEN** el panel de notas se muestra con ese tamaño

#### Scenario: Preferencia inválida o ausente

- **GIVEN** una preferencia de tamaño de letra ausente, no numérica o fuera de rango
- **WHEN** la app arranca
- **THEN** el panel de notas usa `NOTES_FONT_SIZE_DEFAULT`
