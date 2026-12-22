[Settings](#settings-and-live-feedback) · [Search](#search-a-list) · [Virtual rows](#scroll-through-100000-rows) · [Navigation](#reorder-navigation) · [Drag and drop](#drag-a-note-to-a-destination) · [Undo](#confirm-a-reset-and-offer-undo)

![Three examples: a volume setting with a gauge, searchable cities and a reorderable navigation list](https://raw.githubusercontent.com/wiki/abirwalker/web-glass/images/recipes.png)

## Set up the examples

Each recipe builds on [Your first panel](https://github.com/abirwalker/web-glass/wiki/Getting-Started#your-first-panel). Try one at a time:

1. Add the recipe's `import` line at the top of `main.ts`, keeping the original imports.
2. Paste the rest inside `start()`, just above `const loop = runFrames(...)`. Only the last recipe needs the counter's `add` and `count` variables.
3. Replace the entire `ui.panel(...)` call in the frame callback with `draw(ui)`.
4. Give the controls more room. The end of the frame callback should look like this:

```typescript
const ui = new Ui(ctx, ctx.screen);
panel.rect = rect((width - 260) / 2, (height - 300) / 2, 260, 300);
draw(ui);
ctx.end();
renderer.render(backdrop, ctx.paint, { ppp });
```

## Settings and live feedback

Drag the volume slider, then turn on **Mute**. The gauge drops to zero while the slider remembers the volume. `settingsRow` names its first trailing control after the row. Give a standalone slider its own accessible name.

```ts
import { Slider, Switch } from '@abirwalker/web-glass';

const muted = new Switch(false);
const volume = new Slider(0.6);

function draw(ui: Ui) {
  ui.panel(panel, body => {
    body.settingsRow('Mute', row => row.switch(muted));
    body.label('Volume');
    body.name('Volume').slider(volume);
    const level = muted.on ? 0 : volume.value;
    body.name('Output level').gauge(level, `${Math.round(level * 100)}%`);
  });
}
```

## Search a list

Type **li** to narrow the list to Dublin, Lima and Lisbon. `textField` reports edits and submission separately. Keep the `TextField` instance so focus, selection and the caret survive filtering.

```ts
import { ScrollArea, TextField } from '@abirwalker/web-glass';

const query = new TextField('', { placeholder: 'Search cities', clearButton: true });
const results = new ScrollArea();
const cities = ['Dhaka', 'Dublin', 'Lima', 'Lisbon', 'Seoul', 'Tokyo'];

function draw(ui: Ui) {
  ui.panel(panel, body => {
    body.name('Search cities').textField(query);
    const term = query.text.trim().toLowerCase();
    const matches = cities.filter(city => city.toLowerCase().includes(term));
    body.scroll(results, list => {
      if (!matches.length) list.secondary('No matching cities');
      for (const city of matches) list.label(city);
    });
  });
}
```

## Scroll through 100,000 rows

`scrollRows` calls the drawing function only for rows near the viewport and any extra rows needed for keyboard navigation. The row height excludes `Ui.spacing`. For variable-height content, use `scroll` instead.

```ts
import { ScrollArea } from '@abirwalker/web-glass';

const records = new ScrollArea({ axis: 'both', contentWidth: 520, fade: 12 });

function draw(ui: Ui) {
  ui.panel(panel, body => {
    body.scrollRows(records, 28, 100_000, (row, index) => {
      row.horizontal(line => {
        line.label(`Record ${index + 1}`);
        line.space(220);
        line.secondary(`Batch ${Math.floor(index / 100) + 1}`);
      });
    });
  });
}
```

Use Shift + wheel to see the batch number. `records.offset` tracks vertical movement and `records.x.offset` tracks horizontal movement. For interactive rows, keep controls keyed by row outside the callback and pass sorted interactive row indices as the fifth argument to `scrollRows`.

## Reorder navigation

```ts
import { NavList } from '@abirwalker/web-glass';

const library = new NavList([
  { label: 'Notes', icon: 'Pencil' },
  { label: 'Icons', icon: 'Grid' },
  { label: 'Photo', icon: 'Photo' },
]);
library.reorderable = true;

function draw(ui: Ui) {
  ui.panel(panel, body => {
    body.name('Library').navList(library);
    const active = library.items[library.selected]!;
    body.strong(active.label);
  });
}
```

Drag a grip or focus it and press Shift + ↑ or ↓. Escape cancels a drag. The selected item stays active as its index changes. Read `library.items` for the current order; the original array stays untouched.

## Drag a note to a destination

For custom layouts, register an existing rectangle as a source or destination. Both sides must share one `DragGroup` instance. Here the payload is a numeric note ID.

```ts
import { DragGroup } from '@abirwalker/web-glass';

const notes = new DragGroup<number>();
let pinned: number | null = null;

function draw(ui: Ui) {
  ui.panel(panel, body => {
    const source = body.label('Drag note 42');
    body.dragSource(notes, source, { value: 42, label: 'Note 42' });
    const target = body.strong('Pin here');
    const dropped = body.dropZone(notes, target, 'Pin note');
    if (dropped) pinned = dropped.value;
    if (pinned !== null) body.secondary(`Pinned note ${pinned}`);
  });
}
```

With the keyboard, focus the source, press Space, Tab to the destination and press Space again. For sortable rows, `ui.reorder(group, rows)` returns `{ from, to }` or `null`. Give each row a unique value and apply the move after drawing the rows.

## Confirm a reset and offer undo

Keep the original `add` button and `count` variable for this recipe. Draw the alert and toast at the root each frame so they can finish closing even after the action has run.

```ts
import { Alert, Toast } from '@abirwalker/web-glass';

const reset = new Button('Reset');
const confirmReset = new Alert({
  title: 'Reset the counter?',
  actions: [
    { label: 'Cancel', kind: 'cancel' },
    { label: 'Reset', kind: 'destructive' },
  ],
});
const notices = new Toast({ placement: 'bottom', maxVisible: 1 });
let undo: { id: number; previous: number } | undefined;

function draw(ui: Ui) {
  ui.panel(panel, body => {
    if (body.button(add)) count++;
    if (body.button(reset)) confirmReset.show();
    body.strong(`Count: ${count}`);
  });
  if (ui.alert(confirmReset) === 1) {
    const id = notices.show('Counter reset', { action: 'Undo' });
    undo = { id, previous: count };
    count = 0;
    ctx.requestRepaint();
  }
  const action = ui.toast(notices);
  if (undo && action === undo.id) {
    count = undo.previous;
    undo = undefined;
    ctx.requestRepaint();
  }
}
```

The alert returns an action **index**. A toast returns the **ID** from `show()` when its action is pressed. Both return `null` while there is no action.
