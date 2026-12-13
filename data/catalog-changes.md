# Latest catalog changes

12 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## anthropics/claude-code-action

[Previous source](https://github.com/anthropics/claude-code-action/tree/55f40d5a5f8e26ab89392273c9ba4aa91db07a19/) · [Current source](https://github.com/anthropics/claude-code-action/tree/d305b0f28abc435c6c13fb5a49abec683fbfc74f/) · [Upstream code diff](https://github.com/anthropics/claude-code-action/compare/55f40d5a5f8e26ab89392273c9ba4aa91db07a19...d305b0f28abc435c6c13fb5a49abec683fbfc74f)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 55f40d5a5f8e26ab89392273c9ba4aa91db07a19 | d305b0f28abc435c6c13fb5a49abec683fbfc74f |
| Selected tag | v1.0.295 | v1.0.296 |

## anzy-renlab-ai/pronounce

[Previous source](https://github.com/anzy-renlab-ai/pronounce/tree/ff12ef4dc1dcb15bb19e192f080e6a76050824b0/) · [Current source](https://github.com/anzy-renlab-ai/pronounce/tree/11824725dc1b028e238b8f2e9c34c77d9c68b67d/) · [Upstream code diff](https://github.com/anzy-renlab-ai/pronounce/compare/ff12ef4dc1dcb15bb19e192f080e6a76050824b0...11824725dc1b028e238b8f2e9c34c77d9c68b67d)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | ff12ef4dc1dcb15bb19e192f080e6a76050824b0 | 11824725dc1b028e238b8f2e9c34c77d9c68b67d |
| Selected tag | v2.48.0 | v2.49.0 |

## crazy-max/ghaction-github-labeler

[Previous source](https://github.com/crazy-max/ghaction-github-labeler) · [Current source](https://github.com/crazy-max/ghaction-github-labeler/tree/092cfbf23c7572d3b5d55be3d667ede3df412e52/)

| Changed | Before | After |
| --- | --- | --- |
| Input: defaults | null | {&quot;description&quot;: &quot;Label defaults to inherit: path in the owner&#x27;s .github repository, or owner/repo:path in another repository.&quot;, &quot;required&quot;: false} |
| Input: dry-run | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;If enabled, changes will not be applied&quot;, &quot;required&quot;: false} |
| Input: exclude | null | {&quot;description&quot;: &quot;Newline-delimited list of labels pattern(s)/matcher to exclude&quot;, &quot;required&quot;: false} |
| Input: files | null | {&quot;description&quot;: &quot;Repository paths to label definition files, one per line&quot;, &quot;required&quot;: false} |
| Input: github-token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;GitHub Token as provided by secrets&quot;, &quot;required&quot;: true} |
| Input: skip-delete | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;If enabled, labels will not be deleted if not found in YAML file&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | 092cfbf23c7572d3b5d55be3d667ede3df412e52 |
| Selected tag | null | v7.0.0 |

## dorny/test-reporter

[Previous source](https://github.com/dorny/test-reporter/tree/d1b5dff021aa968b288b02285a8bf47471c5928a/) · [Current source](https://github.com/dorny/test-reporter/tree/cfe4f467e06cc05e761e95598cef167f4cdde525/) · [Upstream code diff](https://github.com/dorny/test-reporter/compare/d1b5dff021aa968b288b02285a8bf47471c5928a...cfe4f467e06cc05e761e95598cef167f4cdde525)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | d1b5dff021aa968b288b02285a8bf47471c5928a | cfe4f467e06cc05e761e95598cef167f4cdde525 |
| Selected tag | v3.2.0 | v3.3.1 |

## githubnext/projections

[Previous source](https://github.com/githubnext/projections/tree/8c5f2e59b408f8eda223e6168a1bd82eeb5dc5a1/) · [Current source](https://github.com/githubnext/projections/tree/6298aadc10597cc8fa3963b38d010147e4ef7fbf/) · [Upstream code diff](https://github.com/githubnext/projections/compare/8c5f2e59b408f8eda223e6168a1bd82eeb5dc5a1...6298aadc10597cc8fa3963b38d010147e4ef7fbf)

| Changed | Before | After |
| --- | --- | --- |
| Description | Extract or compare the repository&#x27;s projections in CI, report each one&#x27;s changes in the job summary and upload them as an artifact | Project the commit the job checked out (or, opted in, compare a pull request with its merge base) in CI, report each projection in the job summary and upload them as an artifact |
| Input: browser-no-sandbox | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Draw snapshots with the browser&#x27;s sandbox off, for a job that runs as root (in a container, say), where Chrome won&#x27;t start with it. Custom renderers from the repository then run without the browser&#x27;s process isolation, so turn it on only where the job itself is isolated. &#x27;true&#x27; turns it off; anything else keeps it.&quot;} |
| Input: comment | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Also post the summary as one pull request comment, updated on each run (needs pull-requests write)&quot;} | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Also post the summary as one pull request comment, updated on each run (needs pull-requests write). It reports the comparison with compare, else the checked-out merge commit&#x27;s projections.&quot;} |
| Input: compare | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;On pull requests, compare the merge base with the head (projections compare &lt;merge-base&gt;..&lt;head&gt; --definition base) instead of projecting only the commit the job checked out. Runs Git to find the merge base, so the checkout needs full history (actions/checkout with fetch-depth 0); snapshots then render both sides. Pushes always project the pushed commit.&quot;} |
| Input: reuse-base-artifact | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;On pull requests, reuse the merge base&#x27;s own projections artifact (from the newest successful run of this workflow file for that commit, for a push or a pull request from this repository, never a fork&#x27;s) instead of extracting the base again. The CLI verifies every reused extraction; without one, the base is extracted here, in a workspace prepared by the repository&#x27;s environment file when trust is true.&quot;} | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;With compare, reuse the merge base&#x27;s own projections artifact (from the newest successful run of this workflow file for that commit, for a push or a pull request from this repository, never a fork&#x27;s) instead of extracting the base again. The CLI verifies every reused extraction; without one, the base is extracted here, in a workspace prepared by the repository&#x27;s environment file when trust is true.&quot;} |
| Input: snapshots | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Projection IDs (separated by commas, spaces or newlines) to render as PNG snapshots, light and dark, with the real renderer in the runner&#x27;s installed Chrome, Chromium or Edge (GitHub-hosted runners have Chrome). On pull requests both the merge base and the head are rendered. The images are uploaded as the &lt;artifact-name&gt;-snapshots artifact. Empty renders none.&quot;} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Projection IDs (separated by commas, spaces or newlines) to render as PNG snapshots, light and dark, with the real renderer in the runner&#x27;s installed Chrome, Chromium or Edge (GitHub-hosted runners have Chrome). The projected commit is rendered; only with compare are a pull request&#x27;s merge base and head both rendered. The images are uploaded as the &lt;artifact-name&gt;-snapshots artifact. Empty renders none.&quot;} |
| Input: snapshots-branch | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;On pull requests from this repository, commit the before and after snapshots to this dedicated branch (created without history when missing) under pull/&lt;number&gt;/, so the comment can show them. Needs contents: write. Empty, or a pull request from a fork, links the snapshots artifact instead.&quot;} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;On pull requests from this repository, commit the snapshots (with compare, before and after) to this dedicated branch (created without history when missing) under pull/&lt;number&gt;/, so the comment can show them. Needs contents: write. Empty, or a pull request from a fork, links the snapshots artifact instead.&quot;} |
| Input: working-directory | {&quot;default&quot;: &quot;.&quot;, &quot;description&quot;: &quot;The checkout to examine; it needs full history (actions/checkout with fetch-depth 0)&quot;} | {&quot;default&quot;: &quot;.&quot;, &quot;description&quot;: &quot;The checkout to examine&quot;} |
| Selected SHA | 8c5f2e59b408f8eda223e6168a1bd82eeb5dc5a1 | 6298aadc10597cc8fa3963b38d010147e4ef7fbf |
| Selected tag | v0.3.3 | v0.3.4 |

## localixai/localix-cli

[Previous source](https://github.com/localixai/localix-cli) · [Current source](https://github.com/localixai/localix-cli/tree/2c69c04b0d4a3afe3340d6b6551033157038dac7/)

| Changed | Before | After |
| --- | --- | --- |
| Input: allow | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Rules for what runs as it is, without asking, one per line, e.g. bash(gh pr view \*). An allowed command runs outside the sandbox, with the network (in plan mode, still in its sandbox).&quot;, &quot;required&quot;: false} |
| Input: args | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;More llx exec arguments (--no-advice), split on blanks and lines; quotes are not read, so a rule goes in allow or deny. They come from the workflow, so they are trusted.&quot;, &quot;required&quot;: false} |
| Input: budget | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Dollars the task may spend (more than 0, e.g. 0.50): the cost each turn reports, else the catalog&#x27;s price for its tokens (a ChatGPT sign-in&#x27;s at its API price). None by default.&quot;, &quot;required&quot;: false} |
| Input: deny | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Rules that refuse, one per line, e.g. bash(git push \*). A deny wins in every mode.&quot;, &quot;required&quot;: false} |
| Input: install-only | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;true installs llx, puts it on PATH and runs nothing, for steps that run llx themselves (llx decide). No prompt is needed and the outputs stay empty.&quot;, &quot;required&quot;: false} |
| Input: instructions-from | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;A git revision whose AGENTS.md, AGENTS.override.md and CLAUDE.md (and what they import) the agent reads instead of the checkout&#x27;s, or base for a pull request&#x27;s base. For a pull request whose author you do not trust. Default: the checkout&#x27;s.&quot;, &quot;required&quot;: false} |
| Input: max-turns | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Model turns for the task (1 to 10000). None by default; the timeout bounds the task.&quot;, &quot;required&quot;: false} |
| Input: mode | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;A mode by name (default, plan, bypass, or one from settings.json).&quot;, &quot;required&quot;: false} |
| Input: model | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;The agent&#x27;s model id. Sets LLX\_MODEL.&quot;, &quot;required&quot;: false} |
| Input: privileges | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;drop: llx and every command it runs lose sudo and the runner&#x27;s groups (docker&#x27;s among them), so none can read the provider&#x27;s key; Linux only, needs passwordless sudo and setpriv. keep: they run as the step does. Default: drop where it can (a hosted Linux runner), else keep.&quot;, &quot;required&quot;: false} |
| Input: prompt | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;The task. $NAME and ${NAME} become the value of the environment variable of that name when it is set (the step&#x27;s env:), and nothing else is expanded: no commands, no other syntax.&quot;, &quot;required&quot;: false} |
| Input: prompt-file | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;A file whose text comes first, read as it is, then prompt. Relative to working-directory. On a pull request the checkout is the author&#x27;s: keep this file on the base branch or write it inline.&quot;, &quot;required&quot;: false} |
| Input: provider | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;The model catalog&#x27;s provider id. Sets LLX\_PROVIDER.&quot;, &quot;required&quot;: false} |
| Input: reasoning | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;How much the model reasons: auto (the decision model&#x27;s pick, the default), or off to ultra, as far as the model takes it. Sets LLX\_REASONING.&quot;, &quot;required&quot;: false} |
| Input: schema | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;A JSON Schema, inline or @path. The answer is then data matching it.&quot;, &quot;required&quot;: false} |
| Input: timeout | null | {&quot;default&quot;: &quot;900&quot;, &quot;description&quot;: &quot;Seconds the task may take (1 to 86400). A run always has a deadline.&quot;, &quot;required&quot;: false} |
| Input: version | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;The llx release to install. Default: the one this action&#x27;s tag is (the version in its Cargo.toml). system uses the llx already on PATH.&quot;, &quot;required&quot;: false} |
| Input: working-directory | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Where the agent works. Default is the workspace.&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;cost-usd&quot;, &quot;events-file&quot;, &quot;exit-code&quot;, &quot;result&quot;, &quot;result-file&quot;, &quot;status&quot;, &quot;turns&quot;\] |
| Runtime | null | composite |
| Security | unknown | clean |
| Selected SHA | null | 2c69c04b0d4a3afe3340d6b6551033157038dac7 |
| Selected tag | null | v0.9.0 |

## Added: necoz-oss/changelog-bot

[Source](https://github.com/necoz-oss/changelog-bot) — Auto-update CHANGELOG.md from git history and release notes, optionally using an LLM. Creates a PR with the changes.

New entries still require observed stability and fresh scan evidence before usage.

## node9-ai/node9-proxy

[Previous source](https://github.com/node9-ai/node9-proxy/tree/70616a4812ba858809a444960d8872e017df3b36/) · [Current source](https://github.com/node9-ai/node9-proxy/tree/2c632f10594d25f0fde637fb52b09ee2b9390e70/) · [Upstream code diff](https://github.com/node9-ai/node9-proxy/compare/70616a4812ba858809a444960d8872e017df3b36...2c632f10594d25f0fde637fb52b09ee2b9390e70)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 70616a4812ba858809a444960d8872e017df3b36 | 2c632f10594d25f0fde637fb52b09ee2b9390e70 |
| Selected tag | v2.83.0 | v2.84.0 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/f06b548b3709782e60cb21d47a70bf083c82d783/) · [Current source](https://github.com/pullfrog/pullfrog/tree/4c869d474c6dbee54234b6d311124eedcec9729b/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/f06b548b3709782e60cb21d47a70bf083c82d783...4c869d474c6dbee54234b6d311124eedcec9729b)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | f06b548b3709782e60cb21d47a70bf083c82d783 | 4c869d474c6dbee54234b6d311124eedcec9729b |
| Selected tag | v0.1.166 | v0.1.167 |

## rjstone/discord-webhook-notify

[Previous source](https://github.com/rjstone/discord-webhook-notify/tree/132f73d6641aefdf9e0a1612c8a0ff237b9590d2/) · [Current source](https://github.com/rjstone/discord-webhook-notify/tree/f158e0b66f8a590c00711fa246fbcc9b32775680/) · [Upstream code diff](https://github.com/rjstone/discord-webhook-notify/compare/132f73d6641aefdf9e0a1612c8a0ff237b9590d2...f158e0b66f8a590c00711fa246fbcc9b32775680)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 132f73d6641aefdf9e0a1612c8a0ff237b9590d2 | f158e0b66f8a590c00711fa246fbcc9b32775680 |
| Selected tag | v2.3.1 | v2.3.2 |

## shogo82148/actions-setup-redis

[Previous source](https://github.com/shogo82148/actions-setup-redis/tree/150906fab87a5a47389690ecfe185c93119ae5dc/) · [Current source](https://github.com/shogo82148/actions-setup-redis/tree/cc4735da33e654601231009b94d3c8ea0a42bf24/) · [Upstream code diff](https://github.com/shogo82148/actions-setup-redis/compare/150906fab87a5a47389690ecfe185c93119ae5dc...cc4735da33e654601231009b94d3c8ea0a42bf24)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 150906fab87a5a47389690ecfe185c93119ae5dc | cc4735da33e654601231009b94d3c8ea0a42bf24 |
| Selected tag | v1.63.0 | v1.64.0 |

## taiki-e/install-action

[Previous source](https://github.com/taiki-e/install-action/tree/b5eb9569a29786d1a546d194cfecdb4cb75a3814/) · [Current source](https://github.com/taiki-e/install-action/tree/b4a0145386adfac90a0e85917a881f5755a52721/) · [Upstream code diff](https://github.com/taiki-e/install-action/compare/b5eb9569a29786d1a546d194cfecdb4cb75a3814...b4a0145386adfac90a0e85917a881f5755a52721)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | b5eb9569a29786d1a546d194cfecdb4cb75a3814 | b4a0145386adfac90a0e85917a881f5755a52721 |
| Selected tag | v2.90.14 | v2.90.15 |
