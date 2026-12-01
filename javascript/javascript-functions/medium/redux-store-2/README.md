# Redux Store II

This is a follow-up to [Redux Store](.././redux-store/).

Implement the same `createStore(reducer, preloadedState?)` API and add subscriptions so code can react to dispatches.

The tricky part is listener timing: if listeners are added or removed while a dispatch is notifying listeners, those changes should only affect the next dispatch.

## Arguments

`createStore(reducer, preloadedState?)`

| Argument | Type | Description |
| --- | --- | --- |
| `reducer` | `(state, action) => nextState` | Receives the current state and an action object, then returns the next state. |
| `preloadedState` | `unknown` (optional) | When provided, this value should be passed to the reducer during initialization. |

Initialization:

The store should initialize itself by calling `reducer()` once with an internal action whose type is `@@redux-store/INIT`.

## Returns

Returns a store object with the following methods:

### `store.getState()`

Returns the current state stored by the reducer.

### `store.dispatch(action)`

- Passes `action` to the reducer.
- Stores the returned state.
- Notifies the current listeners in registration order.
- Returns the same action object.

### `store.subscribe(listener)`

- Registers `listener` to run after every dispatch, even when the reducer returns the same state.
- Returns an unsubscribe function.
- Each subscription is independent, even if the same callback function is subscribed more than once.

## Examples

```ts
function counterReducer(state = 0, action) {
  if (action.type === 'increment') {
    return state + 1;
  }

  return state;
}

const store = createStore(counterReducer);
const unsubscribe = store.subscribe(() => {
  console.log(store.getState());
});

store.dispatch({ type: 'increment' });
// > 1

store.dispatch({ type: 'increment' });
// > 2

unsubscribe();

store.dispatch({ type: 'increment' });
// No log output.
```

```ts
function counterReducer(state = 0, action) {
  if (action.type === 'increment') {
    return state + 1;
  }

  return state;
}

const store = createStore(counterReducer);

store.subscribe(() => {
  console.log(`first: ${store.getState()}`);
  store.subscribe(() => {
    console.log(`second: ${store.getState()}`);
  });
});

store.dispatch({ type: 'increment' });
// > "first: 1"

store.dispatch({ type: 'increment' });
// > "first: 2"
// > "second: 2"
```

## Notes

- If listeners are added or removed while a dispatch is notifying listeners, those changes should affect the next dispatch only.
- The unsubscribe function should be idempotent.
- You do not need to support middleware, enhancers, `combineReducers`, or `replaceReducer`.

## Solutions

```ts
export type Reducer<State, Action = { type: string }> = (
  state: State | undefined,
  action: Action,
) => State;

export type Listener = () => void;

export interface Store<State, Action = { type: string }> {
  getState(): State;
  dispatch(action: Action): Action;
  subscribe(listener: Listener): () => void;
}

export default function createStore<State, Action = { type: string }>(
  reducer: Reducer<State, Action>,
  preloadedState?: State,
): Store<State, Action> {
  let listeners: Listener[] = [];
  let currentState: State = reducer(preloadedState, {
    type: "@@redux-store/INIT",
  } as Action);

  return {
    getState() {
      return currentState;
    },
    dispatch(action: Action) {
      currentState = reducer(currentState, action);

      // notifies the current listeners in registration order
      listeners.slice().forEach((listener) => {
        listener();
      });

      return action;
    },
    subscribe(listener: Listener) {
      listeners.push(listener);

      return function unsubscribe() {
        const index = listeners.indexOf(listener);
        if (index >= 0) {
          listeners.splice(index, 1);
        }
      };
    },
  };
}
```
