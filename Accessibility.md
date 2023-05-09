## Links

- https://www.w3.org/TR/WCAG20/
- http://webaim.org/standards/wcag/checklist
- [Build more accessible Angular apps](https://codelabs.developers.google.com/angular-a11y#0)
- https://learn.udacity.com/courses/ud891
- https://school.geekwall.in/p/a_ueM7P3/single-page-applications-angular-js-and-accessibility
- https://angular.io/guide/accessibility
- https://dev.to/angular/angular-eslint-rules-for-keyboard-accessibility-236f
- [Meeting Web Accessibility Guidelines (Section 508/ WCAG 2.1)](https://app.pluralsight.com/courses/4fd6f17e-022e-4461-9b82-c8a9c05c02b4/table-of-contents)
- [ Building accessible Angular apps ](https://www.youtube.com/watch?v=d6FJg2MW-lI)
- https://dev.to/alfredoperez/learnings-from-accessibility-workshop-from-enterprise-ng-2020-2k57
- https://dev.to/mattnmoore/angular-accessibility-and-you-12g9
- https://indepth.dev/posts/1152/angular-a11y-11-tips-on-how-to-make-your-apps-more-accessible
- https://medium.com/angular-in-depth/make-your-angular-application-accessible-for-everybody-2e5e8e402387
- https://netbasal.com/accessibility-made-easy-with-angular-cdk-1caaf3d98de2
- https://medium.com/productops/preventing-accessibility-regressions-in-angular-fd29bef6d55e
- https://dev.to/anfibiacreativa/become-an-a11y-advocate-in-the-battle-for-an-inclusive-internet-part1-27cl
- [Build more accessible apps in Angular](https://www.youtube.com/watch?v=Gm_bD1abFXI)

## Helpers

- https://tailwindcss.com/docs/screen-readers

## Main rules

* Use semantic tags like nav, aside, main, section, fieldset, header, footer etc. instead of just using div and span’s.
* Use the correct order for headings (h1-h6).
* Use alt attribute on img element.
* Use button’s for clickables. If a non-interactive element is used for the click event, make sure to add key events for keyboard accessibility.
* Associate label with the form control.
* Avoid positive tabindex .
* Visual order should match DOM order.
* Add captions for video and audio.

## Areas

- document structure and semantics
  - use DOCTYPE.
  - use lang attr in HTML tag.
  - use title, dynamic using ng title strategy.
  - IE use latest document compatibility `<meta http-equiv="x-ua-compatible" content="ie=edge">`.
  - meta viewport to allow zoom: `<meta name="viewport" content="width=device-width, initial-scale=1.0, shrink-to-fit=no">`. zoom must be allowed up to 200%.
  - text size uses em or rem.
  - landmarks: header footer main aside. One per page.
  - for more than one nav, use aria-label ('site' for main site nav | 'page' for section-related nav).
  - use lists.
  - use heading:
   - in order: h1, h2, h3, h4.
   - don`t skip the heading: an h3 should be under an h2 and this should be under an h1.
   - just one h1 per page.
   - add a sitemap, for complex sites.
 - use link always as a "link" (must always have an `href` attr). If not, use a button to dispatch actions using native button events. 
 - links must have context and be descriptive. Avoid "read more..." example links text.
** - add skip link.**
  

- tables
  - use caption to describe the table contents.
  - use scope attr (col | row).
  - use thead and body.

- forms
  - use labels attached to input names.
  - add a role to form: "search" for the search form.
  - add input type attr.
**  - use fieldset and legend to describe the form or parts de form purpose.**
  - add novalidate to form. Use your own validation.

- images
  - always add alt attr to describe the meaning of images. If an image is decorative, use an empty alt attr.
  - bg images: add hidden test description inside the tag with bg image.
  - SVG: 
    - add role="img" for semantics.
    - use the <title> and <desc> for expanded content if necessary in conjunction with aria-labelledby.

    ```html
      <svg role="img" aria-labelledby="twitter-title">
        <title id="twitter-title">Follow on Twitter</title>
        <path ....>
       </svg>
     ```

- focus
  - tab order + arrow keys is ok?
  - implicitly focusable on inputs, buttons, and selects
    - automatically in the tab order
    - built-in keyboard event handling
  - just use tabindex when needed if the DOM order does not do the work
  - don't use tabindex="-1" as it is confusing for screen readers and it is considered an anti-pattern
  - what to focus on? interactive controls.
  - modals and keyboard traps.

- mobile devices
  - Content is visible at any device orientation.
  - All gestures can be operated with a single pointer.

- navigation

## Testing

- linting
  - https://github.com/angular-eslint/angular-eslint
  - https://dev.to/sandikbarr/series/20450
  - https://www.deque.com/blog/writing-automated-tests-accessibility/
  - https://marcysutton.github.io/a11y-testing-with-angular/#/
