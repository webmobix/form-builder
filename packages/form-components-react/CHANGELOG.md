# @webmobix/form-components-react

## 0.8.2

### Patch Changes

- 21dede3: Refresh runtime dependencies to their latest in-range releases, clearing the remaining Dependabot advisories in the published dependency trees: Tiptap 3.31 → 3.35 (pulls `prosemirror-view` ≥ 1.44, fixing an XSS in paste handling), `ajv` 8.17 → 8.20 with `fast-uri` ≥ 3.1.9, and `@stencil/react-output-target` 1.6 → 1.8 with `minimatch` ≥ 11.0.10.
- Updated dependencies [21dede3]
  - @webmobix/form-components@0.11.2

## 0.8.1

### Patch Changes

- Updated dependencies
  - @webmobix/form-components@0.11.1

## 0.8.0

### Minor Changes

- 3ba1bb3: Add form prefill. `wb-form-renderer` gains a `values` prop and `setValues()` method keyed by submission name (`field.<id>`) — the exact shape `wbSubmit` emits — so a saved payload can be passed back verbatim. Values are forwarded to a new `wb-form-field` `initialValue` prop that seeds text, textarea, number, date, select, checkbox, and rich text controls. Unknown keys are ignored with a warning, and unchanged prefill never overwrites user edits.

### Patch Changes

- Updated dependencies [3ba1bb3]
  - @webmobix/form-components@0.11.0

## 0.7.0

### Minor Changes

- 4649395: better cursor types on hover of fields in canvas

### Patch Changes

- Updated dependencies [4649395]
  - @webmobix/form-components@0.10.0

## 0.6.0

### Minor Changes

- 827a04d: Make inspector labels for fields and checkboxes seperate styleable through CSS vars

### Patch Changes

- Updated dependencies [827a04d]
  - @webmobix/form-components@0.9.0

## 0.5.1

### Patch Changes

- eedeb13: Fix publishing flow
- Updated dependencies [eedeb13]
  - @webmobix/form-components@0.8.1

## 0.5.0

### Minor Changes

- 78af53f: allow hiding delelte button; inspector shows checkboxes left of labels; can add additional checkboxes as metadata to inspector; bump dependencies

### Patch Changes

- Updated dependencies [78af53f]
  - @webmobix/form-components@0.8.0

## 0.4.0

### Minor Changes

- 84530a1: more css vars, allow default content on canvas when form is empty

### Patch Changes

- Updated dependencies [84530a1]
  - @webmobix/form-components@0.7.0

## 0.3.0

### Minor Changes

- ef2801c: Added more CSSS variables to overwrite field styles

### Patch Changes

- Updated dependencies [ef2801c]
  - @webmobix/form-components@0.6.0

## 0.2.0

### Minor Changes

- 9f131f0: added new placeholde rproperty
  can now delete fields from inside editor and inspector
  no reuse of old field ids; increasing only
  better drag and drop for nested fields

### Patch Changes

- Updated dependencies [9f131f0]
  - @webmobix/form-components@0.5.0

## 0.1.0

### Minor Changes

- be3751b: Add a real select field instead of the placeholder and fix rendering bugs on Safari.

### Patch Changes

- Updated dependencies [636c111]
- Updated dependencies [be3751b]
  - @webmobix/form-components@0.4.0

## 0.0.5

### Patch Changes

- Updated dependencies [3748635]
- Updated dependencies [3748635]
  - @webmobix/form-components@0.3.0

## 0.0.4

### Patch Changes

- Updated dependencies [32d9281]
- Updated dependencies [e10f18e]
  - @webmobix/form-components@0.2.0

## 0.0.3

### Patch Changes

- 3a2d14b: Fix broken publish: include dist/ and loader/ output in the published package. The previous 0.1.0 release shipped an empty tarball (no dist/), making it unimportable.
- Updated dependencies [3a2d14b]
  - @webmobix/form-components@0.1.1

## 0.0.2

### Patch Changes

- Updated dependencies [3a8e70c]
  - @webmobix/form-components@0.1.0
