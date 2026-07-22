# JavaScript — Self-Check

Attempt everything from memory first. Don't peek at the answer key until you've written something down for each one.

## Quick questions

1. What's the practical difference between `let` and `const` — and which should you default to?
2. What is a closure, in your own words? Give one real use case.
3. Why does an arrow function used as an object method usually give you the *wrong* `this`?
4. Which array method would you use to: (a) transform every item, (b) keep only some items, (c) collapse an array into a single total?
5. What's the difference between `==` and `===`? Which should you use by default?
6. What's the difference between `||` and `??` as fallback operators? Give an example where they behave differently.
7. What does `async` do to a function's return value?
8. What happens to the rest of your program while an `await` is paused inside an async function?
9. What's the difference between `export default` and a named `export`?
10. Is `[1,2,3].map(...)` guaranteed to leave the original array untouched? What about `.sort()`?

## Tricky output questions

Predict the output before running these.

```js
// A
console.log(typeof null);

// B
console.log(0 == '0', 0 === '0');

// C
console.log(null ?? 'default', 0 ?? 'default', '' || 'default');

// D
function outer() {
  let x = 10;
  return function inner() {
    return x;
  };
}
const fn = outer();
console.log(fn());

// E
const obj = {
  value: 42,
  getValue: () => this.value,
};
console.log(obj.getValue());
```

## Mini coding exercises

**Exercise A — Immutable update.** Given `const user = { name: 'Asha', age: 22 };`, write one line that produces a *new* object with `age` bumped to 23, without mutating `user`.

**Exercise B — Filter + map chain.** Given `const nums = [1,2,3,4,5,6];`, write a chain that returns the doubled values of only the even numbers: `[4, 8, 12]`.

**Exercise C — Rewrite with async/await.** Rewrite this Promise chain using `async`/`await` with a `try/catch`:

```js
function loadData() {
  return fetchUser()
    .then(user => fetchPosts(user.id))
    .then(posts => console.log(posts))
    .catch(err => console.error(err));
}
```

**Exercise D — Fix the closure bug.** This is supposed to log `0, 1, 2` after 1 second, but logs `3, 3, 3`. Fix it using `let` (no other changes):

```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
```

---

## Answer key

<details>
<summary>Click to reveal</summary>

1. `let` can be reassigned, `const` can't (though a `const` object/array's *contents* can still be mutated). Default to `const`; use `let` only when you actually plan to reassign the variable.
2. A closure is a function that keeps access to variables from its enclosing scope even after that outer scope has finished running. Real use case: a counter factory, a `useState`-style hook, or any event handler that needs to remember a value from when it was created.
3. Arrow functions don't have their own `this` — they inherit it from the surrounding lexical scope at the point they were *defined*, not from how they're called. As an object method, that surrounding scope is usually the module/outer scope, not the object itself.
4. (a) `.map()`, (b) `.filter()`, (c) `.reduce()`.
5. `==` coerces types before comparing (`0 == '0'` is `true`); `===` compares value and type with no coercion. Default to `===`.
6. `||` falls back on **any falsy** value (`0`, `''`, `null`, `undefined`, `NaN`, `false`); `??` falls back **only** on `null`/`undefined`. Example: `0 || 'default'` → `'default'` (wrong if 0 is a valid value), but `0 ?? 'default'` → `0` (correct).
7. It makes the function always return a Promise — even if you `return` a plain value, it gets wrapped in `Promise.resolve(...)`.
8. Nothing blocks — `await` only pauses execution *within that async function*; the rest of the call stack/event loop keeps running normally.
9. `export default` is one per module and is imported without `{ }` under any name you choose; named exports can be many per module and must be imported with matching names inside `{ }` (optionally renamed with `as`).
10. `.map()` is guaranteed non-mutating (it returns a new array). `.sort()` **mutates the original array in place** — copy first with `[...arr].sort(...)` if you need to preserve the original.

**Tricky output answers:**
- A: `"object"` (a long-standing JS quirk)
- B: `true false`
- C: `'default' 0 'default'` — `??` only falls back on null/undefined so `0 ?? 'default'` stays `0`; `||` falls back on any falsy value so `'' || 'default'` becomes `'default'`.
- D: `10` — the closure captures the *variable* `x`, and since nothing reassigns it, `inner()` always sees `10`.
- E: `undefined` (or throws in strict mode) — the arrow function's `this` is the outer/module scope, not `obj`, so `this.value` isn't `42`.

**Exercise A:**
```js
const updatedUser = { ...user, age: 23 };
```

**Exercise B:**
```js
nums.filter(n => n % 2 === 0).map(n => n * 2); // [4, 8, 12]
```

**Exercise C:**
```js
async function loadData() {
  try {
    const user = await fetchUser();
    const posts = await fetchPosts(user.id);
    console.log(posts);
  } catch (err) {
    console.error(err);
  }
}
```

**Exercise D:**
```js
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
```
`let` creates a fresh binding of `i` for each loop iteration, so each closure captures its own `i` instead of all sharing the one final `var i`.

</details>
