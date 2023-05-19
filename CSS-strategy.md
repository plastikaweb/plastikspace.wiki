# CSS Strategy and good practices

## SMACSS

We are using `Scalable Modular Architecture for CSS`.

### Categorization

- **Base styles**. Regular element selectors. NO classes nor IDs. Things like main HTML, body, header styles, etc. No reset CSS, no normalize. We are using tailwind to accomplish this with `@tailwind base;`.

- **Layout**. Main design containing elements. Elements affected are the header, content (main), sidebar, footer, and grid system if used.

- **Module**. Content pieces. Tabs, buttons, lists, tables. These are the majority of the site elements.
  - Submodules. We must figure out if a module is growing in complexity and split it into submodules. Maybe different button styling, or variations on any module component.