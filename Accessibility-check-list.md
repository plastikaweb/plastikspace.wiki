## Links

- https://www.w3.org/TR/WCAG20/
- http://webaim.org/standards/wcag/checklist
- https://learn.udacity.com/courses/ud891
- https://school.geekwall.in/p/a_ueM7P3/single-page-applications-angular-js-and-accessibility
- https://angular.io/guide/accessibility
- https://app.pluralsight.com/library/courses/web-accessibility-meeting-guidelines/table-of-contents
- [Building accessible Angular apps](https://www.youtube.com/watch?v=d6FJg2MW-lI)
- [Angular Material #39 - CDK Accessibility](https://www.youtube.com/watch?v=OTysG586YSw)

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
  - use the `title` Routes property to have custom dynamic HTML title strategy.
  - use relative CSS units rem / em (text could be zoomed up to 200%).
  - use eslint rules.
  - use CDK/a11y tools. 
 
    <img width="616" alt="Captura de pantalla 2023-04-22 a les 12 31 34" src="https://user-images.githubusercontent.com/5324001/233778729-b8b0466a-0bca-4a00-9cd5-51b30716067d.png">
  - forced-colors CSS query.  

    <img width="789" alt="Captura de pantalla 2023-04-22 a les 12 26 03" src="https://user-images.githubusercontent.com/5324001/233778445-3c4ef1ff-4a6e-4cf4-bb37-2d7683ba74eb.png">
  - landmarks: one per page: aside, header, main and footer
  - we can have more than one nav, normally inside another unique tag (nav inside aside, or nav inside footer)
  - nav: if we have more than one, label each one with aria-label. If one nav is for page navigation, tag this with "site", if it is for section navigation tag this with "page".
  - use headers in order: h1 (just one per page), h2, h3, h4 ...
  - Use list tags.
  - Use alt attr with images.
  - Consider adding a sitemap, especially in large sites.

- **Forms**
  - Search forms should have role="search", and input search forms type="search".

- **Links**
  - Add context, and descriptive links text. Especially with links of type "Read more..." style, which has no meaning for screen readers. Use CSS hidden text if needed to add context.

- **Focus**
  - tab order + arrow keys is ok?
  - implicitly focusable on inputs, buttons, and selects
    - automatically in the tab order
    - built-in keyboard event handling
  - use tabindex when needed if the DOM order does not do the work
  - don't use tabindex="-1" as it is confusing for screen readers and it is considered an anti-pattern
  - what to focus on? interactive controls
  - add skip link.


