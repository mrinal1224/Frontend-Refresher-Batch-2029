# React — Revision Sheet

## Components & props

```jsx
function UserCard({ name, age }) {
  return (
    <div className="card">
      <h2>{name}</h2>
      <p>{age} years old</p>
    </div>
  );
}

<UserCard name="Asha" age={22} />
```

- Props flow **one direction**: parent → child. A component never modifies its own props.
- `className`, not `class` (JSX compiles closer to JS than HTML).
- Any `{ }` inside JSX evaluates a JS expression — not a statement, so no `if`/`for` directly inside JSX.

## State — `useState`

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

- Calling the setter **schedules a re-render**; it doesn't mutate `count` in place.
- Never mutate state directly (`count++` or `arr.push(...)`) — always call the setter with a new value/new object/new array.
- Updating based on previous state safely: `setCount(prev => prev + 1)` — important when multiple updates might batch together.

## Immutable state updates (objects & arrays)

```jsx
// object
setUser(prev => ({ ...prev, age: prev.age + 1 }));

// array — add
setItems(prev => [...prev, newItem]);

// array — remove
setItems(prev => prev.filter(item => item.id !== idToRemove));

// array — update one item
setItems(prev => prev.map(item => item.id === id ? { ...item, done: true } : item));
```

This is exactly the spread/`map`/`filter` muscle memory from the JavaScript revision sheet — React state is where you'll use it constantly.

## Rendering lists

```jsx
<ul>
  {todos.map(todo => (
    <li key={todo.id}>{todo.title}</li>
  ))}
</ul>
```

- `key` must be stable and unique per item (an id from your data — **not** the array index, unless the list is static and never reorders/filters).
- Using array index as `key` on a reorderable/filterable list causes subtle bugs: React reuses DOM nodes based on `key`, so wrong keys mean wrong elements get reused for the wrong data.

## Conditional rendering

```jsx
{isLoading && <Spinner />}
{error ? <ErrorMessage text={error} /> : <Content />}
{user?.isAdmin && <AdminPanel />}
```

- `condition && <Component />` — careful: if `condition` is `0` (not `false`), React renders a literal `0` on the page. Prefer `condition ? <X /> : null` when the condition might be a number.

## Controlled forms

```jsx
function LoginForm() {
  const [email, setEmail] = useState('');

  function handleSubmit(e) {
    e.preventDefault();
    console.log(email);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input
        value={email}
        onChange={(e) => setEmail(e.target.value)}
      />
      <button type="submit">Log in</button>
    </form>
  );
}
```

- "Controlled" means the input's `value` is driven by React state, and every keystroke updates that state via `onChange` — React is the single source of truth for the input's value, not the DOM.
- This is the DOM form-handling pattern from the DOM revision sheet, formalized: `preventDefault` + read/store values, except now state drives the input instead of reading it out afterward.

## `useEffect`

```jsx
useEffect(() => {
  const timer = setInterval(() => console.log('tick'), 1000);
  return () => clearInterval(timer); // cleanup — runs before next effect / on unmount
}, []); // dependency array — [] = run once on mount
```

```jsx
useEffect(() => {
  fetchUser(userId).then(setUser);
}, [userId]); // re-runs whenever userId changes
```

- Dependency array rules: `[]` = run once (mount only), `[dep1, dep2]` = re-run whenever any listed dependency changes, omitted entirely = runs after **every** render (rarely what you want).
- The return function is cleanup — runs before the effect re-runs, and on unmount. Essential for subscriptions, timers, and event listeners set up inside an effect.
- This is where you'll put your first API calls (`fetch`/`axios`) once the MERN backend exists.

## `useRef`

```jsx
const inputRef = useRef(null);
<input ref={inputRef} />
// later: inputRef.current.focus();
```

- Holds a mutable value that **persists across renders without causing a re-render** when changed — unlike state.
- Common uses: direct DOM access (`.focus()`, measuring size), storing a previous value, storing a timer/interval id.

## `useContext`

```jsx
const ThemeContext = createContext('light');

function App() {
  return (
    <ThemeContext.Provider value="dark">
      <Toolbar />
    </ThemeContext.Provider>
  );
}

function Toolbar() {
  const theme = useContext(ThemeContext); // "dark" — no prop drilling needed
}
```

Solves "prop drilling" — passing a prop down through several layers of components that don't need it themselves, just to reach a deeply nested one.

## Lifting state up

When two sibling components need to share/sync state, move that state to their nearest common parent, and pass it down as props (plus a setter/callback for the child to update it).

```jsx
function Parent() {
  const [query, setQuery] = useState('');
  return (
    <>
      <SearchBox query={query} onChange={setQuery} />
      <ResultsList query={query} />
    </>
  );
}
```

## Quick gotchas

- State updates are asynchronous and often batched — don't expect `console.log(count)` right after `setCount(...)` to show the new value.
- Never call hooks (`useState`, `useEffect`, etc.) conditionally or inside loops — they must run in the same order on every render.
- A component re-renders when its own state changes, or when its parent re-renders (passing new props) — not automatically just because "something on the page changed."
