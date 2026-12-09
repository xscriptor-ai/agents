# Ratatui TUI: Lifecycle, Event Loop, Layout, Rendering

Scope: terminal lifecycle and panic safety, crossterm events, the ratatui 0.30 render model, layout, widgets, state vs draw separation, performance, resize, accessibility, and snapshot testing.

## Terminal lifecycle

A TUI takes over the terminal; it must always give it back.

```rust
use crossterm::{execute, terminal::{enable_raw_mode, disable_raw_mode,
    EnterAlternateScreen, LeaveAlternateScreen}};
use ratatui::{backend::CrosstermBackend, Terminal};

struct Tui { terminal: Terminal<CrosstermBackend<std::io::Stdout>> }

impl Tui {
    fn new() -> std::io::Result<Self> {
        enable_raw_mode()?;
        let mut out = std::io::stdout();
        execute!(out, EnterAlternateScreen)?;
        Ok(Self { terminal: Terminal::new(CrosstermBackend::new(out))? })
    }
    fn restore(&mut self) -> std::io::Result<()> {
        disable_raw_mode()?;
        execute!(self.terminal.backend_mut(), LeaveAlternateScreen)?;
        self.terminal.show_cursor()?;
        Ok(())
    }
}

impl Drop for Tui {
    fn drop(&mut self) { let _ = self.restore(); }
}
```

- Install a **panic hook** that restores the terminal before printing the panic, or the user is left in raw mode with a broken shell.
- Use a guard/`Drop` (and `DropGuard` on 1.100+) so early returns also restore.
- Alternate screen + hide cursor on enter; show cursor on exit.
- Raw mode disables line editing and Ctrl-C handling: handle `q`/`Ctrl-C` in your event loop.
- Restore before running a subprocess or shelling out.

```rust
let default = std::panic::take_hook();
std::panic::set_hook(Box::new(move |info| {
    let _ = crossterm::terminal::disable_raw_mode();
    let _ = crossterm::execute!(std::io::stdout(), crossterm::terminal::LeaveAlternateScreen);
    default(info);
}));
```

## Render model

- `Terminal::draw(|frame| ...)` diffs the buffer and writes only changes.
- The closure receives `&mut Frame`; read your state, write widgets; **do not mutate model state inside draw**.
- `Frame::area()` gives the drawable `Rect`; `Frame::render_widget(widget, area)` places a widget.
- Widgets are cheap values built each frame from state; the frame buffer handles diffing.
- Call `terminal.draw` only when something changed; do not loop-draw at max speed.

```rust
fn draw(frame: &mut ratatui::Frame, app: &App) {
    let [header, body, footer] = ratatui::layout::Layout::vertical([
        ratatui::layout::Constraint::Length(1),
        ratatui::layout::Constraint::Min(0),
        ratatui::layout::Constraint::Length(1),
    ]).areas(frame.area());

    frame.render_widget(ratatui::widgets::Paragraph::new(app.title.as_str()), header);
    frame.render_widget(ratatui::widgets::List::new(app.items.iter().map(|s| s.as_str())), body);
    frame.render_widget(ratatui::widgets::Paragraph::new(app.status.as_str()), footer);
}
```

## Event loop

Use a channel or `EventStream`; block with a timeout for ticks.

```rust
use crossterm::event::{self, Event, KeyCode, KeyEventKind};

loop {
    terminal.draw(|f| draw(f, &app))?;
    if event::poll(std::time::Duration::from_millis(250))? {
        match event::read()? {
            Event::Key(k) if k.kind == KeyEventKind::Press => match k.code {
                KeyCode::Char('q') | KeyCode::Esc => break,
                KeyCode::Down => app.next(),
                KeyCode::Up => app.prev(),
                _ => {}
            },
            Event::Resize(w, h) => app.on_resize(w, h),
            _ => {}
        }
    }
    app.tick();
}
```

- Filter `KeyEventKind::Press` on Windows to avoid duplicate events on release.
- `poll` with a timeout doubles as your tick; avoid a separate busy loop.
- Async: `crossterm::event::EventStream` + `tokio::select!` with a `tokio::time::interval` tick.
- Redraw after handling input or when a tick changes state; not every iteration if nothing changed.
- Resize events change `area()`; re-layout on the next draw.

## Layout

- `Layout::vertical`/`horizontal` with `Constraint`s: `Length`, `Min`, `Max`, `Percentage`, `Fill`, `Ratio`.
- Compose nested layouts; keep one function that maps `Rect` -> named areas for testability.
- `areas::<N>()` returns a fixed-size array of rects (compile-time N).
- Leave a one-cell margin/padding where text would touch borders.
- Handle tiny terminals (e.g., width < 20) with a compact layout or a message.

```rust
use ratatui::layout::{Constraint, Layout, Rect};
fn split(area: Rect) -> [Rect; 2] {
    Layout::horizontal([Constraint::Percentage(30), Constraint::Fill(1)]).areas(area)
}
```

## Widgets

| Widget | Use | State |
|---|---|---|
| `Paragraph` | text, wrapping, scroll | optional `Scroll` via offset |
| `List` | selectable rows | `ListState` (offset/selection) |
| `Table` | columns, widths | `TableState` |
| `Tabs` | section switch | selected index |
| `Gauge`/`LineGauge` | single value | ratio |
| `Sparkline`/`Chart` | series | data + bounds |
| `Block` | border/title | — |
| `Clear` | modal background | — |

- Keep widget state (`ListState`, `TableState`) in your app struct, not recreated per frame, or selection/scroll resets.
- `Paragraph::scroll((y, x))` for scrolling text; clamp to content length.
- `Table` widths: `Constraint` per column; truncate long cells to avoid overflow.
- Modal/overlay: render a `Clear` over the area first, then the popup block.
- Style with `Style`/`Modifier`; centralize a theme so colors are consistent.

## State vs draw

- Model: `App { items, selected, scroll, status, .. }` with methods (`next`, `prev`, `on_key`, `tick`).
- Event handler mutates the model only.
- Draw reads the model and renders; no IO, no blocking, no logging to stdout.
- This separation makes the model unit-testable without a terminal, and the draw snapshot-testable.

## Performance

- `terminal.draw` diffs; still avoid rebuilding huge strings/widgets when unchanged.
- Pre-allocate and reuse `Vec`/`String` buffers; avoid per-frame `format!` of unbounded data.
- Render only visible rows for large lists (virtualize); do not build a 1M-row `List`.
- Keep tick rate modest (e.g., 4-30 Hz); 60 Hz for a static dashboard wastes battery.
- Avoid `syntect`/heavy highlighting on every frame; cache highlighted lines.
- Measure with `cargo flamegraph` if CPU is high while idle (usually a busy loop or unconditional redraw).

## Accessibility and terminals

- TUIs are inherently visual; provide a `--no-tui`/plain mode for screen readers and CI.
- Respect `NO_COLOR`; provide a high-contrast theme.
- Do not rely on color alone for status; use text/symbols.
- Support common terminals (256-color fallback); detect truecolor when possible.
- Keep keybindings discoverable (a `?` help overlay) and standard (`q`, arrows, `/`, `Esc`).

## Resize and minimum size

- `Terminal::draw` handles resize via `autoresize` by default; your layout must adapt.
- Guard against zero-size areas (`width == 0`/`height == 0`) to avoid panics in some widgets.
- Below a minimum size, show a "terminal too small" message instead of a broken layout.

## Snapshot testing

- `ratatui::backend::TestBackend` renders to an in-memory buffer.
- Build a fixed-size terminal, draw, and assert the buffer as text.
- Use `insta` snapshots for complex layouts; store them next to tests.
- Test the model separately: key handling, selection, scrolling, clamping.

```rust
use ratatui::{backend::TestBackend, Terminal};

#[test]
fn renders_title() {
    let backend = TestBackend::new(20, 3);
    let mut terminal = Terminal::new(backend).unwrap();
    let app = App { title: "hello".into(), ..Default::default() };
    terminal.draw(|f| draw(f, &app)).unwrap();
    let buffer = terminal.backend().buffer();
    assert!(format!("{buffer:?}").contains("hello"));
}
```

(Prefix `format!` with `{:?}` or use the backend's string helper; exact API varies by ratatui version — check docs.)

## Anti-Patterns

- No panic hook / no `Drop` restore: broken terminal after a crash.
- Mutating app state inside the draw closure.
- Recreating `ListState`/`TableState` each frame (selection resets).
- Busy loop: `draw` + `poll(0)` with no sleep or tick.
- Rendering all rows of a huge dataset.
- Logging to stdout while the TUI owns the screen (corrupts output).
- Ignoring resize and tiny terminals.
- Blocking IO inside the event or draw path.

## Checklist

- [ ] Raw mode/alternate screen restored via guard and panic hook.
- [ ] Cursor shown on exit; subprocesses restore first.
- [ ] State model separated from draw; draw is pure.
- [ ] Event loop blocks with a timeout/tick; no busy spin.
- [ ] `KeyEventKind::Press` filtered; resize handled.
- [ ] Widget state persisted across frames.
- [ ] Layout handles small/zero sizes.
- [ ] Large lists virtualized; redraw only on change.
- [ ] Plain mode and `NO_COLOR` supported.
- [ ] Model unit tests + `TestBackend` snapshot tests.
