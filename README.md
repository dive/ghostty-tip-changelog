> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 7, 2026 at 05:52 UTC.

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

## December 3, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/47212509172), [2](https://github.com/ghostty-org/ghostty/actions/runs/47024479953)  
Summary: 2 runs • 12 commits • 3 authors

### Changes

- [`f07f402`](https://github.com/ghostty-org/ghostty/commit/f07f402c4e520ad87ba6f12cf7d233570397560b) config: add window-close-tab-focus option ([@nicolaair](https://github.com/nicolaair))
- [`5db68af`](https://github.com/ghostty-org/ghostty/commit/5db68afc1036bcf09a3a577b0e40d043e631e921) gtk: honor window-close-tab-focus when closing a tab ([@nicolaair](https://github.com/nicolaair))
- [`16885fc`](https://github.com/ghostty-org/ghostty/commit/16885fc3742345c0e738bfa4e96e1d1d85238a46) macos: read window-close-tab-focus config ([@nicolaair](https://github.com/nicolaair))
- [`139cdac`](https://github.com/ghostty-org/ghostty/commit/139cdace56b4a4fdd8508fe4e3453c85d7fcb229) macos: honor window-close-tab-focus when closing a tab ([@nicolaair](https://github.com/nicolaair))
- [`ed26321`](https://github.com/ghostty-org/ghostty/commit/ed263217c4e454b13d4bc8bdc165405a8c538a01) Merge branch 'ghostty-org:main' into feat/window-close-tab-focus ([@nicolaair](https://github.com/nicolaair))
- [`146cb73`](https://github.com/ghostty-org/ghostty/commit/146cb736303cd07e6039afc3efff69d41b92002a) config: mark window-close-tab-focus as available since 1.4.0 ([@nicolaair](https://github.com/nicolaair))
- [`92eda8b`](https://github.com/ghostty-org/ghostty/commit/92eda8b621737c3913ad9523b7316f84f254d26c) window-close-tab-focus: rename values to left/right, address review ([@nicolaair](https://github.com/nicolaair))
  ```text
  - Rename `next`/`previous` to `right`/`left`; `previous` could be read
    as a last-active tab behavior.
  - gtk: drop the always-true `confirm` parameter from `finishCloseTab`.
  - macos: move tab selection into `selectTabBeforeClosing()` and also
    call it when the surface tree becomes empty in `surfaceTreeDidChange`.
  ```
- [`fe69f4a`](https://github.com/ghostty-org/ghostty/commit/fe69f4a7fe02bec0bf51028ee9bfd205bb5ac393) macos: select the neighbor tab with makeKeyAndOrderFront ([@nicolaair](https://github.com/nicolaair))
  ```text
  Setting `tabGroup.selectedWindow` can raise an Objective-C exception and
  may leave the new tab without keyboard focus. Select it the same way
  goto_tab does instead.
  
  Also drop the extra call from `surfaceTreeDidChange`: the tree only
  becomes empty there when the whole window is closing.
  ```
- [`4141b4f`](https://github.com/ghostty-org/ghostty/commit/4141b4f138acacf28b0b816ee287dbaae01dc92d) gtk: mirror window-close-tab-focus in right-to-left layouts ([@nicolaair](https://github.com/nicolaair))
  ```text
  In right-to-left locales the tab bar is mirrored, so the tab before the
  closed one in order is on the right. Check the widget direction so
  `left` and `right` always refer to the side shown on screen, and
  document that.
  ```
- [`bd5d0eb`](https://github.com/ghostty-org/ghostty/commit/bd5d0ebc943d0647d5c65d2b173ea4e00a4badb6) config: mark window-close-tab-focus as available since 1.5.0 ([@nicolaair](https://github.com/nicolaair))
- [`3e18912`](https://github.com/ghostty-org/ghostty/commit/3e189128c8b94f3a32394a4399d61923c0e57b93) config: add window-close-tab-focus option ([#14370](https://github.com/ghostty-org/ghostty/issues/14370)) ([@jcollie](https://github.com/jcollie))
  ```text
  Adds a `window-close-tab-focus` config option that controls which tab
  gets focus after the focused tab is closed:
  - `right` (default) — focus the tab to the right, today's behavior;
  - `left` — focus the tab to the left.
  
  Left and right follow the tab bar as displayed, so on GTK they're
  flipped in right-to-left locales where the tab bar is mirrored. If the
  closed tab has no neighbor in the chosen direction, focus falls back to
  the only available one. Closing a tab that isn't focused never changes
  focus. Implemented for macOS (AppKit tab group) and GTK (AdwTabView).
  Sits next to `window-new-tab-position`.
  
  Discussion: #12741. Vouch: #14209.
  Testing: `zig build test` passes on macOS and Linux, including a Config
  test for the option. On macOS I built the app and closed tabs with
  `close_tab`, `exit`, closing the surface, a command exiting on its own
  and killing the shell, with both values, and checked by hand that the
  newly selected tab gets keyboard focus. On GTK I ran Ghostty on Debian
  13 (X11) with both values in English and Hebrew locales, closing tabs
  via `exit`, `close_tab`, `close_surface` and a command exiting on its
  own; the expected tab gets selected and receives keyboard focus. Not
  tested on Wayland yet.
  
  Demo with new option from macOS:
  <img width="400" height="303" alt="ghostty-window-close-tab-focus-left"
  src="https://github.com/user-attachments/assets/0bec96ab-7fa8-4853-b249-7209c97dbbb3"
  />
  
  AI disclosure: written mostly with Claude Code, with me driving the
  design and reviewing every change.
  ```
- [`5207048`](https://github.com/ghostty-org/ghostty/commit/5207048aea7d069085138ae3c756ea221d2f99cf) Update VOUCHED list ([#15447](https://github.com/ghostty-org/ghostty/issues/15447)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15446#discussioncomment-20097085)
  from @jcollie.
  
  Vouch: @3x-haust
  ```

## December 2, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/46906910000)  
Summary: 1 runs • 2 commits • 2 authors

### Changes

- [`7bcb8c4`](https://github.com/ghostty-org/ghostty/commit/7bcb8c479812892f8f278a9cab8695fea42a9381) renderer: decode color glyphs before premultiplying ([@AnthonyZhOon](https://github.com/AnthonyZhOon))
  ```text
  FreeType and CoreText both supply premultiplied-alpha sRGB atlas entries,
  these cannot use the graphics API sRGB decoding, which expects straight-alpha.
  
  We must directly upload the pixels which inverts our linear/native color decoding
  in the shaders for Metal and OpenGL.
  ```
- [`6956bc6`](https://github.com/ghostty-org/ghostty/commit/6956bc6a0996d4bc6a42de4ccecc3ea0c7750709) renderer: decode color glyphs before premultiplying ([#14967](https://github.com/ghostty-org/ghostty/issues/14967)) ([@jcollie](https://github.com/jcollie))
  ```text
  # AI Disclosure
  Bug was brought up by an LLM, I asked for docs to cite and then
  generated the code to fix it. I wrote the comments and commit
  description.
  
  # Bug
  While looking into fractional scaling blurriness, it was raised that we
  decode srgb to rgba incorrectly as the font libraries provided
  premulitplied-alpha while graphics api srgb formats do straight-alpha
  decoding.
  Checking the Freetype docs it emits in premultiplied sRGB while the
  opengl upload of bgra -> srgba assumes straight alpha. Changing this to
  a direct bgra -> rgba upload means we need to flip the conditional on
  linear blending inside the shaders as well.
  
  CoreText on macos is also limited to providing premultiplied-alpha
  Display-P3 (sRGB-encoded) so a similar issue happens there.
  ```

## December 1, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/46709924247), [2](https://github.com/ghostty-org/ghostty/actions/runs/46708537773), [3](https://github.com/ghostty-org/ghostty/actions/runs/46699706445), [4](https://github.com/ghostty-org/ghostty/actions/runs/46686648393), [5](https://github.com/ghostty-org/ghostty/actions/runs/46671758561), [6](https://github.com/ghostty-org/ghostty/actions/runs/46611725911)  
Summary: 6 runs • 14 commits • 7 authors

### Changes

- [`69722b9`](https://github.com/ghostty-org/ghostty/commit/69722b9e8db99056eb19cbd707b8b0ca73ce834d) Update VOUCHED list ([#15427](https://github.com/ghostty-org/ghostty/issues/15427)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/14735#discussioncomment-20060426)
  from @jcollie.
  
  Vouch: @Zingzy
  ```
- [`bd17625`](https://github.com/ghostty-org/ghostty/commit/bd176255e0482cebb92054264d51edfc30fe3067) Update VOUCHED list ([#15425](https://github.com/ghostty-org/ghostty/issues/15425)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15366#discussioncomment-20060331)
  from @jcollie.
  
  Vouch: @RoggerFabri
  ```
- [`17e0116`](https://github.com/ghostty-org/ghostty/commit/17e01166ebc05df27843bf1cafca419cab34f3b7) Fix incorrect comment about auto-update-channel ([@cammeresi](https://github.com/cammeresi))
  ```text
  Although a mere comment, this falsehood is repeated on the web site.
  ```
- [`fccc556`](https://github.com/ghostty-org/ghostty/commit/fccc556dba373b7caf567eb4624f6df9522b29e3) Fix incorrect comment about auto-update-channel ([#15331](https://github.com/ghostty-org/ghostty/issues/15331)) ([@jcollie](https://github.com/jcollie))
  ```text
  Although a mere comment, this falsehood is repeated on the web site.
  
  AI advertisement: After I read this statement on the web site, I
  wondered why it was true, so I put the question to Claude, who responded
  that it was NOT true, so I tested it myself and found Claude to be
  correct. Claude suggested replacement verbiage, which was of course
  terrible, so I edited the words myself.
  ```
- [`e744eb5`](https://github.com/ghostty-org/ghostty/commit/e744eb5090dba393eb76a63853b3d230e1902f9a) config/url: drop redundant nested quantifier in IPv6 URL pattern ([@Huge](https://github.com/Huge))
  ```text
  The inner `(?:[:0-9a-fA-F]*)+` in ipv6_url_pattern repeats the same
  class as the leading `+`, so it matches nothing extra but makes
  Oniguruma backtrack quadratically on a `[` followed by a long hex/colon
  run with no closing `]`. `\[[:0-9a-fA-F]+\]` matches the same strings
  and is linear.
  
  The full URL regex is still quadratic on such input because of the
  path branches; that is left for a separate change.
  
  Reported-by: BS.ehlas.cz
  ```
- [`b1341f0`](https://github.com/ghostty-org/ghostty/commit/b1341f00af6736b0da3c204acfdee27f9ab80a67) config/url: drop redundant nested quantifier in IPv6 URL pattern ([#14905](https://github.com/ghostty-org/ghostty/issues/14905)) ([@jcollie](https://github.com/jcollie))
  ```text
  `ipv6_url_pattern` is `\[[:0-9a-fA-F]+(?:[:0-9a-fA-F]*)+\]...`. The
  inner `(?:[:0-9a-fA-F]*)+` repeats the same class as the leading `+`, so
  it adds nothing to what matches but makes Oniguruma backtrack
  quadratically on a `[` followed by a long hex/colon run with no closing
  `]`. This drops the inner group; `\[[:0-9a-fA-F]+\]` matches the same
  strings.
  
  Measured with Oniguruma as built by `zig build test` (Debug),
  `re.search` on `"http://[" ++ "a" ** n`:
  
  | pattern | n = 1000 | n = 4000 |
  | --- | --- | --- |
  | IPv6 sub-pattern, before | 40 ms | 696 ms |
  | IPv6 sub-pattern, after | 0.2 ms | 0.3 ms |
  | scheme branch, before | 45 ms | 666 ms |
  | scheme branch, after | 0.1 ms | 0.4 ms |
  
  The scheme branch also gets slow on input that does match, e.g.
  `http://x[aaaa...` (749 ms at n = 4000, 0.8 ms after).
  
  The full `url.regex` stays quadratic on this input after this change, it
  only gets faster (n = 1000: 118 ms to 65 ms; n = 10000: 12.3 s to 7.7
  s). The rest comes from the path branches
  (`rooted_or_relative_path_branch|bare_relative_path_branch`), which take
  about 1.3 s at n = 4000 on `http://[aaaa...` by themselves. I left that
  out of this PR.
  
  The regex only runs while link highlighting is active (Ctrl/Cmd held,
  per the default `hover_mods`), over the viewport text.
  
  The new `no_match_cases` entry checks that an unclosed bracket does not
  match; it is too short to catch a timing regression.
  
  Tested: `zig build test -Dtest-filter="url regex"` (78 passed), `zig fmt
  --check src/config/url.zig`.
  
  AI disclosure: written with AI coding assistants( namely Antigravity and
  a bit of Opus for the timing measurements). I reviewed the change and
  the numbers myself.
  ```
- [`fbe48cc`](https://github.com/ghostty-org/ghostty/commit/fbe48ccccd16be7abb98b40b27a4d22f2fa7c210) gtk,opengl: export frames top row first to fix blurry text ([@montmejat](https://github.com/montmejat))
- [`dc462f2`](https://github.com/ghostty-org/ghostty/commit/dc462f2f8b4903a7f8125e9def37b4ef3648d2e0) opengl: keep CPU readback independent of the export blit ([@montmejat](https://github.com/montmejat))
- [`6c61e58`](https://github.com/ghostty-org/ghostty/commit/6c61e58493c067df632af886effd0fb5c3b4fab4) opengl: flip CPU readback on the GPU, fall back to a CPU flip ([@montmejat](https://github.com/montmejat))
- [`357d2da`](https://github.com/ghostty-org/ghostty/commit/357d2dae4e87ea9f50349b607a65ca52a8ae1aef) gtk,opengl: export frames top row first to fix blurry text ([#15207](https://github.com/ghostty-org/ghostty/issues/15207)) ([@jcollie](https://github.com/jcollie))
  ```text
  As discussed in
  https://github.com/ghostty-org/ghostty/discussions/13911, the terminal
  text can blur at fractional scales depending on the window layout. GTK
  flipped the bottom-up OpenGL frame with a mirror transform, and the
  pixel-snap offset was applied inside that mirror, moving the texture the
  wrong way by up to half a pixel.
  
  My initial idea was to fix this pixel-snap offset as mentioned in the
  discussion, however it was brought up (here
  https://github.com/ghostty-org/ghostty/discussions/15077) that it could
  be worth looking at the OpenGL render path instead. So this is what I
  did, and indeed this approach seems cleaner to me :)
  
  This PR flips the frame in the OpenGL renderer instead, during the blit
  into the export texture that already happens every frame. The CPU
  readback fallback reads from the same flipped copy. GTK now draws the
  frame as-is, and the snap lands it on a whole pixel.
  
  <img width="1740" height="770" alt="ghostty-blur-before-after"
  src="https://github.com/user-attachments/assets/e0435bc3-e2b5-4c1b-a713-a37a941b76ca"
  />
  
  Repro: 125% scale with `gtk-titlebar = false`. Tested on both the
  `dmabuf` and CPU readback paths.
  
  *AI disclosure: written with Claude Code; I reviewed and understand all
  of it.*
  ```
- [`21f96b6`](https://github.com/ghostty-org/ghostty/commit/21f96b6b5b6a7678c5a48865f73a26acffc79e72) opengl: log the error when DMABUF export fails ([@jcollie](https://github.com/jcollie))
  ```text
  Since #15358 the failure is logged once per surface instead of every
  frame, so include the error to help diagnose why the export failed.
  ```
- [`51ec2c9`](https://github.com/ghostty-org/ghostty/commit/51ec2c94c4700e1201774bf260374a873a5aa9f9) gtk: set initial command palette focus on the dialog ([@alex19EP](https://github.com/alex19EP))
  ```text
  Set the search entry as the focus widget so AdwDialog applies
  focus when it opens. With the manual focus grab after present,
  AT-SPI could miss the initial focus event.
  ```
- [`6eafa6a`](https://github.com/ghostty-org/ghostty/commit/6eafa6a453376f9312b7c4391270d6d8f3c90ee2) gtk: set initial command palette focus on the dialog ([#15415](https://github.com/ghostty-org/ghostty/issues/15415)) ([@pluiedev](https://github.com/pluiedev))
  ```text
  Set the search entry as the focus widget so AdwDialog applies
  focus when it opens. With the manual focus grab after present,
  AT-SPI could miss the initial focus event.
  
  ## AI Usage Disclosure
  
  I used codex to Cherry pick this from my branch for blind users. Code
  was reviewed and tested by me.
  ```
- [`7c727a2`](https://github.com/ghostty-org/ghostty/commit/7c727a2563c0f343ba6fc9a026b9cd73ba69d9f3) opengl: log the error when DMABUF export fails ([#15401](https://github.com/ghostty-org/ghostty/issues/15401)) ([@pluiedev](https://github.com/pluiedev))
  ```text
  Since #15358 the failure is logged once per surface instead of every
  frame, so include the error to help diagnose why the export failed.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```

