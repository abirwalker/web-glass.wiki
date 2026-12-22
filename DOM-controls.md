Use `@abirwalker/web-glass/dom` when you already have HTML controls. The browser keeps handling focus, keyboard input and clicks. You can start with a page background and add a GPU backdrop later.

![A native Save button over diagonal bands, with and without GPU refraction](https://raw.githubusercontent.com/wiki/abirwalker/web-glass/images/button.png)

*Left: a browser backdrop filter. Right: a GPU layer sampling the same pattern.*

## Add glass to an HTML button

In an existing TypeScript app, run `npm install @abirwalker/web-glass`. For a new project, use the [Vite setup](https://github.com/abirwalker/web-glass/wiki/Getting-Started#your-first-panel) with the two files below.

**`index.html`**

```html
<!doctype html>
<html lang="en">
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Save button</title>
  <style>
    body { margin: 0; }
    #card {
      position: relative; isolation: isolate; display: grid;
      place-items: center; height: 180px; background: #18335c;
    }
    #card canvas { position: absolute; inset: 0; width: 100%; height: 100%; }
    button {
      position: relative; padding: 14px 36px; border-radius: 99px;
      border: 1px solid #ffffff66; color: #091c34; font: 600 18px system-ui;
    }
    button:focus-visible { outline: 3px solid white; outline-offset: 4px; }
    button span {
      display: block;
      scale: var(--web-glass-scale, 1);
      translate: var(--web-glass-x, 0px) var(--web-glass-y, 0px);
    }
  </style>
  <section id="card">
    <canvas width="640" height="360" aria-hidden="true"></canvas>
    <button type="button"><span>Save</span></button>
  </section>
  <script type="module" src="/main.ts"></script>
</html>
```

**`main.ts`**

```ts
import { attachGlass } from '@abirwalker/web-glass/dom';

const card = document.querySelector<HTMLElement>('#card')!;
const pattern = card.querySelector('canvas')!;
const button = card.querySelector('button')!;
const label = button.querySelector('span')!;

const paint = pattern.getContext('2d')!;
paint.transform(1, 0, -0.6, 1, 0, 0);
for (let x = 0; x < 900; x += 180) {
  paint.fillStyle = '#18335c';
  paint.fillRect(x, 0, 100, 360);
  paint.fillStyle = '#326ba1';
  paint.fillRect(x + 100, 0, 80, 360);
}

button.addEventListener('click', () => {
  label.textContent = label.textContent === 'Save' ? 'Saved' : 'Save';
});

const detach = attachGlass(button, { interactive: true, fallbackColor: '#ffffffaa' });
```

Run `npx vite`. Click **Save** or use Tab and Enter. The stripes are a regular page background here. `attachGlass` uses SVG where supported and CSS otherwise. Call `detach()` when removing the effect.

## Supply a backdrop

For GPU refraction, replace the import with the one below. Keep the drawing and click code, then **replace** the `const detach = attachGlass(...)` line with the layer setup. An element can belong to only one layer at a time.

```ts
import { createGlassLayer } from '@abirwalker/web-glass/dom';

const layer = createGlassLayer({ container: card, backdrop: pattern, zIndex: 1 });
const detach = layer.attach(button, {
  material: 'regular', interactive: true, fallbackColor: '#ffffffaa',
});
await layer.ready;
console.log(layer.mode);
```

The layer stretches `pattern` to the container. It samples that source alone, so other HTML behind the button won't appear in the refraction. Attach controls back to front. Use a positioned, non-scrolling container and keep the button inside it. Apply the press variables to a child so the button's measured bounds stay still.

Check text contrast on both rendering paths. This example uses dark text and a light `fallbackColor` so the label stays legible on the striped background.

### Refract an image with the GPU

Replace the pattern canvas with an `<img>` that fills the same rectangle. Remove the pattern drawing code, select the image and `await image.decode()` before passing `backdrop: image`. If `object-fit: cover` crops the image, draw that same crop into a canvas and use the canvas as the source so the glass lines up.

### Update and clean up

| Source | How to refresh it |
| --- | --- |
| Still image | Wait for decoding. Use a same-origin image or configure CORS. |
| 2D canvas | Call `layer.invalidate()` after drawing new content. |
| WebGL canvas | Call `layer.capture()` immediately after drawing, before the browser discards the buffer. |
| Playing video | Pass `live: true` to `createGlassLayer` to keep sampling new frames. |

Call `detach()` for one control or `layer.destroy()` for the whole group. In a component, attach after mounting and destroy the layer on unmount.

## Options

**`createGlassLayer(options)`** sets up one shared backdrop.

| Option | Meaning |
| --- | --- |
| `container` | Host element. Omit for a viewport layer. |
| `backdrop` | Canvas, `OffscreenCanvas`, image, `ImageBitmap` or video. Omit to use browser filters. |
| `backend` | `'auto'` by default. Also accepts `'webgpu'`, `'webgl2'`, `'svg'` or `'css'`. [Fallback behavior](https://github.com/abirwalker/web-glass/wiki/Rendering). |
| `live` | Continuously refresh a moving source. Defaults to `false`. |
| `zIndex` | Stacking level of the GPU overlay. Check the control's own CSS if its label disappears. |

**`attachGlass(element, options)`** and **`layer.attach(element, options)`** accept the same control options.

| Option | Meaning |
| --- | --- |
| `material` | `'regular'` by default, `'clear'`, `'thick'` or a `Material` object. |
| `radius` | Corner radius in CSS pixels. Omit to read the element's top-left border radius. |
| `interactive` | Enable press feedback. Defaults to `false`. |
| `fallbackColor` | CSS background color for browser filters. Defaults to `rgba(255,255,255,.16)`. |
| `refraction` | Override the material's light bending. |
| `dispersion` | Override color separation on the GPU paths. |

[Try the motion demo](https://abirwalker.github.io/web-glass/#html) · [Compare HTML and canvas buttons](https://abirwalker.github.io/web-glass/#buttons) · [Motion demo source](https://github.com/abirwalker/web-glass/blob/main/demo/dom.ts)
