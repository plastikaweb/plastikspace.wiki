## Links

- https://www.w3.org/TR/WCAG20/
- http://webaim.org/standards/wcag/checklist
- https://learn.udacity.com/courses/ud891
- https://school.geekwall.in/p/a_ueM7P3/single-page-applications-angular-js-and-accessibility
- https://angular.io/guide/accessibility
- https://dev.to/angular/angular-eslint-rules-for-keyboard-accessibility-236f
- [Meeting Web Accessibility Guidelines (Section 508/ WCAG 2.1)](https://app.pluralsight.com/courses/4fd6f17e-022e-4461-9b82-c8a9c05c02b4/table-of-contents)
- [ Building accessible Angular apps ](https://www.youtube.com/watch?v=d6FJg2MW-lI)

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
- document structure
  - use DOCTYPE.
  - use lang attr in HTML tag.
  - meta viewport to allow zoom: `<meta name="viewport" content="width=device-width, initial-scale=1.0, shrink-to-fit=no">`.
  - landmarks: header footer main aside.
  - for more than one nav, 
- tables
  - use caption to describe the table contents.
  - use scope attr (col | row).
  - use thead and body.

- forms
  - use labels attached to input names.

- focus
  - tab order + arrow keys is ok?
  - implicitly focusable on inputs, buttons, and selects
    - automatically in the tab order
    - built-in keyboard event handling
  - just use tabindex when needed if the DOM order does not do the work
  - don't use tabindex="-1" as it is confusing for screen readers and it is considered an anti-pattern
  - what to focus? interactive controls
  - add skip link
  - modals and keyboard traps