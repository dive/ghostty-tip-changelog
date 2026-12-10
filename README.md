> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 10, 2026 at 17:37 UTC.

## December 10, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/48598945707), [2](https://github.com/ghostty-org/ghostty/actions/runs/48582892764), [3](https://github.com/ghostty-org/ghostty/actions/runs/48580261718), [4](https://github.com/ghostty-org/ghostty/actions/runs/48474121682), [5](https://github.com/ghostty-org/ghostty/actions/runs/48472571834), [6](https://github.com/ghostty-org/ghostty/actions/runs/48443640644)  
Summary: 6 runs • 23 commits • 10 authors

### Changes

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

## December 9, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/48368609180), [2](https://github.com/ghostty-org/ghostty/actions/runs/48283888130), [3](https://github.com/ghostty-org/ghostty/actions/runs/48279819878), [4](https://github.com/ghostty-org/ghostty/actions/runs/48235428240)  
Summary: 4 runs • 10 commits • 6 authors

### Changes

- [`681c1ba`](https://github.com/ghostty-org/ghostty/commit/681c1baa4670fa60583eb82a1f931c9bd23746b3) core: keep the scroll remainder past a whole cell ([@jcollie](https://github.com/jcollie))
  ```text
  Once accumulated scroll passed a cell, the pending remainder was set
  to poff - (poff / cell_size) * cell_size, which is always zero, so the
  fraction of a cell past the last whole one was dropped. The comment
  says it saves the remainder; it never did. Slow fractional scrolling
  lost up to a cell each time it crossed one.
  
  Both axes now go through ScrollAmount.accumulate, which keeps the
  remainder after rounding towards zero.
  ```
- [`2be7d47`](https://github.com/ghostty-org/ghostty/commit/2be7d4706e1f97d91819546209f3ab9481c37b4e) libghostty-vt: check the aarch64-macos ABI from any host ([@jcollie](https://github.com/jcollie))
  ```text
  The ABI tool reads the cross-compiled library rather than running it,
  so `zig build update-lib-vt-abi -Dtarget=aarch64-macos` works from
  Linux and records the same manifest. The docs said it needed a Mac.
  
  The check for that target still failed from Linux: the dylib Zig links
  there exports _mh_dylib_header and __dso_handle, which aren't in
  symbols.txt. Those are the linker's own symbols, not ABI, so
  machoExports skips them, as wasm_runtime_exports covers the
  WebAssembly linker's.
  ```
- [`0283f03`](https://github.com/ghostty-org/ghostty/commit/0283f0337b0aaf1eb6ebadd85a9bf9b2e2484f49) build: lower libghostty-vt's macOS deployment target to 11.0 ([@Uzaaft](https://github.com/Uzaaft))
  ```text
  libghostty-vt used the app's macOS deployment target (13.0). It
  doesn't need the newer macOS APIs the app uses, so it now has its
  own minimum of 11.0, the oldest macOS that libc++ supports since
  LLVM 22. The app stays at 13.0.
  
  genericMacOSTarget now takes the minimum OS version from its caller.
  Previously it always applied the app's minimum, which also replaced
  any version given in -Dtarget when building on macOS. A version in
  -Dtarget is now kept, and a target without one gets the default for
  the build.
  
  Change-Id: Ia05b5658c7094870f724e5b7531423316a6a6964
  ```
- [`2149eeb`](https://github.com/ghostty-org/ghostty/commit/2149eeba6f69d12b0e8960f79f02778eb8905f61) doc: list macOS 11 to 13 as libghostty-vt tier 2 platforms ([@Uzaaft](https://github.com/Uzaaft))
  ```text
  Change-Id: I22a49e328f8d4fcbd70f2a424951737d6a6a6964
  ```
- [`64262d5`](https://github.com/ghostty-org/ghostty/commit/64262d53321d2b0924676939598b3862c92fbd2e) ci: run libghostty-vt tests on macOS 14 ([@Uzaaft](https://github.com/Uzaaft))
  ```text
  The libghostty-vt tests only ran on Linux. On macOS, CI built the
  library and checked the dylib and ABI, and the app's test suite ran on
  the golden runner, which is on a current macOS release.
  
  This adds a job on a macOS 14 runner, the oldest macOS we can run in
  CI, that runs test-lib-vt with -Demit-lib-vt. The tests are then built
  for the library's macOS 11 minimum and run on macOS 14, which is the
  oldest release we list as tested.
  
  Change-Id: I78522f4d20a20478e174b2dc901e24026a6a6964
  ```
- [`934b754`](https://github.com/ghostty-org/ghostty/commit/934b754d767a176d7f214452000febe306ca9d29) macOS: keep tab order in sync when undoing a closed tab ([@3x-haust](https://github.com/3x-haust))
  ```text
  Undoing a closed tab calls showWindow before re-inserting the window at
  its old index. The new window still has tabbingMode = .preferred at that
  point, so AppKit already adds it to the tab group. Adding it again with
  addTabbedWindow leaves tabbedWindows out of sync with the visual tab
  order: goto_tab labels are shuffled and double-click rename edits the
  title of a different tab.
  
  Remove the window from the auto-joined group first, like newTab does.
  ```
- [`e1435a3`](https://github.com/ghostty-org/ghostty/commit/e1435a3e1d80f13f0d6c9a17167d8df2e8d1510c) macOS: keep tab order in sync when undoing a closed tab ([#15448](https://github.com/ghostty-org/ghostty/issues/15448)) ([@bo2themax](https://github.com/bo2themax))
  ```text
  Fixes #15445
  
  Undoing a closed tab calls `showWindow` before re-inserting the window
  at its old index. The new window still has `tabbingMode = .preferred` at
  that point, so AppKit has already added it to the tab group. Adding it
  again with `addTabbedWindow` leaves `tabbedWindows` out of sync with the
  visual tab order: the `goto_tab` labels get shuffled and double-click
  rename edits the title of a different tab.
  
  This removes the window from the auto-joined group first, the same way
  `newTab` already does.
  
  ### Testing
  
  Built a Debug app and, with 5 tabs, closed tab 1, 3, 4 and 5 and undid
  each. Compared `tabbedWindows` order against the visual tab button order
  (temporary logging, not included):
  
  - Before: closing tab 4 → model `T1 T2 T3 T4' T5`, visual `T1 T2 T3 T5
  T4'`, labels ⌘1 ⌘2 ⌘3 ⌘5 ⌘4
  - After: the restored tab goes back to its original position and both
  orders match in every case
  
  ### AI disclosure
  
  I used Claude Code to find the cause, write the fix and run the tests
  above. I reviewed the change and checked the behavior myself.
  
  🤖 Generated with [Claude Code](https://claude.com/claude-code)
  ```
- [`377563e`](https://github.com/ghostty-org/ghostty/commit/377563eac5209a27a89f1523d75714e789b62826) gtk: take both scroll axes in one controller ([@jcollie](https://github.com/jcollie))
  ```text
  Each axis had its own EventControllerScroll, and the horizontal one
  runs first. Since #12659 it forwards wheel scrolls to the terminal and
  claims the event, so a scroll with any sideways movement never reached
  the vertical handler. A tablet pen panning with xf86-input-wacom
  almost always has some, and so barely scrolled at all.
  
  One controller now gets both axes and handles each of them.
  
  https://github.com/ghostty-org/ghostty/discussions/15527
  ```
- [`cdd2e0c`](https://github.com/ghostty-org/ghostty/commit/cdd2e0c64083be2172145ee63acfa9d84fc8b670) gtk: take both scroll axes in one controller ([#15543](https://github.com/ghostty-org/ghostty/issues/15543)) ([@pluiedev](https://github.com/pluiedev))
  ```text
  Each axis had its own EventControllerScroll, and the horizontal one runs
  first. Since #12659 it forwards wheel scrolls to the terminal and claims
  the event, so a scroll with any sideways movement never reached the
  vertical handler. A tablet pen panning with xf86-input-wacom almost
  always has some, and so barely scrolled at all.
  
  One controller now gets both axes and handles each of them.
  
  https://github.com/ghostty-org/ghostty/discussions/15527
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```
- [`57f843b`](https://github.com/ghostty-org/ghostty/commit/57f843b352563043c9bce45a9c44b12c59f4d902) terminal: add mode 9001 (win32-input-mode) to the mode table ([@mitchellh](https://github.com/mitchellh))
  ```text
  This adds mode 9001 awareness to the mode table so that setting, DECRQM,
  etc. all work, but this doesn't add a win32 input encoder yet (coming
  soon) and Ghostty GUI remains unaware of mode 9001 since it doesn't run
  on Windows.
  
  A console host on Windows (conhost or OpenConsole) that understands
  win32-input-mode writes `CSI ? 9001 h` when it starts and `CSI ? 9001 l`
  when it exits.
  
  Spec: https://github.com/microsoft/terminal/blob/main/doc/specs/%234999%20-%20Improved%20keyboard%20handling%20in%20Conpty.md
  ```

## December 8, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/48145766049), [2](https://github.com/ghostty-org/ghostty/actions/runs/48143329643)  
Summary: 2 runs • 13 commits • 3 authors

### Changes

- [`44a635d`](https://github.com/ghostty-org/ghostty/commit/44a635d82847e5f815eee9fe018d983cda3d2647) macOS: refactor UpdatePill to a generic one ([@bo2themax](https://github.com/bo2themax))
  ```text
  Other features can then post a pill with the same style.
  ```
- [`67dd25c`](https://github.com/ghostty-org/ghostty/commit/67dd25c5bda51d95b5e8039d2ee332d8b580cc55) macOS: refactor UpdatePill to a generic one ([#15510](https://github.com/ghostty-org/ghostty/issues/15510)) ([@bo2themax](https://github.com/bo2themax))
- [`4f4bf18`](https://github.com/ghostty-org/ghostty/commit/4f4bf181720873a2cfb8a0ff2b46732d942afcea) ci: build the Debian Docker image with Zig 0.17.1 ([@jcollie](https://github.com/jcollie))
  ```text
  The Debian test build took its Zig version from minimum_zig_version in
  build.zig.zon, so it built with 0.17.0 while every other Linux build
  (Nix, Snap and Flatpak) uses 0.17.1. That made it the only CI job
  exercising 0.17.0, and it has been seen crashing inside `zig build`
  with a general protection exception.
  
  minimum_zig_version is the oldest Zig that can build Ghostty, not the
  one we build with, so pin the version in the Dockerfile instead, as the
  Snap and Flatpak builds already do. Without the version lookup the
  early COPY of build.zig and build.zig.zon is no longer needed, and
  dropping it keeps the Zig download layer cached when those files
  change.
  ```
- [`d5f983e`](https://github.com/ghostty-org/ghostty/commit/d5f983e2e0d0fc36bad67cf26262319b4749dbfc) build: make the aro dependency eager ([@jcollie](https://github.com/jcollie))
  ```text
  Ghostty lists aro as a lazy dependency so that it is fetched from
  deps.files.ghostty.org. translate_c's own build.zig.zon asks for the
  same package eagerly, from git+https://codeberg.org/ziglang/arocc. When
  Zig 0.17 has a lazy entry for a package that something else then needs
  eagerly, it replaces the entry with a fetch from the eager request's
  URL, so aro was always being fetched from Codeberg rather than from
  our mirror.
  
  If that fetch fails, Zig does not report it: the replacement fetch is
  not in the list errors are collected from, its package_root is left
  undefined, and the build runner crashes with a general protection
  exception in createDependenciesSource when it prints it. That is what
  the Debian Docker build has been doing while Codeberg is unreachable.
  
  Keeping the entry eager means there is nothing to promote, and aro
  comes from deps.files.ghostty.org like every other dependency.
  ```
- [`fe820a1`](https://github.com/ghostty-org/ghostty/commit/fe820a13a137898201dbe4ba4432f6de63ddeb1c) build: use the system font, png and zlib libraries with the GTK runtime ([@jcollie](https://github.com/jcollie))
  ```text
  GTK's own libraries load the system freetype, harfbuzz, fontconfig,
  zlib and libpng; Pango alone uses the first three. Without system
  package mode or the matching -fsys flags, Ghostty also statically linked
  its own copies, so the process had two of each. The executable exports
  the functions of its copies that the system libraries reference (518
  from harfbuzz, 57 from freetype, 28 from fontconfig and several from
  zlib in a default `zig build`), so those calls from the system libraries
  went to Ghostty's copies and their other calls to the system ones, with
  objects and global state passed between the two. For example, Pango
  created and substituted patterns with Ghostty's fontconfig and used the
  system one elsewhere, and each copy loaded its own default
  configuration.
  
  With the GTK runtime, default these libraries to the system ones and
  fail the build with an explanation if one is disabled with -fno-sys:
  harfbuzz and fontconfig when the font backend uses them, and freetype,
  zlib and libpng always. Nothing in a GTK build uses the bundled libpng
  once freetype comes from the system, so it is no longer built. Other
  runtimes, and macOS, keep their current defaults.
  ```
- [`ec818a5`](https://github.com/ghostty-org/ghostty/commit/ec818a5e8b01743a88f7bf5319b77aec1ef06a6f) pkg/harfbuzz: support system HarfBuzz older than 11.0.0 ([@jcollie](https://github.com/jcollie))
  ```text
  ClusterLevel listed HB_BUFFER_CLUSTER_LEVEL_GRAPHEMES, which HarfBuzz
  added in 11.0.0, so building with -fsys=harfbuzz against an older
  HarfBuzz, such as Debian 13's 10.2.0, failed to compile. Nothing uses
  that level (the shaper uses `characters`), so drop it.
  ```
- [`71bc357`](https://github.com/ghostty-org/ghostty/commit/71bc3577955b1cfc7348df983719f6891bb0460c) font: share fontconfig's default configuration instead of loading another ([@jcollie](https://github.com/jcollie))
  ```text
  Fontconfig.init called FcInit, which loads fontconfig's default
  configuration, and then FcInitLoadConfigAndFonts, which loads a second,
  private one that discovery actually used. Each load parses every config
  file and reads every font cache, so `ghostty +list-fonts` loaded the
  configuration twice. In the GUI, GTK's text rendering (through Pango)
  uses the default configuration too, so Ghostty's private one was always
  a second copy.
  
  Take a reference to the default configuration with FcConfigReference
  instead, which loads it if nothing has yet. With fontconfig linked as a
  system library this loads the configuration once for both
  `+list-fonts` and the GUI, where it was loaded twice before.
  ```
- [`07cce4b`](https://github.com/ghostty-org/ghostty/commit/07cce4bb54b7b365ad0f3f608605d9b8caac3920) font: fail discovery init when fontconfig can't load its configuration ([@jcollie](https://github.com/jcollie))
  ```text
  FcConfigReference(NULL) returns NULL if the default configuration
  can't be loaded, and referenceCurrentConfig cast that straight to a
  *Config, so a failed load became a null pointer that discovery used
  later. Return error.FontconfigFailed instead.
  
  Fontconfig.init now returns an error union, and callers reach it
  through the generic Discover type, so CoreText.init and Windows.init
  return one too, with an empty error set, and every caller uses try.
  ```
- [`288f8ce`](https://github.com/ghostty-org/ghostty/commit/288f8ce5b1d5c27c5a2fa2d50caf0c1c71f93323) terminal/kitty: test a zlib image that inflates past the deflate window ([@jcollie](https://github.com/jcollie))
  ```text
  Add the stream from #15513 as a regression test. It was made by zlib-rs
  at its fastest level and inflates to 66,560 bytes, more than the 64 KiB
  deflate window. Zig 0.15's std.compress.flate reached unreachable code
  on it once the window was full, which crashed Ghostty 1.3 release
  builds. The Wuffs decoder that replaced it in #14422 inflates it to the
  expected 256x65 white RGBA image, and this keeps it that way.
  ```
- [`55ddc3b`](https://github.com/ghostty-org/ghostty/commit/55ddc3b6c61bf27394831b51e9812c2571946ccd) terminal: triple-click selects the whole line, whitespace included ([@teddytennant](https://github.com/teddytennant))
- [`ea6b9c5`](https://github.com/ghostty-org/ghostty/commit/ea6b9c598b4925c4765fd59a10a045edc7a54919) ci: pin sentry-cli to 3.8.2 for dSYM uploads ([@jcollie](https://github.com/jcollie))
  ```text
  https://sentry.io/get-cli/ now installs Sentry CLI v4, whose command is
  `sentry`. The `sentry-cli` it leaves on the PATH only prints a migration
  notice and exits 1, so every `sentry-cli dif upload` step fails. Pin the
  installer to the last v3 release so the upload commands keep working.
  ```
- [`80d7a77`](https://github.com/ghostty-org/ghostty/commit/80d7a77c48ecbe3d47a79cad5a1540042246be66) terminal: clear a partly written cell before reflow retries it ([@jcollie](https://github.com/jcollie))
  ```text
  If a cell's grapheme is copied but its hyperlink then hits OutOfSpace,
  reflow moves the row to a new page and writes the cell again. The
  grapheme came along with the row, so the retry tripped the
  putNoClobber assertion in setGraphemes. Release the leftover grapheme
  and hyperlink before retrying.
  
  Fixes #15441
  ```
- [`421e2fb`](https://github.com/ghostty-org/ghostty/commit/421e2fb397dc1c909f6bb49814a4f7f545e1bd63) terminal: inline clearPartialCell at its only caller ([@jcollie](https://github.com/jcollie))

## December 7, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/47914733211)  
Summary: 1 runs • 20 commits • 6 authors

### Changes

- [`ce988a8`](https://github.com/ghostty-org/ghostty/commit/ce988a8d63e1189391353c8424af449fbb92ea92) flatpak: fix FD passing to host command ([@alaviss](https://github.com/alaviss))
  ```text
  The `{uh}` type refers to the index of the entry in the FD array, and
  not the FD number itself.
  
  This went unnoticed as the flatpak portal did not use the provided
  mapping and simply matched FDs directly to the same indices attached
  alongside the D-Bus message. Newer versions of flatpak now uses the
  mapping correctly, which revealed this bug.
  
  Ref: https://github.com/flatpak/flatpak/commit/e1836516e1a974c0efa6bf57f742c1bad0e76081
  Fixes https://github.com/ghostty-org/ghostty/discussions/15482
  ```
- [`6d29add`](https://github.com/ghostty-org/ghostty/commit/6d29add2b67b486067ed79d35ac1c79d0823cdb7) extra: support platform-aware completions for union types ([@bo2themax](https://github.com/bo2themax))
- [`332e207`](https://github.com/ghostty-org/ghostty/commit/332e20719d6c8e7bb6fa20a97aa26739fcb36f8d) apprt/embedded: accept a working directory we can only search ([@jcollie](https://github.com/jcollie))
  ```text
  Fixes #15517
  
  To check that a requested working directory was a directory, the
  embedded apprt opened it and called stat on the handle. On macOS,
  opening a directory requires read permission, so a directory with mode
  100 or 300 failed with AccessDenied. The surface then silently started
  in $HOME, even though a shell can start in such a directory: chdir(2)
  only needs search permission. On Linux, Zig opens directories with
  O_PATH, which needs no permission, so this only affected macOS, where
  opening a folder from Finder or `open` goes through this check.
  
  Add os.checkWorkingDirectory, which stats the path without opening it
  and then checks for search permission with access(2), the same
  permissions chdir needs. This also rejects a directory we can read but
  not search, which the old check accepted and the shell then failed to
  start in.
  ```
- [`83fbe39`](https://github.com/ghostty-org/ghostty/commit/83fbe39d4102802cfdbb3aef79087174035a57b5) extra: support platform-aware completions for union types ([#15419](https://github.com/ghostty-org/ghostty/issues/15419)) ([@jcollie](https://github.com/jcollie))
  ```text
  Prior work for #15409, in the future, we can update the completions for
  existing union types as well.
  
  ## AI Disclosure
  
  Claude did the heavy lifting, I reviewed the changes, wrote the commits
  and this pr myself.
  ```
- [`c3b915a`](https://github.com/ghostty-org/ghostty/commit/c3b915aef6a83b518f92f6e14924be95f3f3e810) crash: don't free the Sentry options after sentry_init fails ([@jcollie](https://github.com/jcollie))
  ```text
  sentry_init takes ownership of the options and frees them itself when
  it fails, for example when the database directory can't be created
  because $HOME is not writable. The errdefer then called
  sentry_options_free on the freed pointer. Its first step is an atomic
  decrement of the refcount, which wrote -1 into freed memory while the
  main thread was allocating concurrently (Oniguruma init), and could
  corrupt whatever reused that block.
  
  Nothing between sentry_options_new and sentry_init can fail, so the
  errdefer only ever ran on this path. Remove it, and replace the stale
  comment about the commented-out transport errdefer: the options own
  the transport, so freeing it on error would be a double free too.
  
  Fixes #15519
  ```
- [`b029a3a`](https://github.com/ghostty-org/ghostty/commit/b029a3aa20f7c4b7fc3634fe7a0a9ad068710427) cli: free each discovered face in +list-fonts ([@jcollie](https://github.com/jcollie))
  ```text
  `+list-fonts` never deinitialized the faces returned by the discovery
  iterator. With fontconfig each one owns a pattern from
  FcFontRenderPrepare, so one leaked per font listed: about 34MB on a
  system with ~14,000 faces, as reported by valgrind.
  ```
- [`0fad905`](https://github.com/ghostty-org/ghostty/commit/0fad905cb01658c7bd8ce6bdd44fd3b1dce09db0) build(deps): bump cachix/cachix-action from 17 to 18 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [cachix/cachix-action](https://github.com/cachix/cachix-action) from 17 to 18.
  - [Release notes](https://github.com/cachix/cachix-action/releases)
  - [Changelog](https://github.com/cachix/cachix-action/blob/master/RELEASE.md)
  - [Commits](https://github.com/cachix/cachix-action/compare/38b082610b782e7e93e209c35fd730d399dee866...982fc1dcbd6f7b2fc2fffb14df5755bd482f4a1d)
  
  ---
  updated-dependencies:
  - dependency-name: cachix/cachix-action
    dependency-version: '18'
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...
  ```
- [`0799c34`](https://github.com/ghostty-org/ghostty/commit/0799c34421e1c42e09d7e6413bc5fc6865388ad7) crash: don't free the Sentry options after sentry_init fails ([#15520](https://github.com/ghostty-org/ghostty/issues/15520)) ([@jcollie](https://github.com/jcollie))
  ```text
  sentry_init takes ownership of the options and frees them itself when it
  fails, for example when the database directory can't be created because
  $HOME is not writable. The errdefer then called sentry_options_free on
  the freed pointer. Its first step is an atomic decrement of the
  refcount, which wrote -1 into freed memory while the main thread was
  allocating concurrently (Oniguruma init), and could corrupt whatever
  reused that block.
  
  Nothing between sentry_options_new and sentry_init can fail, so the
  errdefer only ever ran on this path. Remove it, and replace the stale
  comment about the commented-out transport errdefer: the options own the
  transport, so freeing it on error would be a double free too.
  
  Fixes #15519
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```
- [`e6b3a32`](https://github.com/ghostty-org/ghostty/commit/e6b3a3280a1d3a39aa477b0a851ef1b719ba01fa) build(deps): bump cachix/cachix-action from 17 to 18 ([#15521](https://github.com/ghostty-org/ghostty/issues/15521)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps [cachix/cachix-action](https://github.com/cachix/cachix-action)
  from 17 to 18.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/cachix/cachix-action/releases">cachix/cachix-action's
  releases</a>.</em></p>
  <blockquote>
  <h2>v18.0.0</h2>
  <h2>Breaking changes</h2>
  <ul>
  <li>
  <p>The action now installs a pinned Cachix CLI version. by <a
  href="https://github.com/domenkozar"><code>@​domenkozar</code></a> in <a
  href="https://redirect.github.com/cachix/cachix-action/pull/228">cachix/cachix-action#228</a>
  The current default is 1.15.0.
  On Intel Macs, the default is 1.11.1, because it is the last release
  with a prebuilt binary for that platform.</p>
  <p>Each update to the Cachix CLI gets a new release of the action.</p>
  <pre lang="yaml"><code>- uses: cachix/cachix-action@v18.0.0
    with:
      name: cachix
  </code></pre>
  <p>The major version tag, for example <code>v18</code>, will be kept up
  to date with the latest release of that major version.</p>
  <p>To restore the previous behavior of automatic, rolling CLI upgrades,
  set <code>cachixVersion: latest</code> and use the major version tag for
  the action (<code>v18</code>).</p>
  <pre lang="yaml"><code>- uses: cachix/cachix-action@v18
    with:
      name: cachix
      cachixVersion: latest
  </code></pre>
  <p>To use a different version, set <code>cachixVersion</code> to that
  version.</p>
  <pre lang="yaml"><code>- uses: cachix/cachix-action@v18
    with:
      name: cachix
      cachixVersion: 1.14.0
  </code></pre>
  </li>
  <li>
  <p>Input combinations that conflict now fail with an error that explains
  the conflict. by <a
  href="https://github.com/sandydoo"><code>@​sandydoo</code></a> in <a
  href="https://redirect.github.com/cachix/cachix-action/pull/231">cachix/cachix-action#231</a></p>
  </li>
  <li>
  <p><code>installCommand</code> and <code>cachixVersion</code> now take
  precedence over a <code>cachix</code> binary that is already on
  <code>PATH</code>. by <a
  href="https://github.com/sandydoo"><code>@​sandydoo</code></a> in <a
  href="https://redirect.github.com/cachix/cachix-action/pull/231">cachix/cachix-action#231</a></p>
  </li>
  </ul>
  <h2>Features</h2>
  <ul>
  <li>Add the <code>cachixVersion</code> input to install a specific
  Cachix CLI version, or <code>latest</code>. by <a
  href="https://github.com/sandydoo"><code>@​sandydoo</code></a> in <a
  href="https://redirect.github.com/cachix/cachix-action/pull/229">cachix/cachix-action#229</a>
  and <a
  href="https://redirect.github.com/cachix/cachix-action/pull/233">cachix/cachix-action#233</a></li>
  <li>Add the <code>host</code> input to connect to a custom Cachix
  server. by <a
  href="https://github.com/sandydoo"><code>@​sandydoo</code></a> in <a
  href="https://redirect.github.com/cachix/cachix-action/pull/232">cachix/cachix-action#232</a></li>
  <li>Log which Cachix CLI version the action uses, how it got the CLI,
  and why. by <a
  href="https://github.com/sandydoo"><code>@​sandydoo</code></a> in <a
  href="https://redirect.github.com/cachix/cachix-action/pull/229">cachix/cachix-action#229</a></li>
  </ul>
  <h2>Fixes and changes</h2>
  <ul>
  <li>Updated dependencies.</li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/cachix/cachix-action/compare/v17...v18.0.0">https://github.com/cachix/cachix-action/compare/v17...v18.0.0</a></p>
  </blockquote>
  </details>
  <details>
  <summary>Changelog</summary>
  <p><em>Sourced from <a
  href="https://github.com/cachix/cachix-action/blob/master/RELEASE.md">cachix/cachix-action's
  changelog</a>.</em></p>
  <blockquote>
  <h1>Release</h1>
  <p>Bump the major version for breaking changes, the minor version for
  new features, and the patch version for fixes.
  A change to the default Cachix CLI version in
  <code>cachix-version.json</code> bumps the same part of the version as
  the CLI change.
  For example, a CLI update from 1.15.0 to 1.16.0 is a minor release of
  the action.</p>
  <ol>
  <li>
  <p>Create and push a tag for the new release:</p>
  <pre lang="console"><code>git tag -a v18.0.0 -m v18.0.0
  git push origin v18.0.0
  </code></pre>
  </li>
  <li>
  <p>Wait for CI to pass.</p>
  </li>
  <li>
  <p><a href="https://github.com/cachix/cachix-action/releases/new">Create
  a release</a> for the new tag.</p>
  </li>
  <li>
  <p>Move the major version tag to the new release:</p>
  <pre lang="console"><code>git tag -fa v18 -m v18 v18.0.0^{}
  git push origin v18 --force
  </code></pre>
  </li>
  </ol>
  </blockquote>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/982fc1dcbd6f7b2fc2fffb14df5755bd482f4a1d"><code>982fc1d</code></a>
  ci: release with semver tags and a moving major tag</li>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/e13596b6982e70e9c09a45bf273e9ca6a13040f6"><code>e13596b</code></a>
  test: fetch nixpkgs with fetchTree</li>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/ce46f1ac6ecec035f7b25b96f111b996c9420ed7"><code>ce46f1a</code></a>
  chore: bump nixpkgs to 26.11 and update npm packages</li>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/2f0c0118cc8f4fd0b7432f2e60121824a37c7898"><code>2f0c011</code></a>
  Merge pull request <a
  href="https://redirect.github.com/cachix/cachix-action/issues/234">#234</a>
  from cachix/feat-ci-test-groups</li>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/8fb5951936d0036dc5556fcdf812ccb5bd2e473c"><code>8fb5951</code></a>
  Merge pull request <a
  href="https://redirect.github.com/cachix/cachix-action/issues/233">#233</a>
  from cachix/feat-latest-version</li>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/5b4ef854f5e69308b42677ebf3062e308ec66005"><code>5b4ef85</code></a>
  ci: split tests into installation, behavior, and Nix compatibility
  workflows</li>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/b4ae7584bfc342fcafce6822702853ab0dbf4cca"><code>b4ae758</code></a>
  feat: add <code>latest</code> option to <code>cachixVersion</code></li>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/4a9c9681c090d0e1cc63cb9d435b332282b841e0"><code>4a9c968</code></a>
  Merge pull request <a
  href="https://redirect.github.com/cachix/cachix-action/issues/232">#232</a>
  from cachix/feat-host</li>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/f35c1aff24dfd86f4922412f321f136d07961a17"><code>f35c1af</code></a>
  feat: add <code>host</code> input for connecting to a custom cachix
  server</li>
  <li><a
  href="https://github.com/cachix/cachix-action/commit/bca0a9db3df946a600b0dff07d09b547f59606f9"><code>bca0a9d</code></a>
  Merge pull request <a
  href="https://redirect.github.com/cachix/cachix-action/issues/231">#231</a>
  from cachix/refactor/typed-inputs</li>
  <li>Additional commits viewable in <a
  href="https://github.com/cachix/cachix-action/compare/38b082610b782e7e93e209c35fd730d399dee866...982fc1dcbd6f7b2fc2fffb14df5755bd482f4a1d">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=cachix/cachix-action&package-manager=github_actions&previous-version=17&new-version=18)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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
- [`b814973`](https://github.com/ghostty-org/ghostty/commit/b8149735989ed4d125750846ee86fb9624e0aa0f) name the indices ([@alaviss](https://github.com/alaviss))
- [`e92100b`](https://github.com/ghostty-org/ghostty/commit/e92100b9874c33aa8a1d6b27304a19758ca42e04) flatpak: fix FD passing to host command ([#15489](https://github.com/ghostty-org/ghostty/issues/15489)) ([@jcollie](https://github.com/jcollie))
  ```text
  The `{uh}` type refers to the index of the entry in the FD array, and
  not the FD number itself.
  
  This went unnoticed as the flatpak portal did not use the provided
  mapping and simply matched FDs directly to the same indices attached
  alongside the D-Bus message. Newer versions of flatpak now uses the
  mapping correctly, which revealed this bug.
  
  Ref:
  https://github.com/flatpak/flatpak/commit/e1836516e1a974c0efa6bf57f742c1bad0e76081
  Fixes https://github.com/ghostty-org/ghostty/discussions/15496
  ```
- [`2dfd9ba`](https://github.com/ghostty-org/ghostty/commit/2dfd9bafd13cf8ab4918b9c02b0f593ac26b40a1) ci: store macOS app resource names in NFD before signing ([@jcollie](https://github.com/jcollie))
  ```text
  Some bundled theme names contain accented characters (e.g. "Wixárika
  Haramara (Dark)"), which the themes package spells in precomposed
  Unicode (NFC). The code signature seals each resource by its exact
  bytes. When the app is dragged out of the DMG, Finder writes those
  names in decomposed Unicode (NFD), so the copy no longer matches its
  seal and Gatekeeper reports Ghostty as damaged. Copies made with ditto
  or rsync keep the bytes and stay valid, which is how this was narrowed
  down to Finder.
  
  Rename every file under Contents/Resources to its NFD form, using macOS
  iconv's UTF-8-MAC encoding, before each release and tip build is
  signed. Finder then has nothing to change. Theme lookup is unaffected,
  since APFS matches names regardless of normalization.
  
  Fixes #15529
  ```
- [`2f48b03`](https://github.com/ghostty-org/ghostty/commit/2f48b039c139b8afac2677e46b6a2aab6e9d24d6) ci: store macOS app resource names in NFD before signing ([#15530](https://github.com/ghostty-org/ghostty/issues/15530)) ([@jcollie](https://github.com/jcollie))
  ```text
  Some bundled theme names contain accented characters (e.g. "Wixárika
  Haramara (Dark)"), which the themes package spells in precomposed
  Unicode (NFC). The code signature seals each resource by its exact
  bytes. When the app is dragged out of the DMG, Finder writes those names
  in decomposed Unicode (NFD), so the copy no longer matches its seal and
  Gatekeeper reports Ghostty as damaged. Copies made with ditto or rsync
  keep the bytes and stay valid, which is how this was narrowed down to
  Finder.
  
  Rename every file under Contents/Resources to its NFD form, using macOS
  iconv's UTF-8-MAC encoding, before each release and tip build is signed.
  Finder then has nothing to change. Theme lookup is unaffected, since
  APFS matches names regardless of normalization.
  
  Fixes #15529
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```
- [`334b0c6`](https://github.com/ghostty-org/ghostty/commit/334b0c6f0ee20cb5659d9f69b7d94da84f8f000e) apprt/embedded: check cwd with effective credentials ([@jparise](https://github.com/jparise))
  ```text
  The previous search check used the process's real user and group IDs,
  while the child uses effective IDs to enter its working directory. When
  those IDs differ, the embedder could reject a directory the child can
  enter and fall back to the configured directory.
  
  Validate the absolute path in the embedded runtime and use AT_EACCESS
  on POSIX to check search permission without requiring read access.
  Keep the permission tests next to the check, including a macOS case
  with distinct real and effective IDs.
  
  See #15517, #15518
  ```
- [`330d49f`](https://github.com/ghostty-org/ghostty/commit/330d49f3ad6dcf472caaf4347ff886069df0c4d2) cli: free each discovered face in +list-fonts ([#15522](https://github.com/ghostty-org/ghostty/issues/15522)) ([@jcollie](https://github.com/jcollie))
  ```text
  `+list-fonts` never deinitialized the faces returned by the discovery
  iterator. With fontconfig each one owns a pattern from
  FcFontRenderPrepare, so one leaked per font listed: about 34MB on a
  system with ~14,000 faces, as reported by valgrind.
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```
- [`235230d`](https://github.com/ghostty-org/ghostty/commit/235230d598842b090c5fb1b45a6fec63a6135dd3) apprt/embedded: keep the effective-ID test's child off std.Io ([@jcollie](https://github.com/jcollie))
  ```text
  The test forks the multithreaded test runner and called
  validateWorkingDirectory in the child, which stats the path through
  std.Io and can log. The child is a copy of only the forking thread, so
  any lock another thread held at the fork stays held, and the child
  could hang.
  
  Move the faccessat call into searchPermission, which makes only the
  syscall and returns the errno, and have the child call that.
  validateWorkingDirectory maps the errno and logs as before.
  
  Run the test on Linux too. It set the tmp dir's mode through its
  handle, which Zig opens with O_PATH on Linux, where fchmod fails with
  EBADF; set the mode on a subdirectory by name instead.
  ```
- [`59400c0`](https://github.com/ghostty-org/ghostty/commit/59400c06f6712ec5809761dd7b1f2440a2a647a8) cli/boo: inflate the frames with Wuffs instead of std.compress.flate ([@jcollie](https://github.com/jcollie))
  ```text
  +boo was the last user of std.compress.flate.Decompress. Kitty graphics
  moved to Wuffs in #14422, after Zig's decoder crashed on a valid stream
  (#15513). Use Wuffs here too, so that there's one inflate implementation
  in Ghostty.
  
  The frames are raw deflate, so add wuffs.deflate.decode next to
  wuffs.zlib.decode. Both now share the loop that grows the output up to
  a limit, moved from zlib.zig into transform.zig.
  
  Add tests for raw deflate, including back-references across more than
  the window, and for inflating the frames +boo ships with.
  ```
- [`7b46d89`](https://github.com/ghostty-org/ghostty/commit/7b46d89f80b6ddec706ec3304b67ea0afd6625f4) cli/boo: store the frames as zlib and inflate them with wuffs.zlib ([@jcollie](https://github.com/jcollie))
  ```text
  framegen wrote the frames as raw deflate, so +boo needed a raw deflate
  decoder of its own, and the zlib decoder's loop was shared with it
  through a transform.zig that looked up the Wuffs C functions by name.
  
  Write a zlib stream instead. The deflate data is the same; the wrapper
  adds a 2-byte header and a 4-byte Adler-32 trailer, 6 bytes in all,
  and lets Wuffs check the inflated frames. +boo then inflates them with
  wuffs.zlib.decode, the decoder Kitty graphics already uses, so
  deflate.zig and transform.zig go and zlib.zig is as it was.
  
  Keep the back-references test, as a zlib stream.
  ```
- [`f64ac25`](https://github.com/ghostty-org/ghostty/commit/f64ac25df1e85bb86e68eca74eb92c95a2f81c8e) cli/boo: inflate the frames with Wuffs instead of std.compress.flate ([#15515](https://github.com/ghostty-org/ghostty/issues/15515)) ([@pluiedev](https://github.com/pluiedev))
  ```text
  `+boo` was the last user of `std.compress.flate.Decompress`. Kitty
  graphics moved to Wuffs in #14422, after Zig's decoder crashed on a
  valid stream (#15513). Use Wuffs here too, so that there's one inflate
  implementation in Ghostty.
  
  Switch to compressing the frames in `+boo` with Zlib so that we don't
  need to add a deflate compressor to Wuffs.
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```
- [`c459db3`](https://github.com/ghostty-org/ghostty/commit/c459db3f53ab2d94309434c4a67bfd0287844f14) apprt/embedded: accept a working directory we can only search ([#15518](https://github.com/ghostty-org/ghostty/issues/15518)) ([@jcollie](https://github.com/jcollie))
  ```text
  Fixes #15517
  
  To check that a requested working directory was a directory, the
  embedded apprt opened it and called stat on the handle. On macOS,
  opening a directory requires read permission, so a directory with mode
  100 or 300 failed with AccessDenied. The surface then silently started
  in $HOME, even though a shell can start in such a directory: chdir(2)
  only needs search permission. On Linux, Zig opens directories with
  O_PATH, which needs no permission, so this only affected macOS, where
  opening a folder from Finder or `open` goes through this check.
  
  Add os.checkWorkingDirectory, which stats the path without opening it
  and then checks for search permission with access(2), the same
  permissions chdir needs. This also rejects a directory we can read but
  not search, which the old check accepted and the shell then failed to
  start in.
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```

## December 6, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/47686548384)  
Summary: 1 runs • 5 commits • 4 authors

### Changes

- [`25042ad`](https://github.com/ghostty-org/ghostty/commit/25042ad6ed88678df52e93b0e96aebe87f4499a0) flatpak: bump org.gnome.Sdk to version 51 ([@alaviss](https://github.com/alaviss))
  ```text
  Dependency changes:
  
  - gtk 4.22.5 -> 4.24.1
  - libadwaita 1.9.4 -> 1.10.0
  ```
- [`11fc1fb`](https://github.com/ghostty-org/ghostty/commit/11fc1fbb488a6b2e463e9553ba1a6d81ba01f9e2) flatpak: bump org.gnome.Sdk to version 51 ([#15490](https://github.com/ghostty-org/ghostty/issues/15490)) ([@jcollie](https://github.com/jcollie))
  ```text
  Dependency changes:
  
  - gtk 4.22.5 -> 4.24.1
  - libadwaita 1.9.4 -> 1.10.0
  ```
- [`ba23b20`](https://github.com/ghostty-org/ghostty/commit/ba23b2058995781f789c456e65a187c643d35bd0) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
- [`9564c9e`](https://github.com/ghostty-org/ghostty/commit/9564c9eda70cfff47542c78a53f4cfaeff635c49) Update iTerm2 colorschemes ([#15503](https://github.com/ghostty-org/ghostty/issues/15503)) ([@jcollie](https://github.com/jcollie))
  ```text
  Upstream release:
  https://github.com/mbadolato/iTerm2-Color-Schemes/releases/tag/release-20261204-190047-9ad0646
  ```
- [`60ed54b`](https://github.com/ghostty-org/ghostty/commit/60ed54bedd121fa2b40b4845a2226c564d00e56e) Update VOUCHED list ([#15514](https://github.com/ghostty-org/ghostty/issues/15514)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15512#discussioncomment-20187079)
  from @jcollie.
  
  Vouch: @Tinix
  ```

## December 5, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/47536691576), [2](https://github.com/ghostty-org/ghostty/actions/runs/47521690694)  
Summary: 2 runs • 4 commits • 3 authors

### Changes

- [`44f6110`](https://github.com/ghostty-org/ghostty/commit/44f61107a8c8b95d8c247becddb5f300c87b2f9d) nushell: handle unset GHOSTTY_SHELL_FEATURES ([@Malix-Labs](https://github.com/Malix-Labs))
- [`74e4dac`](https://github.com/ghostty-org/ghostty/commit/74e4dac60dde2b2f365b5067fad8c23933fba8ba) nushell: handle unset GHOSTTY_SHELL_FEATURES ([#15495](https://github.com/ghostty-org/ghostty/issues/15495)) ([@jcollie](https://github.com/jcollie))
  ```text
  Use `$env.GHOSTTY_SHELL_FEATURES?` in `has_feature` so `ssh` and `sudo`
  wrappers don't fail with `Cannot find column 'GHOSTTY_SHELL_FEATURES'`
  when `ghostty.nu` is sourced manually outside Ghostty.
  
  Supersedes #15492 (vouch: #15493).
  Context:
  https://github.com/nix-community/home-manager/pull/8367#pullrequestreview-6154916641
  
  AI disclosure: Antigravity 1.5.13 + Gemini 4 Neon High (investigated the
  bug, wrote/tested the 1-character fix, and drafted the PR).
  ```
- [`d0c242f`](https://github.com/ghostty-org/ghostty/commit/d0c242fd378408a890a7490748b03f9099af87b1) Update VOUCHED list ([#15499](https://github.com/ghostty-org/ghostty/issues/15499)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15456#discussioncomment-20162860)
  from @bo2themax.
  
  Vouch: @moon-jam
  ```
- [`6268cca`](https://github.com/ghostty-org/ghostty/commit/6268ccae1a8718641b9c7300b9e29ca5c7ece05b) Update VOUCHED list ([#15494](https://github.com/ghostty-org/ghostty/issues/15494)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15493#discussioncomment-20160206)
  from @trag1c.
  
  Vouch: @Malix-Labs
  ```

## December 4, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/47438550303), [2](https://github.com/ghostty-org/ghostty/actions/runs/47404768549), [3](https://github.com/ghostty-org/ghostty/actions/runs/47390742365), [4](https://github.com/ghostty-org/ghostty/actions/runs/47350820454), [5](https://github.com/ghostty-org/ghostty/actions/runs/47265989961)  
Summary: 5 runs • 23 commits • 6 authors

### Changes

- [`93f027d`](https://github.com/ghostty-org/ghostty/commit/93f027d1f2225ef671bffc57f1b37f195963c0dd) ci: accept the flake's Nix config to silence warnings ([@jcollie](https://github.com/jcollie))
  ```text
  flake.nix sets extra-substituters and extra-trusted-public-keys for
  ghostty.cachix.org, which Nix ignores without --accept-flake-config, so
  every nix command in CI warned about both. Accept the flake's config in
  every Nix install. Both installers make the runner a trusted user by
  default, so Nix applies the settings rather than warning about them.
  ```
- [`72196e1`](https://github.com/ghostty-org/ghostty/commit/72196e1eb0a0243b036717bd8abc21d8eb285e6d) ci: pick the bin output of xorriso and qemu in the FreeBSD VM script ([@jcollie](https://github.com/jcollie))
  ```text
  vm.sh took the first path nix build printed for xorriso, but xorriso
  also has a man output, and nix build does not always print the two in
  the same order. When the man output came first, writing the seed image
  failed because there was no bin/xorriso. Ask for the out output by name
  instead, for qemu as well.
  ```
- [`9807565`](https://github.com/ghostty-org/ghostty/commit/9807565491241b825ac3c01b2dce4d89bea3d8d9) ci: set up the FreeBSD VM with less memory while the tests build ([@jcollie](https://github.com/jcollie))
  ```text
  The test-lib-vt-freebsd job sets up the VM in the background while it
  compiles the test binary. With an empty cache, setup boots the VM for
  the first time, at full size: every CPU and three quarters of the
  runner's memory. Compiling the test binary takes about 10 GB on its
  own, and on a 16 GB runner the compiler was killed for lack of memory.
  
  Give that first boot 2 GB and two CPUs. The VM's size is chosen each
  time it boots, so the test run still gets the full size.
  ```
- [`9f5ca91`](https://github.com/ghostty-org/ghostty/commit/9f5ca91112c9775dd7e6f288ee23b77c8b5ecaff) terminal: size a moved reflow row's page from the page it left ([@jcollie](https://github.com/jcollie))
  ```text
  Widening can join rows from two source pages into one destination row
  that needs more grapheme memory than either has. If a later cell in
  that row is out of space, moveLastRowToNewPage sized the new page from
  the current source page, so the row didn't fit and cloning it panicked.
  Give the new page at least the old page's managed memory.
  
  Fixes #15443
  ```
- [`dadd9bd`](https://github.com/ghostty-org/ghostty/commit/dadd9bd857a4c75e795b4fc2d4b10d56c4ab38b9) terminal: build the moved row's capacity in a labeled block ([@jcollie](https://github.com/jcollie))
- [`55d44cc`](https://github.com/ghostty-org/ghostty/commit/55d44cc15c30ff4a2659040a4bbba2b8fb765a01) terminal: size a moved reflow row's page from the page it left ([#15444](https://github.com/ghostty-org/ghostty/issues/15444)) ([@jcollie](https://github.com/jcollie))
  ```text
  Widening can join rows from two source pages into one destination row
  that needs more grapheme memory than either has. If a later cell in that
  row is out of space, moveLastRowToNewPage sized the new page from the
  current source page, so the row didn't fit and cloning it panicked. Give
  the new page at least the old page's managed memory.
  
  Fixes #15443
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```
- [`1cc29db`](https://github.com/ghostty-org/ghostty/commit/1cc29db489e0c6522bd2902f5ecf39e5e4b253c4) terminal: count a wide character once when clicking to move at a prompt ([@jcollie](https://github.com/jcollie))
  ```text
  With OSC 133 cl=line, promptClickLine sent one arrow key per input cell
  between the cursor and the click, so a wide character took two and the
  cursor went one character too far for each one crossed. The spec asks
  for a single sequence per double-width character.
  
  Skip the right half of a wide character and the spacer that ends a row
  when one wraps, and treat a click on either as a click on the
  character. testWriteString now marks the row after such a spacer as a
  prompt continuation, as Terminal.print already does, so the tests can
  cover it.
  
  Fixes #15465
  ```
- [`38cc657`](https://github.com/ghostty-org/ghostty/commit/38cc65712981650ee9ae37f3f498706ef1012a62) terminal: rename isPromptClickMoveCell to ignoreCellForPromptClick ([@jcollie](https://github.com/jcollie))
  ```text
  Flip the result to match, since both callers use it to skip cells.
  ```
- [`b3210e2`](https://github.com/ghostty-org/ghostty/commit/b3210e27a30ea69bbf490397411f1104ad8fc892) terminal: keep clear and Cmd+K from scrolling the screen into scrollback ([@jcollie](https://github.com/jcollie))
  ```text
  Since #14668, ED2 scrolls the screen into the scrollback whenever the
  last non-blank row is a prompt, even when the prompt isn't on the last
  row. That keeps Ctrl+L at a prompt working (#905), but it also catches
  two clears that erase the scrollback first and then the screen:
  
    - macOS `clear` sends `CSI 3 J CSI H CSI 2 J`. Everything below the
      `clear` line is blank, so the prompt it was typed at is the last
      non-blank row, and the screen goes into the scrollback that was
      just erased.
    - Cmd+K (Termio.clearScreen) erases the scrollback, then sends ED2
      with the cursor at the prompt.
  
  ED2 now only scrolls when no command is running, that is, when the
  cursor isn't in command output (after OSC 133;C). An erase from a
  running command isn't Ctrl+L at a prompt. Cmd+K now erases the
  scrollback after the screen, which replaces the commented-out TODO
  that tried to do the same by marking the row.
  
  Fixes #15478
  ```
- [`7e87c99`](https://github.com/ghostty-org/ghostty/commit/7e87c995ddfc67c57adbb91c9a8ac77696c9dafc) terminal/kitty: apply the storage limit while chunks arrive ([@PwnFunction](https://github.com/PwnFunction))
- [`dd63f69`](https://github.com/ghostty-org/ghostty/commit/dd63f6986ebfa7e4c9fc9de0673f0df7fdd79b5f) terminal/kitty: check the first chunk and return OutOfMemory ([@PwnFunction](https://github.com/PwnFunction))
- [`5ca5564`](https://github.com/ghostty-org/ghostty/commit/5ca55640b5312593ae1ff980ea85d26784497f98) ci: make Nix downloads more resilient to network errors ([@jcollie](https://github.com/jcollie))
  ```text
  Nix gives up on a connection after 15 seconds, and one timeout
  fails the whole step. Raise the connect timeout and download attempts
  on every Nix install, and add a nix-develop-prefetch action that
  fetches the dev shell with retries before the first `nix develop`,
  so a network error doesn't fail a build or test.
  ```
- [`784f608`](https://github.com/ghostty-org/ghostty/commit/784f60871b82cf5ba9a75b49e6d872ff88b31c57) libghostty-vt: always show an empty global cache with --system ([@jcollie](https://github.com/jcollie))
  ```text
  With Zig 0.17, `zig build --system` crashes with "reached unreachable
  code" when the global cache holds an archive of an optional package that
  the build doesn't use. Building the Ghostty app leaves such archives in
  ~/.cache/zig, so the bare `zig build --system ../libghostty-vt-X-deps`
  shown in the dist-deps comments crashes for anyone who has built Ghostty.
  
  Set a new, empty ZIG_GLOBAL_CACHE_DIR in those examples, point the
  --system option in PACKAGING-LIBGHOSTTY.md at the note that explains it,
  and make that note say which archives cause the crash.
  
  Also say where the offline Git checkout build is described that it needs
  -Demit-lib-vt. Without it the checkout builds the app, which fails because
  the app's packages aren't in the --system directory.
  ```
- [`872408d`](https://github.com/ghostty-org/ghostty/commit/872408de5cf7735d1ce75f9dc9ea00c3af00fff2) ci: build libghostty-vt for arm-linux-musleabihf ([@jcollie](https://github.com/jcollie))
  ```text
  simdutf was compiled without PIC on musl ABIs other than plain .musl,
  so linking the shared libghostty-vt for ARM hard-float musl failed with
  R_ARM_ABS32 relocation errors (fixed in #15376). No CI target used one
  of those ABIs, so nothing caught it. Build that target alongside the
  other libghostty-vt cross-compiles so a regression fails CI.
  ```
- [`951d181`](https://github.com/ghostty-org/ghostty/commit/951d181fdbb89ec7c369e7686e8e9757ccc5ad89) simdutf: use Abi.isAndroid() for the PIC check ([@jcollie](https://github.com/jcollie))
  ```text
  Match the Android ABIs with Abi.isAndroid(), as this file already does
  for the NDK setup, instead of listing .android and .androideabi.
  ```
- [`a2125e4`](https://github.com/ghostty-org/ghostty/commit/a2125e4d25bde3cef5fee98bd03a801ec124f507) termio: drop a check for a forever push failing ([@jparise](https://github.com/jparise))
  ```text
  Since #15389, a push with the .forever timeout waits until there's room
  and always succeeds, so the mailbox's slow path no longer needs to
  handle it failing.
  ```
- [`2689fdc`](https://github.com/ghostty-org/ghostty/commit/2689fdcc18b3444db9a6f007d7138890f72df475) cli: make --help work for +new-window, +new-tab, +toggle-quick-terminal ([@jcollie](https://github.com/jcollie))
  ```text
  The generic argument parser calls an action's parseManuallyHook before
  it checks for --help/-h. The +new-window and +new-tab hooks consume
  every argument and forward them over IPC, so `ghostty +new-window
  --help` opened a window instead of printing help. Check for help in
  the hooks, but only before -e, since everything after -e belongs to
  the command.
  
  +toggle-quick-terminal never parsed its arguments at all, so its help
  and its documented --class flag were both dead. Parse its options and
  use --class to pick the instance to contact.
  
  Fixes #15428
  ```
- [`9786498`](https://github.com/ghostty-org/ghostty/commit/97864985058847105758b625b1b405c03c978a13) core: don't draw a stale frame on every key press ([@teddytennant](https://github.com/teddytennant))
  ```text
  A key press wakes the renderer twice before the child has answered.
  keyCallback ends with an unconditional queueRender, and the IO thread
  redraws after every mailbox message, including the pty write. The
  renderer draws a frame identical to the last one and, on macOS, starts
  the display link. The echo lands about a millisecond later, finds
  the link already running, and waits for the next tick.
  
  Writing to the pty doesn't change anything we draw, and whatever the
  child prints back queues its own render from the output path. So termio
  no longer redraws after write_small, write_stable or write_alloc, and
  keyCallback no longer queues a render for the key itself.
  scrollToBottom now returns early when the viewport is already at the
  bottom, so the text, csi, esc and cursor_key bindings and paste stop
  drawing the stale frame too. That also stops restarting scrollback
  compression on every keystroke, which PageList.scroll tolerates as a
  cheap false positive.
  
  A few paths change what we draw and then only write to the pty, so
  they relied on that redraw. keyCallback, scrollCallback with mouse
  reporting, its alternate scroll, and mouseButtonCallback with mouse
  reporting clear the selection; they now use clearSelection, which
  queues a render only when there was one. That also fixes the cases
  where nothing was written, like an X10 release or a scroll that rounds
  to zero, which left the cleared highlight on screen even before this.
  cursorPosCallback with mouse reporting queues one when it was over a
  link. selection_clear_on_copy already cleared and rendered by hand; it
  calls clearSelection now.
  
  Measured in Ghostty.app on an M1 Pro's built-in 120 Hz display, 100 key
  presses per run: key press to echo frame presented went from a median
  of 12.8 ms to 3.7 ms with keys 100 ms apart, and 12.0 ms to 3.3 ms
  with keys 30 ms apart. Frames drawn per 100 keys went from 192 to 100
  and 182 to 100. With the change, 24 and 17 of 100 echoes still waited
  for a tick because of a separate race when the display link starts.
  ```
- [`3ef308a`](https://github.com/ghostty-org/ghostty/commit/3ef308a398af4888639911df3e7dcb13055c5d84) gtk: handle main-thread app actions directly ([@jparise](https://github.com/jparise))
  ```text
  GTK's activate handler and its open-config and present-surface actions
  pushed messages into the app mailbox with a .forever timeout. They run
  on the main thread, which is also the mailbox's only consumer, so if
  surface threads had filled the mailbox, the push would block forever:
  nothing else could make room, and the UI would hang.
  
  Do the work directly instead: open the new window, perform the
  open_config action, or present the surface. Each reaches the same
  handler as the queued message did, just without waiting for the next
  tick. The macOS app already opens its config the same way.
  ```
- [`06fe463`](https://github.com/ghostty-org/ghostty/commit/06fe4639e5d38bb3783bad9bc383b338e7dce107) app: remove unused app messages ([@jparise](https://github.com/jparise))
  ```text
  Nothing sends new_window, open_config or quit to the app mailbox anymore.
  GTK's activate and open-config handlers now act directly on the main
  thread, and nothing sends quit at all. Surface messages are now the only
  thing the mailbox contains.
  ```
- [`8f4c3b6`](https://github.com/ghostty-org/ghostty/commit/8f4c3b61853a9554c2862f330790cf58605f5683) Update VOUCHED list ([#15476](https://github.com/ghostty-org/ghostty/issues/15476)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15473#discussioncomment-20138612)
  from @jcollie.
  
  Vouch: @summuning
  ```
- [`d7170bf`](https://github.com/ghostty-org/ghostty/commit/d7170bf50f8f961bd8ac56b7f4e16e7f4774c683) build(deps): bump softprops/action-gh-release from 3.0.4 to 3.0.5 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [softprops/action-gh-release](https://github.com/softprops/action-gh-release) from 3.0.4 to 3.0.5.
  - [Release notes](https://github.com/softprops/action-gh-release/releases)
  - [Changelog](https://github.com/softprops/action-gh-release/blob/master/CHANGELOG.md)
  - [Commits](https://github.com/softprops/action-gh-release/compare/8a0cd651e5b2365bd640854a3fa5dfc70e4875f3...88b783939ccdbabad21b9a37510aed7fad5f2e60)
  
  ---
  updated-dependencies:
  - dependency-name: softprops/action-gh-release
    dependency-version: 3.0.5
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
  ```
- [`0915660`](https://github.com/ghostty-org/ghostty/commit/09156609ea3c45b5c574c7d98f4806022e4f7cb7) build(deps): bump softprops/action-gh-release from 3.0.4 to 3.0.5 ([#15469](https://github.com/ghostty-org/ghostty/issues/15469)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [softprops/action-gh-release](https://github.com/softprops/action-gh-release)
  from 3.0.4 to 3.0.5.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/softprops/action-gh-release/releases">softprops/action-gh-release's
  releases</a>.</em></p>
  <blockquote>
  <h2>v3.0.5</h2>
  <p>Release reruns now replace generated notes instead of duplicating
  them, and asset-only runs skip unchanged release metadata. Explicitly
  requested edits still fail if GitHub denies them. Draft discovery avoids
  downloading unrelated releases' asset lists, and overlapping file
  patterns upload each matched path once.</p>
  <ul>
  <li>Notes and metadata: <a
  href="https://github.com/ump45nose"><code>@​ump45nose</code></a> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/844">#844</a>)
  and <a href="https://github.com/danoli3"><code>@​danoli3</code></a> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/852">#852</a>),
  integrated in <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/872">#872</a>.
  With <code>generate_release_notes: true</code>, reruns replace existing
  notes, including manual edits. Supply <code>body</code> or
  <code>body_path</code> on each run to keep an introduction. Set
  <code>append_body: true</code> only if you want the old text and another
  generated block.</li>
  <li>Draft lookup: <a
  href="https://github.com/cxzhong"><code>@​cxzhong</code></a> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/834">#834</a>),
  integrated in <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/871">#871</a>.
  A draft deleted by another job during lookup no longer hides other
  matching drafts. Servers without a GraphQL endpoint retain a REST
  fallback.</li>
  <li>Overlapping globs: <a
  href="https://github.com/simpleqt"><code>@​simpleqt</code></a> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/860">#860</a>).
  This deduplicates matched paths, not distinct files with the same asset
  name.</li>
  <li>Documentation and maintenance: corrected CI badge by <a
  href="https://github.com/sarankumar1325"><code>@​sarankumar1325</code></a>
  (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/858">#858</a>);
  dependency updates in <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/870">#870</a>.</li>
  </ul>
  </blockquote>
  </details>
  <details>
  <summary>Changelog</summary>
  <p><em>Sourced from <a
  href="https://github.com/softprops/action-gh-release/blob/master/CHANGELOG.md">softprops/action-gh-release's
  changelog</a>.</em></p>
  <blockquote>
  <h2>3.0.5</h2>
  <p>Release reruns now replace generated notes instead of duplicating
  them, and asset-only runs skip unchanged release metadata. Explicitly
  requested edits still fail if GitHub denies them. Draft discovery avoids
  downloading unrelated releases' asset lists, and overlapping file
  patterns upload each matched path once.</p>
  <ul>
  <li>Notes and metadata: <a
  href="https://github.com/ump45nose"><code>@​ump45nose</code></a> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/844">#844</a>)
  and <a href="https://github.com/danoli3"><code>@​danoli3</code></a> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/852">#852</a>),
  integrated in <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/872">#872</a>.
  With <code>generate_release_notes: true</code>, reruns replace existing
  notes, including manual edits. Supply <code>body</code> or
  <code>body_path</code> on each run to keep an introduction. Set
  <code>append_body: true</code> only if you want the old text and another
  generated block.</li>
  <li>Draft lookup: <a
  href="https://github.com/cxzhong"><code>@​cxzhong</code></a> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/834">#834</a>),
  integrated in <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/871">#871</a>.
  A draft deleted by another job during lookup no longer hides other
  matching drafts. Servers without a GraphQL endpoint retain a REST
  fallback.</li>
  <li>Overlapping globs: <a
  href="https://github.com/simpleqt"><code>@​simpleqt</code></a> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/860">#860</a>).
  This deduplicates matched paths, not distinct files with the same asset
  name.</li>
  <li>Documentation and maintenance: corrected CI badge by <a
  href="https://github.com/sarankumar1325"><code>@​sarankumar1325</code></a>
  (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/858">#858</a>);
  dependency updates in <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/870">#870</a>.</li>
  </ul>
  <h2>3.0.4</h2>
  <ul>
  <li>maintenance release with updated dependencies</li>
  </ul>
  <h2>3.0.3</h2>
  <p><code>3.0.3</code> is a maintenance release with updated
  dependencies. It also safely
  classifies malformed GitHub API errors to avoid secondary failures (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/822">#822</a>).</p>
  <h2>What's Changed</h2>
  <h3>Bug fixes 🐛</h3>
  <ul>
  <li>fix: safely classify GitHub API errors by <a
  href="https://github.com/chenrui333"><code>@​chenrui333</code></a> in <a
  href="https://redirect.github.com/softprops/action-gh-release/pull/822">softprops/action-gh-release#822</a></li>
  </ul>
  <h3>Other Changes 🔄</h3>
  <ul>
  <li>dependency updates</li>
  </ul>
  <h2>3.0.2</h2>
  <p><code>3.0.2</code> is a patch release focused on release reliability
  and compatibility. It
  reuses existing draft releases when publishing prereleases, supports
  replacing
  release assets on Gitea, hardens streamed asset uploads, and provides
  clearer
  release-creation diagnostics. It also includes TypeScript, coverage, and
  tooling
  maintenance merged since <code>3.0.1</code>.</p>
  <p>This release fixes <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/795">#795</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/438">#438</a>,
  and <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/803">#803</a>.
  The upload transport hardening covers the
  historical failure reported in <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/790">#790</a>,
  although current hosted Node 24 runners did
  not reproduce it naturally. The diagnostics work is related to <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/786">#786</a>
  and does not
  claim a reproducible release-creation fix.</p>
  <h2>What's Changed</h2>
  <h3>Exciting New Features 🎉</h3>
  <ul>
  <li>feat: improve release error reporting and test coverage by <a
  href="https://github.com/chenrui333"><code>@​chenrui333</code></a> in <a
  href="https://redirect.github.com/softprops/action-gh-release/pull/813">softprops/action-gh-release#813</a></li>
  </ul>
  <h3>Bug fixes 🐛</h3>
  <ul>
  <li>fix: publish existing draft releases as prereleases by <a
  href="https://github.com/godfengliang"><code>@​godfengliang</code></a>
  in <a
  href="https://redirect.github.com/softprops/action-gh-release/pull/801">softprops/action-gh-release#801</a></li>
  </ul>
  <!-- raw HTML omitted -->
  </blockquote>
  <p>... (truncated)</p>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/88b783939ccdbabad21b9a37510aed7fad5f2e60"><code>88b7839</code></a>
  Merge pull request <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/874">#874</a>
  from softprops/fix-disappearing-release-candidate</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/bbaf5033302ba51dbd76d0e1ca500955eacbe6c0"><code>bbaf503</code></a>
  fix: continue lookup when a matching draft has disappeared</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/58c181c365cc00df39e8b26b650d11bdd50863b2"><code>58c181c</code></a>
  Merge pull request <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/873">#873</a>
  from softprops/release-3.0.5</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/515c106ee6152544e99d9a344752b11080ea4a86"><code>515c106</code></a>
  release 3.0.5</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/ee3ec8fedbb38f2a7e529e1494b43286d12fb136"><code>ee3ec8f</code></a>
  Merge pull request <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/860">#860</a>
  from simpleqt/fix/dedupe-overlapping-file-patterns</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/bf90d3b6d359b29ba51914f2226c123dffd15ac7"><code>bf90d3b</code></a>
  Merge pull request <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/858">#858</a>
  from sarankumar1325/docs/fix-readme-ci-badge</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/45a868eabf7681898b2be252339ee36813f5dab2"><code>45a868e</code></a>
  Merge updated release lookup and metadata handling into the overlap
  fix</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/8f0b0bad505fbdff5185a9ca4da9e3c0d5228978"><code>8f0b0ba</code></a>
  Merge pull request <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/871">#871</a>
  from softprops/triagelookup-834</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/a7097a7c2a8302f334380bf1d75d832839828d96"><code>a7097a7</code></a>
  Merge commit '5ab500f55b5715f3603106d792676d1fe357d5ae' into
  triagelookup-834</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/5ab500f55b5715f3603106d792676d1fe357d5ae"><code>5ab500f</code></a>
  Merge pull request <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/872">#872</a>
  from softprops/triagemeta-notes</li>
  <li>Additional commits viewable in <a
  href="https://github.com/softprops/action-gh-release/compare/8a0cd651e5b2365bd640854a3fa5dfc70e4875f3...88b783939ccdbabad21b9a37510aed7fad5f2e60">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=softprops/action-gh-release&package-manager=github_actions&previous-version=3.0.4&new-version=3.0.5)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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

