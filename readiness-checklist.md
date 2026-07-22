# Readiness Checklist

Work through this last, after all four topics. Be honest — this isn't graded, it's for you. If you can't confidently check a box, go back to that topic's `revision-sheet.md`/`self-check.md` before Day 1.

## HTML/CSS

- [ ] I can lay out a page using Flexbox and explain the difference between `justify-content` and `align-items`.
- [ ] I know when to reach for Grid instead of Flexbox.
- [ ] I understand the box model and why `box-sizing: border-box` matters.
- [ ] I can build an accessible form with properly linked `<label>`s.
- [ ] I understand `position: relative/absolute/fixed/sticky` and their common pitfalls.

## JavaScript

- [ ] I default to `const`/`let` and know why `var` is avoided.
- [ ] I can explain a closure in my own words and recognize one in code.
- [ ] I know when `this` inside an arrow function differs from a regular function, and why.
- [ ] I'm fluent with `map`/`filter`/`reduce`/`find` — I don't need to look up the syntax.
- [ ] I can write and read `async`/`await` with `try/catch`, and explain what `await` actually pauses.
- [ ] I understand `===` vs `==`, and `??` vs `||`.
- [ ] I know the difference between `export default` and named exports.

## DOM

- [ ] I can select, create, update, and remove elements without looking up the API.
- [ ] I understand event bubbling well enough to explain event delegation and why it's useful.
- [ ] I know the difference between `event.target` and `event.currentTarget`.
- [ ] I can intercept a form's `submit` event, prevent the default reload, and read the input values.
- [ ] I know `localStorage` only stores strings and I need `JSON.stringify`/`parse` for objects.

## React

- [ ] I can explain why React state must be updated immutably (new objects/arrays, not mutation).
- [ ] I always use a stable, unique `key` for list items — not the array index (unless the list is static).
- [ ] I can build a controlled form with `useState` + `onChange`.
- [ ] I understand `useEffect`'s dependency array (`[]` vs `[dep]` vs omitted) and what the cleanup function is for.
- [ ] I know the difference between `useState` (triggers re-render) and `useRef` (doesn't).
- [ ] I can explain "lifting state up" and when it's necessary.

## If every box is checked

You're ready. The MERN course is going to build directly on top of every item above — Express routes and controllers are just JavaScript functions using the same fundamentals, and the React frontend you'll wire to your new backend uses everything in the React section as-is.

## If some boxes aren't checked

That's the entire point of this repo — go back to the relevant `revision-sheet.md`, then retry the matching `self-check.md`. Don't start the MERN course carrying a shaky fundamental; it compounds fast once Node/Express/MongoDB concepts stack on top.
