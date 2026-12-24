> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 24, 2026 at 18:13 UTC.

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

## December 21, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/50882933694), [2](https://github.com/ghostty-org/ghostty/actions/runs/50737059894)  
Summary: 2 runs • 4 commits • 2 authors

### Changes

- [`546aed3`](https://github.com/ghostty-org/ghostty/commit/546aed3779c827bacceacc66dac884916ff73992) Update VOUCHED list ([#15668](https://github.com/ghostty-org/ghostty/issues/15668)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15667#discussioncomment-20604009)
  from @jcollie.
  
  Vouch: @zariel
  ```
- [`b6752b7`](https://github.com/ghostty-org/ghostty/commit/b6752b7146511b684fa850f04b2d06ac1c13f690) gtk: release dmabuf frame fds with a single errdefer ([@jcollie](https://github.com/jcollie))
  ```text
  rebuildDmabufTexture owns the frame's fds until GTK takes them with the
  built texture. Close them with one errdefer at the top of the function
  rather than a catch on the plane allocation plus a second errdefer on
  the copied planes.
  
  GDK installs the destroy notify only once a build succeeds, so a failed
  build never calls dmabufDestroy. After a successful build the texture
  owns the planes, so mark the rest of the function infallible with
  errdefer comptime unreachable.
  ```
- [`2df84ef`](https://github.com/ghostty-org/ghostty/commit/2df84ef88d91775581243be2b5a0f9b9c31853a5) gtk: forbid errors after a memory texture's bytes own its pixels ([@jcollie](https://github.com/jcollie))
  ```text
  Once glib.Bytes.newWithFreeFunc returns, the bytes own the holder and
  free it through memoryDestroy. Replace errdefer bytes.unref(), which
  never ran and would have freed the holder before the errdefer above it
  freed it again, with errdefer comptime unreachable.
  ```
- [`5123a91`](https://github.com/ghostty-org/ghostty/commit/5123a918e0fcac363bbeeb8fbb906a72eaa7a6d8) gtk: tighten frame ownership in texture rebuilds ([#15654](https://github.com/ghostty-org/ghostty/issues/15654)) ([@jcollie](https://github.com/jcollie))
  ```text
  `RenderSurface` owns an exported frame's data until GTK takes it, and
  each rebuild function now says so in one place. `rebuildDmabufTexture`
  closes the frame's fds with a single `errdefer` at the top, instead of a
  catch on the plane allocation plus a second `errdefer` on the copied
  planes. After each hand-off, any error would free the data twice, so
  both functions now make the remaining code infallible at compile time
  
  AI disclosure: Claude Code was used in the development of this PR.
  ```

## December 20, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/50691793892), [2](https://github.com/ghostty-org/ghostty/actions/runs/50645585807), [3](https://github.com/ghostty-org/ghostty/actions/runs/50642999256), [4](https://github.com/ghostty-org/ghostty/actions/runs/50583203724), [5](https://github.com/ghostty-org/ghostty/actions/runs/50580236954)  
Summary: 5 runs • 21 commits • 9 authors

### Changes

- [`205f1e0`](https://github.com/ghostty-org/ghostty/commit/205f1e0636a0f3b2465788c479033536d147504f) gtk: free GError when dmabuf texture build fails ([@Huge](https://github.com/Huge))
  ```text
  Release err_ with defer if (err_) |err| err.free(), matching the
  existing pattern in portal/OpenURI.zig and cgroup.zig so failed
  builder.build() calls do not leak the allocated GError.
  ```
- [`9b7ad2f`](https://github.com/ghostty-org/ghostty/commit/9b7ad2fe690d00e50afa6bd74e60848f183e77b7) gtk: free GError on dmabuf texture build failure ([#15656](https://github.com/ghostty-org/ghostty/issues/15656)) ([@jcollie](https://github.com/jcollie))
  ```text
  ### Summary
  
  Free the `GError` populated by `gdk.DmabufTextureBuilder.build()` in
  `RenderSurface.rebuildDmabufTexture()`.
  
  ### Root Cause & Impact
  
  When `builder.build(..., &err_)` fails and sets `err_`, the error
  message is logged and `error.DmabufBuildFailed` is returned without
  calling `err.free()`, leaking the `GError` allocation. Other call sites
  in the GTK apprt (`cgroup.zig`, `portal/OpenURI.zig`) already release
  `glib.Error` with `defer if (err_) |err| err.free();`.
  
  Independent of #15653 (which handles the `alloc.create(Planes)` OOM path
  in the same function); the two diffs apply cleanly in either order.
  
  ### Verification
  
  - `zig fmt --check src/apprt/gtk/class/render_surface.zig` passes.
  - `zig ast-check src/apprt/gtk/class/render_surface.zig` passes.
  - Not runtime-tested (macOS dev machine; Linux/GTK 4.14+ CI covers
  compilation). Verified by inspection against `portal/OpenURI.zig` and
  `cgroup.zig`.
  
  ### AI Disclosure
  
  - preview version of https://github.com/Huge/nano-analyzer during a
  review of [my previous
  PR](https://github.com/ghostty-org/ghostty/pull/15653)
  - Gemini Helium, Claude Code, and Codex used to spot/review the leak and
  assist with the patch
  ```
- [`2d28705`](https://github.com/ghostty-org/ghostty/commit/2d28705f5fa93707854aa9ec2d565b0edf270b02) gtk: close dmabuf frame fds on OOM in rebuildDmabufTexture ([@Huge](https://github.com/Huge))
  ```text
  Match rebuildMemoryTexture() by calling frame.deinit() when
  alloc.create(Planes) fails, preventing up to 4 DMABUF FDs from leaking
  before ownership transfers to the Planes errdefer / destroy callback.
  ```
- [`67d06e0`](https://github.com/ghostty-org/ghostty/commit/67d06e00b4b5ad52a01ccb9f3808be302accd146) terminal/kitty: free anonymous images that leave history ([@teddytennant](https://github.com/teddytennant))
- [`b9b8014`](https://github.com/ghostty-org/ghostty/commit/b9b80141c8d24cd0fc2bec3fda44d73b052700c3) terminal/kitty: free anonymous images orphaned by a pruned parent ([@teddytennant](https://github.com/teddytennant))
- [`f794451`](https://github.com/ghostty-org/ghostty/commit/f7944512f735cf5fae72f03f36c417cc65cd3b46) terminal/kitty: free anonymous images with their last placement ([@mitchellh](https://github.com/mitchellh))
- [`2112fd5`](https://github.com/ghostty-org/ghostty/commit/2112fd5587e716432a8a2a5baa15c4610e8c9836) terminal/kitty: free unplaced images on ED3 ([@mitchellh](https://github.com/mitchellh))
- [`8c5812b`](https://github.com/ghostty-org/ghostty/commit/8c5812b5b375731de1c8c9e7eb26003d98e53d1a) terminal/kitty: clip scaled images by their displayed size ([@mitchellh](https://github.com/mitchellh))
- [`985fc37`](https://github.com/ghostty-org/ghostty/commit/985fc37c2a733ae67517fc8cec7b9518ca6885c2) terminal: scroll images off the top without scrollback ([@mitchellh](https://github.com/mitchellh))
- [`82796d8`](https://github.com/ghostty-org/ghostty/commit/82796d8c6056bde6fd4e9b95101488a13378caa6) gtk: close dmabuf frame fds if plane allocation fails ([#15653](https://github.com/ghostty-org/ghostty/issues/15653)) ([@jcollie](https://github.com/jcollie))
  ```text
  ### Summary
  
  Close the exported DMABUF frame's file descriptors if
  `alloc.create(Planes)` fails with `error.OutOfMemory` in
  `RenderSurface.rebuildDmabufTexture()`.
  
  ### Root Cause & Impact
  
  `RenderSurface.rebuildTexture()` takes ownership of the `ExportedFrame`
  returned by `core.renderer.takeFrame()`. In `rebuildDmabufTexture()`,
  `try alloc.create(Planes)` returned before `planes.* = frame.planes` and
  `errdefer planes.deinit()`, leaking up to 4 DMABUF file descriptors on
  allocation failure. `rebuildMemoryTexture()` already handles the
  equivalent allocation failure by calling `frame.deinit()` before
  returning the error.
  
  ### Verification
  
  - `zig fmt --check src/apprt/gtk/class/render_surface.zig` passes.
  - `zig ast-check src/apprt/gtk/class/render_surface.zig` passes.
  - Not runtime-tested (macOS dev machine; Linux/GTK 4.14+ CI covers
  compilation). The OOM branch is not directly exercisable without an
  injectable allocator, so FD ownership was checked by inspection across
  `snapshot`, `rebuildTexture`, `rebuildDmabufTexture`, `dmabufDestroy`,
  and `rebuildMemoryTexture`.
  
  ### AI Disclosure
  
  - preview version of https://github.com/Huge/nano-analyzer used to spot
  the issue
  - Gemini Helium used to assist with the patch creation
  ```
- [`567eb06`](https://github.com/ghostty-org/ghostty/commit/567eb06017e0999a3d609d2d2746df1357738784) terminal: route DECCOLM through window resize requests ([@fornwall](https://github.com/fornwall))
  ```text
  DECCOLM resized the grid directly, leaving it out of sync with the
  window and PTY. An embedder could only undo the resize after the
  rest of the write had already been laid out at the wrong width.
  
  Request 80 or 132 columns through the same path as CSI 8 t, keeping
  the current height. Ghostty applies vt-window-resize-allowed, and
  libghostty-vt embedders receive the request in their
  GHOSTTY_TERMINAL_OPT_RESIZE_WINDOW callback. Both ignore it by
  default, so DECCOLM no longer resizes unless allowed.
  
  xterm also treats DECCOLM as a window operation: besides mode 40,
  listing ColumnMode in disallowedWindowOps disables it. ColumnMode is
  allowed by default there and controlled separately from CSI 8 t.
  
  With DEC mode 40 enabled, DECCOLM still clears the screen, resets
  the margins and homes the cursor even if the request is ignored.
  ```
- [`7a40eeb`](https://github.com/ghostty-org/ghostty/commit/7a40eebdba8a78ee65852671bdb206d3e9323fc5) terminal: match xterm for DECCOLM erase and RIS, document resize timing ([@mitchellh](https://github.com/mitchellh))
- [`575d748`](https://github.com/ghostty-org/ghostty/commit/575d7488291469def074cf2087a46b3794514cb2) renderer: cancel queued unloads for visible Kitty images ([@jackfreem](https://github.com/jackfreem))
  ```text
  Fixes #15612
  
  Switching to the alternate screen can queue an image for removal.
  If the primary screen returns before the next upload, the renderer
  finds the same generation and skips preparation. The upload then
  deletes the texture even though the placement is visible again.
  
  Cancel the unload on a generation match, preserving the texture
  and any pending pixels. Install a replacement and its generation
  together after conversion so a failed replacement cannot be
  mistaken for the cached image.
  
  OpenAI Codex wrote the patch and regression tests, reproduced the
  bug and checked the fix. Claude Fable, Gemini Neon and Codex agents
  helped review the implementation.
  ```
- [`30c0c07`](https://github.com/ghostty-org/ghostty/commit/30c0c079f3e11a006de893d5eec2b13eaf07f08e) renderer: remove unused image conversion code ([@mitchellh](https://github.com/mitchellh))
- [`d198135`](https://github.com/ghostty-org/ghostty/commit/d198135a3e8cf5b2db35028860ee300750fd0739) terminal: copy the primary cursor before erasing on mode 1049 entry ([@PavolUlicny](https://github.com/PavolUlicny))
  ```text
  The erase used the alt screen's own cursor, which still held the pen
  of the previous alt screen app, so its background filled the new
  screen. Copy the primary cursor first, as xterm shares SGR state.
  
  Fixes https://github.com/ghostty-org/ghostty/discussions/12312
  ```
- [`176823e`](https://github.com/ghostty-org/ghostty/commit/176823e54b714135e1a96b8e53aaff072ba9f772) terminal: erase protected cells when switching alt screens ([@mitchellh](https://github.com/mitchellh))
  ```text
  Switching screens with mode 1047 or 1049 skipped protected cells when
  it erased the alt screen. Text protected with SPA by one program stayed
  on screen for the next one. Erase everything instead, as xterm does.
  
  This also fixes cursorCopy when it runs out of memory. It went back to
  the old cursor style, but that style had already been released. This is
  easier to hit now that 1049 copies the cursor before erasing. Fall back
  to the default style instead.
  
  Also add a test that 1049 erases again if we're already on the alt
  screen.
  ```
- [`859e125`](https://github.com/ghostty-org/ghostty/commit/859e12586a9aabf7935b7f1a34d67032932d7122) terminal/kitty: check the storage limit before decoding images ([@fornwall](https://github.com/fornwall))
  ```text
  Ghostty only checked the size of the pixel data against the image
  storage limit after decoding. Even with a 10 MB limit, it could
  allocate 1 GB before rejecting a 12 KiB PNG.
  
  Check the size before decoding, and stop reading or inflating data at
  the limit.
  
  This changes two things for programs that send images:
  
  - Encoded data larger than the limit is rejected even if the pixels
    would fit. Chunked transmissions already worked this way.
  - Queries (a=q) for images larger than the limit fail, just like
    transmitting them does.
  
  The size of a PNG is read from its header, so custom decoders in
  libghostty are no longer called for data that isn't a PNG.
  ```
- [`078c188`](https://github.com/ghostty-org/ghostty/commit/078c188f0deb7632be0aaf194ea3c056d55bf84a) terminal: don't grow a capacity to a max that adds no room ([@PRIHLOP](https://github.com/PRIHLOP))
  ```text
  Fixes #15464
  
  When doubling a capacity overflows its integer, increaseCapacity grows
  it to the largest value instead. Page.layout rounds the sets and maps up
  to a power of two, though, so the largest value can round to the same
  storage the page already has. A hyperlink set at 54,422 bytes and one at
  65,535 bytes both hold 1,664 links. The growth succeeded, the caller
  retried its write, and the write failed again. During reflow this hit
  `unreachable` in writeCell in safe builds.
  
  Growing to the largest value now requires that it adds room. Otherwise
  we return OutOfSpace, and the callers move the row to a new page as
  they already do for a page at its maximum capacity. This applies to
  styles and the hyperlink map too, which round the same way.
  ```
- [`ef34846`](https://github.com/ghostty-org/ghostty/commit/ef34846e7d3b73c50fee4a9160528ffdc3df6539) fix: implement requested changes ([@PRIHLOP](https://github.com/PRIHLOP))
- [`22945b0`](https://github.com/ghostty-org/ghostty/commit/22945b003551ecbda56d4ca0ebc67f61ffcfb40d) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
- [`4fd080a`](https://github.com/ghostty-org/ghostty/commit/4fd080a9d22e8f542a99024bf7fbfe641451cad7) lib/tinyio: use llseek on 32-bit Linux without libc ([@reo101](https://github.com/reo101))
  ```text
  Previously, TinyIo's POSIX `fileSeekBy` and `fileSeekTo` always called
  `lseek_sym`, which resolves to `std.os.linux.lseek` on Linux targets
  without libc. On 32-bit Linux architectures, `syscall_arg_t` is 32 bits
  wide while `off_t` is 64 bits, so `syscall3(.lseek, ...)` fails to
  compile because 32-bit Linux kernels have no 64-bit `lseek` syscall.
  
  Extract a shared `fileSeek` helper for `fileSeekBy` and `fileSeekTo`.
  On Linux without libc when `syscall_arg_t` is 4 bytes, it calls
  `posix.system.llseek` to match `std.Io.Threaded`. Other targets call
  `lseek_sym` (`lseek64` on `lfs64_abi` libc targets and `lseek`
  elsewhere).
  ```

## December 19, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/50525593358)  
Summary: 1 runs • 1 commits • 1 authors

### Changes

- [`ac79985`](https://github.com/ghostty-org/ghostty/commit/ac799855da576e1b5eb8c1853085228f5d48c72e) Update VOUCHED list ([#15649](https://github.com/ghostty-org/ghostty/issues/15649)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15645#discussioncomment-20550618)
  from @jcollie.
  
  Vouch: @aster-void
  ```

## December 18, 2026

Runs: [1](https://github.com/ghostty-org/ghostty/actions/runs/50399483321), [2](https://github.com/ghostty-org/ghostty/actions/runs/50282728253), [3](https://github.com/ghostty-org/ghostty/actions/runs/50258429943), [4](https://github.com/ghostty-org/ghostty/actions/runs/50225108662), [5](https://github.com/ghostty-org/ghostty/actions/runs/50189001601)  
Summary: 5 runs • 258 commits • 32 authors

### Changes

- [`5707cac`](https://github.com/ghostty-org/ghostty/commit/5707cac2801a739718724905a9e3851db3083495) Update VOUCHED list ([#15640](https://github.com/ghostty-org/ghostty/issues/15640)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15639#discussioncomment-20528400)
  from @jcollie.
  
  Vouch: @PavolUlicny
  ```
- [`2b913a8`](https://github.com/ghostty-org/ghostty/commit/2b913a8b7ff2c81b557519511e8b2549bc4b0092) Update VOUCHED list ([#15636](https://github.com/ghostty-org/ghostty/issues/15636)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15432#discussioncomment-20513624)
  from @trag1c.
  
  Vouch: @xd009642
  ```
- [`9cad8d8`](https://github.com/ghostty-org/ghostty/commit/9cad8d8ae3e9ed7317dd386acb48ee5a8441aaee) po/zh_TW: translate new strings ([@pan93412](https://github.com/pan93412))
  ```text
  56de3f0f6786a3ff4f971d075a28f73409212983
  ```
- [`18a6362`](https://github.com/ghostty-org/ghostty/commit/18a63623ef8699cfe2c98e1c001935613c9d362d) po/zh_TW: translate new strings ([#15398](https://github.com/ghostty-org/ghostty/issues/15398)) ([@trag1c](https://github.com/trag1c))
  ```text
  56de3f0f6786a3ff4f971d075a28f73409212983
  ```
- [`cbc2124`](https://github.com/ghostty-org/ghostty/commit/cbc21240f5c521f8150680e3194101bd401d4b38) build(deps): bump peter-evans/create-pull-request from 8.1.3 to 8.1.4 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [peter-evans/create-pull-request](https://github.com/peter-evans/create-pull-request) from 8.1.3 to 8.1.4.
  - [Release notes](https://github.com/peter-evans/create-pull-request/releases)
  - [Commits](https://github.com/peter-evans/create-pull-request/compare/3ffccacd46053766916f087ce41d627c0b8cf2d1...197560e40247a4a511e4a792e6dbcfbcabd37b03)
  
  ---
  updated-dependencies:
  - dependency-name: peter-evans/create-pull-request
    dependency-version: 8.1.4
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
  ```
- [`65f31c2`](https://github.com/ghostty-org/ghostty/commit/65f31c2647856b2bf9da26224f44ab6fa1f8e882) build(deps): bump cachix/install-nix-action from 32.1.0 to 32.1.1 ([@dependabot[bot]](https://github.com/apps/dependabot))
  ```text
  Bumps [cachix/install-nix-action](https://github.com/cachix/install-nix-action) from 32.1.0 to 32.1.1.
  - [Release notes](https://github.com/cachix/install-nix-action/releases)
  - [Changelog](https://github.com/cachix/install-nix-action/blob/master/RELEASE.md)
  - [Commits](https://github.com/cachix/install-nix-action/compare/382a9ed9481c7c1f94f68b72ef105b3417c73877...f0447bf06aa65bf41cbcb8dc59be1676534b620c)
  
  ---
  updated-dependencies:
  - dependency-name: cachix/install-nix-action
    dependency-version: 32.1.1
    dependency-type: direct:production
    update-type: version-update:semver-patch
  ...
  ```
- [`0658673`](https://github.com/ghostty-org/ghostty/commit/0658673f6b1ce1fc9d30a567c09a802e4be1352c) build(deps): bump cachix/install-nix-action from 32.1.0 to 32.1.1 ([#15632](https://github.com/ghostty-org/ghostty/issues/15632)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [cachix/install-nix-action](https://github.com/cachix/install-nix-action)
  from 32.1.0 to 32.1.1.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/cachix/install-nix-action/releases">cachix/install-nix-action's
  releases</a>.</em></p>
  <blockquote>
  <h2>v32.1.1</h2>
  <h2>What's Changed</h2>
  <ul>
  <li>nix: 2.36.0 -&gt; 2.36.1 by <a
  href="https://github.com/github-actions"><code>@​github-actions</code></a>[bot]
  in <a
  href="https://redirect.github.com/cachix/install-nix-action/pull/289">cachix/install-nix-action#289</a>
  Fixes downloads stalling indefinitely with libcurl 8.24.
  Release notes: <a
  href="https://nix.dev/manual/nix/2.36/release-notes/rl-2.36.html#release-2361-2026-12-13">https://nix.dev/manual/nix/2.36/release-notes/rl-2.36.html#release-2361-2026-12-13</a>
  <a
  href="https://github.com/NixOS/nix/compare/2.36.0...2.36.1">https://github.com/NixOS/nix/compare/2.36.0...2.36.1</a></li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/cachix/install-nix-action/compare/v32.1.0...v32.1.1">https://github.com/cachix/install-nix-action/compare/v32.1.0...v32.1.1</a></p>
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
  opt-in to automatic non-breaking updates.
  It should always point to the latest release of that major version.</p>
  <p>This process follows GitHub's own guidelines:
  <a
  href="https://github.com/actions/toolkit/blob/main/docs/action-versioning.md">https://github.com/actions/toolkit/blob/main/docs/action-versioning.md</a></p>
  <h5>After a major release</h5>
  <p>Create a new major tag and push it. Do not create a GitHub release
  for it.
  For example, after publishing <code>v33.0.0</code>:</p>
  <p>With git:</p>
  <pre><code>git fetch --tags --force
  git tag v33 v33.0.0
  git push origin v33
  </code></pre>
  <p>With jj:</p>
  <pre><code>jj git fetch
  jj tag set v33 -r v33.0.0
  jj git push --tag v33
  </code></pre>
  <h5>After a minor or patch release</h5>
  <p>Move the existing major tag and push it. Do not create a GitHub
  release for it.
  For example, after publishing <code>v32.1.1</code>:</p>
  <p>With git:</p>
  <!-- raw HTML omitted -->
  </blockquote>
  <p>... (truncated)</p>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/f0447bf06aa65bf41cbcb8dc59be1676534b620c"><code>f0447bf</code></a>
  Merge pull request <a
  href="https://redirect.github.com/cachix/install-nix-action/issues/289">#289</a>
  from cachix/create-pull-request/patch</li>
  <li><a
  href="https://github.com/cachix/install-nix-action/commit/00d7ec4522daf8aae7a1f0995854def44f337ec0"><code>00d7ec4</code></a>
  nix: 2.36.0 -&gt; 2.36.1</li>
  <li>See full diff in <a
  href="https://github.com/cachix/install-nix-action/compare/382a9ed9481c7c1f94f68b72ef105b3417c73877...f0447bf06aa65bf41cbcb8dc59be1676534b620c">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=cachix/install-nix-action&package-manager=github_actions&previous-version=32.1.0&new-version=32.1.1)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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
- [`415fd12`](https://github.com/ghostty-org/ghostty/commit/415fd12c8c5161a2c0d08650a6e4b34f330e47f3) build(deps): bump peter-evans/create-pull-request from 8.1.3 to 8.1.4 ([#15631](https://github.com/ghostty-org/ghostty/issues/15631)) ([@jcollie](https://github.com/jcollie))
  ```text
  Bumps
  [peter-evans/create-pull-request](https://github.com/peter-evans/create-pull-request)
  from 8.1.3 to 8.1.4.
  <details>
  <summary>Release notes</summary>
  <p><em>Sourced from <a
  href="https://github.com/peter-evans/create-pull-request/releases">peter-evans/create-pull-request's
  releases</a>.</em></p>
  <blockquote>
  <h2>Create Pull Request v8.1.4</h2>
  <h2>What's Changed</h2>
  <ul>
  <li>ci: harden update-major-version workflow inputs by <a
  href="https://github.com/peter-evans"><code>@​peter-evans</code></a> in
  <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4535">peter-evans/create-pull-request#4535</a></li>
  <li>build(deps-dev): bump prettier from 3.9.10 to 3.10.1 in the npm
  group by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4541">peter-evans/create-pull-request#4541</a></li>
  <li>build(deps): bump peter-evans/create-pull-request from 8.1.1 to
  8.1.3 in the github-actions group by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4540">peter-evans/create-pull-request#4540</a></li>
  <li>build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 by <a
  href="https://github.com/dependabot"><code>@​dependabot</code></a>[bot]
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4546">peter-evans/create-pull-request#4546</a></li>
  <li>feat: support sha-256 github repos by <a
  href="https://github.com/BostjanBozic"><code>@​BostjanBozic</code></a>
  in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4556">peter-evans/create-pull-request#4556</a></li>
  <li>fix: handle type changes and unexpected diff entries when signing
  commits by <a
  href="https://github.com/peter-evans"><code>@​peter-evans</code></a> in
  <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4559">peter-evans/create-pull-request#4559</a></li>
  </ul>
  <h2>New Contributors</h2>
  <ul>
  <li><a
  href="https://github.com/BostjanBozic"><code>@​BostjanBozic</code></a>
  made their first contribution in <a
  href="https://redirect.github.com/peter-evans/create-pull-request/pull/4556">peter-evans/create-pull-request#4556</a></li>
  </ul>
  <p><strong>Full Changelog</strong>: <a
  href="https://github.com/peter-evans/create-pull-request/compare/v8.1.3...v8.1.4">https://github.com/peter-evans/create-pull-request/compare/v8.1.3...v8.1.4</a></p>
  </blockquote>
  </details>
  <details>
  <summary>Commits</summary>
  <ul>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/197560e40247a4a511e4a792e6dbcfbcabd37b03"><code>197560e</code></a>
  fix: handle type changes and unexpected diff entries when signing
  commits (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4">#4</a>...</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/b4527017dbb5277366416c3f6158b1a93c80560a"><code>b452701</code></a>
  fix: support sha-256 github repos (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4556">#4556</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/b7e12f4cd17744801df77793f3a957539f56fe2c"><code>b7e12f4</code></a>
  build(deps-dev): bump cross-spawn from 7.0.6 to 7.1.2 (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4546">#4546</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/658c0d372401dc1929b6beea203c82cae2e2fdc3"><code>658c0d3</code></a>
  build(deps): bump peter-evans/create-pull-request (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4540">#4540</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/2261dc5d7789d59bc854f1e992164212957440d2"><code>2261dc5</code></a>
  build(deps-dev): bump prettier from 3.9.10 to 3.10.1 in the npm group
  (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4541">#4541</a>)</li>
  <li><a
  href="https://github.com/peter-evans/create-pull-request/commit/b457f7bfef24885a3205c897fbf83a4fbcb00605"><code>b457f7b</code></a>
  ci: harden update-major-version workflow inputs (<a
  href="https://redirect.github.com/peter-evans/create-pull-request/issues/4535">#4535</a>)</li>
  <li>See full diff in <a
  href="https://github.com/peter-evans/create-pull-request/compare/3ffccacd46053766916f087ce41d627c0b8cf2d1...197560e40247a4a511e4a792e6dbcfbcabd37b03">compare
  view</a></li>
  </ul>
  </details>
  <br />
  
  
  [![Dependabot compatibility
  score](https://dependabot-badges.githubapp.com/badges/compatibility_score?dependency-name=peter-evans/create-pull-request&package-manager=github_actions&previous-version=8.1.3&new-version=8.1.4)](https://docs.github.com/en/github/managing-security-vulnerabilities/about-dependabot-security-updates#about-compatibility-scores)
  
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
- [`17e0116`](https://github.com/ghostty-org/ghostty/commit/17e01166ebc05df27843bf1cafca419cab34f3b7) Fix incorrect comment about auto-update-channel ([@cammeresi](https://github.com/cammeresi))
  ```text
  Although a mere comment, this falsehood is repeated on the web site.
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
- [`c97b4d0`](https://github.com/ghostty-org/ghostty/commit/c97b4d0b26f114a5e2e96e9f9c9788d7fc42a7bc) i18n: Latvian color names and other string translations ([@EriksRemess](https://github.com/EriksRemess))
- [`17e7851`](https://github.com/ghostty-org/ghostty/commit/17e7851f7b1a85a38eded59cc8a198bf8afc0808) fix(i18n/id_ID): update Bahasa Indonesia translation ([@clavinjune](https://github.com/clavinjune))
- [`aeceee1`](https://github.com/ghostty-org/ghostty/commit/aeceee152f534e53b99c38590b230df0b9697948) fix(i18n/ja_JP): update Japanese translation ([@clavinjune](https://github.com/clavinjune))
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
- [`64a6fed`](https://github.com/ghostty-org/ghostty/commit/64a6fedfd26d1fa687733f9f411db5eb8e205ebe) bump for lib-vt 1.0.3-dev ([@mitchellh](https://github.com/mitchellh))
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
- [`ee1ceb2`](https://github.com/ghostty-org/ghostty/commit/ee1ceb20da187f9bbc3e018bd405dd948b2be7e5) fix(i18n/ja_JP): update Japanese translation ([#15336](https://github.com/ghostty-org/ghostty/issues/15336)) ([@trag1c](https://github.com/trag1c))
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
- [`b78ea4c`](https://github.com/ghostty-org/ghostty/commit/b78ea4c69bc3aac5fb30d8830b47a528999fcf6d) fix(i18n/id_ID): update Bahasa Indonesia translation ([#15335](https://github.com/ghostty-org/ghostty/issues/15335)) ([@trag1c](https://github.com/trag1c))
- [`57c8bb9`](https://github.com/ghostty-org/ghostty/commit/57c8bb9dbc97b416980d7c84483666a88245a5f7) i18n: Latvian color names and other string translations ([#15333](https://github.com/ghostty-org/ghostty/issues/15333)) ([@trag1c](https://github.com/trag1c))
  ```text
  Translated new tab color related strings in Latvian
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
- [`ee01281`](https://github.com/ghostty-org/ghostty/commit/ee01281f1bb4d7dbe2af97c72f771fc21c04a844) i18n: add missing Polish translations ([@trag1c](https://github.com/trag1c))
- [`8fd700c`](https://github.com/ghostty-org/ghostty/commit/8fd700c872ba2e18bcf5760332d5c28a2f0c1fce) i18n: add missing Polish translations ([#15340](https://github.com/ghostty-org/ghostty/issues/15340)) ([@trag1c](https://github.com/trag1c))
- [`70cee58`](https://github.com/ghostty-org/ghostty/commit/70cee5810605052227608295f2b097322d20e49b) valgrind: suppress definite leaks from the fontconfig init thread ([@mitchellh](https://github.com/mitchellh))
  ```text
  This was from the new GTK tests we expose. These are out of control so
  we shuld suppress like our other fontconfig leaks.
  ```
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
- [`a67b71a`](https://github.com/ghostty-org/ghostty/commit/a67b71aed8481ac6cf8d8b3bedfe4d7c02ff0d0d) opengl: stop retrying DMABUF export after it fails ([@abhinavgautam01](https://github.com/abhinavgautam01))
  ```text
  When the renderer fails to export a DMABUF (e.g. Mesa under WSL), it
  fell back to CPU presentation but kept presentation health healthy, so
  every frame retried the export and logged a warning. Mark presentation
  health unhealthy after a failed export, mirroring how the GTK side
  handles a failed DMABUF import.
  ```
- [`444ba97`](https://github.com/ghostty-org/ghostty/commit/444ba9781552bb9aa42cad8f91449c80e328eaf9) docs: update required blueprint-compiler version in HACKING.md ([@abhinavgautam01](https://github.com/abhinavgautam01))
  ```text
  The build has required blueprint-compiler 0.20.0 since 9573ecd03, but
  HACKING.md still said 0.16.0.
  ```
- [`4ebafeb`](https://github.com/ghostty-org/ghostty/commit/4ebafeb70b3dde9de578040f90fa9d8c13dfa2d0) Update VOUCHED list ([#15362](https://github.com/ghostty-org/ghostty/issues/15362)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by
  [comment](https://github.com/ghostty-org/ghostty/issues/15360#issuecomment-7189692822)
  from @bo2themax.
  
  Vouch: @joariasl
  ```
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
- [`25c129e`](https://github.com/ghostty-org/ghostty/commit/25c129efae686a0d48c11232f0fd0493fc9c8452) simdutf: build with PIC for all musl ABIs ([@goetzc](https://github.com/goetzc))
  ```text
  The PIC check matched only .musl, so ARM hard-float builds using
  .musleabihf compiled simdutf without PIC. The linker then rejected
  ARM relocations when linking the archive into shared libghostty-vt.
  ```
- [`c4b980b`](https://github.com/ghostty-org/ghostty/commit/c4b980bff796ec248a395241593779c5bfa08a29) Update VOUCHED list ([#15378](https://github.com/ghostty-org/ghostty/issues/15378)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by
  [comment](https://github.com/ghostty-org/ghostty/issues/15376#issuecomment-7231571433)
  from @mitchellh.
  
  Vouch: @goetzc
  ```
- [`efa4104`](https://github.com/ghostty-org/ghostty/commit/efa410449f547fad0d686b7fbddba7e44d43d93c) simdutf: build with PIC for all musl ABIs ([#15376](https://github.com/ghostty-org/ghostty/issues/15376)) ([@jcollie](https://github.com/jcollie))
  ```text
  The PIC check matched only .musl, so ARM hard-float builds using
  .musleabihf compiled simdutf without PIC. The linker then rejected ARM
  relocations when linking the archive into shared libghostty-vt.
  
  Test: verified with Zig 0.17.1 by cross-compiling simdutf in aarch64 for
  ARMv7 hard float and linking the entire archive into a shared library.
  ```
- [`bb9acb0`](https://github.com/ghostty-org/ghostty/commit/bb9acb0415c10dc97d778a49039f39cb9078c90e) pkg: build with PIC for all musl ABIs ([@jcollie](https://github.com/jcollie))
  ```text
  The PIC checks in freetype, glslang, spirv-cross and dcimgui matched
  only .musl, so other musl ABIs such as .musleabihf compiled these
  libraries without PIC, and their archives could not be linked into a
  shared library or a PIE. Use Abi.isMusl(), as simdutf now does.
  ```
- [`ef85c9c`](https://github.com/ghostty-org/ghostty/commit/ef85c9cad60caa9b4a9f14fc06868b969e2d74d8) Update VOUCHED list ([#15384](https://github.com/ghostty-org/ghostty/issues/15384)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15383#discussioncomment-19981835)
  from @jcollie.
  
  Vouch: @LordVersA
  ```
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
- [`dc62748`](https://github.com/ghostty-org/ghostty/commit/dc627484596c8338851cd64e5d44cf212c2700af) app: remove the unused close mailbox message ([@jparise](https://github.com/jparise))
  ```text
  App.Message.close asks the runtime to close a surface, but nothing has
  sent it since surfaces stopped using the app mailbox (678bd0de0). Its
  handler, App.closeSurface, had no other callers. The embedded runtime's
  ghostty_surface_free calls its own App.closeSurface.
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
- [`b234212`](https://github.com/ghostty-org/ghostty/commit/b234212a285e6708322d7afb32b01e4723d5c4d6) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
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
- [`67e367f`](https://github.com/ghostty-org/ghostty/commit/67e367f85da54d576cd6bdf28bf0b3c137259895) Update iTerm2 colorschemes ([#15395](https://github.com/ghostty-org/ghostty/issues/15395)) ([@jcollie](https://github.com/jcollie))
  ```text
  Upstream release:
  https://github.com/mbadolato/iTerm2-Color-Schemes/releases/tag/release-20261123-150633-c7fd7a8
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
- [`ee91a8e`](https://github.com/ghostty-org/ghostty/commit/ee91a8ea7413835d22030257cac19d9520dcaf6a) po/zh_CN: update ([@pluiedev](https://github.com/pluiedev))
- [`c1f3a15`](https://github.com/ghostty-org/ghostty/commit/c1f3a156af6df38f8cc4bc267ddfa9c619f46efd) po/zh_CN: update ([#15399](https://github.com/ghostty-org/ghostty/issues/15399)) ([@bo2themax](https://github.com/bo2themax))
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
- [`21f96b6`](https://github.com/ghostty-org/ghostty/commit/21f96b6b5b6a7678c5a48865f73a26acffc79e72) opengl: log the error when DMABUF export fails ([@jcollie](https://github.com/jcollie))
  ```text
  Since #15358 the failure is logged once per surface instead of every
  frame, so include the error to help diagnose why the export failed.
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
- [`9cea229`](https://github.com/ghostty-org/ghostty/commit/9cea229b81eb0c2002d49cf86379bec99bed5020) libghostty: add a Vercel rewrite for Rust docs ([@trag1c](https://github.com/trag1c))
- [`4344d66`](https://github.com/ghostty-org/ghostty/commit/4344d66ff2b8c9d865bc648d5ae4f96abed3757a) libghostty: add a Vercel rewrite for Rust docs ([#15402](https://github.com/ghostty-org/ghostty/issues/15402)) ([@jcollie](https://github.com/jcollie))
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
- [`24d0ef5`](https://github.com/ghostty-org/ghostty/commit/24d0ef58f3544822ac5849ceed2e57f350eb1de9) libghostty: replace redirect with a rewrite for base Rust docs URL ([@trag1c](https://github.com/trag1c))
- [`9779086`](https://github.com/ghostty-org/ghostty/commit/977908682e481598c867a1852f6cf54aef407f7f) libghostty: replace redirect with a rewrite for base Rust docs URL ([#15407](https://github.com/ghostty-org/ghostty/issues/15407)) ([@jcollie](https://github.com/jcollie))
  ```text
  Everything but the base path works fine.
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
- [`fccc556`](https://github.com/ghostty-org/ghostty/commit/fccc556dba373b7caf567eb4624f6df9522b29e3) Fix incorrect comment about auto-update-channel ([#15331](https://github.com/ghostty-org/ghostty/issues/15331)) ([@jcollie](https://github.com/jcollie))
  ```text
  Although a mere comment, this falsehood is repeated on the web site.
  
  AI advertisement: After I read this statement on the web site, I
  wondered why it was true, so I put the question to Claude, who responded
  that it was NOT true, so I tested it myself and found Claude to be
  correct. Claude suggested replacement verbiage, which was of course
  terrible, so I edited the words myself.
  ```
- [`bd17625`](https://github.com/ghostty-org/ghostty/commit/bd176255e0482cebb92054264d51edfc30fe3067) Update VOUCHED list ([#15425](https://github.com/ghostty-org/ghostty/issues/15425)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15366#discussioncomment-20060331)
  from @jcollie.
  
  Vouch: @RoggerFabri
  ```
- [`69722b9`](https://github.com/ghostty-org/ghostty/commit/69722b9e8db99056eb19cbd707b8b0ca73ce834d) Update VOUCHED list ([#15427](https://github.com/ghostty-org/ghostty/issues/15427)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/14735#discussioncomment-20060426)
  from @jcollie.
  
  Vouch: @Zingzy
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
- [`9f5ca91`](https://github.com/ghostty-org/ghostty/commit/9f5ca91112c9775dd7e6f288ee23b77c8b5ecaff) terminal: size a moved reflow row's page from the page it left ([@jcollie](https://github.com/jcollie))
  ```text
  Widening can join rows from two source pages into one destination row
  that needs more grapheme memory than either has. If a later cell in
  that row is out of space, moveLastRowToNewPage sized the new page from
  the current source page, so the row didn't fit and cloning it panicked.
  Give the new page at least the old page's managed memory.
  
  Fixes #15443
  ```
- [`5207048`](https://github.com/ghostty-org/ghostty/commit/5207048aea7d069085138ae3c756ea221d2f99cf) Update VOUCHED list ([#15447](https://github.com/ghostty-org/ghostty/issues/15447)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15446#discussioncomment-20097085)
  from @jcollie.
  
  Vouch: @3x-haust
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
- [`8f4c3b6`](https://github.com/ghostty-org/ghostty/commit/8f4c3b61853a9554c2862f330790cf58605f5683) Update VOUCHED list ([#15476](https://github.com/ghostty-org/ghostty/issues/15476)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15473#discussioncomment-20138612)
  from @jcollie.
  
  Vouch: @summuning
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
- [`25042ad`](https://github.com/ghostty-org/ghostty/commit/25042ad6ed88678df52e93b0e96aebe87f4499a0) flatpak: bump org.gnome.Sdk to version 51 ([@alaviss](https://github.com/alaviss))
  ```text
  Dependency changes:
  
  - gtk 4.22.5 -> 4.24.1
  - libadwaita 1.9.4 -> 1.10.0
  ```
- [`44f6110`](https://github.com/ghostty-org/ghostty/commit/44f61107a8c8b95d8c247becddb5f300c87b2f9d) nushell: handle unset GHOSTTY_SHELL_FEATURES ([@Malix-Labs](https://github.com/Malix-Labs))
- [`6268cca`](https://github.com/ghostty-org/ghostty/commit/6268ccae1a8718641b9c7300b9e29ca5c7ece05b) Update VOUCHED list ([#15494](https://github.com/ghostty-org/ghostty/issues/15494)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15493#discussioncomment-20160206)
  from @trag1c.
  
  Vouch: @Malix-Labs
  ```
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
- [`6d29add`](https://github.com/ghostty-org/ghostty/commit/6d29add2b67b486067ed79d35ac1c79d0823cdb7) extra: support platform-aware completions for union types ([@bo2themax](https://github.com/bo2themax))
- [`60ed54b`](https://github.com/ghostty-org/ghostty/commit/60ed54bedd121fa2b40b4845a2226c564d00e56e) Update VOUCHED list ([#15514](https://github.com/ghostty-org/ghostty/issues/15514)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15512#discussioncomment-20187079)
  from @jcollie.
  
  Vouch: @Tinix
  ```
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
- [`44a635d`](https://github.com/ghostty-org/ghostty/commit/44a635d82847e5f815eee9fe018d983cda3d2647) macOS: refactor UpdatePill to a generic one ([@bo2themax](https://github.com/bo2themax))
  ```text
  Other features can then post a pill with the same style.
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
- [`67dd25c`](https://github.com/ghostty-org/ghostty/commit/67dd25c5bda51d95b5e8039d2ee332d8b580cc55) macOS: refactor UpdatePill to a generic one ([#15510](https://github.com/ghostty-org/ghostty/issues/15510)) ([@bo2themax](https://github.com/bo2themax))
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
- [`c1d196f`](https://github.com/ghostty-org/ghostty/commit/c1d196f7805b1754149165cdcafdf3775695f209) libghostty: add trailing slash for Rust docs base rewrite ([@trag1c](https://github.com/trag1c))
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
- [`498244d`](https://github.com/ghostty-org/ghostty/commit/498244d9464b2a51ca53c0e17c0b114f78216c00) Update VOUCHED list ([#15577](https://github.com/ghostty-org/ghostty/issues/15577)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15575#discussioncomment-20293826)
  from @jcollie.
  
  Vouch: @Conan-Kudo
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
- [`d515910`](https://github.com/ghostty-org/ghostty/commit/d515910eef6e17209761d549d928d450f1e587f7) libghostty-vt v1.1.0 ([@mitchellh](https://github.com/mitchellh))
- [`58deb5f`](https://github.com/ghostty-org/ghostty/commit/58deb5fb92503433c9da25047f9e7932b0ef1a2c) fix typos in libghostty-vt 1.1 release notes ([@mitchellh](https://github.com/mitchellh))
- [`90c6085`](https://github.com/ghostty-org/ghostty/commit/90c60853de95b1131cb560f443e429b22950bf1f) prep for libghostty dev branch ([@mitchellh](https://github.com/mitchellh))
- [`01bbaa8`](https://github.com/ghostty-org/ghostty/commit/01bbaa8381de2f97a8f98a269ad3d384eae98e12) deps: Update iTerm2 color schemes ([@mitchellh](https://github.com/mitchellh))
- [`a5ed303`](https://github.com/ghostty-org/ghostty/commit/a5ed303d0a067e11b839b9d63dc7e4dfe5123faf) Update iTerm2 colorschemes ([#15592](https://github.com/ghostty-org/ghostty/issues/15592)) ([@jcollie](https://github.com/jcollie))
  ```text
  Upstream release:
  https://github.com/mbadolato/iTerm2-Color-Schemes/releases/tag/release-20261207-150629-efd3818
  ```
- [`3ffe84d`](https://github.com/ghostty-org/ghostty/commit/3ffe84dc137d70eb7dce7d5a22ed7a5e85f2e480) Update VOUCHED list ([#15595](https://github.com/ghostty-org/ghostty/issues/15595)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15594#discussioncomment-20378308)
  from @jcollie.
  
  Vouch: @jackfreem
  ```
- [`ebb2320`](https://github.com/ghostty-org/ghostty/commit/ebb232093749521599599e4f9455b6cad84d7ac8) Update VOUCHED list ([#15599](https://github.com/ghostty-org/ghostty/issues/15599)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15598#discussioncomment-20393403)
  from @jcollie.
  
  Vouch: @JackDalberg
  ```
- [`96286c2`](https://github.com/ghostty-org/ghostty/commit/96286c28786e0c75235ceac535c1f187b55cf8e2) datastruct: remove compat/thread and use std.Io.Condition.waitTimeout ([@JackDalberg](https://github.com/JackDalberg))
- [`c390e71`](https://github.com/ghostty-org/ghostty/commit/c390e717dcda5a6ea85895c5bb3de9b768de85f2) datastruct: remove compat/thread and use std.Io.Condition.waitTimeout ([#15600](https://github.com/ghostty-org/ghostty/issues/15600)) ([@jcollie](https://github.com/jcollie))
  ```text
  src/lib/compat/thread.zig was marked with a FIXME to remove when zig
  0.17 landed. Since minimum_zig_version = "0.17", we can now use
  std.Io.Condition.waitTimeout (which thread.zig was originally copied
  from) instead of the compatible version.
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
- [`75581f7`](https://github.com/ghostty-org/ghostty/commit/75581f7a83e2b852362215a8d4d5ada417cd3c1e) Update VOUCHED list ([#15609](https://github.com/ghostty-org/ghostty/issues/15609)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15607#discussioncomment-20421139)
  from @bo2themax.
  
  Vouch: @SleepyChaos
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
- [`6f8ac8a`](https://github.com/ghostty-org/ghostty/commit/6f8ac8af1aa3eae3a4f97a46c2817161d74cf3a3) Update VOUCHED list ([#15625](https://github.com/ghostty-org/ghostty/issues/15625)) ([@ghostty-vouch[bot]](https://github.com/apps/ghostty-vouch))
  ```text
  Triggered by [discussion
  comment](https://github.com/ghostty-org/ghostty/discussions/15624#discussioncomment-20489244)
  from @jcollie.
  
  Vouch: @janhejzl
  ```
- [`873bf60`](https://github.com/ghostty-org/ghostty/commit/873bf603adc1fa37e619a3e4dfdb73203a6c07d7) cli: report errors from compatibility handlers ([@jparise](https://github.com/jparise))
  ```text
  A renamed setting with an invalid value was reported as an unknown
  field because the handler discarded the replacement parser's error.
  Let handlers return value errors for diagnostics, and propagate
  allocation failures without retrying the parse.
  ```
- [`039bf5c`](https://github.com/ghostty-org/ghostty/commit/039bf5cdcb266881820a25e1088c5a5e91a4477d) cli: report errors from compatibility handlers ([#15626](https://github.com/ghostty-org/ghostty/issues/15626)) ([@jcollie](https://github.com/jcollie))
  ```text
  A renamed setting with an invalid value was reported as an unknown field
  because the handler discarded the replacement parser's error. Let
  handlers return value errors for diagnostics, and propagate allocation
  failures without retrying the parse.
  ```

