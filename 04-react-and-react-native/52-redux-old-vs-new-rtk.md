# 52. Redux: Old (Legacy Redux) vs. New (Redux Toolkit / RTK)

## Overview

Redux is a predictable global state container built around **Store -> Action -> Reducer -> View**.
Over time, how we write Redux changed dramatically:
- **Old Redux (2015–2019)**: Manual `createStore`, string action types, action creators, immutable `switch` reducers, `combineReducers`, `redux-thunk` setup, and `connect(mapStateToProps, mapDispatchToProps)`. Lots of boilerplate.
- **New Redux (Redux Toolkit / RTK — official standard)**: `configureStore`, `createSlice` (uses Immer under the hood so you can write "mutating" syntax safely), `createAsyncThunk`, React hooks (`useSelector`, `useDispatch`), and **RTK Query** for API caching.

| Feature | Old Redux (Legacy) | New Redux (Redux Toolkit) |
| :--- | :--- | :--- |
| **Store Setup** | `createStore(rootReducer, applyMiddleware(thunk))` | `configureStore({ reducer: { ... } })` (DevTools + Thunk included) |
| **Reducers & Actions** | Separate `types.js`, `actions.js`, `reducer.js` with `switch` + spread `{ ...state }` | Single `createSlice` generates actions & reducer together (Immer allows `state.value += 1`) |
| **Async Logic** | Manual `FETCH_START`, `FETCH_SUCCESS`, `FETCH_ERROR` actions + thunk | `createAsyncThunk` + `extraReducers` (or **RTK Query**) |
| **React Integration** | `connect(mapStateToProps, mapDispatchToProps)` HOC | `useSelector` and `useDispatch` hooks |

---

## Part 1: Old (Legacy) Redux Example

### 1. Action Types, Action Creators & Reducer (`counterReducer.js`)
```javascript
// Action Types
const INCREMENT = "counter/INCREMENT";
const ADD_BY = "counter/ADD_BY";

// Action Creators
export const increment = () => ({ type: INCREMENT });
export const addBy = (amount) => ({ type: ADD_BY, payload: amount });

// Reducer (must return a brand-new state object manually)
const initialState = { value: 0 };

export function counterReducer(state = initialState, action) {
  switch (action.type) {
    case INCREMENT:
      return { ...state, value: state.value + 1 };
    case ADD_BY:
      return { ...state, value: state.value + action.payload };
    default:
      return state;
  }
}
```

### 2. Legacy Store Setup (`store.js`)
```javascript
import { createStore, combineReducers, applyMiddleware } from "redux";
import thunk from "redux-thunk";
import { counterReducer } from "./counterReducer";

const rootReducer = combineReducers({
  counter: counterReducer,
});

export const store = createStore(rootReducer, applyMiddleware(thunk));
```

### 3. Legacy Component with `connect()`
```jsx
import React from "react";
import { connect } from "react-redux";
import { increment, addBy } from "./counterReducer";

function LegacyCounter({ count, increment, addBy }) {
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={increment}>+1</button>
      <button onClick={() => addBy(5)}>+5</button>
    </div>
  );
}

const mapStateToProps = (state) => ({
  count: state.counter.value,
});

const mapDispatchToProps = { increment, addBy };

export default connect(mapStateToProps, mapDispatchToProps)(LegacyCounter);
```

---

## Part 2: New Redux (Redux Toolkit + Hooks)

### 1. Slice with Async Thunk (`counterSlice.js`)
```javascript
import { createSlice, createAsyncThunk } from "@reduxjs/toolkit";

// Async thunk automatically dispatches pending / fulfilled / rejected actions
export const fetchUserCount = createAsyncThunk(
  "counter/fetchUserCount",
  async (userId) => {
    const res = await fetch(`/api/users/${userId}/count`);
    return res.json();
  }
);

const counterSlice = createSlice({
  name: "counter",
  initialState: { value: 0, status: "idle" },
  reducers: {
    // Immer lets us write clean "mutating" code that produces immutable updates
    increment: (state) => {
      state.value += 1;
    },
    addBy: (state, action) => {
      state.value += action.payload;
    },
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchUserCount.pending, (state) => {
        state.status = "loading";
      })
      .addCase(fetchUserCount.fulfilled, (state, action) => {
        state.status = "succeeded";
        state.value = action.payload.count;
      })
      .addCase(fetchUserCount.rejected, (state) => {
        state.status = "failed";
      });
  },
});

export const { increment, addBy } = counterSlice.actions;
export default counterSlice.reducer;
```

### 2. Modern Store Setup (`store.js`)
```javascript
import { configureStore } from "@reduxjs/toolkit";
import counterReducer from "./counterSlice";

export const store = configureStore({
  reducer: {
    counter: counterReducer,
  },
  // Redux Thunk & Redux DevTools are enabled automatically!
});
```

### 3. Wrap App with `<Provider>` (`main.jsx`)
```jsx
import { Provider } from "react-redux";
import { store } from "./store";

<Provider store={store}>
  <App />
</Provider>
```

### 4. Modern Component with `useSelector` & `useDispatch`
```jsx
import { useSelector, useDispatch } from "react-redux";
import { increment, addBy, fetchUserCount } from "./counterSlice";

export function ModernCounter() {
  const count = useSelector((state) => state.counter.value);
  const status = useSelector((state) => state.counter.status);
  const dispatch = useDispatch();

  return (
    <div>
      <p>Count: {count} ({status})</p>
      <button onClick={() => dispatch(increment())}>+1</button>
      <button onClick={() => dispatch(addBy(5))}>+5</button>
      <button onClick={() => dispatch(fetchUserCount("u1"))}>Load from API</button>
    </div>
  );
}
```

---

## Part 3: Modern API Data Fetching with RTK Query (Recommended for Server State)
Instead of writing manual `createAsyncThunk` + `loading/error` slices for every API endpoint, **RTK Query** generates hooks with built-in caching, deduplication, and invalidation:

```javascript
import { createApi, fetchBaseQuery } from "@reduxjs/toolkit/query/react";

export const api = createApi({
  reducerPath: "api",
  baseQuery: fetchBaseQuery({ baseUrl: "/api" }),
  tagTypes: ["Users"],
  endpoints: (builder) => ({
    getUsers: builder.query({
      query: () => "/users",
      providesTags: ["Users"],
    }),
    addUser: builder.mutation({
      query: (body) => ({ url: "/users", method: "POST", body }),
      invalidatesTags: ["Users"], // Auto-refetches getUsers!
    }),
  }),
});

export const { useGetUsersQuery, useAddUserMutation } = api;

// In a component:
// const { data: users, isLoading } = useGetUsersQuery();
```
