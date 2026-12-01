# getElementsByTagNameHierarchy

The `getElementsByTagName()` method exists on the `Document` and `Element` objects and returns an `HTMLCollection` of descendant elements within the `Document`/`Element` given a tag name.

It can be useful to find tags that follow a certain ancestor hierarchy. This is already possible by using `document.querySelectorAll()`. For example, `document.querySelectorAll('div span')` finds all the `<span>` elements that are descendants (not necessarily direct) of a `<div>` within the `document`.

Implement a function `getElementsByTagNameHierarchy()` with similar functionality, but with some differences:

- A pure function that takes two parameters:
  - The `document` object to search within.
  - A string consisting of a space-delimited list of tags. Note that there can be an arbitrary number of tags. If only one tag is specified, the function behaves like `getElementsByTagName()`.
- Returns an array of `Element`s instead of an `HTMLCollection` of `Element`s.

For example, `getElementsByTagNameHierarchy(document, 'div span')` returns an array of elements matching that selector within the document.

Do not use `document.querySelectorAll()`, which would make the problem trivial. You will not be allowed to use it during real interviews.

## Examples

```ts
const doc = new DOMParser().parseFromString(
  `<div>
    <span id="foo">
      <span id="bar">Bar</span>
      Foo
    </span>
    <p>Paragraph</p>
    <span id="baz">Baz</span>
  </div>`,
  'text/html',
);

getElementsByTagNameHierarchy(doc, 'div span');
// [span#foo, span#bar, span#baz] <-- This is an array of elements.
```

## Techniques

- Recursion
- DOM APIs
  - How to check an `Element`'s tag name
  - How to traverse an `Element`'s children

## References

- Web API [Element](https://developer.mozilla.org/en-US/docs/Web/API/Element)
- Element [tagName](https://developer.mozilla.org/en-US/docs/Web/API/Element/tagName)
- Element [localName](https://developer.mozilla.org/en-US/docs/Web/API/Element/localName)
- Element [children](https://developer.mozilla.org/en-US/docs/Web/API/Element/children)

## Solutions

```ts
// Approach 1

export default function getElementsByTagNameHierarchy(
  document: Document,
  tagNames: string,
): Array<Element> {
  const collection: Array<Element> = [];

  function traverse(element: Element, tagNames: string[]) {
    if (!element || tagNames.length === 0) {
      return;
    }

    const tagName = tagNames[0];
    const isLast = tagNames.length === 1;
    const matches = tagName.toLowerCase() === element.tagName.toLowerCase();

    if (matches && isLast) {
      collection.push(element);
    }

    for (const child of element.children) {
      if (matches) {
        if (isLast) {
          traverse(child, [...tagNames]);
        } else {
          const remainingTagNames = [...tagNames];
          remainingTagNames.shift();
          traverse(child, remainingTagNames);
        }
      } else {
        traverse(child, [...tagNames]);
      }
    }
  }

  traverse(document.body, tagNames.trim().split(/\s+/));

  return collection;
}
```

```ts
// Approach 2

export default function getElementsByTagNameHierarchy(
  document: Document,
  tagNames: string,
): Array<Element> {
  const results: Array<Element> = [];
  const tagTokens = tagNames.toUpperCase().trim().split(/\s+/);
  const lastIndex = tagTokens.length - 1;

  if (tagTokens.length === 0) {
    return results;
  }

  function traverse(el: Element, tagTokenIndex: number) {
    if (el == null) {
      return;
    }

    const currentTagToken = tagTokens[tagTokenIndex];
    const elementMatchesCurrentTag = el.tagName === currentTagToken;
    const isLastTag = tagTokenIndex === lastIndex;

    if (elementMatchesCurrentTag && isLastTag) {
      results.push(el);
    }

    // A match advances the hierarchy for descendants; a miss keeps looking for
    // the same token lower in the tree.
    const nextIndex = elementMatchesCurrentTag
      ? Math.min(tagTokenIndex + 1, lastIndex)
      : tagTokenIndex;

    for (const child of el.children) {
      traverse(child, nextIndex);
    }
  }

  traverse(document.body, 0);

  return results;
}
```
