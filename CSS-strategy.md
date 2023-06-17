# CSS Strategy and good practices

## TailwindCSS

We are using tailwindCSS for main class styling. We extend the base tailwind.config.js file for each project declaring the color, text sizing, spacing and other needed CSS vars for this specific project.

```javascript
// BASE tailwindCSS configuration file example

/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ['./apps/**/*.{html,ts,json}', './libs/**/*.{html,ts,json}'],
  important: true,
  theme: {
    colors: {
      primary: {
        light: 'var(--primary-light)',
        DEFAULT: 'var(--primary)',
        dark: 'var(--primary-dark)',
      },
      secondary: {
        light: 'var(--secondary-light)',
        DEFAULT: 'var(--secondary)',
        dark: 'var(--secondary-dark)',
      },
      gray: {
        5: '#f2f2f2',
        10: '#e6e6e6',
        20: '#c9c9c9',
        30: '#adadad',
        40: '#919191',
        50: '#757575',
        60: '#5c5c5c',
        70: '#454545',
        80: '#2e2e2e',
        90: '#171717',
      },
      white: '#ffffff',
      black: '#000000',
      transparent: 'transparent',
      error: 'var(--error)',
      info: 'var(--info)',
      warning: 'var(--warning)',
      success: 'var(--success)',
    },
    spacing: {
      0: 0,
      tiny: 'var(--spacing-tiny)',
      sub: 'var(--spacing-sub)',
      sm: 'var(--spacing-sm)',
      md: 'var(--spacing-md)',
      lg: 'var(--spacing-lg)',
      xl: 'var(--spacing-xl)',
      xxl: 'var(--spacing-xxl)',
    },
    flexBasis: {
      0: '0',
      1: '1rem',
      2: '2rem',
      3: '3rem',
      4: '4rem',
      5: '5rem',
    },
    fontSize: {
      sub: 'var(--font-size-sub)',
      sm: 'var(--font-size-sm)',
      base: 'var(--font-size-base)',
      md: 'var(--font-size-md)',
      lg: 'var(--font-size-lg)',
      xl: 'var(--font-size-xl)',
      xxl: 'var(--font-size-xxl)',
    },
    fontWeight: {
      thin: '100',
      extralight: '200',
      light: '300',
      normal: '400',
      medium: '500',
      semibold: '600',
      bold: '700',
      extrabold: '800',
      black: '900',
    },
  },

  plugins: [
    require('tailwindcss/plugin')(({ addBase }) => {
      addBase({
        'input[type="search"]::-webkit-search-decoration': { display: 'none' },
        'input[type="search"]::-webkit-search-cancel-button': { display: 'none' },
        'input[type="search"]::-webkit-search-results-button': { display: 'none' },
        'input[type="search"]::-webkit-search-results-decoration': { display: 'none' },
      });
    }),
    require('@tailwindcss/line-clamp'),
  ],
};

```
- We use the inline class styling by default.
- If some component needs a combination of tailwindCSS classes and we need to repeat it, we'll create a custom class using the tailwindCSS classes combination needed.
- To more strict control of styling for a concrete component, we will use CSS variables to override their default values for each app.

## Angular Material

As we are using angular material components and utilities just for having a consistent set of parts with their features, we'll use tailwindCSS to add styling on top of it.

## SMACSS

We are applying some [`Scalable Modular Architecture for CSS`](http://smacss.com/) features.

### Categorization

<img width="671" alt="Captura de pantalla 2023-05-19 a les 9 54 10" src="https://github.com/plastikaweb/plastikspace/assets/5324001/d3a97841-fd5a-4f59-9c2f-d294430c1023">

- **Base styles**. Regular element selectors. NO classes nor IDs. Things like main HTML, body, button, input, lists, links, table, header styles, etc. No reset CSS, no normalize. We are using tailwind to accomplish this with `@tailwind base;`. The styles should be incremental, so at this point, we must use very basic styling that could be incremented with other categories' styles.

- **Layout**. Main design containing elements. Elements affected are the header, content (main), sidebar, footer, and grid system if used.

- **Module**. Content pieces. Tabs, buttons, lists, tables. These are the majority of the site elements.
  - Submodules. We must determine if a module is growing in complexity and split it into submodules. Different button styling, or variations on any module component.
  - Child components. We must have just the basic styles attached to a UI angular component.

- **State**. State changing for elements. Like a module variation but indicate a javascript dependency. Some examples would be interactive elements state (hover, active, default, disable).

- **Theme**. Global theme styling skins that could be changed on-the-fly. Examples could be dark, clear, or different material themes. Normally we change the base colors (primary, secondary at least), some decorative images, typography (especially with different languages). Usually aren't needed.

### Depth of Applicability

- Avoid more than 3 levels deep on selectors. 
- Use fewer selectors, preferably one.
- Use child selectors to limit depth.

```css
<!-- bad -->
#comments .comment .meta .name {}

<!-- good -->
.comment-author {}
.comment-number > a {}

a { color: #aaaaaa }
.nav > a { color: #333 }
.callout > a { color: #666 }
```

## BEM and CSS vars

- Use header comments to divide different styles in the same file.

```css
/* BLOCKS */
CSS...
/* MODIFIERS */
CSS...
```

- Sort properties in a logical order by related ones and later alphabetically [ABCSS](https://modernweb.com/ordering-css/).
- Use a naming convention methodology: [BEM](https://getbem.com/introduction/).

### Blocks

A block is an independent and reusable entity with its own meaning that represents a piece of the interface on a page.

Examples of blocks include:

* a heading
* a button
* a navigation menu
* a card

Use a block to incrementally style related child elements (separator: '__').

```css
.header {
  background: black;
}

.header__title {
  color: navy;
}

.header__nav {
  display: flex;
}
```

```html
<header class="header">
  <h1 class="header__h1">Little Taco Shop</h1>
  <nav class="header__nav">
    <ul class="header__ul">
      <li><a href="/">Home</a></li>
      <li><a href="/#menu">Menu</a></li>
    </ul>
  </nav>
</header>
```

### Elements

An element is a part of a block, tied to it semantically and functionally. It has no meaning outside of the block it belongs to. Not all blocks have elements.

Examples of elements include:

* a navigation menu (block) that contains menu items;
* a table (block) that contains rows, cells, and headings.
* a social links menu (block) that contains social icon items and logos.

<img width="928" alt="Captura de pantalla 2023-06-17 a les 11 34 54" src="https://github.com/plastikaweb/plastikspace/assets/5324001/89aec909-1e14-47fd-8f67-c96aa02089b5">

### Modifiers

Modifiers are flags set on blocks or elements; they define properties or states. They may be boolean (for example, visible: true or false) or key-value pairs (size: large, medium, small) — somewhat similar to HTML attributes, but not exactly the same. Multiple modifiers are allowed on a single item if they represent different properties.

Use a modifier to incrementally style changes (separator: '--').

```css
.btn {
  width: 100px;
  height: 100px;
  border-radius: 15px;
}

/* modifiers */
.btn--secondary {
  background_color: navy;
}

.btn--lean {
  transform: skewX(-10deg);
}

.btn--border {
  border: 1px solid black;
}

.btn--border-lg {
 border: 5px solid whitesmoke;
}
```

You can combine B and M syntaxes, for example:

```html
<header class="header">
  <h1 class="header__title">Little Taco Shop</h1>
  <nav class="header__nav">
    <button class="header__btn">A</button>
    <button class="header__btn header__btn--secondary">A</button>
    <button class="header__btn header__btn--border-lg">A</button>
  </nav>
</header>
```
In this case, there is no need to call any button classes including the "nav" fragment, it should just refer to the main container, header.

## Useful links

- [tailwindCSS](https://tailwindcss.com/)
- [Angular Material](https://material.angular.io/)
- [How to Organize CSS | Beginners BEM tutorial](https://www.youtube.com/watch?v=MNPdifWAAa4)
- [CSS Variable Secrets | Lea Verou | CSS Day 2022](https://www.youtube.com/watch?v=ZuZizqDF4q8&list=PLjnstNlepBvNqk-CeIgptyQFhZY0s5Ubp&index=21)
- [Ordering CSS for Everyone](https://modernweb.com/ordering-css/)
- [BEM](https://getbem.com/introduction/)
- [Scaling Down The BEM Methodology For Small Projects](https://www.smashingmagazine.com/2014/07/bem-methodology-for-small-projects/)
- [APRENDE a usar la METODOLOGÍA BEM](https://www.youtube.com/watch?v=6LUz0MnNCiA)
- [Why I use the BEM naming convention for my CSS](https://www.youtube.com/watch?v=SLjHSVwXYq4)



