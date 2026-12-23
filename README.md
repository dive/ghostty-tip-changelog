> [!TIP]
> **Subscribe to Releases:** In GitHub, use `Watch -> Custom -> Releases` for this repository
> to get a daily notification with the previous day's Ghostty tip changes.

> [!NOTE]
> This changelog summarizes [Ghostty tip](https://tip.ghostty.org/) nightly builds.
> It is auto-updated every 3 hours by GitHub Actions and shows a rolling 7-day window by default.
>
> Entries are grouped by UTC day and combine commits across all successful runs for each day.
>
> Last updated: December 23, 2026 at 18:35 UTC.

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
Summary: 5 runs • 10 commits • 6 authors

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

