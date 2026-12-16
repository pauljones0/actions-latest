# Latest catalog changes

19 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## Aletheore/Aletheore

[Previous source](https://github.com/Aletheore/Aletheore/tree/f8f075a590f881f3b0767b1ecda628287a531c4a/) · [Current source](https://github.com/Aletheore/Aletheore/tree/6bbefc80f1f8d7daf63d9b842931d94320183f10/) · [Upstream code diff](https://github.com/Aletheore/Aletheore/compare/f8f075a590f881f3b0767b1ecda628287a531c4a...6bbefc80f1f8d7daf63d9b842931d94320183f10)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | f8f075a590f881f3b0767b1ecda628287a531c4a | 6bbefc80f1f8d7daf63d9b842931d94320183f10 |
| Selected tag | v0.15.0 | v0.17.0 |

## anzy-renlab-ai/pronounce

[Previous source](https://github.com/anzy-renlab-ai/pronounce/tree/2d53c9dbce0a0fdff16c03b09cad7c11c4c4fadb/) · [Current source](https://github.com/anzy-renlab-ai/pronounce/tree/2a111405953b84641b37f86b84d19a47ea1d3484/) · [Upstream code diff](https://github.com/anzy-renlab-ai/pronounce/compare/2d53c9dbce0a0fdff16c03b09cad7c11c4c4fadb...2a111405953b84641b37f86b84d19a47ea1d3484)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 2d53c9dbce0a0fdff16c03b09cad7c11c4c4fadb | 2a111405953b84641b37f86b84d19a47ea1d3484 |
| Selected tag | v2.50.0 | v2.51.1 |

## awalsh128/cache-apt-pkgs-action

[Previous source](https://github.com/awalsh128/cache-apt-pkgs-action/tree/e229f87d784465340debff6031d8a0debd72b2ee/) · [Current source](https://github.com/awalsh128/cache-apt-pkgs-action/tree/9b0ebd2696a96af6cadc7d8863f1facc97353a82/) · [Upstream code diff](https://github.com/awalsh128/cache-apt-pkgs-action/compare/e229f87d784465340debff6031d8a0debd72b2ee...9b0ebd2696a96af6cadc7d8863f1facc97353a82)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | e229f87d784465340debff6031d8a0debd72b2ee | 9b0ebd2696a96af6cadc7d8863f1facc97353a82 |
| Selected tag | v2.0.3 | v2.0.4 |

## Added: evansims/coverlint

[Source](https://github.com/evansims/coverlint) — Parse coverage reports and enforce thresholds via GitHub Actions annotations. Minimum permissions: contents: read.

New entries still require observed stability and fresh scan evidence before usage.

## githubnext/projections

[Previous source](https://github.com/githubnext/projections/tree/bf0dd08c2f1ca615d2a9830db0d92ea21e3d302a/) · [Current source](https://github.com/githubnext/projections/tree/34d3cdf0a6e87e8144574da4cce77b2736dc1a80/) · [Upstream code diff](https://github.com/githubnext/projections/compare/bf0dd08c2f1ca615d2a9830db0d92ea21e3d302a...34d3cdf0a6e87e8144574da4cce77b2736dc1a80)

| Changed | Before | After |
| --- | --- | --- |
| Description | Project the commit the job checked out (or, opted in, compare a pull request with its merge base) in CI, report each projection in the job summary and upload them as an artifact | Project the commit the job checked out in CI, report each projection in the job summary and upload them as an artifact, for viewers and projections compare --ci to compare |
| Input: comment | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Also post the summary as one pull request comment, updated on each run (needs pull-requests write). It reports the comparison with compare, else the checked-out merge commit&#x27;s projections.&quot;} | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Also post the summary as one pull request comment, updated on each run (needs pull-requests write). Like the summary, it reports only this run&#x27;s own projections.&quot;} |
| Input: compare | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;On pull requests, compare the merge base with the head (projections compare &lt;merge-base&gt;..&lt;head&gt; --definition base) instead of projecting only the commit the job checked out. Runs Git to find the merge base, so the checkout needs full history (actions/checkout with fetch-depth 0); snapshots then render both sides. Pushes always project the pushed commit.&quot;} | null |
| Input: enforce | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Fail the job when a projection&#x27;s structural rules fail (.github/projections/&lt;id&gt;.rules.yaml: a required rule with an unexcepted violation, a rule that errs, a stale or loose exception, or rules that can&#x27;t be enforced). Each verification is in the artifact beside its extraction, and its violations are annotations either way. &#x27;false&#x27; reports them without failing.&quot;} |
| Input: fail-on-error | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Fail the job when any projection fails. By default failures are reported per projection and the job succeeds.&quot;} | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Fail the job when any projection fails. By default failures are reported per projection and the job succeeds. A projection whose build outputs this job didn&#x27;t produce is reported as not produced, which never fails the job.&quot;} |
| Input: reuse-base-artifact | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;With compare, reuse the merge base&#x27;s own projections artifact (from the newest successful run of this workflow file for that commit, for a push or a pull request from this repository, never a fork&#x27;s) instead of extracting the base again. The CLI verifies every reused extraction; without one, the base is extracted here, in a workspace prepared by the repository&#x27;s environment file when trust is true.&quot;} | null |
| Input: snapshots | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Projection IDs (separated by commas, spaces or newlines) to render as PNG snapshots, light and dark, with the real renderer in the runner&#x27;s installed Chrome, Chromium or Edge (GitHub-hosted runners have Chrome). The projected commit is rendered; only with compare are a pull request&#x27;s merge base and head both rendered. The images are uploaded as the &lt;artifact-name&gt;-snapshots artifact. Empty renders none.&quot;} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Projection IDs (separated by commas, spaces or newlines) to render as PNG snapshots, light and dark, with the real renderer in the runner&#x27;s installed Chrome, Chromium or Edge (GitHub-hosted runners have Chrome), of the projected commit. The images are uploaded as the &lt;artifact-name&gt;-snapshots artifact. Empty renders none.&quot;} |
| Input: snapshots-branch | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;On pull requests from this repository, commit the snapshots (with compare, before and after) to this dedicated branch (created without history when missing) under pull/&lt;number&gt;/, so the comment can show them. Needs contents: write. Empty, or a pull request from a fork, links the snapshots artifact instead.&quot;} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;On pull requests from this repository, commit the snapshots to this dedicated branch (created without history when missing) under pull/&lt;number&gt;/, so the comment can show them. Needs contents: write. Empty, or a pull request from a fork, links the snapshots artifact instead.&quot;} |
| Input: summary | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Write each projection&#x27;s result, steps and changes to the job summary&quot;} | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Write what the run projected, each projection&#x27;s result and how to compare them to the job summary&quot;} |
| Outputs | \[&quot;artifact-id&quot;, &quot;attestation-url&quot;, &quot;cli-version&quot;, &quot;directory&quot;, &quot;failed&quot;, &quot;manifest&quot;, &quot;projections&quot;, &quot;snapshots-artifact-id&quot;, &quot;snapshots-commit&quot;, &quot;snapshots-directory&quot;\] | \[&quot;artifact-id&quot;, &quot;attestation-url&quot;, &quot;cli-version&quot;, &quot;directory&quot;, &quot;failed&quot;, &quot;manifest&quot;, &quot;not-produced&quot;, &quot;projections&quot;, &quot;snapshots-artifact-id&quot;, &quot;snapshots-commit&quot;, &quot;snapshots-directory&quot;, &quot;verification-failed&quot;\] |
| Selected SHA | bf0dd08c2f1ca615d2a9830db0d92ea21e3d302a | 34d3cdf0a6e87e8144574da4cce77b2736dc1a80 |
| Selected tag | v0.3.5 | v0.3.6 |

## gradle-update/update-gradle-wrapper-action

[Previous source](https://github.com/gradle-update/update-gradle-wrapper-action) · [Current source](https://github.com/gradle-update/update-gradle-wrapper-action/tree/512b1875f3b6270828abfe77b247d5895a2da1e5/)

| Changed | Before | After |
| --- | --- | --- |
| Input: base-branch | null | {&quot;description&quot;: &quot;Base branch where the action will run and update the Gradle Wrapper.&quot;, &quot;required&quot;: false} |
| Input: commit-message-template | null | {&quot;default&quot;: &quot;Update Gradle Wrapper from %sourceVersion% to %targetVersion%&quot;, &quot;description&quot;: &quot;Template used for commit message. Use %sourceVersion% and %targetVersion%\\nto refer to the source and target versions of the Gradle Wrapper.\\nThere are cases in which the source version of the Gradle Wrapper can not\\nbe determined successfully. In such cases, the string &#x27;undefined&#x27; will be\\nused to replace the source version placeholder.\\n&quot;, &quot;required&quot;: false} |
| Input: distributions-base-url | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Use a custom base url to download the distributions file.&quot;, &quot;required&quot;: false} |
| Input: labels | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;List of labels to set on the Pull Request (comma or newline-separated).&quot;, &quot;required&quot;: false} |
| Input: merge-method | null | {&quot;description&quot;: &quot;Which merge method to use for auto-merge (either \`MERGE\`, \`REBASE\`, or \`SQUASH\`).  If unset, auto-merge will not be enabled on opened PRs.&quot;, &quot;required&quot;: false} |
| Input: paths | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;List of paths where to search for Gradle Wrapper files (comma or newline-separated).&quot;, &quot;required&quot;: false} |
| Input: paths-ignore | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;List of paths to be excluded when searching for Gradle Wrapper files (comma or newline-separated).&quot;, &quot;required&quot;: false} |
| Input: pr-message-template | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Template used for PR description. Use %sourceVersion% and %targetVersion%\\nto refer to the source and target versions of the Gradle Wrapper.\\nThere are cases in which the source version of the Gradle Wrapper can not\\nbe determined successfully. In such cases, the string &#x27;undefined&#x27; will be\\nused to replace the source version placeholder.\\n&quot;, &quot;required&quot;: false} |
| Input: pr-title-template | null | {&quot;default&quot;: &quot;Update Gradle Wrapper from %sourceVersion% to %targetVersion%&quot;, &quot;description&quot;: &quot;Template used for PR title. Use %sourceVersion% and %targetVersion% to\\nrefer to the source and target versions of the Gradle Wrapper.\\nThere are cases in which the source version of the Gradle Wrapper can not\\nbe determined successfully. In such cases, the string &#x27;undefined&#x27; will be\\nused to replace the source version placeholder.\\n&quot;, &quot;required&quot;: false} |
| Input: release-channel | null | {&quot;default&quot;: &quot;stable&quot;, &quot;description&quot;: &quot;Gradle release channel to be used (either \`stable\` or \`release-candidate\`).&quot;, &quot;required&quot;: false} |
| Input: repo-token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Access token for the repository, e.g. \`{{ secrets.GITHUB\_TOKEN }}\`.&quot;, &quot;required&quot;: false} |
| Input: reviewers | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;List of users to request a review from (comma or newline-separated).&quot;, &quot;required&quot;: false} |
| Input: set-distribution-checksum | null | {&quot;default&quot;: true, &quot;description&quot;: &quot;Whether to set the \`distributionSha256Sum\` property in \`gradle-wrapper.properties\`.&quot;, &quot;required&quot;: false} |
| Input: target-branch | null | {&quot;description&quot;: &quot;Branch to create the Pull Request against.&quot;, &quot;required&quot;: false} |
| Input: team-reviewers | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;List of teams to request a review from (comma or newline-separated).&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[\] |
| Runtime | null | node20 |
| Security | unknown | clean |
| Selected SHA | null | 512b1875f3b6270828abfe77b247d5895a2da1e5 |
| Selected tag | null | v2.1.0 |

## hoverkraft-tech/compose-action

[Previous source](https://github.com/hoverkraft-tech/compose-action/tree/2b5b9a275511b1f6f417d2095608d6290c10aec4/) · [Current source](https://github.com/hoverkraft-tech/compose-action/tree/a11583f8f7c6a024b6092da4a36014dc1b086505/) · [Upstream code diff](https://github.com/hoverkraft-tech/compose-action/compare/2b5b9a275511b1f6f417d2095608d6290c10aec4...a11583f8f7c6a024b6092da4a36014dc1b086505)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 2b5b9a275511b1f6f417d2095608d6290c10aec4 | a11583f8f7c6a024b6092da4a36014dc1b086505 |
| Selected tag | v3.2.2 | v3.2.3 |

## jdx/mise-action

[Previous source](https://github.com/jdx/mise-action/tree/7e2b3c3d1450331892809a84e22e30e3f52c1e92/) · [Current source](https://github.com/jdx/mise-action/tree/138657d3802327733c2c415677eb495ff96a46ca/) · [Upstream code diff](https://github.com/jdx/mise-action/compare/7e2b3c3d1450331892809a84e22e30e3f52c1e92...138657d3802327733c2c415677eb495ff96a46ca)

| Changed | Before | After |
| --- | --- | --- |
| Input: cache\_tasks | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;\[experimental\] Also restore and save mise&#x27;s task artifact cache (MISE\_TASK\_CACHE\_DIR, else the task-artifacts directory under mise&#x27;s cache directory) when \`cache\` is true. It is restored after mise is installed and saved in the post step, after your tasks have run. mise still decides whether a cached entry applies. Task outputs and logs are stored, so don&#x27;t enable it for tasks that write secrets.&quot;, &quot;required&quot;: false} |
| Input: cache\_tasks\_key | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Added to the task cache key prefix, so jobs that should not share task artifacts (for example, matrix entries running different tasks) restore and save separately. Each job always saves under a key of its own.&quot;, &quot;required&quot;: false} |
| Input: cache\_tasks\_save\_on\_pull\_request | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;if true, \`cache\_tasks\` also saves the task cache on pull\_request events. By default pull requests only restore it, so an untrusted change can&#x27;t write entries that later runs restore.&quot;, &quot;required&quot;: false} |
| Selected SHA | 7e2b3c3d1450331892809a84e22e30e3f52c1e92 | 138657d3802327733c2c415677eb495ff96a46ca |
| Selected tag | v5.5.0 | v5.6.0 |

## node9-ai/node9-proxy

[Previous source](https://github.com/node9-ai/node9-proxy/tree/65d7e3c0b2aa4df72ea2f3e050f9a4f7621a4958/) · [Current source](https://github.com/node9-ai/node9-proxy/tree/9b588bdded3cc4e3856928b946b54807a5844e98/) · [Upstream code diff](https://github.com/node9-ai/node9-proxy/compare/65d7e3c0b2aa4df72ea2f3e050f9a4f7621a4958...9b588bdded3cc4e3856928b946b54807a5844e98)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 65d7e3c0b2aa4df72ea2f3e050f9a4f7621a4958 | 9b588bdded3cc4e3856928b946b54807a5844e98 |
| Selected tag | v2.85.0 | v2.85.1 |

## openai/codex-action

[Previous source](https://github.com/openai/codex-action/tree/306c6a196a99dcc6582530c396a19d2672d5e9ec/) · [Current source](https://github.com/openai/codex-action/tree/7c536bb5d85a1862fb9196883f1e73ac7f857114/) · [Upstream code diff](https://github.com/openai/codex-action/compare/306c6a196a99dcc6582530c396a19d2672d5e9ec...7c536bb5d85a1862fb9196883f1e73ac7f857114)

| Changed | Before | After |
| --- | --- | --- |
| Findings | \[\[&quot;adhoc-packages&quot;, &quot;warning&quot;, &quot;ad-hoc installation of packages&quot;\], \[&quot;adhoc-packages&quot;, &quot;warning&quot;, &quot;ad-hoc installation of packages&quot;\]\] | \[\] |
| Input: codex-version | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Version of \`@openai/codex\` to install.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Version to install for both \`@openai/codex\` and \`@openai/codex-responses-api-proxy\`.&quot;, &quot;required&quot;: false} |
| Input: github-oidc | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Authenticate the proxy with GitHub OIDC. Requires id-token: write, identity-provider-id, and service-account-id.&quot;, &quot;required&quot;: false} |
| Input: identity-provider-id | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;OpenAI workload identity provider ID. Requires github-oidc: true.&quot;, &quot;required&quot;: false} |
| Input: oidc-audience | null | {&quot;default&quot;: &quot;https://api.openai.com&quot;, &quot;description&quot;: &quot;Audience configured on the OpenAI workload identity provider. Used with github-oidc.&quot;, &quot;required&quot;: false} |
| Input: prompt | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Prompt to pass to Codex. \`prompt\` or \`prompt-file\` must be provided.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Inline prompt. To run Codex, supply exactly one of \`prompt\` or \`prompt-file\`. Omit both for setup only.&quot;, &quot;required&quot;: false} |
| Input: prompt-file | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Path to file that contains the prompt to pass to Codex. \`prompt\` or \`prompt-file\` must be provided.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Prompt file path relative to the repository root. Mutually exclusive with \`prompt\`. Omit both for setup only.&quot;, &quot;required&quot;: false} |
| Input: responses-api-endpoint | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Optional Responses API endpoint override, e.g. https://example.openai.azure.com/openai/v1/responses. Defaults to the proxy&#x27;s built-in endpoint when empty.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;New proxies use the OpenAI endpoint by default. An override requires \`openai-api-key\`. Reuse keeps the original endpoint.&quot;, &quot;required&quot;: false} |
| Input: service-account-id | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;OpenAI service account ID selected by the workload identity mapping. Requires github-oidc: true.&quot;, &quot;required&quot;: false} |
| Security | warning | clean |
| Selected SHA | 306c6a196a99dcc6582530c396a19d2672d5e9ec | 7c536bb5d85a1862fb9196883f1e73ac7f857114 |
| Selected tag | v1.14 | v1.15 |

## openqodex/openqodex

[Previous source](https://github.com/openqodex/openqodex/tree/5c7dbbd5593a036ecd9a119c5ff046ec18b99ce1/) · [Current source](https://github.com/openqodex/openqodex/tree/16135c1ac5a25f75052dcc17fb19cc605195d3f4/) · [Upstream code diff](https://github.com/openqodex/openqodex/compare/5c7dbbd5593a036ecd9a119c5ff046ec18b99ce1...16135c1ac5a25f75052dcc17fb19cc605195d3f4)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;default&quot;: &quot;0.28.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;0.29.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} |
| Selected SHA | 5c7dbbd5593a036ecd9a119c5ff046ec18b99ce1 | 16135c1ac5a25f75052dcc17fb19cc605195d3f4 |
| Selected tag | v0.28.0 | v0.29.0 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/4c869d474c6dbee54234b6d311124eedcec9729b/) · [Current source](https://github.com/pullfrog/pullfrog/tree/54e7bec06394ece168b8f40ad3eacd1262390226/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/4c869d474c6dbee54234b6d311124eedcec9729b...54e7bec06394ece168b8f40ad3eacd1262390226)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 4c869d474c6dbee54234b6d311124eedcec9729b | 54e7bec06394ece168b8f40ad3eacd1262390226 |
| Selected tag | v0.1.167 | v0.1.171 |

## reviewdog/action-hadolint

[Previous source](https://github.com/reviewdog/action-hadolint/tree/a3bc84c51f4ddbcbc5b91d950d0b66c15c88b113/) · [Current source](https://github.com/reviewdog/action-hadolint/tree/a1cdd83bb88786e06c66709a6c7e0862c4ba575e/) · [Upstream code diff](https://github.com/reviewdog/action-hadolint/compare/a3bc84c51f4ddbcbc5b91d950d0b66c15c88b113...a1cdd83bb88786e06c66709a6c7e0862c4ba575e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | a3bc84c51f4ddbcbc5b91d950d0b66c15c88b113 | a1cdd83bb88786e06c66709a6c7e0862c4ba575e |
| Selected tag | v1.56.0 | v1.57.0 |

## shogo82148/actions-setup-redis

[Previous source](https://github.com/shogo82148/actions-setup-redis/tree/cc4735da33e654601231009b94d3c8ea0a42bf24/) · [Current source](https://github.com/shogo82148/actions-setup-redis/tree/2d66935bafa7bfd1dbdb2279fc798ec17a231616/) · [Upstream code diff](https://github.com/shogo82148/actions-setup-redis/compare/cc4735da33e654601231009b94d3c8ea0a42bf24...2d66935bafa7bfd1dbdb2279fc798ec17a231616)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | cc4735da33e654601231009b94d3c8ea0a42bf24 | 2d66935bafa7bfd1dbdb2279fc798ec17a231616 |
| Selected tag | v1.64.0 | v1.65.0 |

## stefanzweifel/git-auto-commit-action

[Previous source](https://github.com/stefanzweifel/git-auto-commit-action/tree/d0b01107b5db882071f96de5dd4b54961ea93f4c/) · [Current source](https://github.com/stefanzweifel/git-auto-commit-action/tree/4dc6a2eaa28d93d9006234eba20f1ae71db6dced/) · [Upstream code diff](https://github.com/stefanzweifel/git-auto-commit-action/compare/d0b01107b5db882071f96de5dd4b54961ea93f4c...4dc6a2eaa28d93d9006234eba20f1ae71db6dced)

| Changed | Before | After |
| --- | --- | --- |
| Input: allow\_new\_gitlinks | null | {&quot;default&quot;: false, &quot;description&quot;: &quot;Allow the commit to add new gitlinks (mode 160000 entries, created when \`git add\` stages a directory that contains its own \`.git\` directory). By default the action fails instead. Updates to existing submodules are always allowed.&quot;, &quot;required&quot;: false} |
| Selected SHA | d0b01107b5db882071f96de5dd4b54961ea93f4c | 4dc6a2eaa28d93d9006234eba20f1ae71db6dced |
| Selected tag | v7.2.1 | v7.3.0 |

## step-security/changed-files

[Previous source](https://github.com/step-security/changed-files/tree/2e07db73e5ccdb319b9a6c7766bd46d39d304bad/) · [Current source](https://github.com/step-security/changed-files/tree/4f22382816c0c1e409ad3ef837abbb6e44e4da99/) · [Upstream code diff](https://github.com/step-security/changed-files/compare/2e07db73e5ccdb319b9a6c7766bd46d39d304bad...4f22382816c0c1e409ad3ef837abbb6e44e4da99)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 2e07db73e5ccdb319b9a6c7766bd46d39d304bad | 4f22382816c0c1e409ad3ef837abbb6e44e4da99 |
| Selected tag | v47.0.5 | v47.0.6 |

## wangyuchen5110/opencodeplugginprogram

[Previous source](https://github.com/wangyuchen5110/opencodeplugginprogram) · [Current source](https://github.com/wangyuchen5110/opencodeplugginprogram/tree/e2e0fda58f71cbdd4315d5bfe833e3f7acf5fac6/)

| Changed | Before | After |
| --- | --- | --- |
| Input: budget | null | {&quot;default&quot;: &quot;1200&quot;, &quot;description&quot;: &quot;Description token budget per model step.&quot;, &quot;required&quot;: false} |
| Input: comment | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Post the summary as a pull request comment (requires \`pull-requests: write\`).&quot;, &quot;required&quot;: false} |
| Input: extra-args | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Additional flags forwarded to \`skills-doctor check\` (space separated).&quot;, &quot;required&quot;: false} |
| Input: fail-on | null | {&quot;default&quot;: &quot;error&quot;, &quot;description&quot;: &quot;Fail the job on \`error\`, \`warn\`, or \`never\`.&quot;, &quot;required&quot;: false} |
| Input: github-token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Token used for the optional pull request comment.&quot;, &quot;required&quot;: false} |
| Input: root | null | {&quot;default&quot;: &quot;.&quot;, &quot;description&quot;: &quot;Directory to audit (defaults to the workspace root).&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;advertised-tokens&quot;, &quot;error-count&quot;, &quot;exit-code&quot;, &quot;warning-count&quot;\] |
| Runtime | null | composite |
| Security | unknown | clean |
| Selected SHA | null | e2e0fda58f71cbdd4315d5bfe833e3f7acf5fac6 |
| Selected tag | null | v0.9.12 |

## zgosalvez/github-actions-ensure-sha-pinned-actions

[Previous source](https://github.com/zgosalvez/github-actions-ensure-sha-pinned-actions/tree/76ed8a4c86957c2d27d44bab47f172193149d926/) · [Current source](https://github.com/zgosalvez/github-actions-ensure-sha-pinned-actions/tree/b1c29001515a670b71d489c8165e7ce1c27fd27a/) · [Upstream code diff](https://github.com/zgosalvez/github-actions-ensure-sha-pinned-actions/compare/76ed8a4c86957c2d27d44bab47f172193149d926...b1c29001515a670b71d489c8165e7ce1c27fd27a)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 76ed8a4c86957c2d27d44bab47f172193149d926 | b1c29001515a670b71d489c8165e7ce1c27fd27a |
| Selected tag | v5.0.11 | v5.0.12 |

## zgosalvez/github-actions-report-lcov

[Previous source](https://github.com/zgosalvez/github-actions-report-lcov/tree/7e6043a0e3ae37bc6e45291401ddea852fc750e5/) · [Current source](https://github.com/zgosalvez/github-actions-report-lcov/tree/2a73236a4b2d358e5a9e98f2bf91029b915bc484/) · [Upstream code diff](https://github.com/zgosalvez/github-actions-report-lcov/compare/7e6043a0e3ae37bc6e45291401ddea852fc750e5...2a73236a4b2d358e5a9e98f2bf91029b915bc484)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 7e6043a0e3ae37bc6e45291401ddea852fc750e5 | 2a73236a4b2d358e5a9e98f2bf91029b915bc484 |
| Selected tag | v7.2.3 | v7.2.4 |
