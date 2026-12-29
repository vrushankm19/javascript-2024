# ⚛️ React.js Complete Interview Study Guide (Days 5–7)

A complete revision guide covering **React Internals, Core & Advanced Hooks, Performance Optimization, State Management, Custom Hooks, Error Boundaries, and Next.js**.

---

# 📌 PART 1: React Core & Hooks Deep Dive (Day 5)

## 1. React Internals

### Virtual DOM
* A lightweight, in-memory JavaScript object representation of the real DOM.
* Updating the real DOM directly is slow because it triggers browser **Reflow (Layout)** and **Repaint**.
* When state changes, React creates a new Virtual DOM tree, compares it with the previous one, and updates **only the changed nodes** in the real DOM.

### Reconciliation & Diffing Algorithm
* **Reconciliation** is the process React uses to update the DOM by comparing the old Virtual DOM with the new Virtual DOM.
* **Diffing Algorithm** works in $O(n)$ time using two key heuristics:
  1. Elements of **different types** (`<div>` vs `<span>`) produce different trees — React destroys the old tree and builds a new one.
  2. Developers can hint at which child elements remain stable across renders using the **`key` prop**.

### Fiber Architecture (React 16+)
* React's re-implemented reconciliation engine.
* **Problem before Fiber (Stack Reconciler):** Rendering was synchronous and uninterruptible — large updates could freeze the UI.
* **How Fiber solves it:** Breaks rendering work into small units ("fibers") that can be **paused, prioritized, aborted, or resumed**. This enables **Concurrent Mode**, `useTransition`, and smooth animations.

### Keys — Why NOT Array `index`?
* Keys help React identify which items have changed, been added, or been removed.
* **Why `index` is bad:** If you **reorder, filter, or delete** items from a list, the indices shift. React will reuse the wrong component instances and mix up local state (like input values or checkboxes).
* **Rule:** Always use a unique, stable ID (e.g., `item.id`). Use `index` *only* if the list is completely static and never reordered/filtered.

---

## 2. Core Hooks

### `useState`
Manages local component state.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);

  // ✅ Functional Update (Use when new state depends on previous state)
  const incrementTwice = () => {
    setCount((prev) => prev + 1);
    setCount((prev) => prev + 1);
  };

  return <button onClick={incrementTwice}>Count: {count}</button>;
}
```
* **Automatic Batching (React 18+):** Multiple `setState` calls inside event handlers, `setTimeout`, or `Promise` callbacks are grouped into a **single re-render** for better performance.
* **Lazy Initialization:** Pass a function `useState(() => expensiveCompute())` so it runs only on the initial render.

### `useEffect`
Handles side effects (API calls, subscriptions, timers, DOM mutations) **after** the browser paints the screen.

```jsx
import { useEffect, useState } from "react";

function UserProfile({ userId }) {
  const [user, setUser] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    fetch(`https://jsonplaceholder.typicode.com/users/${userId}`, {
      signal: controller.signal,
    })
      .then((res) => res.json())
      .then((data) => setUser(data))
      .catch((err) => {
        if (err.name !== "AbortError") console.error(err);
      });

    // ✅ Cleanup Function: Runs before next effect & on unmount
    return () => controller.abort();
  }, [userId]); // Dependency Array

  return <div>{user?.name}</div>;
}
```
* **Dependency Array behavior:**
  * No array: Runs after **every** render.
  * `[]` (Empty array): Runs **once** on mount (`componentDidMount`).
  * `[a, b]`: Runs on mount + whenever `a` or `b` changes.
* **Cleanup Function:** Prevents memory leaks by clearing timers (`clearInterval`), removing event listeners, or aborting in-flight API requests.

### `useRef`
Returns a mutable `{ current: initialValue }` object that persists across renders **without triggering a re-render** when mutated.

```jsx
import { useRef } from "react";

function TextInput() {
  const inputRef = useRef(null); // 1. DOM Access
  const renderCount = useRef(0); // 2. Mutable value without re-render

  renderCount.current += 1;

  const focusInput = () => {
    inputRef.current.focus();
  };

  return (
    <>
      <input ref={inputRef} type="text" />
      <button onClick={focusInput}>Focus Input</button>
    </>
  );
}
```
* **When to use:** DOM manipulation (focus, scroll, video play/pause), storing `setInterval` IDs, or tracking previous state values.

---

## 3. Component Patterns

* **Controlled Component:** Form data is handled by React state (`value={text}` + `onChange`). Gives full control for instant validation.
* **Uncontrolled Component:** Form data is handled by the DOM itself using `useRef`. Useful for simple forms or integrating with non-React libraries.
* **Lifting State Up:** Moving shared state to the closest common parent component so sibling components can stay in sync via props.
* **Composition vs Inheritance:** React favors **Composition** (passing JSX via `children` prop or specialized props) instead of class inheritance.
* **Props Drilling:** Passing props down through multiple intermediate components that don't need them. Solved using **Context API**, **Redux**, or **Component Composition**.

---

## 4. Practice Example: Stopwatch (`useState` + `useEffect` + `useRef`)

```jsx
import { useState, useEffect, useRef } from "react";

export default function Stopwatch() {
  const [time, setTime] = useState(0);
  const [isRunning, setIsRunning] = useState(false);
  const timerRef = useRef(null);

  useEffect(() => {
    if (isRunning) {
      timerRef.current = setInterval(() => {
        setTime((prev) => prev + 10);
      }, 10);
    }
    return () => clearInterval(timerRef.current); // Cleanup
  }, [isRunning]);

  const handleReset = () => {
    setIsRunning(false);
    setTime(0);
  };

  return (
    <div>
      <h2>{(time / 1000).toFixed(2)}s</h2>
      <button onClick={() => setIsRunning((prev) => !prev)}>
        {isRunning ? "Pause" : "Start"}
      </button>
      <button onClick={handleReset}>Reset</button>
    </div>
  );
}
```

---

# 📌 PART 2: React Performance Optimization (Day 6)

## 1. Re-rendering & React DevTools Profiler
A component re-renders when:
1. Its own **state** changes.
2. Its **parent** re-renders (even if props didn't change, unless wrapped in `React.memo`).
3. A **Context** value it consumes changes.

**React DevTools Profiler:** Use the *"Profiler"* tab and enable *"Highlight updates when components render"* to spot unnecessary re-renders and measure component render duration.

---

## 2. Memoization (`React.memo`, `useMemo`, `useCallback`)

| Tool | What it Memoizes | Purpose |
| :--- | :--- | :--- |
| **`React.memo`** | Entire Component | Skips re-rendering a child if its props haven't changed (shallow comparison). |
| **`useMemo`** | Computed **Value** | Avoids re-running expensive calculations on every render. |
| **`useCallback`** | Function **Reference** | Keeps the same function reference across renders so `React.memo` children don't break. |

```jsx
import React, { useState, useMemo, useCallback } from "react";

// 1. React.memo prevents re-render unless props change
const ListItem = React.memo(({ item, onSelect }) => {
  console.log("Rendered:", item.name);
  return <li onClick={() => onSelect(item.id)}>{item.name}</li>;
});

export default function OptimizedList({ items }) {
  const [search, setSearch] = useState("");
  const [dark, setDark] = useState(false);

  // 2. useMemo caches filtered result (won't re-run when `dark` toggles)
  const filteredItems = useMemo(() => {
    return items.filter((item) =>
      item.name.toLowerCase().includes(search.toLowerCase())
    );
  }, [items, search]);

  // 3. useCallback keeps function reference stable for React.memo child
  const handleSelect = useCallback((id) => {
    console.log("Selected ID:", id);
  }, []);

  return (
    <div style={{ background: dark ? "#222" : "#fff" }}>
      <input value={search} onChange={(e) => setSearch(e.target.value)} />
      <button onClick={() => setDark((d) => !d)}>Toggle Theme</button>
      <ul>
        {filteredItems.map((item) => (
          <ListItem key={item.id} item={item} onSelect={handleSelect} />
        ))}
      </ul>
    </div>
  );
}
```

* **When NOT to use Memoization:**
  * Don't wrap simple calculations (e.g., `a + b`) in `useMemo` — comparison overhead costs more than recalculating.
  * Don't use `useCallback` if the function is not passed to a `React.memo` child or a `useEffect` dependency array.

---

## 3. Code Splitting (`React.lazy` & `Suspense`)
Reduces initial bundle size by loading heavy components or routes only when needed.

```jsx
import React, { Suspense, lazy } from "react";

// Dynamic import() creates a separate JS chunk
const HeavyDashboard = lazy(() => import("./HeavyDashboard"));

export default function App() {
  return (
    <Suspense fallback={<div>Loading dashboard...</div>}>
      <HeavyDashboard />
    </Suspense>
  );
}
```
* **Route-based splitting:** Wrap page components in `lazy()` inside React Router so users only download the code for the page they visit.

---

## 4. Advanced Hooks

### `useReducer`
Alternative to `useState` for complex state logic with multiple sub-values or when next state depends on previous state.

```jsx
import { useReducer } from "react";

function reducer(state, action) {
  switch (action.type) {
    case "INCREMENT": return { count: state.count + 1 };
    case "DECREMENT": return { count: state.count - 1 };
    case "RESET": return { count: 0 };
    default: return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return (
    <>
      <p>{state.count}</p>
      <button onClick={() => dispatch({ type: "INCREMENT" })}>+</button>
      <button onClick={() => dispatch({ type: "RESET" })}>Reset</button>
    </>
  );
}
```

### `useLayoutEffect` vs `useEffect`
* **`useEffect`:** Runs **asynchronously AFTER** the browser paints the DOM. (Use 99% of the time).
* **`useLayoutEffect`:** Runs **synchronously BEFORE** the browser paints the DOM.
* **Use case:** Measuring DOM elements (width, height, scroll position) and immediately updating layout to prevent visual flickering.

### `useTransition` & `useDeferredValue` (React 18 Concurrent Hooks)
Keep the UI responsive during heavy state updates.
* **`useTransition`:** Marks a state update as low-priority (non-urgent) so urgent updates (like typing in an input) don't lag.
  ```jsx
  const [isPending, startTransition] = useTransition();
  const handleChange = (e) => {
    setInput(e.target.value); // Urgent
    startTransition(() => setFilteredList(heavyFilter(e.target.value))); // Non-urgent
  };
  ```
* **`useDeferredValue`:** Defers re-rendering a non-urgent part of the UI when you receive a prop/value you don't control the setter for.
  ```jsx
  const deferredQuery = useDeferredValue(searchQuery);
  ```

---

# 📌 PART 3: State Management, Custom Hooks & Next.js (Day 7)

## 1. Context API
Shares global data (Theme, Auth, Language) without props drilling.

```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext();

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export const useTheme = () => useContext(ThemeContext);
```
* **Performance Pitfall:** Whenever the Provider's `value` object changes, **every** component calling `useContext` re-renders.
* **Fix:** Split contexts (e.g., `ThemeContext` separate from `UserContext`) and memoize the provider value with `useMemo`.

---

## 2. Redux Toolkit (RTK)
The official, standard way to write Redux logic with minimal boilerplate (uses Immer under the hood for safe "mutating" syntax).

```jsx
// 1. Slice + Async Thunk (userSlice.js)
import { createSlice, createAsyncThunk } from "@reduxjs/toolkit";

export const fetchUsers = createAsyncThunk("users/fetch", async () => {
  const res = await fetch("https://jsonplaceholder.typicode.com/users");
  return res.json();
});

const userSlice = createSlice({
  name: "users",
  initialState: { list: [], status: "idle" },
  reducers: {
    clearUsers: (state) => { state.list = []; },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => { state.status = "loading"; })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.status = "succeeded";
        state.list = action.payload;
      });
  },
});

export const { clearUsers } = userSlice.actions;
export default userSlice.reducer;

// 2. Store (store.js)
import { configureStore } from "@reduxjs/toolkit";
import userReducer from "./userSlice";

export const store = configureStore({
  reducer: { users: userReducer },
});
```
* **RTK Query:** Built-in data fetching and caching tool in RTK (`createApi`). Eliminates manual `loading`/`error` states, deduplicates requests, and handles automatic cache invalidation.

### Redux Toolkit vs Context API
| Feature | Context API | Redux Toolkit (RTK) |
| :--- | :--- | :--- |
| **Best For** | Low-frequency updates (Theme, Auth, i18n) | Complex, high-frequency global state |
| **Re-renders** | Re-renders all consumers on value change | Selective re-renders via `useSelector` |
| **DevTools & Middleware** | None built-in | Time-travel debugging, Thunks, RTK Query |

---

## 3. Error Boundaries
React **Class Components** that catch JavaScript errors anywhere in their child component tree and display a **Fallback UI** instead of crashing the whole app.

```jsx
import React from "react";

class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true }; // Update state to show fallback UI
  }

  componentDidCatch(error, errorInfo) {
    console.error("Logged Error:", error, errorInfo); // Send to Sentry/logging
  }

  render() {
    if (this.state.hasError) {
      return <h2>Something went wrong. Please refresh.</h2>;
    }
    return this.props.children;
  }
}
```
* **Interview Trap:** Error Boundaries do **NOT** catch errors inside: Event handlers (use `try/catch`), Asynchronous code (`setTimeout`/Promises), or Server-Side Rendering.

---

## 4. Next.js Quick Revision

### Rendering Strategies
* **CSR (Client-Side Rendering):** Browser downloads empty HTML + JS bundle, then renders UI. Poor initial SEO.
* **SSR (Server-Side Rendering):** HTML is generated on the server on **every request**. Great for SEO & real-time data.
* **SSG (Static Site Generation):** HTML is generated **once at build time**. Fastest performance (CDN cached); great for blogs/docs.
* **ISR (Incremental Static Regeneration):** Static pages that automatically rebuild in the background after a specified `revalidate` interval (e.g., every 60 seconds).

### App Router vs Pages Router
* **Pages Router (`pages/`):** Legacy routing using `getServerSideProps` / `getStaticProps`. All components are Client Components by default.
* **App Router (`app/`):** Modern React 18+ router supporting **React Server Components (RSC)**, nested layouts (`layout.js`), streaming (`loading.js`), and built-in `fetch` caching.

### Server Components vs Client Components
* **Server Components (Default in App Router):** Run only on the server, zero JS sent to client, can directly query databases/secrets. Cannot use `useState`, `useEffect`, or browser APIs.
* **Client Components (`"use client"` at top):** Used when you need interactivity (`onClick`, `useState`, `useEffect`, `window`/`localStorage`).

---

## 5. Custom Hooks From Scratch (Interview Favorites)

### 1. `useDebounce`
Delays updating a value until the user stops typing for `delay` ms.

```jsx
import { useState, useEffect } from "react";

export function useDebounce(value, delay = 300) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer); // Clear previous timer
  }, [value, delay]);

  return debouncedValue;
}
```

### 2. `useFetch` (with Loading, Error & `AbortController`)
Handles API calls safely and cancels stale requests on unmount or URL change.

```jsx
import { useState, useEffect } from "react";

export function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!url) return;
    const controller = new AbortController();

    async function fetchData() {
      setLoading(true);
      setError(null);
      try {
        const res = await fetch(url, { signal: controller.signal });
        if (!res.ok) throw new Error(`HTTP Error: ${res.status}`);
        const json = await res.json();
        setData(json);
      } catch (err) {
        if (err.name !== "AbortError") setError(err.message);
      } finally {
        setLoading(false);
      }
    }

    fetchData();
    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}
```

### 3. `useLocalStorage`
Syncs React state with `localStorage` automatically.

```jsx
import { useState, useEffect } from "react";

export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const saved = localStorage.getItem(key);
      return saved !== null ? JSON.parse(saved) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      localStorage.setItem(key, JSON.stringify(value));
    } catch (err) {
      console.error("Failed to save to localStorage:", err);
    }
  }, [key, value]);

  return [value, setValue];
}
```