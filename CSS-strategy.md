# CSS Strategy and good practices

## TailwindCSS

## Angular Material

## SMACSS

We are applying some [`Scalable Modular Architecture for CSS`](http://smacss.com/) features.

### Categorization

<img width="671" alt="Captura de pantalla 2023-05-19 a les 9 54 10" src="https://github.com/plastikaweb/plastikspace/assets/5324001/d3a97841-fd5a-4f59-9c2f-d294430c1023">

- **Base styles**. Regular element selectors. NO classes nor IDs. Things like main HTML, body, header styles, etc. No reset CSS, no normalize. We are using tailwind to accomplish this with `@tailwind base;`.

- **Layout**. Main design containing elements. Elements affected are the header, content (main), sidebar, footer, and grid system if used.

- **Module**. Content pieces. Tabs, buttons, lists, tables. These are the majority of the site elements.
  - Submodules. We must determine if a module is growing in complexity and split it into submodules. Different button styling, or variations on any module component.
  - Child components. We must have just the essential styles attached to a UI angular component.

- **State**. State changing for elements. Like a module variation but indicate a javascript dependency. Some examples would be interactive elements state (hover, active, default, disable).

- **Theme**. Global theme styling skins that could be changed on-the-fly. Examples could be dark, clear, or different material themes. Normally we change the base colors (primary, secondary at least), some decorative images, typography (especially with different languages). Usually aren't needed.

### Naming

- **layout names**. We could use `layout-{description}` to name different layout parts if needed. Most styling for the layout should come from `tailwindCSS` classes applied directly in `HTML`. If we have to duplicate the same styling for different components, it could be a sign that a refactor is needed in order to be `DRY`.
- **module names**. From a base description, we could add new unique property identifiers.
  ```css
     .btn {}
     .btn-lg {}
     .btn-sm {}
     .btn-default {}
     .btn-search {}
   ```
- **state names**. Same.
  ```css
     .btn {}
     .btn-is-active {}
     .btn-is-disabled {}
   ```