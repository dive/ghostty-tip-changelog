> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 1, 2026 at 05:25 UTC.

## November 30, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/46512179483), [2](https://github.com/ghostty-org/ghostty/actions/runs/46481036176), [3](https://github.com/ghostty-org/ghostty/actions/runs/46347560001)  
Summary: 3 runs • 26 commits • 3 authors

### Changes

- [`97518dc`](https://github.com/ghostty-org/ghostty/commit/97518dc9dbf30e330bbc319e79ad2f4fcdd2c1e2) a11y: add the accessibility text snapshot and its offset math ([@alex19EP](https://github.com/alex19EP))
  ```text
  Two GTK-free modules that the GTK apprt will build on. They live in
  their own src/a11y package rather than in the apprt so the viewport walk
  and the offset arithmetic can be unit tested directly, without standing
  up a live surface and an AT-SPI bus.
  
  `text.zig` walks a terminal viewport into a flat UTF-8 buffer: one line
  per row, rows joined by '\n', trailing blanks on a row dropped and
  interior blanks kept as spaces so columns still line up. Alongside the
  text it records how many screen columns each codepoint occupies, which is
  the only point where that is knowable — a double-width character is one
  codepoint across two cells and a combining mark is a codepoint across
  none, and neither can be recovered from the text afterwards without
  guessing at the terminal's configured grapheme-width method.
  
  `offsets.zig` navigates that snapshot: byte/codepoint conversion, grid
  and widget-space mapping, and the minimal diff between two snapshots.
  Every offset an AT client sees is in codepoints rather than bytes, which
  is the source of every historical crash in this area, so the arithmetic
  lives in one tested place and the C integer types stay at the boundary.
  Codepoint counting goes through a new simdutf `count_utf8` binding in
  src/simd, 44-59x faster than a scalar loop on viewport-sized buffers,
  with a scalar fallback for builds without SIMD.
  
  The diff is the load-bearing part. An AT client does not re-read the
  buffer when it changes; it applies the insert/remove events to the copy
  it already holds. So the property that matters is not that each event is
  plausible but that replaying them reproduces the new text exactly, and
  that is what the round-trip tests assert — by name for the shapes we emit
  deliberately, and over 3000 generated viewports containing multi-byte
  rows, characters that share leading bytes, and emoji.
  ```
- [`efbf6a7`](https://github.com/ghostty-org/ghostty/commit/efbf6a779fd2a5d9f82eb0e088eaedce7b03a81a) bench: measure the accessibility snapshot walk ([@alex19EP](https://github.com/alex19EP))
  ```text
  The GTK apprt rebuilds this snapshot while holding the renderer mutex, so
  like ScreenClone it is a lock holder that costs the IO thread directly.
  
  Two modes mirror the two real per-frame paths: `probe` is the change gate
  every rendered frame pays, and `text` is the full rebuild only a frame
  that actually changed pays. `noop` iterates the same rows building
  nothing, to separate iteration overhead from the work.
  
  On this machine, ReleaseFast, best of three:
  
      probe   4.0us at 30x80    12.3us at 60x200
      text    5.4us at 30x80    15.6us at 60x200
  ```
- [`0c49094`](https://github.com/ghostty-org/ghostty/commit/0c49094a7c9d3dcefd4d6688d0aa5dab5f7c4c94) gtk: identify the application to AT-SPI ([@alex19EP](https://github.com/alex19EP))
  ```text
  The AT-SPI bridge reads g_get_prgname() for the application object's
  Name property and g_get_application_name() for its Description. We set
  neither, so we appear on the accessibility bus as "Unnamed" and screen
  readers cannot locate us by name. Set both before any GTK or libadwaita
  initialization, since g_set_application_name is one-shot and the
  earliest setter wins.
  
  Visible in accerciser without a screen reader installed.
  ```
- [`0122158`](https://github.com/ghostty-org/ghostty/commit/01221584a439df010de98d3287d39fc18ead6bf4) gtk: set the accessible roles for windows and surfaces ([@alex19EP](https://github.com/alex19EP))
  ```text
  Screen readers locate a window by looking for a frame at the top of an
  application's accessible tree, and pick how to present a widget from
  its role.
  
  GhosttyWindow passes the `window` role as a construct-time property.
  Setting it with gtk_widget_class_set_accessible_role does not propagate
  to the AT context, which goes on reporting the default `widget` role —
  AT-SPI "filler" — so a screen reader finds no frame and has nothing to
  descend into. The quick terminal builds its instance directly and needs
  the same seed.
  
  GhosttySurface sets the `terminal` role (added in GTK 4.14) at the
  class level, so screen readers like Orca know to handle the widget as a
  terminal.
  
  Both are visible in accerciser without a screen reader installed.
  ```
- [`c94a3f2`](https://github.com/ghostty-org/ghostty/commit/c94a3f26c0eddb0e3795c49dff96062318dff9ba) gtk: move focus and key handling from the render surface to the surface ([@alex19EP](https://github.com/alex19EP))
  ```text
  A screen reader's flat review reads from the focused accessible object.
  The focusable widget inside a surface was the bare render surface, which
  has a generic role and will never carry a text interface, so focusing it
  hands an AT client nothing to read. Make GhosttySurface itself the
  focusable widget and move the focus and key event controllers up to it,
  so the object that takes focus is the one with the `terminal` role and,
  in the next commit, the accessible text.
  
  This is the change in this series most likely to affect sighted users:
  it relocates click-to-focus and key routing, so click-drag selection,
  middle-click paste, and focusing a split by clicking it deserve a look
  from someone who can see the pointer.
  ```
- [`8927f06`](https://github.com/ghostty-org/ghostty/commit/8927f0605088630d303a5176f9f0c5d853aa6e86) gtk: expose terminal contents via GtkAccessibleText ([@alex19EP](https://github.com/alex19EP))
  ```text
  Implement the read side of GtkAccessibleText on GhosttySurface, which is
  what lets Orca and other AT-SPI clients read a Ghostty terminal at all.
  The surface serves its viewport as text, reports where the cursor is,
  resolves points to offsets and offsets to on-screen rectangles, and emits
  change events as the terminal produces output.
  
  Change events are gated twice, because getting this wrong is the
  difference between a usable terminal and an unusable one. A cheap probe
  rebuilds only the text and compares it against the last notified snapshot,
  so an unchanged frame does no work beyond that; and when something did
  change, the diff is reduced to the smallest remove/insert pair that
  describes it. Emitting the whole viewport per frame makes a screen reader
  spin in a read-interrupt-read loop and never finish a sentence, and
  emitting it per keystroke makes Orca's terminal script read typing echo as
  command output.
  
  The probe runs once per frame that reaches the screen. RenderSurface
  gains a `present` signal, emitted from `snapshot` when it takes a new
  frame from the renderer's queue, so the probe stays on the main thread
  and a redraw with no new frame costs nothing.
  
  Extents are reported per row in widget coordinates. Flat review groups
  zones into lines by their Y coordinate, so rows that report the same Y
  collapse into one line; and Ghostty draws in device pixels, so on a
  scaled display the numbers have to be converted or every row claims to be
  larger than it is and rows fall outside the widget and get dropped.
  
  Selection, text attributes and links are not implemented here. GTK's
  default_init installs implementations for those slots that decline, and
  the two it does not cover are null-checked by their public wrappers, so
  they read to a client as "this object has no selection / no attributes"
  rather than crashing the bridge.
  ```
- [`fe31464`](https://github.com/ghostty-org/ghostty/commit/fe31464971139b21c19aae230035aec6264bc238) a11y: build the text snapshot through a std.Io.Writer ([@alex19EP](https://github.com/alex19EP))
  ```text
  Review feedback from pluiedev: taking a *std.ArrayList(u8) ties `build`
  to one buffer implementation. Take a *std.Io.Writer for the text and
  for the per-codepoint widths, which also drops the allocator parameter,
  since a writer owns its own growth.
  
  The walk now counts the bytes it writes itself, because a writer has no
  stream position to ask for. `cursor_byte` keeps its meaning for every
  existing caller: they all start from an empty buffer.
  
  Callers that retain buffers across frames wrap them with
  std.Io.Writer.Allocating.fromArrayList and take the memory back on
  exit, so the per-frame probe keeps its retained capacity and its
  no-allocation steady state.
  ```
- [`d8e648e`](https://github.com/ghostty-org/ghostty/commit/d8e648ea41e5545262674a2f9707385fc9c97635) gtk: refresh the measured probe cost in the frameRendered comment ([@alex19EP](https://github.com/alex19EP))
  ```text
  The numbers now match the benchmark run posted on the PR: the same
  ghostty-bench +a11y-text --mode=probe methodology, measured after the
  std.Io.Writer change, came out lower than the earlier run the comment
  recorded.
  ```
- [`5acb04d`](https://github.com/ghostty-org/ghostty/commit/5acb04d3af8b89539851633f22059bc3f9597fb6) unicode: move the generic UTF-8 codepoint helpers out of a11y ([@alex19EP](https://github.com/alex19EP))
  ```text
  Review feedback on the accessibility PR: the codepoint length, count
  and index helpers in src/a11y/offsets.zig are generic UTF-8 arithmetic,
  not accessibility logic. Move them (plus the continuation-byte
  predicate) to src/unicode/utf8.zig so the a11y package only carries the
  offset math that is specific to AT-SPI.
  
  No behavior change: the helpers keep their totality contract (a stray
  continuation byte advances one byte rather than erroring).
  ```
- [`dae28e9`](https://github.com/ghostty-org/ghostty/commit/dae28e9b63e57b764af30f70ea4e09e3fa6f43a6) gtk: keep the search overlay's focus and keys away from the terminal ([@alex19EP](https://github.com/alex19EP))
  ```text
  Moving the focus and key controllers from the render surface up to the
  surface put the search overlay inside their reach, where before it was
  a sibling.
  
  Keys the search entry did not consume bubbled up to the surface's key
  controller and were sent to the pty. Run the controller in the target
  phase so it only sees keys aimed at the surface itself.
  
  EventControllerFocus's enter and leave fire when focus enters or leaves
  the widget or any descendant, so moving focus into the search entry
  never told the terminal it had lost focus: no focus-out report, and the
  cursor and bell kept behaving as if the terminal were focused. Follow
  `is-focus` instead, which is true only while the surface itself holds
  focus.
  ```
- [`3d795f1`](https://github.com/ghostty-org/ghostty/commit/3d795f16bcbeda410d600e665c59a25f38c444fc) gtk: expose the surface's overlays to assistive technologies ([@alex19EP](https://github.com/alex19EP))
  ```text
  The surface overrode `get_first_accessible_child` to return nothing, so
  that the render surface and the purely visual overlays would not clutter
  object navigation and flat review. That also hid everything a screen
  reader user needs to reach: the search entry and its buttons, the
  "process exited" banner, the read-only badge, and the key table and
  progress overlays.
  
  Drop the override and let GTK walk the widget tree. Hidden overlays are
  already left out, since GTK marks unmapped widgets hidden. The render
  surface and the decorative overlays (bell border, unfocused-split dim,
  drag handle, drop target highlight) get the presentation role, which
  removes them from the tree.
  ```
- [`a1f095c`](https://github.com/ghostty-org/ghostty/commit/a1f095c76c8f40a1cb01a4a930130c427b3f5ebb) gtk: diff the first change event against what the client read ([@alex19EP](https://github.com/alex19EP))
  ```text
  Change events are diffed against the last notified snapshot, but the
  text a client read before any notification was never recorded. The
  first rendered frame after an AT client attached diffed against "" and
  reported the whole viewport, which the client already had, as inserted
  at offset 0.
  
  Record the first text served from `refreshCache` as the baseline, so the
  first event carries only what changed since the client read it.
  ```
- [`860b6c7`](https://github.com/ghostty-org/ghostty/commit/860b6c7f62c33749b308173159e9f40866b3b1a1) unicode: require valid UTF-8 in countUtf8 and count with std ([@alex19EP](https://github.com/alex19EP))
  ```text
  simdutf's count_utf8 does not validate, so its result on malformed
  input is unspecified. Say so: countUtf8 now asserts valid UTF-8 (checked
  in safe builds), and the scalar path is std.unicode.utf8CountCodepoints,
  which makes the old cross-check in the test redundant.
  
  The a11y callers only pass text they encoded themselves with
  std.unicode.utf8Encode, sliced on codepoint boundaries.
  ```
- [`e50f722`](https://github.com/ghostty-org/ghostty/commit/e50f72233ae04c27a2daaafc3c041389e192b4eb) a11y: drop redundant casts and look-alike characters from the tests ([@alex19EP](https://github.com/alex19EP))
  ```text
  expectEqual resolves the expected and actual types together, so the
  @as wrappers around the expected literals are noise. The past-the-end
  cpToByte check now uses maxInt(usize) rather than an arbitrary 99.
  
  The box-drawing characters U+2502 and U+251C are easy to misread as
  ASCII punctuation. The utf8 helper test only needed some three-byte
  codepoint, so it uses the euro sign. The diff tests need exactly that
  pair, since they share their two leading bytes, so they spell them as
  \u{} escapes with their names.
  ```
- [`71baee5`](https://github.com/ghostty-org/ghostty/commit/71baee560bae2b999cd2c957abb44495542216a9) a11y: build the text snapshot with the terminal's formatter ([@alex19EP](https://github.com/alex19EP))
  ```text
  Replace the hand-written viewport walk with the terminal's own
  plain-text formatter (PageListFormatter over the viewport), as review
  asked, rather than keeping a second plain-text renderer.
  
  The formatter's byte-to-cell map gives what an AT client needs on top
  of the text: the columns each codepoint covers come from the cell each
  byte maps to, and the caret comes from matching the cursor's column
  against those widths. Blank rows at the bottom, which the formatter
  drops, are put back so the line index stays the row index.
  
  The cursor's row now comes from its viewport position. The old walk
  compared the viewport row with the cursor's row in the active area, so
  the caret landed on the wrong line once the user scrolled back.
  
  The snapshot always carries widths and the caret now, so the benchmark
  has one mode for it. Per build, ReleaseFast: 6.2us at 30x80, 16.8us at
  60x200, 33.1us at 87x383, against 5.3, 15.1 and 30.8 for the old
  text-only probe.
  ```
- [`f9fa3a2`](https://github.com/ghostty-org/ghostty/commit/f9fa3a2a0b04a28671ad91cb120e5b531ac47c4b) gtk: build one snapshot per frame and serve it as the cache ([@alex19EP](https://github.com/alex19EP))
  ```text
  The change check built the viewport text, and a frame that changed
  then built it a second time for the cache. Now the frame builds one
  snapshot, text, widths and caret, compares it with the cache and, if
  it differs, swaps it in.
  
  The cache is also the baseline change events are diffed against, so
  there is no separate copy of the last notified text any more. Before,
  an unchanged frame marked the cache fresh after comparing the screen
  with that copy, not with the cache, so nothing guaranteed the two
  agreed. Now the cache only changes on a frame, where the change is
  announced, or on a client's own read, so it is always what the client
  last saw.
  
  The remove event is emitted while the cache still holds the old text
  and the insert after the swap. This replaces pointing the cache at the
  old copy for the remove, and the remove now gets the old text's widths
  too.
  ```
- [`f49ced0`](https://github.com/ghostty-org/ghostty/commit/f49ced00be72d02d372b79e8ea114c6d0e42826b) gtk: check painted frames for a11y changes from an idle callback ([@alex19EP](https://github.com/alex19EP))
  ```text
  The render surface's present signal fires inside GTK's snapshot vfunc,
  and the change check, which takes the renderer mutex, builds the
  viewport snapshot and emits AT-SPI events, ran right there. Schedule it
  on an idle callback instead, as review asked. Frames painted before it
  runs share one check.
  
  The idle runs at default priority, the same as the D-Bus traffic the
  events go out with, so a busy bus cannot hold it back the way it would
  hold back a default-idle source. The source is removed when the surface
  is finalized.
  ```
- [`abf84e5`](https://github.com/ghostty-org/ghostty/commit/abf84e56c11fe18dd86a4898f0cf35ce1145179d) gtk: serve the live screen to reads of a surface that is not painted ([@alex19EP](https://github.com/alex19EP))
  ```text
  Frames are what check the a11y cache against the screen, and a surface
  GTK does not paint gets none: a background tab, a minimized window, a
  window the compositor covers. Its cache kept the screen from when it
  was hidden while the program behind it kept printing, and an AT client
  reading it got the old screen.
  
  A read now rebuilds the cache when the surface is unmapped or its
  window suspended, or when a frame the renderer pushed has gone
  unpainted for a quarter of a second, which catches a window that stops
  being painted without GTK unmapping anything. Such a surface pays a
  build per read and nothing is announced for it; the client reads the
  change itself. Change events still diff against the cache, so once the
  surface is painted again only what changed after the last read is
  announced.
  ```
- [`cf34d3d`](https://github.com/ghostty-org/ghostty/commit/cf34d3d246c736e361f79aab9fe2ff473c4c020f) a11y: give a word the spaces after it, so runs of spaces resolve ([@alex19EP](https://github.com/alex19EP))
  ```text
  Word lookups returned just the word, bounded by spaces on both sides,
  so an offset in the middle of a run of spaces, as in "foo   bar",
  got an empty range. Stepping word by word continues from the end of
  the last range, which then sat on the spaces, so a client could stall
  there or announce nothing.
  
  Use GTK's word granularity instead: from the start of the current word
  to the start of the next one. The spaces after a word belong to it, an
  offset in them resolves to that word, and every range ends past its
  offset. A row stays a hard boundary: its newline ends the range of its
  last word, and spaces at the start of a row with no word before them
  form a range of their own.
  ```
- [`fa0e5ec`](https://github.com/ghostty-org/ghostty/commit/fa0e5ec38e8337ccc3b353d8ac5d86e55b24f746) gtk: drop the GTK 4.16 check for the a11y text extents ([@alex19EP](https://github.com/alex19EP))
  ```text
  Ghostty requires GTK 4.18 now (#14330), so get_extents and get_offset
  always exist in the interface and can be installed unconditionally.
  ```
- [`4289e2c`](https://github.com/ghostty-org/ghostty/commit/4289e2c5227caea972ab672122344a908948873f) a11y: shorten the comments and name the offset units ([@alex19EP](https://github.com/alex19EP))
  ```text
  Most comments explained history or a11y internals that a reader of
  the code does not need. Keep what a function does and any reason the
  code does not show.
  
  Add ByteOffset, CodepointOffset and GridCoordinate aliases in
  offsets.zig, so signatures say which unit they take.
  
  Also fix comments that were wrong: text.zig said trailing spaces are
  dropped, the scrollback caret test described the cursor as on screen,
  and the test helpers named emit functions that no longer exist.
  ```
- [`a3d8530`](https://github.com/ghostty-org/ghostty/commit/a3d8530d2fb3d4ccef551cd92f2267d2daa0c267) gtk: implement GtkAccessibleText for the terminal surface ([#13779](https://github.com/ghostty-org/ghostty/issues/13779)) ([@jcollie](https://github.com/jcollie))
  ```text
  This PR is a first step toward making Ghostty usable for blind users on
  Linux.
  
  Screen reader accessibility was requested in
  https://github.com/ghostty-org/ghostty/discussions/2351. I opened a
  vouch
  request for this work in
  https://github.com/ghostty-org/ghostty/discussions/13746, which jcollie
  granted. The staged PR order described there starts with this
  one.
  
  ### What this PR does
  
  With this change the Orca screen reader can read the terminal viewport:
  the
  visible text, the cursor position, hit-testing between screen points and
  text
  offsets, per-row rectangles so flat review works, and change events as
  output
  arrives so Orca can announce what changed.
  
  ### What it contains
  
  - `src/apprt/a11y_text.zig` and `src/apprt/a11y_offsets.zig`: the
  snapshot
    walk and the offset math. Both are GTK-free and unit tested.
  - `src/benchmark/A11yText.zig`: a benchmark for the snapshot walk and
  for the
    per-frame change probe.
  - The `GtkAccessibleText` implementation on `GhosttySurface`.
  - Application and window identity for AT-SPI, so the window is announced
  with
    a name and the right role instead of as an unnamed object.
  
  ### Performance
  
  The per-frame work is a cheap change probe, not a rebuild: 6.7us at
  30x80 and
  17.6us at 60x200. A full snapshot rebuild costs 9.5us and 23.2us
  respectively
  and only runs when the probe reports that the contents actually changed.
  
  To reproduce, against a ReleaseFast build:
  
  ghostty-gen +styled --seed=42 --style-rate=0.3 | head -c 4000000 >
  corpus
      ghostty-bench +a11y-text --mode=probe --terminal-rows=30 \
          --terminal-cols=80 --loops=1000 --data=corpus
  
  Those figures are hyperfine medians over 10 runs after 3 warmups.
  
  The probe only runs once an AT client has queried the surface at least
  once,
  and only on frames that surface actually renders, so an idle terminal
  and a
  terminal nobody is inspecting both cost nothing.
  
  I deliberately did not gate this on focus. With splits, that would
  silence a
  build running in the other half of the window. Whether to speak an
  unfocused
  terminal is the AT client's policy call, not ours to pre-empt by
  withholding
  the events. There is a comment in `glareaRender` explaining this, and
  why
  `org.a11y.Status.IsEnabled` is not the gate it looks like either.
  
  ### GTK versions
  
  `get_extents` and `get_offset` were added to
  `GtkAccessibleTextInterface` in
  GTK 4.16. `G_DEFINE_INTERFACE` allocates the vtable at the running GTK's
  `sizeof`, so writing those two slots unconditionally would write past
  the
  allocation on an older runtime. They are installed only when the running
  GTK
  is 4.16 or newer. Everything else in the interface is 4.14, and the
  public
  wrappers for those two null-check, so on 4.14 they simply do not
  participate.
  
  ### Testing
  
  48 unit tests across the two new modules, 42 of them in
  `a11y_offsets.zig`.
  
  The one that matters most is a 3000 iteration round-trip fuzz test. It
  replays
  the change events we emit against a model of the AT client's own copy of
  the
  text and asserts the two never diverge. That test is why I trust the
  diff.
  
  Beyond the unit tests I have been driving this daily with Orca and a
  braille
  display.
  
  ### One thing I cannot test myself
  
  I am blind, so I cannot verify mouse behaviour.
  
  The change I would most like a sighted reviewer to look at is
  `src/apprt/gtk/ui/1.2/surface.blp`: focus and both event controllers
  move from
  the inner `GLArea` up to `GhosttySurface`. That move is what makes the
  surface
  an accessible focus target, but it is also the part of this diff most
  likely
  to break things for sighted users. The four things need checking:
  
  1. Clicking a surface focuses it.
  2. Click-drag selection copies to PRIMARY.
  3. Middle-click pastes.
  4. Clicking an unfocused split focuses it.
  
  ### What is not in this PR
  
  Selection, text attributes, and links, in that order.
  
  ### Test harness
  
  I have an end-to-end harness on my `gtk-accessibility-poc` branch:
  pytest
  driving a real Ghostty window over AT-SPI under Xvfb. 41 tests, 36 of
  them
  passing against this branch; the 5 failures are all features deferred to
  the
  later PRs (attributes, selection, set_caret).
  
  I left it out here because it needs a display server, so it would have
  to be
  opt-in and disabled in CI, the same shape as the existing macOS XCUITest
  suite. Happy to submit it separately if you want it.
  
  ## AI Usage Disclosure
  
  This change was developed with heavy assistance from Claude Code
  (Anthropic). I direct the design and behavior and Claude Code writes
  most of the Zig under my review. All code was reviewed, built, and
  tested by me before submission, including daily use with Orca and a
  braille display.
  ```
- [`24d0ef5`](https://github.com/ghostty-org/ghostty/commit/24d0ef58f3544822ac5849ceed2e57f350eb1de9) libghostty: replace redirect with a rewrite for base Rust docs URL ([@trag1c](https://github.com/trag1c))
- [`9779086`](https://github.com/ghostty-org/ghostty/commit/977908682e481598c867a1852f6cf54aef407f7f) libghostty: replace redirect with a rewrite for base Rust docs URL ([#15407](https://github.com/ghostty-org/ghostty/issues/15407)) ([@jcollie](https://github.com/jcollie))
  ```text
  Everything but the base path works fine.
  ```
- [`9cea229`](https://github.com/ghostty-org/ghostty/commit/9cea229b81eb0c2002d49cf86379bec99bed5020) libghostty: add a Vercel rewrite for Rust docs ([@trag1c](https://github.com/trag1c))
- [`4344d66`](https://github.com/ghostty-org/ghostty/commit/4344d66ff2b8c9d865bc648d5ae4f96abed3757a) libghostty: add a Vercel rewrite for Rust docs ([#15402](https://github.com/ghostty-org/ghostty/issues/15402)) ([@jcollie](https://github.com/jcollie))

## November 29, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/46299375885), [2](https://github.com/ghostty-org/ghostty/actions/runs/46292627723), [3](https://github.com/ghostty-org/ghostty/actions/runs/46291377528), [4](https://github.com/ghostty-org/ghostty/actions/runs/46281539313), [5](https://github.com/ghostty-org/ghostty/actions/runs/46256776853), [6](https://github.com/ghostty-org/ghostty/actions/runs/46252790093), [7](https://github.com/ghostty-org/ghostty/actions/runs/46219445431), [8](https://github.com/ghostty-org/ghostty/actions/runs/46216257356)  
Summary: 8 runs • 35 commits • 10 authors

### Changes

- [`6daabcf`](https://github.com/ghostty-org/ghostty/commit/6daabcf8635f11c731fca525c293c083ebed0731) fix(windows): add MSVC CRT linking for ghostty-vt shared builds ([@eunos-1128](https://github.com/eunos-1128))
- [`1739d58`](https://github.com/ghostty-org/ghostty/commit/1739d587264a1abda54aeee5da338b4a090ab5c9) Update comments on Windows DLL and CRT linking ([@eunos-1128](https://github.com/eunos-1128))
  ```text
  Clarified comments regarding Windows DLL requirements and CRT library linking.
  ```
- [`6767d9e`](https://github.com/ghostty-org/ghostty/commit/6767d9e9e1eecdc67986c90bb282229105ec31c4) Update library linking for MSVC in GhosttyLibVt.zig ([@eunos-1128](https://github.com/eunos-1128))
- [`08d8f58`](https://github.com/ghostty-org/ghostty/commit/08d8f58062397f99dce4b906231ec6852d25836b) fix(build): update WindowsSdk.find to 4-arg form in GhosttyLibVt.zig ([#1](https://github.com/ghostty-org/ghostty/issues/1)) ([@Copilot](https://github.com/apps/copilot-swe-agent))
- [`4733f8d`](https://github.com/ghostty-org/ghostty/commit/4733f8d28e97d970e7d3a5215b371eaa3079f8d6) fix: disable custom memset for MSVC CRT ([@eunos-1128](https://github.com/eunos-1128))
- [`d3d1667`](https://github.com/ghostty-org/ghostty/commit/d3d1667de2c5b35c3142938a458c3de980450913) fix(build): enhance Windows SDK detection and add MSVC target builds ([@eunos-1128](https://github.com/eunos-1128))
- [`8d3c3af`](https://github.com/ghostty-org/ghostty/commit/8d3c3af6e68fb98d51fb31aa198c06d23633b52e) build: share MSVC CRT linking and always use CRT memset ([@eunos-1128](https://github.com/eunos-1128))
  ```text
  The MSVC CRT linking logic (libvcruntime, the Windows SDK ucrt
  library path, and libucrt) was duplicated in GhosttyLibVt.zig and
  GhosttyLib.zig, and the two copies had drifted: libghostty silently
  ignored a missing SDK and fell back to x64 for unknown architectures,
  while libghostty-vt reported errors. Move the logic into a shared
  WindowsCrt.link helper that both call.
  
  The memset override was skipped for MSVC only when libc was linked,
  so builds without libc (e.g. -Dsimd=false) could still produce a
  duplicate memset symbol against libvcruntime. Skip the override for
  all MSVC targets instead of depending on link_libc.
  
  CI now runs test-lib-vt for x86_64-windows-msvc so that the DLL is
  actually loaded rather than only built, which replaces the separate
  build steps, including the no-SIMD one.
  ```
- [`5487674`](https://github.com/ghostty-org/ghostty/commit/54876746aa3665fabdc1b51feedf349946d58ebe) build: defer MSVC SDK errors and isolate DLL CRT libs ([@eunos-1128](https://github.com/eunos-1128))
  ```text
  Looking up the Windows SDK failed at configure time for every
  *-windows-msvc target, even for builds that never produce the DLL
  and don't need the SDK. WindowsCrt.link now attaches a failing step
  to the library instead, so the error only appears when the DLL is
  actually built.
  
  The CRT libraries added for the DLL were also set on the root module
  that the static library shares, so they leaked into the static
  library and its consumers, breaking example/c-vt-static on Windows.
  Build the MSVC DLL from its own unnamed set of modules so the extra
  link inputs stay on the shared library only.
  
  CI no longer runs test-lib-vt for the MSVC target, which never linked
  against the DLL. Instead, build and run example/c-vt-effects with
  -Dtarget=x86_64-windows-msvc. The example now forwards its target and
  optimize options to the ghostty dependency so the target applies to
  the DLL as well.
  ```
- [`28f8570`](https://github.com/ghostty-org/ghostty/commit/28f85706b7b26add72c854d6e0c2cbd238acff89) ci: test MSVC with the installed DLL and static example ([@eunos-1128](https://github.com/eunos-1128))
  ```text
  Finding ghostty-vt.dll by searching the Zig cache for the newest
  match can pick up the wrong DLL. Have the c-vt-effects example
  install the shared library itself with installArtifact so it ends up
  next to the executable, and drop the cache-searching steps.
  
  Restore running test-lib-vt with -Dtarget=x86_64-windows-msvc so the
  tests also run against the MSVC build. Also build c-vt-static with
  the MSVC target, which required the example to forward its target and
  optimize options to the ghostty dependency.
  ```
- [`c7877e7`](https://github.com/ghostty-org/ghostty/commit/c7877e72f7d32ee8e79ba89646e45630fb4cf837) Merge remote-tracking branch 'upstream/main' into bugfix/libghostty-vt-msvc-ucrt ([@eunos-1128](https://github.com/eunos-1128))
  ```text
  * upstream/main: (228 commits)
    deps: Update iTerm2 color schemes
    i18n: correctly collect translation context comments
    terminal: don't check PageList integrity mid-way through growing rows
    build: require Zig 0.17.1
    nix: update zig-overlay to Zig 0.17.1
    nix: update nixpkgs to get Zig 0.17.1
    font: list the face load errors that mean no font
    font: treat a fallback face that fails to load as no font
    font/discovery: skip fontconfig matches that have no file
    pkg/fontconfig: set the package version to 2.18.3
    terminal: unify Page and Screen clearCells
    terminal/kitty: skip the temp-dir rejection test under /tmp
    terminal: avoid the pin lookup on a carriage return
    terminal: clear a clone's padding rows to their page's width
    build(deps): bump peter-evans/create-pull-request from 8.1.2 to 8.1.3
    Update VOUCHED list (#15213)
    docs: fix prettier error in vt release notes
    Update VOUCHED list (#15209)
    Update VOUCHED list (#15208)
    libghostty: move tree to 1.0.2 dev
    ...
  
  # Conflicts:
  #	.github/workflows/test.yml
  #	build.zig
  #	src/quirks_memset.zig
  ```
- [`1d15433`](https://github.com/ghostty-org/ghostty/commit/1d15433c6fc0618f4410b4df4fcf5882a0301675) fix(windows): fix MSVC shared library CRT linking in libghostty-vt ([#13151](https://github.com/ghostty-org/ghostty/issues/13151)) ([@jcollie](https://github.com/jcollie))
  ```text
  ## Problem
  
  Building `libghostty-vt` as a shared library on Windows with MSVC failed
  or misbehaved in several ways:
  
  - The CRT linking logic was duplicated in `GhosttyLibVt.zig` and
  `GhosttyLib.zig`, and the two copies had drifted (one silently ignored a
  missing SDK, the other errored).
  - The custom `memset` override was only disabled for MSVC when libc was
  linked, so builds without libc (e.g. `-Dsimd=false`) could still hit a
  duplicate `memset` symbol against `libvcruntime`.
  - Looking up the Windows SDK failed at configure time for every
  `*-windows-msvc` target, even when the DLL isn't built and the SDK isn't
  needed.
  - The CRT libraries added for the DLL were set on a root module shared
  with the static library, so they leaked into it and its consumers
  (`example/c-vt-static` failed to link on Windows).
  - CI only built the MSVC target; it never linked against or loaded the
  resulting DLL.
  
  This blocks downstream projects such as `herdr`.
  
  ## Changes
  
  - Move the CRT linking (`libvcruntime`, `libucrt`, and the
  architecture-specific UCRT path from the Windows SDK) into a shared
  `WindowsCrt.link` helper used by both `GhosttyLibVt.zig` and
  `GhosttyLib.zig`.
  - If the SDK can't be found, fail when the DLL is built rather than when
  the build is configured.
  - Build the MSVC shared library from its own unnamed set of modules so
  the CRT link inputs don't leak into the static library.
  - Skip the custom `memset` override for all MSVC targets instead of
  depending on `link_libc`.
  - CI: run `zig build test-lib-vt -Dtarget=x86_64-windows-msvc`, and
  build/run `example/c-vt-effects` and build `example/c-vt-static` with
  `-Dtarget=x86_64-windows-msvc`. `c-vt-effects` now installs the DLL with
  `installArtifact` instead of searching the Zig cache, and both examples
  forward `target`/`optimize` to the ghostty dependency.
  
  ## Verification
  
  - `zig fmt` and Linux builds (`zig build -Demit-lib-vt`, both examples)
  pass; the MSVC configure step passes on Linux.
  - Pending: the Windows/MSVC CI jobs, which are the first to link and run
  against the DLL.
  
  ## Related
  
  Addresses the Windows/MSVC build issue encountered when packaging
  `herdr` for conda-forge:
  https://github.com/conda-forge/staged-recipes/pull/34029
  ```
- [`826598b`](https://github.com/ghostty-org/ghostty/commit/826598b381e304fe15474d363b9d78cf0021d347) renderer/opengl: fix buffer element count in initFill ([@Huge](https://github.com/Huge))
  ```text
  Buffer.len documents that it stores the number of elements of type T,
  not the size in bytes. In init(), sync(), and syncFromArrayLists(),
  self.len is consistently the element count, and byte sizes for OpenGL API
  calls are computed as self.len * @sizeOf(T).
  
  However, Buffer.initFill() was setting .len = data.len * @sizeOf(T).
  When @sizeOf(T) > 1, this stored the byte count instead of element count.
  While the only current caller (src/renderer/image.zig:150) uses initFill
  ephemerally for a single draw call without calling sync(), setting .len
  to byte count creates a latent inconsistency with the documented field
  contract and other Buffer methods.
  
  Set .len = data.len in initFill() to match Buffer.init() and the
  Metal implementation.
  ```
- [`c96dfdb`](https://github.com/ghostty-org/ghostty/commit/c96dfdbb5d3fd3c75219358448a8a34ec4f0cf0d) os: always release what the CF release thread is sent ([@jparise](https://github.com/jparise))
  ```text
  The CoreText shaper hands its objects to the CF release thread to be
  released, but two paths dropped them.
  
  After an abrupt exit, the thread kept draining its mailbox in a mode
  that threw messages away, so their objects stayed retained and their
  slices leaked. That drain mode was copied from termio's IO thread, where
  it keeps producers from blocking without acting on messages for a
  backend that may be broken. termio has since freed what discarded
  messages own (2f7fbadb0). Here, freeing them is all handling a message
  does, and it doesn't depend on the thread's state, so drain mode now
  handles messages normally.
  
  On shutdown, the stop callback ended the loop without draining it, so
  any batch sent after the last drain leaked the same way. deinit now
  releases whatever is still in the mailbox before destroying it.
  ```
- [`a289e59`](https://github.com/ghostty-org/ghostty/commit/a289e59ac7e8e26419729545393423219ab02686) renderer/opengl: fix buffer element count in initFill ([#14924](https://github.com/ghostty-org/ghostty/issues/14924)) ([@jcollie](https://github.com/jcollie))
  ````text
  ### Summary
  
  Fix an internal consistency issue in `src/renderer/opengl/buffer.zig`
  where `Buffer.initFill()` stored byte count instead of element count in
  `self.len`.
  
  ### Details
  
  In `Buffer(comptime T: type)`, the docstring for `len` specifies:
  ```zig
  /// Current allocated length of the data store.
  /// Note this is the number of `T`s, not the size in bytes.
  len: usize,
  ```
  
  Across the rest of `Buffer` (`init()`, `sync()`, and
  `syncFromArrayLists()`), `self.len` consistently tracks the number of
  elements of type `T`, and byte sizes passed to OpenGL API calls are
  calculated via `self.len * @sizeOf(T)`. The Metal equivalent in
  `src/renderer/metal/buffer.zig:62` also sets `.len = data.len`.
  
  In `src/renderer/opengl/buffer.zig:initFill()`, `.len` was set to
  `data.len * @sizeOf(T)`. The only current caller in the codebase
  (`src/renderer/image.zig:150`) uses `initFill` ephemerally for a single
  placement draw without calling `sync()`, so this does not trigger issues
  today. However, setting `.len` to the byte count creates a latent
  inconsistency with the documented field contract and the rest of
  `Buffer`.
  
  ### Verification
  
  - Formatted and verified with `zig fmt --check
  src/renderer/opengl/buffer.zig`.
  - Builds cleanly and existing test suite passes.
  
  AI disclosure: The code change and description were drafted with AI
  assistance and reviewed by me.
  ````
- [`fb07af1`](https://github.com/ghostty-org/ghostty/commit/fb07af147429e51840db5b46f44d1df8b2b25364) os: always release what the CF release thread is sent ([#15394](https://github.com/ghostty-org/ghostty/issues/15394)) ([@jcollie](https://github.com/jcollie))
  ```text
  The CoreText shaper hands its objects to the CF release thread to be
  released, but two paths dropped them.
  
  After an abrupt exit, the thread kept draining its mailbox in a mode
  that threw messages away, so their objects stayed retained and their
  slices leaked. That drain mode was copied from termio's IO thread, where
  it keeps producers from blocking without acting on messages for a
  backend that may be broken. termio has since freed what discarded
  messages own (2f7fbadb0). Here, freeing them is all handling a message
  does, and it doesn't depend on the thread's state, so drain mode now
  handles messages normally.
  
  On shutdown, the stop callback ended the loop without draining it, so
  any batch sent after the last drain leaked the same way. deinit now
  releases whatever is still in the mailbox before destroying it.
  ```
- [`bb9acb0`](https://github.com/ghostty-org/ghostty/commit/bb9acb0415c10dc97d778a49039f39cb9078c90e) pkg: build with PIC for all musl ABIs ([@jcollie](https://github.com/jcollie))
  ```text
  The PIC checks in freetype, glslang, spirv-cross and dcimgui matched
  only .musl, so other musl ABIs such as .musleabihf compiled these
  libraries without PIC, and their archives could not be linked into a
  shared library or a PIE. Use Abi.isMusl(), as simdutf now does.
  ```
- [`a6f2ff5`](https://github.com/ghostty-org/ghostty/commit/a6f2ff527841b4ac3cad23c4199fa5f71c0ddac3) cli: drop the remote command from the ssh terminfo install ([@jparise](https://github.com/jparise))
  ```text
  The terminfo install appended its script after all of the user's ssh
  arguments. When those included a remote command, as in `ssh host touch
  foo`, the remote ran the user's command an extra time with the install
  script as junk arguments. tic never ran, the host was never cached, and
  the same thing repeated on every connection.
  
  Pass only the arguments up to the remote command to the install
  connection. ssh accepts options both before and after the destination,
  and the command starts at the next non-option argument or after `--`,
  so this tracks the option letters that take a value to find where the
  command begins.
  
  Also pass -T after those arguments. A remote command often comes with
  -t, which the install connection would otherwise inherit. With -tt the
  remote tty never passes on the end of stdin, so tic waited forever and
  the session never started; a single -t printed a warning instead.
  ```
- [`adeeae6`](https://github.com/ghostty-org/ghostty/commit/adeeae621622eef37bd05ee0023f4310024840ac) cli: skip the ssh terminfo install without a remote terminal ([@jparise](https://github.com/jparise))
  ```text
  The terminfo install ran whenever +ssh connected, but TERM only matters
  when ssh opens a remote terminal. Without one the install was wasted at
  best: `ssh host uptime` made a second connection, possibly with another
  password or 2FA prompt. At worst it broke. With -N, or SessionType none
  in ssh_config, ssh never ran the install script and waited forever, so
  a tunnel hung before it came up. With -G, ssh printed its config and
  exited successfully, so the host was cached as installed without ever
  receiving the terminfo.
  
  Decide from ssh's own view of the session instead. The ssh -G output
  that already resolves the cache destination also reports sessiontype,
  requesttty, stdinnull, forkafterauthentication, and remotecommand,
  whether they come from flags, -o, or ssh_config. Configuration.parse()
  now reads those along with the destination, and opensTerminal() mirrors
  ssh's RequestTTY rules: force always allocates a terminal, -t needs a
  local one, and the default also needs no remote command, either in the
  args or from RemoteCommand. The few flags that keep ssh from opening a
  session at all (-G, -O, -Q, -V) don't show up in ssh -G output, so
  ConnectionArgs.parse() checks for those.
  
  The install connection also sets two options so it doesn't inherit the
  user's session setup. ClearAllForwardings=yes keeps it from briefly
  setting up the user's -L/-R/-D forwards, which could fail with "Address
  already in use" warnings. When ssh_config sets a RemoteCommand, which
  ssh refuses to combine with our install command, the install connection
  overrides it with RemoteCommand=none; hosts configured that way (e.g. to
  attach to tmux) never got the terminfo. The override is only passed when
  needed because OpenSSH before 7.6 rejects the option.
  ```
- [`a9769b6`](https://github.com/ghostty-org/ghostty/commit/a9769b6421e619f9f29d0d7ec31d153a4f2822be) cli: keep the ssh install's -T before a leading -- ([@jparise](https://github.com/jparise))
  ```text
  The terminfo install appends -T after the user's ssh options so that it
  overrides any -t. But when the user put `--` before the destination, as
  in `ssh -- host`, ssh reads no options after it, so -T became part of
  the remote command and the install failed on every connection.
  
  ConnectionArgs now records where such a `--` sits, and the install puts
  -T just before it. That's still after all of the user's options, so it
  still overrides -t.
  ```
- [`8232db6`](https://github.com/ghostty-org/ghostty/commit/8232db6ca93535219989ad54e1203a2a90a51a37) cli: skip the ssh terminfo install when stdin is null ([@jparise](https://github.com/jparise))
  ```text
  With -n or StdinNull in ssh_config, ssh can still open a remote
  terminal when RequestTTY is forced, as in `ssh -n -tt host`, so the
  install ran. But the install connection inherits the null stdin, so tic
  never received the terminfo, and the install failed with a warning on
  every connection to an uncached host.
  
  -o StdinNull=no would override the ssh_config setting but not the -n
  flag, and ssh -G reports both the same way, so skip the install whenever
  stdin is null. This happens after the cache lookup, so hosts that are
  already cached still get xterm-ghostty.
  ```
- [`f0aae1d`](https://github.com/ghostty-org/ghostty/commit/f0aae1dea1f074332b3d383f4606f6e12cc83198) cli: check the ssh terminfo cache before skipping the install ([@jparise](https://github.com/jparise))
  ```text
  The checks that skip the terminfo install (no remote terminal, null
  stdin) ran before the cache lookup, so they also decided TERM for hosts
  that were already cached. Sessions without a terminal got
  xterm-256color where they used to get xterm-ghostty, which matters when
  TERM still reaches something, e.g. through SendEnv TERM or a
  ProxyCommand.
  
  Look up the cache first, so cached hosts keep xterm-ghostty, and only
  apply the skips to uncached hosts. The cache messages in --verbose no
  longer say "will install", since a skip can still follow them.
  ```
- [`98db560`](https://github.com/ghostty-org/ghostty/commit/98db560a158a9b19ba24a86a7ca7dd267ee9cf01) pkg: build with PIC for all musl ABIs ([#15380](https://github.com/ghostty-org/ghostty/issues/15380)) ([@jcollie](https://github.com/jcollie))
  ```text
  The PIC checks in freetype, glslang, spirv-cross and dcimgui matched
  only .musl, so other musl ABIs such as .musleabihf compiled these
  libraries without PIC, and their archives could not be linked into a
  shared library or a PIE. Use Abi.isMusl(), as simdutf now does.
  
  AI disclosure: Claude Code assisted in the preparation of this PR.
  ```
- [`5a76d42`](https://github.com/ghostty-org/ghostty/commit/5a76d42bbd1e98858e969dc624b70bb730aaf06b) cli: improve remote +ssh terminfo install command ([#15136](https://github.com/ghostty-org/ghostty/issues/15136)) ([@jcollie](https://github.com/jcollie))
  ```text
  +ssh installs our terminfo over a short-lived remote command before
  starting the main session. That connection reused all of the user's ssh
  arguments and ran even when no remote terminal would open, which caused
  wasted connections, spurious warnings, incorrect cache entries, and
  hangs.
  
  We now:
  - Drop the remote command from the install. `ssh host cmd` used to run
  `cmd` again with the install script as part of its arguments. The
  terminfo install now gets only the connection options and destination,
  plus `-T` so a user's `-t`/`-tt` can't hang it.
  - Skip the install when there won't be a remote terminal, as determined
  by `ssh -G` (`sessiontype`, `requesttty`, `stdinnull`,
  `forkafterauthentication`, `remotecommand`). This fixes the `-N` /
  `SessionType none` tunnel hang and false caching with `-G`. The install
  also sets `ClearAllForwardings=yes` and `RemoteCommand=none` (when
  ssh_config has it).
  - Keep `-T` before a leading `--`, so `ssh -- host` installs.
  - Skip the install when stdin is null (`-n`, `StdinNull`), since the
  terminfo can't be sent without it.
  - Check the cache before skipping, so cached hosts keep `xterm-ghostty`.
  
  Tested against real sshd with bash, tcsh, and fish login shells.
  
  ---
  
  **AI Disclosure:** Agentic assistance (Opus 5.5) was very useful while
  iterating on these cases. In particularly, it orchestrated the full
  testing matrix across the various option combinations and an array of
  (Docker-based) test images.
  ```
- [`ee91a8e`](https://github.com/ghostty-org/ghostty/commit/ee91a8ea7413835d22030257cac19d9520dcaf6a) po/zh_CN: update ([@pluiedev](https://github.com/pluiedev))
- [`c1f3a15`](https://github.com/ghostty-org/ghostty/commit/c1f3a156af6df38f8cc4bc267ddfa9c619f46efd) po/zh_CN: update ([#15399](https://github.com/ghostty-org/ghostty/issues/15399)) ([@bo2themax](https://github.com/bo2themax))
- [`a67b71a`](https://github.com/ghostty-org/ghostty/commit/a67b71aed8481ac6cf8d8b3bedfe4d7c02ff0d0d) opengl: stop retrying DMABUF export after it fails ([@abhinavgautam01](https://github.com/abhinavgautam01))
  ```text
  When the renderer fails to export a DMABUF (e.g. Mesa under WSL), it
  fell back to CPU presentation but kept presentation health healthy, so
  every frame retried the export and logged a warning. Mark presentation
  health unhealthy after a failed export, mirroring how the GTK side
  handles a failed DMABUF import.
  ```
- [`0d43d59`](https://github.com/ghostty-org/ghostty/commit/0d43d591093121b80775a17db5986c411b7308a7) opengl: stop retrying DMABUF export after it fails ([#15358](https://github.com/ghostty-org/ghostty/issues/15358)) ([@pluiedev](https://github.com/pluiedev))
  ```text
  Fixes the issue reported in #15348
  
  When `exportDmabuf` fails, `OpenGL.present()` falls back to CPU
  presentation, but presentation health stays `.healthy`. so every frame
  retries the export (an extra blit + EGL image), fails again and logs
  `failed to export DMABUF, falling back to CPU presentation`. On
  WSL2/WSLg (Mesa llvmpipe, no `EGL_MESA_image_dma_buf_export`), the
  export can never succeed, so the warning is logged on every frame.
  
  The GTK side already handles the *import* failure case by reporting
  `.unhealthy` presentation health (`render_surface.zig`). This does the
  same for the *export* failure: in `Frame.complete`, if we asked for a
  DMABUF but got a CPU frame back, set presentation health to `.unhealthy`
  so later frames go straight to CPU presentation. i also tweaked the log
  message to say the fallback applies to this surface..
  
  Like the import path, this is sticky for the lifetime of the surface, so
  a one-off transient export failure would also disable DMABUF for that
  surface. Happy to change it to require several consecutive failures if
  that's preferred.
  
  ### Testing
  
  Ubuntu 26.04 on WSL2, Debug build, opening Ghostty, typing a few
  commands, resizing and closing:
  
  | | `failed to export DMABUF` warnings |
  |---|---|
  | `main` | 91 (short session), 275 (longer session) |
  | this branch | 1 |
  
  `zig fmt --check src/renderer` passes.
  
  ### AI disclosure
  
  I used Claude Code to help trace the presentation-health logic, draft
  the change and draft this description. i reproduced the issue and tested
  the fix myself and I've reviewed and understand the change...
  ```
- [`e86374c`](https://github.com/ghostty-org/ghostty/commit/e86374ce0dfb636ff0b59841129f8c552d821078) apprt/gtk: implement toggle_background_opacity action ([@vancluever](https://github.com/vancluever))
  ```text
  This adds GTK support for the toggle_background_opacity action.
  Incidentally, we already had everything we needed for this through the
  "background" class in the Window widget, and were already using it on
  fully opaque backgrounds (e.g., when "background-opacity" was 1 or
  higher).
  
  Tested with background image and quick terminal as well.
  ```
- [`6161561`](https://github.com/ghostty-org/ghostty/commit/61615615db7a6908a5e91d4eee14bce34f30bdf5) apprt/gtk: implement toggle_background_opacity action ([#15397](https://github.com/ghostty-org/ghostty/issues/15397)) ([@pluiedev](https://github.com/pluiedev))
  ```text
  Fixes #5047
  Supersedes #15375
  
  This adds GTK support for the `toggle_background_opacity` action.
  Incidentally, we already had everything we needed for this through the
  `background` class in the `Window` widget, and were already using it on
  fully opaque backgrounds (e.g., when `background-opacity` was 1 or
  higher).
  
  Tested with background image (note: not depicted in demo) and quick
  terminal as well.
  
  Demo attached:
  
  
  https://github.com/user-attachments/assets/2e911c36-4312-4afe-b0cd-480db39f5bab
  ```
- [`b234212`](https://github.com/ghostty-org/ghostty/commit/b234212a285e6708322d7afb32b01e4723d5c4d6) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
- [`67e367f`](https://github.com/ghostty-org/ghostty/commit/67e367f85da54d576cd6bdf28bf0b3c137259895) Update iTerm2 colorschemes ([#15395](https://github.com/ghostty-org/ghostty/issues/15395)) ([@jcollie](https://github.com/jcollie))
  ```text
  Upstream release:
  https://github.com/mbadolato/iTerm2-Color-Schemes/releases/tag/release-20261123-150633-c7fd7a8
  ```
- [`c83edf1`](https://github.com/ghostty-org/ghostty/commit/c83edf15b4db2509acbef503236dd5fbe17fb2a5) terminal/kitty: drag and drop drag source ([@jcollie](https://github.com/jcollie))
  ```text
  Programs could not start drags out of the terminal at all. They can now
  offer drags with pre-sent data, images, and data requested during the
  drag, which reach the embedder through a protocol-independent drag
  effect. Without one, drag offers are refused as before. As with drops,
  the protocol module maps its events to the drag effect's and native drag
  activity back to the protocol, so every embedder shares the mapping.
  
  kitty's clients send base64 streams without padding, which the shared
  streaming decoder rejected, so it gains an unpadded finish for drag
  streams to end with.
  ```
- [`f4150d5`](https://github.com/ghostty-org/ghostty/commit/f4150d54d254e2363123bb9c6d7f8ea377959a3a) terminal/kitty: limit buffered drag data across all MIME types ([@jcollie](https://github.com/jcollie))
  ```text
  The limit on drag data received after the drag started was checked for
  each MIME type on its own. An offer can list thousands of types, and
  the client may send data for any of them without being asked, as kitty
  allows, so the total held for the embedder had no bound. Keep a running
  count of the unread bytes across all of the drag's types and apply the
  limit to that.
  ```
- [`2886e02`](https://github.com/ghostty-org/ghostty/commit/2886e02817dbf699d4eb877c8af3c8dc1ada9de0) terminal/kitty: let the embedder set the drag memory limits ([@jcollie](https://github.com/jcollie))
  ```text
  The limits on a drag's pre-sent data, images, and buffered data were
  fixed at 64MB each, which is a lot for some embedders. Put them in a
  Limits struct the terminal holds and handleCommand applies to every
  command, defaulting to the current values. Exceeding a limit cancels
  the drag, since the protocol has no way to make the client wait, so an
  embedder lowering the buffered limit needs to take data promptly.
  ```
- [`bea8a51`](https://github.com/ghostty-org/ghostty/commit/bea8a51681a93ddd8e9e6364ed4729d715e88bd1) terminal/kitty: drag and drop drag source ([#15307](https://github.com/ghostty-org/ghostty/issues/15307)) ([@jcollie](https://github.com/jcollie))
  ```text
  Programs could not start drags out of the terminal at all. They can now
  offer drags with pre-sent data, images, and data requested during the
  drag, which reach the embedder through a protocol-independent drag
  effect. Without one, drag offers are refused as before. As with drops,
  the protocol module maps its events to the drag effect's and native drag
  activity back to the protocol, so every embedder shares the mapping.
  
  kitty's clients send base64 streams without padding, which the shared
  streaming decoder rejected, so it gains an unpadded finish for drag
  streams to end with.
  
  The plan for this PR series is as follows:
  
  1. ~~Get current drop support in the Zig libghostty-vt API pulling data
  lazily (this PR).
      a. convert existing drop support to lazily read.
  b. extract state that will be shared with drag support to a new shared
  file
  c. add a protocol-independent layer in case there's ever another DnD
  protocol~~ (#14536)
  2. Add drag support to the Zig libghostty-vt API. (this PR)
  3. Add support to the C libghostty-vt API for drag & drop (including a C
  example).
  4. Run kitten dnd in CI.
  5. Connect DnD into the apprt core.
  6. Add support for DnD in the GTK apprt.
  7. Add support for remote drops.
  8. Add support for remote drags.
  9. Wire the GTK apprt for remote drag & drop.
  
  Once 5 has been accomplished someone can add the macOS DnD support.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```

## November 28, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/46192690605), [2](https://github.com/ghostty-org/ghostty/actions/runs/46189854789), [3](https://github.com/ghostty-org/ghostty/actions/runs/46172636899), [4](https://github.com/ghostty-org/ghostty/actions/runs/46167766418), [5](https://github.com/ghostty-org/ghostty/actions/runs/46092530145)  
Summary: 5 runs • 16 commits • 4 authors

### Changes

- [`6927073`](https://github.com/ghostty-org/ghostty/commit/692707368e77f23c5baa49897cb1fd432aaf007c) datastruct: document that queue calls must share one Io ([@jparise](https://github.com/jparise))
  ```text
  BlockingQueue's push, pop and drain each take a std.Io, which they use
  to lock and wait on the queue's mutex and condition variable. That's an
  internal detail, so the caller might not consider it, and mixing Io
  implementations on one queue would mean locking and waiting on the same
  primitives.
  
  Every caller uses global.io() today, so this can't happen yet, but let's
  document the requirement on BlockingQueue so it stays that way.
  
  Storing the Io in the queue would enforce this, but that would diverge
  from std.Io's own primitives, which take an Io on every call, and
  require changing every caller to guard against a mismatch that can't
  currently occur.
  ```
- [`a69f456`](https://github.com/ghostty-org/ghostty/commit/a69f4562bcd594ff81bad5ea95c0e21dc26b67eb) datastruct: keep waiting in a forever push until there's room ([@jparise](https://github.com/jparise))
  ```text
  A push with the .forever timeout waited on the not-full condition once,
  then gave up and returned 0 if the queue was still full. A wakeup
  doesn't guarantee room: another producer can take the freed slot
  first. Most callers ignore the return value, so the message was
  silently lost, and any memory it owned leaked. The app mailbox, which
  every surface's threads push into, is the most exposed.
  
  Loop on the wait until there's room, so a forever push always succeeds.
  Timed pushes still return 0 if they wake to a full queue.
  ```
- [`59621b1`](https://github.com/ghostty-org/ghostty/commit/59621b15165ce39fb70cec6a3bfa991944c462db) datastruct: wake every waiting producer after a drain ([@jparise](https://github.com/jparise))
  ```text
  Draining a queue can free every slot, but it woke only one producer
  waiting for room. The rest stayed asleep until a later pop or drain
  woke them one at a time. Broadcast instead, so they can all fill the
  space that the drain freed. A pop still wakes one, since it frees only
  one slot.
  ```
- [`f842791`](https://github.com/ghostty-org/ghostty/commit/f842791021117b799a04ca88541340cbcb0558c1) app: identify surface messages by surface ID ([@jparise](https://github.com/jparise))
  ```text
  Surface messages carried a *Surface, and the app thread checked it with
  hasSurface before handling the message. A message can outlive its
  surface in the mailbox, and if a new surface was allocated at the same
  address in the meantime, the check passed and the stale message was
  delivered to the new surface. A stale close or child_exited would then
  close the new surface or mark its child as exited.
  
  Messages now carry the surface's existing unique ID, which was already
  used for IPC, and the app thread resolves it with findSurfaceByID. A
  message for a surface that has gone away no longer matches anything
  and is dropped. The surface mailbox reads the ID from its surface when
  pushing, which is safe because the ID is set once at init and only the
  surface's own threads push. GTK's present_surface now queues the ID it
  was given instead of looking up the surface first.
  ```
- [`80d273a`](https://github.com/ghostty-org/ghostty/commit/80d273a70f59a30ea70a659e28f4eac2fa9ca836) app: document that a new window's parent must be alive ([@jparise](https://github.com/jparise))
  ```text
  Message.NewWindow still identifies its parent surface by pointer. That's
  safe today because only direct calls to App.newWindow set it, while the
  surface is known to be alive. A queued message can outlive its surface,
  whose address can then be reused by a new one, so say that parent must
  only be set on direct calls.
  ```
- [`264e630`](https://github.com/ghostty-org/ghostty/commit/264e630c03763be99decbfcbee287c84beaea50e) datastruct: make blocking queue producers wait until there's room ([#15389](https://github.com/ghostty-org/ghostty/issues/15389)) ([@jcollie](https://github.com/jcollie))
  ```text
  A `.forever` push into a full `BlockingQueue` waited on the not-full
  condition once, then returned 0 if the queue was still full. A wakeup
  doesn't guarantee room: with several producers, another one can take
  the freed slot first. Most callers ignore the return value, so the
  message was silently dropped, and any memory it owned leaked. The app
  mailbox, which every surface's threads push into, is the most exposed.
  
  This loops on the wait until there's room, so a `.forever` push always
  succeeds. Time-limited pushes behave as before.
  
  It also makes a drain wake every waiting producer (`broadcast`) instead
  of just one, since a drain can free every slot. Before, the remaining
  producers stayed asleep until a later pop or drain.
  
  See #15388
  ```
- [`0a3174a`](https://github.com/ghostty-org/ghostty/commit/0a3174aff491a0e7d0b2796ea69fd4feb68fb1a6) datastruct: document that queue calls must share one Io ([#15385](https://github.com/ghostty-org/ghostty/issues/15385)) ([@jcollie](https://github.com/jcollie))
  ```text
  BlockingQueue's push, pop and drain each take a std.Io, which they use
  to lock and wait on the queue's mutex and condition variable. That's an
  internal detail, so the caller might not consider it, and mixing Io
  implementations on one queue would mean locking and waiting on the same
  primitives.
  
  Every caller uses global.io() today, so this can't happen yet, but let's
  document the requirement on BlockingQueue so it stays that way.
  
  Storing the Io in the queue would enforce this, but that would diverge
  from std.Io's own primitives, which take an Io on every call, and
  require changing every caller to guard against a mismatch that can't
  currently occur.
  ```
- [`c77492e`](https://github.com/ghostty-org/ghostty/commit/c77492eff9408d68041a2c5aab4e9152fde4b151) app: identify surface messages by surface ID ([#15390](https://github.com/ghostty-org/ghostty/issues/15390)) ([@jcollie](https://github.com/jcollie))
  ```text
  Surface messages carried a *Surface, and the app thread checked it with
  hasSurface before handling the message. A message can outlive its
  surface in the mailbox, and if a new surface was allocated at the same
  address in the meantime, the check passed and the stale message was
  delivered to the new surface. A stale close or child_exited would then
  close the new surface or mark its child as exited.
  
  Messages now carry the surface's existing unique ID, which was already
  used for IPC, and the app thread resolves it with findSurfaceByID. A
  message for a surface that has gone away no longer matches anything and
  is dropped. The surface mailbox reads the ID from its surface when
  pushing, which is safe because the ID is set once at init and only the
  surface's own threads push. GTK's present_surface now queues the ID it
  was given instead of looking up the surface first.
  ```
- [`dc62748`](https://github.com/ghostty-org/ghostty/commit/dc627484596c8338851cd64e5d44cf212c2700af) app: remove the unused close mailbox message ([@jparise](https://github.com/jparise))
  ```text
  App.Message.close asks the runtime to close a surface, but nothing has
  sent it since surfaces stopped using the app mailbox (678bd0de0). Its
  handler, App.closeSurface, had no other callers. The embedded runtime's
  ghostty_surface_free calls its own App.closeSurface.
  ```
- [`f6a8f0b`](https://github.com/ghostty-org/ghostty/commit/f6a8f0b7183fef504c1f9987387287f95718e1e8) apprt: free surface message payloads that are never handled ([@jparise](https://github.com/jparise))
  ```text
  Some surface messages own heap memory that is freed when they're
  handled: Kitty clipboard read and write requests, and large clipboard
  writes or pwd changes. When the app thread dropped a message because its
  surface had already closed, that memory was leaked. Messages still in
  the app mailbox at shutdown were also leaked for the same reason.
  
  Add apprt.surface.Message.deinit, matching termio.Message.deinit, to
  free whatever a message owns, and call it when dropping messages.
  ```
- [`860e1f4`](https://github.com/ghostty-org/ghostty/commit/860e1f4cc4dc6d08d8f96ae8eef86345c23dac0b) app: remove the unused close mailbox message ([#15387](https://github.com/ghostty-org/ghostty/issues/15387)) ([@jcollie](https://github.com/jcollie))
  ```text
  App.Message.close asks the runtime to close a surface, but nothing has
  sent it since surfaces stopped using the app mailbox (678bd0de0). Its
  handler, App.closeSurface, had no other callers. The embedded runtime's
  ghostty_surface_free calls its own App.closeSurface.
  ```
- [`0f886fe`](https://github.com/ghostty-org/ghostty/commit/0f886fe009cb0f3844148e3e3f074c9ae3b67f4e) apprt: free surface message payloads that are never handled ([#15388](https://github.com/ghostty-org/ghostty/issues/15388)) ([@jcollie](https://github.com/jcollie))
  ```text
  Some surface messages own heap memory that is freed when they're
  handled: Kitty clipboard read and write requests, and large clipboard
  writes or pwd changes. When the app thread dropped a message because its
  surface had already closed, that memory was leaked. Messages still in
  the app mailbox at shutdown were also leaked for the same reason.
  
  Add apprt.surface.Message.deinit, matching termio.Message.deinit, to
  free whatever a message owns, and call it when dropping messages.
  ```
- [`ef85c9c`](https://github.com/ghostty-org/ghostty/commit/ef85c9cad60caa9b4a9f14fc06868b969e2d74d8) Update VOUCHED list ([#15384](https://github.com/ghostty-org/ghostty/issues/15384)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15383#discussioncomment-19981835)
  from @jcollie.
  
  Vouch: @LordVersA
  ```
- [`25c129e`](https://github.com/ghostty-org/ghostty/commit/25c129efae686a0d48c11232f0fd0493fc9c8452) simdutf: build with PIC for all musl ABIs ([@goetzc](https://github.com/goetzc))
  ```text
  The PIC check matched only .musl, so ARM hard-float builds using
  .musleabihf compiled simdutf without PIC. The linker then rejected
  ARM relocations when linking the archive into shared libghostty-vt.
  ```
- [`efa4104`](https://github.com/ghostty-org/ghostty/commit/efa410449f547fad0d686b7fbddba7e44d43d93c) simdutf: build with PIC for all musl ABIs ([#15376](https://github.com/ghostty-org/ghostty/issues/15376)) ([@jcollie](https://github.com/jcollie))
  ```text
  The PIC check matched only .musl, so ARM hard-float builds using
  .musleabihf compiled simdutf without PIC. The linker then rejected ARM
  relocations when linking the archive into shared libghostty-vt.
  
  Test: verified with Zig 0.17.1 by cross-compiling simdutf in aarch64 for
  ARMv7 hard float and linking the entire archive into a shared library.
  ```
- [`c4b980b`](https://github.com/ghostty-org/ghostty/commit/c4b980bff796ec248a395241593779c5bfa08a29) Update VOUCHED list ([#15378](https://github.com/ghostty-org/ghostty/issues/15378)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by
  [comment](https://github.com/ghostty-org/ghostty/issues/15376#issuecomment-7231571433)
  from @mitchellh.
  
  Vouch: @goetzc
  ```

## November 27, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/46064826275)  
Summary: 1 runs • 5 commits • 3 authors

### Changes

- [`edf1235`](https://github.com/ghostty-org/ghostty/commit/edf1235fe05996671efb7d73e16ac6c3c4ca7c62) gtk: offload terminal render surfaces ([@tomups](https://github.com/tomups))
  ```text
  Wrap GhosttyRenderSurface in GtkGraphicsOffload to reduce fullscreen
  mouse and typing lag with background blur on Intel/Wayland. Preserve
  the render surface ID, focus properties, and signal handlers.
  ```
- [`cf61027`](https://github.com/ghostty-org/ghostty/commit/cf610274190de6f8373d829f87a9ec1208c7eaca) gtk: preserve transparency with graphics offload ([@tomups](https://github.com/tomups))
  ```text
  Enable the black offload background only for fully opaque terminals.
  Update it through the existing config-change handler so transparency
  changes take effect after a reload.
  ```
- [`e12540e`](https://github.com/ghostty-org/ghostty/commit/e12540ee25a744b684b31f8688a5d6e59e990854) build(deps): bump cachix/install-nix-action from 32.0.0 to 32.1.0 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [cachix/install-nix-action](https://github.com/cachix/install-nix-action) from 32.0.0 to 32.1.0.
  - [Release notes](https://github.com/cachix/install-nix-action/releases)
  - [Changelog](https://github.com/cachix/install-nix-action/blob/master/RELEASE.md)
  - [Commits](https://github.com/cachix/install-nix-action/compare/bb0495a1086c46893eee56f32fd192dfe4a15bb9...382a9ed9481c7c1f94f68b72ef105b3417c73877)
  
  ---
  updated-dependencies:
  - dependency-name: cachix/install-nix-action
    dependency-version: 32.1.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...
  ```
- [`ff7068f`](https://github.com/ghostty-org/ghostty/commit/ff7068f4eb7d6d93778327e3948a86b2a42c1197) gtk: use GraphicsOffload for background blur lag ([#15371](https://github.com/ghostty-org/ghostty/issues/15371)) ([@jcollie](https://github.com/jcollie))
  ````text
  I was getting mouse and typing lag while running Codex on Intel/Wayland.
  I have narrowed this down to background blur, even with a fully opaque
  background. The minimal config is:
  
  ```ini
  background-blur = 32
  ```
  
  Without blur, mouse movement and typing are smooth. Enabling blur again
  brings the lag back.
  
  My setup is CachyOS (Linux 7.3.5), MangoWM 0.18.6 on Wayland, Intel
  Raptor Lake integrated graphics with Mesa 26.3.1, GTK 4.24.1, and
  libadwaita 1.10.0. The screen is 2560×1600 at 240 Hz with 1.625×
  scaling. The laptop also has an RTX 4090 Laptop GPU but I'm using the
  iGPU for Ghostty.
  
  This patch wraps the terminal's render surface in `GtkGraphicsOffload`
  to improve responsiveness with blur enabled.
  
  Measured latency on my system went from around 105–133 ms to 62–70 ms
  with an opaque background, and the mouse stopped lagging.
  
  This has only been tested on my laptop, including the container and
  headless sessions. These checks passed:
  
  - Intel and NVIDIA on Wayland, plus X11 with software GL and Cairo:
  keyboard, mouse reporting, resize, tabs, splits, and search focus.
  - Transparency reloads and opaque background colors, including padding,
  matched the original rendering.
  - Headless Weston rendering at scales 1 and 2 with GL and Cairo.
  - Builds with GTK 4.18.6 and 4.24.1, all 121 selected GTK tests, and
  formatting checks.
  
  Codex with GPT6.2-Sol Extra High thinking wrote the patch and ran the
  checks, with my feedback.
  ````
- [`d552137`](https://github.com/ghostty-org/ghostty/commit/d5521378d8673e7cbce390d5cef5751076683676) build(deps): bump cachix/install-nix-action from 32.0.0 to 32.1.0 ([#15369](https://github.com/ghostty-org/ghostty/issues/15369)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [cachix/install-nix-action](https://github.com/cachix/install-nix-action)
  from 32.0.0 to 32.1.0.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/cachix/install-nix-action/releases">cachix/install-nix-action's
  releases</a>.</em></p>
  <blockquote>
  <h2>v32.1.0</h2>
  <h2>What's Changed</h2>
  <ul>
  <li>feat: add <code>install_sha256</code> to allow validating the
  installer's hash by <a
  href="https://github.com/Fumesover"><code>@​Fumesover</code></a> in <a
  href="https://redirect.github.com/cachix/install-nix-action/pull/287">cachix/install-nix-action#287</a>
  The action can now verify the SHA-256 hash of the installer before it
  runs it. This is already enabled for the default installer.
  When using a custom <code>install_url</code>, set
  <code>install_sha256</code> to the hash of that installer to have it
  verified. This step is optional, but recommended.</li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/cachix/install-nix-action/compare/v32.0.0...v32.1.0">https://github.com/cachix/install-nix-action/compare/v32.0.0...v32.1.0</a></p>
  </blockquote>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/382a9ed9481c7c1f94f68b72ef105b3417c73877"><code>382a9ed</code></a>
  refact: simplify the install_sha256 option handling</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/e19f2024ad696b1d492050eeccb646839d3f00c9"><code>e19f202</code></a>
  docs: reword comments and docs</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/73a9ecf65956d9fd71e10717a92f7c6060cb9b04"><code>73a9ecf</code></a>
  Merge pull request <a
  href="https://redirect.github.com/cachix/install-nix-action/issues/287">#287</a>
  from Fumesover/master</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/3affbe43c94284c01f1c04cd010dc56a5982b3e2"><code>3affbe4</code></a>
  docs: recommend install_sha256 and explain what it does</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/a7bc07bff241dda491476cd64104318d61552869"><code>a7bc07b</code></a>
  ci: test that a SHA-256 mismatch aborts the install</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/788d88a082f294f8a32334ef386308cd4458c784"><code>788d88a</code></a>
  install-nix: rename install_hash to install_sha256</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/1616c9a22c95a0a54ff91c98d2642eb8c13df1f5"><code>1616c9a</code></a>
  install-nix: make install_hash optional</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/f4c81564be6a9591afc5e4de78481282819419b2"><code>f4c8156</code></a>
  install-nix: validate installer's hash</li>
  <li>See full diff in <a
  href="https://github.com/cachix/install-nix-action/compare/bb0495a1086c46893eee56f32fd192dfe4a15bb9...382a9ed9481c7c1f94f68b72ef105b3417c73877">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=cachix/install-nix-action&package-manager=github_actions&previous-version=32.0.0&new-version=32.1.0)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
  Dependabot will resolve any conflicts with this PR as long as you don't
  alter it yourself. You can also trigger a rebase manually by commenting
  `@dependabot rebase`.
  
  [//]: # (dependabot-automerge-start)
  [//]: # (dependabot-automerge-end)
  
  ---
  
  <details>
  <summary>Dependabot commands and options</summary>
  <br />
  
  You can trigger Dependabot actions by commenting on this PR:
  - `@dependabot rebase` will rebase this PR
  - `@dependabot recreate` will recreate this PR, overwriting any edits
  that have been made to it
  - `@dependabot show <dependency name> ignore conditions` will show all
  of the ignore conditions of the specified dependency
  - `@dependabot ignore this major version` will close this PR and stop
  Dependabot creating any more for this major version (unless you reopen
  the PR or upgrade to it yourself)
  - `@dependabot ignore this minor version` will close this PR and stop
  Dependabot creating any more for this minor version (unless you reopen
  the PR or upgrade to it yourself)
  - `@dependabot ignore this dependency` will close this PR and stop
  Dependabot creating any more for this dependency (unless you reopen the
  PR or upgrade to it yourself)
  
  
  </details>
  ```

## November 26, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/45911520331), [2](https://github.com/ghostty-org/ghostty/actions/runs/45803745959), [3](https://github.com/ghostty-org/ghostty/actions/runs/45727229222)  
Summary: 3 runs • 6 commits • 4 authors

### Changes

- [`444ba97`](https://github.com/ghostty-org/ghostty/commit/444ba9781552bb9aa42cad8f91449c80e328eaf9) docs: update required blueprint-compiler version in HACKING.md ([@abhinavgautam01](https://github.com/abhinavgautam01))
  ```text
  The build has required blueprint-compiler 0.20.0 since 9573ecd03, but
  HACKING.md still said 0.16.0.
  ```
- [`c6bac30`](https://github.com/ghostty-org/ghostty/commit/c6bac303bb9fb98e55250060d32ba1fb30ab1fe2) docs: update required blueprint-compiler version in HACKING.md ([#15359](https://github.com/ghostty-org/ghostty/issues/15359)) ([@jcollie](https://github.com/jcollie))
  ```text
  I mentioned this in my vouch request #15349
  
  `HACKING.md` says building from a Git checkout needs
  `blueprint-compiler` 0.16.0 or newer, but the build has required 0.20.0
  since 9573ecd03 (`required_blueprint_version` in
  `src/apprt/gtk/build/blueprint.zig`).
  
  The build's error message points people to `HACKING.md`, so anyone
  following it with 0.16–0.19 still hits the "`blueprint-compiler` is the
  wrong version" error... i ran into this myself while building on Ubuntu
  26.04
  
  ### AI disclosure
  
  I used Claude Code to help confirm the mismatch and also verified it
  myself, while setting it up on WSL.
  ```
- [`19da8d4`](https://github.com/ghostty-org/ghostty/commit/19da8d4c75b0f37d3cf53c3718d4538049c3f214) Update VOUCHED list ([#15368](https://github.com/ghostty-org/ghostty/issues/15368)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15367#discussioncomment-19935758)
  from @pluiedev.
  
  Vouch: @tomups
  ```
- [`4ebafeb`](https://github.com/ghostty-org/ghostty/commit/4ebafeb70b3dde9de578040f90fa9d8c13dfa2d0) Update VOUCHED list ([#15362](https://github.com/ghostty-org/ghostty/issues/15362)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by
  [comment](https://github.com/ghostty-org/ghostty/issues/15360#issuecomment-7189692822)
  from @bo2themax.
  
  Vouch: @joariasl
  ```
- [`68bd03f`](https://github.com/ghostty-org/ghostty/commit/68bd03ffaf7be2c584d28780158c3a678d894e89) gtk: tidy tab color lifecycle ([@jcollie](https://github.com/jcollie))
  ```text
  Release the dialog's Tab reference in dispose rather than finalize.
  Cache the indicator texture on the Tab so it is rendered only when the
  color changes, not each time the tab is attached to a window.
  ```
- [`69023b8`](https://github.com/ghostty-org/ghostty/commit/69023b8169389ff57c9453b390691e543f5438e8) i18n: Added Dutch translation for tab colors ([#15341](https://github.com/ghostty-org/ghostty/issues/15341)) ([@mtak](https://github.com/mtak))
  ```text
  Added translations for new tab colors feature.
  ```

## November 25, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/45669916609), [2](https://github.com/ghostty-org/ghostty/actions/runs/45655415768), [3](https://github.com/ghostty-org/ghostty/actions/runs/45640498209), [4](https://github.com/ghostty-org/ghostty/actions/runs/45586322325), [5](https://github.com/ghostty-org/ghostty/actions/runs/45549462296)  
Summary: 5 runs • 19 commits • 6 authors

### Changes

- [`6be3e37`](https://github.com/ghostty-org/ghostty/commit/6be3e37f320be45865e575cd58133f7842283f5e) gtk: wait for the bell test's pipelines before dropping them ([@jcollie](https://github.com/jcollie))
  ```text
  GTK's GStreamer backend unrefs its source element on dispose without
  checking that it was created, which happens asynchronously. The test
  dropped each MediaFile within milliseconds, logging a g_object_unref
  critical. Wait until each stream is prepared or has failed first.
  ```
- [`b3f3248`](https://github.com/ghostty-org/ghostty/commit/b3f32483e02d724452249857b494584a83329f8e) gtk: wait for the bell test's pipelines before dropping them ([#15355](https://github.com/ghostty-org/ghostty/issues/15355)) ([@jcollie](https://github.com/jcollie))
  ```text
  GTK's GStreamer backend unrefs its source element on dispose without
  checking that it was created, which happens asynchronously. The test
  dropped each MediaFile within milliseconds, logging a g_object_unref
  critical. Wait until each stream is prepared or has failed first.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```
- [`107f448`](https://github.com/ghostty-org/ghostty/commit/107f44866c1af539f44f72a636c742fc1f604543) Update VOUCHED list ([#15356](https://github.com/ghostty-org/ghostty/issues/15356)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15349#discussioncomment-19897234)
  from @jcollie.
  
  Vouch: @abhinavgautam01
  ```
- [`ee01281`](https://github.com/ghostty-org/ghostty/commit/ee01281f1bb4d7dbe2af97c72f771fc21c04a844) i18n: add missing Polish translations ([@trag1c](https://github.com/trag1c))
- [`8fd700c`](https://github.com/ghostty-org/ghostty/commit/8fd700c872ba2e18bcf5760332d5c28a2f0c1fce) i18n: add missing Polish translations ([#15340](https://github.com/ghostty-org/ghostty/issues/15340)) ([@trag1c](https://github.com/trag1c))
- [`70cee58`](https://github.com/ghostty-org/ghostty/commit/70cee5810605052227608295f2b097322d20e49b) valgrind: suppress definite leaks from the fontconfig init thread ([@mitchellh](https://github.com/mitchellh))
  ```text
  This was from the new GTK tests we expose. These are out of control so
  we shuld suppress like our other fontconfig leaks.
  ```
- [`b445ef1`](https://github.com/ghostty-org/ghostty/commit/b445ef1967621c9bde7c053dea4215094ab3b4b0) terminal: HTML formatter only links allowlist of OSC 8 URI schemes ([@mitchellh](https://github.com/mitchellh))
  ```text
  The formatter now only writes the URI as the link target if it starts
  with `http://`, `https://`, `mailto:` or `file://`. Any other link
  keeps its text and its tag but points at `#`. This allowlist is based on
  a broad survey of tools like Go's `html/template`, `ansi2html`,
  `terminal-to-html` and others.
  
  Previously, the HTML formatter wrote the URI of an OSC 8 hyperlink
  into the `href` exactly as sent on the pty. A program could print
  
      printf '\033]8;;javascript:alert(1)\033\\click me\033]8;;\033\\'
  
  and the HTML for that screen had `<a href="javascript:alert(1)">`.
  Clicking that link in a browser runs the script in whatever origin the
  HTML was opened from.
  
  `file://` is allowed with any host so that links from programs like
  `ls --hyperlink` are kept, since those write `file://hostname/path`.
  The tradeoff is that on Windows a `file://` link that specifies a host is
  a network path, so following it connects to that host. Only Edge,
  though. Chrome and Firefox reject it.
  
  This also fixes non-ASCII URIs in HTML output. Each byte of the URI was
  written as its own character reference, so a URI with `café` in it
  pointed at `cafÃ©` instead. Bytes outside printable ASCII are now
  percent-encoded, which keeps the bytes the program sent whether or not
  they are valid UTF-8.
  ```
- [`c50ec0b`](https://github.com/ghostty-org/ghostty/commit/c50ec0bb5549bcca37d8ea6f078676fa99734ea8) terminal: HTML formatter only links allowlist of OSC 8 URI schemes ([#15347](https://github.com/ghostty-org/ghostty/issues/15347)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  The formatter now only writes the URI as the link target if it starts
  with `http://`, `https://`, `mailto:` or `file://`. Any other link keeps
  its text and its tag but points at `#`. This allowlist is based on a
  broad survey of tools like Go's `html/template`, `ansi2html`,
  `terminal-to-html` and others.
  
  Previously, the HTML formatter wrote the URI of an OSC 8 hyperlink into
  the `href` exactly as sent on the pty. A program could print
  
      printf '\033]8;;javascript:alert(1)\033\\click me\033]8;;\033\\'
  
  and the HTML for that screen had `<a href="javascript:alert(1)">`.
  Clicking that link in a browser runs the script in whatever origin the
  HTML was opened from.
  
  `file://` is allowed with any host so that links from programs like `ls
  --hyperlink` are kept, since those write `file://hostname/path`. The
  tradeoff is that on Windows a `file://` link that specifies a host is a
  network path, so following it connects to that host. Only Edge, though.
  Chrome and Firefox reject it.
  
  This also fixes non-ASCII URIs in HTML output. Each byte of the URI was
  written as its own character reference, so a URI with `café` in it
  pointed at `cafÃ©` instead. Bytes outside printable ASCII are now
  percent-encoded, which keeps the bytes the program sent whether or not
  they are valid UTF-8.
  
  **AI usage:** Opus for tests and Fable for adversarial validation.
  ```
- [`9fd1ebf`](https://github.com/ghostty-org/ghostty/commit/9fd1ebf21f04f81b0cc21ad28fcef91aa51b016f) gtk: skip display tests when GTK has no display ([@mitchellh](https://github.com/mitchellh))
- [`c97b4d0`](https://github.com/ghostty-org/ghostty/commit/c97b4d0b26f114a5e2e96e9f9c9788d7fc42a7bc) i18n: Latvian color names and other string translations ([@EriksRemess](https://github.com/EriksRemess))
- [`17e7851`](https://github.com/ghostty-org/ghostty/commit/17e7851f7b1a85a38eded59cc8a198bf8afc0808) fix(i18n/id_ID): update Bahasa Indonesia translation ([@clavinjune](https://github.com/clavinjune))
- [`b78ea4c`](https://github.com/ghostty-org/ghostty/commit/b78ea4c69bc3aac5fb30d8830b47a528999fcf6d) fix(i18n/id_ID): update Bahasa Indonesia translation ([#15335](https://github.com/ghostty-org/ghostty/issues/15335)) ([@trag1c](https://github.com/trag1c))
- [`57c8bb9`](https://github.com/ghostty-org/ghostty/commit/57c8bb9dbc97b416980d7c84483666a88245a5f7) i18n: Latvian color names and other string translations ([#15333](https://github.com/ghostty-org/ghostty/issues/15333)) ([@trag1c](https://github.com/trag1c))
  ```text
  Translated new tab color related strings in Latvian
  ```
- [`18c4192`](https://github.com/ghostty-org/ghostty/commit/18c4192f5238b0dd1b2cc9002f8d1e88c19f86fd) gtk: use adw.AccentColor directly for tab colors ([@jcollie](https://github.com/jcollie))
  ```text
  Replace the TabColor enum, a copy of adw.AccentColor plus `none`, with
  `?adw.AccentColor`. Move swatch drawing into tab_color_swatch.zig.
  
  The old tests never ran, since class.zig's refAllDecls doesn't reach
  class/. Replace them with a test of the dialog's choices and wire the
  dialog into the GTK test root.
  ```
- [`f9704a3`](https://github.com/ghostty-org/ghostty/commit/f9704a382d9e6752e760cece09ead0b49f31929b) gtk: run tests in tab.zig, gsettings.zig and media.zig ([@jcollie](https://github.com/jcollie))
  ```text
  Their tests were never collected, since those files are only reached
  through private imports. Import them from the GTK test blocks.
  
  That shows the bellMediaFile test could not pass: fromFilename needs the
  file to exist and GtkMediaFile needs GTK initialized. Create the files in
  a temporary directory, and skip when GTK cannot initialize.
  ```
- [`e6ad393`](https://github.com/ghostty-org/ghostty/commit/e6ad393d7917776914716b3fd474b96b67ae6e73) ci: download Zig from the community mirrors in the Debian build ([@jcollie](https://github.com/jcollie))
  ```text
  ziglang.org is slow enough at times to time out the Debian job. Add
  download-zig.sh, which tries the community mirrors in random order with
  ziglang.org last, skips slow ones, and verifies each download with
  minisign, checking that the signature names the requested file.
  ```
- [`5f1681c`](https://github.com/ghostty-org/ghostty/commit/5f1681c3b5d7d989817c002f663ec6765986ca03) ci: download Zig from the community mirrors in the Debian build ([#15345](https://github.com/ghostty-org/ghostty/issues/15345)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  ziglang.org is slow enough at times to time out the Debian job. Add
  download-zig.sh, which tries the community mirrors in random order with
  ziglang.org last, skips slow ones, and verifies each download with
  minisign, checking that the signature names the requested file.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```
- [`0b2a612`](https://github.com/ghostty-org/ghostty/commit/0b2a61201948f954e303a97c1fbc2453b17df8a7) gtk: run tests in tab.zig, gsettings.zig and media.zig ([#15344](https://github.com/ghostty-org/ghostty/issues/15344)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Their tests were never collected, since those files are only reached
  through private imports. Import them from the GTK test blocks.
  
  That shows the bellMediaFile test could not pass: fromFilename needs the
  file to exist and GtkMediaFile needs GTK initialized. Create the files
  in a temporary directory, and skip when GTK cannot initialize.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```
- [`10473f6`](https://github.com/ghostty-org/ghostty/commit/10473f62e2e5fc60e3098da9f28057e67b696135) gtk: use adw.AccentColor directly for tab colors ([#15343](https://github.com/ghostty-org/ghostty/issues/15343)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Replace the TabColor enum, a copy of adw.AccentColor plus `none`, with
  `?adw.AccentColor`. Move swatch drawing into tab_color_swatch.zig.
  
  The old tests never ran, since class.zig's refAllDecls doesn't reach
  class/. Replace them with a test of the dialog's choices and wire the
  dialog into the GTK test root.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```

