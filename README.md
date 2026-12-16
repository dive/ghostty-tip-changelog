> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 16, 2026 at 19:14 UTC.

## December 16, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/49853766838), [2](https://github.com/ghostty-org/ghostty/actions/runs/49717532716)  
Summary: 2 runs • 3 commits • 3 authors

### Changes

- [`86836ac`](https://github.com/ghostty-org/ghostty/commit/86836ac85f02af3443454f0731b176b1b73211bf) termio: don't pass an inherited OSC7577_TOKEN to child processes ([@mitchellh](https://github.com/mitchellh))
  ```text
  Terminals that support OSC 7577 (Program Resume) set a secret
  `OSC7577_TOKEN` for every program they start. Programs check for it to
  know if the terminal supports the protocol.
  
  Ghostty doesn't support this yet. But if you start Ghostty from a
  terminal that does, everything you run in Ghostty inherits the other
  terminal's token. Programs then think we support it and send reports
  that we ignore, and they also hold a secret that was meant for another
  terminal.
  
  We now remove it in the same place we already remove `VTE_VERSION`. If
  you set it yourself with the `env` config then it still gets through.
  
  Spec: https://www.superlogical.com/rex/docs/build/program-resume
  ```
- [`a483e24`](https://github.com/ghostty-org/ghostty/commit/a483e24348fc5d6210d77924f68bd55e33368454) nix: leave `vendor` out of libghostty's source ([@noib3](https://github.com/noib3))
  ```text
  It doesn't need the `vendor` directory, keeping it in causes `libghostty-vt.nix`
  to fail evaluation when building from the libghostty release tarball.
  ```
- [`5d1dc62`](https://github.com/ghostty-org/ghostty/commit/5d1dc626f6e6ca98cf6187042837c4c6ca1996f9) nix: leave `vendor` out of libghostty's source ([#15616](https://github.com/ghostty-org/ghostty/issues/15616)) ([@jcollie](https://github.com/jcollie))
  ```text
  It doesn't need the `vendor` directory, keeping it in causes
  `libghostty-vt.nix` to fail evaluation when building from the libghostty
  release tarball.
  
  AI-disclosure: didn't use AI.
  ```

## December 15, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/49570992978), [2](https://github.com/ghostty-org/ghostty/actions/runs/49563350273), [3](https://github.com/ghostty-org/ghostty/actions/runs/49537011148)  
Summary: 3 runs • 4 commits • 4 authors

### Changes

- [`5a4fa5e`](https://github.com/ghostty-org/ghostty/commit/5a4fa5eb335133a856d44c4929dfd7c8ca81cf0e) datastruct: recheck for room when a timed push times out ([@jcollie](https://github.com/jcollie))
  ```text
  A timed push that times out returned 0 straight away, even if the
  consumer had made room just as the deadline passed. Since #15600 the
  standard library's Condition.waitTimeout reports error.Timeout in that
  race and hands any pending signal to another waiter, so the push could
  fail with space available.
  
  Treat a timeout like any other wakeup and fall through to the existing
  full() recheck, so the push succeeds whenever there is room. Cancelation
  still fails the push, as before.
  ```
- [`a190e0b`](https://github.com/ghostty-org/ghostty/commit/a190e0b88d085b9539f598f3cc2463b50c9a5e56) macOS: allow dragging window by single-tab title label ([@SleepyChaos](https://github.com/SleepyChaos))
  ```text
  Fixes #15475
  
  In `TitlebarTabsTahoeTerminalWindow`, `ClickThroughHostingView` overrides
  `NSView.hitTest(_:)` to return `nil` so titlebar double-clicks pass
  through to zoom the window. However, AppKit derives window-drag blocking
  regions on `NSHostingView` from SwiftUI's hit-testing graph rather than
  `NSView.hitTest(_:)`, leaving the `TitleItem` text rect non-draggable
  when there is a single tab.
  
  Disable SwiftUI hit testing on `titleText` with `.allowsHitTesting(false)`
  so the window can be dragged from the title label, and add a UI test
  covering single-tab title dragging.
  
  AI disclosure: Used T3 Code (Gemini) to investigate the AppKit/SwiftUI
  drag-region behavior, draft the fix, and run the UI test. Reviewed and
  verified locally on macOS 27.2.1.
  ```
- [`1364e5a`](https://github.com/ghostty-org/ghostty/commit/1364e5a27cd97b0bec82147f0581876400cc2502) macOS: allow dragging window by single-tab title label ([#15610](https://github.com/ghostty-org/ghostty/issues/15610)) ([@bo2themax](https://github.com/bo2themax))
  ```text
  Fixes #15475
  
  In `TitlebarTabsTahoeTerminalWindow`, `ClickThroughHostingView`
  overrides `NSView.hitTest(_:)` to return `nil` so titlebar double-clicks
  pass through to zoom the window. However, AppKit derives window-drag
  blocking regions on `NSHostingView` from SwiftUI's hit-testing graph
  rather than `NSView.hitTest(_:)`, leaving the `TitleItem` text rect
  non-draggable when there is a single tab.
  
  Disable SwiftUI hit testing on `titleText` with
  `.allowsHitTesting(false)` so the window can be dragged from the title
  label, and add a UI test covering single-tab title dragging.
  
  AI disclosure: Used T3 Code (Gemini) to investigate the AppKit/SwiftUI
  drag-region behavior, draft the fix, and run the UI test. Reviewed and
  verified locally on macOS 27.2.1.
  ```
- [`75581f7`](https://github.com/ghostty-org/ghostty/commit/75581f7a83e2b852362215a8d4d5ada417cd3c1e) Update VOUCHED list ([#15609](https://github.com/ghostty-org/ghostty/issues/15609)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15607#discussioncomment-20421139)
  from @bo2themax.
  
  Vouch: @SleepyChaos
  ```

## December 14, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/49367117681), [2](https://github.com/ghostty-org/ghostty/actions/runs/49324205911), [3](https://github.com/ghostty-org/ghostty/actions/runs/49201116797)  
Summary: 3 runs • 4 commits • 3 authors

### Changes

- [`96286c2`](https://github.com/ghostty-org/ghostty/commit/96286c28786e0c75235ceac535c1f187b55cf8e2) datastruct: remove compat/thread and use std.Io.Condition.waitTimeout ([@JackDalberg](https://github.com/JackDalberg))
- [`c390e71`](https://github.com/ghostty-org/ghostty/commit/c390e717dcda5a6ea85895c5bb3de9b768de85f2) datastruct: remove compat/thread and use std.Io.Condition.waitTimeout ([#15600](https://github.com/ghostty-org/ghostty/issues/15600)) ([@jcollie](https://github.com/jcollie))
  ```text
  src/lib/compat/thread.zig was marked with a FIXME to remove when zig
  0.17 landed. Since minimum_zig_version = "0.17", we can now use
  std.Io.Condition.waitTimeout (which thread.zig was originally copied
  from) instead of the compatible version.
  ```
- [`ebb2320`](https://github.com/ghostty-org/ghostty/commit/ebb232093749521599599e4f9455b6cad84d7ac8) Update VOUCHED list ([#15599](https://github.com/ghostty-org/ghostty/issues/15599)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15598#discussioncomment-20393403)
  from @jcollie.
  
  Vouch: @JackDalberg
  ```
- [`3ffe84d`](https://github.com/ghostty-org/ghostty/commit/3ffe84dc137d70eb7dce7d5a22ed7a5e85f2e480) Update VOUCHED list ([#15595](https://github.com/ghostty-org/ghostty/issues/15595)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15594#discussioncomment-20378308)
  from @jcollie.
  
  Vouch: @jackfreem
  ```

## December 13, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/49050143598)  
Summary: 1 runs • 2 commits • 2 authors

### Changes

- [`01bbaa8`](https://github.com/ghostty-org/ghostty/commit/01bbaa8381de2f97a8f98a269ad3d384eae98e12) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
- [`a5ed303`](https://github.com/ghostty-org/ghostty/commit/a5ed303d0a067e11b839b9d63dc7e4dfe5123faf) Update iTerm2 colorschemes ([#15592](https://github.com/ghostty-org/ghostty/issues/15592)) ([@jcollie](https://github.com/jcollie))
  ```text
  Upstream release:
  https://github.com/mbadolato/iTerm2-Color-Schemes/releases/tag/release-20261207-150629-efd3818
  ```

## December 10, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/48647405286), [2](https://github.com/ghostty-org/ghostty/actions/runs/48637393845), [3](https://github.com/ghostty-org/ghostty/actions/runs/48632886912), [4](https://github.com/ghostty-org/ghostty/actions/runs/48622840315), [5](https://github.com/ghostty-org/ghostty/actions/runs/48598945707), [6](https://github.com/ghostty-org/ghostty/actions/runs/48582892764), [7](https://github.com/ghostty-org/ghostty/actions/runs/48580261718), [8](https://github.com/ghostty-org/ghostty/actions/runs/48474121682), [9](https://github.com/ghostty-org/ghostty/actions/runs/48472571834), [10](https://github.com/ghostty-org/ghostty/actions/runs/48443640644)  
Summary: 10 runs • 28 commits • 10 authors

### Changes

- [`90c6085`](https://github.com/ghostty-org/ghostty/commit/90c60853de95b1131cb560f443e429b22950bf1f) prep for libghostty dev branch ([@mitchellh](https://github.com/mitchellh))
- [`58deb5f`](https://github.com/ghostty-org/ghostty/commit/58deb5fb92503433c9da25047f9e7932b0ef1a2c) fix typos in libghostty-vt 1.1 release notes ([@mitchellh](https://github.com/mitchellh))
- [`d515910`](https://github.com/ghostty-org/ghostty/commit/d515910eef6e17209761d549d928d450f1e587f7) libghostty-vt v1.1.0 ([@mitchellh](https://github.com/mitchellh))
- [`eab9d18`](https://github.com/ghostty-org/ghostty/commit/eab9d18bcf61cf4899616fdc6ece62db7914f26d) input: add optional key event field for Win32 event metadata ([@mitchellh](https://github.com/mitchellh))
  ```text
  This is the follow up to the non-US layout fixes for win32-input-mode
  that achieves 100% accuracy across all keyboard layouts for win32
  encoding, but requires the caller to specify some win32 event metadata
  that they should generally have access to.
  
  Note it's OPTIONAL! Without specifying the metadata, we fall back to our
  prior heuristics. Across every keyboard layout shipped with Windows 11
  with every single key+mod combo possible (~24k per layout), our encoder
  still matches conhost 98% of the time. By specifying this optional
  metadata, callers get 100% accuracy.
  
  This is additive to the C API, so the ABI is safe.
  ```
- [`983d596`](https://github.com/ghostty-org/ghostty/commit/983d5961802d5f1cf35c7507ed3b363a60f31091) terminal: fix crash when cloneRow is used without managed mem space ([@mitchellh](https://github.com/mitchellh))
  ```text
  Supercedes #15003
  
  Printing a lot of hyperlinks and then inserting lines, deleting lines
  or doing some kinds of scrolling could crash the terminal in safe
  builds. Basically anything that uses `cloneRow` operations.
  
  For row clone operations which are used by many terminal ops, we now
  split the page when we are out of capacity and continue to do that until
  we can fit. If the data can't ever fit we gracefully degrade and drop
  the managed data.
  
  This only runs when a page is already full, so inserting lines,
  deleting lines and scrolling have zero performance changes. I ran
  benchmarks to verify that.
  ```
- [`61e61e0`](https://github.com/ghostty-org/ghostty/commit/61e61e0c3cedea6e07cbc2cfe21c4db899c11a25) libghostty-vt: Fix CMake module for when static library is not present ([@Conan-Kudo](https://github.com/Conan-Kudo))
  ```text
  Linux distributions typically split up the static link library from the
  main development files, and some even do not ship static link libraries
  at all. Adjust the CMake module configuration file to tolerate these
  scenarios.
  ```
- [`d7af338`](https://github.com/ghostty-org/ghostty/commit/d7af338540bb07c0210b815d47b49cdd1850226a) libghostty-vt: Fix CMake module for when static library is not present ([#15579](https://github.com/ghostty-org/ghostty/issues/15579)) ([@jcollie](https://github.com/jcollie))
  ```text
  Linux distributions typically split up the static link library from the
  main development files, and some even do not ship static link libraries
  at all. Adjust the CMake module configuration file to tolerate these
  scenarios.
  ```
- [`ba53121`](https://github.com/ghostty-org/ghostty/commit/ba53121d56e1672a658e58e6c47699e2403a1e10) input: fixes for win32 key records on non-US layouts ([@mitchellh](https://github.com/mitchellh))
  ```text
  The new win32-input-mode encoder was tested to match 100% of modifier
  and key combinations in a Windows VM but this was only done on a US layout.
  Some records (e.g. punctuation keys) gave the wrong vk code on on-US layouts
  and every key other than a letter/digit got the position on a US keyboard.
  
  Our encoder doesn't know the layout. We could pipe the layout through
  and make it the caller responsibility (e.g. call Win32 APIs), but thats
  a big lift. Its still what we'll probably do OPTIONALLY in the future.
  
  This change instead mapped through EVERY keyboard layout that ships with
  Windows and lowers our error rate from 187 to 145. This will always be
  the fallback in the future for callers who do not specify the layout
  themselves.
  
  I will follow up with plumbing the full layout through.
  ```
- [`498244d`](https://github.com/ghostty-org/ghostty/commit/498244d9464b2a51ca53c0e17c0b114f78216c00) Update VOUCHED list ([#15577](https://github.com/ghostty-org/ghostty/issues/15577)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15575#discussioncomment-20293826)
  from @jcollie.
  
  Vouch: @Conan-Kudo
  ```
- [`ee95250`](https://github.com/ghostty-org/ghostty/commit/ee9525019145117071f55b5efe7ab9d9e77d4199) terminal: clear every row of a wrapped line for redraw=last ([@teddytennant](https://github.com/teddytennant))
  ```text
  After a resize, readline redraws the line the cursor is on from its
  first row, which it finds by moving up the number of rows the line took
  at the old width. We blanked only the cursor's row, so when a command
  had wrapped, the rows above it reflowed on their own and the line no
  longer took the number of rows readline expected.
  
  Since #15199, narrowing by even one column leaves a stale copy of the
  command, and dragging the window edge leaves one per step. Widening a
  command of three or more rows can make bash redraw over the output above
  the prompt, which is older.
  
  A column reflow now blanks the whole line. Resizes that don't reflow are
  unchanged, and rows without a prompt mark are kept. Text a background
  job printed after the prompt has the mark and is cleared too, as it
  already is with redraw=true.
  ```
- [`89b48be`](https://github.com/ghostty-org/ghostty/commit/89b48bebd9eef854bb8946347cec297dcc325819) terminal: test a prompt ending a soft wrap without redraw ([@teddytennant](https://github.com/teddytennant))
- [`f042126`](https://github.com/ghostty-org/ghostty/commit/f042126a620e2e7eaa8fa89c289e8524f1191fc7) terminal: only unwrap above a prompt on 133;A ([@teddytennant](https://github.com/teddytennant))
  ```text
  Shells send 133;P at column 0 to repaint a row of their own wrapped
  prompt, so unwrapping there split it. Clearing the wrap also left a
  spacer head on an unwrapped row and tripped page integrity; use
  rowClearWrap, which handles that.
  ```
- [`2f1c682`](https://github.com/ghostty-org/ghostty/commit/2f1c682bc2443198540ddf5eca5e863b65489fb5) command: don't let the child inherit fds above stderr ([@jcollie](https://github.com/jcollie))
  ```text
  A spawned command got every file descriptor in our process that was
  opened without CLOEXEC. Ghostty's own fds all set it, but libraries
  don't always: with the NVIDIA driver under GTK on Wayland, each shell
  inherited the dma-buf fds that were open when it started, and kept
  the GPU memory behind them allocated long after Ghostty and the
  compositor had released it.
  
  Right before exec, mark every fd above stderr close-on-exec with
  close_range(CLOSE_RANGE_CLOEXEC), so exec drops them but they are still
  there if exec fails. Other platforms are unchanged.
  
  Fixes https://github.com/ghostty-org/ghostty/issues/15567
  ```
- [`da95e03`](https://github.com/ghostty-org/ghostty/commit/da95e03be70b629996a8cdc7fc9c3a9126354408) libghostty: restored snapshot keeps long graphemes on a full page ([@mitchellh](https://github.com/mitchellh))
  ```text
  Restoring a snapshot could lose a grapheme cluster with more than four
  codepoints after its base, such as a family emoji if the page was full
  and the managed memory was in the right (or wrong, i guess) shape.
  
  The decoder attached each cluster one codepoint at a time. A cluster
  that grows this way is copied to a larger allocation every four
  codepoints while the old one is still held, so it needs more free
  memory than the finished cluster uses. The page is sized for the
  finished clusters, so the last ones decoded could run out of room.
  
  The decoder now collects a cluster and attaches it with one allocation
  of its exact size, the same as a page clone does. A snapshot whose
  graphemes truly don't fit still drops the ones that don't, and the
  snapshot format is unchanged.
  ```
- [`cc975a4`](https://github.com/ghostty-org/ghostty/commit/cc975a401b1af070b400321447aad167b3a6104f) terminal: fix resize crash when a row doesn't fit in its new page ([@mitchellh](https://github.com/mitchellh))
  ```text
  If a row doesn't fit in the current page, we'd create a new page at the
  same capacity and put the row there. We assumed the row would always fit
  but there's actually scenarios it doesn't. And when it doesn't we'd crash:
  
      panic: unexpected copy row failure
  
  This is the same reason as #15463, just applied to more locations. We
  use a similar solution and continue to grow the page to fit the row.
  
  This is very unlikely in practice. It needs a page that is already
  full and a row with a lot of long multi-codepoint characters. I only
  reproduced it with a unit test.
  
  This code only runs when a page is already full, so a normal resize is
  no slower.
  ```
- [`c1d196f`](https://github.com/ghostty-org/ghostty/commit/c1d196f7805b1754149165cdcafdf3775695f209) libghostty: add trailing slash for Rust docs base rewrite ([@trag1c](https://github.com/trag1c))
- [`b295cbf`](https://github.com/ghostty-org/ghostty/commit/b295cbfc542ae088edd11fff25ad166b34f114eb) Add win32-input-mode key encoding ([@mitchellh](https://github.com/mitchellh))
  ```text
  This adds win32-input-mode encoding to the key encoder. When it is enabled,
  keys are encoded according to the win32 input mode spec:
  https://github.com/microsoft/terminal/blob/main/doc/specs/%234999%20-%20Improved%20keyboard%20handling%20in%20Conpty.md
  
  The encoding must be set by setting the
  `GHOSTTY_KEY_ENCODER_OPT_WIN32_INPUT` option. We never automatically
  turn it on (even with mode 9001 on) because that isn't safe to do:
  ConPTY unconditionally sets mode 9001, but programs can set
  ENABLE_VIRTUAL_TERMINAL_INPUT on the Windows console object to request
  raw (non-win32) input. But the terminal state alone can't know about this;
  it requires Win32 API calls on the console object! So setting this field
  is left to the caller.
  
  ## Compatibility
  
  **I believe this is the most comprehensive and correct implementation of
  win32 input mode across all terminals (except Windows Terminal
  itself).**
  
  I ran a differential analysis on every possible key press combination
  on a US layout keyboard on Windows 11 and recorded the encoded values across
  a variety of programs and this implementation is the only one that
  perfectly matches what Windows natively produces. This breaks from what
  Windows Termial itself does in some cases, but I think matching Windows
  the OS is more imortant.
  
  The specifics are noted below:
  
  - Ctrl+Pause is Break. Windows sends `VK_CANCEL` with scan code E0 46,
    and the console host only raises `CTRL_BREAK_EVENT` for `VK_CANCEL`.
    Windows Terminal and WezTerm send `VK_PAUSE`, so Ctrl+Pause never
    breaks anything there.
  - Every record carries the lock state and the side of each modifier,
    as a real keyboard's records do. WezTerm and xterm.js never set the
    lock bits, and Contour never sets the side bits.
  - Ctrl characters follow Windows's table. Contour uses the Kitty Ctrl
    table and xterm.js only handles letters, so both differ from Windows
    for digits, Enter, Backspace, Space and Ctrl+Shift.
  - A key released while Alt is held has no character, matching Windows.
    Windows Terminal, Contour, WezTerm, xterm.js repeat the press.
  - Shift with a keypad digit and Num Lock on is a navigation key, and
    Windows clears Shift in its record. Windows also wraps the key in a
    Shift release and press, which Windows Terminal, WezTerm and Contour
    pass on. We only send the key's own record.
  
  Two other cases popped up since our encoder is cross-platform. This
  means you can do win32 encoding from non win32 platforms. As such, the
  ther terminals don't handle this correctly but I think thats justified
  for them:
  
  - macOS never reports Num Lock and a Mac keypad always types digits.
    A keypad digit key that typed its digit reports Num Lock on.
    Otherwise we would send an Up arrow carrying an "8", but no key combination
    on Windows can ever produce this.
  - An Option key that types text, rather than acting as Alt (based on
    `macos-option-as-alt`), is reported as AltGr: right Alt with left
    Ctrl. A Windows program reads left Alt with a character as an Alt
    shortcut, so Option+A typing "å" would otherwise run PSReadLine's
    Alt+A binding instead of inserting "å".
  ```
- [`b485449`](https://github.com/ghostty-org/ghostty/commit/b485449e407dfbbb787d0cf993beffd7897bae75) libghostty: add trailing slash for Rust docs base rewrite ([#15550](https://github.com/ghostty-org/ghostty/issues/15550)) ([@jcollie](https://github.com/jcollie))
  ```text
  Third time's the charm; this time I actually deployed a preview instead
  of going blind so I'm a bit more confident here lol
  ```
- [`f468658`](https://github.com/ghostty-org/ghostty/commit/f4686582ee8bfa23fd081dec707eaf0bfda02da8) core: reset the mouse shape when a mouse event changes the mods ([@jcollie](https://github.com/jcollie))
  ```text
  A modifier key sets the mouse shape, such as the crosshair for
  rectangle select, but only a key event could set it back. When the
  release never reached us, the next mouse event quietly brought our mods
  up to date and left the crosshair behind for good. On macOS that
  happens when a global hotkey switches apps while Option is held, or
  when Option is released while a dead key is composing.
  
  A mouse event that changes the mods now sets the shape from them too.
  
  Fixes #12265
  ```
- [`5b21dd0`](https://github.com/ghostty-org/ghostty/commit/5b21dd02ef248b6ad8c063ca3ce90e660472cb44) terminal: report modifyOtherKeys state via XTQMODKEYS ([@aymanbagabas](https://github.com/aymanbagabas))
  ```text
  #13331
  
  Ghostty encodes ambiguous modified keys in the numeric form by default,
  but it did not answer queries for the active modifyOtherKeys mode.
  
  Support XTQMODKEYS through CSI ? 4 m and the DECRQSS form
  (DCS $ q > 4 m ST). Share the report payload between both query forms
  and the terminal handlers. Report mode 2 when enabled and mode 1
  otherwise, since Ghostty always provides mode 1 behavior. Ignore
  unsupported resources.
  
  Add tests for the parser, report payload, mode changes, and unsupported
  resources.
  ```
- [`9702d0f`](https://github.com/ghostty-org/ghostty/commit/9702d0f8b0d08c65069c0095be101b703c93923c) terminal: answer DECDSR printer, UDK, keyboard, locator, macro and session status ([@jcollie](https://github.com/jcollie))
  ```text
  esctest's DECDSR tests timed out waiting for replies to status requests
  Ghostty ignored. Each now gets the reply for hardware or a feature
  Ghostty doesn't have.
  ```
- [`83a98fa`](https://github.com/ghostty-org/ghostty/commit/83a98fa82ebac9cafc3b35fd690e9afb00b48803) terminal: grow bitmap memory when increaseCapacity's clone runs out ([@jcollie](https://github.com/jcollie))
  ```text
  increaseCapacity clones the page into one at least as large in every
  dimension and panicked if the clone failed, assuming it never could.
  But graphemes and hyperlink strings live in bitmap allocators, where an
  allocation can't span two bitmap words. The clone allocates them in row
  order, which can pack worse than the order the source page did, so a
  clone can run out of grapheme or string memory that the source page
  didn't. Growing any dimension, including a rehash at the same capacity,
  then crashed with "unexpected clone failure".
  
  On a failed clone, grow the dimension that ran out and clone again,
  returning OutOfSpace if it can't grow, which callers already handle.
  The growth math moves into grownCapacity so both paths share it.
  
  Fixes #15462
  ```
- [`ed86457`](https://github.com/ghostty-org/ghostty/commit/ed86457eca9f55fa61b11b844ec090e6f0e26378) libghostty-vt: expose the XTSHIFTESCAPE state ([@fornwall](https://github.com/fornwall))
  ```text
  XTSHIFTESCAPE (CSI > Ps s) controls whether mouse events with shift held
  are sent to the program, or shift bypasses mouse tracking, for example
  to select text.
  
  The terminal tracks this, but libghostty embedders couldn't read it.
  
  Add GHOSTTY_TERMINAL_DATA_MOUSE_SHIFT_CAPTURE. It returns
  GHOSTTY_NO_VALUE until the program sets it, so embedders can tell unset
  from an explicit 0 and apply their own default.
  ```
- [`45b9942`](https://github.com/ghostty-org/ghostty/commit/45b9942a498931ac9cb2bc638f1e0608fce4d6a6) libghostty-vt: add terminal data for modifyOtherKeys state 2 ([@mitchellh](https://github.com/mitchellh))
  ```text
  This adds `GHOSTTY_TERMINAL_DATA_MODIFY_OTHER_KEYS_STATE_2` so embedders
  can read whether the program in a terminal has turned on xterm's
  modifyOtherKeys state 2 (`CSI > 4 ; 2 m`).
  ```
- [`23d4f27`](https://github.com/ghostty-org/ghostty/commit/23d4f275e5a955e10d4ddbe8db5c6d9426de4be7) build(deps): bump cachix/cachix-action from 17 to 18 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [cachix/cachix-action](https://github.com/cachix/cachix-action) from 17 to 18.
  - [Release notes](https://github.com/cachix/cachix-action/releases)
  - [Changelog](https://github.com/cachix/cachix-action/blob/master/RELEASE.md)
  - [Commits](https://github.com/cachix/cachix-action/compare/v17...982fc1dcbd6f7b2fc2fffb14df5755bd482f4a1d)
  
  ---
  updated-dependencies:
  - dependency-name: cachix/cachix-action
    dependency-version: '18'
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...
  ```
- [`6127d17`](https://github.com/ghostty-org/ghostty/commit/6127d17b66326121c03a3b77d7dd8e67ce952a4f) terminal: resize without reflow no longer loops when a row fails to copy ([@mitchellh](https://github.com/mitchellh))
  ```text
  Growing the column count without reflow copies each row into new, wider
  pages. If the first row going into a new page failed to copy, the page
  was inserted empty and the loop tried the same row again in another new
  page, forever.
  
  This would lead to an infinite loop in release builds that just consumed
  memory until the system killed the process, or the system died.
  
  The comment said the copy shouldn't be able to fail, but it can
  for the same reason as #15463, which is how I found it.
  
  When a new page can't take even one row, we now grow the capacity that
  ran out and try again, the same as increaseCapacity does. A page that
  took at least one row is still cut short and the failed row goes first
  into the next page.
  ```
- [`9663185`](https://github.com/ghostty-org/ghostty/commit/966318548b9442eed2073c5cb3c3bf20e0f11c34) terminal: fix out-of-bounds read in large bitmap allocations ([@mitchellh](https://github.com/mitchellh))
  ```text
  Allocations over 64 chunks search for a span that starts in the free
  top bits of one bitmap and continues into the bitmaps after it. The
  search only checked that it was still inside the bitmaps while more
  than 64 chunks remained. If the span reached the end of the bitmaps
  with 1 to 64 chunks still needed, it read one bitmap past the end.
  
  In a safe build that is a panic:
  
      panic: index out of bounds: index 1, len 1
  
  Terminal input can't trigger this today since our OSC parser limits to
  2048 bytes, which is just lucky. But it can now be triggered via
  libghostty-vt via direct terminal manipulation or a manipulated snapshot.
  
  This only runs for allocations over 64 chunks, so it costs nothing on
  the fast paths terminal input uses.
  
  Found while reviewing #15463.
  ```
- [`50930a4`](https://github.com/ghostty-org/ghostty/commit/50930a4f24ed6a565dd3174491a4d841b08dba03) Revert "ci: run libghostty-vt tests on macOS 14" ([@Uzaaft](https://github.com/Uzaaft))
  ```text
  This reverts commit 64262d53321d2b0924676939598b3862c92fbd2e.
  ```

