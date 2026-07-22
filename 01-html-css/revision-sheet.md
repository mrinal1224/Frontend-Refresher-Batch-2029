# HTML/CSS — Revision Sheet

## Semantic HTML

Use the tag that describes the *content's role*, not just its look:

```html
<header>...</header>
<nav>...</nav>
<main>
  <article>
    <section>...</section>
  </article>
  <aside>...</aside>
</main>
<footer>...</footer>
```

- `<div>`/`<span>` = no semantic meaning, use only when nothing else fits.
- Why it matters: accessibility (screen readers), SEO, and — in React apps — it's still the same HTML you're returning from JSX, so bad habits carry over.

## Forms

```html
<form>
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required />
  <button type="submit">Submit</button>
</form>
```

- Always pair `<label for>` with an input `id` — accessibility and click-to-focus.
- Common `type`s: `text`, `email`, `password`, `number`, `checkbox`, `radio`, `file`.
- `required`, `min`/`max`, `pattern` = built-in HTML5 validation.
- In React you'll re-implement most of this as **controlled inputs** — this is the plain-HTML mental model underneath that.

## The Box Model

```
margin | border | padding | content
```

```css
.box {
  box-sizing: border-box; /* width/height includes padding + border */
  width: 200px;
  padding: 16px;
  border: 1px solid #ccc;
  margin: 8px;
}
```

- Set `box-sizing: border-box` globally (`* { box-sizing: border-box; }`) — the near-universal default in real projects.
- `margin` collapses between adjacent block elements vertically; `padding` never collapses.

## Flexbox (1D layout)

```css
.container {
  display: flex;
  flex-direction: row;       /* or column */
  justify-content: space-between; /* main axis */
  align-items: center;            /* cross axis */
  gap: 12px;
}
.item { flex: 1; }  /* grow/shrink to fill space */
```

- `justify-content` = main axis alignment, `align-items` = cross axis alignment.
- `flex: 1` is shorthand for `flex-grow: 1; flex-shrink: 1; flex-basis: 0;`.
- Use flexbox for: navbars, toolbars, centering a single item, any one-dimensional row/column layout.

## Grid (2D layout)

```css
.container {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
.item { grid-column: span 2; }
```

- Use grid for: page layouts, card grids, anything needing both rows *and* columns controlled at once.
- `1fr` = one fraction of remaining free space.

## Positioning

| Value | Behavior |
|---|---|
| `static` | default, no offset properties apply |
| `relative` | offset from its own normal position, still takes up original space |
| `absolute` | removed from flow, positioned relative to nearest `relative`/`absolute` ancestor |
| `fixed` | positioned relative to the viewport, stays put on scroll |
| `sticky` | `relative` until a scroll threshold, then behaves `fixed` |

- The #1 gotcha: `absolute` does nothing useful unless a parent has `position: relative`.

## Responsive basics

```css
/* mobile-first */
.card { width: 100%; }

@media (min-width: 768px) {
  .card { width: 50%; }
}
```

- Mobile-first: base styles = smallest screen, `min-width` media queries add complexity upward.
- `rem`/`em` scale with font size; `px` is fixed; prefer `rem` for spacing/type in real projects.
- `%`/`vw`/`vh` for fluid sizing relative to parent/viewport.

## Specificity (quick gut-check)

`inline style` > `#id` > `.class` / `[attribute]` / `:pseudo-class` > `element`

Later rule of equal specificity wins. `!important` overrides all of this — avoid it.

## Quick gotchas

- `display: none` removes from layout entirely; `visibility: hidden` keeps the space.
- Collapsing margins only happen for **vertical** margins between **block** siblings (not flex/grid children).
- `z-index` only works on elements with a `position` other than `static`.
