> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: November 29, 2026 at 19:51 UTC.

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

## November 24, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/45511088642), [2](https://github.com/ghostty-org/ghostty/actions/runs/45457981464), [3](https://github.com/ghostty-org/ghostty/actions/runs/45447070333), [4](https://github.com/ghostty-org/ghostty/actions/runs/45443043723), [5](https://github.com/ghostty-org/ghostty/actions/runs/45315443751)  
Summary: 5 runs • 12 commits • 4 authors

### Changes

- [`aeceee1`](https://github.com/ghostty-org/ghostty/commit/aeceee152f534e53b99c38590b230df0b9697948) fix(i18n/ja_JP): update Japanese translation ([@clavinjune](https://github.com/clavinjune))
- [`64a6fed`](https://github.com/ghostty-org/ghostty/commit/64a6fedfd26d1fa687733f9f411db5eb8e205ebe) bump for lib-vt 1.0.3-dev ([@mitchellh](https://github.com/mitchellh))
- [`ee1ceb2`](https://github.com/ghostty-org/ghostty/commit/ee1ceb20da187f9bbc3e018bd405dd948b2be7e5) fix(i18n/ja_JP): update Japanese translation ([#15336](https://github.com/ghostty-org/ghostty/issues/15336)) ([@trag1c](https://github.com/trag1c))
- [`5e48fe3`](https://github.com/ghostty-org/ghostty/commit/5e48fe30295bdd499c8c631236aa7869992515be) build: lower minimum required version to 0.17.0 ([@mitchellh](https://github.com/mitchellh))
  ```text
  We don't NEED 0.17.1, so we should support environments that have any
  0.17.x. This was caught during an audit prior to a new libghostty-vt
  release. We shouldn't force that ecosystem to update Zig versions here.
  ```
- [`16c7a73`](https://github.com/ghostty-org/ghostty/commit/16c7a734648011d0e4a6bf763e2f4e2f3bd27d8a) build: lower minimum required version to 0.17.0 ([#15339](https://github.com/ghostty-org/ghostty/issues/15339)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  We don't NEED 0.17.1, so we should support environments that have any
  0.17.x. This was caught during an audit prior to a new libghostty-vt
  release. We shouldn't force that ecosystem to update Zig versions here.
  
  Our builds and CI still run 0.17.1.
  ```
- [`573c4a2`](https://github.com/ghostty-org/ghostty/commit/573c4a21e02311ae87844af26b6a7a179f82858e) libghostty-vt: v1.0.2 ([@mitchellh](https://github.com/mitchellh))
- [`7a1dbc2`](https://github.com/ghostty-org/ghostty/commit/7a1dbc2152f6cc71a4f1ffe873f4f9def4f28b3d) font: skin tone modifiers imply emoji presentation for shaping ([@mitchellh](https://github.com/mitchellh))
  ```text
  See #15315 #15337
  
  UTS #51 says a skin tone modifier implies emoji presentation for its
  base, with no VS16 needed. The shaper only looked for VS15 and VS16,
  so these clusters had no preference and took the first font that had
  every code point. If the first codepoint (such as U+1F590) defaults to
  text, then the whole thing stayed text.
  
  A modifier now asks for emoji presentation like VS16 does. Unlike
  VS16, it is only a preference: if no font supports the cluster as an
  emoji, we search again with no preference, so a font setup with no
  color emoji font still draws the cluster as text instead of a
  replacement character.
  
  macOS was never affected since Apple Color Emoji is the only emoji
  fallback there, and it resolves the same way before and after.
  ```
- [`65f9061`](https://github.com/ghostty-org/ghostty/commit/65f90613a9551c7136d78a97ba680a37f2c14b8c) font: skin tone modifiers imply emoji presentation for shaping ([#15338](https://github.com/ghostty-org/ghostty/issues/15338)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  See #15315 #15337
  
  UTS #51 says a skin tone modifier implies emoji presentation for its
  base, with no VS16 needed. The shaper only looked for VS15 and VS16, so
  these clusters had no preference and took the first font that had every
  code point. If the first codepoint (such as U+1F590) defaults to text,
  then the whole thing stayed text.
  
  A modifier now asks for emoji presentation like VS16 does. Unlike VS16,
  it is only a preference: if no font supports the cluster as an emoji, we
  search again with no preference, so a font setup with no color emoji
  font still draws the cluster as text instead of a replacement character.
  
  macOS was never affected since Apple Color Emoji is the only emoji
  fallback there, and it resolves the same way before and after.
  
  **AI usage:** Opus helped run the tests as well as do graphical runs for
  me with screenshots across platforms.
  ```
- [`a0e3e25`](https://github.com/ghostty-org/ghostty/commit/a0e3e2592646d3dbc6cea7fe7051171e86f1c666) unicode: a skin tone modifier widens its grapheme cluster ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15315
  
  With grapheme clustering (mode 2027), a skin tone modifier
  (U+1F3FB through U+1F3FF) after an emoji that is drawn as text by
  default left the cluster 1 cell wide. For example, U+261D U+1F3FB
  (index pointing up, light skin tone) took 1 cell, while U+261D U+FE0F
  took 2. A modifier asks for the emoji form of its base (UTS #51,
  section 2.4), so it should widen the cluster just like VS16 does.
  
  This is free, this just modifies our LUT and doesn't change any of the
  actual print logic. I ran benchmarks to verify though.
  ```
- [`77c2f8b`](https://github.com/ghostty-org/ghostty/commit/77c2f8b9f706c9e7692de8eecb86c759ddc6dbc8) unicode: a skin tone modifier widens its grapheme cluster ([#15337](https://github.com/ghostty-org/ghostty/issues/15337)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15315
  
  With grapheme clustering (mode 2027), a skin tone modifier (U+1F3FB
  through U+1F3FF) after an emoji that is drawn as text by default left
  the cluster 1 cell wide. For example, U+261D U+1F3FB (index pointing up,
  light skin tone) took 1 cell, while U+261D U+FE0F took 2. A modifier
  asks for the emoji form of its base (UTS #51, section 2.4), so it should
  widen the cluster just like VS16 does.
  
  Note uucode does the right thing here because it applies this logic in
  its width function. We don't use that because we use a LUT, and our LUT
  didn't handle this property properly.
  
  This is free, this just modifies our LUT and doesn't change any of the
  actual print logic. I ran benchmarks to verify though.
  ```
- [`7059ea9`](https://github.com/ghostty-org/ghostty/commit/7059ea928cbe495c3da61397be8e06399c33f715) build(deps): bump cachix/install-nix-action from 31.11.5 to 32.0.0 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [cachix/install-nix-action](https://github.com/cachix/install-nix-action) from 31.11.5 to 32.0.0.
  - [Release notes](https://github.com/cachix/install-nix-action/releases)
  - [Changelog](https://github.com/cachix/install-nix-action/blob/master/RELEASE.md)
  - [Commits](https://github.com/cachix/install-nix-action/compare/3dc140bfc76c49fbd4dd958429132e3746bcb086...bb0495a1086c46893eee56f32fd192dfe4a15bb9)
  
  ---
  updated-dependencies:
  - dependency-name: cachix/install-nix-action
    dependency-version: 32.0.0
    dependency-type: direct:production
    update-type: version-update:semver-major
  ...
  ```
- [`167acf0`](https://github.com/ghostty-org/ghostty/commit/167acf0c4e3c29c1037c4fa935dfe5c053e04849) build(deps): bump cachix/install-nix-action from 31.11.5 to 32.0.0 ([#15329](https://github.com/ghostty-org/ghostty/issues/15329)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Bumps
  [cachix/install-nix-action](https://github.com/cachix/install-nix-action)
  from 31.11.5 to 32.0.0.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/cachix/install-nix-action/releases">cachix/install-nix-action's
  releases</a>.</em></p>
  <blockquote>
  <h2>v32.0.0</h2>
  <h2>Breaking changes</h2>
  <ul>
  <li>Drop support for <code>x86_64-darwin</code> (Intel Macs).
  Nix no longer provides installers and binaries for this platform.
  Older Nix releases (&lt; 2.36) can still be installed by setting
  <code>install_url</code>, but this action no longer tests against the
  platform.</li>
  </ul>
  <h2>What's Changed</h2>
  <ul>
  <li>nix: 2.35.6 -&gt; 2.36.0 by <a
  href="https://github.com/github-actions"><code>@​github-actions</code></a>[bot]
  in <a
  href="https://redirect.github.com/cachix/install-nix-action/pull/288">cachix/install-nix-action#288</a>
  Release notes: <a
  href="https://discourse.nixos.org/t/nix-2-36-0-released/81345">https://discourse.nixos.org/t/nix-2-36-0-released/81345</a>
  <a
  href="https://github.com/NixOS/nix/compare/2.35.6...2.36.0">https://github.com/NixOS/nix/compare/2.35.6...2.36.0</a></li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/cachix/install-nix-action/compare/v31.11.5...v32.0.0">https://github.com/cachix/install-nix-action/compare/v31.11.5...v32.0.0</a></p>
  </blockquote>
  </details>
  <details>
  <summary>Changelog</summary>
  <p><em>Sourced from <a
  href="https://github.com/cachix/install-nix-action/blob/master/RELEASE.md">cachix/install-nix-action's
  changelog</a>.</em></p>
  <blockquote>
  <h1>Release</h1>
  <p>As of v31, releases of this action follow Semantic Versioning.</p>
  <h3>Publishing a new release</h3>
  <h4>Publish the release</h4>
  <p>Draft <a
  href="https://github.com/cachix/install-nix-action/releases">a new
  release on GitHub</a>:</p>
  <ul>
  <li>In <code>Choose a tag</code>, create a new tag, like
  <code>v32.0.0</code>, following semver.</li>
  <li>Click <code>Generate release notes</code>.</li>
  <li><code>Set as the latest release</code> should be selected
  automatically.</li>
  <li>Publish release</li>
  </ul>
  <h4>Update the major tag</h4>
  <p>The major tag, like <code>v32</code>, allows downstream users to
  opt-in to automatic non-breaking updates.</p>
  <p>This process follows GitHub's own guidelines:
  <a
  href="https://github.com/actions/toolkit/blob/main/docs/action-versioning.md">https://github.com/actions/toolkit/blob/main/docs/action-versioning.md</a></p>
  <h5>Fetch the latest tags</h5>
  <pre><code>git pull --tags --force
  </code></pre>
  <h5>Move the tag</h5>
  <pre><code>git tag -fa v32
  </code></pre>
  <pre><code>git push origin v32 --force
  </code></pre>
  <h4>Update the release notes for the major tag</h4>
  <p>Find the release on GitHub: <a
  href="https://github.com/cachix/install-nix-action/releases">https://github.com/cachix/install-nix-action/releases</a></p>
  <p>Edit the release and click <code>Generate release notes</code>.
  Edit the formatting and publish.</p>
  </blockquote>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/bb0495a1086c46893eee56f32fd192dfe4a15bb9"><code>bb0495a</code></a>
  docs: bump v31 -&gt; v32</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/48ee3e5ae067ae2bb929cce004084bc74e1edfc7"><code>48ee3e5</code></a>
  ci: bump pinned actions</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/e32e2cb6c76c7320968aa550ec16f80167b1dfb5"><code>e32e2cb</code></a>
  docs: bump action versions in README</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/00bbf4d7087036fe23c1a44c11055447c60edb31"><code>00bbf4d</code></a>
  breaking: drop support for x86_64-darwin</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/3546cc0ab361ed3b839171fd3984533b608ec6cf"><code>3546cc0</code></a>
  Merge pull request <a
  href="https://redirect.github.com/cachix/install-nix-action/issues/288">#288</a>
  from cachix/create-pull-request/patch</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/e224a58dbd8cd5d9687bc4a1936bd554da152c1b"><code>e224a58</code></a>
  nix: 2.35.6 -&gt; 2.36.0</li>
  <li>See full diff in <a
  href="https://github.com/cachix/install-nix-action/compare/3dc140bfc76c49fbd4dd958429132e3746bcb086...bb0495a1086c46893eee56f32fd192dfe4a15bb9">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=cachix/install-nix-action&package-manager=github_actions&previous-version=31.11.5&new-version=32.0.0)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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

## November 23, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/45282518117), [2](https://github.com/ghostty-org/ghostty/actions/runs/45246685675), [3](https://github.com/ghostty-org/ghostty/actions/runs/45198570135), [4](https://github.com/ghostty-org/ghostty/actions/runs/45158528108), [5](https://github.com/ghostty-org/ghostty/actions/runs/45155969664), [6](https://github.com/ghostty-org/ghostty/actions/runs/45108393933), [7](https://github.com/ghostty-org/ghostty/actions/runs/45100290092)  
Summary: 7 runs • 283 commits • 23 authors

### Changes

- [`ff61ef6`](https://github.com/ghostty-org/ghostty/commit/ff61ef60dca4db5d846adee62b17d746a94f07fc) url: exclude trailing punctuation from path matches ([@Davey-Hughes](https://github.com/Davey-Hughes))
  ```text
  Path matches kept sentence punctuation that followed them, so
  cmd-clicking "See /etc/hosts." tried to open "/etc/hosts." and failed.
  Paths already dropped a trailing ":"; they now also drop ".", "?", "!"
  and ";", and no longer continue across a space after any of them
  except ".". The dots of a final "." or ".." segment are kept, so
  "cd ../.." still matches in full.
  
  A trailing period also no longer counts as the dot that bare relative
  paths require, so "see foo/bar." still doesn't match.
  
  This also stops "~/.config/ghostty/config again." from matching
  through "again.".
  
  Discussion: #12527
  ```
- [`0cc1fc6`](https://github.com/ghostty-org/ghostty/commit/0cc1fc64e1e7a4c5b841ed4f16fb106d9411c0ec) url: exclude trailing punctuation from path matches ([#15324](https://github.com/ghostty-org/ghostty/issues/15324)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  ### Now
  Path matches include sentence punctuation that follows them, so
  cmd-clicking a path at the end of a sentence fails: `See /etc/hosts.`
  opens `/etc/hosts.`.
  
  ### Change
  The scheme URL branch already drops a trailing `.` and `,`, but the path
  branches only dropped `:`. Paths now also drop a trailing `.`, `?`, `!`
  and `;`, and no longer continue across a space after `?`, `!` or `;`
  (they already couldn't after `:`).
  
  | Input | Before | After |
  |---|---|---|
  | `See /etc/hosts.` | `/etc/hosts.` | `/etc/hosts` |
  | `Is it in /etc/hosts?` | `/etc/hosts?` | `/etc/hosts` |
  | `see /etc/hosts; then reload` | `/etc/hosts; then reload` |
  `/etc/hosts` |
  | `~/.config/ghostty/config again.` | `~/.config/ghostty/config again.`
  | `~/.config/ghostty/config` |
  | `cd ../../..` | `../../..` | `../../..` |
  
  The dots of a final `.` or `..` segment are kept. A plain `(?<![:.])`
  would turn `../../..` into `../../`.
  
  A trailing period also no longer counts as the dot that bare relative
  paths need, so `see foo/bar.` still doesn't match, same as `foo/bar`.
  
  Tradeoff: a file whose name really ends in `.`, `?`, `!` or `;` loses
  that character. Those names are valid on Linux, macOS and FreeBSD, which
  allow any character except `/` and NUL. They're unportable, though:
  Windows reserves `?` and strips a trailing `.`. #14675 (from #14602)
  instead retries without the period at click time when the path doesn't
  exist. That keeps such names, but the hover underline still includes the
  period.
  
  
  Depending on what behavior a maintainer deems is better we could take
  #14675 instead.
  
  This doesn't touch the scheme URL branch (#15049).
  
  Discussion: #12527
  
  AI disclosure: Claude-Code, Claude Opus 5.5, most of the code was
  written by AI but the decisions and research of other issues/PRs were
  mine, and review was mine.
  ```
- [`805b44a`](https://github.com/ghostty-org/ghostty/commit/805b44a118285e0878f746f738fcba21b6be4d24) core: ignore lock and sided mods when checking if mouse mods changed ([@teddytennant](https://github.com/teddytennant))
  ```text
  The mouse mods are stored with Mods.binding(), which drops caps lock,
  num lock and the modifier sides, but modsChanged and keyCallback
  compared them against the raw event mods. With num lock on (GTK sets it
  on every key event), caps lock on, or a right-side modifier held on
  macOS, the two never match, so every key press and release that isn't
  consumed by a binding counted as a mods change: it marked the whole
  screen dirty, woke the renderer, and either reran link detection under
  the mouse or, with mouse reporting on, sent the mouse shape and link
  state to the apprt again. With caps lock on or a right-side modifier
  held on macOS, mouse moves and clicks marked the screen dirty too.
  
  Both checks now go through Mouse.modsEqual, which only compares the
  binding mods.
  ```
- [`d7c36d2`](https://github.com/ghostty-org/ghostty/commit/d7c36d2e8261a37effb5c92927c61060a2e54338) terminal: keep soft wraps when shifting rows with IL/DL ([@cammeresi](https://github.com/cammeresi))
  ```text
  insertLines and deleteLines cleared wrap state when the scroll region
  was full width.  Programs like vim scroll with a scroll region and
  IL/DL, after which a soft-wrapped line within a scrolled region loses
  its wrap status.  That in turn causes a URL spanning a soft wrap to be
  incorrectly treated as two separate links until the program redraws the
  screen.
  
  Keep the wrap state and spacer heads of rows that move together, and
  reset the wrap only for rows whose next row changed.
  
  Spacer heads have to be kept along with the wrap state.  Shifted rows
  previously had their spacer heads turned into empty cells because their
  wrap status was cleared.  Once the wrapped status is maintained through
  a scroll, an empty cell there would put a hard space in the middle of
  the text that had been only soft wrapped.  That changes the expected
  result of the deleteLines wide character spacer head test, whose two
  wrapped rows now stay joined.
  ```
- [`f07c80a`](https://github.com/ghostty-org/ghostty/commit/f07c80a7c2009e7f23eb9e34f0d42395c1b8a565) core: inline the binding mods comparison ([@teddytennant](https://github.com/teddytennant))
- [`df293fe`](https://github.com/ghostty-org/ghostty/commit/df293fe86c012659d3b70335dbbbc38b7a87850f) terminal: clear wrap continuation on rows orphaned by IL/DL ([@mitchellh](https://github.com/mitchellh))
- [`41b7254`](https://github.com/ghostty-org/ghostty/commit/41b72544691ff4eee4199d3eac7cd72a94195adc) terminal: keep semantic prompt marks across partial row moves ([@mitchellh](https://github.com/mitchellh))
  ```text
  Insert and delete lines w/ left and right margins didn't properly
  preserve semantic prompt marks.
  
  Both now combine the two rows' marks, with a prompt start winning over
  a continuation. A wrong start only adds an extra stop when jumping
  between prompts, but a wrong continuation would skip a prompt.
  ```
- [`4917fd8`](https://github.com/ghostty-org/ghostty/commit/4917fd8a1a8776eaa5ae39c95cee91492c6b8ee1) terminal: keep soft wraps when shifting rows with IL/DL ([#15309](https://github.com/ghostty-org/ghostty/issues/15309)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  insertLines and deleteLines cleared wrap state when the scroll region
  was full width. Programs like vim scroll with a scroll region and IL/DL,
  after which a soft-wrapped line within a scrolled region loses its wrap
  status. That in turn causes a URL spanning a soft wrap to be incorrectly
  treated as two separate links until the program redraws the screen.
  
  Keep the wrap state and spacer heads of rows that move together, and
  reset the wrap only for rows whose next row changed.
  
  Spacer heads have to be kept along with the wrap state. Shifted rows
  previously had their spacer heads turned into empty cells because their
  wrap status was cleared. Once the wrapped status is maintained through a
  scroll, an empty cell there would put a hard space in the middle of the
  text that had been only soft wrapped. That changes the expected result
  of the deleteLines wide character spacer head test, whose two wrapped
  rows now stay joined.
  
  I attempted to get the idea of a fix pre-approved by opening a
  discussion according to the contribution protocol, but since there has
  yet been no further discussion or acknowledgement, I decided to risk
  posting a patch anyway.
  
  Discussion:  https://github.com/ghostty-org/ghostty/discussions/14984
  
  AI advertisement: This defect was analyzed and located by Claude with
  Opus 5.5, which thereafter produced the bytes in this patch to my order.
  Those bytes were contemporaneously viewed in context and reviewed by me,
  who rejected 77% of proposed changes.
  ```
- [`e50c178`](https://github.com/ghostty-org/ghostty/commit/e50c178007ebe7022725ebf971348298ce17e7f9) terminal: keep semantic prompt marks across partial row moves ([#15327](https://github.com/ghostty-org/ghostty/issues/15327)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Insert and delete lines w/ left and right margins didn't properly
  preserve semantic prompt marks.
  
  Both now combine the two rows' marks, with a prompt start winning over a
  continuation. A wrong start only adds an extra stop when jumping between
  prompts, but a wrong continuation would skip a prompt.
  
  **AI usage:** Test written by Opus
  ```
- [`130288f`](https://github.com/ghostty-org/ghostty/commit/130288ffb2ac155d8d35558d7e40ec7acf3d9cc5) libghostty: restored snapshot keeps a pending wrap at any column ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15265
  
  Snapshot decode dropped the cursor's pending wrap unless the cursor was
  on the last column of the screen. Without margins that is the only
  place a wrap can be pending, but with left and right margins (DECLRMM
  and DECSLRM) printing up to the right margin leaves the wrap pending at
  the margin instead. A saved cursor (DECSC) keeps it there too, and
  restoring that cursor (DECRC) or turning DECLRMM off can leave a wrap
  pending at a column that is neither a margin nor the last column.
  
  The decoder now keeps the flag as encoded, for both the cursor and the
  saved cursor. The encoder already wrote the flag as-is, so only decode
  changes and the snapshot format is the same.
  ```
- [`f61fe7b`](https://github.com/ghostty-org/ghostty/commit/f61fe7b5d11d4ca4c08fed8105d32a4f923f27c3) libghostty: restored snapshot keeps a pending wrap at any column ([#15328](https://github.com/ghostty-org/ghostty/issues/15328)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15265
  
  Snapshot decode dropped the cursor's pending wrap unless the cursor was
  on the last column of the screen. Without margins that is the only place
  a wrap can be pending, but with left and right margins (DECLRMM and
  DECSLRM) printing up to the right margin leaves the wrap pending at the
  margin instead. A saved cursor (DECSC) keeps it there too, and restoring
  that cursor (DECRC) or turning DECLRMM off can leave a wrap pending at a
  column that is neither a margin nor the last column.
  
  The decoder now keeps the flag as encoded, for both the cursor and the
  saved cursor. The encoder already wrote the flag as-is, so only decode
  changes and the snapshot format is the same.
  
  **AI usage:** Tests by Opus.
  ```
- [`2474129`](https://github.com/ghostty-org/ghostty/commit/24741298a98489a1c5beb621ee271eb8b3675a27) core: ignore lock and sided mods when checking if mouse mods changed ([#15318](https://github.com/ghostty-org/ghostty/issues/15318)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  With Num Lock or Caps Lock on, every key press and release redraws the
  whole screen. The mouse mods are stored with `Mods.binding()`, which
  drops the lock keys and sides, but `modsChanged` and `keyCallback`
  compared them to the raw event mods, so every key looked like a mods
  change.
  
  In a GTK build with Num Lock on, 100 keys took 302 frames and 200 full
  rebuilds. Now it's 202 and none, same as with Num Lock off.
  
  *AI disclosure: I used Claude Fable 5.2 to draft the fix and to review
  it. I've read and understand all of it.*
  ```
- [`aa7d1b6`](https://github.com/ghostty-org/ghostty/commit/aa7d1b66e567e68c0c62fdcb1cddfc931ed002c3) terminal: move styled cells with a single copy ([@teddytennant](https://github.com/teddytennant))
  ```text
  moveCells copied a row's cells in one pass only when the row had no
  styles, graphemes or hyperlinks, and otherwise went cell by cell. Styles
  don't need that: the copy carries each style ID along with the reference
  it holds. Only rows with graphemes, hyperlinks or placeholders take the
  per-cell path now.
  
  insertLines and deleteLines call this for every row they shift when
  left and right margins are set, which is how tmux scrolls a pane that
  has another pane beside it and how Neovim scrolls a vertical split.
  
  This also fixes a row that had Kitty placeholders but no other managed
  memory: it took the single copy, so the destination row never got its
  placeholder flag.
  ```
- [`3e9b1cc`](https://github.com/ghostty-org/ghostty/commit/3e9b1cca3775bc31dcc055b5172832a3dcd1d66c) terminal: move styled cells with a single copy ([#15313](https://github.com/ghostty-org/ghostty/issues/15313)) ([@mitchellh](https://github.com/mitchellh))
  ````text
  `moveCells` only took its single copy for rows with no styles, graphemes
  or hyperlinks. Styles are keyed by ID, so a styled row can take it too.
  `insertLines` and `deleteLines` call this for every row when left and
  right margins are set, which is how tmux scrolls a pane with another one
  beside it.
  
  `ghostty-bench +terminal-stream` at 120x40 on the stream below goes from
  1716 ms to 936 ms on an i7-11700K, and from 1100 ms to 695 ms on an M1
  Pro.
  
  ```
  awk 'BEGIN { printf "\033[?69h\033[1;40r\033[61;120s"; for (i = 0; i < 300000; i++) printf "\033[40;61H\n\033[3%dmline %d of output in the right-hand pane\033[m", i % 6 + 1, i }' > margins.vt
  ```
  
  A row with Kitty placeholders but no styles used to take the single copy
  and lose its placeholder flag. It takes the per-cell path now.
  
  *AI disclosure: I used Claude Fable 5.2 to draft the fix and to review
  it. I've read and understand all of it.*
  ````
- [`4ca667f`](https://github.com/ghostty-org/ghostty/commit/4ca667f7f9e14371b63d01939327424e213a9a9f) gtk: emit RenderSurface resizes at most once per frame ([@jcollie](https://github.com/jcollie))
  ```text
  A widget can be allocated more than once in a single layout pass. A
  GtkScrolledWindow with non-overlay scrollbars ("Always Show Scrollbars")
  allocates its child as if the scrollbar were hidden, checks the
  adjustment, and allocates it again narrower to make room for the
  scrollbar. RenderSurface emitted `resize` on every allocation, so each
  layout pass resized the terminal twice, and since the two sizes really
  differ, the size-change guard from #11970 let both through. The resize
  overlay then relabels itself, which queues another layout pass, and the
  loop never settles: the overlay stays up and the terminal keeps
  resizing between the two widths.
  
  GtkGLArea never had this problem because it only flagged a pending
  resize in size-allocate and emitted it from its snapshot, with the
  final size. Do the same: emit the first allocation immediately, so that
  the core surface is still initialized on the first resize, and defer the
  rest to snapshot.
  
  Fixes: #15078
  ```
- [`dd9cbff`](https://github.com/ghostty-org/ghostty/commit/dd9cbff037946f3fe9d72a546a429d6f4f03fa42) gtk: paste a single dropped file ([@jcollie](https://github.com/jcollie))
  ```text
  Dropping a single file built its shell-escaped path but never pasted
  it, and leaked the path.
  ```
- [`df28358`](https://github.com/ghostty-org/ghostty/commit/df28358dd4a228749a237ed031de2f8dde163d99) gtk: coalesce mouse cursor updates ([@jcollie](https://github.com/jcollie))
  ```text
  Programs can change the mouse shape many times in a single write. tmux
  with `mouse on` resets mouse reporting after every passthrough chunk,
  so a Kitty graphics image sent through tmux toggles the shape between
  text and default hundreds of times. Each change was applied to the
  render surface immediately, and on Wayland each one is a separate
  wp_cursor_shape_device_v1.set_shape request. A large enough burst
  fills the client's socket buffer and GTK exits with "Error flushing
  display: Resource temporarily unavailable", taking every window with
  it.
  
  Apply the mouse shape and hidden state on an idle tick instead, and
  only when the resulting cursor differs from the one last set. A burst
  now produces at most one request. A reproducer that sends 2000 mouse
  mode resets in one write went from ~3900 set_shape requests to 10.
  
  See discussions #11944 and #11909.
  
  Fixes #14886
  ```
- [`bf6bd1f`](https://github.com/ghostty-org/ghostty/commit/bf6bd1fa58391fdae1a31552d1baeb456f45cdee) gtk: add per-tab color indicators ([@edsarmiento](https://github.com/edsarmiento))
  ```text
  #14979
  
  Add a tab context menu action that opens a small color dialog and
  shows the chosen color as an AdwTabPage indicator icon.
  ```
- [`1cef2dc`](https://github.com/ghostty-org/ghostty/commit/1cef2dce47de1b2db5fe9b561108abb40b2bad95) gtk: address tab color review feedback ([@edsarmiento](https://github.com/edsarmiento))
  ```text
  Draw color swatches with gtk.Snapshot vector paths instead of a
  16x16 pixel bitmap, including a slashed outline for none and a
  selection ring for the current color in the picker dialog. Update
  translation catalogs for the new strings.
  ```
- [`1cd7dc0`](https://github.com/ghostty-org/ghostty/commit/1cd7dc0e33520207a82a038c22c546344f8d7189) gtk: shorten tab color comments ([@edsarmiento](https://github.com/edsarmiento))
- [`9451230`](https://github.com/ghostty-org/ghostty/commit/9451230b4e60758b4b446d1de3a53f7ecabedd2c) gtk: address second tab color review ([@edsarmiento](https://github.com/edsarmiento))
- [`8de4824`](https://github.com/ghostty-org/ghostty/commit/8de4824a294d830471e13dbd1c8e05e1cd907092) gtk: add TabColor unit tests ([@edsarmiento](https://github.com/edsarmiento))
- [`36fcc8c`](https://github.com/ghostty-org/ghostty/commit/36fcc8cebd9a9ec4ebf0bef20eee5efdea02042b) gtk: use Adwaita accents and fix tab color review nits ([@edsarmiento](https://github.com/edsarmiento))
  ```text
  #14986
  
  Draw tab color swatches from adw.AccentColor instead of hardcoded
  RGB values, share the empty indicator texture fallback helper, and
  use a ToggleButton group so the selected swatch exposes a checked
  accessible state. Initialize graphene Point/Rect with struct
  literals so CI does not need a direct graphene link.
  ```
- [`dcf9c1a`](https://github.com/ghostty-org/ghostty/commit/dcf9c1aef65def805c16437fa297c118cc6f7157) gtk: simplify tab color selection UX ([@edsarmiento](https://github.com/edsarmiento))
- [`56de3f0`](https://github.com/ghostty-org/ghostty/commit/56de3f0f6786a3ff4f971d075a28f73409212983) i18n: refresh catalogs for tab color dialog ([@edsarmiento](https://github.com/edsarmiento))
  ```text
  Regenerate the translation template after rebasing onto main so the
  tab color strings and their source locations stay in sync with the code.
  ```
- [`5749a0f`](https://github.com/ghostty-org/ghostty/commit/5749a0f67469f5bbb50353bee2a1d0011b146396) font: stop runs at the last cell with text ([@teddytennant](https://github.com/teddytennant))
- [`7f8b1c9`](https://github.com/ghostty-org/ghostty/commit/7f8b1c956daa010c0687caeec307303dd212f246) font: trim runs in init with Cell.isBlank ([@teddytennant](https://github.com/teddytennant))
- [`6874ea6`](https://github.com/ghostty-org/ghostty/commit/6874ea6dd80e7b96f68c28ba4c6642b771ca5308) font: trim a trailing spacer head ([@teddytennant](https://github.com/teddytennant))
- [`65ad366`](https://github.com/ghostty-org/ghostty/commit/65ad366e36d773c4a54afebb78ee958ef43d6357) libghostty: keep mouse encoder last cell across syncs ([@mitchellh](https://github.com/mitchellh))
  ```text
  The mouse encoder now remembers the "last cell" state across option
  changes that don't impact it.
  
  This is important because we document and recommend that every mouse
  encoding you resync from terminal (so you get latest terminal modes).
  Even if nothing changed, this was dropping last cell state, meaning we
  were over-encoding mouse position in otherwise well-behaved programs.
  
  From a VT perspective, there's nothing WRONG about that, but it actually
  did cause a real bug: Codex expects a mouse click to behave as a
  back-to-back "press" then "release" event. I think that's a bug and I
  reported it upstream but this revealed this behavior because we'd do
  "press" then "motion" then "release."
  ```
- [`8411b95`](https://github.com/ghostty-org/ghostty/commit/8411b9551e65d92913ab7028318a981c0495d4cb) terminal: keep the kitty placeholder flag in partial row clones ([@jcollie](https://github.com/jcollie))
  ```text
  A partial clonePartialRowFrom took the source row's
  kitty_virtual_placeholder flag, so placeholders in the destination
  outside the copied range stopped rendering. This happens when
  insertLines or deleteLines with left and right margins move a row
  across a page boundary.
  
  Keep the flag if either row has it.
  ```
- [`74d1983`](https://github.com/ghostty-org/ghostty/commit/74d1983f27eb004ef442c8353bd703eba19c93b6) libghostty: keep mouse encoder last cell across syncs ([#15317](https://github.com/ghostty-org/ghostty/issues/15317)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  The mouse encoder now remembers the "last cell" state across option
  changes that don't impact it.
  
  This is important because we document and recommend that every mouse
  encoding you resync from terminal (so you get latest terminal modes).
  Even if nothing changed, this was dropping last cell state, meaning we
  were over-encoding mouse position in otherwise well-behaved programs.
  
  From a VT perspective, there's nothing WRONG about that, but it actually
  did cause a real bug: Codex expects a mouse click to behave as a
  back-to-back "press" then "release" event. I think that's a bug and I
  reported it upstream but this revealed this behavior because we'd do
  "press" then "motion" then "release."
  ```
- [`dc42b86`](https://github.com/ghostty-org/ghostty/commit/dc42b864e7ba365a91ce85e7b68c6e49cc9759aa) terminal: keep the kitty placeholder flag in partial row clones ([#15320](https://github.com/ghostty-org/ghostty/issues/15320)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  A partial clonePartialRowFrom took the source row's
  kitty_virtual_placeholder flag, so placeholders in the destination
  outside the copied range stopped rendering. This happens when
  insertLines or deleteLines with left and right margins move a row across
  a page boundary.
  
  Keep the flag if either row has it.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```
- [`7424140`](https://github.com/ghostty-org/ghostty/commit/74241405fe457d6a569a110cffe9d75a1c9a53b7) font: stop runs at the last cell with text ([#15288](https://github.com/ghostty-org/ghostty/issues/15288)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Background-only cells don't count as empty to `Cell.isEmpty`. Terminal
  apps that fill rows with their own background color (e.g. nvim's default
  scheme, most colorschemes, tmux status lines) get blank cells shaped all
  the way to the right edge. Now the trim stops at the last cell with
  text, and it's only computed once per row.
  
  `ghostty-bench +shaper-rows --mode=shape` on a captured nvim screen goes
  from 173 ms to 77 ms on an i7-11700K and 321 ms to 203 ms on an M1 Pro.
  
  *AI disclosure: I used Claude Opus 5.5 to draft the fix and to review
  it. I've read and understand all of it.*
  ```
- [`a447ff7`](https://github.com/ghostty-org/ghostty/commit/a447ff7d86ecf6c2e52779c0768e476d15d9e914) libghostty-vt: make GhosttyStyle a frozen 16-byte struct ([@mitchellh](https://github.com/mitchellh))
- [`49fbdaf`](https://github.com/ghostty-org/ghostty/commit/49fbdafd1df45dfc7e5e8034be03f3d0b89e50a2) libghostty-vt: set formatter options by key ([@mitchellh](https://github.com/mitchellh))
- [`742fc2f`](https://github.com/ghostty-org/ghostty/commit/742fc2f2e20f2a6f1a8db43b1268db3d85161360) libghostty-vt: one sized-struct rule for every sized struct ([@mitchellh](https://github.com/mitchellh))
- [`29bf7aa`](https://github.com/ghostty-org/ghostty/commit/29bf7aa9b4d5f8f464d9eb5d1809f9433759829d) cli: flush plain color list output ([#15073](https://github.com/ghostty-org/ghostty/issues/15073)) ([@jcollie](https://github.com/jcollie))
  ```text
  Flush stdout before returning so plain and piped color listings include
  all entries instead of ending mid-line
  
  `ghostty +list-colors --plain`
  
  <img width="1615" height="419" alt="image"
  src="https://github.com/user-attachments/assets/7d25e9b7-f22f-43df-9caa-bf343f909d14"
  />
  ```
- [`86aef72`](https://github.com/ghostty-org/ghostty/commit/86aef72a2c8e67c780867de2378b2fc4d6dcd9ca) libghostty-vt: zero and freeze the structs used for callbacks ([#15074](https://github.com/ghostty-org/ghostty/issues/15074)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  **This breaks the C ABI. This is all on purpose to stabilize the ABI to
  prep for a 1.0 stable libghostty-vt release.**
  
  A minor chage. Make sure that all structs sent via a callback are zeroed
  and that their size is frozen. If we change structs we can introduce new
  callback types instead of changing the prior callback signatures.
  ```
- [`f5a1a0f`](https://github.com/ghostty-org/ghostty/commit/f5a1a0fedd8762d490bc2951dc4b63a0f1b030e0) libghostty-vt: frozen value structs and one sized-struct rule ([#15075](https://github.com/ghostty-org/ghostty/issues/15075)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  **This breaks the C ABI. This is all on purpose to stabilize the ABI to
  prep for a 1.0 stable libghostty-vt release.**
  
  This adds a bunch of helpers and unifies our handling of sized structs
  throughout the libghostty C API. Previously, we had ~20 types with sized
  structs but only actually checked 2 of them! This PR also freezes a
  couple sized structs that didn't need a size.
  
  Along the way, the formatter's three option structs are gone.
  `ghostty_formatter_terminal_new` takes no options and we now use
  `ghostty_formatter_set` and `_get` like others.
  
  Also updated docs: a new "Sized Structs" section in vt.h explains the
  rule, and every sized struct links to it.
  
  **AI usage:** I implemented the helpers and had Opus mechanically verify
  and update all our call sites.
  ```
- [`6581a59`](https://github.com/ghostty-org/ghostty/commit/6581a593c68798cdd2c2cb77b7558747c65a0987) ci: add a release workflow for libghostty-vt ([@mitchellh](https://github.com/mitchellh))
- [`1a2cf06`](https://github.com/ghostty-org/ghostty/commit/1a2cf06dd1284f84bb28d87dbc3a055e97c93f42) docs: add a packaging guide for libghostty-vt ([@mitchellh](https://github.com/mitchellh))
  ```text
  libghostty-vt is about to get its own tagged releases, and distros
  need to be able to package it from the docs alone. PACKAGING.md only
  covered the app, with a short WebAssembly section for the library.
  
  PACKAGING-LIBGHOSTTY.md is a new, self-contained guide for packaging
  the library. It has its own accuracy warning, Zig version and minisign
  key so someone reading the library tarball never needs PACKAGING.md.
  It covers the release files on release.files.ghostty.org, the offline
  build with deps/libghostty-vt.txt, the installed files, the build
  options that matter for the library (including the only two -fsys
  options it uses, simdutf and highway), the 0.x rebuild rule and
  SONAME, package naming, pkg-config and CMake use, the third-party
  manifest and licenses, a smoke test, platform tiers, and the
  WebAssembly notes moved over from PACKAGING.md.
  
  It also calls out that the archive GitHub generates for a vt- tag is
  not a source tarball. It has no LIB_VERSION file, so `zig build` in it
  builds the app, not the library.
  
  PACKAGING.md stays the app's guide. It points library packagers at
  the new file, and its Zig version section now points at
  minimum_zig_version in build.zig.zon instead of a required_zig
  constant that no longer exists (and an example of Zig 0.14.0).
  
  The library tarball ships PACKAGING-LIBGHOSTTY.md and drops
  PACKAGING.md. dist/cmake/README.md now fetches the release tarball
  instead of main and links to the new guide instead of repeating it.
  vt.h replaces its "work in progress" warnings with the actual
  stability policy and an example runtime version check.
  ```
- [`281d341`](https://github.com/ghostty-org/ghostty/commit/281d34115fc300b4be121c01487550464d0eed9f) build: don't install the man page placeholder for libghostty-vt ([@mitchellh](https://github.com/mitchellh))
- [`e95bed6`](https://github.com/ghostty-org/ghostty/commit/e95bed63330cc921f3cf2fe3d14e024396b09d43) libghostty: release workflow and packaging guide for libghostty-vt ([#15076](https://github.com/ghostty-org/ghostty/issues/15076)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  This adds:
  
  - Release workflow for libghostty-vt via GitHub actions triggerd by a
  `vt-X.Y.Z` tag.
  - `PACKAGING-LIBGHOSTTY.md`, a packaging guide for libghostty-vt, copy
  and pasted and reworked for libghostty from PACKAGING.md
  
  **AI usage:** Opus wrote the YAML, I did the markdown.
  ```
- [`5ce2325`](https://github.com/ghostty-org/ghostty/commit/5ce2325ec623dfa192826521ca85f0dc0cf649b3) terminal: clear cursor pin garbage flag after resize ([@fornwall](https://github.com/fornwall))
  ```text
  Shrinking a screen without scrollback can erase the cursor's row, which
  marks the cursor pin as garbage. The pin moves to the active top-left but
  keeps the flag, so a Kitty image placed at the cursor copies it and is
  never drawn.
  ```
- [`44385f0`](https://github.com/ghostty-org/ghostty/commit/44385f07c33972e75087bf2343ec287a79d5ce7b) terminal/kitty: only target virtual placements from placeholders ([@fornwall](https://github.com/fornwall))
  ```text
  A Unicode placeholder naming a placement by ID matched any placement
  with that ID, so a pinned placement was drawn a second time at the
  placeholder cells. Kitty only accepts a virtual placement here.
  ```
- [`657e82d`](https://github.com/ghostty-org/ghostty/commit/657e82d1a34b3d01d53b04e4c040af364786cf53) libghostty-vt: INVALID=0 key enums, one cursor style and image layer enum ([@mitchellh](https://github.com/mitchellh))
  ````text
  Every key enum used with a `*_get` or `*_set` function now starts with
  `*_INVALID = 0`, and the existing keys shift up by one. A zeroed or
  uninitialized variable is never a real key, and passing INVALID returns
  `GHOSTTY_INVALID_VALUE`. This changes the number of every option in 13
  enums, including all of `GhosttyTerminalOption`, so bindings that
  hardcode option numbers must update. Every enumerator also has an
  explicit value now, so inserting one can't silently renumber the rest.
  
  Duplicate enums for the same concept are merged into `types.h`:
  
  - `GhosttyTerminalCursorStyle` and `GhosttyRenderStateCursorVisualStyle`
    become `GhosttyCursorStyle`.
  - `GhosttyRenderStateImageLayer` and `GhosttyKittyPlacementLayer` become
    `GhosttyImageLayer`. The placement iterator's layer option is now a
    bitmask so it can select more than one layer, and 0 or NULL means no
    filter:
  
  ```c
  uint32_t mask = GHOSTTY_IMAGE_LAYER_MASK_BELOW_TEXT |
                  GHOSTTY_IMAGE_LAYER_MASK_ABOVE_TEXT;
  ghostty_kitty_graphics_placement_iterator_set(
      iterator, GHOSTTY_KITTY_GRAPHICS_PLACEMENT_ITERATOR_OPT_LAYER, &mask);
  ```
  
  A few enumerators are renamed to match their type: the `_OPTION_` keys
  become `_OPT_` like every other key enum, `GHOSTTY_SCROLL_VIEWPORT_*`
  becomes `GHOSTTY_TERMINAL_SCROLL_VIEWPORT_*`, and
  `GHOSTTY_KITTY_IMAGE_DATA_*` becomes `GHOSTTY_KITTY_GRAPHICS_IMAGE_DATA_*`.
  ````
- [`796f09a`](https://github.com/ghostty-org/ghostty/commit/796f09a6f4bb1505e3b417c6d1db16cf74a14768) libghostty-vt: consistent setter names, results, and NULL defaults ([@mitchellh](https://github.com/mitchellh))
- [`9f09a05`](https://github.com/ghostty-org/ghostty/commit/9f09a053dbf2d3f533adfd5d812f08d70978bc51) libghostty-vt: one shape for every function that fills a caller buffer ([@mitchellh](https://github.com/mitchellh))
- [`6dc6cd9`](https://github.com/ghostty-org/ghostty/commit/6dc6cd92752b905e5d466bb319181319d2f38ee8) libghostty-vt: continuation size query succeeds when nothing is pending ([@mitchellh](https://github.com/mitchellh))
- [`03bd7e7`](https://github.com/ghostty-org/ghostty/commit/03bd7e76a0ea68fb2d5856b1bc3153135ebda91b) libghostty-vt: consistent key enums, signatures, and buffer shapes ([#15089](https://github.com/ghostty-org/ghostty/issues/15089)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  **This breaks the C ABI. This is a BIG ABI breaking PR. This is all on
  purpose to stabilize the ABI to prep for a 1.0 stable libghostty-vt
  release.**
  
  This is the last batch of signature and naming changes from the ABI
  review. After this, every key enum, setter, and buffer-filling function
  in libghostty-vt follows the same rules... so we'll have less churn.
  
  The rules this PR enforces:
  
  - Every key enum starts at `_INVALID = 0` and every enumerator has an
  explicit value. A zeroed struct never names a real key.
  - Option keys use `_OPT_`. There is one `GhosttyCursorStyle` and one
  `GhosttyImageLayer`, in types.h.
  - Setters are `_set`, never `_setopt`. NULL as the value resets the
  option to its documented default.
  - Anything that can fail returns `GhosttyResult`. String outputs are
  `GhosttyString`.
  - Every function that fills a caller buffer takes `uint8_t* buf, size_t
  buf_len, size_t* out_written` and returns `GhosttyResult`:
  `OUT_OF_SPACE` with the needed size when too small, NULL with 0 as a
  size query, `SUCCESS` with 0 when there is nothing to write.
  
  What changed for callers:
  
  | Before | After |
  | --- | --- |
  | Thirteen key enums without `_INVALID = 0` | `_INVALID = 0` inserted,
  every value shifted up by one |
  | `ghostty_{key,mouse}_encoder_setopt[_from_terminal]` |
  `ghostty_{key,mouse}_encoder_set[_from_terminal]` |
  | `GHOSTTY_SEARCH_OPT_SELECT_NEXT` and `_PREV` option keys |
  `ghostty_search_select_next()` and `_prev()` |
  | `bool ghostty_osc_command_data`, title as `const char**` |
  `GhosttyResult`, title as `GhosttyString*` |
  | `void ghostty_terminal_scroll_viewport` | `GhosttyResult`,
  `INVALID_VALUE` leaves the viewport alone |
  | `ghostty_sgr_attribute_tag(GhosttySgrAttribute)` | takes `const
  GhosttySgrAttribute*`, `UNSET` for NULL |
  | `const char* ghostty_key_event_get_utf8` | returns `GhosttyString` |
  | `char* buf` in the five `*_encode` functions | `uint8_t* buf` |
  | `ghostty_{key,mouse}_encoder_encode(…, char* out_buf, size_t
  out_buf_size, size_t* out_len)` | `(…, uint8_t* buf, size_t buf_len,
  size_t* out_written)` |
  | `size_t* out_len` in `ghostty_grid_ref_graphemes` and `_hyperlink_uri`
  | `size_t* out_written` |
  | `GRAPHEMES_BUF` key takes a bare `uint32_t*` | takes
  `GhosttyCodepointBuffer {ptr, cap, len}` |
  | Kitty `IMAGE_DATA_DATA_PTR` and `_DATA_LEN` | `IMAGE_DATA_PIXELS`
  (`GhosttyString`) and `_EXPECTED_LEN` |
  | Placement iterator `LAYER` filter takes an enum | takes a `uint32_t`
  mask of `GHOSTTY_IMAGE_LAYER_MASK_*` |
  | `ghostty_terminal_paste(…, bool* out_written)` | `bool* out_pasted` |
  | Scrollback limit NULL rejected | NULL is the 10 KB default, `SIZE_MAX`
  is unlimited |
  | Scroll-viewport tags `GHOSTTY_SCROLL_VIEWPORT_*` |
  `GHOSTTY_TERMINAL_SCROLL_VIEWPORT_*` |
  ```
- [`e9b6108`](https://github.com/ghostty-org/ghostty/commit/e9b6108f3895543d24625630593b7987e794a48e) libghostty-vt: version the ELF exports, add GHOSTTY_DEPRECATED ([@mitchellh](https://github.com/mitchellh))
- [`18365c6`](https://github.com/ghostty-org/ghostty/commit/18365c6fefd43ec6337b0e71c83d20c62b48c494) libghostty-vt: key and mouse event accessors report NULL ([@mitchellh](https://github.com/mitchellh))
- [`5af2876`](https://github.com/ghostty-org/ghostty/commit/5af2876e9a73c9422fed52f905ec5913fa417fb7) libghostty-vt: export every symbol in every build ([@mitchellh](https://github.com/mitchellh))
- [`ad89e75`](https://github.com/ghostty-org/ghostty/commit/ad89e75cc5278da9a7594eb3d2d58687397c00a8) example: set the unshifted codepoint in c-vt-encode-key ([@mitchellh](https://github.com/mitchellh))
- [`ee5d0f6`](https://github.com/ghostty-org/ghostty/commit/ee5d0f668c8f7410bdba56fa20b379e080fba68f) libghostty-vt: version the ELF exports, one symbol set for every build ([#15091](https://github.com/ghostty-org/ghostty/issues/15091)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  **This breaks the C ABI. This is all on purpose to stabilize the ABI to
  prep for a 1.0 stable libghostty-vt release.**
  
  - Linux and FreeBSD shared libraries now export only `ghostty_*`, under
  a `GHOSTTY_VT_0` version node, via `src/terminal/c/ghostty-vt.map`.
  - `GHOSTTY_DEPRECATED(msg)` in types.h, so we can mark functions
  deprecated after 1.0 with the replacement named in the warning. Nothing
  uses it yet.
  - Headers compile under `-Wpedantic -Werror` as C11, C23 and C++17.
  - Every symbol is exported in every build. Unsupported functions now
  return `GHOSTTY_UNSUPPORTED`. Features can now be queried from build
  info APIs.
  - Key and mouse event accessors ABI changes: the remaining void setters,
  both `_set_from_terminal` functions and `ghostty_mouse_encoder_reset`
  return `GhosttyResult`; `ghostty_key_event_set_utf8` takes a
  `GhosttyString`; `ghostty_mouse_event_get_button` returns
  `GhosttyResult` with `GHOSTTY_NO_VALUE` when no button is set; and no
  accessor dereferences a NULL event any more (it was UB in ReleaseFast).
  ```
- [`76329e5`](https://github.com/ghostty-org/ghostty/commit/76329e5ad9731a74587bc6536ea308d33ad09149) terminal: clear cursor pin garbage flag after resize ([#15085](https://github.com/ghostty-org/ghostty/issues/15085)) ([@mitchellh](https://github.com/mitchellh))
  ````text
  Shrinking a screen without scrollback can erase the cursor's row, which
  marks the cursor pin as garbage.
  
  A Kitty image then placed at the cursor copies that flag and is never
  drawn. The flag is now cleared after resize. Seems to be a regression
  from #14838.
  
  To reproduce, run this and shrink the window when prompted:
  
  ```sh
  # Enter the alt screen and print an 'x' on the bottom row, so that
  # shrinking the window pushes rows off the top. Then move home; the
  # echo below leaves the cursor on row 2.
  printf '\e[?1049h\e[999;1Hx\e[H'
  echo 'Alt screen ready. Shrink the window by at least 2 rows within 5 seconds.'
  sleep 5
  # Transmit a red Kitty image, 1 cell high and 8 cells wide:
  printf '\e_Ga=T,f=24,s=1,v=1,c=8,r=1,q=2;/wAA\e\\'
  echo 'Image sent: expect a red bar to the left. Exiting in 5 seconds.'
  sleep 5
  printf '\e[?1049l'
  echo 'Back on the normal screen. Reproducer finished.'
  ```
  
  - Before this PR: no image appears.
  - After this PR: a red bar appears at the top-left.
  
  AI disclosure: Initially created using Opus 5.5 through Claude Code.
  ````
- [`383a6f6`](https://github.com/ghostty-org/ghostty/commit/383a6f6ae344998bc637025330ffab69aed0c0fe) terminal/kitty: find the newest numbered image by transmission ([@fornwall](https://github.com/fornwall))
  ```text
  Number lookups ranked images by generation, which changes whenever an
  animation shows another frame, so a playing animation could take over
  the number from a newer image. Rank by the transmission stamp instead.
  ```
- [`9b4a007`](https://github.com/ghostty-org/ghostty/commit/9b4a0076d246cdb36d589be7dd3f14a6079e7d7f) cli: explicitly install terminfo to ~/.terminfo on ssh remote host ([@database64128](https://github.com/database64128))
  ```text
  By default tic installs terminfo into /usr/share/terminfo, which can
  cause file conflicts with the system package manager.
  
  To fix that, explicitly specify the output directory we just created
  to avoid modifying /usr/share/terminfo/.
  
  For #15031
  ```
- [`081a587`](https://github.com/ghostty-org/ghostty/commit/081a5871ee93952a973005f10124d3105d4947cd) i18n: Update Dutch translations ([#15037](https://github.com/ghostty-org/ghostty/issues/15037)) ([@trag1c](https://github.com/trag1c))
  ```text
  Add missing Dutch translations for command palette strings.
  ```
- [`8474e94`](https://github.com/ghostty-org/ghostty/commit/8474e9421ed3d5ee10bc98d5b910f1b483cb24bf) build: load only the packages libghostty-vt compiles ([@mitchellh](https://github.com/mitchellh))
- [`fd5e90e`](https://github.com/ghostty-org/ghostty/commit/fd5e90e8c5de3821a8b99558941dc790de5b817a) libghostty: publish a dependency tarball for offline builds ([@mitchellh](https://github.com/mitchellh))
- [`34afe11`](https://github.com/ghostty-org/ghostty/commit/34afe119fcf41989c9dce939894974a7551c16bb) mirror deps ([@mitchellh](https://github.com/mitchellh))
- [`5255e48`](https://github.com/ghostty-org/ghostty/commit/5255e48b6ad831800fad495ec0f2879ed8c89ef0) libghostty: publish a dependency tarball with each libghostty-vt release ([#15095](https://github.com/ghostty-org/ghostty/issues/15095)) ([@mitchellh](https://github.com/mitchellh))
  ````text
  This continues the work toward tagged libghostty-vt releases. This PR:
  
  - Library builds now only load the Zig packages the library compiles.
  Previously a `-Demit-lib-vt` build also fetched zlib, pixels,
  iterm2_themes and zigimg, which are app-only. The library dependency
  list goes from 9 packages to 5.
  - vaxis is bumped so zigimg can be lazy again (the commit vaxis pinned
  was no longer reachable upstream).
  - uucode moves to the commit vaxis pins so there is one copy.
  - Each release now publishes `libghostty-vt-X.Y.Z-deps.tar.gz` next to
  the source tarball. It contains the five packages already unpacked, so a
  packager builds with no network and no Zig fetch step:
  
  ```
  tar -xzf libghostty-vt-0.1.0.tar.gz
  tar -xzf libghostty-vt-0.1.0-deps.tar.gz
  cd libghostty-vt-0.1.0
  zig build --system ../libghostty-vt-0.1.0-deps
  ```
  
  - `zig build dist-deps -Demit-lib-vt` builds that tarball reproducibly
  and verifies its contents against the hashes in `deps/packages.json`.
  - The release workflow builds, signs and publishes the deps tarball,
  lists it in `SHA256SUMS`, and `verify-offline` now builds from the two
  release tarballs alone, which is the exact procedure the packaging guide
  documents.
  - All dependencies this touches are mirrored on
  `deps.files.ghostty.org`.
  
  **AI usage:** Opus did the build plumbing, the workflow changes and the
  dependency gating stuff. I reviewed, directed the dependency approach
  and wrote the markdown.
  ````
- [`1da2e16`](https://github.com/ghostty-org/ghostty/commit/1da2e165bfc677cb3bd1cc32540941a6b0f8beb6) ci: check the libghostty-vt ABI with abidiff ([@mitchellh](https://github.com/mitchellh))
- [`c757567`](https://github.com/ghostty-org/ghostty/commit/c757567e433fb51263afa2903ef67ae9f2acf9d2) ci: build a Zig dependent with the macOS SDK and test the Windows install layout ([@mitchellh](https://github.com/mitchellh))
- [`97f422f`](https://github.com/ghostty-org/ghostty/commit/97f422fa2464c4770d1d4919d39cfb33da571b79) terminal/kitty: find the newest numbered image by transmission ([#15094](https://github.com/ghostty-org/ghostty/issues/15094)) ([@mitchellh](https://github.com/mitchellh))
  ````text
  In the [Kitty graphics
  protocol](https://sw.kovidgoyal.net/kitty/graphics-protocol/), clients
  can refer to images by a non-unique [image
  number](https://sw.kovidgoyal.net/kitty/graphics-protocol/#requesting-image-ids-from-the-terminal),
  and commands using a number act on the newest image with that number.
  
  Image lookup treated an
  [animation](https://sw.kovidgoyal.net/kitty/graphics-protocol/#animation)
  as new again each time it showed another frame, so a playing animation
  could take over the number from an image transmitted after it.
  
  Run the below script to reproduce:
  
  ```sh
  # Start an animation using number 7:
  printf '\e_Ga=T,q=2,I=7,f=24,s=1,v=1,c=8,r=4;/wAA\e\\'
  printf '\e_Ga=f,q=2,I=7,f=24,s=1,v=1,z=100;AP8A\e\\'
  printf '\e_Ga=a,q=2,I=7,s=3\e\\'
  # Transmit (but do not display) a blue image with number 7:
  printf '\e_Ga=t,q=2,I=7,f=24,s=1,v=1;AAD/\e\\'
  # Let the animation advance:
  sleep 1
  # Display the last transmitted image with number 7:
  printf '\e_Ga=p,q=2,I=7,c=8,r=4\e\\'
  ```
  
  - Before this PR: a second green square appears, showing the animation
  again.
  - After this PR: a blue square appears next to the green one, as in
  Kitty.
  
  AI disclosure: Initially created using Opus 5.5 through Claude Code.
  ````
- [`c412a31`](https://github.com/ghostty-org/ghostty/commit/c412a31994e55e05c58c5c540dd2adf4b71f7f96) terminal/kitty: only target virtual placements from placeholders ([#15086](https://github.com/ghostty-org/ghostty/issues/15086)) ([@mitchellh](https://github.com/mitchellh))
  ````text
  In the [Kitty graphics
  protocol](https://sw.kovidgoyal.net/kitty/graphics-protocol/), showing
  an image on screen creates a placement, which can be given a placement
  ID.
  
  A normal placement is drawn at the cursor. A virtual placement (`U=1`)
  draws nothing by itself. Instead, the image appears wherever the
  application prints [Unicode
  placeholders](https://sw.kovidgoyal.net/kitty/graphics-protocol/#unicode-placeholders),
  which are text cells that name an image and optionally a placement.
  
  A placeholder that names a placement ID matched any placement with that
  ID, not only virtual ones. [Kitty requires a virtual placement
  here](https://github.com/kovidgoyal/kitty/blob/3e4ffc10989170c9c57eacba15ba084e6d14893b/kitty/graphics.c#L1272-L1280),
  which the spec implies but does not state outright.
  
  To reproduce, run this. The first line displays a red square using a
  normal placement, and the second references that placement from Unicode
  placeholders:
  
  ```sh
  printf '\e_Gq=2,a=T,f=24,s=1,v=1,i=1,p=1,c=2,r=1;/wAA\e\\\n\n'
  printf '\e[38;5;1;58;5;1m\xf4\x8e\xbb\xae\xf4\x8e\xbb\xae\e[m\n'
  ```
  
  - Before this PR: a second red square appears two rows below the first,
  since the normal placement was successfully referenced from the Unicode
  placeholders.
  - After this PR: only the first square appears, since normal placements
  can no longer be referenced from Unicode placeholders, as in Kitty.
  
  AFAIK very unlikely to actually hit this behaviour difference in
  practice (unless deliberately targeting this), so this is more of a
  small conformance fix rather than a bug fix affecting users. But IMHO
  these small inconstencies adds up, and it would be nice if kitty
  graphics evolves into a standard stable protocol implemented identically
  in multiple terminals.
  
  AI disclosure: Initially created using Opus 5.5 through Claude Code.
  ````
- [`e607b9e`](https://github.com/ghostty-org/ghostty/commit/e607b9e9726d66a46f521f7a33f524b469501f9d) ci: strip symbol versions in the ABI export list ([@mitchellh](https://github.com/mitchellh))
- [`6ba2c2b`](https://github.com/ghostty-org/ghostty/commit/6ba2c2b27065e2825745bbb78e7ad5f0b68e1690) app: add window theme switching action ([@jparise](https://github.com/jparise))
  ```text
  Add an app-scoped set_window_theme action with system, light, and dark
  values so appearance can be changed from keybindings and generated
  command palette entries. Previously these controls had no shared action
  and were unavailable across application runtimes.
  
  Apply the action as a session override through NSAppearance on macOS and
  AdwStyleManager on GTK. Keep overrides across config reloads, matching
  the existing window-decoration override behavior, without persisting
  configuration.
  
  GTK now also applies window-theme on config reload, so changes take
  effect live instead of only at startup. While an override is active,
  the window-theme=ghostty runtime CSS is omitted so terminal colors don't
  stay pinned over the selected appearance.
  
  See #7221
  ```
- [`4a59fd2`](https://github.com/ghostty-org/ghostty/commit/4a59fd20afed05f3a4799c8d3d70aac4b431de01) i18n: update window theme action catalogs ([@jparise](https://github.com/jparise))
  ```text
  Regenerate the translation template and catalogs after adding command
  palette labels and descriptions for set_window_theme. Previously these
  messages were absent, preventing translators from localizing the new
  appearance commands.
  ```
- [`dce5a94`](https://github.com/ghostty-org/ghostty/commit/dce5a9464a25b946cc945ebd99c93441cd7a1e9c) app: add config value to set_window_theme ([@jparise](https://github.com/jparise))
  ```text
  An override from set_window_theme could only be replaced by another
  override. The existing system value isn't an undo because it differs
  from a configured dark, light, auto, or ghostty window-theme, so the
  only way back to the configured appearance was to restart.
  
  Add a config value that clears the override and returns to the
  configured window-theme, along with a matching command palette entry.
  On macOS this clears the appearance override. On GTK the override now
  defaults to config and syncStyleManager resolves it, so the action and
  config changes share one path.
  
  Overrides still persist across config reloads rather than being cleared
  by them. A theme change triggers a soft reload, and hard reloads also
  come from SIGUSR2 and the config errors dialog, so a reload is a poor
  way to undo an override. This also matches how font size adjustments
  and window decoration overrides behave.
  
  See #7221
  ```
- [`8b27b66`](https://github.com/ghostty-org/ghostty/commit/8b27b66f3b20f353743895be28f521eb72137c6f) gtk: follow the system for conditional themes ([@jparise](https://github.com/jparise))
  ```text
  Applying window-theme on config changes made it possible to recurse
  without bound. With window-theme=ghostty and light and dark themes whose
  backgrounds are the opposite of their slots, on a system with no color
  scheme preference, each scheme change triggers a soft reload that swaps
  the background, which selects the other scheme again. window-theme=auto
  avoids this because it already becomes system when the themes differ.
  
  Skipping setColorScheme for an unchanged scheme wouldn't help because
  libadwaita already does that and the computed scheme alternates on every
  pass. Instead, auto and ghostty now follow the system when a conditional
  theme is in use rather than deriving the scheme from a background color
  that depends on it.
  
  See #14208
  ```
- [`27eb594`](https://github.com/ghostty-org/ghostty/commit/27eb594d2aaaa6755a688a5a23f83e2b4342e196) libghostty: test ABI in CI ([#15096](https://github.com/ghostty-org/ghostty/issues/15096)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  This PR adds automated ABI checking using
  [libabigail](https://sourceware.org/libabigail/) to CI. This doesn't
  actually compare anything yet because I haven't frozen the ABI, but
  soon!
  
  **AI usage:** Opus wrote the YAML and the ABI check script. I wrote the
  markdown and the idea/policy.
  ```
- [`6283611`](https://github.com/ghostty-org/ghostty/commit/6283611ddf8d6d4a55c323b897428bd83b6ad5cc) cli: verify xterm-ghostty resolves after ssh install ([@jparise](https://github.com/jparise))
  ```text
  Installing to ~/.terminfo doesn't guarantee the entry is usable. ncurses
  skips $HOME/.terminfo for root when built with --disable-root-environ,
  as Arch's package is. Previously, tic installed into the system terminfo
  directory as root, so that case worked by overwriting package-owned
  files. With an explicit output directory, the install would succeed but
  xterm-ghostty wouldn't resolve, and the host would be cached as set up.
  
  Check the entry with infocmp after installing. If it doesn't resolve,
  the install fails and the session falls back to xterm-256color without
  caching the host.
  
  Also drop the mkdir. tic creates its output directory itself.
  
  See #15031, #15061
  ```
- [`64c83cc`](https://github.com/ghostty-org/ghostty/commit/64c83cc2e1aadde92ddea0afdc8cdc87905e3e25) libghostty-vt: freeze the callback payload structs ([@mitchellh](https://github.com/mitchellh))
- [`de2dfde`](https://github.com/ghostty-org/ghostty/commit/de2dfded37eb3dbf84e1aece3ac4062bfc542cf9) libghostty-vt: type the keys and callbacks in the type manifest ([@mitchellh](https://github.com/mitchellh))
- [`6b6d0ee`](https://github.com/ghostty-org/ghostty/commit/6b6d0eec6cdbe10c095079f93fc63a73931a09cc) libghostty-vt: type the remaining key enums in the type manifest ([@mitchellh](https://github.com/mitchellh))
- [`b54f31f`](https://github.com/ghostty-org/ghostty/commit/b54f31f825a2988841e0593c03f03e708dbb31be) libghostty-vt: document threads and output buffers ([@mitchellh](https://github.com/mitchellh))
- [`12206bf`](https://github.com/ghostty-org/ghostty/commit/12206bfb8dd18aa76f563c613b52c3cc89f182c3) libghostty-vt: remove the selection format functions ([@mitchellh](https://github.com/mitchellh))
- [`fdedeba`](https://github.com/ghostty-org/ghostty/commit/fdedebade075d8189b7a68946eddf35dfb171e6d) libghostty-vt: fail CI on ABI changes that aren't additions ([@mitchellh](https://github.com/mitchellh))
- [`bbccbb5`](https://github.com/ghostty-org/ghostty/commit/bbccbb5465d99d1b7441cd7ca1f6bee76e7c88bc) app: add window theme switching action ([#14208](https://github.com/ghostty-org/ghostty/issues/14208)) ([@jparise](https://github.com/jparise))
  ```text
  Add an app-scoped set_window_theme action with dark, light, and system
  values so appearance can be changed from keybindings and generated
  command palette entries. Previously these controls had no shared action
  and were unavailable across application runtimes.
  
  Apply the action as a session override through NSAppearance on macOS and
  AdwStyleManager on GTK. Keep overrides across config reloads, matching
  the existing window-decoration override behavior, without persisting
  configuration.
  
  See #7221
  ```
- [`66af4c7`](https://github.com/ghostty-org/ghostty/commit/66af4c7458db7e19ae7adb44aa7054879be58b6b) libghostty-vt: freeze callback payloads, type the manifest, gate more of the ABI in CI ([#15098](https://github.com/ghostty-org/ghostty/issues/15098)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  **This breaks the C ABI. This is all on purpose to stabilize the ABI to
  prep for a 1.0 stable libghostty-vt release.**
  
  This is the last planned round of breaking changes. After this, the
  headers are in their 1.0 shape and the remaining work only adds to them.
  
  Breaking changes:
  
  - The six structs the library passes to callbacks no longer start with a
  `size` field and are now frozen: `GhosttyClipboardWrite`,
  `GhosttyClipboardRead`, `GhosttyTerminalDesktopNotification`,
  `GhosttyTerminalProgressReport`, `GhosttyTerminalProgramStatus` and
  `GhosttyTerminalSemanticPrompt`. A size on a struct the library produces
  leaves the version check to the app. New data will arrive through a new
  option with a new struct. The clipboard reply structs are inputs and
  stay sized.
  - `ghostty_terminal_selection_format_buf`,
  `ghostty_terminal_selection_format_alloc` and
  `GhosttyTerminalSelectionFormatOptions` are removed. They duplicated the
  formatter. Use a `GhosttyFormatter` with
  `GHOSTTY_FORMATTER_OPT_SELECTION`, and read the active selection with
  `GHOSTTY_TERMINAL_DATA_SELECTION`.
  - Six internal `ghostty_simd_*` and `ghostty_hwy_*` symbols are no
  longer exported. No header ever declared them.
  
  Additions:
  
  - `ghostty_type_json` now gives every key of every key enum a direction
  and the type its `void *` points at, and describes every callback
  typedef with its parameters and return type. That covers 27 key enums,
  287 keys and 27 callbacks.
  - `vt.h` documents the output buffer convention and the thread model.
  - `zig build test-lib-vt-abi` compares the built library to goldens in
  `src/terminal/c/abi/`: a type manifest per target and the list of public
  functions. It fails on anything that isn't an addition. CI runs it for
  Linux, macOS and WebAssembly, which covers the targets the `abi-check`
  job can't. `zig build update-lib-vt-abi` records an intentional
  addition.
  - `search` joins the feature matrix in CI.
  
  | Struct | 64-bit | wasm32 |
  | --- | --- | --- |
  | `GhosttyClipboardWrite` | 72 → 64 | 36 → 32 |
  | `GhosttyClipboardRead` | 80 → 72 | 40 → 36 |
  | `GhosttyTerminalDesktopNotification` | 40 → 32 | 20 → 16 |
  | `GhosttyTerminalProgressReport` | 16 → 8 | 12 → 8 |
  | `GhosttyTerminalProgramStatus` | 88 → 80 | 48 → 44 |
  | `GhosttyTerminalSemanticPrompt` | 56 → 48 | 36 → 32 |
  
  **AI usage:** Fable planned, Opus did the YAML and scripting, I did the
  Zig stuff and markdown and review.
  ```
- [`de4bc49`](https://github.com/ghostty-org/ghostty/commit/de4bc494a5d7bb5747bf8cc76b4a31bd033628e2) i18n: updated Latvian translations ([@EriksRemess](https://github.com/EriksRemess))
  ```text
  Translations for the command palette's Focus and Untitled labels, new appearance commands and descriptions.
  ```
- [`6095e27`](https://github.com/ghostty-org/ghostty/commit/6095e277a52fb98286a4660520fa189c51a87ec9) pkg: build simdutf, highway, and wuffs with hidden visibility ([@mitchellh](https://github.com/mitchellh))
  ```text
  When we build them, these are only ever statically linked into our
  binaries. We should not be exporting their symbols ever.
  ```
- [`c445f44`](https://github.com/ghostty-org/ghostty/commit/c445f448a7b0e409e71264ca10b302305a62f696) pkg: build simdutf, highway, and wuffs with hidden visibility ([#15102](https://github.com/ghostty-org/ghostty/issues/15102)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  When we build them, these are only ever statically linked into our
  binaries. We should not be exporting their symbols ever.
  ```
- [`4441aab`](https://github.com/ghostty-org/ghostty/commit/4441aabcafd673314b0667177905726680d9f8ba) terminal/kitty: evict the oldest image by transmission ([@fornwall](https://github.com/fornwall))
  ```text
  Eviction ranked images by generation, which changes whenever an
  animation shows another frame, so a playing animation outlived images
  transmitted after it. Images advanced in the same tick were also ordered
  by hash map iteration. Rank by the transmission stamp instead.
  ```
- [`8a5d14b`](https://github.com/ghostty-org/ghostty/commit/8a5d14bd05f8eab80e00ff24a304092c549c9f9b) i18n: updated Latvian translations ([#15100](https://github.com/ghostty-org/ghostty/issues/15100)) ([@trag1c](https://github.com/trag1c))
  ```text
  Translations for the command palette's Focus and Untitled labels, new
  appearance commands and descriptions.
  ```
- [`db663e0`](https://github.com/ghostty-org/ghostty/commit/db663e0755ef2efcc8dd4ba5c8b7f3f25b5914b0) Update VOUCHED list ([#15106](https://github.com/ghostty-org/ghostty/issues/15106)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15064#discussioncomment-19437280)
  from @bo2themax.
  
  Vouch: @sm010422
  ```
- [`16f5674`](https://github.com/ghostty-org/ghostty/commit/16f5674dc3eaeee9575d2b729255f2fe0993ece3) Update VOUCHED list ([#15107](https://github.com/ghostty-org/ghostty/issues/15107)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15007#discussioncomment-19437535)
  from @bo2themax.
  
  Vouch: @jin-eden
  ```
- [`020a0a0`](https://github.com/ghostty-org/ghostty/commit/020a0a0998e084d457cf3d1604fb62de4647525f) terminal: find style runs with one scan in RowBuilder.scan ([@arc-source-coder](https://github.com/arc-source-coder))
  ```text
  `RowBuilder.scan` previously handled each kind of special cell separately,
  each with its own run scan. Rows with frequent style changes paid for failed
  group comparisons of plain cells and styled runs every one or two cells.
  
  Use `Mask.eqlEnd` to find both plain and styled runs. It checks the next
  cell individually before comparing whole groups. Rows with graphemes
  get a separate scan specialization, while the common version is inlined.
  
  Background color cells no longer produce style runs: their color is
  stored in the cell, and `RenderState.Cell.style` is undefined for cells
  with the default style ID. This also removes the need for `Mask.eqlExact`.
  
  `Mask.eql` now ORs the differences together and checks the masked bits
  once to avoid emulated 64-bit lane comparisons on baseline x86-64.
  
  ## Benchmarks
  
  `ghostty-bench +screen-clone` on Windows x86-64:
  
  | Input         | Size   | Mode          | main (ms)     | This PR (ms) | Speedup |
  | ------------- | ------ | ------------- | ------------- | ------------ | ------- |
  | DOOM-fire-zig | 160x50 | render-locked | 1314.9 ± 48.0 | 434.9 ± 23.6 | 3.02x   |
  | DOOM-fire-zig | 160x50 | render        | 1622.0 ± 44.2 | 743.4 ± 18.9 | 2.18x   |
  | dense_cells   | 160x50 | render-locked | 1593.7 ± 13.5 | 467.8 ± 7.5  | 3.41x   |
  | dense_cells   | 160x50 | render        | 1969.7 ± 27.4 | 858.4 ± 15.1 | 2.29x   |
  | styled-heavy  | 120x80 | render        | 245.5 ± 5.6   | 211.1 ± 4.5  | 1.16x   |
  | styled-heavy  | 120x80 | render-scroll | 361.4 ± 8.9   | 333.6 ± 9.7  | 1.08x   |
  ```
- [`2c76f29`](https://github.com/ghostty-org/ghostty/commit/2c76f29972dad21d3f2cc0efde2517a6fa8fed56) cli: explicitly install terminfo to ~/.terminfo on ssh remote host ([#15061](https://github.com/ghostty-org/ghostty/issues/15061)) ([@jparise](https://github.com/jparise))
  ```text
  By default `tic` installs terminfo into `/usr/share/terminfo`, which can
  cause file conflicts with the system package manager.
  
  To fix that, explicitly specify the output directory we just created to
  avoid modifying `/usr/share/terminfo/`.
  
  For #15031
  ```
- [`3c3f331`](https://github.com/ghostty-org/ghostty/commit/3c3f33121a9be2389584db716248dbf0fa0439a6) cli: run the ssh terminfo install under sh ([@jparise](https://github.com/jparise))
  ```text
  ssh passes the remote command to the user's login shell, and the
  install script assumed POSIX syntax. Under tcsh, nushell, or elvish it
  failed to parse, so the install never succeeded, the host was never
  cached, and every connection retried it and printed a parse error
  before falling back to xterm-256color.
  
  The `command -v tic` check is gone too. It only kept fish from printing
  its own unknown-command error, and fish no longer runs the script.
  
  We also no longer need explicit error codes and can instead rely on `sh
  -c` exiting with the status of the last command.
  ```
- [`de202be`](https://github.com/ghostty-org/ghostty/commit/de202be94a418b56136d8075eb4b768672ad9f18) terminal: keep triple-click selection over blank lines ([@arc-source-coder](https://github.com/arc-source-coder))
  ```text
  Dragging a triple-click selection over a blank row clears the
  selection until the pointer reaches another row with content.
  
  Fall back to the untrimmed line at the drag point, matching the
  existing behavior at the click point.
  ```
- [`1fa19fa`](https://github.com/ghostty-org/ghostty/commit/1fa19fa3e9f73e49bd231de4995a1ecfecda7afd) terminal/kitty: evict the oldest image by transmission ([#15103](https://github.com/ghostty-org/ghostty/issues/15103)) ([@mitchellh](https://github.com/mitchellh))
  ````text
  The [Kitty graphics
  protocol](https://sw.kovidgoyal.net/kitty/graphics-protocol/) has a
  [storage
  quota](https://sw.kovidgoyal.net/kitty/graphics-protocol/#image-persistence-and-storage-quotas):
  older images are evicted to make space for newer images.
  
  Image eviction treated an
  [animation](https://sw.kovidgoyal.net/kitty/graphics-protocol/#animation)
  as new again each time it showed another frame, so a playing animation
  outlived images transmitted after it.
  
  #15094 fixed the same problem for image numbers - this PR fixes it for
  eviction.
  
  To reproduce, start with `ghostty --image-storage-limit=12` and run the
  below script:
  
  ```sh
  # Start a green animation:
  printf '\e_Ga=T,q=2,i=1,f=24,s=1,v=1,c=8,r=4;/wAA\e\\'
  printf '\e_Ga=f,q=2,i=1,f=24,s=1,v=1,z=100;AP8A\e\\'
  printf '\e_Ga=a,q=2,i=1,s=3\e\\'
  # Show a blue image:
  printf '\e_Ga=T,q=2,i=2,f=24,s=1,v=1,c=8,r=4;AAD/\e\\'
  # Let the animation advance:
  sleep 1
  # Show a yellow image, going over the quota:
  printf '\e_Ga=T,q=2,i=3,f=24,s=1,v=1,c=8,r=4;//8A\e\\'
  ```
  
  - Before this PR: the newer blue image disappears, leaving the older
  green animation.
  - After this PR: the older green animation disappears, as in Kitty
  (checked using larger images to hit kitty fixed quota).
  
  AI disclosure: Initially created using Opus 5.5 through Claude Code.
  ````
- [`53e5514`](https://github.com/ghostty-org/ghostty/commit/53e55147bbbb0157672dac0228aa7744e881f1fa) terminal: keep triple-click selection over blank lines ([#15113](https://github.com/ghostty-org/ghostty/issues/15113)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Dragging a triple-click selection over a blank row currently clears the
  selection until the pointer reaches another row with content.
  
  This falls back to selecting the untrimmed line when the drag point is
  on a blank row, matching the existing behavior at the click point.
  
  To reproduce, run `printf 'alpha beta\n\nthree four\n'`, triple-click
  `alpha`, and drag down over the blank line. The selection should extend
  through it instead of disappearing.
  
  AI disclosure: Developed with Claude Code (Opus 5.5).
  ```
- [`7188495`](https://github.com/ghostty-org/ghostty/commit/7188495aaf805d028b26c81aca61c432b2009798) fix(i18n/id_ID): update Bahasa Indonesia translation ([@clavinjune](https://github.com/clavinjune))
- [`3c3a887`](https://github.com/ghostty-org/ghostty/commit/3c3a8873ef0ea7843f1712a40b37c671f565f2a9) doxygen: fix the configuration and keep the build free of warnings ([@mitchellh](https://github.com/mitchellh))
- [`56919d3`](https://github.com/ghostty-org/ghostty/commit/56919d3ffd0981d52110b8d036dc3743b23ef6bb) doxygen: register every C example and rename c-vt to c-vt-osc ([@mitchellh](https://github.com/mitchellh))
- [`f21f400`](https://github.com/ghostty-org/ghostty/commit/f21f40018791bd30fe0ecfc7d104dd556226faf7) doxygen: nest the API reference and describe every topic ([@mitchellh](https://github.com/mitchellh))
- [`5acbc10`](https://github.com/ghostty-org/ghostty/commit/5acbc10ebf84ccb7a9b2d7daf1784f2b3262d74d) doxygen: move the API conventions out of the main page ([@mitchellh](https://github.com/mitchellh))
- [`6f41fba`](https://github.com/ghostty-org/ghostty/commit/6f41fbaad44e8356abfef9881d10ef0d820ecd7d) doxygen: write the Examples page and fix example names and READMEs ([@mitchellh](https://github.com/mitchellh))
- [`3a73ef5`](https://github.com/ghostty-org/ghostty/commit/3a73ef54201efa01760013c8bc6ece70075dfed7) doxygen: move the terminal guides out of the reference pages ([@mitchellh](https://github.com/mitchellh))
- [`2bc37a0`](https://github.com/ghostty-org/ghostty/commit/2bc37a0eea6a2e5da08367e62e0f2b2a2e385938) doxygen: write the main page and Getting Started ([@mitchellh](https://github.com/mitchellh))
- [`7341454`](https://github.com/ghostty-org/ghostty/commit/7341454308f2b8a564a7540ffa6de2d7cd0d6c85) doxygen: move the rendering and image guides out of the reference pages ([@mitchellh](https://github.com/mitchellh))
- [`51bff35`](https://github.com/ghostty-org/ghostty/commit/51bff35a73097f105078f9566604c265b773ee1c) doxygen: move the input, grid, selection, search and snapshot guides out of the reference pages ([@mitchellh](https://github.com/mitchellh))
- [`9a0cb21`](https://github.com/ghostty-org/ghostty/commit/9a0cb21428205711aa4982089109e919704b1aee) doxygen: give every topic page the same short intro ([@mitchellh](https://github.com/mitchellh))
- [`ba66391`](https://github.com/ghostty-org/ghostty/commit/ba66391955118c3bddee80bccb08348f0fe149d9) doxygen: wrap the markdown pages at 80 columns ([@mitchellh](https://github.com/mitchellh))
- [`d1ce0c4`](https://github.com/ghostty-org/ghostty/commit/d1ce0c46573472d6f961d8b04a03868640c4af93) terminal: fix performance regression, apply some fixes ([@mitchellh](https://github.com/mitchellh))
- [`171a4e0`](https://github.com/ghostty-org/ghostty/commit/171a4e0444959e1938084b5db803dd83c16591b6) terminal: find style runs with one scan in RowBuilder.scan ([#15111](https://github.com/ghostty-org/ghostty/issues/15111)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  `RowBuilder.scan` previously handled each kind of special cell
  separately, each with its own run scan. Rows with frequent style changes
  paid for failed group comparisons of plain cells and styled runs every
  one or two cells.
  
  This finds each run with a new `Mask.eqlEnd`, which returns the index
  where the run ends and checks the next cell on its own before checking
  groups. Rows with graphemes get a separate scan specialization, while
  the common version is inlined.
  
  Background color cells no longer produce style runs: their color is
  stored in the cell, and `RenderState.Cell.style` is already undefined
  for them. This also removes the only use of `Mask.eqlExact`.
  
  `Mask.eql` now ORs the differences and checks the masked bits once,
  which avoids emulated 64-bit lane comparisons on baseline x86-64.
  
  ## Benchmarks
  
  `ghostty-bench +screen-clone` on Windows x86-64:
  
  | Input | Size | Mode | main (ms) | This PR (ms) | Speedup |
  | ------------- | ------ | ------------- | ------------- | ------------
  | ------- |
  | DOOM-fire-zig | 160x50 | render-locked | 1314.9 ± 48.0 | 434.9 ± 23.6
  | 3.02x |
  | DOOM-fire-zig | 160x50 | render | 1622.0 ± 44.2 | 743.4 ± 18.9 | 2.18x
  |
  | dense_cells | 160x50 | render-locked | 1593.7 ± 13.5 | 467.8 ± 7.5 |
  3.41x |
  | dense_cells | 160x50 | render | 1969.7 ± 27.4 | 858.4 ± 15.1 | 2.29x |
  | styled-heavy | 120x80 | render | 245.5 ± 5.6 | 211.1 ± 4.5 | 1.16x |
  | styled-heavy | 120x80 | render-scroll | 361.4 ± 8.9 | 333.6 ± 9.7 |
  1.08x |
  | medium_cells | 139x68 | render-locked | 142.2 ± 4.8 | 132.6 ± 4.4 |
  1.07x |
  | medium_cells | 139x68 | render | 149.7 ± 5.5 | 139.3 ± 3.6 | 1.07x |
  | styled-light | 120x80 | render-locked | 149.5 ± 3.8 | 140.3 ± 3.5 |
  1.07x |
  | styled-light | 120x80 | render | 158.8 ± 5.5 | 148.0 ± 4.7 | 1.07x |
  
  AI disclosure: Developed with Claude Code (Opus 5.5) and OpenCode (GPT
  6.1 Sol), including benchmarking and codegen experiments.
  ```
- [`d2ce23a`](https://github.com/ghostty-org/ghostty/commit/d2ce23a87c9521931851219885e1ac3ab5733fa5) doxgyen: update some docs ([@mitchellh](https://github.com/mitchellh))
- [`2f8d9e1`](https://github.com/ghostty-org/ghostty/commit/2f8d9e1f99b18c80bfebbeb1e44ca647db46dec0) doxygen: update concepts ([@mitchellh](https://github.com/mitchellh))
- [`477bfd2`](https://github.com/ghostty-org/ghostty/commit/477bfd2941c73b8eef96395ee898b0c21f069f18) libghostty-vt: rewritten Doxygen docs ([#15120](https://github.com/ghostty-org/ghostty/issues/15120)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  This is a full rewrite of the libghostty docs.
  
  **AI usage:** I hand-write all the english content, I used Opus to
  handle the build scripts and CI.
  ```
- [`d03983f`](https://github.com/ghostty-org/ghostty/commit/d03983f02cbffc51b2d661facadab50dc2a209be) terminal: RefCountedSet reuses dead IDs instead of rehashing ([@mitchellh](https://github.com/mitchellh))
  ```text
  Once every ID in a `RefCountedSet` has been handed out, `add` now reuses
  the ID of a dead item (zero references) as long as at least 10% of IDs
  are dead. Previously, `add` returned `NeedsRehash` here and every caller
  responded by cloning the entire page at the same capacity just to
  compact the IDs.
  
  `ghostty-bench +terminal-stream` at 120x80, 8MiB inputs:
  
  | Input           | Scrollback | main (ms)   | set-reuse (ms) | Speedup |
  | --------------- | ---------- | ----------- | -------------- | ------- |
  | links.vt        | 0          | 87.6 ± 1.0  | 65.0 ± 0.4     | 1.35x   |
  | styled-heavy.vt | 0          | 49.2 ± 0.4  | 42.1 ± 0.2     | 1.17x   |
  | styled-mixed.vt | 0          | 87.2 ± 0.3  | 81.6 ± 1.3     | 1.07x   |
  | ascii.vt        | 0          | 9.7 ± 0.1   | 9.7 ± 0.1      | 1.01x   |
  | styled-plain.vt | 0          | 12.4 ± 0.1  | 12.3 ± 0.1     | 1.01x   |
  | osc.vt          | 0          | 157.8 ± 1.3 | 157.5 ± 0.3    | 1.00x   |
  | links.vt        | 10KB       | 38.2 ± 0.5  | 37.7 ± 0.4     | 1.01x   |
  | styled-heavy.vt | 10KB       | 29.8 ± 0.4  | 29.6 ± 0.2     | 1.01x   |
  | styled-mixed.vt | 10KB       | 64.2 ± 0.2  | 64.0 ± 0.2     | 1.00x   |
  | out.txt (2.6GB) | 0          | 4949 ± 7    | 4918 ± 6       | 1.01x   |
  | out.txt (2.6GB) | 50MB       | 5135 ± 7    | 5070 ± 7       | 1.01x   |
  
  Real programs hit this too. I recorded about 25 seconds of each of 17
  programs in a pty and replayed them through `ghostty-bench
  +terminal-stream` at 160x48 with the app's 50MB scrollback. These three
  measurably rehash on main (instructions retired for the whole replay,
  including startup):
  
  | Workload                       | Rehashes (main) | Page copies | Instructions |
  | ------------------------------ | --------------- | ----------- | ------------ |
  | `rg --hyperlink-format` + less | 6               | 12 -> 6     | -14.2%       |
  | chafa playing an animated GIF  | 148             | 150 -> 2    | -10.9%       |
  | `eza --hyperlink -R` + less    | 2               | 8 -> 6      | -3.6%        |
  ```
- [`636c1d7`](https://github.com/ghostty-org/ghostty/commit/636c1d780568db5c5fe299b7105fcf6b4c74c068) terminal: RefCountedSet only reaps dead items it may displace ([@mitchellh](https://github.com/mitchellh))
  ```text
  Only reap a dead item whose PSL is at most the held item's. The bucket
  then never ends up with a shorter PSL than it had, so every probe
  sequence through it stays intact. Otherwise the dead item is probed
  past like any other.
  ```
- [`738d8f7`](https://github.com/ghostty-org/ghostty/commit/738d8f7f5b574b2348e0ba635a0f00a0d51c35fe) terminal: RefCountedSet checks table membership, not a sentinel bucket ([@mitchellh](https://github.com/mitchellh))
- [`38f4a71`](https://github.com/ghostty-org/ghostty/commit/38f4a710e3e6a218342915bf9d29eab10281a702) terminal: RefCountedSet.releaseMultiple asserts n > 0 ([@mitchellh](https://github.com/mitchellh))
- [`31a5299`](https://github.com/ghostty-org/ghostty/commit/31a52992f12710f0382661a481fce46a966a7ea1) terminal: RefCountedSet reclaims the dead ID insert passed over ([@mitchellh](https://github.com/mitchellh))
  ```text
  When `add` reclaims a dead ID, `insert` may still reuse a smaller dead
  ID that it reaps on its probe path. The reclaimed ID then stays dead
  and out of the table, but `free_cursor` had already moved past it, so
  the next reclaims scanned the rest of the set first and only found it
  again after wrapping around.
  
  Point `free_cursor` back at it in that case so it is the next ID
  reclaimed. Harmless before, since it was found eventually, but it is
  the cheapest dead ID to reuse.
  ```
- [`aef8b7b`](https://github.com/ghostty-org/ghostty/commit/aef8b7b38d281784108f1ab1f03d6ecb9c5246d3) terminal: tighten the RefCountedSet dead ID reuse tests ([@mitchellh](https://github.com/mitchellh))
- [`5d3f653`](https://github.com/ghostty-org/ghostty/commit/5d3f653329fc62f04625f1952d88282d93df8b29) terminal: update RefCountedSet docs for dead ID reuse ([@mitchellh](https://github.com/mitchellh))
- [`4d6fb32`](https://github.com/ghostty-org/ghostty/commit/4d6fb32631d20fbd2203be0fdd5ba8109a00519b) libghostty-vt: deploy docs from GHA, move to Vercel, prep release site ([@mitchellh](https://github.com/mitchellh))
  ```text
  This sets up automation so that our libghostty-vt docs go out
  automatically and support a separate tip vs release site.  The build
  happens in GHA so we can remove the Docker builder.
  
  This also moves to Vercel, which we already used for our main web
  domain, so all our web stuff is centralized in one place. I should note
  a bias here because I am a board member of Vercel but that wasn't the
  driving reason and Ghostty has been using Vercel since years before that.
  ```
- [`8b3b025`](https://github.com/ghostty-org/ghostty/commit/8b3b025bdbbeac42fe066d2235af5ae5e6744e44) libghostty-vt: deploy docs from GHA, move to Vercel, prep release site ([#15123](https://github.com/ghostty-org/ghostty/issues/15123)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  This sets up automation so that our libghostty-vt docs go out
  automatically and support a separate tip vs release site. The build
  happens in GHA so we can remove the Docker builder.
  
  This also moves to Vercel, which we already used for our main web
  domain, so all our web stuff is centralized in one place. I should note
  a bias here because I am a board member of Vercel but that wasn't the
  driving reason and Ghostty has been using Vercel since years before
  that.
  
  **AI usage:** Opus wrote all the release automation, I reviewed it and
  wrote the commit/PR/etc.
  ```
- [`b5d9c93`](https://github.com/ghostty-org/ghostty/commit/b5d9c93da1b045593a88c846ac8fed0f3835f2f3) terminal: RefCountedSet reuses dead IDs instead of rehashing ([#15121](https://github.com/ghostty-org/ghostty/issues/15121)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Once every ID in a `RefCountedSet` has been handed out, `add` now reuses
  the ID of a dead item in place.
  
  Previously it returned `NeedsRehash`, and every caller responded by
  cloning the entire page at the same capacity, copying every row, cell,
  style, grapheme and string just to free up IDs. This caused quite a lot
  of allocation and throughput churn.
  
  This has a huge impact on alt-screen apps (TUIs) in particular, because
  they don't generally ever allocate new pages and have a fixed size and
  usage pattern (usually) and constantly overwrite styles, links, etc. You
  can see below how this plays out with benchmarks.
  
  `ghostty-bench +terminal-stream` at 120x80, 8 MiB inputs:
  
  | Input | Scrollback | main (ms) | set-reuse (ms) | Speedup |
  | --------------- | ---------- | ----------- | -------------- | -------
  |
  | links.vt | 0 | 90.2 ± 0.7 | 67.3 ± 0.6 | 1.34x |
  | styled-heavy.vt | 0 | 50.7 ± 0.4 | 44.5 ± 0.3 | 1.14x |
  | styled-mixed.vt | 0 | 90.4 ± 1.2 | 83.6 ± 0.3 | 1.08x |
  | ascii.vt | 0 | 10.2 ± 0.1 | 10.2 ± 0.2 | 1.00x |
  | styled-plain.vt | 0 | 13.2 ± 0.3 | 12.9 ± 0.1 | 1.02x |
  | osc.vt | 0 | 161.6 ± 2.0 | 163.3 ± 4.6 | 0.99x |
  | links.vt | 10KB | 39.8 ± 1.1 | 39.5 ± 0.4 | 1.01x |
  | styled-heavy.vt | 10KB | 30.9 ± 0.7 | 30.5 ± 0.2 | 1.01x |
  | styled-mixed.vt | 10KB | 66.5 ± 0.5 | 66.3 ± 0.5 | 1.00x |
  
  I also wanted to know whether real programs hit this, so I recorded
  about 25 seconds of them:
  
  | Workload | Rehashes (main) | Page copies | Instructions |
  | ------------------------------ | --------------- | ----------- |
  ------------ |
  | `rg --hyperlink-format` + less | 6 | 12 -> 6 | -14.2% |
  | chafa playing an animated GIF | 148 | 150 -> 2 | -8.4% |
  | `eza --hyperlink -R` + less | 2 | 8 -> 6 | -3.1% |
  
  And then there are a bunch I tested that didn't move much (but all moved
  towards faster): nvim, helix, btop, htop, tmux.
  
  `NeedsRehash` can now only happen if the living count is wrong. Safe
  builds assert there, and release builds still fall back to the clone. In
  a future PR we can probably remove this entirely.
  
  **AI usage:** I did all the RCS changes, I had Fable adversarially
  review which did pull up a few issues that I verified, I had Opus
  implement the benchmark changes and run them. I wrote this message of
  course.
  ```
- [`660a0a2`](https://github.com/ghostty-org/ghostty/commit/660a0a2bb1ed76f95a549601764ba62b36881e64) libghostty: add a test to ensure terminal modes are defined ([@jcollie](https://github.com/jcollie))
  ```text
  Adds a test to make sure that all terminal modes defined in Zig have a
  corresponding definition in `ghostty/vt.h`.
  
  - add `ghostty/vt.h` aliases so that every Zig mode name has a matching
    GHOSTTY_MODE_* macro
  - move the translate-c setup out of build.zig into src/build/c_deps.zig,
    which translates `ghostty.h` and `ghostty/vt.h` once per target and
    optimize mode and imports them as the `ghostty-h` and `ghostty-vt-h`
    modules
  - generalize checkGhosttyHEnum into checkEnum, used by both it and the
    new checkGhosttyVtHMacroExists; the macro check only tests that each
    macro exists, since a mode macro's value is not a plain integer
  - vendor EnumSet and EnumIndexer from the Zig 0.17.0 std library with
    an n^2 eval branch quota in EnumIndexer, since its sort falls back to
    insertion sort on short ranges and the mode table exceeds the n log n
    quota std uses
  ```
- [`9c77332`](https://github.com/ghostty-org/ghostty/commit/9c773327e23b1ef88fd6a1a8abe1323d20054e41) libghostty: translate ghostty/vt.h for the ABI tests through c_deps ([@jcollie](https://github.com/jcollie))
  ```text
  The C ABI tests translated `ghostty/vt.h` themselves in
  `GhosttyZig.initVtCTest`, so the C API test binary ended up with two
  translations of the same header. Have `c_deps` provide the one import,
  `ghostty-vt-h`, to both the mode test and the ABI tests.
  
  - only `ghostty.h` is skipped on wasm and Windows, since it includes
    `<sys/types.h>`; `ghostty/vt.h` needs only compiler-provided headers
    and now translates for every target, linking libc only if the module
    already does
  - translate for the module's own target and optimize mode by default,
    so that layout comparisons are made against the same target
  - include `link_libc` in the cache key
  - drop the wasm and Windows skip from `checkGhosttyVtHMacroExists`
  ```
- [`f80e4d5`](https://github.com/ghostty-org/ghostty/commit/f80e4d5c6bfc8f03a17af4bd1d6f0eeb211332b3) libghostty: rename the mode macros to match the Zig mode names ([@jcollie](https://github.com/jcollie))
  ```text
  Rather than carrying a second spelling of each mode macro as an alias,
  rename the GHOSTTY_MODE_* macros in `ghostty/vt/modes.h` so that each
  one matches the name of the mode in Zig, and drop the aliases. The docs
  and header comments that referred to the old names are updated to
  match.
  ```
- [`f6cb4cf`](https://github.com/ghostty-org/ghostty/commit/f6cb4cf1276c3cb1a027468ddeb1a976a822ccfa) libghostty: add a test to ensure terminal modes are defined ([#12230](https://github.com/ghostty-org/ghostty/issues/12230)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Adds a test to make sure that all terminal modes defined in Zig have a
  corresponding definition in `ghostty/vt.h`.
  
  AI disclosure: Claude Code was used to make some of the mechanical
  renames/cleanups.
  ```
- [`0b7f9c1`](https://github.com/ghostty-org/ghostty/commit/0b7f9c156fd9daeb4361c234884c6afc68611566) libghostty-vt: some final C ABI cleanups ([@mitchellh](https://github.com/mitchellh))
  ```text
  Changes to the C API:
  
  - `ghostty_terminal_select_output` takes `const GhosttyGridRef*` rather
    than a struct by value.
  - `GHOSTTY_TERMINAL_DATA_CURSOR_STYLE` is now
    `GHOSTTY_TERMINAL_DATA_CURSOR_SGR_STYLE` with the same value, since
    `GhosttyCursorStyle` means the cursor shape.
  - The allocator vtable functions have named typedefs so the parity test
    can compare their signatures. The ABI is the same, but the Zig side
    moves to `anyopaque` to match the header's `void*`.
  - Render state keys that have no value to report return
    `GHOSTTY_NO_VALUE` rather than `GHOSTTY_INVALID_VALUE`.
  - NULL handles and output pointers no longer crash. Functions that
    return a `GhosttyResult` return `GHOSTTY_INVALID_VALUE`. Functions that
    can't report an error do nothing, or return false, 0, or NULL. The
    headers and the conventions page now document this.
  - `GHOSTTY_TERMINAL_OPT_GLYPH_PROTOCOL` is disabled by default, and a
    NULL value disables it again. Embedders opt in.
  - `ghostty_color_x11_names` returned a garbage pointer without the color
    feature. It now returns an empty table.
  - The Windows DLL exported the two CRT section markers, 211 exports
    against the 209 in `symbols.txt`. They now have hidden visibility.
  ```
- [`e852b90`](https://github.com/ghostty-org/ghostty/commit/e852b903f439e552b9debddd684d89fea1d433b6) libghostty-vt: some final C ABI cleanups ([#15125](https://github.com/ghostty-org/ghostty/issues/15125)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Changes to the C API:
  
  - `ghostty_terminal_select_output` takes `const GhosttyGridRef*` rather
  than a struct by value.
  - `GHOSTTY_TERMINAL_DATA_CURSOR_STYLE` is now
  `GHOSTTY_TERMINAL_DATA_CURSOR_SGR_STYLE` with the same value, since
  `GhosttyCursorStyle` means the cursor shape.
  - The allocator vtable functions have named typedefs so the parity test
  can compare their signatures. The ABI is the same, but the Zig side
  moves to `anyopaque` to match the header's `void*`.
  - Render state keys that have no value to report return
  `GHOSTTY_NO_VALUE` rather than `GHOSTTY_INVALID_VALUE`.
  - NULL handles and output pointers no longer crash. Functions that
  return a `GhosttyResult` return `GHOSTTY_INVALID_VALUE`. Functions that
  can't report an error do nothing, or return false, 0, or NULL. The
  headers and the conventions page now document this.
  - `GHOSTTY_TERMINAL_OPT_GLYPH_PROTOCOL` is disabled by default, and a
  NULL value disables it again. Embedders opt in.
  - `ghostty_color_x11_names` returned a garbage pointer without the color
  feature. It now returns an empty table.
  - The Windows DLL exported the two CRT section markers, 211 exports
  against the 209 in `symbols.txt`. They now have hidden visibility.
  
  **AI usage:** Some of these found by a Fable reviewer that I ran in
  parallel to me hand-reviewing every single header and signature. I wrote
  all the docs and this PR message.
  ```
- [`a859f49`](https://github.com/ghostty-org/ghostty/commit/a859f491075226a883506434aaefb8c552ceba61) libghostty-vt: prepare for 1.0.0 ([@mitchellh](https://github.com/mitchellh))
  ```text
  This prepares libghostty-vt for its first release. The first tag will be
  `vt-1.0.0`. We're skipping 0.1.0 entirely, so it is never released and
  the docs no longer mention it or any pre-1.0 policy.
  
  This doesn't change the C API. The ABI goldens are untouched. The only
  binary differences are the version metadata below.
  ```
- [`0fa3d57`](https://github.com/ghostty-org/ghostty/commit/0fa3d577a5614150ff8e2c152de5fb9d5c6d2dec) libghostty-vt: prepare for 1.0.0 ([#15126](https://github.com/ghostty-org/ghostty/issues/15126)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  This prepares libghostty-vt for its first release. The first tag will be
  `vt-1.0.0`. We're skipping 0.1.0 entirely, so it is never released and
  the docs no longer mention it or any pre-1.0 policy.
  
  This is mostly a mechanical change of changing where 0.1 is mentioned to
  1.0. I used AI assistance to help me find all the places and also to run
  a swath of verification across multiple operating systems,in parallel to
  me doing the same.
  
  This doesn't change the C API. The ABI goldens are untouched. The only
  binary differences are the version metadata below.
  ```
- [`b543fbe`](https://github.com/ghostty-org/ghostty/commit/b543fbed1a83da7918a7de65ad8ac733c57ceef8) terminal: add render OOM regression test ([@Uzaaft](https://github.com/Uzaaft))
- [`3e29fcd`](https://github.com/ghostty-org/ghostty/commit/3e29fcd628a50757ad24988c721340e56f392485) terminal: retry dirty rows after failed render updates ([@Uzaaft](https://github.com/Uzaaft))
- [`ea67530`](https://github.com/ghostty-org/ghostty/commit/ea675302b71a2413b16c77bb12659605bf736be2) libghostty-vt: start 1.1.0-dev, add the ABI baseline and version gate ([@mitchellh](https://github.com/mitchellh))
  ```text
  Housekeeping to move dev to 1.1.0 for libghostty. This also commits the
  ABI golden for future CI runs.
  
  This also fixes an issue where our tests didn't run properly on the 1.0
  tag, and we want it to run for the ABI golden upload.
  ```
- [`5acdbf1`](https://github.com/ghostty-org/ghostty/commit/5acdbf154369928eb228d2263cbe612d165f7569) libghostty-vt: start 1.1.0-dev, add the ABI baseline and version gate ([#15128](https://github.com/ghostty-org/ghostty/issues/15128)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Housekeeping to move dev to 1.1.0 for libghostty. This also commits the
  ABI golden for future CI runs.
  
  This also fixes an issue where our tests didn't run properly on the 1.0
  tag, and we want it to run for the ABI golden upload.
  ```
- [`0c7d595`](https://github.com/ghostty-org/ghostty/commit/0c7d595bf4f9119bbe3b44bf017c4f3816dbf3d6) terminal/kitty: read drag and drop drop data lazily ([@jcollie](https://github.com/jcollie))
  ```text
  Drops captured every representation eagerly when they landed, so the
  native drag session ended at drop time and only a curated set of MIME
  types could be served. Drop data is now read from the native drop when
  the program requests it, queued as kitty does.
  
  The drag_and_drop effect gains a data_request event for this, and one
  command can now produce several events. The effect may serve a request
  from within the callback, writing its answer with Handler.ptyWriter.
  The MIME types the program accepted for a drag are now available too,
  for the embedder to choose what to read.
  ```
- [`13069b8`](https://github.com/ghostty-org/ghostty/commit/13069b880070ec6f9d127b05fee01eebeebbe524) terminal/kitty: split the drag and drop state from the drop target ([@jcollie](https://github.com/jcollie))
  ```text
  The drop target's behavior lived in methods on State, next to the
  command dispatch, and the slot being null was how an unregistered
  client was told apart. Move the drop target into a DropTarget with its
  own methods and a registered flag, leaving State as the chunk
  reassembly plus the drop target, and move State, its events and
  handleCommand into dnd_state.zig.
  
  Commands from an unregistered client now run against an empty state on
  the stack, which answers with the same errors as before without
  allocating, and the state is freed once the client is no longer
  registered. Embedders reach the drop target through state.drop.
  ```
- [`5b0690d`](https://github.com/ghostty-org/ghostty/commit/5b0690da08e11d9ca570a0fe3c2851da74ed8ade) terminal: protocol independent drag and drop drop effect ([@jcollie](https://github.com/jcollie))
  ```text
  The effect that tells the embedder about drops was tied to Kitty's
  protocol, so it is now a protocol-independent drop effect whose events
  carry their details. The protocol module does the mapping both ways,
  from its events to the drop effect's and from native drop activity back
  to the protocol, so every embedder shares it rather than doing its own.
  
  Without a drop effect OSC 72 is now ignored entirely, so programs fall
  back instead of registering with a terminal that can never deliver a
  drop.
  ```
- [`b57d75f`](https://github.com/ghostty-org/ghostty/commit/b57d75f4e2f4e017f52ce2458a91b63922dac1d9) libghostty: doxygen site works better on mobile ([@mitchellh](https://github.com/mitchellh))
  ```text
  Just brute forcing various CSS things to make the site look better on mobile.
  ```
- [`5813c94`](https://github.com/ghostty-org/ghostty/commit/5813c9461d5af78b6307a1254d00b1bc190eaccd) libghostty: doxygen site works better on mobile ([#15129](https://github.com/ghostty-org/ghostty/issues/15129)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Just brute forcing various CSS things to make the site look better on
  mobile.
  ```
- [`ac5374b`](https://github.com/ghostty-org/ghostty/commit/ac5374bd16829d556f7f3636a9a19ff7f506062a) Update VOUCHED list ([#15133](https://github.com/ghostty-org/ghostty/issues/15133)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15132#discussioncomment-19460089)
  from @bo2themax.
  
  Vouch: @Inv1x
  ```
- [`8265e74`](https://github.com/ghostty-org/ghostty/commit/8265e74cd3945c56d59aba3917ff01af33ba3e78) cli: run the ssh terminfo install under sh ([#15112](https://github.com/ghostty-org/ghostty/issues/15112)) ([@jcollie](https://github.com/jcollie))
  ```text
  ssh passes the remote command to the user's login shell, and the install
  script assumed POSIX syntax. Under tcsh, nushell, or elvish it failed to
  parse, so the install never succeeded, the host was never cached, and
  every connection retried it and printed a parse error before falling
  back to xterm-256color.
  
  The `command -v tic` check is gone too. It only kept fish from printing
  its own unknown-command error, and fish no longer runs the script.
  
  We also no longer need explicit error codes and can instead rely on `sh
  -c` exiting with the status of the last command.
  ```
- [`e04bf76`](https://github.com/ghostty-org/ghostty/commit/e04bf763c619fefd9712e05af5255a6fdd2ca107) fix(i18n/id_ID): update Bahasa Indonesia translation ([@clavinjune](https://github.com/clavinjune))
- [`5ed7747`](https://github.com/ghostty-org/ghostty/commit/5ed7747e8db1414ab07ec814ec2c4cd242281396) terminal: enumFromC no longer scans every enum field ([@mitchellh](https://github.com/mitchellh))
- [`1b8b3f5`](https://github.com/ghostty-org/ghostty/commit/1b8b3f55bcc93d2685f7771948516af1222dcc46) terminal: remap pins when the column growth backfill stops early ([@mitchellh](https://github.com/mitchellh))
- [`358818e`](https://github.com/ghostty-org/ghostty/commit/358818ebddb9e4d0bcfb16fb2d3f559cb7c70257) terminfo: use a multi-word description field ([@jparise](https://github.com/jparise))
  ```text
  The last field of a terminfo name line is the entry's description, and
  ours was the single word "Ghostty". ncurses' tic warns about that on
  every compile because older tic versions may treat a description with
  no spaces as another alias:
  
      "<stdin>", line 1, col 31, terminal 'xterm-ghostty': older tic
      versions may treat the description field as an alias
  
  That warning shows up in `+ssh --verbose` and in manual installs.
  
  Use "Ghostty terminal emulator", which matches the description in
  ncurses' own ghostty entry:
  
  https://github.com/ThomasDickey/ncurses-snapshots/blob/26ceb3cbd343/misc/terminfo.src#L8870
  ```
- [`0aa2292`](https://github.com/ghostty-org/ghostty/commit/0aa22921cad37022529a56e064df24a009f01500) terminal: fix dangling pins on column growth resize, faster C enum validation ([#15134](https://github.com/ghostty-org/ghostty/issues/15134)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Two fixes from the libghostty 1.0 upgrade I found in Rex:
  
  - Dangling pins when growing columns without reflow.
  - A performance regression and fix: `enumFromC` no longer scans every
  field.
  
  **AI usage: Opus for tests.**
  ```
- [`27ffca0`](https://github.com/ghostty-org/ghostty/commit/27ffca0dd67177d1f069ea7f910362e5d871613d) terminfo: use a multi-word description field ([#15135](https://github.com/ghostty-org/ghostty/issues/15135)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  The last field of a terminfo name line is the entry's description, and
  ours was the single word "Ghostty". ncurses' tic warns about that on
  every compile because older tic versions may treat a description with no
  spaces as another alias:
  
      "<stdin>", line 1, col 31, terminal 'xterm-ghostty': older tic
      versions may treat the description field as an alias
  
  That warning shows up in `+ssh --verbose` and in manual installs.
  
  Use "Ghostty terminal emulator", which matches the description in
  ncurses' own ghostty entry:
  
  
  https://github.com/ThomasDickey/ncurses-snapshots/blob/26ceb3cbd343/misc/terminfo.src#L8870
  ```
- [`411b133`](https://github.com/ghostty-org/ghostty/commit/411b1330f079e33c1df6b9bfc68e2d275f647e8a) fix(i18n/id_ID): update Bahasa Indonesia translation ([@clavinjune](https://github.com/clavinjune))
- [`e356223`](https://github.com/ghostty-org/ghostty/commit/e356223d3c1a894aa9cbb479bec30988bcaebb5a) add NSColorExtension test for distance ([@francislata](https://github.com/francislata))
- [`3119f12`](https://github.com/ghostty-org/ghostty/commit/3119f12b6e4fece3a081a0374454dcfd307a75b0) update test case name ([@francislata](https://github.com/francislata))
- [`3a69a97`](https://github.com/ghostty-org/ghostty/commit/3a69a97b6070c1789cad760a1bd646620fe3ae01) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
- [`e33e4cf`](https://github.com/ghostty-org/ghostty/commit/e33e4cf83006b541a73074029189e7f9a499fd99) Update iTerm2 colorschemes ([#15140](https://github.com/ghostty-org/ghostty/issues/15140)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Upstream release:
  https://github.com/mbadolato/iTerm2-Color-Schemes/releases/tag/release-20261102-150615-3d8a6a1
  ```
- [`59044f5`](https://github.com/ghostty-org/ghostty/commit/59044f5c5ee5764b69cc8153d307507cb1f400f5) terminal: retry dirty rows after failed render updates ([#15127](https://github.com/ghostty-org/ghostty/issues/15127)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  So tl;dr: a failed update marks unfinished work as finished
  
  Test pushed first to prove that this causes a crash before I push the
  patch a patch, that instead leaves failed rows marked as dirty, so the
  next update rebuilds them instead of using incomplete data. But I'm not
  sure of this is *sound* in a terminal.
  ```
- [`321a32a`](https://github.com/ghostty-org/ghostty/commit/321a32a42393ab12721d2308ffff8957ce6853ad) terminal: fix scrollback not pulled down when growing rows and shrinking cols ([@noib3](https://github.com/noib3))
- [`e035beb`](https://github.com/ghostty-org/ghostty/commit/e035beb9437118b803830a5864ea2f4dd7094354) Add NSColorTests for NSColor+Extension ([#15139](https://github.com/ghostty-org/ghostty/issues/15139)) ([@bo2themax](https://github.com/bo2themax))
  ```text
  # Overview
  This PR adds some tests to the `distance(to:)` extension of
  `NSColor+Extension.swift`.
  
  This increased the coverage from `0.0%` to `35.5%`.
  
  # Details
  In this PR, I only added tests to `distance(to:)` as it is the main
  function exposed within the extension.
  
  I'm adding these tests to further increase the macOS test coverage
  (#7879).
  ```
- [`4133776`](https://github.com/ghostty-org/ghostty/commit/41337762a831730cadc827025f3cc72f0dc0baf8) fix(i18n/id_ID): update Bahasa Indonesia translation ([@clavinjune](https://github.com/clavinjune))
- [`26d98cf`](https://github.com/ghostty-org/ghostty/commit/26d98cf276dd3bec8e117c0af9ab9c11d2ae3a18) Merge branch 'ghostty-org:main' into fix/i18n ([@clavinjune](https://github.com/clavinjune))
- [`e5e9bdb`](https://github.com/ghostty-org/ghostty/commit/e5e9bdb44ebbe9e105033e27474825b010310009) Update VOUCHED list ([#15145](https://github.com/ghostty-org/ghostty/issues/15145)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15144#discussioncomment-19476492)
  from @jcollie.
  
  Vouch: @johnrichardrinehart
  ```
- [`eb895f6`](https://github.com/ghostty-org/ghostty/commit/eb895f6128dba382ffeb5fedea97dcd61fcb5979) Update VOUCHED list ([#15146](https://github.com/ghostty-org/ghostty/issues/15146)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15142#discussioncomment-19476906)
  from @jcollie.
  
  Vouch: @neomantra
  ```
- [`4f11504`](https://github.com/ghostty-org/ghostty/commit/4f11504fc3cc06406a7b486c97d8c969c0ffb947) build: don't install the themes by default on Windows ([@jcollie](https://github.com/jcollie))
  ```text
  Asking for the iTerm2 themes package downloads and unpacks it whenever
  the build is configured, whichever steps were requested, so even
  `zig build test-lib-vt` fetches it. The current package has theme
  names with a colon in them ("Neon Raincheck: After Hours" and others),
  which aren't valid Windows file names, so the unpack fails on Windows
  and takes the build-libghostty-vt-windows CI job down with it.
  
  There is no Windows app to install themes for, so default
  `-Demit-themes` to false there. `-Demit-themes=true` still asks for
  them.
  ```
- [`32d1c69`](https://github.com/ghostty-org/ghostty/commit/32d1c698bab7fc1ff95fccf7d815d0e0125dde26) build: don't install the themes by default on Windows ([#15149](https://github.com/ghostty-org/ghostty/issues/15149)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Asking for the iTerm2 themes package downloads and unpacks it whenever
  the build is configured, whichever steps were requested, so even `zig
  build test-lib-vt` fetches it. The current package has theme names with
  a colon in them ("Neon Raincheck: After Hours" and others), which aren't
  valid Windows file names, so the unpack fails on Windows and takes the
  build-libghostty-vt-windows CI job down with it.
  
  There is no Windows app to install themes for, so default
  `-Demit-themes` to false there. `-Demit-themes=true` still asks for
  them.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```
- [`e0e5728`](https://github.com/ghostty-org/ghostty/commit/e0e57281d737f3ffc5252503d73dff0125c51841) terminal: fix scrollback not pulled down when growing rows and shrinking cols ([#15141](https://github.com/ghostty-org/ghostty/issues/15141)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  This PR fixes an issue where a resize that grows the rows and shrinks
  the columns at the same time pushed the rows it pulled down from
  scrollback right back into it, unlike doing the two resizes one after
  the other.
  
  Found while using Neovim's terminal, where a layout change can resize a
  split across both dimensions at once.
  
  AI disclosure: 🤖 identified the bug, I wrote the fix, 🤖 wrote the
  regression test, I wrote this description.
  ```
- [`b057818`](https://github.com/ghostty-org/ghostty/commit/b057818921aecb4139874018ebe36f07448dac88) Merge branch 'ghostty-org:main' into fix/i18n ([@clavinjune](https://github.com/clavinjune))
- [`86c206b`](https://github.com/ghostty-org/ghostty/commit/86c206bb39c0688080b6781ec158f48d080957da) libghostty-vt: relocatable pkg-config files on Windows, build aarch64-windows-gnu ([@mitchellh](https://github.com/mitchellh))
- [`5237cde`](https://github.com/ghostty-org/ghostty/commit/5237cde0edda3e0d0368efd55e588eddd1af7598) libghostty-vt: check a moved ReleaseFast Windows install tree with a reusable script ([@mitchellh](https://github.com/mitchellh))
- [`1d69295`](https://github.com/ghostty-org/ghostty/commit/1d69295abaff5d96dec2a7f97371f676293e2a63) libghostty-vt: define GHOSTTY_STATIC in the installed static CMake target and pkg-config file ([@mitchellh](https://github.com/mitchellh))
- [`b4cef71`](https://github.com/ghostty-org/ghostty/commit/b4cef71f795dec91b7d4e07a4c72a1c627884948) libghostty-vt: document the prebuilt Windows zips and write the README they ship with ([@mitchellh](https://github.com/mitchellh))
- [`ee16590`](https://github.com/ghostty-org/ghostty/commit/ee16590c411018eb554a8b7c824f2c7975c49fa8) libghostty-vt: build, zip and sign the Windows x64 and Windows on Arm release files ([@mitchellh](https://github.com/mitchellh))
- [`c7db8a6`](https://github.com/ghostty-org/ghostty/commit/c7db8a665fb54acb9b2c24f6d76e175556056561) libghostty-vt: check the Windows release zips on Windows before publishing ([@mitchellh](https://github.com/mitchellh))
- [`a0fe573`](https://github.com/ghostty-org/ghostty/commit/a0fe573fe3e147ee9a3d86201d5b323cd07935cc) config: copy-on-select defaults to the selection clipboard on macOS ([@jcollie](https://github.com/jcollie))
  ```text
  Ghostty 1.4 changed the macOS default for copy-on-select from `true`
  to `none`, so selecting text no longer fills the private selection
  pasteboard that Paste Selection (`paste_from_selection`) reads, and
  Paste Selection keeps pasting whatever was copied there before the
  upgrade. The compatibility mapping made `true` mean `clipboard` on
  macOS, so setting `copy-on-select = true` didn't bring it back either.
  
  The macOS app does have a selection clipboard: it reports
  `supports_selection_clipboard` and serves it with its own pasteboard,
  which is what `true` copied to before 1.4. So default to `primary` on
  macOS as on Linux, map `true` to `primary` there as well, and fix the
  docs that said `primary` has no effect on macOS. Also note that
  `clipboard` no longer copies to the selection clipboard, which it did
  before 1.4, and that `both` is the value for that.
  
  See: https://github.com/ghostty-org/ghostty/discussions/14895
  ```
- [`c786f94`](https://github.com/ghostty-org/ghostty/commit/c786f941f3b63f04a2c97d4c64cdd63cbdb589c4) libghostty-vt: publish prebuilt Windows zips for x86_64 and aarch64 ([#15151](https://github.com/ghostty-org/ghostty/issues/15151)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  This PR publishes two new zips alongside any libghosty-vt release for
  Windows x86_64 and aarch64.
  
  Each zip contains:
  
  - DLL
  - PDB
  - Import library
  - Static lib
  - Headers
  - CMake package
  - pkg-config files
  - LICENSE, README
  
  Changes needed to make the zips work properly:
  
  - The Windows pkg-config files are now relocatable
  (`prefix=${pcfiledir}/../..`).
  - The installed `ghostty-vt::ghostty-vt-static` target and
  `libghostty-vt-static.pc` now define `GHOSTTY_STATIC`. Without it the
  headers declare every function dllimport and a static link on Windows
  fails.
  
  **AI usage:** Fable researched the ecosystem conventions since I'm not
  totally familiar with Windows and helped propose a plan. I'm not totally
  ignorant on Windows norms so I was able to review it, and look up and
  google things I wasn't sure of myself. Opus implemented all the build
  changes. I wrote the Doxygen docs, README, and commit messages and PR.
  ```
- [`219e5a4`](https://github.com/ghostty-org/ghostty/commit/219e5a475ce49a13923194eed29ee834683482a4) build(deps): bump softprops/action-gh-release from 3.0.3 to 3.0.4 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [softprops/action-gh-release](https://github.com/softprops/action-gh-release) from 3.0.3 to 3.0.4.
  - [Release notes](https://github.com/softprops/action-gh-release/releases)
  - [Changelog](https://github.com/softprops/action-gh-release/blob/master/CHANGELOG.md)
  - [Commits](https://github.com/softprops/action-gh-release/compare/efb35369e0ad2afab669f228072c1b0d510eae64...8a0cd651e5b2365bd640854a3fa5dfc70e4875f3)
  
  ---
  updated-dependencies:
  - dependency-name: softprops/action-gh-release
    dependency-version: 3.0.4
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
  ```
- [`711702d`](https://github.com/ghostty-org/ghostty/commit/711702d572cfef2897b898d7147050fc6808f6e6) build(deps): bump softprops/action-gh-release from 3.0.3 to 3.0.4 ([#15153](https://github.com/ghostty-org/ghostty/issues/15153)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [softprops/action-gh-release](https://github.com/softprops/action-gh-release)
  from 3.0.3 to 3.0.4.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/softprops/action-gh-release/releases">softprops/action-gh-release's
  releases</a>.</em></p>
  <blockquote>
  <h2>v3.0.4</h2>
  <ul>
  <li>maintenance release with updated dependencies</li>
  </ul>
  </blockquote>
  </details>
  <details>
  <summary>Changelog</summary>
  <p><em>Sourced from <a
  href="https://github.com/softprops/action-gh-release/blob/master/CHANGELOG.md">softprops/action-gh-release's
  changelog</a>.</em></p>
  <blockquote>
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
  <li>fix: upload small checksum assets reliably by <a
  href="https://github.com/chenrui333"><code>@​chenrui333</code></a> in <a
  href="https://redirect.github.com/softprops/action-gh-release/pull/815">softprops/action-gh-release#815</a></li>
  <li>fix: replace existing release assets on Gitea by <a
  href="https://github.com/chenrui333"><code>@​chenrui333</code></a> in <a
  href="https://redirect.github.com/softprops/action-gh-release/pull/816">softprops/action-gh-release#816</a></li>
  <li>fix: clarify release creation 404 errors by <a
  href="https://github.com/chenrui333"><code>@​chenrui333</code></a> in <a
  href="https://redirect.github.com/softprops/action-gh-release/pull/817">softprops/action-gh-release#817</a></li>
  </ul>
  <h3>Other Changes 🔄</h3>
  <ul>
  <li>chore(deps): upgrade TypeScript to 7 by <a
  href="https://github.com/chenrui333"><code>@​chenrui333</code></a> in <a
  href="https://redirect.github.com/softprops/action-gh-release/pull/812">softprops/action-gh-release#812</a></li>
  <li>chore(deps): remove unused TypeScript tooling by <a
  href="https://github.com/chenrui333"><code>@​chenrui333</code></a> in <a
  href="https://redirect.github.com/softprops/action-gh-release/pull/814">softprops/action-gh-release#814</a></li>
  <li>dependency, Node 24 pin, and CI maintenance merged since
  <code>3.0.1</code></li>
  </ul>
  <!-- raw HTML omitted -->
  </blockquote>
  <p>... (truncated)</p>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/8a0cd651e5b2365bd640854a3fa5dfc70e4875f3"><code>8a0cd65</code></a>
  release 3.0.4 (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/865">#865</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/ac0115469478f6d234bc639fb400df76407ebac1"><code>ac01154</code></a>
  chore(deps): bump the npm group across 1 directory with 4 updates (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/864">#864</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/ca4c9d538ca27e61dd657936e1633b212b1d7c48"><code>ca4c9d5</code></a>
  chore(deps): bump minimatch and glob (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/862">#862</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/e4a57aec134ea157c36650f6fac99635cae7acf3"><code>e4a57ae</code></a>
  chore(deps): bump undici from 6.29.0 to 6.29.1 (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/859">#859</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/ee55a0ef7ddd6c21e04956e5ad9b5c8728309f57"><code>ee55a0e</code></a>
  chore(deps): bump vite from 8.3.2 to 8.3.5 (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/855">#855</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/8d42b221d50157ff3763aed11ff814f61a9b183a"><code>8d42b22</code></a>
  chore(deps): bump actions/setup-node (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/853">#853</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/6680cc089e59314c4460b839412c25fb6a71ce3b"><code>6680cc0</code></a>
  chore(deps): bump the npm group with 3 updates (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/851">#851</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/4a050bafc07a1fefdf1754ffad477e371be3b35a"><code>4a050ba</code></a>
  chore(deps): bump source-map-js from 1.2.1 to 1.2.2 (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/850">#850</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/b5a645e6d7f681d09866ab86ba7918b222989555"><code>b5a645e</code></a>
  chore(deps): bump the npm group with 4 updates (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/848">#848</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/d99a5de30622195878649ed880754cdff26c7d6e"><code>d99a5de</code></a>
  chore(deps): bump brace-expansion from 5.0.9 to 5.0.12 (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/846">#846</a>)</li>
  <li>Additional commits viewable in <a
  href="https://github.com/softprops/action-gh-release/compare/efb35369e0ad2afab669f228072c1b0d510eae64...8a0cd651e5b2365bd640854a3fa5dfc70e4875f3">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=softprops/action-gh-release&package-manager=github_actions&previous-version=3.0.3&new-version=3.0.4)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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
- [`0f10e66`](https://github.com/ghostty-org/ghostty/commit/0f10e6698eed3505c780400929d1966b45db111a) simd: decode the valid prefix again when simdutf reports an error ([@jcollie](https://github.com/jcollie))
  ```text
  When convert_utf8_to_utf32_with_errors hits invalid UTF-8, DecodeUTF8
  assumed the output before the error was already decoded and only
  counted how many codepoints that was. simdutf promises nothing about
  the output on error, and its icelake (AVX-512) kernels don't leave the
  valid prefix there, so text before an invalid sequence comes out as
  garbage. Ghostty's vendored simdutf is built without the icelake
  kernels, which hid this, but a build against a system simdutf
  (-fsys=simdutf) on an AVX-512 CPU fails `decode simd matches scalar`
  and decodes terminal output wrongly.
  
  Everything before the error position is valid UTF-8, so convert it
  again with convert_valid_utf8_to_utf32, which costs about what the
  count_utf8 pass it replaces did. The all-valid path is unchanged.
  
  See: https://github.com/ghostty-org/ghostty/discussions/15152
  ```
- [`354d59d`](https://github.com/ghostty-org/ghostty/commit/354d59dcd7b9a84ec068f2efa52e1f55947a9e48) simdutf: build the icelake (AVX-512) kernels again ([@jcollie](https://github.com/jcollie))
  ```text
  The vendored simdutf was built with SIMDUTF_IMPLEMENTATION_ICELAKE=0
  to work around https://github.com/ziglang/zig/issues/20414, where Zig
  0.13 couldn't compile simdutf's AVX-512 code. Zig 0.17 builds it
  for x86_64 Linux, macOS and Windows targets, so drop the workaround
  and let simdutf pick its icelake kernels at runtime on CPUs that have
  them, like a system simdutf already does.
  
  Those kernels don't leave the valid prefix in the output when they hit
  an error, which the previous commit stopped relying on.
  
  Highway's AVX-512 targets stay disabled: Highway 1.2 asks for the
  "evex512" target feature, which clang 22 removed, so they don't
  compile with the current Zig until we update to Highway 1.4. Update
  the comment there to say so.
  ```
- [`cf5519b`](https://github.com/ghostty-org/ghostty/commit/cf5519b22f910ddc7885d2ef62deb94d38d43f22) simdutf: fix AVX512 builds ([#15156](https://github.com/ghostty-org/ghostty/issues/15156)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Zig 0.13 had problems building for AVX512 so we stopped building the
  vendored simdutf and highway for those targets. If you linked Ghostty to
  a system simdutf that had AVX512 enabled you'd have problems with
  garbled input because the simdutf AVX512 kernels didn't leave the
  buffers in a valid state like other kernels did.
  
  Fixes:  #15155
  
  AI  disclosure: Claude Code was used in the preparation of this PR.
  ```
- [`393a3a7`](https://github.com/ghostty-org/ghostty/commit/393a3a7c7d6a00e34072d3936e0373451408ca6f) i18n: update Bahasa Indonesia translation ([#15117](https://github.com/ghostty-org/ghostty/issues/15117)) ([@trag1c](https://github.com/trag1c))
  ```text
  updating latest commit at
  https://github.com/ghostty-org/ghostty/commit/dce5a9464a25b946cc945ebd99c93441cd7a1e9c
  with Bahasa Indonesia translation
  ```
- [`96d3798`](https://github.com/ghostty-org/ghostty/commit/96d379822f53828ceb37dc49cb1e22eb39021681) terminal: look up a row's styles once per segment in endUpdate ([@arc-source-coder](https://github.com/arc-source-coder))
  ```text
  All runs in a pending segment belong to the same row. Resolve its cell
  storage and style column once before filling the runs. Clamp to the
  cell count so items(.style)'s capacity check is not repeated.
  
  On Windows x86-64 and aarch64 macOS, this moves the row lookup and
  capacity handling out of the per-run loop.
  ```
- [`15a4432`](https://github.com/ghostty-org/ghostty/commit/15a44323408cbc79987406a0b46452b49e935b9a) terminal: walk pending style runs as a shrinking slice in endUpdate ([@arc-source-coder](https://github.com/arc-source-coder))
  ```text
  Walk the pending runs as a shrinking slice instead of tracking each
  row’s segment with two indices.
  
  This reduces per-segment setup from 11 instructions to 5 on Windows x86-64,
  and from 9 to 5 on aarch64 macOS. LLVM can now prove the segment is nonempty,
  which removes redundant checks before comparing and filling its styles.
  ```
- [`cd16aeb`](https://github.com/ghostty-org/ghostty/commit/cd16aeb0a7724b513e25725ffc0480119f7a74e8) terminal: log stream handler errors out of line ([@arc-source-coder](https://github.com/arc-source-coder))
  ```text
  The stream handlers log errors inline in `vt` and `vtPrintAscii`, which
  puts logging and formatting code on the hot path.
  
  Move failure handling to a cold helper. On Windows x86-64, this
  reduces the stack allocation of `vtPrintAscii` from 2456 to 296 bytes.
  ```
- [`691d3f3`](https://github.com/ghostty-org/ghostty/commit/691d3f38b80a2c6382201e9d1164ef1a841526ad) terminal: simplify CSI digit parsing and accumulation ([@arc-source-coder](https://github.com/arc-source-coder))
  ```text
  `consumeCsiParams` accumulated each digit with saturating u16 operations,
  which compiled to a 16-bit `mul` and two `cmov`s on x86-64. LLVM also
  lowered its switch so that every digit was first tested as a separator,
  then as a digit, then against `MAX_PARAMS`.
  
  Accumulate in a u32 and clamp once per digit, which preserves the parser's
  u16 saturation behavior. Test for digits before the switch and skip the
  `MAX_PARAMS` check. Sequences with too many parameters are dropped at
  dispatch, so their accumulator is never used.
  
  On x86-64, LLVM now generates 14 instructions and 2 branches per digit
  instead of 23 instructions and 5 branches.
  
  ## Benchmarks
  
  `ghostty-bench +terminal-stream` on Windows x86-64:
  
  | Input         | Size   | Before (ms)   | After (ms)    | Speedup |
  | ------------- | ------ | ------------- | ------------- | ------- |
  | styled-heavy  | 120x80 | 314.5 ± 4.1   | 308.6 ± 6.9   | 1.02x   |
  | styled-multi  | 120x80 | 375.4 ± 3.3   | 360.1 ± 4.7   | 1.04x   |
  | ASCII         | 120x80 | 49.9 ± 1.5    | 49.7 ± 2.0    | 1.00x   |
  | dense_cells   | 160x50 | 112.8 ± 4.0   | 107.0 ± 3.9   | 1.05x   |
  | DOOM-fire-zig | 160x50 | 190.8 ± 3.8   | 188.2 ± 3.3   | 1.01x   |
  ```
- [`c1f4409`](https://github.com/ghostty-org/ghostty/commit/c1f4409661b0404779d16e09d820427d86815a3e) terminal: speed up UTF-8 error case in SIMD decoding ([@mitchellh](https://github.com/mitchellh))
  ```text
  DecodeUTF8 used to run simdutf's converting pass again after every
  invalid sequence and then, since #15156, decode the valid prefix a
  second time because simdutf's output is undefined on error. Every valid
  run after the first error was decoded twice. After the first error we
  now find the next one with the read-only validator and decode each
  valid run once. Clean input still takes the single fused pass.
  
  This makes the error path cheaper than it was before #15156, with no
  change on valid input.
  
  | Input         | Before #15156 | #15156 | This commit |   Wall ms (before / #15156 / this) |
  | ------------- | ------------: | -----: | ----------: | ---------------------------------: |
  | utf8-inv0     |          4270 |   4270 |        4252 |              316.3 / 316.7 / 317.0 |
  | utf8-inv0.001 |          4292 |   4392 |        4320 |              318.9 / 329.7 / 325.4 |
  | utf8-inv0.01  |          4497 |   4816 |        4502 |              343.5 / 383.2 / 360.8 |
  | utf8-inv0.1   |          6171 |   6602 |        5797 |              473.2 / 570.0 / 518.0 |
  | ascii-inv0.01 |          8123 |   8150 |        8077 |              590.2 / 585.9 / 582.3 |
  | ascii-inv0.1  |         10437 |  10576 |        9925 |              744.9 / 745.5 / 727.1 |
  | random        |         15046 |  15400 |       13241 |           1139.9 / 1189.9 / 1069.6 |
  ```
- [`582f769`](https://github.com/ghostty-org/ghostty/commit/582f769ddf6e6bfbe8ad5839de14702490eb59a6) terminal: speed up UTF-8 error case in SIMD decoding ([#15162](https://github.com/ghostty-org/ghostty/issues/15162)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  DecodeUTF8 used to run simdutf's converting pass again after every
  invalid sequence and then, since #15156, decode the valid prefix a
  second time because simdutf's output is undefined on error. Every valid
  run after the first error was decoded twice. After the first error we
  now find the next one with the read-only validator and decode each valid
  run once. Clean input still takes the single fused pass.
  
  This makes the error path cheaper than it was before #15156, with no
  change on valid input.
  
  | Input | Before #15156 | #15156 | This commit | Wall ms (before /
  #15156 / this) |
  | ------------- | ------------: | -----: | ----------: |
  ---------------------------------: |
  | utf8-inv0 | 4270 | 4270 | 4252 | 316.3 / 316.7 / 317.0 |
  | utf8-inv0.001 | 4292 | 4392 | 4320 | 318.9 / 329.7 / 325.4 |
  | utf8-inv0.01 | 4497 | 4816 | 4502 | 343.5 / 383.2 / 360.8 |
  | utf8-inv0.1 | 6171 | 6602 | 5797 | 473.2 / 570.0 / 518.0 |
  | ascii-inv0.01 | 8123 | 8150 | 8077 | 590.2 / 585.9 / 582.3 |
  | ascii-inv0.1 | 10437 | 10576 | 9925 | 744.9 / 745.5 / 727.1 |
  | random | 15046 | 15400 | 13241 | 1139.9 / 1189.9 / 1069.6 |
  ```
- [`8cf026b`](https://github.com/ghostty-org/ghostty/commit/8cf026b1608e6d3b099a05244406a0c4bd49c539) terminal: log stream handler errors out of line ([#15160](https://github.com/ghostty-org/ghostty/issues/15160)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  The stream handlers log errors inline in `vt` and `vtPrintAscii`, which
  puts logging and formatting code in the hot functions.
  
  This moves failure handling to a cold helper. On Windows x86-64, this
  reduces the stack allocation of `vtPrintAscii` from 2456 to 296 bytes.
  
  AI disclosure: Developed with Claude Code (Opus 5.5).
  ```
- [`2166b44`](https://github.com/ghostty-org/ghostty/commit/2166b446eece5f402809681105b377d8dd602378) terminal: simplify CSI digit parsing and accumulation ([#15161](https://github.com/ghostty-org/ghostty/issues/15161)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  `consumeCsiParams` accumulated each digit with saturating u16
  operations, which compiled to a 16-bit `mul` and two `cmov`s on x86-64.
  LLVM also lowered its switch so that every digit was first tested as a
  separator, then as a digit, then against `MAX_PARAMS`.
  
  This accumulates in a u32 and clamps once per digit, which preserves the
  parser's u16 saturation behavior. This also tests for digits before the
  switch and skips the `MAX_PARAMS` check in the digit path. Sequences
  with too many parameters are dropped at dispatch, so their accumulator
  is never used.
  
  On x86-64, LLVM now generates 14 instructions and 2 branches per digit
  instead of 23 instructions and 5 branches.
  
  ## Benchmarks
  
  `ghostty-bench +terminal-stream` on Windows x86-64:
  
  | Input         | Size   | Before (ms)   | After (ms)    | Speedup |
  | ------------- | ------ | ------------- | ------------- | ------- |
  | styled-heavy  | 120x80 | 314.5 ± 4.1   | 308.6 ± 6.9   | 1.02x   |
  | styled-multi  | 120x80 | 375.4 ± 3.3   | 360.1 ± 4.7   | 1.04x   |
  | ASCII         | 120x80 | 49.9 ± 1.5    | 49.7 ± 2.0    | 1.00x   |
  | dense_cells   | 160x50 | 112.8 ± 4.0   | 107.0 ± 3.9   | 1.05x   |
  | DOOM-fire-zig | 160x50 | 190.8 ± 3.8   | 188.2 ± 3.3   | 1.01x   |
  
  AI disclosure: Developed with Claude Code (Opus 5.5).
  ```
- [`f28124c`](https://github.com/ghostty-org/ghostty/commit/f28124c734bbcd0598a521623fa573a915e37157) terminal: simplify style-run processing in endUpdate ([#15163](https://github.com/ghostty-org/ghostty/issues/15163)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  A couple of small codegen improvements to `RenderState.endUpdate`: walk
  pending style runs as a shrinking slice, and look up each row’s styles
  once per segment rather than once per run.
  
  This reduces segment setup and removes redundant checks on Windows
  x86-64 and in cross-compiled aarch64 macOS output.
  
  AI disclosure: Developed with Claude Code (Opus 5.5).
  ```
- [`ef1649c`](https://github.com/ghostty-org/ghostty/commit/ef1649c8536132f1bb8ac80824a93ef0c2811c95) ci: shard the unit tests, run one test shard per core ([@mitchellh](https://github.com/mitchellh))
  ```text
  This adds a new custom Zig test runner (copied from Zig 0.17's test runner
  with ~66 lines added) to add support for sharding tests
  equally/naively.
  
  We run our unit tests now through this new runner and shard by core
  count (up to 64) and this drops out test times significantly (basically
  by a multiple of core count). Timings on my machines shown below.
  
  A couple more changes along the way to speed up CI:
  
  - We build tests using Zig's self-hosted backend instead of LLVM. This
    sped up our compile times by almost 4x.
  
  - The two slowest tests were mostly spending time in integrity checks.
    We now pause integrity and run it once per page instead of per op.
  
  - build-libghostty-vt-features builds its eleven -Dvt-features
    configurations as a matrix instead of a loop in one job. W
  
  Speed changes for me on my 16-core Linux machine (except the last one):
  
  | Step                                       |       Before |                 After |
  | ------------------------------------------ | -----------: | --------------------: |
  | Compile ghostty-test                       | 210 s (LLVM) |    66 s (self-hosted) |
  | `zig build test`, compile and run          |      ~1400 s | 243 s wall, 912 s CPU |
  | snapshot.page hyperlink map test           |        199 s |                  13 s |
  | PageList backfill pin remap test           |        111 s |                  16 s |
  | `zig build test-lib-vt` on a 30-core Mac   |      ~24 min |                 4 min |
  ```
- [`5fa3bce`](https://github.com/ghostty-org/ghostty/commit/5fa3bce60094cb95d272f8a7c9836a6d8eb1d66b) build: run the valgrind test shards at the same time ([@mitchellh](https://github.com/mitchellh))
  ```text
  | Shards | Before   | After    | Longest shard | Peak RSS per process |
  | -----: | -------: | -------: | ------------: | -------------------: |
  |      1 |          | 17.1 min |      17.0 min |              1.16 GB |
  |      2 |          | 11.3 min |      11.2 min |              0.95 GB |
  |      4 |          |  8.9 min |       8.8 min |              0.82 GB |
  |      8 |          |  7.1 min |       7.0 min |              0.76 GB |
  |     16 | 20.2 min |  7.1 min |       7.1 min |              0.71 GB |
  ```
- [`f22d3ee`](https://github.com/ghostty-org/ghostty/commit/f22d3ee243bf8faa77da98355cc34f1bb27df488) ci: run the GTK and -Dsimd=false test jobs on the 8 vCPU runner ([@mitchellh](https://github.com/mitchellh))
  ```text
  This moves the two test-running jobs to the md runner.
  
  | Job                       | Runner | Test step |    Total |
  | ------------------------- | ------ | --------: | -------: |
  | test                      | md     |   3.1 min |  5.0 min |
  | GTK x11=true wayland=true | sm     |   8.3 min | 10.1 min |
  | Test -Dsimd=false         | sm     |   8.4 min |  8.6 min |
  ```
- [`dd22777`](https://github.com/ghostty-org/ghostty/commit/dd22777727b4be15275dce40e60f50b32749a831) ci: let Zig fetch packages on macOS instead of nix build .#deps ([@mitchellh](https://github.com/mitchellh))
- [`0ae4cb5`](https://github.com/ghostty-org/ghostty/commit/0ae4cb559fcdae34e21b5dcbfe181be07d475c02) terminal: halve the op counts of the printSlice differential tests ([@mitchellh](https://github.com/mitchellh))
  ```text
  | Test | Before | After |
  | ---- | -----: | ----: |
  | printSlice differential fuzz vs print | 75.4 s | 29.6 s |
  | printSlice differential fuzz vs print, CJK with spaces | 92.5 s | 30.1 s |
  ```
- [`f53b078`](https://github.com/ghostty-org/ghostty/commit/f53b0787c972f531bf9f0b3a84b2c1d8c07f1a63) ci: set up the FreeBSD VM while the test binary builds ([@mitchellh](https://github.com/mitchellh))
  ```text
  | Step                       | Before | After |
  | -------------------------- | -----: | ----: |
  | Build the test binary      |   174s |       |
  | Set up the VM              |    70s |       |
  | Build and set up together  |        |  178s |
  | Total                      |   244s |  178s |
  ```
- [`6cf5070`](https://github.com/ghostty-org/ghostty/commit/6cf50702dd1e0eb7cf86e354a9bc1f1220e8f0d5) ci: keep the Windows libghostty-vt Zig cache across runs ([@mitchellh](https://github.com/mitchellh))
  ```text
  | Step                  |   Cold |   Warm |
  | --------------------- | -----: | -----: |
  | zig build test-lib-vt | 13m00s |  6m47s |
  | Whole job             | 16m44s | 10m03s |
  ```
- [`d180d10`](https://github.com/ghostty-org/ghostty/commit/d180d1068b97ceae99ed5724cac55ffff2df693c) ci: run build-dist-lib-vt on the md runner ([@mitchellh](https://github.com/mitchellh))
  ```text
  | distcheck -Demit-lib-vt=true, cold cache | 4 cores | 8 cores |
  | ---------------------------------------- | ------: | ------: |
  | Wall time                                |   795 s |   482 s |
  | User CPU time                            |  1751 s |  1796 s |
  ```
- [`c3b594a`](https://github.com/ghostty-org/ghostty/commit/c3b594ad2b8a4323d3bc555a84f5e579e43d7009) ci: shard the unit tests, run one test shard per core ([#15169](https://github.com/ghostty-org/ghostty/issues/15169)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  This adds a new custom Zig test runner (copied from Zig 0.17's test
  runner with ~66 lines added) to add support for sharding tests
  equally/naively.
  
  We run our unit tests now through this new runner and shard by core
  count (up to 64) and this drops out test times significantly (basically
  by a multiple of core count). Timings on my machines shown below.
  
  A couple more changes along the way to speed up CI:
  
  - We build tests using Zig's self-hosted backend instead of LLVM. This
  sped up our compile times by almost 4x.
  
  - The two slowest tests were mostly spending time in integrity checks.
  We now pause integrity and run it once per page instead of per op.
  
  - build-libghostty-vt-features builds its eleven -Dvt-features
  configurations as a matrix instead of a loop in one job. W
  
  Speed changes for me on my 16-core Linux machine (except the last one):
  
  | Step | Before | After |
  | ------------------------------------------ | -----------: |
  --------------------: |
  | Compile ghostty-test | 210 s (LLVM) | 66 s (self-hosted) |
  | `zig build test`, compile and run | ~1400 s | 243 s wall, 912 s CPU |
  | snapshot.page hyperlink map test | 199 s | 13 s |
  | PageList backfill pin remap test | 111 s | 16 s |
  | `zig build test-lib-vt` on a 30-core Mac | ~24 min | 4 min |
  
  **AI usage:** Fable validated the plan (I proposed sharding), I did the
  custom build runner fork, Opus did the YAML changes, I wrote this
  message.
  ```
- [`ed9a7f5`](https://github.com/ghostty-org/ghostty/commit/ed9a7f505a1c9fd9eb229d99f38dd37f21c22bf6) build(deps): bump peter-evans/create-pull-request from 8.1.1 to 8.1.2 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [peter-evans/create-pull-request](https://github.com/peter-evans/create-pull-request) from 8.1.1 to 8.1.2.
  - [Release notes](https://github.com/peter-evans/create-pull-request/releases)
  - [Commits](https://github.com/peter-evans/create-pull-request/compare/5f6978faf089d4d20b00c7766989d076bb2fc7f1...15733dbdfeedb4f7fdb73d13c6f5ac83b710fab8)
  
  ---
  updated-dependencies:
  - dependency-name: peter-evans/create-pull-request
    dependency-version: 8.1.2
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
  ```
- [`17dec4e`](https://github.com/ghostty-org/ghostty/commit/17dec4ee0ceb58bb407e228e4a9f424d82463505) build(deps): bump peter-evans/create-pull-request from 8.1.1 to 8.1.2 ([#15171](https://github.com/ghostty-org/ghostty/issues/15171)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Bumps
  [peter-evans/create-pull-request](https://github.com/peter-evans/create-pull-request)
  from 8.1.1 to 8.1.2.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/peter-evans/create-pull-request/releases">peter-evans/create-pull-request's
  releases</a>.</em></p>
  <blockquote>
  <h2>Create Pull Request v8.1.2</h2>
  <h2>What's Changed</h2>
  <ul>
  <li>Update distribution by <a
  href="https://github.com/actions-bot"><code>@​actions-bot</code></a> in
  <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4361">peter-evans/create-pull-request#4361</a></li>
  <li>build(deps-dev): bump the npm group with 2 updates by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4372">peter-evans/create-pull-request#4372</a></li>
  <li>refactor: replace <code>uuid</code> dep with Node.js built-in
  <code>crypto.randomUUID</code> by <a
  href="https://github.com/peter-evans"><code>@​peter-evans</code></a> in
  <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4377">peter-evans/create-pull-request#4377</a></li>
  <li>build(deps): update to jest 30 by <a
  href="https://github.com/peter-evans"><code>@​peter-evans</code></a> in
  <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4388">peter-evans/create-pull-request#4388</a></li>
  <li>build(deps-dev): bump the npm group across 1 directory with 7
  updates by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4391">peter-evans/create-pull-request#4391</a></li>
  <li>build(deps-dev): bump undici from 6.25.0 to 6.27.0 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4386">peter-evans/create-pull-request#4386</a></li>
  <li>build(deps-dev): bump js-yaml from 4.2.0 to 5.0.0 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4387">peter-evans/create-pull-request#4387</a></li>
  <li>chore: pin actions to commit shas by <a
  href="https://github.com/peter-evans"><code>@​peter-evans</code></a> in
  <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4406">peter-evans/create-pull-request#4406</a></li>
  <li>build(deps): bump actions/checkout from 6.0.3 to 7.0.0 in the
  github-actions group by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4411">peter-evans/create-pull-request#4411</a></li>
  <li>build(deps-dev): bump the npm group with 2 updates by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4418">peter-evans/create-pull-request#4418</a></li>
  <li>build(deps-dev): bump js-yaml from 5.2.0 to 5.2.1 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4423">peter-evans/create-pull-request#4423</a></li>
  <li>build(deps-dev): bump js-yaml from 5.2.1 to 5.2.2 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4430">peter-evans/create-pull-request#4430</a></li>
  <li>build(deps-dev): bump the npm group with 4 updates by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4436">peter-evans/create-pull-request#4436</a></li>
  <li>build(deps): bump the github-actions group with 2 updates by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4435">peter-evans/create-pull-request#4435</a></li>
  <li>build(deps): bump brace-expansion by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4446">peter-evans/create-pull-request#4446</a></li>
  <li>build(deps-dev): bump the npm group with 4 updates by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4452">peter-evans/create-pull-request#4452</a></li>
  <li>Update distribution by <a
  href="https://github.com/actions-bot"><code>@​actions-bot</code></a> in
  <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4457">peter-evans/create-pull-request#4457</a></li>
  <li>build(deps-dev): bump browserslist from 4.28.4 to 4.28.8 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4462">peter-evans/create-pull-request#4462</a></li>
  <li>build(deps-dev): bump js-yaml from 4.2.0 to 5.4.2 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4468">peter-evans/create-pull-request#4468</a></li>
  <li>build(deps-dev): bump undici from 6.28.0 to 6.29.0 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4478">peter-evans/create-pull-request#4478</a></li>
  <li>build(deps-dev): bump the npm group with 4 updates by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4483">peter-evans/create-pull-request#4483</a></li>
  <li>build(deps): bump brace-expansion by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4486">peter-evans/create-pull-request#4486</a></li>
  <li>build(deps-dev): bump handlebars from 4.7.9 to 4.7.10 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4494">peter-evans/create-pull-request#4494</a></li>
  <li>build(deps-dev): bump undici from 6.29.0 to 6.29.1 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4504">peter-evans/create-pull-request#4504</a></li>
  <li>build(deps): bump the github-actions group with 3 updates by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4510">peter-evans/create-pull-request#4510</a></li>
  <li>build(deps-dev): bump the npm group with 4 updates by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4509">peter-evans/create-pull-request#4509</a></li>
  <li>Fix submodule deletion with <code>sign-commits</code> by <a
  href="https://github.com/MrSubidubi"><code>@​MrSubidubi</code></a> in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4473">peter-evans/create-pull-request#4473</a></li>
  </ul>
  <h2>New Contributors</h2>
  <ul>
  <li><a
  href="https://github.com/MrSubidubi"><code>@​MrSubidubi</code></a> made
  their first contribution in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4473">peter-evans/create-pull-request#4473</a></li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/peter-evans/create-pull-request/compare/v8.1.1...v8.1.2">https://github.com/peter-evans/create-pull-request/compare/v8.1.1...v8.1.2</a></p>
  </blockquote>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/15733dbdfeedb4f7fdb73d13c6f5ac83b710fab8"><code>15733db</code></a>
  fix: submodule deletion with <code>sign-commits</code> (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4473">#4473</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/3afad46a91e1234a4e2800ffa47bd6c2a6b66b6c"><code>3afad46</code></a>
  build(deps-dev): bump the npm group with 4 updates (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4509">#4509</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/aee70bea9c02648f8341785c1d3c9ea1ed236345"><code>aee70be</code></a>
  build(deps): bump the github-actions group with 3 updates (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4510">#4510</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/86c87cfdd87dd582eb8b8f226cfec4e09d825326"><code>86c87cf</code></a>
  build(deps-dev): bump undici from 6.29.0 to 6.29.1 (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4504">#4504</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/bd09a93810788ce61d2d5fb7d6b221b9b4a4aab7"><code>bd09a93</code></a>
  build(deps-dev): bump handlebars from 4.7.9 to 4.7.10 (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4494">#4494</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/59910dc44801a4d984ba473b7c2f20b850f9a584"><code>59910dc</code></a>
  build(deps): bump brace-expansion (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4486">#4486</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/753b4376e5ffbead0e18763fa5cb8d642f91a594"><code>753b437</code></a>
  build(deps-dev): bump the npm group with 4 updates (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4483">#4483</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/abadea5d9424d1faad6a446b8c98516703d32a88"><code>abadea5</code></a>
  build(deps-dev): bump undici from 6.28.0 to 6.29.0 (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4478">#4478</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/11e8dc7c9cc95aabee9cfaa85faaec8b50907340"><code>11e8dc7</code></a>
  build(deps-dev): bump js-yaml from 4.2.0 to 5.4.2 (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4468">#4468</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/c9f8b51aaac1dfba340a97878061732b0e738ec1"><code>c9f8b51</code></a>
  build(deps-dev): bump browserslist from 4.28.4 to 4.28.8 (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4462">#4462</a>)</li>
  <li>Additional commits viewable in <a
  href="https://github.com/peter-evans/create-pull-request/compare/5f6978faf089d4d20b00c7766989d076bb2fc7f1...15733dbdfeedb4f7fdb73d13c6f5ac83b710fab8">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=peter-evans/create-pull-request&package-manager=github_actions&previous-version=8.1.1&new-version=8.1.2)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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
- [`d0addb9`](https://github.com/ghostty-org/ghostty/commit/d0addb9cdf9a30901bd953421dccada3bf610d7c) terminal: keep the pruned page's memory when grow prunes by lines ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15157
  
  The problem is that line limit is enforced in the middle of a page vs
  byte limit which is enforced only when a new page is allocated.
  
  When a line limit was hit, we would fully decommit the backing memory. A
  steadily filled terminal would then shortly fault it back in. As a
  result, there were dozens of page faults more than byte limits.
  
  The line limit being checked in the middle of `grow()` turned out not to
  be expensive. The decommit/fault was expensive. By retaining the memory
  we're able to get back pretty much all the performance compared to byte
  limits.
  
  The cost is that we always have ~1 extra allocated page (~300KB) for an
  idle terminal at its line limit. But that's a small price to pay for the
  performance win!
  
  Benchmarking from Opus: Throughput writing 166 MB of ASCII at 200x50, MB/s,
  median of 5 runs on Linux (Ryzen 5800X) and 9 runs on macOS (Apple M5 Ultra):
  
  | Scrollback limit     | Linux before | Linux after | macOS before | macOS after |
  | -------------------- | -----------: | ----------: | -----------: | ----------: |
  | default (10 MB)      |        2,003 |       2,041 |        4,242 |       4,326 |
  | max lines 1,000      |          298 |       1,983 |        2,214 |       4,093 |
  | max lines 10,000     |          293 |       1,861 |        2,157 |       4,010 |
  | max bytes 18,276,352 |        1,834 |       1,833 |        4,116 |       4,122 |
  | unlimited            |          304 |         312 |        1,626 |       1,641 |
  ```
- [`1450c11`](https://github.com/ghostty-org/ghostty/commit/1450c11b6eca1490fdcb9140d02089010d97717e) terminal: keep the pruned page's memory when grow prunes by lines ([#15173](https://github.com/ghostty-org/ghostty/issues/15173)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15157
  
  The problem is that line limit is enforced in the middle of a page vs
  byte limit which is enforced only when a new page is allocated.
  
  When a line limit was hit, we would fully decommit the backing memory. A
  steadily filled terminal would then shortly fault it back in. As a
  result, there were dozens of page faults more than byte limits.
  
  The line limit being checked in the middle of `grow()` turned out not to
  be expensive. The decommit/fault was expensive. By retaining the memory
  we're able to get back pretty much all the performance compared to byte
  limits.
  
  The cost is that we always have ~1 extra allocated page (~300KB) for an
  idle terminal at its line limit. But that's a small price to pay for the
  performance win!
  
  Benchmarking from Opus: Throughput writing 166 MB of ASCII at 200x50,
  MB/s, median of 5 runs on Linux (Ryzen 5800X) and 9 runs on macOS (Apple
  M5 Ultra). **Higher is better (MB/s).**
  
  | Scrollback limit | Linux before | Linux after | macOS before | macOS
  after |
  | -------------------- | -----------: | ----------: | -----------: |
  ----------: |
  | default (10 MB) | 2,003 | 2,041 | 4,242 | 4,326 |
  | max lines 1,000 | 298 | 1,983 | 2,214 | 4,093 |
  | max lines 10,000 | 293 | 1,861 | 2,157 | 4,010 |
  | max bytes 18,276,352 | 1,834 | 1,833 | 4,116 | 4,122 |
  | unlimited | 304 | 312 | 1,626 | 1,641 |
  
  **AI usage:** I directed Opus what to measure for me and babysat its
  measurements while it ran them in the background. I directed it to try a
  couple paths (as noted above), which I thought of myself. Ultimately I
  picked the path that made most sense, and cleaned up that code. Opus ran
  the benchmarks.
  ```
- [`bd1e6a4`](https://github.com/ghostty-org/ghostty/commit/bd1e6a43476325dbf37939de939eac326696b08f) Update VOUCHED list ([#15175](https://github.com/ghostty-org/ghostty/issues/15175)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15168#discussioncomment-19510462)
  from @bo2themax.
  
  Vouch: @nurpax
  ```
- [`fbb6dbe`](https://github.com/ghostty-org/ghostty/commit/fbb6dbe7ea5c1ce6df14ef82e00779a568cdb2a2) i18n: Dutch translations for command palette ([#15179](https://github.com/ghostty-org/ghostty/issues/15179)) ([@mtak](https://github.com/mtak))
  ```text
  Added new translations for the command palette changes.
  ```
- [`c4b91fe`](https://github.com/ghostty-org/ghostty/commit/c4b91fe4c7db89e3c6300180a279237bb2737f38) terminal/kitty: keep a replaced image until its transmission ends ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15124
  
  For a chunked transmission, we now keep the old image until the
  transmission ends (success or failure). The spec mandates we do delete
  the old iamge in either cause but doesn't specify _when_.
  
  Kitty itself deletes the images immediately on the first chunk, so this
  breaks from that behavior but I think results in something nicer that is
  spec compliant.
  
  The result of this is that during chunking, the old image continues to
  show until the operation is done.
  
  Spec: https://sw.kovidgoyal.net/kitty/graphics-protocol/
  Kitty: https://github.com/kovidgoyal/kitty/blob/v0.48.2/kitty/graphics.c#L725-L729
  ```
- [`6671592`](https://github.com/ghostty-org/ghostty/commit/6671592445a400219034194b9d0116029b1c5c9d) Update VOUCHED list ([#15187](https://github.com/ghostty-org/ghostty/issues/15187)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by
  [comment](https://github.com/ghostty-org/ghostty/issues/15185#issuecomment-6771820967)
  from @pluiedev.
  
  Denounce: @jischeng
  ```
- [`de70b9f`](https://github.com/ghostty-org/ghostty/commit/de70b9f476c39ce3f5b293ecba813b674f037a80) terminal/kitty: keep a replaced image until its transmission ends ([#15184](https://github.com/ghostty-org/ghostty/issues/15184)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15124
  
  For a chunked transmission, we now keep the old image until the
  transmission ends (success or failure). The spec mandates we do delete
  the old iamge in either cause but doesn't specify _when_.
  
  Kitty itself deletes the images immediately on the first chunk, so this
  breaks from that behavior but I think results in something nicer that is
  spec compliant.
  
  The result of this is that during chunking, the old image continues to
  show until the operation is done.
  
  Spec: https://sw.kovidgoyal.net/kitty/graphics-protocol/
  Kitty:
  https://github.com/kovidgoyal/kitty/blob/v0.48.2/kitty/graphics.c#L725-L729
  ```
- [`9899c07`](https://github.com/ghostty-org/ghostty/commit/9899c0707767d93ad26e587c896a9a2761273b26) build: don't export the memset quirk on Darwin ([@mitchellh](https://github.com/mitchellh))
- [`a5eeb89`](https://github.com/ghostty-org/ghostty/commit/a5eeb897906a6f15daf046422b001753ef68f0d6) build: make libsystem_override.sh independent of locale and PATH ([@mitchellh](https://github.com/mitchellh))
- [`58ab25a`](https://github.com/ghostty-org/ghostty/commit/58ab25af435128a30866500764f1e6c6524381cf) build: don't export the memset quirk on x86_64 ([@mitchellh](https://github.com/mitchellh))
- [`1b22f33`](https://github.com/ghostty-org/ghostty/commit/1b22f331a58a5be5ede2f1d76b7793d4130b4072) libghostty: don't export the memset quirk on Darwin or x86_64 ([#15189](https://github.com/ghostty-org/ghostty/issues/15189)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  The memset we ship (see `quirks_memset.zig` on why) was causing issues
  for statically linked Darwin builds because it was taking priority when
  you really want to use libSystems (which is good enough).
  
  This PR measured our memset and found that on Darwin and Linux x86_64 we
  don't need the quirk anymore. On Darwin you get libSystem and on Linux
  you get Zig's compiler_rt which fixed the performance issues in 0.17. In
  both cases, benchmarks are a wash (within 1% both directions).
  
  For everyone else, but notably Linux aarch64, our memset is still
  significantly faster and we keep it.
  
  This adds CI checks to ensure that our macOS static archives don't
  define these symbols.
  
  **AI usage:** At my direction, it ran the benchmarks on machines with
  parameters I requested. It wrote the YAML plus libsystem override script
  changes. I wrote all the comments and everything else.
  ```
- [`2abe8a7`](https://github.com/ghostty-org/ghostty/commit/2abe8a7df8a39527e500867484ca04b5e58e3b21) use glibc's memset, memcpy, memmove when dynamically linked ([@mitchellh](https://github.com/mitchellh))
  ```text
  Follow up to #15189.
  
  Our Linux executables never used glibc's `memset`, `memcpy`, or
  `memmove` even though they link glibc, because Zig's bundled compiler_rt
  always took priority (a weak symbol in the same binary always takes priority
  over a linked symbol).
  
  glibc's implementation benchmark faster in every benchmark we have,
  and they do runtime CPU feature discovery. For e.g. `-Dcpu=baseline`,
  Zig's compiler_rt uses SSE2 whereas glibc gets the full CPU support of
  whatever you're running.
  
  To make this work we have to do some inline assembly to build a
  trampoline to forward to the versioned glibc symbol. For all symbols, we
  use the oldest glibc version possible for each architecture. Its
  literally the first version supported except for x86_64 since the oldest
  has a fixed SSE2 routine which makes it not worth it.
  
  Benchmarks:
  
  | Workload                | arm64 before | arm64 after | x86_64 before | x86_64 after |
  | ----------------------- | -----------: | ----------: | ------------: | -----------: |
  | ASCII                   |        146.5 |       146.1 |         238.8 |        223.9 |
  | ASCII, no scrollback    |        224.9 |       172.7 |         258.2 |        232.3 |
  | ASCII, 50 MB scrollback |        173.3 |       169.3 |         385.3 |        377.2 |
  | UTF-8                   |        244.0 |       244.3 |         380.0 |        379.8 |
  | Erase                   |        291.1 |       288.9 |         346.6 |        346.3 |
  | Erase with scroll-clear |        645.3 |       647.0 |       1,115.9 |      1,074.8 |
  | Erase, 300x100          |        488.9 |       490.7 |         438.4 |        440.5 |
  | `+terminal-resize`      |         74.6 |        67.2 |         119.5 |        114.4 |
  ```
- [`ea8b12a`](https://github.com/ghostty-org/ghostty/commit/ea8b12a8a9894b5259c441eadd8f6f0c65e215af) use glibc's memset, memcpy, memmove when dynamically linked ([#15191](https://github.com/ghostty-org/ghostty/issues/15191)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Follow up to #15189.
  
  Our Linux executables never used glibc's `memset`, `memcpy`, or
  `memmove` even though they link glibc, because Zig's bundled compiler_rt
  always took priority (a weak symbol in the same binary always takes
  priority over a linked symbol).
  
  glibc's implementation benchmark faster in every benchmark we have, and
  they do runtime CPU feature discovery. For e.g. `-Dcpu=baseline`, Zig's
  compiler_rt uses SSE2 whereas glibc gets the full CPU support of
  whatever you're running.
  
  To make this work we have to do some inline assembly to build a
  trampoline to forward to the versioned glibc symbol. For all symbols, we
  use the oldest glibc version possible for each architecture. Its
  literally the first version supported except for x86_64 since the oldest
  has a fixed SSE2 routine which makes it not worth it.
  
  Benchmarks (ms, lower is better):
  
  | Workload | arm64 before | arm64 after | x86_64 before | x86_64 after |
  | ----------------------- | -----------: | ----------: | ------------: |
  -----------: |
  | ASCII | 146.5 | 146.1 | 238.8 | 223.9 |
  | ASCII, no scrollback | 224.9 | 172.7 | 258.2 | 232.3 |
  | ASCII, 50 MB scrollback | 173.3 | 169.3 | 385.3 | 377.2 |
  | UTF-8 | 244.0 | 244.3 | 380.0 | 379.8 |
  | Erase | 291.1 | 288.9 | 346.6 | 346.3 |
  | Erase with scroll-clear | 645.3 | 647.0 | 1,115.9 | 1,074.8 |
  | Erase, 300x100 | 488.9 | 490.7 | 438.4 | 440.5 |
  | `+terminal-resize` | 74.6 | 67.2 | 119.5 | 114.4 |
  
  **AI usage:** I wrote the Zig, Fable helped me with the inline assembly
  since I wasn't super familiar how to manually do versioned symbols that
  way, Opus ran the benchmarks and did binary inspection across a variety
  of targets and glibc versions.
  ```
- [`9b848b0`](https://github.com/ghostty-org/ghostty/commit/9b848b0f5c1f5e18611d89a570540df9ad2333d1) libghostty: restored snapshot keeps final page capacity max size ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15192
  
  Typically during snapshot decode, we decode into an exact-sized page as
  requested by the snapshot. This means that the final page was allocated
  wastefully and the next write would immediately force an allocation.
  
  The SCREEN decoder now gives the last page as many rows as fit in its
  pool item (`PageList.fillPooled`), and the PAGE decoder accepts a
  destination with more rows than advertised. History pages are unchanged
  since they never grow, and so is the snapshot format.
  ```
- [`a622196`](https://github.com/ghostty-org/ghostty/commit/a622196c930138f312884382ab784e45b9ab653b) libghostty: restored snapshot keeps final page capacity max size ([#15195](https://github.com/ghostty-org/ghostty/issues/15195)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15192
  
  Typically during snapshot decode, we decode into an exact-sized page as
  requested by the snapshot. This means that the final page was allocated
  wastefully and the next write would immediately force an allocation.
  
  The SCREEN decoder now gives the last page as many rows as fit in its
  pool item (`PageList.fillPooled`), and the PAGE decoder accepts a
  destination with more rows than advertised. History pages are unchanged
  since they never grow, and so is the snapshot format.
  ```
- [`4edde79`](https://github.com/ghostty-org/ghostty/commit/4edde79c034023e35249a296803bd7e1f30bb2be) macos: fix split activation mouse handling ([@nurpax](https://github.com/nurpax))
  ```text
  Double-clicking an inactive split can select text in the previously
  focused split. The first click activates the new split, but is stopped
  before AppKit receives it. AppKit then sends the second click to the
  old split.
  
  Let AppKit receive the first click, and suppress it in mouseDown and
  mouseUp instead so it is not forwarded to the terminal.
  
  for #14901, #15168
  ```
- [`ab2f658`](https://github.com/ghostty-org/ghostty/commit/ab2f658b17fd58ce8ecf4f5f1b8a9c66991a9a9d) build: support -Demit-lib-vt and -Demit-exe together ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15080
  
  The combined install is layout and byte-identical to the two separate installs
  except for the prefix in the pkg-config files and the exe itself of
  course because our exe builds aren't perfectly reproducible.
  ```
- [`290100c`](https://github.com/ghostty-org/ghostty/commit/290100c5dbab9461ea3905e6a344f6d6db14e30f) build: support -Demit-lib-vt and -Demit-exe together ([#15196](https://github.com/ghostty-org/ghostty/issues/15196)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #15080
  
  The combined install is layout and byte-identical to the two separate
  installs except for the prefix in the pkg-config files and the exe
  itself of course because our exe builds aren't perfectly reproducible.
  ```
- [`2693982`](https://github.com/ghostty-org/ghostty/commit/2693982f8e20186c9a1e1c59dfb97f41ef3f57a0) macOS: fix split activation mouse handling ([#15190](https://github.com/ghostty-org/ghostty/issues/15190)) ([@bo2themax](https://github.com/bo2themax))
  ```text
  The original macOS bug opened in a discussion #14901. Further explained
  in my accepted vouch request #15168.
  
  In short, the issue is double-clicking an inactive split on macOS
  selects text in the previously focused split. The first click changes
  focus but is stopped before AppKit receives it, so AppKit sends
  subsequent mouse events to the old split. Discussion #14901 has a video
  capture of how it misbehaves.
  
  Tested on macOS.
  
  **AI use**: I did use Codex to draft the changes, although tbh, rewrote
  the code comments and the code by hand many times to make it as easy as
  possible to understand (for myself and for reviewers).
  ```
- [`8ad3f60`](https://github.com/ghostty-org/ghostty/commit/8ad3f607fd951985f8657d72e7bcc989ea636a4c) terminal: prompt redraw on resize no longer leaves stale prompts ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #13629
  Fixes #14751
  Supersedes #14707
  
  When a resize changes the column count and the shell redraws its prompt
  (OSC 133), we previously could leave stale prompt rows behind. Each resize
  added another copy, and this caused issues most visibly with prmpts that
  used the whole line, like powerlevel10k.
  
  Two separate bugs here.
  
  (1) Reflow copied a row's semantic prompt mark onto every row it split
  the row into, and a joined row took the mark of the last row joined into it.
  
  (2) We clear the prompt after the reflow, so the clear looked for the prompt
  start using those wrong marks. Narrowing cleared from a later start and
  left the top of the prompt behind. Widening walked past the missing
  start and also cleared the previous prompt.
  
  Reflow now marks only the first row of a prompt as the prompt start,
  the same as if the prompt were printed at the new width. This also
  fixes jump to prompt and other prompt features for older prompts in
  scrollback.
  
  For the redraw, we now find the prompt start before the resize and
  track it with a pin. Column reflow writes the prompt rows as blank rows
  that each end their line (`PageList.Resize.blank`), so the prompt keeps
  the row count it had at the old width. That matters because after
  SIGWINCH, zsh moves the cursor up by the number of rows the prompt took
  at the old width and then redraws. We clear from the pin after the
  resize, so a failed resize still leaves the prompt untouched.
  ```
- [`e6076b3`](https://github.com/ghostty-org/ghostty/commit/e6076b3a6e6d4bc603a17324c7f40a859d6b8b3a) terminal: prompt redraw on resize no longer leaves stale prompts ([#15199](https://github.com/ghostty-org/ghostty/issues/15199)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes #13629
  Fixes #14751
  Supersedes #14707
  
  When a resize changes the column count and the shell redraws its prompt
  (OSC 133), we previously could leave stale prompt rows behind. Each
  resize added another copy, and this caused issues most visibly with
  prmpts that used the whole line, like powerlevel10k.
  
  Two separate bugs here.
  
  (1) Reflow copied a row's semantic prompt mark onto every row it split
  the row into, and a joined row took the mark of the last row joined into
  it.
  
  (2) We clear the prompt after the reflow, so the clear looked for the
  prompt start using those wrong marks. Narrowing cleared from a later
  start and left the top of the prompt behind. Widening walked past the
  missing start and also cleared the previous prompt.
  
  Reflow now marks only the first row of a prompt as the prompt start, the
  same as if the prompt were printed at the new width. This also fixes
  jump to prompt and other prompt features for older prompts in
  scrollback.
  
  For the redraw, we now find the prompt start before the resize and track
  it with a pin. Column reflow writes the prompt rows as blank rows that
  each end their line (`PageList.Resize.blank`), so the prompt keeps the
  row count it had at the old width. That matters because after SIGWINCH,
  zsh moves the cursor up by the number of rows the prompt took at the old
  width and then redraws. We clear from the pin after the resize, so a
  failed resize still leaves the prompt untouched.
  
  **AI usage:** Simultaneously found the issue with Fable, I fixed the
  primary logic, Opus wrote tests and ran differential tests across a
  variety of prompts to validate it. It did find a couple bugs in my logic
  which I then fixed.
  ```
- [`afeed2e`](https://github.com/ghostty-org/ghostty/commit/afeed2e6e5bef27060ec19237facf6407f68351c) ci: pin LXD to 5.21 for the snap build ([@mitchellh](https://github.com/mitchellh))
- [`f7d91fa`](https://github.com/ghostty-org/ghostty/commit/f7d91fa456b5c1ad6e8785acda1018f4a1c7009e) terminal: search thread test no longer crashes on timeout ([@mitchellh](https://github.com/mitchellh))
- [`da2a39f`](https://github.com/ghostty-org/ghostty/commit/da2a39fb7f8a918e847ed7aac69f25b97b11f2db) CI Fixes ([#15200](https://github.com/ghostty-org/ghostty/issues/15200)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Fixes a couple issues that have been causing problems in CI:
  
  - Pin LXD for Snap builds, they fail with LXD 6 atm. I didn't look into
  this further. I'm prioritizing green first.
  - Valgrind tests found a race condition in a test where we could access
  corrupt memory. This was in a test only, so fix that to avoid the crash.
  ```
- [`af57d7e`](https://github.com/ghostty-org/ghostty/commit/af57d7eda2050e65da30010f25962c31badc746a) ci: wait for snapd before installing lxd ([@mitchellh](https://github.com/mitchellh))
- [`108cacb`](https://github.com/ghostty-org/ghostty/commit/108cacb17ed8990840cd14abfce43d8ed8503ca1) libghostty-vt: set version to 1.0.1-dev ([@mitchellh](https://github.com/mitchellh))
- [`d9a9b34`](https://github.com/ghostty-org/ghostty/commit/d9a9b34fcc52cb327b8f77a9392dc1aae7bffe45) doxygen: release notes for libghostty ([@mitchellh](https://github.com/mitchellh))
- [`55ff97e`](https://github.com/ghostty-org/ghostty/commit/55ff97ec363a05e81467a928eb85df5b948d6a69) libghostty: move tree to 1.0.2 dev ([@mitchellh](https://github.com/mitchellh))
- [`fa70e8b`](https://github.com/ghostty-org/ghostty/commit/fa70e8b28d84d8b7e30db31c176e55b5e9c851f5) Update VOUCHED list ([#15208](https://github.com/ghostty-org/ghostty/issues/15208)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15077#discussioncomment-19552828)
  from @jcollie.
  
  Vouch: @montmejat
  ```
- [`c6174c8`](https://github.com/ghostty-org/ghostty/commit/c6174c88f42b48adb14857c9233b16f6947ab732) Update VOUCHED list ([#15209](https://github.com/ghostty-org/ghostty/issues/15209)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15203#discussioncomment-19553167)
  from @jcollie.
  
  Vouch: @krios2146
  ```
- [`73b201e`](https://github.com/ghostty-org/ghostty/commit/73b201ed3355622eb4e6ff8c3fb703fb1fed702c) docs: fix prettier error in vt release notes ([@jcollie](https://github.com/jcollie))
- [`72ac7dc`](https://github.com/ghostty-org/ghostty/commit/72ac7dced84e96a5d5214d005d59eadd10da27bb) docs: fix prettier error in vt release notes ([#15211](https://github.com/ghostty-org/ghostty/issues/15211)) ([@mitchellh](https://github.com/mitchellh))
- [`cf3a8a6`](https://github.com/ghostty-org/ghostty/commit/cf3a8a6594eec899fe6335465668c60f2281ce9c) Update VOUCHED list ([#15213](https://github.com/ghostty-org/ghostty/issues/15213)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15212#discussioncomment-19566389)
  from @trag1c.
  
  Denounce: @MisterWanted
  ```
- [`52cd6c9`](https://github.com/ghostty-org/ghostty/commit/52cd6c9f15a313c3b668be37017a5932a7d2364b) build(deps): bump peter-evans/create-pull-request from 8.1.2 to 8.1.3 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [peter-evans/create-pull-request](https://github.com/peter-evans/create-pull-request) from 8.1.2 to 8.1.3.
  - [Release notes](https://github.com/peter-evans/create-pull-request/releases)
  - [Commits](https://github.com/peter-evans/create-pull-request/compare/15733dbdfeedb4f7fdb73d13c6f5ac83b710fab8...3ffccacd46053766916f087ce41d627c0b8cf2d1)
  
  ---
  updated-dependencies:
  - dependency-name: peter-evans/create-pull-request
    dependency-version: 8.1.3
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
  ```
- [`dcdb167`](https://github.com/ghostty-org/ghostty/commit/dcdb1674cf846030da6cc2e2ff356baa1cbecc91) terminal: clear a clone's padding rows to their page's width ([@arc-source-coder](https://github.com/arc-source-coder))
  ```text
  `PageList.clone` pads a cloned region with blank rows when it is shorter
  than the active area, but clears them to the list's width. A page can be
  narrower than its list, so the clear can write past the end of the row.
  
  Clear to the page's width, and assert the range in `Page.clearCells`.
  ```
- [`8434d09`](https://github.com/ghostty-org/ghostty/commit/8434d0900e86a63907d0da4b0892cbb89533be0d) terminal: avoid the pin lookup on a carriage return ([@arc-source-coder](https://github.com/arc-source-coder))
  ```text
  Every carriage return goes through `cursorHorizontalAbsolute`, which
  looks the row and cell up again through the page pin even though the
  cursor stays on its row.
  
  Move the cached cell pointer by the column difference instead, like
  `cursorLeft` and `cursorRight` do.
  
  ## Benchmarks
  
  `ghostty-bench +terminal-stream` at 120x80, on Windows x86-64:
  
  | Input                         | Before (ms)   | After (ms)    | Speedup |
  | ----------------------------- | ------------- | ------------- | ------- |
  | scrolling (20MB scrollback)   | 1022.2 ± 26.3 | 997.6 ± 21.2  | 1.02x   |
  | scrolling_bottom_region       | 540.5 ± 8.0   | 516.5 ± 8.6   | 1.05x   |
  | scrolling_bottom_small_region | 527.0 ± 17.8  | 497.8 ± 13.7  | 1.06x   |
  | scrolling_fullscreen          | 47.0 ± 3.6    | 45.6 ± 1.5    | 1.03x   |
  | scrolling_top_region          | 528.2 ± 11.8  | 507.6 ± 10.9  | 1.04x   |
  | scrolling_top_small_region    | 522.3 ± 12.9  | 512.3 ± 17.3  | 1.02x   |
  ```
- [`a5cd02e`](https://github.com/ghostty-org/ghostty/commit/a5cd02e8afed4289fab5a2dad50c695b81d46d7a) terminal: clear a clone's padding rows to their page's width ([#15222](https://github.com/ghostty-org/ghostty/issues/15222)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  `PageList.clone` pads a cloned region with blank rows when it is shorter
  than the active area, but clears them to the list's width. A page can be
  narrower than its list, so the clear can write past the end of the row.
  
  This clears to the page's width instead, and asserts the range in
  `Page.clearCells`.
  
  AI disclosure: Developed with Claude Code (Opus 5.5).
  ```
- [`9fff234`](https://github.com/ghostty-org/ghostty/commit/9fff23493f87a2a9a9b56b29dca45e27d5adf27e) terminal: avoid the pin lookup on a carriage return ([#15221](https://github.com/ghostty-org/ghostty/issues/15221)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Every carriage return goes through `cursorHorizontalAbsolute`, which
  looks the row and cell up again through the page pin even though the
  cursor stays on its row.
  
  This moves the cached cell pointer by the column difference instead,
  like `cursorLeft` and `cursorRight` do.
  
  ## Benchmarks
  
  `ghostty-bench +terminal-stream` at 120x80, on Windows x86-64:
  
  | Input | Before (ms) | After (ms) | Speedup |
  | ----------------------------- | ------------- | ------------- |
  ------- |
  | scrolling (20MB scrollback) | 1022.2 ± 26.3 | 997.6 ± 21.2 | 1.02x |
  | scrolling_bottom_region | 540.5 ± 8.0 | 516.5 ± 8.6 | 1.05x |
  | scrolling_bottom_small_region | 527.0 ± 17.8 | 497.8 ± 13.7 | 1.06x |
  | scrolling_fullscreen | 47.0 ± 3.6 | 45.6 ± 1.5 | 1.03x |
  | scrolling_top_region | 528.2 ± 11.8 | 507.6 ± 10.9 | 1.04x |
  | scrolling_top_small_region | 522.3 ± 12.9 | 512.3 ± 17.3 | 1.02x |
  
  AI disclosure: Developed with Claude Code (Opus 5.5).
  ```
- [`6e0c818`](https://github.com/ghostty-org/ghostty/commit/6e0c8186f28902c3b902028945435f652dd035a8) terminal/kitty: skip the temp-dir rejection test under /tmp ([@jcollie](https://github.com/jcollie))
  ```text
  The test that a temporary file outside the configured directory is
  rejected puts the file in std.testing.tmpDir, which is under the
  working directory. When the tests run from under /tmp, as some
  package builds do, that file is inside /tmp and is always accepted,
  so the test failed.
  
  Move the directories that are always accepted into one list, used by
  isPathInTempDir and by the test, and skip the test when its file is
  in one of them.
  ```
- [`a09d940`](https://github.com/ghostty-org/ghostty/commit/a09d94003cf29d5b7f9cf20ecfa81b1e0a36abb9) terminal: unify Page and Screen clearCells ([@arc-source-coder](https://github.com/arc-source-coder))
  ```text
  `Screen.clearCells` keeps its own copy of `Page.clearCells` that fills
  cells with the cursor's blank cell. Only the screen's copy skips rows
  that are already blank and releases styles a run at a time.
  
  Move the implementation into `Page.clearCells`, which now takes the
  blank cell, and use it for `Screen.clearCells` and the background fill
  after scrolling.
  
  Release resources out of line in `releaseCells`, and use `Mask.eqlEnd`
  both to find style runs and to check whether a row still has styled
  cells.
  
  ## Benchmarks
  
  `ghostty-bench +terminal-stream` on Windows x86-64, with 32 MB
  of `ghostty-gen +erase --seed=1` output:
  
  | Size    | Before (ms)  | After (ms)   | Speedup |
  | ------- | ------------ | ------------ | ------- |
  | 120x80  | 240.0 ± 8.2  | 228.1 ± 2.8  | 1.05x   |
  | 120x12  | 217.3 ± 3.5  | 210.0 ± 6.4  | 1.03x   |
  | 160x50  | 252.5 ± 10.6 | 238.3 ± 5.8  | 1.06x   |
  | 300x100 | 330.1 ± 7.3  | 310.1 ± 13.1 | 1.06x   |
  ```
- [`06ad376`](https://github.com/ghostty-org/ghostty/commit/06ad376742a0c8b04af33fc401d1f445e53560c2) build(deps): bump peter-evans/create-pull-request from 8.1.2 to 8.1.3 ([#15217](https://github.com/ghostty-org/ghostty/issues/15217)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Bumps
  [peter-evans/create-pull-request](https://github.com/peter-evans/create-pull-request)
  from 8.1.2 to 8.1.3.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/peter-evans/create-pull-request/releases">peter-evans/create-pull-request's
  releases</a>.</em></p>
  <blockquote>
  <h2>Create Pull Request v8.1.3</h2>
  <h2>What's Changed</h2>
  <ul>
  <li>fix: check git ref directly when pushing signed commits by <a
  href="https://github.com/peter-evans"><code>@​peter-evans</code></a> in
  <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4521">peter-evans/create-pull-request#4521</a></li>
  <li>Update distribution by <a
  href="https://github.com/actions-bot"><code>@​actions-bot</code></a> in
  <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4526">peter-evans/create-pull-request#4526</a></li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/peter-evans/create-pull-request/compare/v8.1.2...v8.1.3">https://github.com/peter-evans/create-pull-request/compare/v8.1.2...v8.1.3</a></p>
  </blockquote>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/3ffccacd46053766916f087ce41d627c0b8cf2d1"><code>3ffccac</code></a>
  build: update distribution (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4526">#4526</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/77d56500d90859d7079a6d0dae948d3c1d197278"><code>77d5650</code></a>
  fix: check git ref directly when pushing signed commits (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4521">#4521</a>)</li>
  <li>See full diff in <a
  href="https://github.com/peter-evans/create-pull-request/compare/15733dbdfeedb4f7fdb73d13c6f5ac83b710fab8...3ffccacd46053766916f087ce41d627c0b8cf2d1">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=peter-evans/create-pull-request&package-manager=github_actions&previous-version=8.1.2&new-version=8.1.3)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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
- [`8046a23`](https://github.com/ghostty-org/ghostty/commit/8046a2360340ec9788e0089da5a9ed0378adf0ea) terminal: unify Page and Screen clearCells ([#15224](https://github.com/ghostty-org/ghostty/issues/15224)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  `Screen.clearCells` currently keeps its own copy of `Page.clearCells`
  that fills cells with the cursor's blank cell. Only the screen's copy
  skips rows that are already blank and releases styles a run at a time.
  
  This moves the implementation into `Page.clearCells`, which now takes
  the blank cell, and uses it for `Screen.clearCells` and the background
  fill after scrolling.
  
  Resources are now released out of line in `releaseCells`, and
  `Mask.eqlEnd` is used to find style runs and check whether a row still
  has styled cells.
  
  ## Benchmarks
  
  `ghostty-bench +terminal-stream` on Windows x86-64, with 32 MB of
  `ghostty-gen +erase --seed=1` output:
  
  | Size    | main (ms)  | This PR (ms)   | Speedup |
  | ------- | ------------ | ------------ | ------- |
  | 120x80  | 240.0 ± 8.2  | 228.1 ± 2.8  | 1.05x   |
  | 120x12  | 217.3 ± 3.5  | 210.0 ± 6.4  | 1.03x   |
  | 160x50  | 252.5 ± 10.6 | 238.3 ± 5.8  | 1.06x   |
  | 300x100 | 330.1 ± 7.3  | 310.1 ± 13.1 | 1.06x   |
  
  AI disclosure: Developed with Claude Code (Opus 5.5).
  ```
- [`46f1cea`](https://github.com/ghostty-org/ghostty/commit/46f1cea1a10a19bef97a8a0f5948e660d0b74fe2) terminal/kitty: skip the temp-dir rejection test under /tmp ([#15225](https://github.com/ghostty-org/ghostty/issues/15225)) ([@jcollie](https://github.com/jcollie))
  ```text
  The test that a temporary file outside the configured directory is
  rejected puts the file in std.testing.tmpDir, which is under the working
  directory. When the tests run from under /tmp, as some package builds
  do, that file is inside /tmp and is always accepted, so the test failed.
  
  Move the directories that are always accepted into one list, used by
  isPathInTempDir and by the test, and skip the test when its file is in
  one of them.
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```
- [`eeac3a4`](https://github.com/ghostty-org/ghostty/commit/eeac3a4422b82b53d1e00ff43742504a12419e3a) pkg/fontconfig: set the package version to 2.18.3 ([@jcollie](https://github.com/jcollie))
  ```text
  The bundled source was updated to 2.18.3 but the package version was
  left at 2.14.2. build.zig derives -DFC_VERSION_{MAJOR,MINOR,MICRO} from
  it, and fontconfig stamps its cache files with that version and compares
  caches against it, so the library has been building as if it were
  2.14.2.
  ```
- [`ba283a6`](https://github.com/ghostty-org/ghostty/commit/ba283a6f90e77bbe92e49f7c25233d6c58a526c7) font/discovery: skip fontconfig matches that have no file ([@jcollie](https://github.com/jcollie))
  ```text
  Fontconfig has been seen to return a match, from what is in a user's
  font cache, that carries a charset and a lang but no file, family or
  index. If its charset claims the codepoint being searched for, fallback
  discovery accepts it and the codepoint is assigned a face that can never
  be loaded, even though good fonts for it come later in the sorted list.
  
  Skip a match unless it has the file and index DeferredFace needs to
  load it, so the next candidate is used instead.
  ```
- [`efd4a82`](https://github.com/ghostty-org/ghostty/commit/efd4a82bda0b6c36ec3165386e8165002c6fc215) font: treat a fallback face that fails to load as no font ([@jcollie](https://github.com/jcollie))
  ```text
  SharedGrid.getIndex preloads the face it resolves a codepoint to, and
  returned the error if the load failed. The run iterator passes that
  error up and the renderer, on any error building a row, clears the
  whole row. So one codepoint whose face cannot be loaded blanked every
  row it appeared on, and because the failed lookup was not cached, the
  load was retried on every frame.
  
  Seen with U+1F17C on a system where fontconfig returned a match with
  no file: every row containing it was blank, while the text was still
  there to copy.
  
  Log the failure and cache the codepoint as having no font instead, so
  the run iterator falls back to U+FFFD for that cell. OutOfMemory is
  still returned, since it may pass.
  ```
- [`ef21f06`](https://github.com/ghostty-org/ghostty/commit/ef21f065f899575cb58616ebb9c03b2c9da611fb) font: list the face load errors that mean no font ([@jcollie](https://github.com/jcollie))
  ```text
  Name the errors that mean the face has nothing we can open or read:
  fontconfig's lookup errors (a match with no file or index), CoreText's
  FontHasNoFile and FontPathCantDecode, and FreeType's CannotOpenResource,
  UnknownFileFormat and InvalidFileFormat. Every other error is returned.
  
  The switch is over anyerror because getFace's error set depends on the
  font backend, and a prong naming an error outside the set does not
  compile.
  ```
- [`f08437b`](https://github.com/ghostty-org/ghostty/commit/f08437b7956abdefa0d6e0431c495303a7009069) config: copy-on-select defaults to the selection clipboard on macOS ([#15147](https://github.com/ghostty-org/ghostty/issues/15147)) ([@jcollie](https://github.com/jcollie))
  ```text
  Ghostty 1.4 changed the macOS default for copy-on-select from `true` to
  `none`, so selecting text no longer fills the private selection
  pasteboard that Paste Selection (`paste_from_selection`) reads, and
  Paste Selection keeps pasting whatever was copied there before the
  upgrade. The compatibility mapping made `true` mean `clipboard` on
  macOS, so setting `copy-on-select = true` didn't bring it back either.
  
  The macOS app does have a selection clipboard: it reports
  `supports_selection_clipboard` and serves it with its own pasteboard,
  which is what `true` copied to before 1.4. So default to `primary` on
  macOS as on Linux, map `true` to `primary` there as well, and fix the
  docs that said `primary` has no effect on macOS. Also note that
  `clipboard` no longer copies to the selection clipboard, which it did
  before 1.4, and that `both` is the value for that.
  
  See: https://github.com/ghostty-org/ghostty/discussions/14895
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```
- [`6d95777`](https://github.com/ghostty-org/ghostty/commit/6d9577708a211b0e6c5e6c6886f3cfb7efc47555) font: don't blank a row when a fallback face can't be loaded ([#15216](https://github.com/ghostty-org/ghostty/issues/15216)) ([@jcollie](https://github.com/jcollie))
  ````text
  A user on 1.4.0 (Snap) reported that any row containing U+1F17C (🅼) was
  drawn completely blank, though the text was still there to copy.
  Starship's
  default Maven symbol is 🅼, so the first line of their prompt vanished.
  
  `ghostty +show-face --cp=0x1F17C` on their machine printed:
  
  ```
  info(font_codepoint_resolver): found codepoint 0x1F17C in fallback face=<error>
  Unable to get face: error.FontconfigNoMatch
  ```
  
  Fontconfig returned a fallback match whose charset claims U+1F17C but
  which
  has no `file`, `index` or family.
  
  Two things in Ghostty turned that into a blank row:
  
  - Fallback discovery accepted the match, so the codepoint was given a
  face
    that can never load.
  - `SharedGrid.getIndex` preloads the face and returned the error. The
  run
  iterator passes it up, `rebuildRow` fails, and the renderer clears the
  whole
    row. The failed lookup wasn't cached, so it was retried every frame.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ````
- [`285af45`](https://github.com/ghostty-org/ghostty/commit/285af456014219bf8c86bac75c930179ecae452f) nix: update nixpkgs to get Zig 0.17.1 ([@jcollie](https://github.com/jcollie))
- [`931544b`](https://github.com/ghostty-org/ghostty/commit/931544b1078f855b9db152008b582b75b8e0c360) nix: update zig-overlay to Zig 0.17.1 ([@jcollie](https://github.com/jcollie))
- [`1d84459`](https://github.com/ghostty-org/ghostty/commit/1d84459682a983a7b91979e14214ffec7f239cad) build: require Zig 0.17.1 ([@jcollie](https://github.com/jcollie))
- [`f4830b2`](https://github.com/ghostty-org/ghostty/commit/f4830b2f18785aba11af9d92239f35c6e211abca) terminal: don't check PageList integrity mid-way through growing rows ([@jcollie](https://github.com/jcollie))
  ```text
  Growing the row count sets self.rows to the new size before calling
  grow(), so that grow() doesn't prune pages the active area needs. Until
  the last grow() the list therefore holds fewer rows than the active
  area claims, and a viewport pinned in history appears to have too few
  rows below it. Each grow() asserts integrity on the way out, so a Debug
  build panicked with ViewportPinInsufficientRows whenever the terminal
  was resized taller while scrolled up. Both the pull-scrollback and the
  no-pull paths were affected.
  
  Pause integrity checks across the row growth; resize() still verifies
  the final state.
  
  Reported in discussion #15234.
  
  Fixes #15236
  ```
- [`226070d`](https://github.com/ghostty-org/ghostty/commit/226070de59daeb0e472f8122d0389198f4707e02) i18n: correctly collect translation context comments ([@trag1c](https://github.com/trag1c))
- [`18adc65`](https://github.com/ghostty-org/ghostty/commit/18adc65d0285ec4757ee1ab06300ddcd0cad7cee) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
- [`a757b70`](https://github.com/ghostty-org/ghostty/commit/a757b703fed1da2ed633e2bd1782d439d9bd4e58) build: correctly collect translation context comments ([#15238](https://github.com/ghostty-org/ghostty/issues/15238)) ([@jcollie](https://github.com/jcollie))
  ```text
  I think this is a regression from #9976 (haven't verified though) and
  that we never noticed because we don't use this functionality at all.
  Before this change, all comments would get dropped since the flag was
  present when merging `.pot` files and not when creating them.
  
  **AI disclosure:** Claude Haiku 5.5 found this. I reproduced and fixed
  the issue and wrote everything here myself.
  ```
- [`35188fe`](https://github.com/ghostty-org/ghostty/commit/35188fe06a655d04c6ffcaf277a966aef80e3cf5) Update iTerm2 colorschemes ([#15239](https://github.com/ghostty-org/ghostty/issues/15239)) ([@jcollie](https://github.com/jcollie))
  ```text
  Upstream release:
  https://github.com/mbadolato/iTerm2-Color-Schemes/releases/tag/release-20261109-150625-5fad1bd
  ```
- [`2521ab9`](https://github.com/ghostty-org/ghostty/commit/2521ab9f64d052db84f86a6779709e587d558a80) nix: update to Zig 0.17.1 ([#15230](https://github.com/ghostty-org/ghostty/issues/15230)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Update nixpkgs and the Zig overlay to get Zig 0.17.1.
  ```
- [`7fa26e8`](https://github.com/ghostty-org/ghostty/commit/7fa26e8b675f3248975479d88274c937d7e63905) terminal: don't check PageList integrity mid-way through growing rows ([#15237](https://github.com/ghostty-org/ghostty/issues/15237)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Growing the row count sets self.rows to the new size before calling
  grow(), so that grow() doesn't prune pages the active area needs. Until
  the last grow() the list therefore holds fewer rows than the active area
  claims, and a viewport pinned in history appears to have too few rows
  below it. Each grow() asserts integrity on the way out, so a Debug build
  panicked with ViewportPinInsufficientRows whenever the terminal was
  resized taller while scrolled up. Both the pull-scrollback and the
  no-pull paths were affected.
  
  Pause integrity checks across the row growth; resize() still verifies
  the final state.
  
  Reported in discussion #15234.
  
  Fixes #15236
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```
- [`32abdc3`](https://github.com/ghostty-org/ghostty/commit/32abdc39251f398a14a0448e21430f74555a603c) build(deps): bump cachix/install-nix-action from 31.11.3 to 31.11.5 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [cachix/install-nix-action](https://github.com/cachix/install-nix-action) from 31.11.3 to 31.11.5.
  - [Release notes](https://github.com/cachix/install-nix-action/releases)
  - [Changelog](https://github.com/cachix/install-nix-action/blob/master/RELEASE.md)
  - [Commits](https://github.com/cachix/install-nix-action/compare/75c75c31ebece974e48ebc36b4ad125bd97bd97b...3dc140bfc76c49fbd4dd958429132e3746bcb086)
  
  ---
  updated-dependencies:
  - dependency-name: cachix/install-nix-action
    dependency-version: 31.11.5
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
  ```
- [`542611b`](https://github.com/ghostty-org/ghostty/commit/542611b3db75d320907ed09fac9a61b572ca86d9) build(deps): bump cachix/install-nix-action from 31.11.3 to 31.11.5 ([#15243](https://github.com/ghostty-org/ghostty/issues/15243)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [cachix/install-nix-action](https://github.com/cachix/install-nix-action)
  from 31.11.3 to 31.11.5.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/cachix/install-nix-action/releases">cachix/install-nix-action's
  releases</a>.</em></p>
  <blockquote>
  <h2>v31.11.5</h2>
  <h2>What's Changed</h2>
  <ul>
  <li>nix: 2.35.5 -&gt; 2.35.6 by <a
  href="https://github.com/github-actions"><code>@​github-actions</code></a>[bot]
  in <a
  href="https://redirect.github.com/cachix/install-nix-action/pull/286">cachix/install-nix-action#286</a>
  <a
  href="https://github.com/NixOS/nix/compare/2.35.5...2.35.6">https://github.com/NixOS/nix/compare/2.35.5...2.35.6</a></li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/cachix/install-nix-action/compare/v31.11.4...v31.11.5">https://github.com/cachix/install-nix-action/compare/v31.11.4...v31.11.5</a></p>
  <h2>v31.11.4</h2>
  <h2>What's Changed</h2>
  <ul>
  <li>nix: 2.35.4 -&gt; 2.35.5 by <a
  href="https://github.com/github-actions"><code>@​github-actions</code></a>[bot]
  in <a
  href="https://redirect.github.com/cachix/install-nix-action/pull/285">cachix/install-nix-action#285</a>
  <a
  href="https://github.com/NixOS/nix/compare/2.35.4...2.35.5">https://github.com/NixOS/nix/compare/2.35.4...2.35.5</a></li>
  <li>fix: prevent <code>extra-experimental-flags</code> from overriding
  the default <code>experimental-flags</code> <a
  href="https://redirect.github.com/cachix/install-nix-action/issues/280">cachix/install-nix-action#280</a></li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/cachix/install-nix-action/compare/31.11.3...v31.11.4">https://github.com/cachix/install-nix-action/compare/31.11.3...v31.11.4</a></p>
  </blockquote>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/3dc140bfc76c49fbd4dd958429132e3746bcb086"><code>3dc140b</code></a>
  Merge pull request <a
  href="https://redirect.github.com/cachix/install-nix-action/issues/286">#286</a>
  from cachix/create-pull-request/patch</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/4a2975a2dca3cbb2d8ab548cce58c031b4d34427"><code>4a2975a</code></a>
  nix: 2.35.5 -&gt; 2.35.6</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/91f6a0f59e94dfb2cfed0f4000f36a68ead1d20c"><code>91f6a0f</code></a>
  fix: set defaults early and prevent extra-experimental-features from
  breaking...</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/00c5b1cd086ebe268a49bcad4dbf28b743ec2f9e"><code>00c5b1c</code></a>
  fix(ci): drop unsupported macos-14 runner</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/42a481b9609c29a582a42766228db91ae970eed3"><code>42a481b</code></a>
  Merge pull request <a
  href="https://redirect.github.com/cachix/install-nix-action/issues/285">#285</a>
  from cachix/create-pull-request/patch</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/4b19a0032d58a4215d3a8d41ad5107d7901f39b5"><code>4b19a00</code></a>
  nix: 2.35.4 -&gt; 2.35.5</li>
  <li>See full diff in <a
  href="https://github.com/cachix/install-nix-action/compare/75c75c31ebece974e48ebc36b4ad125bd97bd97b...3dc140bfc76c49fbd4dd958429132e3746bcb086">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=cachix/install-nix-action&package-manager=github_actions&previous-version=31.11.3&new-version=31.11.5)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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
- [`d4cf6ec`](https://github.com/ghostty-org/ghostty/commit/d4cf6ec225dc0398f3d46024b1437a7f5b0f8777) Update VOUCHED list ([#15244](https://github.com/ghostty-org/ghostty/issues/15244)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15235#discussioncomment-19645399)
  from @mitchellh.
  
  Vouch: @craig-b
  ```
- [`9ba17be`](https://github.com/ghostty-org/ghostty/commit/9ba17be7b95dab894f259329b4a568a6667f276c) gtk: preserve IME commits triggered by key release ([@aohanhongzhi](https://github.com/aohanhongzhi))
- [`5ebe501`](https://github.com/ghostty-org/ghostty/commit/5ebe501a63425b13d9952e8c54682c046386e5af) Update VOUCHED list ([#15249](https://github.com/ghostty-org/ghostty/issues/15249)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15247#discussioncomment-19657452)
  from @jcollie.
  
  Vouch: @aohanhongzhi
  ```
- [`b634352`](https://github.com/ghostty-org/ghostty/commit/b634352b739dbe4a0389ae7c6ae4585462cfa96e) Update VOUCHED list ([#15263](https://github.com/ghostty-org/ghostty/issues/15263)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15262#discussioncomment-19683634)
  from @jcollie.
  
  Vouch: @teddytennant
  ```
- [`c688263`](https://github.com/ghostty-org/ghostty/commit/c68826391717a5f12e3408000e6623f3df926d6c) benchmark: add scrollback-search benchmark ([@teddytennant](https://github.com/teddytennant))
- [`356b3b3`](https://github.com/ghostty-org/ghostty/commit/356b3b399290c12a2723a613ebee0c49eeee4b72) Update VOUCHED list ([#15269](https://github.com/ghostty-org/ghostty/issues/15269)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by
  [comment](https://github.com/ghostty-org/ghostty/issues/15268#issuecomment-6956126500)
  from @mitchellh.
  
  Vouch: @davidbrochart
  ```
- [`47b5c20`](https://github.com/ghostty-org/ghostty/commit/47b5c2026927b0d8a38d224c5d34008589fd6d19) gtk: preserve IME commits triggered by key release ([#15246](https://github.com/ghostty-org/ghostty/issues/15246)) ([@jcollie](https://github.com/jcollie))
  ```text
  When client preedit is disabled in Fcitx5, tapping Shift to commit
  pending Latin input can lose the text in Ghostty. For example, typing
  `abc` in WowType and tapping Shift produces no terminal input, even
  though the IME commits `abc`.
  
  Without client preedit, `im_composing` remains false. A commit emitted
  synchronously during `filterKeypress` is therefore buffered as ordinary
  key text. When the triggering event is a key release, legacy key
  encoding discards that text.
  
  Track key releases separately in `IMKeyEvent` and send their IME commits
  through the existing independent-text path. Press/repeat commits retain
  their existing handling.
  
  Validation:
  - Reproduced with Ghostty 1.3.1, Fcitx5/WowType, GTK 4.14.5 and
  libadwaita 1.5.0 under an isolated Xvfb/D-Bus session: client preedit
  off loses `abc`; client preedit on commits it.
  - Backported the fix to 1.3.1 and built with Zig 0.15.2. With client
  preedit off, left Shift, right Shift and Return each commit `abc`;
  typing `XYZ` after the left-Shift switch produces `abcXYZ`.
  - The installed backport was also confirmed working by the affected
  user.
  - On this PR's main-based change, `zig fmt --check` and `git diff
  --check` pass. Main's build/tests could not complete locally because
  they require libadwaita >= 1.7, while this system has 1.5.0. Runtime
  results above are for the backport, not main.
  
  AI disclosure: OpenAI Codex assisted with investigation, implementation,
  building, automated reproduction, and this PR description. The user
  reproduced the original problem and confirmed the installed fix.
  ```
- [`f3e1f65`](https://github.com/ghostty-org/ghostty/commit/f3e1f65bb602ac3d441ffdd5f9645bef66a39648) benchmark: add scrollback-search benchmark ([#15267](https://github.com/ghostty-org/ghostty/issues/15267)) ([@jcollie](https://github.com/jcollie))
  ```text
  Adds `ghostty-bench +scrollback-search` (#15262). It loads `--data` into
  the primary screen, then searches all of it with `ScreenSearch`.
  
  - `typing` searches each prefix of `--needle` from scratch, like the
  search thread does while you type.
  - `report` prints per-prefix timings, including time in `feed`, which
  runs under the terminal lock.
  - `--compress` compresses history first.
  
  On a full default scrollback of Ghostty's source (47,560 rows,
  i7-11700K), each keystroke takes about 18 ms, 15.5 of it in `feed`.
  Compressed, 27 ms and 24 ms.
  
  AI disclosure: I had fable 5.2 help me explore the codebase and review
  my code
  ```
- [`d9d56b6`](https://github.com/ghostty-org/ghostty/commit/d9d56b6c26d778e360257f119885eee24000505d) build(deps): bump hustcer/milestone-action from 3.2 to 3.3 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [hustcer/milestone-action](https://github.com/hustcer/milestone-action) from 3.2 to 3.3.
  - [Release notes](https://github.com/hustcer/milestone-action/releases)
  - [Changelog](https://github.com/hustcer/milestone-action/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/hustcer/milestone-action/compare/2f38355153344ccaaa44b5b5fcff9f604dff1b45...815f8224db33f809c5063c66e2e4f530208f401e)
  
  ---
  updated-dependencies:
  - dependency-name: hustcer/milestone-action
    dependency-version: '3.3'
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...
  ```
- [`7a8ff4d`](https://github.com/ghostty-org/ghostty/commit/7a8ff4d992edd2aad7537e5bef73ec911aa126bf) build(deps): bump hustcer/milestone-action from 3.2 to 3.3 ([#15271](https://github.com/ghostty-org/ghostty/issues/15271)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Bumps
  [hustcer/milestone-action](https://github.com/hustcer/milestone-action)
  from 3.2 to 3.3.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/hustcer/milestone-action/releases">hustcer/milestone-action's
  releases</a>.</em></p>
  <blockquote>
  <h2>v3.3</h2>
  <h2>[3.3] - 2026-11-15</h2>
  <h3>Deps</h3>
  <ul>
  <li>Upgrade nushell from 0.115.1 to 0.117.0</li>
  <li>Upgrade hustcer/setup-nu from v3.27 to v3.30</li>
  </ul>
  </blockquote>
  </details>
  <details>
  <summary>Changelog</summary>
  <p><em>Sourced from <a
  href="https://github.com/hustcer/milestone-action/blob/main/CHANGELOG.md">hustcer/milestone-action's
  changelog</a>.</em></p>
  <blockquote>
  <h1>Changelog</h1>
  <p>All notable changes to this project will be documented in this
  file.</p>
  <h2>[3.3] - 2026-11-15</h2>
  <h3>Deps</h3>
  <ul>
  <li>Upgrade nushell from 0.115.1 to 0.117.0</li>
  <li>Upgrade hustcer/setup-nu from v3.27 to v3.30</li>
  </ul>
  <h2>[3.2] - 2026-08-25</h2>
  <h3>Bug Fixes</h3>
  <ul>
  <li>Harden action inputs and make GraphQL file lookup path-independent
  (<a
  href="https://redirect.github.com/hustcer/milestone-action/issues/168">#168</a>)</li>
  <li>Look up milestones by title across all states with pagination (<a
  href="https://redirect.github.com/hustcer/milestone-action/issues/170">#170</a>)</li>
  <li>Guard GITHUB_OUTPUT, surface GraphQL errors and tighten is-int (<a
  href="https://redirect.github.com/hustcer/milestone-action/issues/172">#172</a>)</li>
  <li>Require title for create action and sync stale docs (<a
  href="https://redirect.github.com/hustcer/milestone-action/issues/174">#174</a>)</li>
  <li>Send milestone fields as raw strings and harden action inputs (<a
  href="https://redirect.github.com/hustcer/milestone-action/issues/176">#176</a>)</li>
  </ul>
  <h3>Deps</h3>
  <ul>
  <li>Upgrade hustcer/setup-nu to v3.25 &amp; Nu to 0.113.1</li>
  <li>Upgrade hustcer/setup-nu to v3.27 and Nu to 0.115</li>
  <li>Upgrade Nu to 0.115.1</li>
  </ul>
  <h2>[3.1] - 2026-01-23</h2>
  <h3>Documentation</h3>
  <ul>
  <li>Update milestone-action version in README (<a
  href="https://redirect.github.com/hustcer/milestone-action/issues/162">#162</a>)</li>
  </ul>
  <h3>Features</h3>
  <ul>
  <li>Break before sleep when milestone found</li>
  </ul>
  <h3>Miscellaneous Tasks</h3>
  <ul>
  <li>Update README.md (<a
  href="https://redirect.github.com/hustcer/milestone-action/issues/166">#166</a>)</li>
  </ul>
  <h3>Deps</h3>
  <ul>
  <li>Update Nu to 0.109.1</li>
  <li>Update Nushell to 0.110.0 (<a
  href="https://redirect.github.com/hustcer/milestone-action/issues/167">#167</a>)</li>
  <li>Upgrade hustcer/setup-nu to v3.22</li>
  </ul>
  <h1>Changelog</h1>
  <p>All notable changes to this project will be documented in this
  file.</p>
  <h2>[3.0] - 2025-10-26</h2>
  <!-- raw HTML omitted -->
  </blockquote>
  <p>... (truncated)</p>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/hustcer/milestone-action/commit/815f8224db33f809c5063c66e2e4f530208f401e"><code>815f822</code></a>
  chore: update CHANGELOG.md</li>
  <li><a
  href="https://github.com/hustcer/milestone-action/commit/13801ea24afcdea4b80608b936582475ba55bdd3"><code>13801ea</code></a>
  Bump to v3.3</li>
  <li><a
  href="https://github.com/hustcer/milestone-action/commit/916b5dc899cb31ea0c72f86d09288bf76c9a9a5e"><code>916b5dc</code></a>
  deps: Upgrade hustcer/setup-nu &amp; Nu to latest version</li>
  <li><a
  href="https://github.com/hustcer/milestone-action/commit/93633102e028c297578c8e156312d16ba7dc2998"><code>9363310</code></a>
  deps: Upgrade hustcer/setup-nu &amp; Nu to latest version</li>
  <li>See full diff in <a
  href="https://github.com/hustcer/milestone-action/compare/2f38355153344ccaaa44b5b5fcff9f604dff1b45...815f8224db33f809c5063c66e2e4f530208f401e">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=hustcer/milestone-action&package-manager=github_actions&previous-version=3.2&new-version=3.3)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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
- [`e15b14b`](https://github.com/ghostty-org/ghostty/commit/e15b14ba53ec3c1f6faedd51b8c9db427e219f9e) terminal: hash hyperlink strings in one update ([@teddytennant](https://github.com/teddytennant))
- [`3f2fe14`](https://github.com/ghostty-org/ghostty/commit/3f2fe1472882349ca140a83deca150573a7018fb) Update VOUCHED list ([#15277](https://github.com/ghostty-org/ghostty/issues/15277)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15276#discussioncomment-19710658)
  from @jcollie.
  
  Vouch: @orion0616
  ```
- [`5e12d3a`](https://github.com/ghostty-org/ghostty/commit/5e12d3a624facb05074e82def5e54f574db73c6e) font/shaper/coretext: invalidate font cache by grid id, not address ([@orion0616](https://github.com/orion0616))
  ```text
  Shaper.getFont decided whether its cached CoreText fonts were still valid
  by comparing the SharedGrid pointer. A grid is heap-allocated and freed
  by SharedGridSet, so a new grid can be allocated at the address of a
  freed one. The shaper then kept fonts from the old grid, and since
  fallback face indexes are assigned in discovery order, the same index can
  refer to a different font in the new grid. Glyph indexes from one font
  were then rendered with another, showing the wrong glyphs.
  
  This can happen in practice when the display DPI flips back and forth in
  a short time, e.g. 72 -> 144 -> 72 on wake from sleep with a Retina and a
  non-Retina display. The 144 dpi grid is never shaped with, and the new
  72 dpi grid lands on the old grid's address (discussion #15018).
  
  Give each SharedGrid a process-unique id assigned in init, and compare
  that instead of the pointer. Add a regression test that reinitializes
  the grid in place with a different embedded font and shapes again.
  ```
- [`3576c31`](https://github.com/ghostty-org/ghostty/commit/3576c311811e2358a7819aa78d0aab81f4b4b7c8) font/shaper/coretext: invalidate font cache by grid id, not address ([#15280](https://github.com/ghostty-org/ghostty/issues/15280)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  In 1.4.0 on macOS, text sometimes gets garbled. Only characters rendered
  with fallback fonts (e.g. Japanese and symbols) are affected.
  
  When a grid is recreated, the CoreText shaper may reuse fonts it cached
  for the old grid. This happens because the shaper decides whether the
  grid is the same one by its address; if the new grid happens to be
  allocated at the same address, the cache is reused.
  Since fallback face indexes are assigned in the order they are
  discovered, the same index may point to a different font in the new
  grid. As a result, glyph IDs from one font are rendered with a different
  font.
  
  I stopped using the grid's address for this check. Each grid now gets an
  id from an incrementing counter, and the shaper compares that id
  instead.
  
  I reproduced this on my machine by waking my Mac from sleep while it was
  connected to both a built-in Retina display and an external non-Retina
  display: the new grid was allocated at the old address and the cache was
  reused. With the counter instead of the address, the text stayed correct
  under the same conditions.
  I also added a regression test that replaces the grid at the same
  address and then shapes text again. It fails without the fix and passes
  with it.
  
  Discussion: #15018
  Vouch request: #15276
  
  AI disclosure: I used Claude Code for investigating the cause, writing
  the patch and testing. I read and understood the whole diff. I wrote
  this description in Japanese, translated it with DeepL, and Claude Code
  reviewed and corrected the English.
  ```
- [`2f5c8b1`](https://github.com/ghostty-org/ghostty/commit/2f5c8b17f75e39df9fb5ac81e55814f47b2d939c) terminal: hash hyperlink strings in one update ([#15285](https://github.com/ghostty-org/ghostty/issues/15285)) ([@mitchellh](https://github.com/mitchellh))
  ```text
  Hyperlink IDs and URIs are hashed on main with `autoHashStrat(.Deep)`,
  which ends up giving Wyhash one byte at a time. This hashes each string
  in one `update` and its length, which produces the same hash with far
  less work.
  
  `ghostty-bench +terminal-stream` on 50 MB of `ls -laR
  --hyperlink=always` output speeds up 429 ms to 323 ms on an intel
  i7-11700K.
  ```
- [`47495a5`](https://github.com/ghostty-org/ghostty/commit/47495a53f4f1ae4d26946f1f717334b0e812128f) i18n: remove dead code in `os/i18n.zig` ([@trag1c](https://github.com/trag1c))
- [`d69f9ed`](https://github.com/ghostty-org/ghostty/commit/d69f9ed83ca7275fa5afbba0fa968d0d9ada9f5a) i18n: remove dead code in `os/i18n.zig` ([#15289](https://github.com/ghostty-org/ghostty/issues/15289)) ([@jcollie](https://github.com/jcollie))
  ```text
  Originally introduced in #6619, slipped under the radar but never used.
  ```
- [`9ad3c42`](https://github.com/ghostty-org/ghostty/commit/9ad3c422222e45b32c5f9ab9f4cd32e0e3694ef7) Update VOUCHED list ([#15298](https://github.com/ghostty-org/ghostty/issues/15298)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15297#discussioncomment-19786018)
  from @jcollie.
  
  Vouch: @gourneau
  ```
- [`6d24420`](https://github.com/ghostty-org/ghostty/commit/6d244209978e599277904ff3ced7b8a2ebcc528d) terminal/kitty: read drag and drop drop data lazily ([#14536](https://github.com/ghostty-org/ghostty/issues/14536)) ([@jcollie](https://github.com/jcollie))
  ```text
  Drops captured every representation eagerly when they landed, so the
  native drag session ended at drop time and only a curated set of MIME
  types could be served. Drop data is now read from the native drop when
  the program requests it, queued as kitty does.
  
  The effect that tells the embedder about drops was tied to Kitty's
  protocol, so it is now a protocol-independent drop effect whose events
  carry their details.
  
  Without a drop effect OSC 72 is now ignored entirely, so programs fall
  back instead of registering with a terminal that can never deliver a
  drop.
  
  Zig API only.
  
  The plan for this PR series is as follows:
  
  1. Get current drop support in the Zig libghostty-vt API pulling data
  lazily (this PR).
    a. convert existing drop support to lazily read.
  b. extract state that will be shared with drag support to a new shared
  file
  c. add a protocol-independent layer in case there's ever another DnD
  protocol
  4. Add drag support to the Zig libghostty-vt API.
  5. Add support to the C libghostty-vt API for drag & drop (including a C
  example).
  6. Run kitten dnd in CI.
  7. Connect DnD into the apprt core.
  8. Add support for DnD in the GTK apprt.
  9. Add support for remote drops.
  10. Add support for remote drags.
  11. Wire the GTK apprt for remote drag & drop.
  
  Once 5 has been accomplished someone can add the macOS DnD support.
  
  AI disclosure: Claude Code was used in the preparation of this PR.
  ```
- [`3283674`](https://github.com/ghostty-org/ghostty/commit/328367470e915571a8e009117ef28c5ee1bac61a) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
- [`11ed660`](https://github.com/ghostty-org/ghostty/commit/11ed660d99fd0dd8dadcaf456db31b71f0f21beb) Update iTerm2 colorschemes ([#15311](https://github.com/ghostty-org/ghostty/issues/15311)) ([@jcollie](https://github.com/jcollie))
  ```text
  Upstream release:
  https://github.com/mbadolato/iTerm2-Color-Schemes/releases/tag/release-20261116-150709-494b809
  ```
- [`c56b66e`](https://github.com/ghostty-org/ghostty/commit/c56b66e630daed7155c0df3c44ed13e4776b376d) ci: compare committed `.po` files in translation check ([@trag1c](https://github.com/trag1c))
- [`4dd09c4`](https://github.com/ghostty-org/ghostty/commit/4dd09c4688ada3315daf235135b6cb15cacfa9a2) ci: compare committed `.po` files in translation check ([#15308](https://github.com/ghostty-org/ghostty/issues/15308)) ([@jcollie](https://github.com/jcollie))
  ```text
  Previously, a `.po` file that was missing strings from the template
  could never fail CI, because the `msgcmp` loop ran on files that had
  just been regenerated, and so only the initial `.pot` comparison was
  actually doing something useful (though that by itself has been mostly
  sufficient; it's moreso about correctness). Such cases are now caught.
  
  | Scenario                              | `main` | This PR |
  | ------------------------------------- | :----: | :-----: |
  | Do nothing                            | ✅     | ✅      |
  | Delete an entry from a `.po` file     | ✅     | ❌      |
  | Add to source, regen `.pot` only      | ✅     | ❌      |
  | Remove from source, regen `.pot` only | ✅     | ❌      |
  | Add to source, regen nothing          | ❌     | ❌      |
  | Remove from source, regen nothing     | ✅     | ❌      |
  
  **AI disclosure:** Claude Haiku 5.5 brought this up. I verified its
  claims and wrote the fix myself.
  ```
- [`a063249`](https://github.com/ghostty-org/ghostty/commit/a0632495d4507d46d972ab92d7a7180e9e011032) build(deps): bump actions/create-github-app-token from 3.3.0 to 3.4.0 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [actions/create-github-app-token](https://github.com/actions/create-github-app-token) from 3.3.0 to 3.4.0.
  - [Release notes](https://github.com/actions/create-github-app-token/releases)
  - [Changelog](https://github.com/actions/create-github-app-token/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/actions/create-github-app-token/compare/64ab729a6294000f5aa4a4bc0b73d1f32bc45510...f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc)
  
  ---
  updated-dependencies:
  - dependency-name: actions/create-github-app-token
    dependency-version: 3.4.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...
  ```
- [`ec5925a`](https://github.com/ghostty-org/ghostty/commit/ec5925acf948c00f8204c420329f142f6e1471bb) build(deps): bump actions/create-github-app-token from 3.3.0 to 3.4.0 ([#15322](https://github.com/ghostty-org/ghostty/issues/15322)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [actions/create-github-app-token](https://github.com/actions/create-github-app-token)
  from 3.3.0 to 3.4.0.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/actions/create-github-app-token/releases">actions/create-github-app-token's
  releases</a>.</em></p>
  <blockquote>
  <h2>v3.4.0</h2>
  <h2><a
  href="https://github.com/actions/create-github-app-token/compare/v3.3.0...v3.4.0">3.4.0</a>
  (2026-11-18)</h2>
  <h3>Features</h3>
  <ul>
  <li>bump actions/setup-node from 6 to 7 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/410">#410</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/09c1ab7079f14af5f0d64c9325739c49a8541f56">09c1ab7</a>)</li>
  <li>bump actions/stale from 10 to 11 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/409">#409</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/679345a20e2e07130130e6cf0301b9e897f18cd5">679345a</a>)</li>
  <li>bump stefanzweifel/git-auto-commit-action from 7.2.0 to 7.2.1 in the
  github-actions group (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/408">#408</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/660c44c8ce22207448fbba2730cd2913052c9de3">660c44c</a>)</li>
  </ul>
  <h3>Bug Fixes</h3>
  <ul>
  <li><strong>deps:</strong> bump undici (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/406">#406</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/18e9994c8d13ac7c7e2bbcc3355a1a4f31d30de7">18e9994</a>)</li>
  </ul>
  <h2>v3.4.0-beta</h2>
  <h2><a
  href="https://github.com/actions/create-github-app-token/compare/v3.3.0...v3.4.0-beta">3.4.0-beta</a>
  (2026-11-17)</h2>
  <h3>Features</h3>
  <ul>
  <li>support GitHub Actions OIDC authentication (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/411">#411</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/8240f10d3ae05b4d450da83e8e247111a36eaf2c">8240f10</a>)</li>
  </ul>
  </blockquote>
  </details>
  <details>
  <summary>Changelog</summary>
  <p><em>Sourced from <a
  href="https://github.com/actions/create-github-app-token/blob/main/CHANGELOG.md">actions/create-github-app-token's
  changelog</a>.</em></p>
  <blockquote>
  <h1>Changelog</h1>
  <h2><a
  href="https://github.com/actions/create-github-app-token/compare/v3.3.0...v3.4.0">3.4.0</a>
  (2026-11-18)</h2>
  <h3>Features</h3>
  <ul>
  <li>bump actions/setup-node from 6 to 7 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/410">#410</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/09c1ab7079f14af5f0d64c9325739c49a8541f56">09c1ab7</a>)</li>
  <li>bump actions/stale from 10 to 11 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/409">#409</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/679345a20e2e07130130e6cf0301b9e897f18cd5">679345a</a>)</li>
  <li>bump stefanzweifel/git-auto-commit-action from 7.2.0 to 7.2.1 in the
  github-actions group (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/408">#408</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/660c44c8ce22207448fbba2730cd2913052c9de3">660c44c</a>)</li>
  </ul>
  <h3>Bug Fixes</h3>
  <ul>
  <li><strong>deps:</strong> bump undici (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/406">#406</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/18e9994c8d13ac7c7e2bbcc3355a1a4f31d30de7">18e9994</a>)</li>
  </ul>
  <h2><a
  href="https://github.com/actions/create-github-app-token/compare/v3.2.0...v3.3.0">3.3.0</a>
  (2026-10-12)</h2>
  <h3>Features</h3>
  <ul>
  <li>update permission inputs (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/399">#399</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/a47236f79f79fcbc3532af49fe3a5ded89529b6e">a47236f</a>)</li>
  </ul>
  <h3>Bug Fixes</h3>
  <ul>
  <li><strong>deps:</strong> bump nested undici from 6.24.0 to 6.29.0 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/403">#403</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/12461a3a794e67c032f1eff5bb95ece9427eb4fb">12461a3</a>)</li>
  <li><strong>deps:</strong> bump the production-dependencies group across
  1 directory with 3 updates (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/395">#395</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/a69c19ddfdf8e1ab093900e0064524ce9309c807">a69c19d</a>)</li>
  </ul>
  <h2><a
  href="https://github.com/actions/create-github-app-token/compare/v3.1.1...v3.2.0">3.2.0</a>
  (2026-05-12)</h2>
  <h3>Features</h3>
  <ul>
  <li>add support for enterprise-level GitHub Apps (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/263">#263</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/952a2a7073df6bfa5f49bc469ec895b6ec1acea4">952a2a7</a>)</li>
  <li>support full repository names in <code>repositories</code> input (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/372">#372</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/85eb8dd41472213aed25d1a126460e0069138ab6">85eb8dd</a>)</li>
  </ul>
  <h3>Bug Fixes</h3>
  <ul>
  <li><strong>deps:</strong> bump <code>@​actions/core</code> from 3.0.0
  to 3.0.1 in the production-dependencies group (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/364">#364</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/43e5c345bfd4d4f3ecea019ad0042001a09dd857">43e5c34</a>)</li>
  <li>validate private-key input (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/376">#376</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/f24bbd89643991c0de27ae823c01791b2c6bafdd">f24bbd8</a>)</li>
  </ul>
  </blockquote>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc"><code>f418cff</code></a>
  chore(main): release 3.4.0 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/415">#415</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/09c1ab7079f14af5f0d64c9325739c49a8541f56"><code>09c1ab7</code></a>
  feat: bump actions/setup-node from 6 to 7 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/410">#410</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/01b8009bd6d3d8cce95b612d9793c2b76ef46ee3"><code>01b8009</code></a>
  test: strip ANSI escape codes from snapshot output (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/412">#412</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/e05686484174f08cd73b6c67321c77132a9ace91"><code>e056864</code></a>
  build(deps-dev): bump undici from 8.12.3 to 8.12.4 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/416">#416</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/679345a20e2e07130130e6cf0301b9e897f18cd5"><code>679345a</code></a>
  feat: bump actions/stale from 10 to 11 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/409">#409</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/660c44c8ce22207448fbba2730cd2913052c9de3"><code>660c44c</code></a>
  feat: bump stefanzweifel/git-auto-commit-action from 7.2.0 to 7.2.1 in
  the gi...</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/18e9994c8d13ac7c7e2bbcc3355a1a4f31d30de7"><code>18e9994</code></a>
  fix(deps): bump undici (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/406">#406</a>)</li>
  <li>See full diff in <a
  href="https://github.com/actions/create-github-app-token/compare/64ab729a6294000f5aa4a4bc0b73d1f32bc45510...f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=actions/create-github-app-token&package-manager=github_actions&previous-version=3.3.0&new-version=3.4.0)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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

