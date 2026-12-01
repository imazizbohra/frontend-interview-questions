# Table of Contents

On websites, heading tags give hierarchy to the page, and heading information can be used by user agents (including screen readers) to construct a table of contents for a document automatically.

Given a `document` node, write a function `tableOfContents` that generates an HTML string representing a table of contents based on the headings (`<h1>`, `<h2>`, ..., `<h6>`) in the `document`. Following best practices, heading levels will not be skipped; that is, `<h1>` will be followed by `<h2>` and so on.

The returned string does not need to contain any indentation.

## Output rules

- Visit headings in document order.
- Use heading levels, not DOM container nesting, to decide the nested list structure.
- Render each heading's text content inside an `<li>`.
- Render child headings inside a nested `<ul>`.
- Return an empty string when the document contains no headings.

## Examples

The example below is shown with indentation to make the output easier to understand.

```ts
const doc = new DOMParser().parseFromString(
  `<!DOCTYPE html>
  <body>
    <h1>Heading1</h1>
    <h2>Heading2a</h2>
    <h2>Heading2b</h2>
    <h3>Heading3a</h3>
    <h3>Heading3b</h3>
    <h4>Heading4</h4>
    <h2>Heading2c</h2>
  </body>`,
  'text/html',
);

const htmlString = tableOfContents(doc);
console.log(htmlString);
// Pretty-printed for readability.
`<ul>
  <li>
    Heading1
    <ul>
      <li>Heading2a</li>
      <li>
        Heading2b
        <ul>
          <li>Heading3a</li>
          <li>
            Heading3b
            <ul>
              <li>Heading4</li>
            </ul>
          </li>
        </ul>
      </li>
      <li>Heading2c</li>
    </ul>
  </li>
</ul>`;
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
type Node = {
  text: string | null;
  children: Array<Node>;
};

function stringify(contents: Node): string {
  function stringifyNode(node: Node): string {
    return `<li>${node.text}${stringifyChildren(node.children)}</li>`;
  }

  function stringifyChildren(children: Array<Node>): string {
    return children.length > 0
      ? `<ul>${children.map(stringifyNode).join('')}</ul>`
      : '';
  }

  return stringifyChildren(contents.children);
}

const headingTags = new Set(['h1', 'h2', 'h3', 'h4', 'h5', 'h6']);

export default function tableOfContents(doc: Document): string {
  // A dummy root lets every heading attach through the same stack logic.
  const rootNode = {
    text: null,
    children: [],
  };
  const stack: Array<Node> = [rootNode];
  let currentLevel = 0;

  function traverse(element: Element) {
    if (element == null || element.tagName == null) {
      return;
    }

    if (headingTags.has(element.tagName.toLowerCase())) {
      const level = parseInt(element.tagName[1], 10);
      const node = {
        text: element.textContent,
        children: [],
      };

      // Pop back up until the stack top is the parent for this heading level.
      for (let i = level; i < currentLevel + 1; i++) {
        stack.pop();
      }

      stack[stack.length - 1].children.push(node);
      stack.push(node);
      currentLevel = level;
    }

    for (const child of element.children) {
      traverse(child);
    }
  }

  traverse(doc.body);

  return stringify(stack[0]);
}
```
