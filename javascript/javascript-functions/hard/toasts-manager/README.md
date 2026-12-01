# Toasts Manager

A headless toast manager owns notification state without deciding how notifications render. Implement a `ToastManager` class that stores toast records, notifies subscribers, and tracks asynchronous operations.

## Method behavior

- `show` appends a toast, generates a unique string ID, notifies subscribers, and returns the ID. The default status is 'default'.
- `dismiss` removes the toast with the given ID and notifies subscribers. An unknown ID is a no-op.
- `subscribe` registers a listener and returns an idempotent unsubscribe function. Calls with the same listener share a registration until it is removed. Notify a snapshot of listeners in registration order after a state change.
- `getSnapshot` returns the current array. Reuse it until the toast state changes and preserve the contents of earlier snapshots. Callers should treat the array and its records as read-only.
- `promise` immediately shows one loading toast. When the operation fulfills or rejects, update that same toast's message and status instead of adding another toast. Return a promise that preserves the operation's fulfillment value or rejection reason.
If a loading toast is dismissed before its operation settles, settling the operation does not recreate it.
Assume listeners return normally.

## Examples

```ts
type ToastStatus = 'default' | 'loading' | 'success' | 'error';

interface Toast {
  readonly id: string;
  readonly message: string;
  readonly status: ToastStatus;
}

interface PromiseMessages {
  loading: string;
  success: string;
  error: string;
}
```

The class exposes these methods:

```ts
show(message: string, status?: ToastStatus): string;
dismiss(id: string): void;
subscribe(listener: () => void): () => void;
getSnapshot(): ReadonlyArray<Toast>;
promise<T>(operation: PromiseLike<T>, messages: PromiseMessages): Promise<T>;
```

Rendering, automatic dismissal, screen positions, persistence, and queue limits are outside the scope.

## Solutions

```ts
export type ToastStatus = "default" | "loading" | "success" | "error";

export type Toast = {
  readonly id: string;
  readonly message: string;
  readonly status: ToastStatus;
};

export type PromiseMessages = {
  loading: string;
  success: string;
  error: string;
};

type Listener = () => void;

export default class ToastManager {
  private nextId = 1;
  private toasts: ReadonlyArray<Toast> = [];
  private readonly listeners = new Map<Listener, () => void>();

  show(message: string, status: ToastStatus = "default"): string {
    const id = `toast-${this.nextId}`;
    this.nextId += 1;
    this.toasts = [...this.toasts, { id, message, status }];
    this.notify();
    return id;
  }

  dismiss(id: string): void {
    const nextToasts = this.toasts.filter((toast) => toast.id !== id);
    if (nextToasts.length === this.toasts.length) {
      return;
    }

    this.toasts = nextToasts;
    this.notify();
  }

  subscribe(listener: Listener): () => void {
    const existingUnsubscribe = this.listeners.get(listener);

    if (existingUnsubscribe) {
      return existingUnsubscribe;
    }

    const unsubscribe = () => {
      if (this.listeners.get(listener) === unsubscribe) {
        this.listeners.delete(listener);
      }
    };

    this.listeners.set(listener, unsubscribe);

    return unsubscribe;
  }

  getSnapshot(): ReadonlyArray<Toast> {
    return this.toasts;
  }

  promise<T>(operation: PromiseLike<T>, messages: PromiseMessages): Promise<T> {
    const id = this.show(messages.loading, "loading");

    return Promise.resolve(operation).then(
      (value) => {
        this.update(id, messages.success, "success");
        return value;
      },
      (error: unknown) => {
        this.update(id, messages.error, "error");
        throw error;
      },
    );
  }

  private update(id: string, message: string, status: ToastStatus): void {
    const index = this.toasts.findIndex((toast) => toast.id === id);

    if (index === -1) {
      return;
    }

    const nextToasts = this.toasts.slice();

    nextToasts[index] = { id, message, status };
    this.toasts = nextToasts;
    this.notify();
  }

  private notify(): void {
    Array.from(this.listeners.keys()).forEach((listener) => listener());
  }
}
```
