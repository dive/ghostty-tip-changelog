> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 17, 2026 at 21:43 UTC.

## December 17, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/50081477695), [2](https://github.com/ghostty-org/ghostty/actions/runs/49977656185)  
Summary: 2 runs • 2 commits • 2 authors

### Changes

- [`6f8ac8a`](https://github.com/ghostty-org/ghostty/commit/6f8ac8af1aa3eae3a4f97a46c2817161d74cf3a3) Update VOUCHED list ([#15625](https://github.com/ghostty-org/ghostty/issues/15625)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15624#discussioncomment-20489244)
  from @jcollie.
  
  Vouch: @janhejzl
  ```
- [`96dfdb4`](https://github.com/ghostty-org/ghostty/commit/96dfdb43eef43aa7bc3b83877537bf2ec9d11242) build(deps): bump softprops/action-gh-release from 3.0.5 to 3.0.6 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [softprops/action-gh-release](https://github.com/softprops/action-gh-release) from 3.0.5 to 3.0.6.
  - [Release notes](https://github.com/softprops/action-gh-release/releases)
  - [Changelog](https://github.com/softprops/action-gh-release/blob/master/CHANGELOG.md)
  - [Commits](https://github.com/softprops/action-gh-release/compare/88b783939ccdbabad21b9a37510aed7fad5f2e60...76df9a0d4636bcedaa4271df5a97749b18adabf5)
  
  ---
  updated-dependencies:
  - dependency-name: softprops/action-gh-release
    dependency-version: 3.0.6
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
  ```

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

