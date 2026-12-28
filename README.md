> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 28, 2026 at 10:45 UTC.

## December 28, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/52270992707), [2](https://github.com/ghostty-org/ghostty/actions/runs/52249584950), [3](https://github.com/ghostty-org/ghostty/actions/runs/52242950472)  
Summary: 3 runs • 4 commits • 4 authors

### Changes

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

## December 22, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/51149103331), [2](https://github.com/ghostty-org/ghostty/actions/runs/51102703954), [3](https://github.com/ghostty-org/ghostty/actions/runs/50939831758)  
Summary: 3 runs • 4 commits • 3 authors

### Changes

- [`29aa681`](https://github.com/ghostty-org/ghostty/commit/29aa6810edae6940382e7377da66bfebcb913715) Update VOUCHED list ([#15685](https://github.com/ghostty-org/ghostty/issues/15685)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15684#discussioncomment-20635818)
  from @jcollie.
  
  Vouch: @bkorumaz
  ```
- [`8bb0aac`](https://github.com/ghostty-org/ghostty/commit/8bb0aac1959b8e260206301d1f7462385ce5a39b) Update VOUCHED list ([#15680](https://github.com/ghostty-org/ghostty/issues/15680)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15593#discussioncomment-20630795)
  from @trag1c.
  
  Denounce: @ridloabelian
  ```
- [`7efe75d`](https://github.com/ghostty-org/ghostty/commit/7efe75d18b233b529759105691c8c847c07d4351) build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [actions/create-github-app-token](https://github.com/actions/create-github-app-token) from 3.4.0 to 3.5.0.
  - [Release notes](https://github.com/actions/create-github-app-token/releases)
  - [Changelog](https://github.com/actions/create-github-app-token/blob/main/CHANGELOG.md)
  - [Commits](https://github.com/actions/create-github-app-token/compare/f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc...acaece7d8da19e4b5d04e168913c70a76932682e)
  
  ---
  updated-dependencies:
  - dependency-name: actions/create-github-app-token
    dependency-version: 3.5.0
    dependency-type: direct:production
    update-type: version-update:semver-minor
  ...
  ```
- [`8f8705b`](https://github.com/ghostty-org/ghostty/commit/8f8705b5dd28b6bf67d080ee8d48705e2a3e285f) build(deps): bump actions/create-github-app-token from 3.4.0 to 3.5.0 ([#15670](https://github.com/ghostty-org/ghostty/issues/15670)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [actions/create-github-app-token](https://github.com/actions/create-github-app-token)
  from 3.4.0 to 3.5.0.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/actions/create-github-app-token/releases">actions/create-github-app-token's
  releases</a>.</em></p>
  <blockquote>
  <h2>v3.5.0</h2>
  <h2>What's Changed</h2>
  <h3>Features</h3>
  <ul>
  <li>support GitHub Actions OIDC authentication by <a
  href="https://github.com/aiqiaoy"><code>@​aiqiaoy</code></a> in <a
  href="https://redirect.github.com/actions/create-github-app-token/pull/434">actions/create-github-app-token#434</a></li>
  </ul>
  <h3>Bug Fixes</h3>
  <ul>
  <li><strong>deps:</strong> bump <code>@​octokit/request</code> from
  10.0.16 to 10.0.19 in the production-dependencies group by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/actions/create-github-app-token/pull/423">actions/create-github-app-token#423</a></li>
  <li><strong>deps:</strong> bump p-retry from 8.0.1 to 9.0.0 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/actions/create-github-app-token/pull/418">actions/create-github-app-token#418</a></li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/actions/create-github-app-token/compare/v3.4.0...v3.5.0">https://github.com/actions/create-github-app-token/compare/v3.4.0...v3.5.0</a></p>
  <h2>v3.5.0-beta</h2>
  <h2>What's Changed</h2>
  <h3>Bug Fixes</h3>
  <ul>
  <li><strong>deps:</strong> bump p-retry from 8.0.1 to 9.0.0 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/418">#418</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/b57684ac69cb6255df3cf2841189241f32fde3f0">b57684a</a>)</li>
  <li><strong>deps:</strong> bump undici (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/406">#406</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/b57684ac69cb6255df3cf2841189241f32fde3f0">b57684a</a>)</li>
  <li>show OIDC token claims on authentication failure by <a
  href="https://github.com/aiqiaoy"><code>@​aiqiaoy</code></a> in <a
  href="https://redirect.github.com/actions/create-github-app-token/pull/426">actions/create-github-app-token#426</a></li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/actions/create-github-app-token/compare/v3.4.0-beta...v3.5.0-beta">https://github.com/actions/create-github-app-token/compare/v3.4.0-beta...v3.5.0-beta</a></p>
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
  href="https://github.com/actions/create-github-app-token/compare/v3.4.0...v3.5.0">3.5.0</a>
  (2026-12-18)</h2>
  <h3>Features</h3>
  <ul>
  <li>support GitHub Actions OIDC authentication (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/434">#434</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/65cdc59a021c1c0107a8408455c8858681b92033">65cdc59</a>)</li>
  </ul>
  <h3>Bug Fixes</h3>
  <ul>
  <li><strong>deps:</strong> bump <code>@​octokit/request</code> from
  10.0.16 to 10.0.19 in the production-dependencies group (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/423">#423</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/b683997c55463d62cfe7c114ee20ede9872fb447">b683997</a>)</li>
  <li><strong>deps:</strong> bump p-retry from 8.0.1 to 9.0.0 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/418">#418</a>)
  (<a
  href="https://github.com/actions/create-github-app-token/commit/dfd707cab9acab8d10acd802f1cde7a30f17d644">dfd707c</a>)</li>
  </ul>
  <h2><a
  href="https://github.com/actions/create-github-app-token/compare/v3.3.0...v3.4.0">3.4.0</a>
  (2026-11-18)</h2>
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
  href="https://github.com/actions/create-github-app-token/commit/acaece7d8da19e4b5d04e168913c70a76932682e"><code>acaece7</code></a>
  chore(main): release 3.5.0 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/420">#420</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/7f5d335683fa3a4364dcdaeadc39832a08ef88a1"><code>7f5d335</code></a>
  ci(deps): bump the github-actions group with 2 updates (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/435">#435</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/4c31e9d921d0e848fa7161c2277411420b42d2d3"><code>4c31e9d</code></a>
  build(deps-dev): bump undici from 8.14.0 to 8.14.1 in the
  development-depende...</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/b683997c55463d62cfe7c114ee20ede9872fb447"><code>b683997</code></a>
  fix(deps): bump <code>@​octokit/request</code> from 10.0.16 to 10.0.19
  in the production-de...</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/65cdc59a021c1c0107a8408455c8858681b92033"><code>65cdc59</code></a>
  feat: support GitHub Actions OIDC authentication (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/434">#434</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/6db7dd62cb69551f7c0195f4ba9973f4da63ff8a"><code>6db7dd6</code></a>
  chore: add Actions OSS maintainers to CODEOWNERS (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/432">#432</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/edd4ce2ac6b91e8f3f0e74758a7cad6b0fd9d895"><code>edd4ce2</code></a>
  chore: mark dist bundles as generated (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/427">#427</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/c856a59e64afce91ad470510f7b8fcd85f59371e"><code>c856a59</code></a>
  ci: set Dependabot Actions prefix and clean up v3.4.0 changelog (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/422">#422</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/c9d65411cd49ca19caaa0db23378dce98e9b0690"><code>c9d6541</code></a>
  build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/421">#421</a>)</li>
  <li><a
  href="https://github.com/actions/create-github-app-token/commit/dfd707cab9acab8d10acd802f1cde7a30f17d644"><code>dfd707c</code></a>
  fix(deps): bump p-retry from 8.0.1 to 9.0.0 (<a
  href="https://redirect.github.com/actions/create-github-app-token/issues/418">#418</a>)</li>
  <li>Additional commits viewable in <a
  href="https://github.com/actions/create-github-app-token/compare/f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc...acaece7d8da19e4b5d04e168913c70a76932682e">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=actions/create-github-app-token&package-manager=github_actions&previous-version=3.4.0&new-version=3.5.0)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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

