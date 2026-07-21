# Jelly UI

A dependency-free Web Components library for soft, tactile interfaces — real form
controls driven by soft-body physics, with dark mode, RTL support and WCAG AA
color tokens built in. 40 custom elements, one script tag.

This repo packages the built bundle from the original implementation at
[jelly-ui.com](https://jelly-ui.com) for consumption via npm or direct import.
The original project is MIT-licensed and built in the open by [bmson.com](https://bmson.com).

## Usage

```sh
npm install jelly-ui
```

```js
// Register every component as a side effect:
import 'jelly-ui/package.js';

// Or import individual pieces:
import { JellyButton } from 'jelly-ui';
```

```html
<script type="module" src="https://jelly-ui.com/package.js"></script>

<jelly-theme mode="auto">
  <jelly-button variant="mint">Publish</jelly-button>
</jelly-theme>
```

## Reference

The full attribute, property, method, event, slot, shadow part and CSS custom
property reference for every component is in [`API-Reference.html`](./API-Reference.html).
Open it directly in a browser.
