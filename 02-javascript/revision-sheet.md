# JavaScript — Revision Sheet

## var / let / const

```js
var a = 1;   // function-scoped, hoisted (usable before declaration, value undefined), avoid
let b = 2;   // block-scoped, not hoisted-usable, reassignable
const c = 3; // block-scoped, must be initialized, cannot be reassigned (but object/array contents CAN mutate)
```

- Default to `const`. Use `let` only when you know you'll reassign. Avoid `var` in new code.
- `const obj = {}` — `obj` can't be reassigned, but `obj.x = 1` is fine.

## Scope & closures

```js
function makeCounter() {
  let count = 0;
  return function () {
    count += 1;
    return count;
  };
}
const counter = makeCounter();
counter(); // 1
counter(); // 2 — count is "remembered" between calls
```

A **closure** is a function that remembers the variables from the scope it was created in, even after that outer function has returned. This is the mechanism behind React's `useState`, event handlers, and most callback patterns.

## `this`

```js
const obj = {
  name: 'Asha',
  greet() { console.log(this.name); },      // regular function: `this` = obj (caller)
  greetArrow: () => { console.log(this.name); } // arrow: `this` = enclosing lexical scope, NOT obj
};
```

- Regular `function` — `this` depends on **how it's called** (`obj.greet()` → `this` is `obj`).
- Arrow functions — `this` is inherited from the surrounding code where the arrow was **defined**, never rebound. This is why arrow functions are the default choice for callbacks and React event handlers/class methods.

## Array methods you must know cold

```js
[1,2,3].map(x => x * 2)              // [2,4,6] — transform, same length
[1,2,3].filter(x => x > 1)           // [2,3]   — keep matching
[1,2,3].reduce((acc, x) => acc + x, 0) // 6      — collapse to one value
[1,2,3].find(x => x > 1)             // 2       — first match, or undefined
[1,2,3].some(x => x > 2)             // true    — any match?
[1,2,3].every(x => x > 0)            // true    — all match?
[1,2,3].forEach(x => console.log(x)) // no return value, just side effects
```

- `map`/`filter`/`reduce` don't mutate the original array — this matters a lot in React, where you never mutate state directly.
- `.sort()` **does** mutate in place — copy first (`[...arr].sort(...)`) if you need the original preserved.

## Object & array destructuring + spread

```js
const { name, age } = user;
const [first, second] = list;
const { name: n, ...rest } = user; // rename + gather remaining keys

const merged = { ...defaults, ...overrides }; // shallow merge, later keys win
const copy = [...original, newItem];          // new array, original untouched
```

This is the idiomatic way to update state immutably in React (`setState({ ...state, x: 1 })`).

## Equality

```js
0 == '0'   // true  — loose equality, coerces types
0 === '0'  // false — strict equality, no coercion
null == undefined  // true
null === undefined // false
```

Always use `===`/`!==` unless you have a specific reason not to.

## Truthy / falsy

Falsy: `false, 0, '', null, undefined, NaN`. Everything else is truthy (including `'0'`, `[]`, `{}`).

```js
const name = user.name || 'Guest';       // fallback for any falsy value
const name2 = user.name ?? 'Guest';      // fallback ONLY for null/undefined (not '' or 0)
user?.profile?.avatar                     // optional chaining — safe access, returns undefined instead of throwing
```

## Promises & async/await

```js
function fetchUser(id) {
  return new Promise((resolve, reject) => {
    // resolve(data) on success, reject(err) on failure
  });
}

async function loadUser(id) {
  try {
    const user = await fetchUser(id);
    console.log(user);
  } catch (err) {
    console.error(err);
  }
}
```

- `async function` always returns a Promise.
- `await` pauses execution *inside that function* until the Promise settles — it doesn't block the rest of the program.
- `try/catch` around `await` is how you handle rejections, equivalent to `.catch()` on the raw Promise.
- This is the exact pattern you'll use constantly for API calls in both React (`fetch`/`axios`) and later, Express route handlers.

## Prototypes & classes (just enough)

```js
class Animal {
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound`; }
}
class Dog extends Animal {
  speak() { return `${this.name} barks`; }
}
```

`class` is syntax sugar over JS's prototype chain. `extends` sets up inheritance; overriding a method in the subclass shadows the parent's version.

## Modules

```js
// math.js
export function add(a, b) { return a + b; }
export default function multiply(a, b) { return a * b; }

// app.js
import multiply, { add } from './math.js';
```

- `export default` = one per file, imported without braces.
- Named `export`s = many per file, imported with `{ }` and matching names.
- This is the same syntax you'll use for `import`/`export` across Express route files, controllers, and models.

## Quick gotchas

- `NaN === NaN` is `false` — use `Number.isNaN(x)` to check.
- Array holes/`typeof null` → `typeof null === 'object'` (a long-standing JS quirk).
- `setTimeout(fn, 0)` still runs *after* all synchronous code finishes (event loop, not truly "immediately").
