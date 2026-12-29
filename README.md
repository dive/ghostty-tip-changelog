> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 29, 2026 at 05:42 UTC.

## December 29, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/52421593626)  
Summary: 1 runs • 2 commits • 2 authors

### Changes

- [`db430d8`](https://github.com/ghostty-org/ghostty/commit/db430d8b5485594d7d16969bea4b33a9b202720b) build(deps): bump softprops/action-gh-release from 3.1.0 to 3.1.1 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [softprops/action-gh-release](https://github.com/softprops/action-gh-release) from 3.1.0 to 3.1.1.
  - [Release notes](https://github.com/softprops/action-gh-release/releases)
  - [Changelog](https://github.com/softprops/action-gh-release/blob/master/CHANGELOG.md)
  - [Commits](https://github.com/softprops/action-gh-release/compare/b8fc24e13ab96efed5a0dd7ec0e96411a26065e3...4b16ca36ffa01f3b44351ceb81325d21f48602d5)
  
  ---
  updated-dependencies:
  - dependency-name: softprops/action-gh-release
    dependency-version: 3.1.1
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
  ```
- [`3aec13b`](https://github.com/ghostty-org/ghostty/commit/3aec13b768d95ee3c3079915834fcde5d5fc0d21) build(deps): bump softprops/action-gh-release from 3.1.0 to 3.1.1 ([#15741](https://github.com/ghostty-org/ghostty/issues/15741)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [softprops/action-gh-release](https://github.com/softprops/action-gh-release)
  from 3.1.0 to 3.1.1.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/softprops/action-gh-release/releases">softprops/action-gh-release's
  releases</a>.</em></p>
  <blockquote>
  <h2>v3.1.1</h2>
  <p>This patch fixes regressions in 3.1.0. Reruns work again for files
  that GitHub renames, such as <code>pkg_1.0~rc1.deb</code>, <code>app
  (1).zip</code> or accented names, and an unclear response to the final
  publish request no longer fails a finished release.</p>
  <ul>
  <li>Replace assets that GitHub renamed on upload, instead of failing
  with &quot;Ambiguous release asset&quot;. A label alone still never
  authorizes a deletion (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/923">#923</a>).</li>
  <li>Fail before changing a release when two different files would get
  the same name on GitHub, for example <code>app~1.zip</code> and
  <code>app.1.zip</code>, or names that differ only in case. This includes
  a file already on the release, which <code>overwrite_files: false</code>
  could skip over. Servers that keep filenames, such as Gitea, compare
  exact names (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/923">#923</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/932">#932</a>).</li>
  <li>After a server error or lost response while publishing, check the
  release and continue if it is published, or publish the unchanged draft
  once more. Show GitHub's reason when it rejects the request (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/925">#925</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/932">#932</a>).</li>
  <li>Keep verified uploads when the optional label update fails or is
  rate limited (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/926">#926</a>).</li>
  <li>Accept <code>true</code> and <code>false</code> in any letter case,
  so <code>draft: 'True'</code> keeps a draft (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/928">#928</a>).</li>
  <li>Warn when a draft without a tag updates a draft with a different
  name (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/929">#929</a>).</li>
  <li>Correct the documentation for the <code>tag_name</code> default,
  glob escaping on Windows and <code>token</code> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/927">#927</a>).</li>
  </ul>
  <p><strong>Check your inputs.</strong> Other boolean values, such as
  <code>yes</code> or <code>1</code>, still count as <code>false</code>,
  but now log a warning that names the effect. <code>overwrite_files:
  'no'</code> keeps existing assets. v3.2.0 will reject these values.
  <code>overwrite_files: 'TRUE'</code> now replaces assets; before, it
  silently skipped them.</p>
  <p><strong>File patterns.</strong> With the updated glob library (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/922">#922</a>),
  a range with a zero-padded step, such as
  <code>file{1..10..02}.zip</code>, no longer pads its results: it matches
  <code>file1.zip</code>, not <code>file01.zip</code>, as in Bash. Pad an
  endpoint to keep the old names: <code>file{01..10..2}.zip</code>.</p>
  <p><strong>Known limitation.</strong> Since 3.1.0, replacing or labeling
  assets fails if <code>repository</code> still names a repository by its
  former name. Nothing is deleted. Use the current name.</p>
  <h2>Compatibility</h2>
  <ul>
  <li>Requires the Node 24 Actions runtime (unchanged since v3.0.0).</li>
  <li>Tested on GitHub.com with Linux, Windows and macOS runners, and with
  Gitea 1.24 and 1.26.</li>
  <li>GitHub Enterprise Server is expected to work but was not certified
  against a live instance.</li>
  </ul>
  <p><strong>Full changelog:</strong> <a
  href="https://github.com/softprops/action-gh-release/compare/v3.1.0...v3.1.1">https://github.com/softprops/action-gh-release/compare/v3.1.0...v3.1.1</a></p>
  </blockquote>
  </details>
  <details>
  <summary>Changelog</summary>
  <p><em>Sourced from <a
  href="https://github.com/softprops/action-gh-release/blob/master/CHANGELOG.md">softprops/action-gh-release's
  changelog</a>.</em></p>
  <blockquote>
  <h2>3.2.0</h2>
  <p>This release can protect published releases from accidental changes,
  keeps unrelated drafts apart, and rejects input values that used to be
  misread. Creating a release is also about three seconds faster on
  GitHub.</p>
  <h3>Before upgrading</h3>
  <p>If you use <code>@v3</code>, you get this release automatically. The
  following now fail before anything is sent to GitHub. One error lists
  every unsupported value.</p>
  <table>
  <thead>
  <tr>
  <th>Input</th>
  <th>Now fails</th>
  <th>What to do</th>
  </tr>
  </thead>
  <tbody>
  <tr>
  <td>Boolean inputs</td>
  <td>Anything except <code>true</code> or <code>false</code>, such as
  <code>yes</code>, <code>1</code>, <code>0</code>, <code>no</code> or
  only spaces</td>
  <td>Such a value counted as <code>false</code>. Use <code>false</code>
  to keep that, or <code>true</code> if you meant it. v3.1.1 warns about
  it.</td>
  </tr>
  <tr>
  <td><code>make_latest</code></td>
  <td>Anything except <code>true</code>, <code>false</code> or
  <code>legacy</code></td>
  <td>Such a value was ignored. Remove it to keep that. v3.1.1 warns about
  it.</td>
  </tr>
  <tr>
  <td><code>repository</code></td>
  <td>Anything except <code>owner/name</code>, such as a URL or a trailing
  slash</td>
  <td>Use <code>owner/name</code>.</td>
  </tr>
  <tr>
  <td><code>body_path</code></td>
  <td>A file that cannot be read, without <code>body</code> or
  <code>generate_release_notes: true</code></td>
  <td>Fix the path. It is resolved from the workspace. For an optional
  file, use <code>${{ hashFiles('notes.md') &amp;&amp; 'notes.md' || ''
  }}</code>.</td>
  </tr>
  <tr>
  <td><code>generate_release_notes</code></td>
  <td><code>true</code> without a tag, even for a draft</td>
  <td>Set <code>tag_name</code>.</td>
  </tr>
  </tbody>
  </table>
  <p>Letter case and surrounding spaces do not matter, and empty or
  omitted inputs keep their defaults. <code>make_latest: True</code> was
  ignored before and is applied now.</p>
  <p><strong>Drafts without a tag.</strong> A run without a tag now
  updates only a draft with exactly the same <code>name</code>. If the
  name changes on every run, for example because it contains a date, each
  run creates a new draft. If several drafts have that name, the step
  fails and lists them.</p>
  <p><strong>Logs.</strong> Several log and error texts are different. Use
  the outputs instead of parsing the log.</p>
  <h3>Protect a published release</h3>
  <pre lang="yaml"><code>- uses: softprops/action-gh-release@v3
    with:
      files: dist/*
      fail_on_published_release: true
  </code></pre>
  <p>With this new input, the step fails before it changes or uploads
  anything if the tag already has a published release. Published
  prereleases count too. Drafts do not count, so a failed job can be
  rerun. It is a check, not a lock: runs that can overlap still need a
  concurrency group. The default is <code>false</code> (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/938">#938</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/944">#944</a>).</p>
  <h3>Fixes</h3>
  <ul>
  <li>Never turn a published release back into a draft. If someone
  published a release while a run was updating it, the update could take
  it offline again. Earlier versions are affected (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/946">#946</a>).</li>
  <li>Reuse a draft without a tag only if its name matches. Before, a run
  could overwrite an unrelated draft (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/935">#935</a>).</li>
  <li>Replace and label assets again when <code>repository</code> holds a
  former repository name. This failed since v3.1.0 (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/939">#939</a>).</li>
  <li>Accept a release that another run published at the same moment.
  Since v3.1.0 the later run failed with &quot;Published releases must
  have a valid tag&quot;. The action never repeats the rejected request,
  and warns that this run's <code>make_latest</code> or
  <code>prerelease</code> value may not have been applied. The run can
  still fail if the other one needs more than about a second to publish;
  the release itself is complete either way (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/942">#942</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/943">#943</a>).</li>
  <li>Apply the requested name, notes and other fields when an older
  release becomes visible only after creating one (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/935">#935</a>).</li>
  <li>Retry temporary errors in all remaining release reads (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/936">#936</a>).</li>
  <li>Warn when <code>fail_on_unmatched_files</code> is <code>true</code>
  and <code>files</code> is empty. A later version will fail (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/937">#937</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/945">#945</a>).</li>
  <li>Explain a missing tag, a denied release write, and
  <code>files</code> patterns that match only directories, each with the
  fix (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/939">#939</a>).</li>
  </ul>
  <h3>Performance</h3>
  <ul>
  <li>Create a release without a two-second wait. On GitHub, creating a
  draft with one small file took 3.3 to 4.0 seconds, compared with 6.4 to
  7.5 seconds for v3.1.1 (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/941">#941</a>).</li>
  <li>Search each <code>files</code> pattern once instead of twice (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/936">#936</a>).</li>
  <li>On servers that do not report asset digests, check large
  replacements with far fewer requests. Replacing 200 files next to 1,000
  others took 212 read requests instead of 2,412 (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/936">#936</a>).</li>
  </ul>
  <!-- raw HTML omitted -->
  </blockquote>
  <p>... (truncated)</p>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/4b16ca36ffa01f3b44351ceb81325d21f48602d5"><code>4b16ca3</code></a>
  docs: escape pipes in the token description (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/934">#934</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/e6f730fda0f525c6a0313764597af6e595ca9ac1"><code>e6f730f</code></a>
  release 3.1.1 (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/931">#931</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/ce8ad2a3bdd8f6631edd7498197bd58e721b4bd9"><code>ce8ad2a</code></a>
  fix: keep skipping an asset labeled with the filename (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/933">#933</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/516869e2aaf006eb633d0880b49ed91edf835ac7"><code>516869e</code></a>
  fix: never skip a different file that shares a stored name (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/932">#932</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/9756eeb747f2553465a19143b840925e71b562c8"><code>9756eeb</code></a>
  docs: qualify releases by bundle digest and changed behavior (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/930">#930</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/283004d41323a4e3c530b17fb01415241d3e555c"><code>283004d</code></a>
  fix: warn when a draft without a tag replaces another one (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/929">#929</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/ef16743d788ad0b35f00c7169b8ab25a2e5d4702"><code>ef16743</code></a>
  fix: accept true and false in any case and warn about other booleans (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/928">#928</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/ee27fe8f1268dcabb53610c40faa424aca32b05f"><code>ee27fe8</code></a>
  docs: correct tag fallback, Windows escaping and token precedence (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/927">#927</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/1c07f14c05cba9b0e39fa45a71ecf2f24004a29c"><code>1c07f14</code></a>
  fix: keep verified uploads when a label update is rate limited (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/926">#926</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/d1360ef3034ea155e7bf10d7b833279434e4637e"><code>d1360ef</code></a>
  fix: recover an unconfirmed release publication (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/925">#925</a>)</li>
  <li>Additional commits viewable in <a
  href="https://github.com/softprops/action-gh-release/compare/b8fc24e13ab96efed5a0dd7ec0e96411a26065e3...4b16ca36ffa01f3b44351ceb81325d21f48602d5">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=softprops/action-gh-release&package-manager=github_actions&previous-version=3.1.0&new-version=3.1.1)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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

## December 28, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/52335342804), [2](https://github.com/ghostty-org/ghostty/actions/runs/52270992707), [3](https://github.com/ghostty-org/ghostty/actions/runs/52249584950), [4](https://github.com/ghostty-org/ghostty/actions/runs/52242950472)  
Summary: 4 runs • 6 commits • 5 authors

### Changes

- [`16b4131`](https://github.com/ghostty-org/ghostty/commit/16b41312be1f4a44d810e21378402cf936bc6561) gtk: set an offset on the KDE slide object ([@hermanmalik](https://github.com/hermanmalik))
  ```text
  We never called set_offset, and KWin doesn't initialize the offset, so
  its slide animation reads junk. If said junk is positive, KWin only
  partially paints Ghostty, which is incorrect.
  
  Instead send -1, which tells KWin to compute the offset from the
  window's position. This is also KWindowSystem's default.
  ```
- [`7141f98`](https://github.com/ghostty-org/ghostty/commit/7141f98deb36e7bc14d2786d6a5eacd0e009a7a4) gtk: set an offset on the KDE slide object ([#15735](https://github.com/ghostty-org/ghostty/issues/15735)) ([@jcollie](https://github.com/jcollie))
  ```text
  Fixes https://github.com/ghostty-org/ghostty/discussions/15732
  
  On KDE, the quick terminal sometimes only paints part of the Ghostty
  window. The root cause of this is that we create a slide object without
  setting its offset, and KWin never initializes that field.
  
  This commit sets the offset to -1, matching KWindowSystem and other
  users of the API, so KWin computes the offset from the window's
  position.
  
  I also reported the bug to KWin, as they should also fix their side:
  https://bugs.kde.org/show_bug.cgi?id=531024. This change is to fix the
  bug on KWin versions already in use.
  
  I tested on Plasma 6.7.4 (Wayland) with both a bad offset of 200 (this
  triggers the bug intermittently) and a good offset of -1 (which fixes
  it).
  
  There are more details in the linked discussion / bug report and the
  linked KWin bug report.
  
  This is my first commit to Ghostty and I would like to make at least one
  more as there is a bug with the alpha blending that has bothered me, so
  please let me know if I have made any procedural mistakes.
  ```
- [`bd736a5`](https://github.com/ghostty-org/ghostty/commit/bd736a58a0c0e8218f91a0fc33be3dd91f330b85) macos: add unit tests for QuickTerminalSize ([#15699](https://github.com/ghostty-org/ghostty/issues/15699)) ([@mackness](https://github.com/mackness))
  ```text
  The config cases verify the `quick-terminal-size` values can be loaded
  from a temporary config file on the Zig side, passed through the C
  bridge and arrive on the Swift side with the expected primary and
  secondary values.
  
  Swift's
  [QuickTerminalSize.calculate](https://github.com/ghostty-org/ghostty/blob/8bb0aac1959b8e260206301d1f7462385ce5a39b/macos/Sources/Features/QuickTerminal/QuickTerminalSize.swift#L52)
  is a near direct port of the Zig implementation so I decided to port the
  existing test
  [cases](https://github.com/ghostty-org/ghostty/blob/8bb0aac1959b8e260206301d1f7462385ce5a39b/src/config/Config.zig?plain=1#L9853)
  rather than design new ones from scratch.
  
  While porting the cases, I noticed Zig's
  [toPixels](https://github.com/ghostty-org/ghostty/blob/8bb0aac1959b8e260206301d1f7462385ce5a39b/src/config/Config.zig?plain=1#L9660)
  truncates to the whole number and discards the fractional part, Swift's
  [toPixels](https://github.com/ghostty-org/ghostty/blob/8bb0aac1959b8e260206301d1f7462385ce5a39b/macos/Sources/Features/QuickTerminal/QuickTerminalSize.swift#L44)
  doesn't. I ported the tests to match Swift's current behavior but if
  that's not intentional I can update the Swift implementation to
  truncate. In practice the diff probably isn't a big deal.
  
  AI disclosure: I used Claude Fable 5.2 to draft the change. I reviewed
  and understand every line and can defend the decisions made.
  ```
- [`1436d54`](https://github.com/ghostty-org/ghostty/commit/1436d540f3b2d8647e7fbd12f4b15f06cb39e9a1) gtk: release the right button when the context menu opens ([@jcollie](https://github.com/jcollie))
  ```text
  The context menu opens on the right button's press, and its popover
  then grabs the pointer, so the release usually goes to the popover and
  never reaches the surface. The core keeps the right button pressed
  until the next release it does see: the inspector shows it held, and a
  program that later turns on button-event mouse tracking gets plain
  motion reported as a right-button drag.
  
  Release the button in the core as soon as the menu is shown. A release
  that GTK does deliver afterwards only sets the same state again.
  
  Fixes #15662
  ```
- [`81c9ee7`](https://github.com/ghostty-org/ghostty/commit/81c9ee7b1b9fc6870bc707fb611ff0b541b8631e) gtk: release the right button when the context menu opens ([#15663](https://github.com/ghostty-org/ghostty/issues/15663)) ([@pluiedev](https://github.com/pluiedev))
  ```text
  The context menu opens on the right button's press, and its popover then
  grabs the pointer, so the release usually goes to the popover and never
  reaches the surface. The core keeps the right button pressed until the
  next release it does see: the inspector shows it held, and a program
  that later turns on button-event mouse tracking gets plain motion
  reported as a right-button drag.
  
  Release the button in the core as soon as the menu is shown. A release
  that GTK does deliver afterwards only sets the same state again.
  
  Fixes #15662
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```
- [`08b3485`](https://github.com/ghostty-org/ghostty/commit/08b34856f979f6965f5d4566d0a58384e0a3a43c) Update VOUCHED list ([#15734](https://github.com/ghostty-org/ghostty/issues/15734)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15733#discussioncomment-20822228)
  from @jcollie.
  
  Vouch: @hermanmalik
  ```

## December 27, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/52189556609), [2](https://github.com/ghostty-org/ghostty/actions/runs/52181573843), [3](https://github.com/ghostty-org/ghostty/actions/runs/52035651326)  
Summary: 3 runs • 4 commits • 3 authors

### Changes

- [`dfee099`](https://github.com/ghostty-org/ghostty/commit/dfee099cf7a4b4f229bc9ecb1a258bc36c6f2a52) Update VOUCHED list ([#15731](https://github.com/ghostty-org/ghostty/issues/15731)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15730#discussioncomment-20812811)
  from @trag1c.
  
  Vouch: @eikehein
  ```
- [`29489b8`](https://github.com/ghostty-org/ghostty/commit/29489b89cc455b9a227c29d8e85525a2c641bbda) Update VOUCHED list ([#15728](https://github.com/ghostty-org/ghostty/issues/15728)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15720#discussioncomment-20811510)
  from @jcollie.
  
  Vouch: @m-cro
  ```
- [`b9a08b5`](https://github.com/ghostty-org/ghostty/commit/b9a08b5b7a6afe24f1456184e19b1d24550b98c4) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
- [`277bf81`](https://github.com/ghostty-org/ghostty/commit/277bf810a6c08c4e8460c2afd7d2d00ce92bfb6d) Update iTerm2 colorschemes ([#15717](https://github.com/ghostty-org/ghostty/issues/15717)) ([@jcollie](https://github.com/jcollie))
  ```text
  Upstream release:
  https://github.com/mbadolato/iTerm2-Color-Schemes/releases/tag/release-20261221-150527-81b7607
  ```

## December 26, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/51966967275)  
Summary: 1 runs • 1 commits • 1 authors

### Changes

- [`f8d4d24`](https://github.com/ghostty-org/ghostty/commit/f8d4d24f79e11739e5409c7d2633c6e6a9617c2a) Update VOUCHED list ([#15715](https://github.com/ghostty-org/ghostty/issues/15715)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15714#discussioncomment-20771977)
  from @jcollie.
  
  Vouch: @Thauma109
  ```

## December 24, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/51640420594)  
Summary: 1 runs • 1 commits • 1 authors

### Changes

- [`44d45fd`](https://github.com/ghostty-org/ghostty/commit/44d45fd828674ec65077366c9aa725a7e4741c71) Update VOUCHED list ([#15706](https://github.com/ghostty-org/ghostty/issues/15706)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15705#discussioncomment-20704155)
  from @jcollie.
  
  Vouch: @hu13
  ```

## December 23, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/51385637042), [2](https://github.com/ghostty-org/ghostty/actions/runs/51213700186)  
Summary: 2 runs • 3 commits • 3 authors

### Changes

- [`3b9972e`](https://github.com/ghostty-org/ghostty/commit/3b9972e41e7644502d808d324c3ba61697d490cd) Update VOUCHED list ([#15696](https://github.com/ghostty-org/ghostty/issues/15696)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15695#discussioncomment-20666445)
  from @jcollie.
  
  Vouch: @mackness
  ```
- [`c12626a`](https://github.com/ghostty-org/ghostty/commit/c12626a2c9d4a5f9142463b50c20dd35d1d80cb1) build(deps): bump softprops/action-gh-release from 3.0.6 to 3.1.0 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [softprops/action-gh-release](https://github.com/softprops/action-gh-release) from 3.0.6 to 3.1.0.
  - [Release notes](https://github.com/softprops/action-gh-release/releases)
  - [Changelog](https://github.com/softprops/action-gh-release/blob/master/CHANGELOG.md)
  - [Commits](https://github.com/softprops/action-gh-release/compare/76df9a0d4636bcedaa4271df5a97749b18adabf5...b8fc24e13ab96efed5a0dd7ec0e96411a26065e3)
  
  ---
  updated-dependencies:
  - dependency-name: softprops/action-gh-release
    dependency-version: 3.1.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...
  ```
- [`d898337`](https://github.com/ghostty-org/ghostty/commit/d898337d17433100ae042a47a91934160f80c758) build(deps): bump softprops/action-gh-release from 3.0.6 to 3.1.0 ([#15689](https://github.com/ghostty-org/ghostty/issues/15689)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [softprops/action-gh-release](https://github.com/softprops/action-gh-release)
  from 3.0.6 to 3.1.0.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/softprops/action-gh-release/releases">softprops/action-gh-release's
  releases</a>.</em></p>
  <blockquote>
  <p>v3.1.0 makes publishing safer: it checks every uploaded asset before
  a release goes live, never deletes an asset it cannot positively
  identify, and bounds how many existing assets are at risk while they are
  being replaced. It also adds three outputs for downstream steps. The
  Node 24 runtime and all input defaults are unchanged.</p>
  <h2>Before upgrading</h2>
  <ul>
  <li><strong>Asset names must be unique.</strong> Two different local
  paths that would upload under the same release asset name (including
  after GitHub's name normalization) now fail the step instead of letting
  the last upload win. Overlapping globs that select the <em>same</em>
  file still upload it once.</li>
  <li><strong>Unverified uploads now fail.</strong> A rejected upload, an
  ambiguous replacement target, or an upload ID that cannot be confirmed
  fails the step rather than reporting success.</li>
  <li><strong>Keep one publisher per release.</strong> Replacement is
  still not atomic. If a run is interrupted, inspect the release's assets
  before rerunning.</li>
  </ul>
  <h2>Safety improvements</h2>
  <ul>
  <li><strong>Verified before publishing.</strong> Uploaded asset IDs,
  sizes and, where the provider supplies them, SHA-256 digests are checked
  before a draft is published. Incomplete listings are refreshed once;
  anything still unresolved fails the step (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/915">#915</a>).</li>
  <li><strong>No unintended deletions.</strong> A display label or a
  duplicate-upload error no longer authorizes deleting another asset. Each
  replacement is bound to one unambiguous original (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/914">#914</a>).</li>
  <li><strong>Bounded exposure during replacement.</strong> At most eight
  existing assets can be in the middle of replacement at once. The local
  file is checked before its original is deleted, and new deletions stop
  as soon as a failure response arrives; any originals left unresolved are
  reported by ID (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/888">#888</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/889">#889</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/917">#917</a>).</li>
  <li><strong>Immutable releases.</strong> Changes that a known immutable
  release would reject are refused before any metadata or asset write (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/916">#916</a>).</li>
  <li><strong>No silent replay.</strong> Failed POSTs and digest
  mismatches are reported instead of being treated as uploaded. A lost
  release-creation response is reconciled against the actual release
  rather than repeated (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/905">#905</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/906">#906</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/908">#908</a>).</li>
  <li><strong>Bounded resources.</strong> At most eight local files are
  open, small files no longer hold a file handle for their whole request,
  and large files still stream. <code>preserve_order</code> remains
  strictly sequential.</li>
  </ul>
  <h2>New outputs and fixes</h2>
  <ul>
  <li><code>created</code> and <code>tag_name</code> distinguish a newly
  created release from a reused one; <code>body</code> returns the final
  release notes (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/900">#900</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/901">#901</a>).</li>
  <li>Omitted titles are preserved, note-generation errors are no longer
  reported as missing releases, and release notes keep all 125,000 Unicode
  characters before truncating with a warning (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/892">#892</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/893">#893</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/895">#895</a>).</li>
  <li>Clearer retry diagnostics and more tolerant transient reads (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/915">#915</a>).</li>
  </ul>
  <h2>Performance</h2>
  <p>Creating releases and uploading new or large assets is as fast as
  v3.0.6 or faster. <strong>Replacing many existing assets is slower by
  design</strong>, because of the eight-replacement safety bound:</p>
  <table>
  <thead>
  <tr>
  <th>Workload (105 small assets, GitHub)</th>
  <th align="right">v3.0.6</th>
  <th align="right">v3.1.0</th>
  </tr>
  </thead>
  <tbody>
  <tr>
  <td>Create, active time</td>
  <td align="right">8.9 s</td>
  <td align="right">9.0 s</td>
  </tr>
  <tr>
  <td>Replace all, active time</td>
  <td align="right">5.6 s</td>
  <td align="right">20.3 s</td>
  </tr>
  <tr>
  <td>Replace all, total job time (incl. GitHub rate-limit pacing)</td>
  <td align="right">189 s</td>
  <td align="right">203 s</td>
  </tr>
  <tr>
  <td>Existing assets at risk at once</td>
  <td align="right">105</td>
  <td align="right">8</td>
  </tr>
  <tr>
  <td>Concurrent requests / open files</td>
  <td align="right">64 / 105</td>
  <td align="right">8 / 8</td>
  </tr>
  </tbody>
  </table>
  <p>Workflows that replace half their assets and create the rest see a
  smaller increase (about 17% in local tests). Releases that mostly add
  new assets are unaffected.</p>
  <h2>Compatibility</h2>
  <ul>
  <li>Requires the Node 24 Actions runtime (unchanged since v3.0.0).</li>
  <li>GitHub.com and Gitea (1.24 and 1.26) are tested. Providers that do
  not return asset digests remain supported; their uploads are verified by
  ID, name and size.</li>
  <li>GitHub Enterprise Server is expected to work but was not certified
  against a live instance.</li>
  </ul>
  <p>Full details: <a
  href="https://github.com/softprops/action-gh-release/blob/v3.1.0/CHANGELOG.md">CHANGELOG.md</a></p>
  </blockquote>
  </details>
  <details>
  <summary>Changelog</summary>
  <p><em>Sourced from <a
  href="https://github.com/softprops/action-gh-release/blob/master/CHANGELOG.md">softprops/action-gh-release's
  changelog</a>.</em></p>
  <blockquote>
  <h2>3.1.0</h2>
  <p>This release adds three outputs for downstream steps, bounds upload
  resource use and checks the provider's asset inventory before publishing
  a draft. It keeps the Node 24 runtime and existing input defaults.</p>
  <p><strong>Before upgrading:</strong> give each asset a unique filename,
  including after provider normalization. Distinct paths with conflicting
  names now fail instead of letting the last upload win. Overlapping globs
  that select the same path still upload it once. A rejected upload,
  ambiguous replacement or unresolved upload ID fails the step rather than
  reporting an unverified result.</p>
  <p><strong>Replacement tradeoff:</strong> uploads of new files can
  overlap more than replacements. Replacing many existing files can take
  longer than in v3.0.6 because the action limits unresolved replacements
  to eight per invocation. This is not rollback protection. Keep one
  publisher per release and inspect the inventory after an
  interruption.</p>
  <ul>
  <li>Use <code>created</code> and <code>tag_name</code> to distinguish a
  newly created release from a reused one, and <code>body</code> to read
  the final release notes (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/900">#900</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/901">#901</a>).</li>
  <li>Replacement now checks the local file before deleting the old asset.
  Parallel uploads are bounded and active uploads finish before an error
  is reported. Replacement is still non-atomic; use one publisher per
  release (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/888">#888</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/889">#889</a>).</li>
  <li>A display label or duplicate-upload error no longer authorizes
  deleting another asset (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/914">#914</a>).</li>
  <li>Refuse prohibited changes to known immutable releases. Stop new
  deletions at terminal response headers and report unresolved original
  IDs after in-flight work drains (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/916">#916</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/917">#917</a>).</li>
  <li>Preserve omitted titles, distinguish note-generation errors from
  missing releases, and keep all 125,000 Unicode characters before
  truncating with a warning (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/892">#892</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/893">#893</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/895">#895</a>).</li>
  <li>Improve retry diagnostics and transient read handling. Check
  uploaded IDs and available SHA-256 digests before publishing drafts.
  Incomplete listings are refreshed once; unresolved uploads fail the step
  (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/915">#915</a>).</li>
  <li>Reject failed POSTs and mismatched digests instead of claiming an
  unconfirmed asset. Label recovery only touches the uploaded ID.
  Providers without digests remain supported (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/905">#905</a>,
  <a
  href="https://redirect.github.com/softprops/action-gh-release/issues/906">#906</a>).</li>
  <li>Stop polling when post-create reads exhaust their budget or
  encounter access errors. A lost creation response is reconciled against
  the actual truncated notes (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/908">#908</a>).</li>
  <li>Let small files upload in parallel without keeping each file open
  for the whole request. Large files still stream, and
  <code>preserve_order</code> remains strictly sequential.</li>
  </ul>
  <h2>3.0.6</h2>
  <ul>
  <li>maintenance release with updated dependencies</li>
  </ul>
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
  <!-- raw HTML omitted -->
  </blockquote>
  <p>... (truncated)</p>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/b8fc24e13ab96efed5a0dd7ec0e96411a26065e3"><code>b8fc24e</code></a>
  test: cover replacement uploads interrupted before and after commit (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/921">#921</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/5a36e001e7b9eb3028ec19a661393b97f050f7ac"><code>5a36e00</code></a>
  docs: prepare 3.1.0 upgrade notes and promotion checks (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/920">#920</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/b1f89be3714515579a8b6d9020107a5105dc7e0d"><code>b1f89be</code></a>
  test: exercise ambiguous uploads, late evidence and gated fallback
  requests (...</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/b98ebead2a30fbc378a4972d25146e1605fbbc3b"><code>b98ebea</code></a>
  fix: suspend replacement admission when transport failures become
  visible (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/917">#917</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/96b1e12160e5a8b545c3eb73fbe5b997dd77190c"><code>96b1e12</code></a>
  fix: reject incompatible immutable asset changes before metadata writes
  (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/916">#916</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/7c38859f298bb9a096549a778a86692047bce021"><code>7c38859</code></a>
  fix: reconcile upload receipts before publishing drafts (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/915">#915</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/6ee0526b30e25553e0cb58735cf6fa33f7b011d2"><code>6ee0526</code></a>
  fix: bind asset replacement to a single unambiguous original (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/914">#914</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/bd0aa6c39501356e09f3b9a6a1e55e6d0061bdf3"><code>bd0aa6c</code></a>
  docs: separate bulk replacement safety and timing gates (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/913">#913</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/aa29aa0c8101f78575350c106ba845ed032368cc"><code>aa29aa0</code></a>
  perf: resolve the asset MIME table at build time (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/911">#911</a>)</li>
  <li><a
  href="https://github.com/softprops/action-gh-release/commit/7b5792441c2f8e00abcabce918370d33eb7d5c51"><code>7b57924</code></a>
  perf: overlap small asset requests without holding files open (<a
  href="https://redirect.github.com/softprops/action-gh-release/issues/910">#910</a>)</li>
  <li>Additional commits viewable in <a
  href="https://github.com/softprops/action-gh-release/compare/76df9a0d4636bcedaa4271df5a97749b18adabf5...b8fc24e13ab96efed5a0dd7ec0e96411a26065e3">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=softprops/action-gh-release&package-manager=github_actions&previous-version=3.0.6&new-version=3.1.0)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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

