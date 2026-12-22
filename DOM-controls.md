## Add glass to an HTML button

Use `@abirwalker/web-glass/dom` when the browser handles layout, focus and input. For a button over a page background, start with native backdrop filters.

```ts
import { attachGlass } from '@abirwalker/web-glass/dom';

const button = document.querySelector('button')!;
const detach = attachGlass(button, { interactive: true, material: 'regular' });
```

Call `detach()` when removing the control. This shortcut uses SVG where supported and CSS otherwise.

## Refract an image with the GPU

Use a positioned container with a backdrop that fills it. Put a local image at `/photo.jpg` and run the TypeScript after the markup loads.

```html
<section id="player">
  <img src="/photo.jpg" alt="">
  <button><span>Play</span></button>
</section>
<style>
  #player { position: relative; isolation: isolate; display: grid; place-items: center; height: 240px; }
  #player img { position: absolute; inset: 0; width: 100%; height: 100%; }
  #player button { padding: 12px 24px; border: 0; border-radius: 99px; }
  #player span {
    display: block;
    scale: var(--web-glass-scale, 1);
    translate: var(--web-glass-x, 0px) var(--web-glass-y, 0px);
  }
</style>
```

```ts
import { createGlassLayer } from '@abirwalker/web-glass/dom';

const container = document.querySelector<HTMLElement>('#player')!;
const backdrop = container.querySelector('img')!;
await backdrop.decode();

const layer = createGlassLayer({ container, backdrop, zIndex: 1 });
layer.attach(container.querySelector('button')!, { interactive: true });
await layer.ready;
console.log(layer.mode);
```

The layer tries WebGPU, then WebGL2. If neither starts, it uses SVG or CSS filters. The GPU reads the supplied backdrop only. Other HTML elements behind the button will not appear in its refraction. All controls on a layer share that backdrop.

Apply the motion variables to a child so the button stays in place for measurement. Fully rounded interactive buttons follow the same capsule curve as canvas buttons.

## Update and clean up

- After drawing a new canvas frame, call `layer.invalidate()`. For a WebGL source with a transient drawing buffer, call `layer.capture()` immediately after drawing, before the browser discards the frame.
- For a playing video, pass `live: true` when creating the layer.
- Call the function returned by `layer.attach()` to remove one effect. Call `layer.destroy()` when removing the whole interface.

See the [motion demo](https://github.com/abirwalker/web-glass/blob/main/demo/dom.ts) and [button comparison](https://github.com/abirwalker/web-glass/blob/main/demo/buttons.ts).
