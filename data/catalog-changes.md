# Latest catalog changes

20 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## Added: alphadl/mesh-repair-mcp

[Source](https://github.com/alphadl/mesh-repair-mcp) — Verify an exported STL against an optional drawing contract and fail unless the verdict is ready.

New entries still require observed stability and fresh scan evidence before usage.

## apisec-inc/AI-Surface

[Previous source](https://github.com/apisec-inc/AI-Surface/tree/726fcd4aa91e2627802db09a1b6dcf7e3cc48326/) · [Current source](https://github.com/apisec-inc/AI-Surface/tree/dc0d40e166693205f7752f47597f844d544604c8/) · [Upstream code diff](https://github.com/apisec-inc/AI-Surface/compare/726fcd4aa91e2627802db09a1b6dcf7e3cc48326...dc0d40e166693205f7752f47597f844d544604c8)

| Changed | Before | After |
| --- | --- | --- |
| Input: upload-key | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Optional. The organization key shown after installing the APIsec AI Surface GitHub App. When set, the JSON report is posted to the APIsec workspace so the team sees it in one place. Source code is never uploaded.&quot;, &quot;required&quot;: false} |
| Input: upload-url | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Optional. Override the workspace ingest URL (defaults to the APIsec service).&quot;, &quot;required&quot;: false} |
| Outputs | \[&quot;json-report&quot;, &quot;risk-count&quot;, &quot;surfaces-count&quot;\] | \[&quot;json-report&quot;, &quot;risk-count&quot;, &quot;surfaces-count&quot;, &quot;workspace-url&quot;\] |
| Selected SHA | 726fcd4aa91e2627802db09a1b6dcf7e3cc48326 | dc0d40e166693205f7752f47597f844d544604c8 |
| Selected tag | v1.1.1 | v1.2.0 |

## asklokesh/loki-mode

[Previous source](https://github.com/asklokesh/loki-mode/tree/a26fd845d6f39e8f77bbdaeca948151d7c6257f4/) · [Current source](https://github.com/asklokesh/loki-mode/tree/13904e3bddc31ca9d77f14dde74e73f5993be837/) · [Upstream code diff](https://github.com/asklokesh/loki-mode/compare/a26fd845d6f39e8f77bbdaeca948151d7c6257f4...13904e3bddc31ca9d77f14dde74e73f5993be837)

| Changed | Before | After |
| --- | --- | --- |
| Scan error | No action.yml or action.yaml at asklokesh/loki-mode@a26fd845d6f39e8f77bbdaeca948151d7c6257f4 | No action.yml or action.yaml at asklokesh/loki-mode@13904e3bddc31ca9d77f14dde74e73f5993be837 |
| Selected SHA | a26fd845d6f39e8f77bbdaeca948151d7c6257f4 | 13904e3bddc31ca9d77f14dde74e73f5993be837 |
| Selected tag | v11.244.0 | v11.245.0 |

## bridgecrewio/checkov-action

[Previous source](https://github.com/bridgecrewio/checkov-action/tree/fbad74212186c2f7e34d7c9ca11520926da12d14/) · [Current source](https://github.com/bridgecrewio/checkov-action/tree/172e92467db810283fc976574dcdd08a704bc432/) · [Upstream code diff](https://github.com/bridgecrewio/checkov-action/compare/fbad74212186c2f7e34d7c9ca11520926da12d14...172e92467db810283fc976574dcdd08a704bc432)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | fbad74212186c2f7e34d7c9ca11520926da12d14 | 172e92467db810283fc976574dcdd08a704bc432 |
| Selected tag | v12.3150.0 | v12.3151.0 |

## Added: DecispherHQ/decision-guardian

[Source](https://github.com/DecispherHQ/decision-guardian) — Surface architectural decision context on Pull Requests. Shift from passive documentation to active enforcement.

New entries still require observed stability and fresh scan evidence before usage.

## githubnext/projections

[Previous source](https://github.com/githubnext/projections/tree/cad59273e0d78e465035c1435d7c6c5ab4921b46/) · [Current source](https://github.com/githubnext/projections/tree/c0d19fff983fc14f23d59643c0fb99c5ca608dd9/) · [Upstream code diff](https://github.com/githubnext/projections/compare/cad59273e0d78e465035c1435d7c6c5ab4921b46...c0d19fff983fc14f23d59643c0fb99c5ca608dd9)

| Changed | Before | After |
| --- | --- | --- |
| Description | Project the commit the job checked out in CI, report each projection in the job summary and upload them as an artifact, for viewers and projections compare --ci to compare | Project the commit the job checked out in CI, and only that commit, report each projection in the job summary and upload them as an artifact, for viewers, projections compare --ci and the compare command to compare |
| Input: artifact-profile | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Path, relative to the workspace, of a JSON file of the limits a destination of the artifact accepts (an artifact profile: projections, files, manifestBytes, documentBytes.extraction and documentBytes.verification, and optionally totalBytes). The artifact is checked against it before it is uploaded, and the step fails, naming what exceeds which limit, rather than publish one that destination would reject. Empty checks only the Action&#x27;s own limits, which are what the CLI imports.&quot;} |
| Input: comment | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Also post the summary as one pull request comment, updated on each run (needs pull-requests write). Like the summary, it reports only this run&#x27;s own projections.&quot;} | {&quot;default&quot;: &quot;false&quot;, &quot;deprecationMessage&quot;: &quot;Use githubnext/projections/.github/workflows/pull-request.yml@v0 on workflow\_run, or the comment command githubnext/projections/comment@v0 (docs/setup/ci.md#pull-request-comments).&quot;, &quot;description&quot;: &quot;Deprecated: the pull request workflow&#x27;s comment command replaces it, with what the pull request changes. Until it is removed, also posts the summary as one pull request comment, updated on each run (needs pull-requests write).&quot;} |
| Input: enforce | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Fail the job when a projection&#x27;s structural rules fail (.github/projections/&lt;id&gt;/rules.yaml: a required rule with an unexcepted violation, a rule that errs, a stale or loose exception, or rules that can&#x27;t be enforced). Each verification is in the artifact beside its extraction, and its violations are annotations either way. &#x27;false&#x27; reports them without failing.&quot;} | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Fail the job when a projection&#x27;s structural rules fail (.github/projections/&lt;id&gt;/rules.yaml: a required rule with an unexcepted violation, a rule that errs, a stale or loose exception, or rules that can&#x27;t be enforced). Each verification is in the artifact with its extraction, and its violations are annotations either way. &#x27;false&#x27; reports them without failing.&quot;} |
| Input: snapshots-branch | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;On pull requests from this repository, commit the snapshots to this dedicated branch (created without history when missing) under pull/&lt;number&gt;/, so the comment can show them. Needs contents: write. Empty, or a pull request from a fork, links the snapshots artifact instead.&quot;} | {&quot;default&quot;: &quot;&quot;, &quot;deprecationMessage&quot;: &quot;Use the branch input of githubnext/projections/publish@v0 (docs/setup/ci.md#publishing-snapshots).&quot;, &quot;description&quot;: &quot;Deprecated: publish&#x27;s branch replaces it. Until it is removed, on pull requests from this repository, commits the snapshots to this dedicated branch under pull/&lt;number&gt;/. Needs contents: write.&quot;} |
| Input: snapshots-commit | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;On pushes to the default branch, commit the snapshots to snapshots-path, for example to embed them in a README. Skipped when they are unchanged or the branch moved on. Needs contents: write.&quot;} | {&quot;default&quot;: &quot;false&quot;, &quot;deprecationMessage&quot;: &quot;Use githubnext/projections/publish@v0 in a job of its own with contents: write (docs/setup/ci.md#publishing-snapshots).&quot;, &quot;description&quot;: &quot;Deprecated: commit snapshots with githubnext/projections/publish@v0 in a job of its own instead. Until it is removed, on pushes to the default branch, commits the snapshots to snapshots-path. Needs contents: write.&quot;} |
| Input: snapshots-commit-message | {&quot;default&quot;: &quot;Update Projections snapshots&quot;, &quot;description&quot;: &quot;Commit message for snapshots-commit&quot;} | {&quot;default&quot;: &quot;Update Projections snapshots&quot;, &quot;deprecationMessage&quot;: &quot;Use the message input of githubnext/projections/publish@v0 (docs/setup/ci.md#publishing-snapshots).&quot;, &quot;description&quot;: &quot;Deprecated, with snapshots-commit; publish&#x27;s message replaces it. Commit message for snapshots-commit.&quot;} |
| Input: snapshots-path | {&quot;default&quot;: &quot;.github/projections/snapshots&quot;, &quot;description&quot;: &quot;Repository directory for committed snapshots (&lt;id&gt;.light.png and &lt;id&gt;.dark.png)&quot;} | {&quot;default&quot;: &quot;.github/projections/snapshots&quot;, &quot;deprecationMessage&quot;: &quot;Use the path input of githubnext/projections/publish@v0 (docs/setup/ci.md#publishing-snapshots).&quot;, &quot;description&quot;: &quot;Deprecated, with snapshots-commit; publish&#x27;s path replaces it. Repository directory for committed snapshots.&quot;} |
| Outputs | \[&quot;artifact-id&quot;, &quot;attestation-url&quot;, &quot;cli-version&quot;, &quot;directory&quot;, &quot;failed&quot;, &quot;manifest&quot;, &quot;not-produced&quot;, &quot;projections&quot;, &quot;snapshots-artifact-id&quot;, &quot;snapshots-commit&quot;, &quot;snapshots-directory&quot;, &quot;verification-failed&quot;\] | \[&quot;artifact-id&quot;, &quot;attestation-url&quot;, &quot;cli-path&quot;, &quot;cli-version&quot;, &quot;directory&quot;, &quot;failed&quot;, &quot;manifest&quot;, &quot;not-produced&quot;, &quot;projections&quot;, &quot;snapshots-artifact-id&quot;, &quot;snapshots-commit&quot;, &quot;snapshots-directory&quot;, &quot;verification-failed&quot;\] |
| Selected SHA | cad59273e0d78e465035c1435d7c6c5ab4921b46 | c0d19fff983fc14f23d59643c0fb99c5ca608dd9 |
| Selected tag | v0.5.0 | v0.6.0 |

## hermes-labs-ai/lintlang

[Previous source](https://github.com/hermes-labs-ai/lintlang/tree/8c624b1cc71d99b57efc92148ac8d3e05209e45c/) · [Current source](https://github.com/hermes-labs-ai/lintlang/tree/cdc8a88c1fb212a5384728ab0a2f5e4ca74107c9/) · [Upstream code diff](https://github.com/hermes-labs-ai/lintlang/compare/8c624b1cc71d99b57efc92148ac8d3e05209e45c...cdc8a88c1fb212a5384728ab0a2f5e4ca74107c9)

| Changed | Before | After |
| --- | --- | --- |
| Input: exclude | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Directory scan exclusions, one glob per line relative to each root. Explicit file inputs still run.&quot;, &quot;required&quot;: false} |
| Input: min-severity | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Filter findings before applying fail-on. Choose info (default), low, medium, high, or critical.&quot;, &quot;required&quot;: false} |
| Input: path | {&quot;description&quot;: &quot;File or directory containing agent instructions to scan.&quot;, &quot;required&quot;: true} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;One literal file or directory to scan. Set either path or paths.&quot;, &quot;required&quot;: false} |
| Input: paths | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Files or directories to scan together, one literal path per line. Blank lines are ignored.&quot;, &quot;required&quot;: false} |
| Selected SHA | 8c624b1cc71d99b57efc92148ac8d3e05209e45c | cdc8a88c1fb212a5384728ab0a2f5e4ca74107c9 |
| Selected tag | v0.9.0 | v0.10.0 |

## hooosberg/SOP.md

[Previous source](https://github.com/hooosberg/SOP.md/tree/3b854741c64e67c073f43b7b1f968ada1acd645d/) · [Current source](https://github.com/hooosberg/SOP.md/tree/93bcfa1fc34561ab5a85bf43862929728ed00fc4/) · [Upstream code diff](https://github.com/hooosberg/SOP.md/compare/3b854741c64e67c073f43b7b1f968ada1acd645d...93bcfa1fc34561ab5a85bf43862929728ed00fc4)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 3b854741c64e67c073f43b7b1f968ada1acd645d | 93bcfa1fc34561ab5a85bf43862929728ed00fc4 |
| Selected tag | v0.3.11 | v0.3.12 |

## kerlenton/mcpsnoop

[Previous source](https://github.com/kerlenton/mcpsnoop/tree/c02eb29154b6028b41ae669df57ef03ecc789ef4/) · [Current source](https://github.com/kerlenton/mcpsnoop/tree/3d6cbbc2067275a21d9a1674c93388ec38e53475/) · [Upstream code diff](https://github.com/kerlenton/mcpsnoop/compare/c02eb29154b6028b41ae669df57ef03ecc789ef4...3d6cbbc2067275a21d9a1674c93388ec38e53475)

| Changed | Before | After |
| --- | --- | --- |
| Input: fail-on | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Comma-separated signals to fail on, any of error, invalid, warn, mismatch,\\npending, late-result, duplicate, drift, loosened, deprecated, incomplete,\\nschema, annotations, instruction, injection, deadline. Defaults to the CLI&#x27;s own\\ndefault, error,invalid,warn.\\n&quot;} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Comma-separated signals to fail on, any of error, invalid, warn, mismatch,\\npending, late-result, duplicate, drift, loosened, deprecated, incomplete,\\nschema, annotations, instruction, injection, deadline, revision. Defaults to the CLI&#x27;s own\\ndefault, error,invalid,warn.\\n&quot;} |
| Input: version | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Which mcpsnoop to install, for example v0.29.0. Defaults to the release you\\npinned the action to, so normally there is nothing to set. Needed only when\\npinning a branch or a commit, which names no release.\\n&quot;} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Which mcpsnoop to install, for example v0.31.0. Defaults to the release you\\npinned the action to, so normally there is nothing to set. Needed only when\\npinning a branch or a commit, which names no release.\\n&quot;} |
| Selected SHA | c02eb29154b6028b41ae669df57ef03ecc789ef4 | 3d6cbbc2067275a21d9a1674c93388ec38e53475 |
| Selected tag | v0.29.0 | v0.31.0 |

## mikefarah/yq

[Previous source](https://github.com/mikefarah/yq/tree/f2944b823f84906a127dbd29e4c2a3e60c4e550e/) · [Current source](https://github.com/mikefarah/yq/tree/c445872bc57a912fb752f753abb620fd249f8f09/) · [Upstream code diff](https://github.com/mikefarah/yq/compare/f2944b823f84906a127dbd29e4c2a3e60c4e550e...c445872bc57a912fb752f753abb620fd249f8f09)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | f2944b823f84906a127dbd29e4c2a3e60c4e550e | c445872bc57a912fb752f753abb620fd249f8f09 |
| Selected tag | v4.54.3 | v4.55.1 |

## necoz-oss/changelog-bot

[Previous source](https://github.com/necoz-oss/changelog-bot) · [Current source](https://github.com/necoz-oss/changelog-bot/tree/fe97d2f1a2108f5ba135266ee88477a2a48faf69/)

| Changed | Before | After |
| --- | --- | --- |
| Input: audience | null | {&quot;description&quot;: &quot;Changelog audience (all\|user)&quot;, &quot;required&quot;: false} |
| Input: base-branch | null | {&quot;description&quot;: &quot;Base branch for the PR&quot;, &quot;required&quot;: false} |
| Input: changelog-path | null | {&quot;description&quot;: &quot;Path to CHANGELOG file&quot;, &quot;required&quot;: false} |
| Input: check | null | {&quot;description&quot;: &quot;If &#x27;true&#x27;, fail when the committed changelog differs from generated output, without writing or PR&quot;, &quot;required&quot;: false} |
| Input: config-path | null | {&quot;description&quot;: &quot;Path to changelog-bot JSON config file&quot;, &quot;required&quot;: false} |
| Input: dry-run | null | {&quot;description&quot;: &quot;If &#x27;true&#x27;, print updated changelog without writing or PR&quot;, &quot;required&quot;: false} |
| Input: dry-run-json-report | null | {&quot;description&quot;: &quot;If &#x27;true&#x27;, print dry-run provider diagnostics as JSON&quot;, &quot;required&quot;: false} |
| Input: fail-on-llm-error | null | {&quot;description&quot;: &quot;If &#x27;true&#x27;, fail instead of falling back when provider calls fail&quot;, &quot;required&quot;: false} |
| Input: full-changelog | null | {&quot;description&quot;: &quot;Show the Full Changelog comparison line (&#x27;true&#x27; or &#x27;false&#x27;)&quot;, &quot;required&quot;: false} |
| Input: heading-link-style | null | {&quot;description&quot;: &quot;Link style for the generated version heading (reference\|inline\|plain)&quot;, &quot;required&quot;: false} |
| Input: instructions | null | {&quot;description&quot;: &quot;Additional changelog writing and grouping instructions&quot;, &quot;required&quot;: false} |
| Input: instructions-file | null | {&quot;description&quot;: &quot;Path to a file with additional changelog instructions&quot;, &quot;required&quot;: false} |
| Input: language | null | {&quot;description&quot;: &quot;Language for generated changelog prose&quot;, &quot;required&quot;: false} |
| Input: minimum-package-age-days | null | {&quot;default&quot;: &quot;0&quot;, &quot;description&quot;: &quot;Minimum age in days required for the npm package version resolved from npm-version&quot;, &quot;required&quot;: false} |
| Input: no-ai | null | {&quot;description&quot;: &quot;If &#x27;true&#x27;, skip all provider calls and use deterministic output&quot;, &quot;required&quot;: false} |
| Input: npm-version | null | {&quot;default&quot;: &quot;latest&quot;, &quot;description&quot;: &quot;npm dist-tag or version range for @nyaomaru/changelog-bot&quot;, &quot;required&quot;: false} |
| Input: output | null | {&quot;description&quot;: &quot;Changelog delivery destination (pull-request\|file\|stdout)&quot;, &quot;required&quot;: false} |
| Input: provider | null | {&quot;description&quot;: &quot;LLM provider to use (openai\|anthropic\|gemini\|xai)&quot;, &quot;required&quot;: false} |
| Input: release-body | null | {&quot;description&quot;: &quot;Additional release notes body to merge in&quot;, &quot;required&quot;: false} |
| Input: release-name | null | {&quot;description&quot;: &quot;Display name for the version (without &#x27;v&#x27;)&quot;, &quot;required&quot;: false} |
| Input: release-tag | null | {&quot;description&quot;: &quot;Git ref (tag or HEAD) to generate changelog for&quot;, &quot;required&quot;: false} |
| Input: require-provider | null | {&quot;description&quot;: &quot;If &#x27;true&#x27;, fail when the selected provider API key is missing&quot;, &quot;required&quot;: false} |
| Input: why | null | {&quot;description&quot;: &quot;If &#x27;true&#x27;, extract short WHY notes from PR descriptions&quot;, &quot;required&quot;: false} |
| Input: why-confidence | null | {&quot;description&quot;: &quot;Minimum provider confidence for WHY notes (low\|medium\|high)&quot;, &quot;required&quot;: false} |
| Input: why-engine | null | {&quot;description&quot;: &quot;WHY extraction engine to use (llm\|jev)&quot;, &quot;required&quot;: false} |
| Input: why-label | null | {&quot;description&quot;: &quot;Label used for rendered WHY notes&quot;, &quot;required&quot;: false} |
| Input: why-max-chars-per-pr | null | {&quot;description&quot;: &quot;Maximum preprocessed candidate characters sent per PR for WHY extraction&quot;, &quot;required&quot;: false} |
| Input: why-max-prs | null | {&quot;description&quot;: &quot;Maximum number of PRs to inspect for WHY extraction&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;release-notes&quot;\] |
| Runtime | null | composite |
| Security | unknown | clean |
| Selected SHA | null | fe97d2f1a2108f5ba135266ee88477a2a48faf69 |
| Selected tag | null | v0.14.0 |

## node9-ai/node9-proxy

[Previous source](https://github.com/node9-ai/node9-proxy/tree/235383b226a6fcacc36e3ffbb8d3687b8e88a61b/) · [Current source](https://github.com/node9-ai/node9-proxy/tree/18d34595f86e1860177e6c17807ffb80c5dca157/) · [Upstream code diff](https://github.com/node9-ai/node9-proxy/compare/235383b226a6fcacc36e3ffbb8d3687b8e88a61b...18d34595f86e1860177e6c17807ffb80c5dca157)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 235383b226a6fcacc36e3ffbb8d3687b8e88a61b | 18d34595f86e1860177e6c17807ffb80c5dca157 |
| Selected tag | v2.89.0 | v2.92.2 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/3d7318c167f71faca9a3f0382a6ee33d9039b201/) · [Current source](https://github.com/pullfrog/pullfrog/tree/9d852ec0324b229b60a0039648a135a7f2c81f74/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/3d7318c167f71faca9a3f0382a6ee33d9039b201...9d852ec0324b229b60a0039648a135a7f2c81f74)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 3d7318c167f71faca9a3f0382a6ee33d9039b201 | 9d852ec0324b229b60a0039648a135a7f2c81f74 |
| Selected tag | v0.1.179 | v0.1.182 |

## rhysd/action-setup-vim

[Previous source](https://github.com/rhysd/action-setup-vim/tree/febef33995d6649302e9d88dda81e071b68f16a7/) · [Current source](https://github.com/rhysd/action-setup-vim/tree/6bdd3f21930f4d3603cae241f2addd0df566dad8/) · [Upstream code diff](https://github.com/rhysd/action-setup-vim/compare/febef33995d6649302e9d88dda81e071b68f16a7...6bdd3f21930f4d3603cae241f2addd0df566dad8)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | febef33995d6649302e9d88dda81e071b68f16a7 | 6bdd3f21930f4d3603cae241f2addd0df566dad8 |
| Selected tag | v1.6.1 | v1.6.2 |

## sarisia/actions-status-discord

[Previous source](https://github.com/sarisia/actions-status-discord/tree/485f8b89deae0f74947707ce06b866d96b11cbe9/) · [Current source](https://github.com/sarisia/actions-status-discord/tree/6503b7955d5dbd166d3800b17ebdb5e0cb965443/) · [Upstream code diff](https://github.com/sarisia/actions-status-discord/compare/485f8b89deae0f74947707ce06b866d96b11cbe9...6503b7955d5dbd166d3800b17ebdb5e0cb965443)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 485f8b89deae0f74947707ce06b866d96b11cbe9 | 6503b7955d5dbd166d3800b17ebdb5e0cb965443 |
| Selected tag | v1.17.0 | v1.17.1 |

## sbt/setup-sbt

[Previous source](https://github.com/sbt/setup-sbt/tree/20cf087132cf939c160f0e53f87ba33634003e3e/) · [Current source](https://github.com/sbt/setup-sbt/tree/95665340d6dfc3a033181b5434050fc8f64a0fa3/) · [Upstream code diff](https://github.com/sbt/setup-sbt/compare/20cf087132cf939c160f0e53f87ba33634003e3e...95665340d6dfc3a033181b5434050fc8f64a0fa3)

| Changed | Before | After |
| --- | --- | --- |
| Input: sbt-runner-version | {&quot;default&quot;: &quot;2.1.1&quot;, &quot;description&quot;: &quot;The runner version (The actual version is controlled via project/build.properties)&quot;, &quot;required&quot;: true} | {&quot;default&quot;: &quot;2.1.2&quot;, &quot;description&quot;: &quot;The runner version (The actual version is controlled via project/build.properties)&quot;, &quot;required&quot;: true} |
| Selected SHA | 20cf087132cf939c160f0e53f87ba33634003e3e | 95665340d6dfc3a033181b5434050fc8f64a0fa3 |
| Selected tag | v1.5.16 | v1.6.0 |

## softprops/action-gh-release

[Previous source](https://github.com/softprops/action-gh-release/tree/88b783939ccdbabad21b9a37510aed7fad5f2e60/) · [Current source](https://github.com/softprops/action-gh-release/tree/76df9a0d4636bcedaa4271df5a97749b18adabf5/) · [Upstream code diff](https://github.com/softprops/action-gh-release/compare/88b783939ccdbabad21b9a37510aed7fad5f2e60...76df9a0d4636bcedaa4271df5a97749b18adabf5)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 88b783939ccdbabad21b9a37510aed7fad5f2e60 | 76df9a0d4636bcedaa4271df5a97749b18adabf5 |
| Selected tag | v3.0.5 | v3.0.6 |

## taiki-e/setup-cross-toolchain-action

[Previous source](https://github.com/taiki-e/setup-cross-toolchain-action/tree/badc3f6f9c8610857f621ec458a1507c54bf4484/) · [Current source](https://github.com/taiki-e/setup-cross-toolchain-action/tree/2c4f1f98ffaee85d11b5409fb11d468fa847abf2/) · [Upstream code diff](https://github.com/taiki-e/setup-cross-toolchain-action/compare/badc3f6f9c8610857f621ec458a1507c54bf4484...2c4f1f98ffaee85d11b5409fb11d468fa847abf2)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | badc3f6f9c8610857f621ec458a1507c54bf4484 | 2c4f1f98ffaee85d11b5409fb11d468fa847abf2 |
| Selected tag | v1.44.1 | v1.45.0 |

## tmatens/compose-lint

[Previous source](https://github.com/tmatens/compose-lint/tree/327c8f3e62925ed5f206fdef8a34b1b358d9946c/) · [Current source](https://github.com/tmatens/compose-lint/tree/80d2e0952d0eef044ea19e49c4836c93a31561bd/) · [Upstream code diff](https://github.com/tmatens/compose-lint/compare/327c8f3e62925ed5f206fdef8a34b1b358d9946c...80d2e0952d0eef044ea19e49c4836c93a31561bd)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 327c8f3e62925ed5f206fdef8a34b1b358d9946c | 80d2e0952d0eef044ea19e49c4836c93a31561bd |
| Selected tag | v1.11.0 | v1.11.1 |

## vmactions/freebsd-vm

[Previous source](https://github.com/vmactions/freebsd-vm/tree/811efaaac0668df8bfb8308c3ec997b5ab50037b/) · [Current source](https://github.com/vmactions/freebsd-vm/tree/ce0e1b31d546d0c27ad43c9ec18f10bca2487915/) · [Upstream code diff](https://github.com/vmactions/freebsd-vm/compare/811efaaac0668df8bfb8308c3ec997b5ab50037b...ce0e1b31d546d0c27ad43c9ec18f10bca2487915)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 811efaaac0668df8bfb8308c3ec997b5ab50037b | ce0e1b31d546d0c27ad43c9ec18f10bca2487915 |
| Selected tag | v1.6.0 | v1.6.1 |
