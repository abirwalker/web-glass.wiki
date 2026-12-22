[![Open the playground to try glass buttons, a switch, slider and stepper](https://raw.githubusercontent.com/wiki/abirwalker/web-glass/images/controls.png)](https://abirwalker.github.io/web-glass/)

**web-glass** is a TypeScript library for adding Liquid Glass to HTML elements and building interactive controls on a canvas.

**[Open the playground](https://abirwalker.github.io/web-glass/)** · [HTML controls](https://abirwalker.github.io/web-glass/#html) · [Compare buttons](https://abirwalker.github.io/web-glass/#buttons)

```sh
npm install @abirwalker/web-glass
```

### [Add glass to an HTML button →](https://github.com/abirwalker/web-glass/wiki/DOM-controls)

Keep your markup, CSS layout and event handlers. Try a native button over a page background, then give it a canvas, image or video to refract.

### [Build your first canvas panel →](https://github.com/abirwalker/web-glass/wiki/Getting-Started)

Build a working counter in two files. Learn where widget state lives, how to draw the backdrop and when to request a frame.

## Widget recipes

[![Volume controls, a searchable list and reorderable navigation](https://raw.githubusercontent.com/wiki/abirwalker/web-glass/images/recipes.png)](https://github.com/abirwalker/web-glass/wiki/Recipes)

Try the [volume controls](https://github.com/abirwalker/web-glass/wiki/Recipes#settings-and-live-feedback), [filter a list](https://github.com/abirwalker/web-glass/wiki/Recipes#search-a-list) or [reorder the navigation](https://github.com/abirwalker/web-glass/wiki/Recipes#reorder-navigation). The [full collection](https://github.com/abirwalker/web-glass/wiki/Recipes) also covers virtual scrolling, drag and drop, and undo.

## New in [0.2.0](https://www.npmjs.com/package/@abirwalker/web-glass/v/0.2.0)

The new `/dom` entry point works with existing HTML elements. Canvas apps can switch from `Renderer.create(canvas)` to `createRenderer(canvas)` to get automatic WebGL2 fallback. The rest of the frame loop stays the same.

[Run the demos](https://github.com/abirwalker/web-glass#run-the-demo) · [Choosing a renderer](https://github.com/abirwalker/web-glass/wiki/Rendering) · [API reference](https://github.com/abirwalker/web-glass/wiki/API-Reference)
