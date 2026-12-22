**Canvas:** `@abirwalker/web-glass` · **HTML:** `@abirwalker/web-glass/dom`

[Layout](#layout) · [Controls](#controls) · [Text and media](#text-images-and-progress) · [Scrolling](#scrolling-and-drag-and-drop) · [Menus](#menus-dialogs-and-notifications) · [Drawing](#appearance-and-drawing) · [Keyboard](#keyboard-and-accessibility)

Both entry points ship TypeScript declarations. Widget links open their option types and implementations. Names beginning with `ui.` are methods on [Ui](https://github.com/abirwalker/web-glass/blob/main/src/ui/ui.ts).

## HTML controls

| API | Returns or performs |
| --- | --- |
| `attachGlass(element, options?)` | Applies a browser filter. Returns a function to detach it. |
| `createGlassLayer(options?)` | Creates a shared layer. Supply `backdrop` for GPU rendering. |
| `layer.attach(element, options?)` | Attaches one control. Returns a function to detach it. |
| `layer.detach(element)` | Removes the effect from that element. |
| `await layer.ready`, `layer.mode` | Wait for initialization, then read the current rendering path. |
| `layer.invalidate()` | Requests a redraw on the next frame. |
| `layer.capture()` | Captures a canvas source before its drawing buffer is discarded. |
| `layer.destroy()` | Detaches all controls and releases resources. |

[Control and layer options](https://github.com/abirwalker/web-glass/wiki/DOM-controls#options) · [HTML example](https://github.com/abirwalker/web-glass/wiki/DOM-controls) · [Source](https://github.com/abirwalker/web-glass/blob/main/src/dom.ts)

## Canvas and frame loop

| API | Use |
| --- | --- |
| [`await createRenderer(canvas)`](https://github.com/abirwalker/web-glass/blob/main/src/gpu/webgl.ts) | Try WebGPU first, then WebGL2. Pass `"webgpu"` or `"webgl2"` as the second argument to require a specific backend. |
| [`await Renderer.create(canvas)`](https://github.com/abirwalker/web-glass/blob/main/src/gpu/renderer.ts) | Request a WebGPU device and configure the output canvas. Handle rejection if unavailable. |
| [`new Context(theme?)`](https://github.com/abirwalker/web-glass/blob/main/src/ui/context.ts) | Owns input, focus, time and the paint list. Assign `ctx.glyphs = renderer.text` for text layout. |
| [`listen(canvas, ctx)`](https://github.com/abirwalker/web-glass/blob/main/src/ui/dom.ts) | Connect pointer, keyboard, clipboard, text input and accessibility. Returns a cleanup function. |
| [`runFrames(ctx, renderer, frame)`](https://github.com/abirwalker/web-glass/blob/main/src/ui/loop.ts) | Calls `frame(now)` with milliseconds. The returned `FrameLoop` has `wake()` and `stop()`. |
| `ctx.begin(size, ppp, seconds)` | Start a frame. `size` is a `Vec2` in layout points. `ppp` is physical pixels per point. |
| `new Ui(ctx, bounds, id?, surface?)` | Lay out a column inside a `Rect`. Use `ctx.screen` for the whole canvas. |
| `ctx.end()` | Finish the frame before rendering. |
| `renderer.render(backdrop, ctx.paint, options)` | Draw over an external image source such as a canvas. `FrameOptions` requires `ppp` and accepts `light` and `time` in seconds. |
| `renderer.passes()` | Number of glass passes in the rendered frame. Overlapping layers can require more passes. |
| `renderer.destroy()` | Release renderer resources. WebGPU also destroys the device. Stop the loop and listeners first. |

See [Your first panel](https://github.com/abirwalker/web-glass/wiki/Getting-Started#your-first-panel) for the complete setup.

## Layout

All coordinates are in points. `rect(x, y, width, height)` starts at the top left. Most controls advance the cursor and leave `ui.spacing` between neighbors.

| Method | Behavior |
| --- | --- |
| `ui.horizontal(draw, align?)` | Lay out a row. Use `'center'` to center shorter items vertically. |
| `ui.vertical(width, draw)` | Lay out a column, for example inside a row. |
| `ui.space(amount)`, `ui.separator()` | Leave space or draw a divider. |
| `ui.availableWidth()`, `ui.availableHeight()` | Remaining room in the current layout. |
| `ui.allocate(size)`, `ui.used()` | Reserve a rectangle for custom drawing or read the bounds already used. |
| `ui.section(title, draw)` | Group content under a heading. |
| `ui.settingsRow(title, trailing, options?)` | Place controls beside a title. The first trailing control inherits the title as its accessible name. |
| `ui.collapsing(section, draw)` | Toggle a [Collapsing](https://github.com/abirwalker/web-glass/blob/main/src/widgets/collapsing.ts) section. Returns `true` on a toggle. The callback can run while closed to measure its height. |
| `ui.table(header, rows)` | Draw an array of column names and rows of strings. Wrap wide tables in a horizontal scroll area. |
| `ui.panel(panel, draw)` | Draw a fixed glass surface and clip its contents. It blocks input behind it and leaves the parent cursor in place. |
| `ui.region(name, bounds, draw)` | Put content in a fixed rectangle on the current layer. Use a stable name. Adds no glass. |
| `ui.window(win, draw)` | Draw a movable [FloatingWindow](https://github.com/abirwalker/web-glass/blob/main/src/widgets/window.ts) with a title bar. |

Create a [Panel](https://github.com/abirwalker/web-glass/blob/main/src/widgets/panel.ts) with `new Panel(bounds, options?)`. Defaults: theme's thick material, 28-point corners, 14-point padding, `adaptive: false` and `order: 'bar'`. Change `panel.rect` to move it. The demo supplies its own drag handling for the three panels.

Layers from back to front: `background`, `content`, `bar`, `window`, `modal`, `popup`, `toast`, `tooltip`.

## Controls

Create each stateful widget once. Use a separate instance for each place it appears in a frame. A change result describes the current frame; read the widget for its current value.

| Widget | Call | Result and state |
| --- | --- | --- |
| [Button](https://github.com/abirwalker/web-glass/blob/main/src/widgets/button.ts) | `ui.button(button)` | `true` on activation. Pass a label and optional `kind`, `icon` or `tint` to the constructor. |
| [ButtonGroup](https://github.com/abirwalker/web-glass/blob/main/src/widgets/button-group.ts) | `ui.buttonGroup(group)` | Activated index or `null`. Each item has `icon` and `label`. |
| [SplitButton](https://github.com/abirwalker/web-glass/blob/main/src/widgets/split-button.ts) | `ui.splitButton(button)` | Activated index or `null`. Supply a main icon and a nonempty array of tinted actions. |
| Link | `ui.link(label)` | `true` on activation. The caller handles navigation. |
| [Switch](https://github.com/abirwalker/web-glass/blob/main/src/widgets/switch.ts) | `ui.switch(toggle)` | Changed; read `toggle.on`. |
| [Checkbox](https://github.com/abirwalker/web-glass/blob/main/src/widgets/checkbox.ts) | `ui.checkbox(box)` | Changed; read `box.on`. |
| [RadioGroup](https://github.com/abirwalker/web-glass/blob/main/src/widgets/checkbox.ts) | `ui.radios(group)` | Changed; read `group.selected`. |
| [Select](https://github.com/abirwalker/web-glass/blob/main/src/widgets/select.ts) | `ui.select(select)` | Changed; read `select.selected` for the option index. |
| [Segmented](https://github.com/abirwalker/web-glass/blob/main/src/widgets/segmented.ts) | `ui.segmented(control)` | Changed; read `control.selected`. The constructor takes labels, selected index and a label measurement function. |
| [TabBar](https://github.com/abirwalker/web-glass/blob/main/src/widgets/tab-bar.ts) | `ui.tabBar(bar, center)` | Changed; read `bar.selected`. `center` is a `Vec2`. |
| [NavList](https://github.com/abirwalker/web-glass/blob/main/src/widgets/list.ts) | `ui.navList(list)` | Returns whether the selected index changed. Read `list.items` separately for the current order. |
| [Slider](https://github.com/abirwalker/web-glass/blob/main/src/widgets/slider.ts) | `ui.slider(slider)` | Changed; read `slider.value`. Set `min`, `max`, `step` and a `text` formatter as needed. |
| [Stepper](https://github.com/abirwalker/web-glass/blob/main/src/widgets/stepper.ts) | `ui.stepper(stepper)` | Changed; read `stepper.value`. Defaults to steps of 1 from 0 to 100. |
| [DragValue](https://github.com/abirwalker/web-glass/blob/main/src/widgets/drag-value.ts) | `ui.dragValue(field)` | Changed; read `field.value`. `speed` sets the increment per horizontal point or arrow press. |
| [ColorPicker](https://github.com/abirwalker/web-glass/blob/main/src/widgets/color-picker.ts) | `ui.colorPicker(picker)` | Changed; read `picker.color` or `picker.hex`. |
| [TextField](https://github.com/abirwalker/web-glass/blob/main/src/widgets/text-field.ts) | `ui.textField(field)` | `{ changed, submitted }`; read `field.text`. |
| [TextArea](https://github.com/abirwalker/web-glass/blob/main/src/widgets/text-area.ts) | `ui.textArea(area)` | Changed; read `area.text` for multiline content. |

For an index result, check `index !== null` so the first action (`0`) works.

## Text, images and progress

| Method | Use |
| --- | --- |
| `ui.label(text, style?, color?)` | Draw a label with optional [TextStyle](https://github.com/abirwalker/web-glass/blob/main/src/gpu/text.ts) overrides. |
| `ui.strong(text)`, `ui.secondary(text)` | Draw emphasized or secondary text. |
| `ui.icon(icon, size, color?)` | Draw a name from [ICONS](https://github.com/abirwalker/web-glass/blob/main/src/icon.ts). `Icon` is the type for valid names. |
| `ui.image(picture, size, options?)` | Draw a [Picture](https://github.com/abirwalker/web-glass/blob/main/src/picture.ts). Options include `description`, `corner` and `fit` (`'cover'`, `'contain'` or `'fill'`). |
| `ui.progress(value, options?)` | Horizontal bar from 0 to 1. Options: `height`, `tint`, `track`. |
| `ui.gauge(value, label, options?)` | Circular [meter](https://github.com/abirwalker/web-glass/blob/main/src/widgets/progress.ts) from 0 to 1. Supply the visible label, for example `'75%'`. |
| `ui.spinner(options?)` | Indeterminate progress. Use `ui.name('Loading messages').spinner()` to describe the task. |

These methods return the drawn `Rect`. Load a static image once with `await Picture.load(url)`. For a canvas or video, create a `Picture` from the source, call `picture.changed()` when its pixels change and wake the loop. `fitPicture` calculates the destination box and source coordinates for a given fit.

## Scrolling and drag and drop

- [`new ScrollArea(options?)`](https://github.com/abirwalker/web-glass/blob/main/src/widgets/scroll.ts) accepts `axis` (`'vertical'`, `'horizontal'`, `'both'`), `contentWidth`, `height`, `fade`, `padding` and `corner`. Vertical is the default. `contentWidth` excludes padding.
- `ui.scroll(area, draw)` lays out all content and returns the callback result. `area.offset`, `area.max()` and `area.jump(...)` refer to vertical scrolling. Use `area.x` for horizontal scrolling.
- `ui.scrollRows(area, rowHeight, count, draw, tabRows?)` virtualizes fixed-height rows. `draw(row, index)` gets a `Ui` and a zero-based index. [Virtual list example](https://github.com/abirwalker/web-glass/wiki/Recipes#scroll-through-100000-rows).
- [`new DragGroup<T>()`](https://github.com/abirwalker/web-glass/blob/main/src/widgets/drag-drop.ts) connects compatible sources and destinations. `ui.dragSource(group, rect, item, handle?)` accepts `{ value, label, icon? }`. The handle defaults to the whole rectangle.
- `ui.dropZone(group, rect, label)` returns a dropped item once, otherwise `null`. `ui.reorder(group, rows)` adds grips and returns a move or `null`. [Drag and drop example](https://github.com/abirwalker/web-glass/wiki/Recipes#drag-a-note-to-a-destination).

## Menus, dialogs and notifications

| Method | Use |
| --- | --- |
| `ui.menuButton(button, popup, draw)` | Anchor a [Popup](https://github.com/abirwalker/web-glass/blob/main/src/widgets/popup.ts) to a button. Check `ui.menuItem(label, options?)` for activation inside `draw`. |
| `ui.popup(popup, anchor, draw)` | Position a popup relative to a `Rect`. |
| `ui.contextMenu(menu, target, draw)` | Attach a [ContextMenu](https://github.com/abirwalker/web-glass/blob/main/src/widgets/context-menu.ts) to a `Response` or `Rect`. |
| `ui.tooltip(text)` | Describe the last interaction. Call immediately after the control. |
| `ui.sheet(sheet, draw)` | Present a [Sheet](https://github.com/abirwalker/web-glass/blob/main/src/widgets/sheet.ts) at the center or bottom. Set `sheet.open` to show or dismiss it. |
| `ui.alert(alert)` | Show an [Alert](https://github.com/abirwalker/web-glass/blob/main/src/widgets/alert.ts) after `alert.show()`. Returns the action index or `null`. |
| `ui.toast(stack)` | Draw a [Toast](https://github.com/abirwalker/web-glass/blob/main/src/widgets/toast.ts) stack. Compare the returned action ID with the ID from `stack.show(message, options)`. |

See [Confirm a reset and offer undo](https://github.com/abirwalker/web-glass/wiki/Recipes#confirm-a-reset-and-offer-undo).

## Appearance and drawing

- [Theme](https://github.com/abirwalker/web-glass/blob/main/src/theme.ts) controls `dark`, `accent`, `glassTint` (0 to 1, default 0.35), `adaptive`, spacing and typography. Change `ctx.theme` properties before drawing. `Surface` provides colors for content on a particular background.
- [Material](https://github.com/abirwalker/web-glass/blob/main/src/material.ts) presets include `THICK`, `REGULAR` and `CLEAR`. For custom glass, use `ctx.paint.addGlass(Glass.of(bounds, Corner.CAPSULE, Material.CLEAR))`. To fuse nearby shapes, use `Glass.group(shapes, material).withFuse(distance)` with shapes created by `glassShape`. `newKey()` supplies a stable key for backdrop measurements.
- [Color](https://github.com/abirwalker/web-glass/blob/main/src/color.ts) supplies color constants and interpolation. [Geometry](https://github.com/abirwalker/web-glass/blob/main/src/geometry.ts) exports `Vec2`, `vec2`, `Rect`, `rect`, `lerp` and `smoothstep`.
- [Spring, Spring2d and SpringRect](https://github.com/abirwalker/web-glass/blob/main/src/animation.ts) animate numbers, points and rectangles. Keep the spring between frames. Call `step` with a target, tuning and `ctx.dt`; request a repaint while it returns `true`. `SpringRect` takes separate center and size tunings.

## Keyboard and accessibility

`listen` connects the canvas to browser text input and a [DOM accessibility tree](https://github.com/abirwalker/web-glass/blob/main/src/ui/dom.ts). Use `ui.name(label)` immediately before an unlabeled control. A name is consumed by the next description. Supply `description` for meaningful images. Set `ctx.theme.reduceMotion`, `reduceTransparency` and `increaseContrast` according to user preferences.

For a custom control, reserve a rectangle with `ui.allocate`, then call `ui.interact(id, bounds, sense)` with a stable ID and `'hover'`, `'click'`, `'press'` or `'drag'`. The returned `Response` includes pointer and focus state. Register keyboard focus with `ctx.focusable(id, bounds)` and describe the control with `ui.describe(id, bounds, info)`. See [AccessInfo and roles](https://github.com/abirwalker/web-glass/blob/main/src/ui/access.ts) and the [built-in control implementations](https://github.com/abirwalker/web-glass/blob/main/src/ui/ui.ts) for keyboard and accessibility actions.
