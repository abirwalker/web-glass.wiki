The renderer depends on where the pixels come from. For an existing page with a CSS background, use `attachGlass`. If you can supply an image, canvas or video, a GPU layer can refract it. To draw the entire interface yourself, use the canvas API.

## Which paths are available?

| Entry point | Default behavior | If the GPU is unavailable |
| --- | --- | --- |
| `attachGlass(element)` | Browser backdrop filters | SVG where supported, otherwise CSS |
| `createGlassLayer()` without a backdrop | Browser backdrop filters | Same as `attachGlass` |
| `createGlassLayer({ backdrop })` | WebGPU, then WebGL2 | SVG or CSS |
| `createRenderer(canvas)` | WebGPU, then WebGL2 | Rejects with an `AggregateError` if both fail |

Browser filters act on the page behind the element. GPU refraction uses the supplied pixels. A CSS gradient behind an output canvas won't be copied into its paint list.

## Upgrade a canvas app from 0.1

If you previously used `Renderer.create(canvas)`, change the import and initialization. Keep your `Context`, `Ui` and `runFrames` calls.

```ts
import { createRenderer, WebGLRenderer } from '@abirwalker/web-glass';

const canvas = document.querySelector('canvas')!;
const renderer = await createRenderer(canvas);
if (renderer instanceof WebGLRenderer) {
  console.log('WebGL2');
} else {
  console.log('WebGPU', renderer.device);
}
```

The return type now covers both renderers. Narrow it before using `.device` or WebGL-specific methods. If your app needs a `GPUDevice`, keep `Renderer.create(canvas)` or pass `'webgpu'` as the second argument to `createRenderer`.

To test the fallback directly, use `createRenderer(canvas, 'webgl2')`. Reload the page or use a fresh canvas when changing backends. A canvas with an existing context cannot switch context types.

## Inspect a DOM layer

Wait for `layer.ready`, then inspect `layer.mode`. Its value is `'webgpu'`, `'webgl2'`, `'svg'` or `'css'`. The mode can change if the source or GPU becomes unavailable. A resolved `ready` promise alone doesn't tell you which path drew the effect.

Set `backend: 'css'` to check contrast without GPU refraction. For a GPU comparison, supply a backdrop and try `backend: 'webgl2'` or `'webgpu'`. A DOM layer can still use browser filters if the requested GPU backend fails.

## Troubleshooting

**The canvas stays blank.** Serve the page over HTTPS or localhost. Check `window.isSecureContext` and `navigator.gpu`. When automatic initialization fails, inspect `error.errors` on the `AggregateError` to see both failures. Confirm the canvas has nonzero CSS dimensions.

**The glass looks flat.** Start with a pattern that crosses the control's edges. Check that the backdrop has decoded and can be read across origins. For HTML, inspect `layer.mode`. For a canvas app, match the backdrop's physical pixel size to the output.

**The image under the glass is offset.** The DOM layer stretches the source to its host. Match the visible image and the source crop. Keep the host stationary and place scrolling content inside it.

**A moving image freezes.** For video, enable `live` on the layer. For a 2D canvas, invalidate after drawing. For transient WebGL buffers, capture in the producer's draw callback. [Source updates](https://github.com/abirwalker/web-glass/wiki/DOM-controls#update-and-clean-up).

**The same element already has glass.** Keep the cleanup function returned by `attachGlass` or `layer.attach`. Call it before reattaching. Mount effects only after the element is inside the document or the chosen host.

**The app renders more often than expected.** Let `runFrames` sleep between changes. Avoid unconditional `ctx.requestRepaint()` calls for static content. Reserve `live: true` for moving backdrops. `renderer.passes()` reports glass passes, not frames per second.
