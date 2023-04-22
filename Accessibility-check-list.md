## Links

- https://www.w3.org/TR/WCAG20/
- http://webaim.org/standards/wcag/checklist
- https://learn.udacity.com/courses/ud891
- https://school.geekwall.in/p/a_ueM7P3/single-page-applications-angular-js-and-accessibility
- https://angular.io/guide/accessibility
- https://app.pluralsight.com/library/courses/web-accessibility-meeting-guidelines/table-of-contents

## Main rules

* Use semantic tags like nav, aside, main, section, fieldset, header, footer etc. instead of just using div and span’s.
* Use the correct order for headings (h1-h6).
* Use alt attribute on img element.
* Use button’s for clickables. If a non-interactive element is used for the click event, make sure to add key events for keyboard accessibility.
* Associate label with the form control.
* Avoid positive tabindex .
* Add captions for video and audio.

## Helpers

- https://tailwindcss.com/docs/screen-readers

## Areas

- **Document structure**
  - use `<meta name="viewport" content="width=device-width, initial-scale=1.0, shrink-to-fit=no">` in `<head>`
  - use relative CSS units rem / em (text could be zoomed up to 200%)
  - landmarks: one per page : aside, header, main and footer
  - we can have more than one nav, normally inside another unique tags (nav inside aside, or nav inside footer)
  - nav: if we have more than one, label each one with aria-label. If one nav is for page navigation, tag this with "site", if it is for section navigation tag this with "page".
  - use headers in order: h1 (just one per page), h2, h3, h4 ...

- **Focus**
  - tab order + arrow keys is ok?
  - implicitly focusable on inputs, buttons, and selects
    - automatically in the tab order
    - built-in keyboard event handling
  - just use tabindex when needed if the DOM order does not do the work
  - don't use tabindex="-1" as it is confusing for screen readers and it is considered an anti-pattern
  - what to focus? interactive controls
  - add skip link


