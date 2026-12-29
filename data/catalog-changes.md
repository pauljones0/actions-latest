# Latest catalog changes

19 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## antongulin/robin

[Previous source](https://github.com/antongulin/robin) · [Current source](https://github.com/antongulin/robin/tree/e37059d5403cdf67c944115fda2715d85176bdf0/)

| Changed | Before | After |
| --- | --- | --- |
| Input: agent-max-diff-size | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Maximum diff characters sent up front in agent mode, counted after path filters. When the filtered diff is larger, the run fails before the agent model request and the failed status reports the observed size, this limit, and how to fix it. Agent tools read files at the PR head, not dropped diff hunks. The single-shot fallback keeps max-diff-size. Leave empty to use the repo config, which defaults to 500000.&quot;, &quot;required&quot;: false} |
| Input: agent-max-turns | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Maximum tool-calling turns in agent mode before Robin asks for the final review (capped at 100). Leave empty to use the repo config, which defaults to 40.&quot;, &quot;required&quot;: false} |
| Input: agent-mode | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;auto runs a multi-turn review with read-only repository tools at the PR head; off uses a single-shot diff review without a snapshot or tools. Leave empty to defer to base-branch .github/robin.yml; when both are unset auto runs. Tool rejection or snapshot failure attempts a complete diff-only fallback subject to max-diff-size.&quot;, &quot;required&quot;: false} |
| Input: bot-allowlist | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Comma-separated bot author logins for bot-review-policy: allowlist (exact, case-insensitive). Empty defers to base-branch repo config; \[\] clears the list. Default empty list excludes all bots in allowlist mode.&quot;, &quot;required&quot;: false} |
| Input: bot-review-policy | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Automatic PR review policy: all reviews everyone (default), none skips GitHub Bot authors, allowlist reviews humans and bot logins in bot-allowlist. Empty defers to base-branch repo config. Authorized manual commands bypass this filter.&quot;, &quot;required&quot;: false} |
| Input: config-file | null | {&quot;default&quot;: &quot;.github/robin.yml&quot;, &quot;description&quot;: &quot;Optional repository config file on the PR base branch (.github/robin.yml).&quot;, &quot;required&quot;: false} |
| Input: estimated-request-token-budget | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Estimated per-request working budget (default off), including complete UTF-8 JSON input / 3, output cap and ceil(budget / 16) safety. Empty defers to base-branch config, then off; a positive safe integer enables the guard, off disables this estimate and its derived output cap. Not an exact provider token/context limit or whole-run cap.&quot;, &quot;required&quot;: false} |
| Input: fail-on-high | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;If true, the action will fail when high severity issues are found.&quot;, &quot;required&quot;: false} |
| Input: github-token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;GitHub token for posting PR review comments&quot;, &quot;required&quot;: true} |
| Input: llm-api-key | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;API key for your LLM endpoint. Leave blank to use the public \\&quot;ollama\\&quot; placeholder for an unauthenticated local endpoint.&quot;, &quot;required&quot;: false} |
| Input: llm-base-url | null | {&quot;description&quot;: &quot;Base URL for OpenAI-compatible API. Examples: https://api.openai.com/v1, http://your-server:11434/v1&quot;, &quot;required&quot;: true} |
| Input: llm-temperature | null | {&quot;default&quot;: &quot;0.1&quot;, &quot;description&quot;: &quot;Sampling temperature for LLM requests, between 0 and 2. Default is 0.1 for near-deterministic reviews. Some models only accept a fixed value (for example Kimi requires 1).&quot;, &quot;required&quot;: false} |
| Input: llm-timeout-ms | null | {&quot;default&quot;: &quot;600000&quot;, &quot;description&quot;: &quot;Timeout in milliseconds for LLM requests. Default is 10 minutes (600000 ms). Increase if you frequently see &#x27;Request timed out&#x27; with large diffs.&quot;, &quot;required&quot;: false} |
| Input: max-comments | null | {&quot;default&quot;: &quot;15&quot;, &quot;description&quot;: &quot;Maximum number of inline review comments to post. Extra findings stay in the review body.&quot;, &quot;required&quot;: false} |
| Input: max-diff-size | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Maximum diff characters for a single-shot review or /summary, counted after path filters. When the filtered diff is larger, that path fails before its model request and the failed status reports the observed size, this limit, and how to fix it; Robin never sends a truncated diff. Empty defers to base-branch config, then 500000. The full request also faces an estimated token budget when estimated-request-token-budget is a positive number.&quot;, &quot;required&quot;: false} |
| Input: max-output-tokens | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Positive safe integer response cap, preserved across compatibility retries. Empty uses min(32000, floor(estimated-request-token-budget / 8)), at least 1, only while a numeric budget enables the guard; with the default off (or off explicitly) and no explicit cap, the provider/model default applies.&quot;, &quot;required&quot;: false} |
| Input: min-command-permission | null | {&quot;default&quot;: &quot;write&quot;, &quot;description&quot;: &quot;Minimum repository permission required to run slash commands: read, triage, write, maintain, or admin.&quot;, &quot;required&quot;: false} |
| Input: model | null | {&quot;description&quot;: &quot;Model name to use. Examples: gpt-4o, llama3.2, codellama:13b, or your provider-specific model name.&quot;, &quot;required&quot;: true} |
| Input: reasoning-effort | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Reasoning effort for providers/models that accept it (for example low, medium, high, xhigh, or max). Leave empty to defer to .github/robin.yml; when both are unset no reasoning control is sent and the provider/model decides. Set to off to send no reasoning configuration explicitly. OpenCode Go sends native reasoning\_effort and surfaces rejected values without dropping the configured effort. Other providers retry unsupported or invalid values once with no reasoning override and leave a status warning.&quot;, &quot;required&quot;: false} |
| Input: request-changes | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Whether a high severity finding submits a blocking REQUEST\_CHANGES review. true posts REQUEST\_CHANGES; false always posts a non-blocking COMMENT (advisor mode). On a direct action step, leave empty to use the repo config, which defaults to true. The reusable workflow always sends a value: false unless its caller passes true.&quot;, &quot;required&quot;: false} |
| Input: review-instructions | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Additional reviewer instructions appended to the built-in review prompt.&quot;, &quot;required&quot;: false} |
| Input: review-instructions-file | null | {&quot;default&quot;: &quot;.github/code-reviewer.md&quot;, &quot;description&quot;: &quot;Repository file containing additional reviewer instructions. Read from the PR base branch for safety.&quot;, &quot;required&quot;: false} |
| Input: review-on-synchronize | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Review when new commits are pushed to an existing PR (the pull\_request synchronize event). Default false: pushes are skipped and reviewed manually with /review. Set true, and trigger the workflow on synchronize, to review every push.&quot;, &quot;required&quot;: false} |
| Input: use-json-response-mode | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Request strict JSON-schema review responses (falls back to JSON-object mode, then none, if the provider rejects it). Leave empty to use repo config or default true.&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;usage-report&quot;, &quot;usage-report-path&quot;\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | e37059d5403cdf67c944115fda2715d85176bdf0 |
| Selected tag | null | v2.13.6 |

## anzy-renlab-ai/pronounce

[Previous source](https://github.com/anzy-renlab-ai/pronounce/tree/25098130a6d930ee762a2570f2a6e57fe13c61bd/) · [Current source](https://github.com/anzy-renlab-ai/pronounce/tree/12b491e7e2a4e940fe657e234df3c062228fdbd5/) · [Upstream code diff](https://github.com/anzy-renlab-ai/pronounce/compare/25098130a6d930ee762a2570f2a6e57fe13c61bd...12b491e7e2a4e940fe657e234df3c062228fdbd5)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 25098130a6d930ee762a2570f2a6e57fe13c61bd | 12b491e7e2a4e940fe657e234df3c062228fdbd5 |
| Selected tag | v2.54.0 | v2.55.0 |

## asklokesh/loki-mode

[Previous source](https://github.com/asklokesh/loki-mode/tree/14c5a8d9c6d53d29b6e2abb58400da5a78d7b879/) · [Current source](https://github.com/asklokesh/loki-mode/tree/4698bfbf26585a593b714968a11cb7870a46dcc4/) · [Upstream code diff](https://github.com/asklokesh/loki-mode/compare/14c5a8d9c6d53d29b6e2abb58400da5a78d7b879...4698bfbf26585a593b714968a11cb7870a46dcc4)

| Changed | Before | After |
| --- | --- | --- |
| Scan error | No action.yml or action.yaml at asklokesh/loki-mode@14c5a8d9c6d53d29b6e2abb58400da5a78d7b879 | No action.yml or action.yaml at asklokesh/loki-mode@4698bfbf26585a593b714968a11cb7870a46dcc4 |
| Selected SHA | 14c5a8d9c6d53d29b6e2abb58400da5a78d7b879 | 4698bfbf26585a593b714968a11cb7870a46dcc4 |
| Selected tag | v12.0.0 | v13.12.0 |

## aws-actions/amazon-ecs-deploy-task-definition

[Previous source](https://github.com/aws-actions/amazon-ecs-deploy-task-definition/tree/a00d4d57ac0de1a99b39fe469f3d898d38717c2b/) · [Current source](https://github.com/aws-actions/amazon-ecs-deploy-task-definition/tree/9063232df05ea8445e5f7a43715a5e9b8a5cfa9f/) · [Upstream code diff](https://github.com/aws-actions/amazon-ecs-deploy-task-definition/compare/a00d4d57ac0de1a99b39fe469f3d898d38717c2b...9063232df05ea8445e5f7a43715a5e9b8a5cfa9f)

| Changed | Before | After |
| --- | --- | --- |
| Input: wait-max-delay-seconds | {&quot;description&quot;: &quot;Maximum delay in seconds between polling attempts when waiting for service stability or task completion. If not set, the AWS SDK applies exponential backoff up to the waiter default maximum delay, which is 600 seconds (10 minutes) for the ECS waiters and 120 seconds for CodeDeploy deployments. Set to 15 for consistent 15-second polling intervals.&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Maximum delay in seconds between polling attempts when waiting for service stability or task completion. If not set, the action uses exponential backoff up to 120 seconds. Set to 15 for consistent 15-second polling intervals.&quot;, &quot;required&quot;: false} |
| Selected SHA | a00d4d57ac0de1a99b39fe469f3d898d38717c2b | 9063232df05ea8445e5f7a43715a5e9b8a5cfa9f |
| Selected tag | v2.6.4 | v2.6.5 |

## Added: creyD/prettier\_action

[Source](https://github.com/creyD/prettier_action) — Automatically runs prettier on all your changes.

New entries still require observed stability and fresh scan evidence before usage.

## cross-platform-actions/action

[Previous source](https://github.com/cross-platform-actions/action/tree/30cde56b87a128507bebea9531205087890ee360/) · [Current source](https://github.com/cross-platform-actions/action/tree/db61eca8a6cb4d8310b1822dc596b86eac820d4e/) · [Upstream code diff](https://github.com/cross-platform-actions/action/compare/30cde56b87a128507bebea9531205087890ee360...db61eca8a6cb4d8310b1822dc596b86eac820d4e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 30cde56b87a128507bebea9531205087890ee360 | db61eca8a6cb4d8310b1822dc596b86eac820d4e |
| Selected tag | v1.8.0 | v1.9.0 |

## Added: cypress-io/github-action

[Source](https://github.com/cypress-io/github-action) — GitHub Action for running Cypress end-to-end and component tests

New entries still require observed stability and fresh scan evidence before usage.

## devops-infra/action-commit-push

[Previous source](https://github.com/devops-infra/action-commit-push/tree/a419a3f417a915e3e1feb68d2f670eded95d37fe/) · [Current source](https://github.com/devops-infra/action-commit-push/tree/78106b1da751a2b2e4c09d2477c08edfb34cd206/) · [Upstream code diff](https://github.com/devops-infra/action-commit-push/compare/a419a3f417a915e3e1feb68d2f670eded95d37fe...78106b1da751a2b2e4c09d2477c08edfb34cd206)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | a419a3f417a915e3e1feb68d2f670eded95d37fe | 78106b1da751a2b2e4c09d2477c08edfb34cd206 |
| Selected tag | v1.5.1 | v1.5.2 |

## devops-infra/action-pull-request

[Previous source](https://github.com/devops-infra/action-pull-request/tree/ab8ee19ab00ab23cb737a2430ea03be72b3516da/) · [Current source](https://github.com/devops-infra/action-pull-request/tree/35138b6e085d182e426f4b2569b7f359bd13a84f/) · [Upstream code diff](https://github.com/devops-infra/action-pull-request/compare/ab8ee19ab00ab23cb737a2430ea03be72b3516da...35138b6e085d182e426f4b2569b7f359bd13a84f)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | ab8ee19ab00ab23cb737a2430ea03be72b3516da | 35138b6e085d182e426f4b2569b7f359bd13a84f |
| Selected tag | v1.4.1 | v1.4.2 |

## githubnext/projections

[Previous source](https://github.com/githubnext/projections/tree/6d47e79d7447e52bbd3e225f22b40502ce67c8f5/) · [Current source](https://github.com/githubnext/projections/tree/16d6ad55d9c635f31b3f46758817021cb9efa92b/) · [Upstream code diff](https://github.com/githubnext/projections/compare/6d47e79d7447e52bbd3e225f22b40502ce67c8f5...16d6ad55d9c635f31b3f46758817021cb9efa92b)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 6d47e79d7447e52bbd3e225f22b40502ce67c8f5 | 16d6ad55d9c635f31b3f46758817021cb9efa92b |
| Selected tag | v0.10.0 | v0.11.0 |

## localixai/localix-cli

[Previous source](https://github.com/localixai/localix-cli/tree/e93e397e80929f6d2b804ce1ee308a48e0a0fdfe/) · [Current source](https://github.com/localixai/localix-cli/tree/5f690e02ebd36e707a12c1146eecf10bad29bf9b/) · [Upstream code diff](https://github.com/localixai/localix-cli/compare/e93e397e80929f6d2b804ce1ee308a48e0a0fdfe...5f690e02ebd36e707a12c1146eecf10bad29bf9b)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | e93e397e80929f6d2b804ce1ee308a48e0a0fdfe | 5f690e02ebd36e707a12c1146eecf10bad29bf9b |
| Selected tag | v0.12.0 | v0.13.0 |

## luckyPipewrench/pipelock

[Previous source](https://github.com/luckyPipewrench/pipelock/tree/556048c1c18d84f7d61d28f686220178a4ff2c4d/) · [Current source](https://github.com/luckyPipewrench/pipelock/tree/c502ad059fba99532c4cf1c76fdec435f280872d/) · [Upstream code diff](https://github.com/luckyPipewrench/pipelock/compare/556048c1c18d84f7d61d28f686220178a4ff2c4d...c502ad059fba99532c4cf1c76fdec435f280872d)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 556048c1c18d84f7d61d28f686220178a4ff2c4d | c502ad059fba99532c4cf1c76fdec435f280872d |
| Selected tag | v3.8.0 | v3.9.0 |

## macalbert/envilder

[Previous source](https://github.com/macalbert/envilder/tree/ccb5aaeb7fae9d57b12880bbf51692863c1e7fab/) · [Current source](https://github.com/macalbert/envilder/tree/23e512fdef0ac502774100d67ff6d34071c2444c/) · [Upstream code diff](https://github.com/macalbert/envilder/compare/ccb5aaeb7fae9d57b12880bbf51692863c1e7fab...23e512fdef0ac502774100d67ff6d34071c2444c)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | ccb5aaeb7fae9d57b12880bbf51692863c1e7fab | 23e512fdef0ac502774100d67ff6d34071c2444c |
| Selected tag | v0.22.0 | v0.22.1 |

## node9-ai/node9-proxy

[Previous source](https://github.com/node9-ai/node9-proxy/tree/59d4897181c20f1aae81d2b6b18d7431b9761351/) · [Current source](https://github.com/node9-ai/node9-proxy/tree/c0cb7455f81fa3c39d795e299129f287b8e71dad/) · [Upstream code diff](https://github.com/node9-ai/node9-proxy/compare/59d4897181c20f1aae81d2b6b18d7431b9761351...c0cb7455f81fa3c39d795e299129f287b8e71dad)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 59d4897181c20f1aae81d2b6b18d7431b9761351 | c0cb7455f81fa3c39d795e299129f287b8e71dad |
| Selected tag | v2.97.3 | v2.99.0 |

## openai/fence

[Previous source](https://github.com/openai/fence/tree/18976ccaadd8b5f75a4cd02c9a5a7bd9d565db9b/) · [Current source](https://github.com/openai/fence/tree/fa69ef17b95e88d026d46a6a4f5428c375095cfc/) · [Upstream code diff](https://github.com/openai/fence/compare/18976ccaadd8b5f75a4cd02c9a5a7bd9d565db9b...fa69ef17b95e88d026d46a6a4f5428c375095cfc)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 18976ccaadd8b5f75a4cd02c9a5a7bd9d565db9b | fa69ef17b95e88d026d46a6a4f5428c375095cfc |
| Selected tag | v0.18.0 | v0.18.1 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/4aeccc0c8870c753276f7abe6a646b3cec818780/) · [Current source](https://github.com/pullfrog/pullfrog/tree/d06da497b8b5192665e2bd6a8f7f2267577ed3d8/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/4aeccc0c8870c753276f7abe6a646b3cec818780...d06da497b8b5192665e2bd6a8f7f2267577ed3d8)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 4aeccc0c8870c753276f7abe6a646b3cec818780 | d06da497b8b5192665e2bd6a8f7f2267577ed3d8 |
| Selected tag | v0.1.193 | v0.1.194 |

## Added: ShintoKosei/apple-cross-action

[Source](https://github.com/ShintoKosei/apple-cross-action) — Apple Toolchain Alternative: build, sign &amp; pack macOS .dmg/.pkg &amp; zero-Xcode iOS .ipa on Linux, Windows &amp; Android.

New entries still require observed stability and fresh scan evidence before usage.

## taiki-e/install-action

[Previous source](https://github.com/taiki-e/install-action/tree/8ec25d6ca4de8cb6c8261af8377a9b9bab4fa112/) · [Current source](https://github.com/taiki-e/install-action/tree/cb21635faa06ceaf680d847699fdb2eecaf38b39/) · [Upstream code diff](https://github.com/taiki-e/install-action/compare/8ec25d6ca4de8cb6c8261af8377a9b9bab4fa112...cb21635faa06ceaf680d847699fdb2eecaf38b39)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 8ec25d6ca4de8cb6c8261af8377a9b9bab4fa112 | cb21635faa06ceaf680d847699fdb2eecaf38b39 |
| Selected tag | v2.91.5 | v2.91.6 |

## vn7n24fzkq/github-profile-summary-cards

[Previous source](https://github.com/vn7n24fzkq/github-profile-summary-cards/tree/7022eb6bd48de38b092f54110a8ff8185f2ac4a1/) · [Current source](https://github.com/vn7n24fzkq/github-profile-summary-cards/tree/b3a5e6338c3e18d17c57d7e5e14748681ae433b0/) · [Upstream code diff](https://github.com/vn7n24fzkq/github-profile-summary-cards/compare/7022eb6bd48de38b092f54110a8ff8185f2ac4a1...b3a5e6338c3e18d17c57d7e5e14748681ae433b0)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 7022eb6bd48de38b092f54110a8ff8185f2ac4a1 | b3a5e6338c3e18d17c57d7e5e14748681ae433b0 |
| Selected tag | v0.13.0 | v0.14.0 |
