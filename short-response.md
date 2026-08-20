# Short Response: useEffect, Fetching, and the Vite Proxy

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1 — useEffect and the Dependency Array

Explain what `useEffect` does and the role of the dependency array. In your answer, describe the difference in behavior between these three calls:

```js
useEffect(sideEffect);
useEffect(sideEffect, []);
useEffect(sideEffect, [currentUser]);
```

**Your answer:**
`useEffect` lets you run **side effects**, meaning code that reaches outside the component like fetching data, subscriptions, or manually touching the DOM, after the component renders. The dependency array controls when that effect actually re-runs. `useEffect(sideEffect)` with no array runs after every single render, no matter what changed. `useEffect(sideEffect, [])` with an empty array only runs once, right after the first render, since there's nothing in the array that can ever change. `useEffect(sideEffect, [currentUser])` runs after the first render and then again anytime `currentUser` specifically changes, ignoring any other state or prop updates in the component.
---

## Question 2 — Why Not `async` Directly?

The code below throws an error. Explain why and what the correct workaround is?

```jsx
// This throws an error — why?
const loadData = async () => {
  const { data } = await loadData();
  setData(data);
};

useEffect(loadData, []);
```

**Your answer:**
The error happens because `useEffect` expects its first argument to be a function that either returns nothing or returns a cleanup function, but an `async` function always returns a promise instead. React sees that returned promise and tries to treat it like a cleanup function, which breaks. The workaround is to define a separate async function inside the effect and just call it, instead of making the effect callback itself `async`.

---

## Question 3 — Refetch After Write

Describe the **refetch-after-write** pattern. Why do we re-fetch the full list from the server after a POST, PATCH, or DELETE, rather than just updating the state array directly in the frontend?

**Your answer:**
The refetch-after-write pattern means that after sending a POST, PATCH, or DELETE request, instead of manually updating the local state array to reflect that change, you just call the GET endpoint again and replace your state with whatever the server sends back. We do it this way because the server is the actual source of truth, it might apply logic like generating an id, timestamps, or validation that your frontend doesn't know about, so trying to guess and replicate that update locally risks your UI going out of sync with what's actually stored in the database.

---

## Question 4 — Same-Origin vs. Cross-Origin and the Vite Proxy

In development, the React app runs on `http://localhost:5173` and the Express server runs on `http://localhost:8080`.

(a) If you write `fetch('/api/entries')` in your React code, what origin does the request go to (without a proxy)?

(b) What does the Vite proxy do, and how does it solve that problem?

(c) Why don't we need the proxy in production?

**Your answer:**

(a) Without a proxy, `fetch('/api/entries')` would go to the same origin the React app is running on, so `http://localhost:5173/api/entries`, not the Express server.

(b) The Vite proxy intercepts requests matching a certain path (like `/api`) and forwards them to the actual backend server running on a different port, so from the browser's perspective it looks like the request stayed on the same origin. This solves the cross-origin issue during development since the browser never has to make a cross-origin request in the first place.

(c) We don't need the proxy in production because at that point the frontend and backend are usually served from the same origin (or configured with proper CORS), so there's no dev-only port mismatch left to work around.

---

## Question 5 — Bug Fix

The component below is supposed to fetch a list of posts when the user types a search query and hits Search. But it has a bug: every time any state in `App` updates (for any reason), the fetch fires again — even when the search query hasn't changed.

Identify the bug and explain why the original code causes this behavior. Then explain how you would fix it.

```jsx
const App = () => {
  const [query, setQuery] = useState('');
  const [posts, setPosts] = useState([]);
  const [count, setCount] = useState(0);

  // Bug is here
  useEffect(() => {
    const load = async () => {
      if (!query) return;
      const { data } = await searchPosts(query);
      setPosts(data);
    };
    load();
  });

  return (
    <>
      <button onClick={() => setCount(c => c + 1)}>Clicked {count} times</button>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <button onClick={() => {}}>Search</button>
      <PostList posts={posts} />
    </>
  );
};
```

**Your answer:**
The bug is that the `useEffect` call has no dependency array at all, so it runs after every single render, not just when `query` changes. Since clicking the count button also triggers a re-render, that alone is enough to fire the effect and refetch, even though `query` never changed. The fix is adding `[query]` as the dependency array so the effect only re-runs when `query` actually updates, not on every unrelated state change in the component.

---
