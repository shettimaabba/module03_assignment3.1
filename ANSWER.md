# CSS Selector Explanations

## Element selector
Targets every element of a given tag name, regardless of class or ID.
Example: `p { color: #2b2b2b; }` styles every `<p>` on the page.
Specificity: 0,0,1.

## Class selector
Targets elements with a specific `class` attribute. Reusable across many
elements and multiple classes can be combined on one element.
Example: `.product { padding: 1rem; }` styles every element with
`class="product"`.
Specificity: 0,1,0.

## ID selector
Targets the single element with a matching `id` attribute. IDs must be unique
per page.
Example: `#fullname { ... }`.
Specificity: 1,0,0 (highest of the three simple selectors).

## Descendant selector
Matches an element that is nested inside another element at any depth,
separated by a space.
Example: `.product h3` matches any `<h3>` inside any `.product`, no matter how
deeply nested.

## Child selector
Matches only an element that is a *direct* child of another, separated by `>`.
Example: `nav > ul` matches a `<ul>` that is a direct child of `<nav>`, but not
a `<ul>` nested inside a `<li>`.
Comparison: `nav ul` (descendant) would match both.

## Pseudo-class selector
Targets an element based on its state or position rather than its markup.
Examples: `button:hover` (pointer is over it), `button:disabled` (disabled
attribute present), `.product:first-of-type` (first sibling of its type).
Pseudo-classes use a single colon `:`; pseudo-elements (like `::first-letter`)
use a double colon `::`.