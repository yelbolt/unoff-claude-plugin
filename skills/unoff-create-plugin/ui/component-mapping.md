---
name: component-mapping
description: Reference table mapping Figma component library names to @unoff/ui npm exports and their Storybook stories. Use when looking up which npm component corresponds to a Figma component, when navigating Storybook documentation, or when translating a Figma spec into code imports. Companion to implement-design and component-library skills.
---

# Component Mapping — Figma ↔ @unoff/ui ↔ Storybook

## Overview

Names, props and variant values are **1:1 between Figma and code**: the variant
`type=primary` in Figma is `type="primary"` in the prop. Build the links from the
IDs in the tables:

| Surface       | Address                                                                        |
| ------------- | ------------------------------------------------------------------------------ |
| Figma library | `https://www.figma.com/design/RDBmy7x5HfkZHpafVqHNWQ/Unoff-v0.1?node-id={Node ID}` |
| npm package   | `@unoff/ui`                                                                    |
| Storybook docs | `https://ui.unoff.dev/?path=/docs/{Storybook ID}--documentation`              |
| Storybook story | `https://ui.unoff.dev/?path=/story/{Storybook ID}--{Key Story}`              |

## Using a Copy of the Library

Teams can duplicate the library. The file key in the URL changes, the node IDs do
not: replace `RDBmy7x5HfkZHpafVqHNWQ` with the key of the copy.

## Status Tags

Components in Figma may carry a status suffix:

| Tag      | Meaning             | Implication                           |
| --- | --- | --- |
| _(none)_ | Stable              | Safe to use in production             |
| **TbC**  | To be confirmed     | Exists but implementation may change  |
| **DdD**  | Documentation to do | Component exists, no design sheet yet |
| **WIP**  | Work in progress    | Actively being designed/developed     |

> Note: the Figma canvas pages for DdD components show `DtD` in their name — this is a typo in the file. The canonical status name is `DdD` as defined in the Getting Started page.

---

## Foundations

| Figma Name | npm Export | Storybook ID | Node ID |
| --- | --- | --- | --- |
| Colors | _(design tokens — no React component)_ | `foundations-colors-figma` | `3215-235686` |
| Texts | `texts` (utility object from `@unoff/ui`) | `foundations-text` | `3004-1903` |
| Icons | `Icon` | `foundations-icon` | `1018-525` |

### `Icon` variant reference

Storybook stories for `Icon`:

- `foundations-icon--pictogram` → `type="PICTO"`
- `foundations-icon--letter` → `type="LETTER"`

---

## Components

### Actions

| Figma Name | npm Export | Storybook ID | Key Stories | Node ID |
| --- | --- | --- | --- | --- |
| Accordion | `Accordion` | `components-actions-accordion` | `expand-collapse-input` | `1018-540` |
| Button | `Button` | `components-actions-button` | `primary`, `secondary`, `tertiary`, `destructive`, `alternative`, `icon` | `1018-526` |
| Card | `Card` | `components-actions-card` | `default`, `without-actions`, `without-title`, `filled` | `3240-172129` |
| Knob | `Knob` | — | — | `3261-32447` |
| Menu | `Menu` | `components-actions-multiple-actions` | `dropdown-icon`, `multiple-actions-icon-button`, `multiple-actions-button` | `3240-181089` |
| Segmented Control | `SegmentedControl` | `components-actions-segmented-control` | `two-items`, `three-items`, `four-items`, `five-items` | `3617-59162` |

### Assets

| Figma Name | npm Export | Storybook ID | Key Stories | Node ID |
| --- | --- | --- | --- | --- |
| Avatar | `Avatar` | `components-assets-avatar` | `defined-user`, `undefined-user` | `1018-533` |
| Section Title | `SectionTitle` | `components-assets-section-title` | `title-with-helper` | `3246-190131` |
| Thumbnail | `Thumbnail` | `components-assets-thumbnail` | `external-image` | `1018-541` |

### Dialogs

| Figma Name | npm Export | Storybook ID | Key Stories | Node ID |
| --- | --- | --- | --- | --- |
| Message | `Message` | `components-dialogs-message` | `simple-message`, `message-ticker` | `3257-5563` |
| Notification | `Notification` | `components-dialogs-notification` | `single-message`, `multiple-messages` | `3260-5687` |
| Semantic Message | `SemanticMessage` | `components-dialogs-semantic-message` | `typed-message` | `1018-535` |

### Inputs

| Figma Name | npm Export | Storybook ID | Key Stories | Node ID |
| --- | --- | --- | --- | --- |
| Dropdown | `Dropdown` | `components-inputs-dropdown` | `single-selection`, `many-options-selection`, `multiple-selection` | `1018-529` |
| Dropzone | `Dropzone` | `components-inputs-dropzone` | `image-drop-box` | `3264-25299` |
| Input | `Input` | `components-inputs-input` | `color-picker`, `numeric-stepper`, `short-text`, `long-text`, `code-snippet` | `1018-527` |
| Inputs Bar | `InputsBar` | `components-inputs-inputs-bar` | `color-parameters` | `3264-5393` |
| Multiple Slider | `MultipleSlider` | `components-inputs-multiple-slider` | `triple-values`, `editing-values`, `progressive` | `1018-534` |
| Select | `Select` | `components-inputs-select` | `check-box`, `radio-button`, `switch-button`, `multiple-choices`, `single-choice` | `1018-528` |
| Simple Slider | `SimpleSlider` | `components-inputs-simple-slider` | `age-select` | `3261-32448` |

### Lists

| Figma Name | npm Export | Storybook ID | Key Stories | Node ID |
| --- | --- | --- | --- | --- |
| Actions Item | `ActionsItem` | `components-lists-actions-item` | `single-action`, `several-actions`, `without-action-nor-thumbnail` | `3521-3669` |
| Actions List | `ActionsList` | `components-lists-actions-list` | `four-options-list`, `four-options-list-with-separator`, `four-options-list-in-groups`, `long-list-with-scroll` | `1018-532` |
| Color Item | `ColorItem` | `components-lists-color-item` | `color-sample` | `1018-542` |
| Draggable Item _(TbC)_ | `DraggableItem` | `components-lists-draggable-item` | `color-item`, `rich-color-item` | `3543-9365` |
| Keyboard Shortcut Item _(TbC)_ | `KeyboardShortcutItem` | `components-lists-keyboard-shortcut-item` | `single-key`, `combo-keys`, `several-combo-keys` | `3543-9367` |
| Members List | `MembersList` | `components-lists-members-list` | `default`, `show-all-members`, `show-one-member`, `empty-list` | `3212-5394` |
| Sortable List _(TbC)_ | `SortableList` | `components-lists-sortable-list` | `simple-colors` | `3543-9366` |
| Tabs | `Tabs` | `components-lists-tabs` | `three-tabs`, `five-tabs` | `1018-530` |

### Tags

| Figma Name | npm Export | Storybook ID | Key Stories | Node ID |
| --- | --- | --- | --- | --- |
| Chip | `Chip` | `components-tags-chip` | `new`, `pro`, `score` | `1018-531` |
| Tooltip | `Tooltip` | `components-tags-tooltip` | `single-line-bottom`, `single-line-top`, `multi-line-bottom`, `multi-line-top`, `with-image`, `long-text` | `3265-47830` |

---

## Patterns

Patterns are **composed components** — they wrap and orchestrate atomic components into opinionated layouts.

### Dialogs

| Figma Name | npm Export | Storybook ID | Key Stories | Node ID |
| --- | --- | --- | --- | --- |
| Consent _(TbC)_ | `Consent`, `ConsentConfiguration` | `patterns-dialogs-consent` | `single-vendor`, `several-vendors` | `3266-67452` |
| Dialog | `Dialog` | `patterns-dialogs-dialog` | `single-message`, `multiple-message`, `form`, `delete-dialog`, `loading-dialog`, `dialog-on-error` | `3266-67453` |

### Slots

Slots are structural layout patterns — they define where content goes, not what the content is.

| Figma Name | npm Export | Storybook ID | Key Stories | Node ID |
| --- | --- | --- | --- | --- |
| Bar _(DdD)_ | `Bar` | `patterns-slots-bar` | `default`, `truncate-left`, `truncate-right`, `truncate-solo`, `truncate-both` | `3266-67454` |
| Drawer _(TbC)_ | `Drawer` | `patterns-slots-drawer` | `default` | `3543-4195` |
| Form Item | `FormItem` | `patterns-slots-form-item` | `text-input-item`, `simple-text-item` | `1018-536` |
| Layout _(DdD)_ | `Layout` | `patterns-slots-layout` | `two-columns`, `three-columns` | `3266-67456` |
| List _(DdD)_ | `List` | `patterns-slots-list` | `default`, `message`, `loading` | `3266-67457` |
| Section _(DdD)_ | `Section` | `patterns-slots-section` | `default` | `3266-67458` |
| Simple Item _(DdD)_ | `SimpleItem` | `patterns-slots-simple-item` | `color-item` | `3266-67459` |

---

## Usage in Practice

- **Figma → code**: find the Figma name above, import its export from `@unoff/ui`, and map each variant value to the prop of the same name.
- **Code → Figma**: find the export above and open its node ID in the library.
- **From a Figma MCP server**: `get_design_context` returns instances whose `name` attribute matches the Figma name above.

`IconChip` (Tags) and the `texts` and `layouts` class objects are also exported by `@unoff/ui`.

---

## Related Skills

- **[component-library](./component-library.md)** — Full prop reference and usage examples for each component
- **[implement-design](../externals/implement-design.md)** — End-to-end workflow: Figma spec → production code
