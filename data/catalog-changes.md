# Latest catalog changes

19 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## aminya/setup-cpp

[Previous source](https://github.com/aminya/setup-cpp/tree/15a6bd8cf39030f88b5da3d203a829ec4eea4955/) · [Current source](https://github.com/aminya/setup-cpp/tree/3006fc52cbd7f8c3cfe211a20e77b9c096d0a010/) · [Upstream code diff](https://github.com/aminya/setup-cpp/compare/15a6bd8cf39030f88b5da3d203a829ec4eea4955...3006fc52cbd7f8c3cfe211a20e77b9c096d0a010)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 15a6bd8cf39030f88b5da3d203a829ec4eea4955 | 3006fc52cbd7f8c3cfe211a20e77b9c096d0a010 |
| Selected tag | v1.10.1 | v1.11.0 |

## ansible/ansible-lint

[Previous source](https://github.com/ansible/ansible-lint/tree/b74fb6f73d234bf92672372cb1c10768e4018d16/) · [Current source](https://github.com/ansible/ansible-lint/tree/b5609548ec49df35aabb89b6cb71de8f398cd195/) · [Upstream code diff](https://github.com/ansible/ansible-lint/compare/b74fb6f73d234bf92672372cb1c10768e4018d16...b5609548ec49df35aabb89b6cb71de8f398cd195)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | b74fb6f73d234bf92672372cb1c10768e4018d16 | b5609548ec49df35aabb89b6cb71de8f398cd195 |
| Selected tag | v26.11.0 | v26.11.1 |

## anthropics/claude-code-action

[Previous source](https://github.com/anthropics/claude-code-action/tree/eb56b6666facdbd501035f4a0269d8caee2e7a8b/) · [Current source](https://github.com/anthropics/claude-code-action/tree/4411a9e9b0283becf4b924f7bce360fd7756c78c/) · [Upstream code diff](https://github.com/anthropics/claude-code-action/compare/eb56b6666facdbd501035f4a0269d8caee2e7a8b...4411a9e9b0283becf4b924f7bce360fd7756c78c)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | eb56b6666facdbd501035f4a0269d8caee2e7a8b | 4411a9e9b0283becf4b924f7bce360fd7756c78c |
| Selected tag | v1.0.289 | v1.0.290 |

## awalsh128/cache-apt-pkgs-action

[Previous source](https://github.com/awalsh128/cache-apt-pkgs-action/tree/553a35bb8ebd9fcabcb1c9451aa4c98e1b4ca8a9/) · [Current source](https://github.com/awalsh128/cache-apt-pkgs-action/tree/009d70260b0f2e115cfa77447f8bd04c8e797064/) · [Upstream code diff](https://github.com/awalsh128/cache-apt-pkgs-action/compare/553a35bb8ebd9fcabcb1c9451aa4c98e1b4ca8a9...009d70260b0f2e115cfa77447f8bd04c8e797064)

| Changed | Before | After |
| --- | --- | --- |
| Findings | \[\[&quot;github-env&quot;, &quot;error&quot;, &quot;dangerous use of environment file&quot;\]\] | \[\] |
| Input: add-repository | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Space delimited list of repositories to add via apt-add-repository before installing packages. Supports PPA (ppa:user/repo) and other repository formats.&quot;, &quot;required&quot;: false} | null |
| Input: debug | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Enable debugging when there are issues with action. Minor performance penalty.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Enable debugging when there are issues with action. Also uploads the action logs and manifests as a workflow artifact, which is otherwise done only when the action fails. Minor performance penalty.&quot;, &quot;required&quot;: false} |
| Input: execute\_install\_scripts | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Execute Debian package pre and post install script upon restore. See README.md caveats for more information.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Execute Debian package pre and post install script upon restore. See https://github.com/awalsh128/cache-apt-pkgs-action/tree/main-2/README.md caveats for more information.\\n&quot;, &quot;required&quot;: false} |
| Input: refresh | {&quot;deprecationMessage&quot;: &quot;Refresh is not used by the action, use version instead.&quot;, &quot;description&quot;: &quot;OBSOLETE: Refresh is not used by the action, use version instead.&quot;} | null |
| Input: version | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Version of cache to load. Each version will have its own cache. Note, all characters except spaces are allowed.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;User defined version value of cache to load. Each version will have its own cache. Note, all characters except spaces are allowed.&quot;, &quot;required&quot;: false} |
| Runtime | composite | node24 |
| Security | blocked | clean |
| Selected SHA | 553a35bb8ebd9fcabcb1c9451aa4c98e1b4ca8a9 | 009d70260b0f2e115cfa77447f8bd04c8e797064 |
| Selected tag | v1.6.3 | v2.0.0 |

## bridgecrewio/checkov-action

[Previous source](https://github.com/bridgecrewio/checkov-action/tree/d4770c1ac4a966d8c3305b79c348c26232123aa1/) · [Current source](https://github.com/bridgecrewio/checkov-action/tree/b782b35c8411ff565b881fba67ceebdb426d7dc4/) · [Upstream code diff](https://github.com/bridgecrewio/checkov-action/compare/d4770c1ac4a966d8c3305b79c348c26232123aa1...b782b35c8411ff565b881fba67ceebdb426d7dc4)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | d4770c1ac4a966d8c3305b79c348c26232123aa1 | b782b35c8411ff565b881fba67ceebdb426d7dc4 |
| Selected tag | v12.3146.0 | v12.3147.0 |

## calibreapp/image-actions

[Previous source](https://github.com/calibreapp/image-actions/tree/9d037c06280028c110ff61c433ad4dc7d33c3c43/) · [Current source](https://github.com/calibreapp/image-actions/tree/761ca74da1e23f79c4892b4311e153f2d93780eb/) · [Upstream code diff](https://github.com/calibreapp/image-actions/compare/9d037c06280028c110ff61c433ad4dc7d33c3c43...761ca74da1e23f79c4892b4311e153f2d93780eb)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 9d037c06280028c110ff61c433ad4dc7d33c3c43 | 761ca74da1e23f79c4892b4311e153f2d93780eb |
| Selected tag | 1.5.0 | 1.6.0 |

## chromaui/action

[Previous source](https://github.com/chromaui/action/tree/25d2d37fcbe164dfbf5479a432fbd73d03bae733/) · [Current source](https://github.com/chromaui/action/tree/0a7067e5ffc663a631b14db505d8a94b26e1bf2f/) · [Upstream code diff](https://github.com/chromaui/action/compare/25d2d37fcbe164dfbf5479a432fbd73d03bae733...0a7067e5ffc663a631b14db505d8a94b26e1bf2f)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 25d2d37fcbe164dfbf5479a432fbd73d03bae733 | 0a7067e5ffc663a631b14db505d8a94b26e1bf2f |
| Selected tag | v18.15.2 | v18.15.3 |

## Added: clowdhaus/argo-cd-action

[Source](https://github.com/clowdhaus/argo-cd-action) — GitHub action for installing/executing Argo CD cli

New entries still require observed stability and fresh scan evidence before usage.

## EmbarkStudios/cargo-deny-action

[Previous source](https://github.com/EmbarkStudios/cargo-deny-action/tree/17aeb3c839e42274e2b8adf721c8c65edfdc74dd/) · [Current source](https://github.com/EmbarkStudios/cargo-deny-action/tree/81891abc19297b21343b15ef67dc61e4aea74fda/) · [Upstream code diff](https://github.com/EmbarkStudios/cargo-deny-action/compare/17aeb3c839e42274e2b8adf721c8c65edfdc74dd...81891abc19297b21343b15ef67dc61e4aea74fda)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 17aeb3c839e42274e2b8adf721c8c65edfdc74dd | 81891abc19297b21343b15ef67dc61e4aea74fda |
| Selected tag | v2.1.3 | v2.1.4 |

## garnet-org/action

[Previous source](https://github.com/garnet-org/action/tree/7106b4f608f40dd8df44e44346066fdccbae4433/) · [Current source](https://github.com/garnet-org/action/tree/24833a47c19aad605bb10bcd9b8cad8f318ca187/) · [Upstream code diff](https://github.com/garnet-org/action/compare/7106b4f608f40dd8df44e44346066fdccbae4433...24833a47c19aad605bb10bcd9b8cad8f318ca187)

| Changed | Before | After |
| --- | --- | --- |
| Input: api\_token | {&quot;description&quot;: &quot;Garnet API token from app.garnet.ai. Optional when the job has \`id-token: write\`\\n(GitHub OIDC). When set, the token is used as-is instead of OIDC.\\nIf neither OIDC nor api\_token is available, a pull request run is recorded locally and\\nuploaded as a workflow artifact for the Garnet GitHub App to collect. This includes\\npull\_request runs from forks, which get neither secrets nor OIDC. On any other event runtime\\nrecording is skipped with a warning and a Job Summary explanation. The workflow continues.\\n&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Garnet API token from app.garnet.ai. Optional when the job has \`id-token: write\`\\n(GitHub OIDC). When set, the token is used as-is instead of OIDC.\\nIf neither OIDC nor api\_token is available, only a pull\_request from a fork — which GitHub\\ndenies both secrets and OIDC — is recorded locally and uploaded as a workflow artifact for\\nthe Garnet GitHub App to collect. Other credential-less runs, including same-repo pull\\nrequests, pull\_request\_target, and Dependabot, are skipped with a warning and Job Summary.\\nThe workflow continues.\\n&quot;, &quot;required&quot;: false} |
| Selected SHA | 7106b4f608f40dd8df44e44346066fdccbae4433 | 24833a47c19aad605bb10bcd9b8cad8f318ca187 |
| Selected tag | v2.5.3 | v2.6.0 |

## gauravsharmaGG/mergejudge-runner

[Previous source](https://github.com/gauravsharmaGG/mergejudge-runner) · [Current source](https://github.com/gauravsharmaGG/mergejudge-runner/tree/7b76dd6e56e535d88918b3884ec2e74d7d63fb12/)

| Changed | Before | After |
| --- | --- | --- |
| Description | Open-source AI pull request reviewer: sorts every PR into auto, review or block. Rules first, your own AI key. | AI code review for pull requests: auto/review/block lanes and line comments. Bring your own AI key, or run rules-only. |
| Input: api\_key\_env | null | {&quot;description&quot;: &quot;Override provider.api\_key\_env (name of the env var holding the key).&quot;, &quot;required&quot;: false} |
| Input: app\_id | null | {&quot;description&quot;: &quot;Optional GitHub App ID. With app\_private\_key, an installation token is minted and used for all API calls.&quot;, &quot;required&quot;: false} |
| Input: app\_private\_key | null | {&quot;description&quot;: &quot;Optional GitHub App private key (PEM). Pass it from a secret.&quot;, &quot;required&quot;: false} |
| Input: base\_url | null | {&quot;description&quot;: &quot;Override provider.base\_url.&quot;, &quot;required&quot;: false} |
| Input: config\_path | null | {&quot;default&quot;: &quot;.mergejudge.yml&quot;, &quot;description&quot;: &quot;Path to the config file in the repository (read from the PR base).&quot;} |
| Input: github\_token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Token with pull-requests:write and checks:write; contents:write is needed to store lessons and open learning PRs.&quot;} |
| Input: mode | null | {&quot;default&quot;: &quot;auto&quot;, &quot;description&quot;: &quot;auto (default) \| triage \| feedback \| propose. auto picks from the GitHub event.&quot;} |
| Input: model | null | {&quot;description&quot;: &quot;Override provider.model.&quot;, &quot;required&quot;: false} |
| Input: provider | null | {&quot;description&quot;: &quot;Override provider.type (anthropic \| openai \| zai \| openai-compatible \| none). none = rules-only, no AI call.&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;lane&quot;, &quot;proposal\_pr&quot;\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | 7b76dd6e56e535d88918b3884ec2e74d7d63fb12 |
| Selected tag | null | v1.0.0 |

## GitGuardian/ggshield-action

[Previous source](https://github.com/GitGuardian/ggshield-action/tree/5cc1ed2be3e8bf625d354c7170731880670f74de/) · [Current source](https://github.com/GitGuardian/ggshield-action/tree/60b8b0ad58c307757756e0aa127e23170ef73c2f/) · [Upstream code diff](https://github.com/GitGuardian/ggshield-action/compare/5cc1ed2be3e8bf625d354c7170731880670f74de...60b8b0ad58c307757756e0aa127e23170ef73c2f)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 5cc1ed2be3e8bf625d354c7170731880670f74de | 60b8b0ad58c307757756e0aa127e23170ef73c2f |
| Selected tag | v1.56.1 | v1.57.0 |

## Added: githubnext/projections

[Source](https://github.com/githubnext/projections) — Extract or compare the repository&#x27;s projections in CI, report each one&#x27;s changes in the job summary and upload them as an artifact

New entries still require observed stability and fresh scan evidence before usage.

## openqodex/openqodex

[Previous source](https://github.com/openqodex/openqodex/tree/154b098d454297062e84982ac0348566ad1a3940/) · [Current source](https://github.com/openqodex/openqodex/tree/fc0b48bca6749b472d73d09660d1948724a2c734/) · [Upstream code diff](https://github.com/openqodex/openqodex/compare/154b098d454297062e84982ac0348566ad1a3940...fc0b48bca6749b472d73d09660d1948724a2c734)

| Changed | Before | After |
| --- | --- | --- |
| Input: config-from | {&quot;default&quot;: &quot;base&quot;, &quot;description&quot;: &quot;In a pull request, read the OpenQodex config and the review&#x27;s custom instructions from the base branch (base, the default) or from the pull request&#x27;s own code (head). The pull request&#x27;s author can change the head files to hide findings.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;base&quot;, &quot;description&quot;: &quot;In a pull request, read the OpenQodex config, its reviewer list and the review&#x27;s custom instructions from the base branch (base, the default) or from the pull request&#x27;s own code (head). The pull request&#x27;s author can change the head files to hide findings or choose their own reviewer.&quot;, &quot;required&quot;: false} |
| Input: review | {&quot;default&quot;: &quot;auto&quot;, &quot;description&quot;: &quot;auto runs the full review when the step&#x27;s environment holds ANTHROPIC\_API\_KEY, and the scanners only without it. off always runs the scanners only. required always attempts the review and fails the job unless the review completes or the change has nothing to review.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;auto&quot;, &quot;description&quot;: &quot;auto runs the full review when a reviewer the config lists can run (Claude Code with ANTHROPIC\_API\_KEY in the step&#x27;s environment, Codex on the runner&#x27;s PATH; with no list, Claude Code), and the scanners only otherwise. off always runs the scanners only. required always attempts the review and fails the job unless the review completes or the change has nothing to review.&quot;, &quot;required&quot;: false} |
| Input: version | {&quot;default&quot;: &quot;0.23.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;0.24.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} |
| Selected SHA | 154b098d454297062e84982ac0348566ad1a3940 | fc0b48bca6749b472d73d09660d1948724a2c734 |
| Selected tag | v0.23.0 | v0.24.0 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/19ed08a1c60d607423b3096ae625ddb70bc161ca/) · [Current source](https://github.com/pullfrog/pullfrog/tree/297233107454120a5d2e9926b20fdc15d234dca6/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/19ed08a1c60d607423b3096ae625ddb70bc161ca...297233107454120a5d2e9926b20fdc15d234dca6)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 19ed08a1c60d607423b3096ae625ddb70bc161ca | 297233107454120a5d2e9926b20fdc15d234dca6 |
| Selected tag | v0.1.142 | v0.1.146 |

## pulumi/actions

[Previous source](https://github.com/pulumi/actions/tree/96c7761824268174e0d2a4e8c7d75671eebd24a7/) · [Current source](https://github.com/pulumi/actions/tree/0ce33695f880624d4f27bd6db25e680c7df4d551/) · [Upstream code diff](https://github.com/pulumi/actions/compare/96c7761824268174e0d2a4e8c7d75671eebd24a7...0ce33695f880624d4f27bd6db25e680c7df4d551)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 96c7761824268174e0d2a4e8c7d75671eebd24a7 | 0ce33695f880624d4f27bd6db25e680c7df4d551 |
| Selected tag | v7.1.0 | v7.2.0 |

## sigstore/cosign-installer

[Previous source](https://github.com/sigstore/cosign-installer/tree/756fe2d284c7292c4e9b62c8a28f1e5629c59532/) · [Current source](https://github.com/sigstore/cosign-installer/tree/881c63bd87e38389154debd8331404ce7ca8a3ab/) · [Upstream code diff](https://github.com/sigstore/cosign-installer/compare/756fe2d284c7292c4e9b62c8a28f1e5629c59532...881c63bd87e38389154debd8331404ce7ca8a3ab)

| Changed | Before | After |
| --- | --- | --- |
| Input: cosign-release | {&quot;default&quot;: &quot;v3.1.4&quot;, &quot;description&quot;: &quot;cosign release version to be installed&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;v3.1.5&quot;, &quot;description&quot;: &quot;cosign release version to be installed&quot;, &quot;required&quot;: false} |
| Selected SHA | 756fe2d284c7292c4e9b62c8a28f1e5629c59532 | 881c63bd87e38389154debd8331404ce7ca8a3ab |
| Selected tag | v4.1.3 | v4.1.4 |

## Added: typst-community/setup-typst

[Source](https://github.com/typst-community/setup-typst) — 📑 Install Typst and add it to the PATH with package management

New entries still require observed stability and fresh scan evidence before usage.

## upsidr/merge-gatekeeper

[Previous source](https://github.com/upsidr/merge-gatekeeper/tree/09af7a82c1666d0e64d2bd8c01797a0bcfd3bb5d/) · [Current source](https://github.com/upsidr/merge-gatekeeper/tree/bcae4dd95601d7f4dec78eac18d17f372efbd7dd/) · [Upstream code diff](https://github.com/upsidr/merge-gatekeeper/compare/09af7a82c1666d0e64d2bd8c01797a0bcfd3bb5d...bcae4dd95601d7f4dec78eac18d17f372efbd7dd)

| Changed | Before | After |
| --- | --- | --- |
| Input: initial-delay | null | {&quot;default&quot;: &quot;0&quot;, &quot;description&quot;: &quot;set the delay in seconds before the first validation. Not included in timeout (default 0)&quot;, &quot;required&quot;: false} |
| Runtime | docker | node24 |
| Selected SHA | 09af7a82c1666d0e64d2bd8c01797a0bcfd3bb5d | bcae4dd95601d7f4dec78eac18d17f372efbd7dd |
| Selected tag | v1.2.1 | v2.0.0 |
