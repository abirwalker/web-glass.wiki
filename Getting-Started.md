Build a small counter that works with a mouse or keyboard. If you already have a button in HTML, start with [DOM controls](https://github.com/abirwalker/web-glass/wiki/DOM-controls).

<img src="https://raw.githubusercontent.com/wiki/abirwalker/web-glass/images/counter.png" alt="Canvas panel with a count of one and an Add one button" width="360">

## Your first panel

Use a browser with WebGPU or WebGL2. Serve the page on localhost or HTTPS to enable WebGPU where supported. This example uses Vite to serve two files. With Node.js 22.18 or later, start in a new directory:

```sh
npm init -y
npm install @abirwalker/web-glass@0.2.0
npm install -D vite
```

### 1. Give the canvas a size

Create **`index.html`**. CSS sets the visible size. The frame callback will set the physical pixel dimensions.

```html
<!doctype html>
<html lang="en">
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Glass counter</title>
  <link rel="icon" href="data:,">
  <style>
    body { margin: 0; }
    canvas { display: block; width: 100%; height: 100dvh; touch-action: none; }
  </style>
  <canvas id="glass"></canvas>
  <script type="module" src="/main.ts"></script>
</html>
```

### 2. Draw the counter

Create **`main.ts`** alongside it. The second canvas stays offscreen. Its two colors make it easy to see what happens at the glass edge.

```ts
import {
  Button, Context, Panel, createRenderer, Ui, listen, rect, runFrames, vec2,
} from '@abirwalker/web-glass';

const canvas = document.querySelector<HTMLCanvasElement>('#glass')!;
const backdrop = document.createElement('canvas');
backdrop.width = 0;
const bg = backdrop.getContext('2d')!;

async function start() {
  const renderer = await createRenderer(canvas);
  const ctx = new Context();
  ctx.glyphs = renderer.text;
  const unlisten = listen(canvas, ctx);
  const panel = new Panel(rect(0, 0, 260, 140));
  const add = new Button('Add one', { kind: 'prominent' });
  let count = 0;

  const loop = runFrames(ctx, renderer, now => {
    const width = canvas.clientWidth;
    const height = canvas.clientHeight;
    if (!width || !height) return;
    const ppp = window.devicePixelRatio;
    const w = Math.round(width * ppp);
    const h = Math.round(height * ppp);
    if (backdrop.width !== w || backdrop.height !== h) {
      canvas.width = backdrop.width = w;
      canvas.height = backdrop.height = h;
      bg.fillStyle = '#12456b';
      bg.fillRect(0, 0, w, h);
      bg.fillStyle = '#46b8b2';
      bg.fillRect(w / 2, 0, w / 2, h);
    }

    ctx.begin(vec2(width, height), ppp, now / 1000);
    const ui = new Ui(ctx, ctx.screen);
    panel.rect = rect((width - 260) / 2, (height - 140) / 2, 260, 140);
    ui.panel(panel, body => {
      body.strong(`Count: ${count}`);
      if (body.button(add)) {
        count++;
        ctx.requestRepaint();
      }
    });
    ctx.end();
    renderer.render(backdrop, ctx.paint, { ppp });
  });

  const resize = new ResizeObserver(loop.wake);
  resize.observe(canvas);
  window.addEventListener('resize', loop.wake);
  return () => {
    window.removeEventListener('resize', loop.wake);
    resize.disconnect();
    loop.stop();
    unlisten();
    renderer.destroy();
  };
}

start().catch(error => {
  canvas.replaceWith('Could not start WebGPU or WebGL2. Check browser support and the console.');
  console.error(error);
});
```

### 3. Try it

Run `npx vite` and open the local URL it prints. Click **Add one** to increment the count. To try the keyboard, reload the page, press Tab to focus the button, then press Space. Resize the window and check that the panel stays centered.

## How a frame works

**Keep the controls.** Create a `Context`, renderer and widget instances once per canvas. A button remembers its press animation. A text field remembers its selection. Creating either inside the frame callback resets that state.

**Rebuild the layout.** `ctx.begin()` takes the size in CSS pixels, physical pixels per point and time in seconds. `runFrames` supplies milliseconds, hence `now / 1000`. Create a fresh `Ui` and call its methods in drawing order. Input uses the previous frame's layout. Give separate root layouts distinct, stable IDs if you use more than one.

**Draw the backdrop.** `ctx.end()` finishes the paint list. `renderer.render()` copies pixels from the supplied backdrop, then draws the controls. A CSS background behind the canvas won't appear in the glass. The backdrop needs enough pixels to cover the output canvas at its physical resolution.

**Ask for another frame when needed.** The loop sleeps when the UI settles. In the counter, the label was drawn before the click changed `count`, so `ctx.requestRepaint()` schedules the updated label. For a fetch result or another change outside the frame, call `loop.wake()`. For a timed update, use `ctx.requestRepaintAfter(seconds)`.

**Clean up on unmount.** In a component, replace the final `start().catch(...)` call with your mount logic. Keep the function returned by `await start()` and call it when removing the canvas. It stops resize notifications, animation frames and input before releasing GPU resources. The WebGPU renderer also destroys its device.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| WebGPU fails to start | `createRenderer()` tries WebGL2 automatically. Check `window.isSecureContext` and `navigator.gpu` in the browser console. `Renderer.create()` also needs an available adapter and device. |
| Glass appears flat | Try the two-color backdrop above. A uniform color hides refraction. For an image, wait for decoding and check cross-origin permissions. |
| Text is missing or measured incorrectly | Set `ctx.glyphs = renderer.text` before laying out controls. |
| Input lands in the wrong place | Keep CSS dimensions separate from canvas pixel dimensions. Pass the same `ppp` to `begin` and `render`. Attach `listen` once. |
| A value changes only after moving the mouse | Call `loop.wake()` after changing application state outside the frame. |
| TypeScript cannot find WebGPU types | Use a current TypeScript version with the DOM library enabled. Check which TypeScript version your editor uses. |

Next: [add controls to the panel](https://github.com/abirwalker/web-glass/wiki/Recipes) · [check renderer fallback](https://github.com/abirwalker/web-glass/wiki/Rendering) · [browse the API](https://github.com/abirwalker/web-glass/wiki/API-Reference).
