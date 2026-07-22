# HTML/CSS — Self-Check

Attempt everything from memory first. Don't peek at the answer key until you've written something down for each one.

## Quick questions

1. What's the difference between `<section>` and `<div>`? When would you use each?
2. Why does `<label for="x">` need to match an `id="x"` on the input? What breaks if it doesn't?
3. What does `box-sizing: border-box` change about how `width` is calculated?
4. In flexbox, which property controls alignment along the **main axis**, and which controls the **cross axis**?
5. When would you reach for CSS Grid instead of Flexbox?
6. Why does `position: absolute` sometimes seem to "not work" / jump to an unexpected corner of the page?
7. What's the difference between `display: none` and `visibility: hidden`?
8. What does "mobile-first" mean in the context of media queries — do you write `min-width` or `max-width` queries as your base case?
9. Rank these by specificity, highest to lowest: `.card`, `#header`, `div`, inline `style=""`.
10. Two `<div>`s stacked vertically each have `margin: 20px`. What's the gap between them — 40px or 20px? Why?

## Mini exercises

**Exercise A — Fix the form.** What's wrong with this markup, and why won't clicking the text "Email" focus the input?

```html
<div>Email</div>
<input type="email" />
```

**Exercise B — Center a div.** Using flexbox, write the CSS to perfectly center a single `.box` both horizontally and vertically inside a full-height `.container`.

**Exercise C — Three-column card grid.** Using CSS Grid, lay out `.card` items inside `.grid` in exactly 3 equal-width columns with a 16px gap, no matter how many cards there are.

**Exercise D — Sticky header.** You want a `<header>` to scroll normally with the page until it reaches the top of the viewport, then stick there. Which `position` value do you use, and what other CSS property do you almost always need alongside it?

---

## Answer key

<details>
<summary>Click to reveal</summary>

1. `<div>` has no semantic meaning; `<section>` signals "a thematic grouping of content," typically with its own heading. Use `<section>` for meaningful chunks of a page (e.g. "Features", "Reviews"); use `<div>` purely as a styling/layout wrapper with no semantic weight.
2. It links the label to the input for accessibility (screen readers announce the label when the input is focused) and UX (clicking the label text focuses/activates the input). Without a match, clicking "Email" does nothing and screen readers can't associate the two.
3. Normally `width` sets only the content box, and padding/border add on top, making the rendered element bigger than the `width` value. `border-box` makes `width` include padding and border, so the element's rendered size is exactly what you set.
4. `justify-content` = main axis (row direction by default), `align-items` = cross axis (column direction by default). They swap roles if `flex-direction: column`.
5. When you need to control **both rows and columns** at once (page layouts, card grids, dashboards). Flexbox is for one-dimensional layout — a single row or column.
6. `absolute` positions relative to the nearest ancestor with `position` set to anything other than `static` (usually `relative`). If no ancestor has that, it falls back to positioning relative to the whole document/viewport, which looks like it "jumped."
7. `display: none` removes the element from the layout entirely — no space reserved. `visibility: hidden` hides it visually but its layout space is still reserved.
8. Base (un-media-queried) styles target the smallest/mobile screen; you then add `min-width` media queries to layer on more complex layout as the viewport grows.
9. Inline `style=""` > `#header` (id) > `.card` (class) > `div` (element).
10. 20px, not 40px — vertical margins between adjacent block siblings **collapse** to the larger of the two (here, both are 20px, so the gap is 20px, not their sum).

**Exercise A:** The label isn't linked to the input — it's a plain `<div>`, and there's no `for`/`id` pairing at all. Fix:
```html
<label for="email">Email</label>
<input id="email" type="email" />
```

**Exercise B:**
```css
.container {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}
```

**Exercise C:**
```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

**Exercise D:** `position: sticky`, almost always paired with a `top: 0` (sticky needs a threshold offset to know when to "stick").

</details>
