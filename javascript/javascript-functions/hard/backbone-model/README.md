# Backbone Model

Backbone.js is a JavaScript library that predates React, Angular, and Vue. It provides models, views, collections, and routers for structuring web applications and follows the principles of the Model-View-Controller (MVC) architectural pattern.

This question focuses on implementing a subset of the `Backbone.Model` class functionality, which stores attributes/values and responds to changes in specific attribute values.

## BackboneModel API

## `new BackboneModel([initialValues])`

Creates an instance of the `BackboneModel` class, which accepts an optional object of attribute/value pairs.

Attributes and event callbacks are isolated within the `BackboneModel` instances they're added to. This means callbacks should not react to changes in other `BackboneModel` instances.

| Parameter | Type | Description |
| --- | --- | --- |
| `initialValues` | Object | Initial values for the model attributes. Defaults to an empty object. |

```javascript
const person1 = new BackboneModel();
const person2 = new BackboneModel({ name: 'John', age: 32 });
```

## `model.get(attribute)`

Gets the value of a specific attribute.

| Parameter | Type | Description |
| --- | --- | --- |
| `attribute` | string | The attribute name. |

The value of the specified attribute, or `undefined` if the attribute is not set.

## `model.set(attribute, value)`

Sets the value of a specific attribute.

Fires the `"change"` event after storing the new value, so callbacks can read it through `model.get(attribute)`.

| Parameter | Type | Description |
| --- | --- | --- |
| `attribute` | string | The attribute name. |
| `value` | unknown | The value to set for the attribute. |

## `model.has(attribute)`

Checks if the model contains a specific attribute.

| Parameter | Type | Description |
| --- | --- | --- |
| `attribute` | string | The attribute name. |

- `true` if the model has the specified attribute.
- `false` otherwise.

## `model.unset(attribute)`

Removes an attribute from the model.

Fires the `"unset"` event for the specified attribute.

| Parameter | Type | Description |
| --- | --- | --- |
| `attribute` | string | The attribute name to unset. |

## `model.on(event, attribute, callback, context)`

Registers an event listener for changes to a specific attribute.

| Parameter | Type | Description |
| --- | --- | --- |
| `event` | string | The event name, either `'change'` or `'unset'`. |
| `attribute` | string | The attribute name to listen for changes. |
| `callback` | Function | The callback function to be executed on the event. |
| `context` | any | (Optional) The context in which to execute the callback. |

Each event callback is invoked with different parameters depending on the event.

- `change` Fired when the value of an attribute changes (via `model.set()`). The callback is invoked with:
  1. Attribute name
  2. New value
  3. Old value
- `unset` Fired when an attribute is unset (via `model.unset()`). The callback is invoked with:
  1. Attribute name

The optional `context` parameter specifies the context (`this` value) in which to execute the callback.

## `model.off(event, attribute, callback)`

Removes an event listener for changes to a specific attribute.

| Parameter | Type | Description |
| --- | --- | --- |
| `event` | string | The event name, either `'change'` or `'unset'`. |
| `attribute` | string | The attribute name to stop listening for changes. |
| `callback` | Function | The callback function to remove. |

## Examples

```ts
// Instantiate the BackboneModel.
const person = new BackboneModel({ name: 'John', age: 30 });

// Log initial values.
console.log(person.get('name')); // "John"
console.log(person.get('age')); // 30

// Set new values.
person.set('name', 'Jane');
person.set('age', 25);

// Log updated values.
console.log(person.get('name')); // "Jane"
console.log(person.get('age')); // 25

// Check if the model has a specific attribute.
console.log(person.has('name')); // true
console.log(person.has('gender')); // false

// Unset an attribute.
person.unset('age');
console.log(person.get('age')); // undefined

function nameChangeCallback(attribute, newName, oldName) {
  console.log(`'${attribute}' changed from '${oldName}' to '${newName}'`);
}
// Register an event listener for a change in the `name` field.
person.on('change', 'name', nameChangeCallback);

// Trigger the 'change' event for the 'name' attribute.
person.set('name', 'Bob');
// > "'name' changed from 'Jane' to 'Bob'"

// Remove an event listener for the 'name' attribute.
person.off('change', 'name', nameChangeCallback);

// Trigger the 'change' event again.
person.set('name', 'Alice');
// No output because the listener was removed.
```

## Techniques

- Object-oriented programming
- Using the right data structures
- Closures

## Solutions

```ts
type EventName = 'change' | 'unset';

interface IBackboneModel {
  get(attribute: string): unknown | undefined;
  set(attribute: string, value: unknown): void;
  has(attribute: string): boolean;
  unset(attribute: string): void;
  on(
    eventName: EventName,
    attribute: string,
    callback: Function,
    context?: any,
  ): void;
  off(eventName: EventName, attribute: string, callback: Function): void;
}

type CallbackData = { fn: Function; context: any };
type AttributeData = {
  value: unknown;
  events: {
    change: Array<CallbackData>;
    unset: Array<CallbackData>;
  };
};

// You are free to use alternative approaches of
// defining BackboneModel as long as the
// default export can be instantiated.
export default class BackboneModel implements IBackboneModel {
  _attributes: Map<string, AttributeData>;

  constructor(initialValues: Record<string, unknown> = {}) {
    this._attributes = new Map();
    Object.entries(initialValues).forEach(([attribute, value]) => {
      this._attributes.set(attribute, {
        value,
        events: {
          change: [],
          unset: [],
        },
      });
    });
  }

  get(attribute: string): unknown | undefined {
    return this._attributes.get(attribute)?.value;
  }

  set(attribute: string, value: unknown): void {
    const attributeData: AttributeData = this.has(attribute)
      ? this._attributes.get(attribute)!
      : {
          value,
          events: {
            change: [],
            unset: [],
          },
        };

    const previousValue = attributeData.value;
    attributeData.value = value;
    this._attributes.set(attribute, attributeData);

    // Commit first so listeners can read the new value or make another change.
    if (previousValue !== value) {
      attributeData.events.change.forEach((callback) => {
        callback.fn.call(
          callback.context ?? null,
          attribute,
          value,
          previousValue,
        );
      });
    }
  }

  has(attribute: string): boolean {
    return this._attributes.has(attribute);
  }

  unset(attribute: string): void {
    const attributeData = this._attributes.get(attribute);
    // No-op for non-existent attributes.
    if (attributeData == null) {
      return;
    }

    // Emit unset while the record is still present, then remove it entirely.
    attributeData.events.unset.forEach((callback) => {
      callback.fn.call(callback.context ?? null, attribute);
    });
    this._attributes.delete(attribute);
  }

  on(
    eventName: EventName,
    attribute: string,
    callback: Function,
    context?: any,
  ): void {
    const attributeData = this._attributes.get(attribute);
    // No-op for non-existent attributes.
    if (attributeData == null) {
      return;
    }

    // Add to the list of callbacks.
    attributeData.events[eventName].push({
      fn: callback,
      context,
    });
  }

  off(eventName: EventName, attribute: string, callback: Function): void {
    const attributeData = this._attributes.get(attribute);
    // No-op for non-existent attributes.
    if (attributeData == null) {
      return;
    }

    // Remove from the added list of callbacks.
    attributeData.events[eventName] = attributeData.events[eventName].filter(
      ({ fn }) => fn !== callback,
    );
  }
}
```
