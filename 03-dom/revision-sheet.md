# DOM — Revision Sheet

## Selecting elements

```js
document.getElementById('title');
document.querySelector('.card');       // first match, any valid CSS selector
document.querySelectorAll('.card');    // NodeList (all matches) — array-like, not a real array
```

- Prefer `querySelector`/`querySelectorAll` — they accept any CSS selector, so one mental model covers everything.
- `querySelectorAll` returns a **static** NodeList (a snapshot) and supports `.forEach`, but not `.map`/`.filter` directly — convert with `Array.from(nodeList)` or `[...nodeList]` if you need those.

## Creating & inserting nodes

```js
const li = document.createElement('li');
li.textContent = 'New item';
li.classList.add('item');

list.appendChild(li);          // add as last child
list.prepend(li);              // add as first child
existingNode.before(li);       // insert as previous sibling
existingNode.replaceWith(li);  // swap it in
li.remove();                   // remove from DOM
```

- `textContent` sets plain text safely (escapes HTML). `innerHTML` parses a string as HTML — powerful but a real **XSS risk** if the string ever comes from user input. Default to `textContent` unless you specifically need to inject markup.

## Reading & updating

```js
el.textContent;              // text only
el.innerHTML;                // markup as string
el.value;                    // form input's current value
el.classList.add('active');
el.classList.remove('active');
el.classList.toggle('active');
el.classList.contains('active');
el.setAttribute('data-id', '42');
el.getAttribute('data-id');
el.style.color = 'red';      // inline style (avoid for anything beyond quick one-offs)
```

## Events

```js
button.addEventListener('click', (event) => {
  console.log(event.target); // the exact element clicked
});
```

- `event.target` = the actual element that triggered the event (e.g. the specific `<li>` you clicked inside a list).
- `event.currentTarget` = the element the listener is attached to (may differ from `target` when the event bubbled up).
- `event.preventDefault()` — stops the browser's default behavior (e.g. a form actually submitting/reloading the page, or a link navigating).
- `event.stopPropagation()` — stops the event from bubbling further up the DOM tree.

## Event delegation

Instead of attaching a listener to every list item (expensive, and misses items added later), attach **one** listener to the parent and check `event.target`:

```js
list.addEventListener('click', (event) => {
  if (event.target.matches('.delete-btn')) {
    event.target.closest('li').remove();
  }
});
```

- Works for elements added to the DOM *after* the listener was attached — this is the #1 reason to use delegation.
- `event.target.closest(selector)` walks up from the clicked element to find the nearest matching ancestor (or itself).

## Forms & preventing default submit

```js
form.addEventListener('submit', (event) => {
  event.preventDefault(); // stop the full-page reload
  const formData = new FormData(form);
  const email = formData.get('email');
  // or: const email = form.elements.email.value;
});
```

This exact pattern — intercept submit, read values, do something with JS instead of a real navigation — is the plain-JS version of what a controlled React form does under the hood.

## Browser storage (quick reference)

```js
localStorage.setItem('token', 'abc123');   // persists across tabs/sessions until cleared
localStorage.getItem('token');
localStorage.removeItem('token');

sessionStorage.setItem('draft', 'text');   // cleared when the tab closes
```

- Both only store **strings** — use `JSON.stringify`/`JSON.parse` for objects/arrays.
- You'll use `localStorage` for things like a JWT auth token in the MERN course.

## Quick gotchas

- `querySelectorAll` results are a **snapshot** — if you remove matched elements from the DOM afterward, the NodeList still references them.
- Listeners on removed elements are garbage-collected with them, but listeners you `addEventListener`'d directly (not via delegation) on elements you re-create will need re-attaching — another reason delegation is often simpler.
- `DOMContentLoaded` fires when HTML is parsed (before images/styles fully load); `load` fires when everything (including images) is done. For "run my JS once the DOM exists," `DOMContentLoaded` (or just placing `<script>` at the end of `<body>`) is usually what you want.
