# React — Self-Check

Attempt everything from memory first. Don't peek at the answer key until you've written something down for each one.

## Quick questions

1. Which direction does data flow between a parent and child component via props?
2. Why is `setCount(count + 1)` inside a click handler not the same as directly mutating `count`?
3. Why shouldn't you use an array's index as the `key` prop when the list can be reordered or filtered?
4. What's wrong with `{count && <Badge count={count} />}` if `count` can be `0`?
5. What makes a form input "controlled" in React?
6. What do the following `useEffect` dependency arrays mean: `[]`, `[userId]`, and omitted entirely?
7. What is the cleanup function returned from `useEffect` for, and when does it run?
8. What's the key difference between `useState` and `useRef` in terms of triggering re-renders?
9. What problem does `useContext` solve?
10. What does "lifting state up" mean, and when do you need to do it?

## Mini coding exercises

**Exercise A — Toggle component.** Write a component `ExpandableSection` that shows a button labeled "Show more" / "Hide", and toggles visibility of a `<p>` of text below it when clicked, using `useState`.

**Exercise B — Immutable todo toggle.** Given `const [todos, setTodos] = useState([{ id: 1, done: false }, { id: 2, done: false }])`, write the `toggleTodo(id)` function that flips the `done` field of only the matching todo, without mutating the array or any object in it.

**Exercise C — Fetch on mount.** Write a component `UserProfile({ userId })` that calls an already-defined `fetchUser(userId)` (returns a Promise) once when the component mounts and whenever `userId` changes, storing the result in state and rendering `user.name` once loaded (render `"Loading..."` before that).

**Exercise D — Spot the bug.** This component is meant to render a list of items with delete buttons. What's wrong with the `key`, and why could it cause a bug if items are deleted from the middle of the list?

```jsx
{items.map((item, index) => (
  <li key={index}>
    {item.name}
    <button onClick={() => onDelete(item.id)}>x</button>
  </li>
))}
```

---

## Answer key

<details>
<summary>Click to reveal</summary>

1. One direction only — parent to child. A child receives props but never modifies them directly; it can only ask the parent to change something by calling a function passed down as a prop.
2. Directly mutating `count` (e.g. `count++`) doesn't tell React anything changed, so it won't re-render — the UI would go stale. Calling `setCount(...)` schedules a re-render with the new value, which is how React knows to update the DOM.
3. React uses `key` to match array items to DOM elements across renders. If the index is the key and the list reorders/filters, items shift to different indices, so React can associate the wrong stored state (or DOM node) with the wrong piece of data.
4. If `count` is `0`, `0 && <Badge />` evaluates to `0` (not `false`), and React renders that literal `0` as text on the page instead of rendering nothing.
5. Its `value` is driven by React state (not the DOM's own internal input state), and every change is captured via `onChange` and fed back into that same state — React is the single source of truth for what's in the box.
6. `[]` — run the effect once, after the initial render only. `[userId]` — run once initially, then again any time `userId` changes between renders. Omitted entirely — run after **every** render, with no skipping.
7. It's cleanup logic (removing listeners, clearing timers, unsubscribing) that runs right before the effect re-runs (if dependencies changed) and again when the component unmounts — preventing leaks/duplicate subscriptions.
8. Changing a `useState` value triggers a re-render. Changing a `useRef`'s `.current` value does **not** trigger a re-render — it just persists across renders silently.
9. It solves prop drilling — passing data through several layers of components that don't use it themselves, just to get it to a deeply nested child. `useContext` lets that deep child read the value directly.
10. Moving state from a child up to its nearest common parent so that two (or more) sibling components can share and stay in sync on that same piece of state, with the parent passing it down as props. Needed whenever siblings need to reflect/affect the same data.

**Exercise A:**
```jsx
function ExpandableSection() {
  const [isOpen, setIsOpen] = useState(false);
  return (
    <div>
      <button onClick={() => setIsOpen(!isOpen)}>
        {isOpen ? 'Hide' : 'Show more'}
      </button>
      {isOpen && <p>Here is the extra text.</p>}
    </div>
  );
}
```

**Exercise B:**
```jsx
function toggleTodo(id) {
  setTodos(prev =>
    prev.map(todo => todo.id === id ? { ...todo, done: !todo.done } : todo)
  );
}
```

**Exercise C:**
```jsx
function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    setUser(null); // optional: reset while refetching
    fetchUser(userId).then(setUser);
  }, [userId]);

  if (!user) return <p>Loading...</p>;
  return <p>{user.name}</p>;
}
```

**Exercise D:** Using `index` as `key` means each `<li>`'s identity is tied to its position, not the item itself. If an item in the middle is deleted, every item after it shifts up one index — React then matches the *wrong* existing DOM nodes/state to the *wrong* items (e.g. the delete button's `onClick` closure could end up wired to the wrong `item.id` mid-transition, or unrelated component state gets reused for a different item). Fix: `key={item.id}`.

</details>
