# DOM — Self-Check

Attempt everything from memory first. Don't peek at the answer key until you've written something down for each one.

## Quick questions

1. What's the difference between `querySelector` and `querySelectorAll`?
2. Why is `textContent` usually safer to use than `innerHTML`?
3. What's the difference between `event.target` and `event.currentTarget`?
4. What does `event.preventDefault()` do on a form's `submit` event? What happens if you forget it?
5. What problem does event delegation solve that per-item listeners don't?
6. What does `element.closest('.item')` do?
7. Why can't you store an object directly in `localStorage`? What do you have to do instead?
8. What's the difference between `localStorage` and `sessionStorage`?
9. What's the difference between the `DOMContentLoaded` and `load` events?
10. If you `querySelectorAll('.item')` and then delete two of those elements from the DOM, does your stored NodeList variable update itself?

## Mini coding exercises

**Exercise A — Toggle a class.** Given a button `#theme-toggle` and a `<body>`, write the event listener that toggles a `dark-mode` class on `<body>` every time the button is clicked.

**Exercise B — Build a list item and insert it.** Write JS that creates a new `<li>` with text `"Buy milk"`, gives it a class `todo-item`, and appends it to `<ul id="todo-list">`.

**Exercise C — Delegated delete button.** You have:
```html
<ul id="todo-list">
  <li>Item 1 <button class="delete">x</button></li>
  <li>Item 2 <button class="delete">x</button></li>
</ul>
```
New `<li>`s with their own `.delete` buttons get added dynamically later. Write **one** event listener (attached once, to `#todo-list`) that removes the correct `<li>` when any `.delete` button — including future ones — is clicked.

**Exercise D — Intercept a form submit.** Given `<form id="signup"><input name="email" /><button>Go</button></form>`, write the listener that prevents the page reload and logs the entered email to the console.

---

## Answer key

<details>
<summary>Click to reveal</summary>

1. `querySelector` returns the **first** matching element (or `null`); `querySelectorAll` returns **all** matches as a static NodeList.
2. `textContent` treats its input as plain text and escapes any HTML, so it can't accidentally execute injected markup/scripts. `innerHTML` parses the string as real HTML — if that string ever comes from user input, it's an XSS vulnerability.
3. `event.target` is the exact element the event originated from (e.g., the specific button clicked); `event.currentTarget` is the element the listener is actually attached to, which can be a parent if the event bubbled up to it.
4. It stops the browser's default action for that event — for a form, that's a full-page navigation/reload to submit the data traditionally. Forgetting it means your JS handler still runs, but the page also reloads, wiping out any in-memory state and any console output.
5. Attaching a listener to every individual item is wasteful and — critically — doesn't cover items added to the DOM *after* the listeners were set up. Delegation attaches one listener to a stable parent and inspects `event.target`, so it automatically covers dynamically added children too.
6. It walks up from the element (starting with the element itself) through its ancestors, returning the nearest one matching the given selector, or `null` if none match.
7. `localStorage` only stores strings; assigning an object directly stores its stringified form `"[object Object]"`, losing the data. Use `JSON.stringify(obj)` to store and `JSON.parse(str)` to read it back.
8. `localStorage` persists indefinitely (until explicitly cleared), shared across tabs/windows on the same origin. `sessionStorage` is cleared when that specific tab/window closes and isn't shared across tabs.
9. `DOMContentLoaded` fires once the HTML has been fully parsed into the DOM (images/stylesheets may still be loading). `load` fires only after everything — including images, stylesheets, and other resources — has finished loading.
10. No — `querySelectorAll` returns a static snapshot taken at the time it was called. Removing elements from the DOM afterward doesn't remove them from that already-captured NodeList variable.

**Exercise A:**
```js
document.getElementById('theme-toggle').addEventListener('click', () => {
  document.body.classList.toggle('dark-mode');
});
```

**Exercise B:**
```js
const li = document.createElement('li');
li.textContent = 'Buy milk';
li.classList.add('todo-item');
document.getElementById('todo-list').appendChild(li);
```

**Exercise C:**
```js
document.getElementById('todo-list').addEventListener('click', (event) => {
  if (event.target.matches('.delete')) {
    event.target.closest('li').remove();
  }
});
```

**Exercise D:**
```js
document.getElementById('signup').addEventListener('submit', (event) => {
  event.preventDefault();
  const email = event.target.elements.email.value;
  console.log(email);
});
```

</details>
