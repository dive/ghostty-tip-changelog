> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 5, 2026 at 15:04 UTC.

## December 5, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/47521690694)  
Summary: 1 runs • 1 commits • 1 authors

### Changes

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

