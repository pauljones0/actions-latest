# Latest catalog changes

25 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## actions-hub/kubectl

[Previous source](https://github.com/actions-hub/kubectl/tree/334e438e9218217a10cfaf234269ec37991c362d/) · [Current source](https://github.com/actions-hub/kubectl/tree/e67360e0950859617686efd9b489ab2f08557d5c/) · [Upstream code diff](https://github.com/actions-hub/kubectl/compare/334e438e9218217a10cfaf234269ec37991c362d...e67360e0950859617686efd9b489ab2f08557d5c)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 334e438e9218217a10cfaf234269ec37991c362d | e67360e0950859617686efd9b489ab2f08557d5c |
| Selected tag | v1.37.4 | v1.38.0 |

## anzy-renlab-ai/pronounce

[Previous source](https://github.com/anzy-renlab-ai/pronounce/tree/2a111405953b84641b37f86b84d19a47ea1d3484/) · [Current source](https://github.com/anzy-renlab-ai/pronounce/tree/1bfd2a832f04eab963d4572b4718747efe9523de/) · [Upstream code diff](https://github.com/anzy-renlab-ai/pronounce/compare/2a111405953b84641b37f86b84d19a47ea1d3484...1bfd2a832f04eab963d4572b4718747efe9523de)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 2a111405953b84641b37f86b84d19a47ea1d3484 | 1bfd2a832f04eab963d4572b4718747efe9523de |
| Selected tag | v2.51.1 | v2.52.0 |

## aws-actions/aws-cloudformation-github-deploy

[Previous source](https://github.com/aws-actions/aws-cloudformation-github-deploy/tree/e40de524156c37ca61b7bad194756c01452188fc/) · [Current source](https://github.com/aws-actions/aws-cloudformation-github-deploy/tree/1d685da2b68ca2573123a1dbdf23755b7d6fc9a4/) · [Upstream code diff](https://github.com/aws-actions/aws-cloudformation-github-deploy/compare/e40de524156c37ca61b7bad194756c01452188fc...1d685da2b68ca2573123a1dbdf23755b7d6fc9a4)

| Changed | Before | After |
| --- | --- | --- |
| Input: no-wait | null | {&quot;default&quot;: false, &quot;description&quot;: &quot;Return as soon as CloudFormation accepts the change set execution (or, in &#x27;delete&#x27; mode, the deletion) instead of waiting for the stack operation to finish (default: false). Failures after that point are not reported by this step. Stack outputs and event streaming are skipped. Cannot be combined with &#x27;no-execute-changeset&#x27;, mode &#x27;create-only&#x27; or &#x27;stack-policy&#x27;&quot;, &quot;required&quot;: false} |
| Input: parameter-overrides | {&quot;description&quot;: &quot;The parameters to override in the stack inputs. You can pass a comma-delimited list or a file URL. Comma-delimited list has each entry formatted as &lt;ParameterName&gt;=&lt;ParameterValue&gt; or &lt;ParameterName&gt;=\\&quot;&lt;ParameterValue&gt;,&lt;ParameterValue&gt;\\&quot;. A JSON file can be a local file with a \\&quot;file://\\&quot; prefix or remote URL. The file should look like: \[ { \\&quot;ParameterKey\\&quot;: \\&quot;KeyPairName\\&quot;, \\&quot;ParameterValue\\&quot;: \\&quot;MyKey\\&quot; }\]&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;The parameters to override in the stack inputs. You can pass a YAML map (one \\&quot;&lt;ParameterName&gt;: &lt;ParameterValue&gt;\\&quot; per line; a list value is joined with commas), a comma-delimited list or a file URL. Comma-delimited list has each entry formatted as &lt;ParameterName&gt;=&lt;ParameterValue&gt; or &lt;ParameterName&gt;=\\&quot;&lt;ParameterValue&gt;,&lt;ParameterValue&gt;\\&quot;. A JSON file can be a local file with a \\&quot;file://\\&quot; prefix or remote URL. The file should look like: \[ { \\&quot;ParameterKey\\&quot;: \\&quot;KeyPairName\\&quot;, \\&quot;ParameterValue\\&quot;: \\&quot;MyKey\\&quot; }\]&quot;, &quot;required&quot;: false} |
| Input: tags | {&quot;description&quot;: &quot;Key-value pairs to associate with this stack. This input should be JSON-formatted, for example \[ { \\&quot;Key\\&quot;: \\&quot;string\\&quot;, \\&quot;Value\\&quot;: \\&quot;string\\&quot; } \]&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Key-value pairs to associate with this stack. Accepts a YAML map (\\&quot;Owner: team\\&quot;, one per line), or a YAML or JSON list, for example \[ { \\&quot;Key\\&quot;: \\&quot;string\\&quot;, \\&quot;Value\\&quot;: \\&quot;string\\&quot; } \]&quot;, &quot;required&quot;: false} |
| Input: use-previous-parameter-values | null | {&quot;default&quot;: false, &quot;description&quot;: &quot;When updating an existing stack, keep the current value of every template parameter that is not set in &#x27;parameter-overrides&#x27;, instead of resetting it to the template default (default: false). Ignored when the stack is created. Requires cloudformation:GetTemplateSummary unless &#x27;use-previous-template&#x27; is true&quot;, &quot;required&quot;: false} |
| Selected SHA | e40de524156c37ca61b7bad194756c01452188fc | 1d685da2b68ca2573123a1dbdf23755b7d6fc9a4 |
| Selected tag | v2.4.0 | v2.5.0 |

## bluefireteam/melos-action

[Previous source](https://github.com/bluefireteam/melos-action/tree/b79b63bcd183f823740a7976cbdb4b0fc95a0eb8/) · [Current source](https://github.com/bluefireteam/melos-action/tree/97234e288bb35920b8bf031e34f3abd345634ec2/) · [Upstream code diff](https://github.com/bluefireteam/melos-action/compare/b79b63bcd183f823740a7976cbdb4b0fc95a0eb8...97234e288bb35920b8bf031e34f3abd345634ec2)

| Changed | Before | After |
| --- | --- | --- |
| Input: pr-body | {&quot;default&quot;: &quot;Prepared all packages to be released to pub.dev&quot;, &quot;description&quot;: &quot;The body to use for the PR created when \`create-pr\` is true (default: \\&quot;Prepared all packages to be released to pub.dev\\&quot;)&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;The body to use for the PR created when \`create-pr\` is true (default: a table with the previous and new version of each updated package)&quot;, &quot;required&quot;: false} |
| Selected SHA | b79b63bcd183f823740a7976cbdb4b0fc95a0eb8 | 97234e288bb35920b8bf031e34f3abd345634ec2 |
| Selected tag | v3.10.0 | v3.11.1 |

## carlosperate/arm-none-eabi-gcc-action

[Previous source](https://github.com/carlosperate/arm-none-eabi-gcc-action) · [Current source](https://github.com/carlosperate/arm-none-eabi-gcc-action/tree/510830b176bac0a840d261f863842d4bd5b79689/)

| Changed | Before | After |
| --- | --- | --- |
| Input: path-env-var | null | {&quot;description&quot;: &quot;Name for an environmental variable to be created with the toolchain path.&quot;, &quot;required&quot;: false} |
| Input: release | null | {&quot;default&quot;: &quot;latest&quot;, &quot;description&quot;: &quot;GNU Embedded Toolchain for Arm release name (e.g. \\&quot;10.3-2021.07\\&quot;).&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;path&quot;\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | 510830b176bac0a840d261f863842d4bd5b79689 |
| Selected tag | null | v1.15.0 |

## duriantaco/skylos

[Previous source](https://github.com/duriantaco/skylos/tree/d48fe58a6b16d4428a603bf1713fa017c7b6141a/) · [Current source](https://github.com/duriantaco/skylos/tree/6ba2625ae255ebbde3a8618331f50314ea54412e/) · [Upstream code diff](https://github.com/duriantaco/skylos/compare/d48fe58a6b16d4428a603bf1713fa017c7b6141a...6ba2625ae255ebbde3a8618331f50314ea54412e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | d48fe58a6b16d4428a603bf1713fa017c7b6141a | 6ba2625ae255ebbde3a8618331f50314ea54412e |
| Selected tag | v5.12.1 | v5.12.2 |

## evansims/coverlint

[Previous source](https://github.com/evansims/coverlint/tree/5c879b695aa3d4f212b4ea887678436596c90e89/) · [Current source](https://github.com/evansims/coverlint/tree/a23819e6fa6cee2a158a24779037060c70f2cbc0/) · [Upstream code diff](https://github.com/evansims/coverlint/compare/5c879b695aa3d4f212b4ea887678436596c90e89...a23819e6fa6cee2a158a24779037060c70f2cbc0)

| Changed | Before | After |
| --- | --- | --- |
| Input: baseline | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;JSON string of previous baseline data for delta comparison&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;JSON string of previous baseline data, compared instead of the stored baseline&quot;, &quot;required&quot;: false} |
| Input: baseline-branch | null | {&quot;default&quot;: &quot;coverlint&quot;, &quot;description&quot;: &quot;Branch to load coverage-baseline.json from when min-delta is set and baseline is empty. Matches the publish action&#x27;s branch input.&quot;, &quot;required&quot;: false} |
| Input: min-delta | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Minimum allowed score change (can be negative to allow drops, e.g. -2.0)&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Minimum allowed score change against the stored baseline, or the baseline input (can be negative to allow drops, e.g. -2.0). Skipped with a warning when no baseline can be loaded.&quot;, &quot;required&quot;: false} |
| Input: token | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Token used to fetch the pull request diff when min-patch is set or record is true. Needs contents: read, and pull-requests: read when the head commit is checked out.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Token used to fetch the pull request diff when min-patch is set or record is true, and the stored baseline when min-delta is set and baseline is empty. Needs contents: read, and pull-requests: read when the head commit is checked out.&quot;, &quot;required&quot;: false} |
| Selected SHA | 5c879b695aa3d4f212b4ea887678436596c90e89 | a23819e6fa6cee2a158a24779037060c70f2cbc0 |
| Selected tag | v1.6.0 | v1.8.0 |

## githubnext/projections

[Previous source](https://github.com/githubnext/projections/tree/c0d19fff983fc14f23d59643c0fb99c5ca608dd9/) · [Current source](https://github.com/githubnext/projections/tree/49be220bab785d5b307a2821fca45f578fd2c402/) · [Upstream code diff](https://github.com/githubnext/projections/compare/c0d19fff983fc14f23d59643c0fb99c5ca608dd9...49be220bab785d5b307a2821fca45f578fd2c402)

| Changed | Before | After |
| --- | --- | --- |
| Input: cli-path | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Path of a Projections CLI an earlier step installed, to use instead of installing one: on GitHub Enterprise Server that syncs actions with actions-sync (which copies no release assets), or a runner that can&#x27;t reach github.com&#x27;s release assets or Sigstore. The Action neither downloads nor verifies it, and says so in the log, so verify it in that step (gh attestation verify --bundle with the release&#x27;s &lt;asset&gt;.sigstore.json). Empty installs a verified release.&quot;} |
| Input: cli-repository | {&quot;default&quot;: &quot;githubnext/projections&quot;, &quot;description&quot;: &quot;Repository whose releases publish the CLI&quot;} | null |
| Input: comment | {&quot;default&quot;: &quot;false&quot;, &quot;deprecationMessage&quot;: &quot;Use githubnext/projections/.github/workflows/pull-request.yml@v0 on workflow\_run, or the comment command githubnext/projections/comment@v0 (docs/setup/ci.md#pull-request-comments).&quot;, &quot;description&quot;: &quot;Deprecated: the pull request workflow&#x27;s comment command replaces it, with what the pull request changes. Until it is removed, also posts the summary as one pull request comment, updated on each run (needs pull-requests write).&quot;} | null |
| Input: hosted-url | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Origin of a hosted view of the uploaded artifact, such as https://projections.example, to link from the summary and the comment. Empty links none.&quot;} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Origin of a hosted view of the uploaded artifact, such as https://projections.example, to link from the summary. Empty links none.&quot;} |
| Input: max-width | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;The most each snapshot&#x27;s width is, in CSS pixels; wider content is scaled down to fit. Empty hugs the content, up to the CLI&#x27;s limit of 4000. The CLI checks the range.&quot;} |
| Input: snapshots-branch | {&quot;default&quot;: &quot;&quot;, &quot;deprecationMessage&quot;: &quot;Use the branch input of githubnext/projections/publish@v0 (docs/setup/ci.md#publishing-snapshots).&quot;, &quot;description&quot;: &quot;Deprecated: publish&#x27;s branch replaces it. Until it is removed, on pull requests from this repository, commits the snapshots to this dedicated branch under pull/&lt;number&gt;/. Needs contents: write.&quot;} | null |
| Input: snapshots-commit | {&quot;default&quot;: &quot;false&quot;, &quot;deprecationMessage&quot;: &quot;Use githubnext/projections/publish@v0 in a job of its own with contents: write (docs/setup/ci.md#publishing-snapshots).&quot;, &quot;description&quot;: &quot;Deprecated: commit snapshots with githubnext/projections/publish@v0 in a job of its own instead. Until it is removed, on pushes to the default branch, commits the snapshots to snapshots-path. Needs contents: write.&quot;} | null |
| Input: snapshots-commit-message | {&quot;default&quot;: &quot;Update Projections snapshots&quot;, &quot;deprecationMessage&quot;: &quot;Use the message input of githubnext/projections/publish@v0 (docs/setup/ci.md#publishing-snapshots).&quot;, &quot;description&quot;: &quot;Deprecated, with snapshots-commit; publish&#x27;s message replaces it. Commit message for snapshots-commit.&quot;} | null |
| Input: snapshots-path | {&quot;default&quot;: &quot;.github/projections/snapshots&quot;, &quot;deprecationMessage&quot;: &quot;Use the path input of githubnext/projections/publish@v0 (docs/setup/ci.md#publishing-snapshots).&quot;, &quot;description&quot;: &quot;Deprecated, with snapshots-commit; publish&#x27;s path replaces it. Repository directory for committed snapshots.&quot;} | null |
| Input: token | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Token for downloading and verifying the CLI release and for the comment&quot;} | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Token for the SARIF upload, on the job&#x27;s own host. Installing the CLI uses no token on any host: the public release and its attestation bundle are downloaded from github.com and verified without one.&quot;} |
| Input: version | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;CLI release to install: a release tag such as v0.1.0, a major version such as v0 (its newest stable release), or latest. Defaults to the action&#x27;s own version tag (for @v0, v0&#x27;s newest stable release), else latest.&quot;} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;CLI release to install: a release tag such as v0.7.0, a major version such as v0 (only from an Action at that tag, where it&#x27;s the Action&#x27;s own release), or latest. Defaults to the Action&#x27;s own version tag (for @v0, the release v0 points to), else latest. latest trusts github.com&#x27;s releases/latest redirect to choose the release, never older than the Action&#x27;s own; pin an exact tag where a rollback to an older signed release matters.&quot;} |
| Outputs | \[&quot;artifact-id&quot;, &quot;attestation-url&quot;, &quot;cli-path&quot;, &quot;cli-version&quot;, &quot;directory&quot;, &quot;failed&quot;, &quot;manifest&quot;, &quot;not-produced&quot;, &quot;projections&quot;, &quot;snapshots-artifact-id&quot;, &quot;snapshots-commit&quot;, &quot;snapshots-directory&quot;, &quot;verification-failed&quot;\] | \[&quot;artifact-id&quot;, &quot;attestation-url&quot;, &quot;cli-path&quot;, &quot;cli-version&quot;, &quot;directory&quot;, &quot;failed&quot;, &quot;manifest&quot;, &quot;not-produced&quot;, &quot;projections&quot;, &quot;snapshots-artifact-id&quot;, &quot;snapshots-directory&quot;, &quot;verification-failed&quot;\] |
| Selected SHA | c0d19fff983fc14f23d59643c0fb99c5ca608dd9 | 49be220bab785d5b307a2821fca45f578fd2c402 |
| Selected tag | v0.6.0 | v0.8.0 |

## jdx/mise-action

[Previous source](https://github.com/jdx/mise-action/tree/ea69a564b0fc6275e517b0f8e00bb1c5cb3cbedd/) · [Current source](https://github.com/jdx/mise-action/tree/409a78585f16b1cb5a75497118d8054c35839b01/) · [Upstream code diff](https://github.com/jdx/mise-action/compare/ea69a564b0fc6275e517b0f8e00bb1c5cb3cbedd...409a78585f16b1cb5a75497118d8054c35839b01)

| Changed | Before | After |
| --- | --- | --- |
| Input: cache\_tasks | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;\[experimental\] Also restore and save mise&#x27;s task artifact cache (MISE\_TASK\_CACHE\_DIR, else the task-artifacts directory under mise&#x27;s cache directory) when \`cache\` is true. It is restored after mise is installed and saved in the post step, after your tasks have run. mise still decides whether a cached entry applies. Task outputs and logs are stored, so don&#x27;t enable it for tasks that write secrets.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;\[experimental\] Also restore and save mise&#x27;s task artifact cache (MISE\_TASK\_CACHE\_DIR, else the task-artifacts directory under mise&#x27;s cache directory) when \`cache\` is true. It is restored after mise is installed and saved in the post step, after your tasks have run. mise still decides whether a cached entry applies. Task outputs and logs are stored, so don&#x27;t enable it for tasks that write secrets. The task cache is skipped, with a warning, when its directory is inside the mise data directory (or contains it) or its path contains a line break, leading or trailing whitespace, one of \`\* ? \[ \]\`, or (on Linux and macOS) a backslash. A directory that reaches the mise data directory through a symlink counts as inside it.&quot;, &quot;required&quot;: false} |
| Input: env | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Automatically load mise environment variables for subsequent steps.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Automatically load mise environment variables for subsequent steps. Values mise marks as redacted are masked (needs mise 2025.8.18 or later).&quot;, &quot;required&quot;: false} |
| Input: sha256 | {&quot;description&quot;: &quot;The SHA256 checksum of the mise binary to verify the download.&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;The SHA256 checksum of the mise binary (the extracted mise executable, not the archive) to verify the download.\\nThe binary is checked before it is installed. On Windows, mise-shim.exe is installed only when the release archive also verifies against the release&#x27;s signed checksums; otherwise the action warns and mise uses file shims.\\n&quot;, &quot;required&quot;: false} |
| Input: version | {&quot;description&quot;: &quot;The version of mise to use. If not specified, uses the newest release satisfying minimum\_release\_age.&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;The version of mise to use. If not specified, uses the newest release satisfying minimum\_release\_age, which must be 2025.11.11 or later.&quot;, &quot;required&quot;: false} |
| Selected SHA | ea69a564b0fc6275e517b0f8e00bb1c5cb3cbedd | 409a78585f16b1cb5a75497118d8054c35839b01 |
| Selected tag | v5.6.1 | v5.6.2 |

## Kesin11/actions-timeline

[Previous source](https://github.com/Kesin11/actions-timeline) · [Current source](https://github.com/Kesin11/actions-timeline/tree/d547cc51bd6e8016ac50219eeb29a9eb385a2546/)

| Changed | Before | After |
| --- | --- | --- |
| Input: expand-composite-actions | null | {&quot;default&quot;: true, &quot;description&quot;: &quot;Expand composite action steps in the timeline.&quot;, &quot;required&quot;: false} |
| Input: expand-composite-actions-threshold | null | {&quot;default&quot;: &quot;20&quot;, &quot;description&quot;: &quot;Duration threshold in seconds for expanding composite action steps. Only steps at or above this duration are expanded. Default: 20\\n&quot;, &quot;required&quot;: false} |
| Input: github-token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;The GitHub token used to create an authenticated client&quot;, &quot;required&quot;: false} |
| Input: output-html | null | {&quot;default&quot;: true, &quot;description&quot;: &quot;Generate a self-contained interactive HTML timeline report and upload it as an unzipped workflow artifact.\\n&quot;, &quot;required&quot;: false} |
| Input: show-waiting-runner | null | {&quot;default&quot;: true, &quot;description&quot;: &quot;Show waiting runner time in the timeline.&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | d547cc51bd6e8016ac50219eeb29a9eb385a2546 |
| Selected tag | null | v4.0.0 |

## localixai/localix-cli

[Previous source](https://github.com/localixai/localix-cli/tree/2c69c04b0d4a3afe3340d6b6551033157038dac7/) · [Current source](https://github.com/localixai/localix-cli/tree/efcdc6d25d0829fa4370c46bed731fa485e1574c/) · [Upstream code diff](https://github.com/localixai/localix-cli/compare/2c69c04b0d4a3afe3340d6b6551033157038dac7...efcdc6d25d0829fa4370c46bed731fa485e1574c)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 2c69c04b0d4a3afe3340d6b6551033157038dac7 | efcdc6d25d0829fa4370c46bed731fa485e1574c |
| Selected tag | v0.9.0 | v0.10.0 |

## msys2/setup-msys2

[Previous source](https://github.com/msys2/setup-msys2/tree/3c51bf698df1e37b2261f53cb67797b97761185c/) · [Current source](https://github.com/msys2/setup-msys2/tree/44f5200f40cc9c28b5d3fdc83540783f92d61f5e/) · [Upstream code diff](https://github.com/msys2/setup-msys2/compare/3c51bf698df1e37b2261f53cb67797b97761185c...44f5200f40cc9c28b5d3fdc83540783f92d61f5e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 3c51bf698df1e37b2261f53cb67797b97761185c | 44f5200f40cc9c28b5d3fdc83540783f92d61f5e |
| Selected tag | v2.34.0 | v2.35.0 |

## node9-ai/node9-proxy

[Previous source](https://github.com/node9-ai/node9-proxy/tree/c24f842b5e3e034e2303afc4001a93f944519d12/) · [Current source](https://github.com/node9-ai/node9-proxy/tree/da3cbe6927dfc300ae278e4b7b7c76ee4ba99663/) · [Upstream code diff](https://github.com/node9-ai/node9-proxy/compare/c24f842b5e3e034e2303afc4001a93f944519d12...da3cbe6927dfc300ae278e4b7b7c76ee4ba99663)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | c24f842b5e3e034e2303afc4001a93f944519d12 | da3cbe6927dfc300ae278e4b7b7c76ee4ba99663 |
| Selected tag | v2.96.0 | v2.97.1 |

## openai/fence

[Previous source](https://github.com/openai/fence/tree/64ad96a236390c25e7d2c37b512a7a0bbeb4a3a0/) · [Current source](https://github.com/openai/fence/tree/5535fc9f7c81384d308ffe32b83501f1d3d29b5c/) · [Upstream code diff](https://github.com/openai/fence/compare/64ad96a236390c25e7d2c37b512a7a0bbeb4a3a0...5535fc9f7c81384d308ffe32b83501f1d3d29b5c)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 64ad96a236390c25e7d2c37b512a7a0bbeb4a3a0 | 5535fc9f7c81384d308ffe32b83501f1d3d29b5c |
| Selected tag | v0.16.0 | v0.17.0 |

## openqodex/openqodex

[Previous source](https://github.com/openqodex/openqodex/tree/9c4cbfbc848592f25f7cf425235560b4e105f969/) · [Current source](https://github.com/openqodex/openqodex/tree/237f71c1ea04f5206f82d6f3fd16187547b97ff5/) · [Upstream code diff](https://github.com/openqodex/openqodex/compare/9c4cbfbc848592f25f7cf425235560b4e105f969...237f71c1ea04f5206f82d6f3fd16187547b97ff5)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;default&quot;: &quot;0.30.1&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;0.31.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} |
| Selected SHA | 9c4cbfbc848592f25f7cf425235560b4e105f969 | 237f71c1ea04f5206f82d6f3fd16187547b97ff5 |
| Selected tag | v0.30.1 | v0.31.0 |

## oras-project/setup-oras

[Previous source](https://github.com/oras-project/setup-oras/tree/ac735097e22fe643015b0d19645f7c9a69942128/) · [Current source](https://github.com/oras-project/setup-oras/tree/7aaaa39a92a58d993bf61fb110ec1fe52ce4b965/) · [Upstream code diff](https://github.com/oras-project/setup-oras/compare/ac735097e22fe643015b0d19645f7c9a69942128...7aaaa39a92a58d993bf61fb110ec1fe52ce4b965)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;default&quot;: &quot;1.4.0&quot;, &quot;description&quot;: &quot;Version of the official ORAS CLI to install&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;1.5.0&quot;, &quot;description&quot;: &quot;Version of the official ORAS CLI to install&quot;, &quot;required&quot;: false} |
| Selected SHA | ac735097e22fe643015b0d19645f7c9a69942128 | 7aaaa39a92a58d993bf61fb110ec1fe52ce4b965 |
| Selected tag | v2.0.4 | v2.0.5 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/bc44c37e9690e536c401fd599953e58ff369c801/) · [Current source](https://github.com/pullfrog/pullfrog/tree/d4ce1ef1d8aded8c366716559453c0d967e29837/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/bc44c37e9690e536c401fd599953e58ff369c801...d4ce1ef1d8aded8c366716559453c0d967e29837)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | bc44c37e9690e536c401fd599953e58ff369c801 | d4ce1ef1d8aded8c366716559453c0d967e29837 |
| Selected tag | v0.1.187 | v0.1.189 |

## release-drafter/release-drafter

[Previous source](https://github.com/release-drafter/release-drafter/tree/d1a19e60e81a7e650d00a7de9277f87e439117ea/) · [Current source](https://github.com/release-drafter/release-drafter/tree/219950ee989b0cc9e6515de35a006bb6686309b7/) · [Upstream code diff](https://github.com/release-drafter/release-drafter/compare/d1a19e60e81a7e650d00a7de9277f87e439117ea...219950ee989b0cc9e6515de35a006bb6686309b7)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | d1a19e60e81a7e650d00a7de9277f87e439117ea | 219950ee989b0cc9e6515de35a006bb6686309b7 |
| Selected tag | v7.11.0 | v8.0.0 |

## requarks/changelog-action

[Previous source](https://github.com/requarks/changelog-action/tree/7ce6be4c4d2233ae2a943694ca34f23aeafa1054/) · [Current source](https://github.com/requarks/changelog-action/tree/bb0f257cc9bf3b652c06448c67233d79121e9cf9/) · [Upstream code diff](https://github.com/requarks/changelog-action/compare/7ce6be4c4d2233ae2a943694ca34f23aeafa1054...bb0f257cc9bf3b652c06448c67233d79121e9cf9)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 7ce6be4c4d2233ae2a943694ca34f23aeafa1054 | bb0f257cc9bf3b652c06448c67233d79121e9cf9 |
| Selected tag | v1.11.0 | v1.12.0 |

## ruzickap/action-my-broken-link-checker

[Previous source](https://github.com/ruzickap/action-my-broken-link-checker/tree/3b3e1f23594cd7aed3a8107e3e28e27c04f0b46f/) · [Current source](https://github.com/ruzickap/action-my-broken-link-checker/tree/b08323e5a2f28a26ab3ded969fc9f0485037166a/) · [Upstream code diff](https://github.com/ruzickap/action-my-broken-link-checker/compare/3b3e1f23594cd7aed3a8107e3e28e27c04f0b46f...b08323e5a2f28a26ab3ded969fc9f0485037166a)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 3b3e1f23594cd7aed3a8107e3e28e27c04f0b46f | b08323e5a2f28a26ab3ded969fc9f0485037166a |
| Selected tag | v3.1.2 | v3.1.3 |

## sbt/setup-sbt

[Previous source](https://github.com/sbt/setup-sbt/tree/95665340d6dfc3a033181b5434050fc8f64a0fa3/) · [Current source](https://github.com/sbt/setup-sbt/tree/9491e4c02f17d1c7117b88ca1d882a6eb61c1895/) · [Upstream code diff](https://github.com/sbt/setup-sbt/compare/95665340d6dfc3a033181b5434050fc8f64a0fa3...9491e4c02f17d1c7117b88ca1d882a6eb61c1895)

| Changed | Before | After |
| --- | --- | --- |
| Input: sbt-runner-version | {&quot;default&quot;: &quot;2.1.2&quot;, &quot;description&quot;: &quot;The runner version (The actual version is controlled via project/build.properties)&quot;, &quot;required&quot;: true} | {&quot;default&quot;: &quot;2.1.3&quot;, &quot;description&quot;: &quot;The runner version (The actual version is controlled via project/build.properties)&quot;, &quot;required&quot;: true} |
| Selected SHA | 95665340d6dfc3a033181b5434050fc8f64a0fa3 | 9491e4c02f17d1c7117b88ca1d882a6eb61c1895 |
| Selected tag | v1.6.0 | v1.6.1 |

## shivammathur/setup-php

[Previous source](https://github.com/shivammathur/setup-php/tree/eb7c497e18156a6bbabfef1d3a82760b9eda3962/) · [Current source](https://github.com/shivammathur/setup-php/tree/c91f2a269170e088f7ac26baf75b2ed61772ce8a/) · [Upstream code diff](https://github.com/shivammathur/setup-php/compare/eb7c497e18156a6bbabfef1d3a82760b9eda3962...c91f2a269170e088f7ac26baf75b2ed61772ce8a)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | eb7c497e18156a6bbabfef1d3a82760b9eda3962 | c91f2a269170e088f7ac26baf75b2ed61772ce8a |
| Selected tag | 2.40.0 | 2.41.0 |

## SonarSource/sonarqube-scan-action

[Previous source](https://github.com/SonarSource/sonarqube-scan-action/tree/70bad232163b09d998ea0707ee80c0ec80798c16/) · [Current source](https://github.com/SonarSource/sonarqube-scan-action/tree/df8fcbf68e4d0aa897a60b23717c13dec6bfe079/) · [Upstream code diff](https://github.com/SonarSource/sonarqube-scan-action/compare/70bad232163b09d998ea0707ee80c0ec80798c16...df8fcbf68e4d0aa897a60b23717c13dec6bfe079)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 70bad232163b09d998ea0707ee80c0ec80798c16 | df8fcbf68e4d0aa897a60b23717c13dec6bfe079 |
| Selected tag | v8.5.1 | v9.0.0 |

## taiki-e/install-action

[Previous source](https://github.com/taiki-e/install-action/tree/796b71f44efba433c90f3fb578eeb2fc2e0c364c/) · [Current source](https://github.com/taiki-e/install-action/tree/501bf3595e5fdb7b77ce4ef5d2296dfecfe6602c/) · [Upstream code diff](https://github.com/taiki-e/install-action/compare/796b71f44efba433c90f3fb578eeb2fc2e0c364c...501bf3595e5fdb7b77ce4ef5d2296dfecfe6602c)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 796b71f44efba433c90f3fb578eeb2fc2e0c364c | 501bf3595e5fdb7b77ce4ef5d2296dfecfe6602c |
| Selected tag | v2.91.2 | v2.91.3 |

## tmatens/compose-lint

[Previous source](https://github.com/tmatens/compose-lint/tree/80d2e0952d0eef044ea19e49c4836c93a31561bd/) · [Current source](https://github.com/tmatens/compose-lint/tree/67ee2bfc2f04537d2ae23810f0fe7fc62731d962/) · [Upstream code diff](https://github.com/tmatens/compose-lint/compare/80d2e0952d0eef044ea19e49c4836c93a31561bd...67ee2bfc2f04537d2ae23810f0fe7fc62731d962)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 80d2e0952d0eef044ea19e49c4836c93a31561bd | 67ee2bfc2f04537d2ae23810f0fe7fc62731d962 |
| Selected tag | v1.11.1 | v1.12.0 |
