# @webmobix/form-components

## 0.11.2

### Patch Changes

- 21dede3: Refresh runtime dependencies to their latest in-range releases, clearing the remaining Dependabot advisories in the published dependency trees: Tiptap 3.31 → 3.35 (pulls `prosemirror-view` ≥ 1.44, fixing an XSS in paste handling), `ajv` 8.17 → 8.20 with `fast-uri` ≥ 3.1.9, and `@stencil/react-output-target` 1.6 → 1.8 with `minimatch` ≥ 11.0.10.

## 0.11.1

### Patch Changes

- Bump `dompurify` to `^3.5.1` to resolve Dependabot security advisories in the HTML sanitizer used by `docToHtml()`.

## 0.11.0

### Minor Changes

- 3ba1bb3: Add form prefill. `wb-form-renderer` gains a `values` prop and `setValues()` method keyed by submission name (`field.<id>`) — the exact shape `wbSubmit` emits — so a saved payload can be passed back verbatim. Values are forwarded to a new `wb-form-field` `initialValue` prop that seeds text, textarea, number, date, select, checkbox, and rich text controls. Unknown keys are ignored with a warning, and unchanged prefill never overwrites user edits.

## 0.10.0

### Minor Changes

- 4649395: better cursor types on hover of fields in canvas

## 0.9.0

### Minor Changes

- 827a04d: Make inspector labels for fields and checkboxes seperate styleable through CSS vars

## 0.8.1

### Patch Changes

- eedeb13: Fix publishing flow

## 0.8.0

### Minor Changes

- 78af53f: allow hiding delelte button; inspector shows checkboxes left of labels; can add additional checkboxes as metadata to inspector; bump dependencies

## 0.7.0

### Minor Changes

- 84530a1: more css vars, allow default content on canvas when form is empty

## 0.6.0

### Minor Changes

- ef2801c: Added more CSSS variables to overwrite field styles

## 0.5.0

### Minor Changes

- 9f131f0: added new placeholde rproperty
  can now delete fields from inside editor and inspector
  no reuse of old field ids; increasing only
  better drag and drop for nested fields

## 0.4.0

### Minor Changes

- 636c111: preview canvas now shows real form element
- be3751b: Add a real select field instead of the placeholder and fix rendering bugs on Safari.

## 0.3.0

### Minor Changes

- 3748635: added a new rich text field
- 3748635: Add the `richtext` field type: a Tiptap v3 editor with a fixed toolbar (bold, italic, underline, strikethrough, H2/H3, lists, blockquote, validated links, clear formatting, undo/redo) rendered by `wb-form-field`. Rich text values serialize as Tiptap JSON document strings under the existing `field.<id>` key (`''` when empty); required and plain-text max-length validation run through the native validity flow. Adds a `placeholder` field property (richtext-only), a "Rich text" palette entry with canvas chip and inspector controls, and an exported `docToHtml()` utility (generateHTML + DOMPurify) for rendering stored documents as sanitized HTML.

## 0.2.0

### Minor Changes

- 32d9281: add design components for title, text, rows

### Patch Changes

- e10f18e: Select an element after drag and drop

## 0.1.1

### Patch Changes

- 3a2d14b: Fix broken publish: include dist/ and loader/ output in the published package. The previous 0.1.0 release shipped an empty tarball (no dist/), making it unimportable.

## 0.1.0

### Minor Changes

- 3a8e70c: added high level fields to palette like email, url, etc. and hide the type and subtype fields from the user.
