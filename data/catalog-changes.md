# Latest catalog changes

12 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## alphadl/mesh-repair-mcp

[Previous source](https://github.com/alphadl/mesh-repair-mcp/tree/9530c5af0b2f24dd942c4d3a7c3e56a45171a0c0/) · [Current source](https://github.com/alphadl/mesh-repair-mcp/tree/f2cb7b989d5a1e7d8203b2e3563180567d54d98b/) · [Upstream code diff](https://github.com/alphadl/mesh-repair-mcp/compare/9530c5af0b2f24dd942c4d3a7c3e56a45171a0c0...f2cb7b989d5a1e7d8203b2e3563180567d54d98b)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 9530c5af0b2f24dd942c4d3a7c3e56a45171a0c0 | f2cb7b989d5a1e7d8203b2e3563180567d54d98b |
| Selected tag | v0.7.1 | v0.8.1 |

## asklokesh/loki-mode

[Previous source](https://github.com/asklokesh/loki-mode/tree/ee215f97e7d8e684509662ed315cfa5bd1bbe77b/) · [Current source](https://github.com/asklokesh/loki-mode/tree/771006e769c8a835ff9e5a5cefc4d5da247cb51f/) · [Upstream code diff](https://github.com/asklokesh/loki-mode/compare/ee215f97e7d8e684509662ed315cfa5bd1bbe77b...771006e769c8a835ff9e5a5cefc4d5da247cb51f)

| Changed | Before | After |
| --- | --- | --- |
| Scan error | No action.yml or action.yaml at asklokesh/loki-mode@ee215f97e7d8e684509662ed315cfa5bd1bbe77b | No action.yml or action.yaml at asklokesh/loki-mode@771006e769c8a835ff9e5a5cefc4d5da247cb51f |
| Selected SHA | ee215f97e7d8e684509662ed315cfa5bd1bbe77b | 771006e769c8a835ff9e5a5cefc4d5da247cb51f |
| Selected tag | v13.85.6 | v13.98.0 |

## brunnojob/cifuse

[Previous source](https://github.com/brunnojob/cifuse) · [Current source](https://github.com/brunnojob/cifuse/tree/6a38b949f2607b472327631c15b685dff4a6b7e3/)

| Changed | Before | After |
| --- | --- | --- |
| Findings | \[\] | \[\[&quot;unpinned-uses&quot;, &quot;error&quot;, &quot;unpinned action reference&quot;\]\] |
| Input: baseline | null | {&quot;description&quot;: &quot;Optional previous CIFuse JSON report path&quot;, &quot;required&quot;: false} |
| Input: comment | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Update a report comment on the current PR (requires pull-requests write)&quot;} |
| Input: commit | null | {&quot;description&quot;: &quot;Exact source checkout SHA for links&quot;, &quot;required&quot;: false} |
| Input: fail-on | null | {&quot;description&quot;: &quot;Optional findings or new threshold (new requires baseline)&quot;, &quot;required&quot;: false} |
| Input: github-run | null | {&quot;description&quot;: &quot;owner/repo/run-id to download failed logs instead of local log&quot;, &quot;required&quot;: false} |
| Input: lang | null | {&quot;default&quot;: &quot;en&quot;, &quot;description&quot;: &quot;Report language (en or pt-BR)&quot;} |
| Input: log | null | {&quot;description&quot;: &quot;Path to an existing local text log file&quot;, &quot;required&quot;: false} |
| Input: output | null | {&quot;default&quot;: &quot;cifuse-report.json&quot;, &quot;description&quot;: &quot;JSON report output path for artifacts and future baseline comparison&quot;} |
| Input: repo | null | {&quot;description&quot;: &quot;Optional trusted source checkout path for code and config analysis&quot;, &quot;required&quot;: false} |
| Input: repository | null | {&quot;description&quot;: &quot;owner/repo for source links&quot;, &quot;required&quot;: false} |
| Input: token | null | {&quot;description&quot;: &quot;Token for optional log download or PR comment&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;groups&quot;, &quot;new&quot;, &quot;report&quot;, &quot;resolved&quot;, &quot;signals&quot;\] |
| Runtime | null | composite |
| Security | unknown | blocked |
| Selected SHA | null | 6a38b949f2607b472327631c15b685dff4a6b7e3 |
| Selected tag | null | v0.2.1 |

## brunnojob/patchscope

[Previous source](https://github.com/brunnojob/patchscope) · [Current source](https://github.com/brunnojob/patchscope/tree/89a48ac4b9ebd7c38087ad4a1451da71eb63e34f/)

| Changed | Before | After |
| --- | --- | --- |
| Input: comment | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Create or update the PatchScope PR comment in GitHub PR mode&quot;} |
| Input: config-file | null | {&quot;description&quot;: &quot;Optional JSON configuration path for explicit diff-file mode&quot;, &quot;required&quot;: false} |
| Input: diff-file | null | {&quot;description&quot;: &quot;Path to an existing unified diff file. Omit to review the current pull\_request\_target event.&quot;, &quot;required&quot;: false} |
| Input: fail-on | null | {&quot;description&quot;: &quot;Fail when active findings reach high or critical&quot;, &quot;required&quot;: false} |
| Input: github-token | null | {&quot;description&quot;: &quot;GitHub workflow token for PR mode&quot;, &quot;required&quot;: false} |
| Input: summary | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Append the Markdown review to the GitHub Actions job summary&quot;} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;critical-count&quot;, &quot;high-count&quot;, &quot;report-json&quot;, &quot;report-markdown&quot;, &quot;report-sarif&quot;, &quot;suppressed-count&quot;\] |
| Runtime | null | composite |
| Security | unknown | clean |
| Selected SHA | null | 89a48ac4b9ebd7c38087ad4a1451da71eb63e34f |
| Selected tag | null | v2.2.0 |

## brunnojob/stackatlas

[Previous source](https://github.com/brunnojob/stackatlas) · [Current source](https://github.com/brunnojob/stackatlas/tree/2195fffd766474b7450f44a1b81ace982cb25578/)

| Changed | Before | After |
| --- | --- | --- |
| Input: warn-days | null | {&quot;default&quot;: &quot;30&quot;, &quot;description&quot;: &quot;Days before expiration to flag a domain.&quot;} |
| Input: workspace | null | {&quot;default&quot;: &quot;stackatlas-workspace.json&quot;, &quot;description&quot;: &quot;Path to a StackAtlas version 1 workspace JSON export.&quot;} |
| Observed stability | null | observed |
| Outputs | null | \[\] |
| Runtime | null | composite |
| Security | unknown | clean |
| Selected SHA | null | 2195fffd766474b7450f44a1b81ace982cb25578 |
| Selected tag | null | v0.6.0 |

## Added: crazy-max/ghaction-import-gpg

[Source](https://github.com/crazy-max/ghaction-import-gpg) — GitHub Action to easily import a GPG key

New entries still require observed stability and fresh scan evidence before usage.

## Added: crazy-max/ghaction-upx

[Source](https://github.com/crazy-max/ghaction-upx) — GitHub Action for UPX, the Ultimate Packer for eXecutables

New entries still require observed stability and fresh scan evidence before usage.

## localixai/localix-cli

[Previous source](https://github.com/localixai/localix-cli/tree/af66859e3e5505bde36bf3a8f2938347a10b1b7f/) · [Current source](https://github.com/localixai/localix-cli/tree/2b8fc3c69b715e3befd3cb526b3a8e091330636b/) · [Upstream code diff](https://github.com/localixai/localix-cli/compare/af66859e3e5505bde36bf3a8f2938347a10b1b7f...2b8fc3c69b715e3befd3cb526b3a8e091330636b)

| Changed | Before | After |
| --- | --- | --- |
| Input: args | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;More llx exec arguments (--no-advice), split on blanks and lines; quotes are not read, so a rule goes in allow or deny. They come from the workflow, so they are trusted.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;More llx exec arguments (--verbose), split on blanks and lines; quotes are not read, so a rule goes in allow or deny. They come from the workflow, so they are trusted.&quot;, &quot;required&quot;: false} |
| Input: reasoning | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;How much the model reasons: auto (the decision model&#x27;s pick, the default), or off to ultra, as far as the model takes it. Sets LLX\_REASONING.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;How much the model reasons: off to ultra, as far as the model takes it; unset, the model&#x27;s own level. Sets LLX\_REASONING.&quot;, &quot;required&quot;: false} |
| Selected SHA | af66859e3e5505bde36bf3a8f2938347a10b1b7f | 2b8fc3c69b715e3befd3cb526b3a8e091330636b |
| Selected tag | v0.15.0 | v0.17.0 |

## ruzickap/action-my-broken-link-checker

[Previous source](https://github.com/ruzickap/action-my-broken-link-checker/tree/3b36260d7a29872f763d2774e460f1d2cd79c5f3/) · [Current source](https://github.com/ruzickap/action-my-broken-link-checker/tree/900d125c9e235c5c70a97ba61ae05d23e4fd3a9d/) · [Upstream code diff](https://github.com/ruzickap/action-my-broken-link-checker/compare/3b36260d7a29872f763d2774e460f1d2cd79c5f3...900d125c9e235c5c70a97ba61ae05d23e4fd3a9d)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 3b36260d7a29872f763d2774e460f1d2cd79c5f3 | 900d125c9e235c5c70a97ba61ae05d23e4fd3a9d |
| Selected tag | v3.1.4 | v3.1.5 |

## suzuki-shunsuke/tfaction

[Previous source](https://github.com/suzuki-shunsuke/tfaction/tree/81c3735929f035f43afc9b8006183e9f5187aaad/) · [Current source](https://github.com/suzuki-shunsuke/tfaction/tree/a6196ea0add9fdc48bbebb5cb11537da5afcd94d/) · [Upstream code diff](https://github.com/suzuki-shunsuke/tfaction/compare/81c3735929f035f43afc9b8006183e9f5187aaad...a6196ea0add9fdc48bbebb5cb11537da5afcd94d)

| Changed | Before | After |
| --- | --- | --- |
| Input: csm\_actions\_server\_repository | null | {&quot;description&quot;: &quot;The server repository of Securefix Action.\\nIf set, the provider allowlist lock file is committed via Securefix Action.\\n&quot;, &quot;required&quot;: false} |
| Input: github\_token\_for\_provider\_allowlist | null | {&quot;description&quot;: &quot;GitHub Access Token to read the provider allowlist lock file of provider\_allowlist.\\ncontents:read on the repository of the provider allowlist lock file is required.\\nWhen unset, github\_token is used.\\n&quot;, &quot;required&quot;: false} |
| Input: provider\_allowlist\_file | null | {&quot;description&quot;: &quot;The path to the provider allowlist file from the git root directory.\\nThe default value is tf-provider-allowlist.yaml.\\n&quot;, &quot;required&quot;: false} |
| Input: provider\_allowlist\_lock\_file | null | {&quot;description&quot;: &quot;The path to the provider allowlist lock file from the git root directory.\\nThe default value is tf-provider-allowlist-lock.yaml.\\n&quot;, &quot;required&quot;: false} |
| Input: provider\_allowlist\_terraform\_command | null | {&quot;description&quot;: &quot;The command to get the hashes of providers. terraform or tofu.\\nThe default value is terraform.\\n&quot;, &quot;required&quot;: false} |
| Selected SHA | 81c3735929f035f43afc9b8006183e9f5187aaad | a6196ea0add9fdc48bbebb5cb11537da5afcd94d |
| Selected tag | v2.4.0 | v2.5.0 |

## taiki-e/install-action

[Previous source](https://github.com/taiki-e/install-action/tree/f3a5dec8ce3745cc672898b7480dc5425573cb87/) · [Current source](https://github.com/taiki-e/install-action/tree/22bcfa50df7492e061fabef284e558f934ac863e/) · [Upstream code diff](https://github.com/taiki-e/install-action/compare/f3a5dec8ce3745cc672898b7480dc5425573cb87...22bcfa50df7492e061fabef284e558f934ac863e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | f3a5dec8ce3745cc672898b7480dc5425573cb87 | 22bcfa50df7492e061fabef284e558f934ac863e |
| Selected tag | v2.91.8 | v2.91.9 |

## taiki-e/upload-rust-binary-action

[Previous source](https://github.com/taiki-e/upload-rust-binary-action/tree/f0d45ae91ee7b8ee928de7a9d04d893a08bcbec6/) · [Current source](https://github.com/taiki-e/upload-rust-binary-action/tree/9c415d4c67bf4e6c1b9887d871740f1a1414200d/) · [Upstream code diff](https://github.com/taiki-e/upload-rust-binary-action/compare/f0d45ae91ee7b8ee928de7a9d04d893a08bcbec6...9c415d4c67bf4e6c1b9887d871740f1a1414200d)

| Changed | Before | After |
| --- | --- | --- |
| Input: asset | {&quot;description&quot;: &quot;Additional files to be uploaded separately (whitespace or comma separated list). Note that glob pattern is not supported yet.\\n&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Additional files to be uploaded separately (whitespace or comma separated list).\\nNote that glob pattern is not supported yet.\\n&quot;, &quot;required&quot;: false} |
| Input: bin | {&quot;description&quot;: &quot;Binary names (non-extension portion of filename) to build and upload (whitespace or comma separated list). Note that glob pattern is not supported yet.\\n&quot;, &quot;required&quot;: true} | {&quot;description&quot;: &quot;Binary names (non-extension portion of filename) to build and upload (whitespace or comma separated list).\\nNote that glob pattern is not supported yet.\\n&quot;, &quot;required&quot;: true} |
| Input: build\_tool | {&quot;description&quot;: &quot;Alias for &#x27;build-tool&#x27;&quot;, &quot;required&quot;: false} | {&quot;deprecationMessage&quot;: &quot;Use &#x27;build-tool&#x27; instead.&quot;, &quot;description&quot;: &quot;Alias for &#x27;build-tool&#x27;&quot;, &quot;required&quot;: false} |
| Input: checksum | {&quot;description&quot;: &quot;Algorithms to be used for checksum (sha256, sha512, b2, sha1, or md5) (whitespace or comma separated list)\\nNote: b2 is not available by default on macOS, install \`b2sum\` to use it. sha1 and md5 are insecure and strongly discouraged.\\n&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Algorithms to be used for checksum (sha256, sha512, b2, sha1, or md5) (whitespace or comma separated list)\\n\\nNote: b2 is not available by default on macOS, install \`b2sum\` to use it.\\nsha1 and md5 are insecure and strongly discouraged.\\n&quot;, &quot;required&quot;: false} |
| Input: codesign\_options | {&quot;description&quot;: &quot;Alias for &#x27;codesign-options&#x27;&quot;, &quot;required&quot;: false} | {&quot;deprecationMessage&quot;: &quot;Use &#x27;codesign-options&#x27; instead.&quot;, &quot;description&quot;: &quot;Alias for &#x27;codesign-options&#x27;&quot;, &quot;required&quot;: false} |
| Input: codesign\_prefix | {&quot;description&quot;: &quot;Alias for &#x27;codesign-prefix&#x27;&quot;, &quot;required&quot;: false} | {&quot;deprecationMessage&quot;: &quot;Use &#x27;codesign-prefix&#x27; instead.&quot;, &quot;description&quot;: &quot;Alias for &#x27;codesign-prefix&#x27;&quot;, &quot;required&quot;: false} |
| Input: dry-run | {&quot;description&quot;: &quot;Build and compress binaries, but do not upload them.\\nNote that some errors are downgraded to warnings in this mode.\\n&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Build and compress binaries, but do not upload them.\\n\\nNote that some errors are downgraded to warnings in this mode.\\n&quot;, &quot;required&quot;: false} |
| Input: dry\_run | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Alias for &#x27;dry-run&#x27;&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;false&quot;, &quot;deprecationMessage&quot;: &quot;Use &#x27;dry-run&#x27; instead.&quot;, &quot;description&quot;: &quot;Alias for &#x27;dry-run&#x27;&quot;, &quot;required&quot;: false} |
| Input: include | {&quot;description&quot;: &quot;Additional files to be included to the archive (whitespace or comma separated list). Note that glob pattern is not supported yet.\\n&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Additional files to be included to the archive (whitespace or comma separated list).\\nNote that glob pattern is not supported yet.\\n&quot;, &quot;required&quot;: false} |
| Input: leading\_dir | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Alias for &#x27;leading-dir&#x27;&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;false&quot;, &quot;deprecationMessage&quot;: &quot;Use &#x27;leading-dir&#x27; instead.&quot;, &quot;description&quot;: &quot;Alias for &#x27;leading-dir&#x27;&quot;, &quot;required&quot;: false} |
| Input: manifest\_path | {&quot;description&quot;: &quot;Alias for &#x27;manifest-path&#x27;&quot;, &quot;required&quot;: false} | {&quot;deprecationMessage&quot;: &quot;Use &#x27;manifest-path&#x27; instead.&quot;, &quot;description&quot;: &quot;Alias for &#x27;manifest-path&#x27;&quot;, &quot;required&quot;: false} |
| Input: no\_default\_features | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Alias for &#x27;no-default-features&#x27;&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;false&quot;, &quot;deprecationMessage&quot;: &quot;Use &#x27;no-default-features&#x27; instead.&quot;, &quot;description&quot;: &quot;Alias for &#x27;no-default-features&#x27;&quot;, &quot;required&quot;: false} |
| Input: ref | {&quot;description&quot;: &quot;Fully-formed tag ref for this release.\\nIf not set this option, the GITHUB\_REF environment variable (automatically set by GitHub Actions) will be used.\\n&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Fully-formed tag ref for this release.\\n\\nIf not set this option, the GITHUB\_REF environment variable (automatically set by GitHub Actions) will be used.\\n&quot;, &quot;required&quot;: false} |
| Input: token | {&quot;description&quot;: &quot;GitHub token for uploading assets to GitHub Releases.\\nIf not set this option, the GITHUB\_TOKEN environment variable will be used. If not set both this option and the GITHUB\_TOKEN environment variable, github.token will be used.\\n&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;GitHub token for uploading assets to GitHub Releases.\\n\\nIf not set this option, the GITHUB\_TOKEN environment variable will be used.\\nIf not set both this option and the GITHUB\_TOKEN environment variable, github.token will be used.\\n&quot;, &quot;required&quot;: false} |
| Selected SHA | f0d45ae91ee7b8ee928de7a9d04d893a08bcbec6 | 9c415d4c67bf4e6c1b9887d871740f1a1414200d |
| Selected tag | v1.30.2 | v1.31.0 |
