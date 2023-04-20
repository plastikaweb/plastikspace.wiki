## Links

- https://www.w3.org/TR/WCAG20/
- http://webaim.org/standards/wcag/checklist
- https://learn.udacity.com/courses/ud891

## Areas

- focus
  - tab order + arrow keys is ok?
  - implicitly focusable on inputs, buttons, and selects
    - automatically in the tab order
    - built-in keyboard event handling
  - just use tabindex when needed if the DOM order does not do the work
  - don't use tabindex="-1" as it is confusing for screen readers and it is considered an anti-pattern
  - what to focus? interactive controls