# Latest catalog changes

17 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## Added: antongulin/robin

[Source](https://github.com/antongulin/robin) — Free AI code reviews for every PR. BYOK, works with OpenRouter free tier. Auto-reviews on open, /robin or /review on demand. No quotas.

New entries still require observed stability and fresh scan evidence before usage.

## apisec-inc/AI-Surface

[Previous source](https://github.com/apisec-inc/AI-Surface/tree/dc0d40e166693205f7752f47597f844d544604c8/) · [Current source](https://github.com/apisec-inc/AI-Surface/tree/641521eed9b35d609d43174ab8dad58cb2a3d3bc/) · [Upstream code diff](https://github.com/apisec-inc/AI-Surface/compare/dc0d40e166693205f7752f47597f844d544604c8...641521eed9b35d609d43174ab8dad58cb2a3d3bc)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | dc0d40e166693205f7752f47597f844d544604c8 | 641521eed9b35d609d43174ab8dad58cb2a3d3bc |
| Selected tag | v1.2.0 | v1.2.1 |

## aws-actions/aws-cloudformation-github-deploy

[Previous source](https://github.com/aws-actions/aws-cloudformation-github-deploy/tree/a823148f037b17e29963401f91e0fe7291324c87/) · [Current source](https://github.com/aws-actions/aws-cloudformation-github-deploy/tree/e40de524156c37ca61b7bad194756c01452188fc/) · [Upstream code diff](https://github.com/aws-actions/aws-cloudformation-github-deploy/compare/a823148f037b17e29963401f91e0fe7291324c87...e40de524156c37ca61b7bad194756c01452188fc)

| Changed | Before | After |
| --- | --- | --- |
| Input: capabilities | {&quot;default&quot;: &quot;CAPABILITY\_IAM&quot;, &quot;description&quot;: &quot;The comma-delimited list of stack template capabilities to acknowledge. Defaults to &#x27;CAPABILITY\_IAM&#x27;&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;CAPABILITY\_IAM&quot;, &quot;description&quot;: &quot;The comma-delimited list of stack template capabilities to acknowledge. Defaults to &#x27;CAPABILITY\_IAM&#x27;. Set to &#x27;none&#x27; to acknowledge no capabilities&quot;, &quot;required&quot;: false} |
| Input: deployment-config | null | {&quot;description&quot;: &quot;Deployment configuration passed to CloudFormation as the DeploymentConfig structure, as a YAML or JSON object. Supports &#x27;Mode&#x27; (STANDARD or EXPRESS) and &#x27;DisableRollback&#x27; (true or false). EXPRESS completes the operation when resource configuration is applied, without waiting for resources to become ready to serve traffic, and disables rollback by default, so DisableRollback must be set explicitly with EXPRESS. If DisableRollback is false, the disable-rollback input must not be true. Leave empty to not send a value.&quot;, &quot;required&quot;: false} |
| Input: mode | {&quot;default&quot;: &quot;create-and-execute&quot;, &quot;description&quot;: &quot;Operation mode: &#x27;create-and-execute&#x27; (default), &#x27;create-only&#x27;, or &#x27;execute-only&#x27;&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;create-and-execute&quot;, &quot;description&quot;: &quot;Operation mode: &#x27;create-and-execute&#x27; (default), &#x27;create-only&#x27;, &#x27;execute-only&#x27;, or &#x27;delete&#x27;. WARNING: &#x27;delete&#x27; permanently deletes the stack named by &#x27;name&#x27; and its resources. It does nothing if the stack does not exist, and fails if termination protection is enabled. Requires cloudformation:DeleteStack&quot;, &quot;required&quot;: false} |
| Input: role-arn | {&quot;description&quot;: &quot;The Amazon Resource Name (ARN) of an AWS Identity and Access Management (IAM) role that AWS CloudFormation assumes to create the stack. AWS CloudFormation uses the role&#x27;s credentials to make calls on your behalf. AWS CloudFormation always uses this role for all future operations on the stack. As long as users have permission to operate on the stack, AWS CloudFormation uses this role even if the users don&#x27;t have permission to pass it. Ensure that the role grants least privilege. If you don&#x27;t specify a value, AWS CloudFormation uses the role that was previously associated with the stack&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;The Amazon Resource Name (ARN) of an AWS Identity and Access Management (IAM) role that AWS CloudFormation assumes to create the stack. AWS CloudFormation uses the role&#x27;s credentials to make calls on your behalf. AWS CloudFormation always uses this role for all future operations on the stack. As long as users have permission to operate on the stack, AWS CloudFormation uses this role even if the users don&#x27;t have permission to pass it. Ensure that the role grants least privilege. If you don&#x27;t specify a value, AWS CloudFormation uses the role that was previously associated with the stack. The caller needs iam:PassRole on this role&quot;, &quot;required&quot;: false} |
| Input: s3-bucket | {&quot;description&quot;: &quot;The name of the S3 bucket where the template will be uploaded before creating the change set. When provided, the template file is uploaded to S3 and TemplateURL is used instead of TemplateBody, avoiding the 51,200 byte inline limit.&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;The name of the S3 bucket where the template will be uploaded before creating the change set. When provided, the template file is uploaded to S3 and TemplateURL is used instead of TemplateBody, avoiding the 51,200 byte inline limit. Requires s3:PutObject on the bucket.&quot;, &quot;required&quot;: false} |
| Input: stack-policy | null | {&quot;description&quot;: &quot;A stack policy to apply to the stack after the change set is executed. Accepts a path to a JSON file, an S3 URL, or the policy JSON itself. Not applied in &#x27;create-only&#x27; or &#x27;execute-only&#x27; mode, or when &#x27;no-execute-changeset&#x27; is true. Requires cloudformation:SetStackPolicy&quot;, &quot;required&quot;: false} |
| Input: template | {&quot;description&quot;: &quot;The path or URL to the CloudFormation template&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;The path or URL to the CloudFormation template. Required unless &#x27;use-previous-template&#x27; is true&quot;, &quot;required&quot;: false} |
| Input: use-previous-template | null | {&quot;default&quot;: false, &quot;description&quot;: &quot;Reuse the template of the existing stack instead of providing one (default: false). Only valid when updating an existing stack, and cannot be combined with &#x27;template&#x27;. Use it to change parameters or tags only&quot;, &quot;required&quot;: false} |
| Selected SHA | a823148f037b17e29963401f91e0fe7291324c87 | e40de524156c37ca61b7bad194756c01452188fc |
| Selected tag | v2.3.0 | v2.4.0 |

## chromaui/action

[Previous source](https://github.com/chromaui/action/tree/eebcb78905f6b78acdca530daa021bce5502cb90/) · [Current source](https://github.com/chromaui/action/tree/0d3e4f43ea1ef503ce91c195428961bf55e57300/) · [Upstream code diff](https://github.com/chromaui/action/compare/eebcb78905f6b78acdca530daa021bce5502cb90...0d3e4f43ea1ef503ce91c195428961bf55e57300)

| Changed | Before | After |
| --- | --- | --- |
| Input: onlyChanged | {&quot;description&quot;: &quot;Enables TurboSnap: Only run stories potentially affected by files changed since the baseline build&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;TurboSnap, on by default: Only run stories potentially affected by files changed since the baseline build. Set to false to turn it off, or to a branch glob to run it only on matching branches. Off by default for Vitest, Playwright and Cypress, with onlyStoryFiles or onlyStoryNames, and when CHROMATIC\_TURBOSNAP\_DISABLE\_HASHES is true&quot;, &quot;required&quot;: false} |
| Input: preserveMissing | {&quot;description&quot;: &quot;Deprecated, use onlyChanged, onlyStoryNames or onlyStoryFiles instead&quot;, &quot;required&quot;: false} | null |
| Input: token | {&quot;description&quot;: &quot;Your github token&quot;, &quot;required&quot;: false} | null |
| Input: uploadMetadata | {&quot;description&quot;: &quot;Upload Chromatic metadata files as part of the published Storybook. Defaults to enabled when TurboSnap is requested.&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Upload Chromatic metadata files as part of the published Storybook. Defaults to enabled when TurboSnap is on.&quot;, &quot;required&quot;: false} |
| Selected SHA | eebcb78905f6b78acdca530daa021bce5502cb90 | 0d3e4f43ea1ef503ce91c195428961bf55e57300 |
| Selected tag | v18.19.1 | v19.0.0 |

## DeLaGuardo/setup-clojure

[Previous source](https://github.com/DeLaGuardo/setup-clojure/tree/6d46099eae24853c33c0482f2bb54edf4f1a4c74/) · [Current source](https://github.com/DeLaGuardo/setup-clojure/tree/904f30e4c15ed93873427f018aac3de830a2f04a/) · [Upstream code diff](https://github.com/DeLaGuardo/setup-clojure/compare/6d46099eae24853c33c0482f2bb54edf4f1a4c74...904f30e4c15ed93873427f018aac3de830a2f04a)

| Changed | Before | After |
| --- | --- | --- |
| Input: codeberg-token | null | {&quot;description&quot;: &quot;Optional Codeberg API token. Leiningen 2.13.0 and newer fetch their \`lein\` scripts from the Codeberg API; providing a token raises the rate limit from per-IP to per-user. Generate one at https://codeberg.org/user/settings/applications\\n&quot;, &quot;required&quot;: false} |
| Selected SHA | 6d46099eae24853c33c0482f2bb54edf4f1a4c74 | 904f30e4c15ed93873427f018aac3de830a2f04a |
| Selected tag | 13.7.0 | 13.8.0 |

## github/codeql-action

[Previous source](https://github.com/github/codeql-action/tree/819595899d1cfe1cc8699600736abce75d59edb3/) · [Current source](https://github.com/github/codeql-action/tree/536ab0cf61cdc964bbc218ac93b5274e7c297b2c/) · [Upstream code diff](https://github.com/github/codeql-action/compare/819595899d1cfe1cc8699600736abce75d59edb3...536ab0cf61cdc964bbc218ac93b5274e7c297b2c)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 819595899d1cfe1cc8699600736abce75d59edb3 | 536ab0cf61cdc964bbc218ac93b5274e7c297b2c |
| Selected tag | v4.39.6 | v4.39.7 |

## jdx/mise-action

[Previous source](https://github.com/jdx/mise-action/tree/138657d3802327733c2c415677eb495ff96a46ca/) · [Current source](https://github.com/jdx/mise-action/tree/ea69a564b0fc6275e517b0f8e00bb1c5cb3cbedd/) · [Upstream code diff](https://github.com/jdx/mise-action/compare/138657d3802327733c2c415677eb495ff96a46ca...ea69a564b0fc6275e517b0f8e00bb1c5cb3cbedd)

| Changed | Before | After |
| --- | --- | --- |
| Input: github\_job\_token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Internal, do not set. The automatic GitHub token, used only to recognize it in GITHUB\_TOKEN and\\nGITHUB\_API\_TOKEN outside github.com so that it is not sent to github.com.\\n&quot;, &quot;required&quot;: false} |
| Input: github\_server\_token | null | {&quot;default&quot;: &quot;${{ github.server\_url != &#x27;https://github.com&#x27; &amp;&amp; github.token \|\| &#x27;&#x27; }}&quot;, &quot;description&quot;: &quot;Token for your own GitHub server, passed to mise as MISE\_GITHUB\_ENTERPRISE\_TOKEN, which mise never sends\\nto github.com. Defaults to the automatic GitHub token outside github.com, and to empty on github.com.\\nAn existing env.MISE\_GITHUB\_ENTERPRISE\_TOKEN takes precedence. Set to \\&quot;\\&quot; to not give mise the automatic token.\\n&quot;, &quot;required&quot;: false} |
| Input: github\_token | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;GitHub token for API authentication to avoid rate limits when installing GitHub-hosted tools.\\nDefaults to the automatic GitHub token. Used only during this action unless persist\_github\_token is set.\\n&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;${{ github.server\_url == &#x27;https://github.com&#x27; &amp;&amp; github.token \|\| &#x27;&#x27; }}&quot;, &quot;description&quot;: &quot;GitHub token for API authentication to avoid rate limits when installing GitHub-hosted tools.\\nDefaults to the automatic GitHub token on github.com. On GitHub Enterprise Server and other hosts it\\ndefaults to empty, because their token is not valid on github.com; pass a github.com token to avoid rate limits.\\nUsed only during this action unless persist\_github\_token is set.\\n&quot;, &quot;required&quot;: false} |
| Input: persist\_github\_token | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Persist MISE\_GITHUB\_TOKEN for subsequent steps. false (default) keeps github\_token local to this action.\\ntrue exports the token used by this action (env.MISE\_GITHUB\_TOKEN takes precedence over github\_token).\\nA token value exports that credential instead, while this action continues to use github\_token or env.MISE\_GITHUB\_TOKEN.\\n&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Persist MISE\_GITHUB\_TOKEN for subsequent steps. false (default) keeps github\_token local to this action.\\ntrue exports the token used by this action (env.MISE\_GITHUB\_TOKEN takes precedence over github\_token),\\nand the server token as MISE\_GITHUB\_ENTERPRISE\_TOKEN.\\nA token value exports that credential instead, while this action continues to use github\_token or env.MISE\_GITHUB\_TOKEN.\\n&quot;, &quot;required&quot;: false} |
| Selected SHA | 138657d3802327733c2c415677eb495ff96a46ca | ea69a564b0fc6275e517b0f8e00bb1c5cb3cbedd |
| Selected tag | v5.6.0 | v5.6.1 |

## linear/linear-release-action

[Previous source](https://github.com/linear/linear-release-action/tree/48a14a588ae0eb6ac3703d3fce6ef25abb1ca48d/) · [Current source](https://github.com/linear/linear-release-action/tree/eaf8d4045a5a3c93622c61803982954f17206b2f/) · [Upstream code diff](https://github.com/linear/linear-release-action/compare/48a14a588ae0eb6ac3703d3fce6ef25abb1ca48d...eaf8d4045a5a3c93622c61803982954f17206b2f)

| Changed | Before | After |
| --- | --- | --- |
| Input: cli\_version | {&quot;default&quot;: &quot;v0.18.3&quot;, &quot;description&quot;: &quot;Linear Release CLI version to install (e.g., \\&quot;v0.18.3\\&quot;). Set to \\&quot;latest\\&quot; to always use the newest CLI.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;v0.18.4&quot;, &quot;description&quot;: &quot;Linear Release CLI version to install (e.g., \\&quot;v0.18.4\\&quot;). Set to \\&quot;latest\\&quot; to always use the newest CLI.&quot;, &quot;required&quot;: false} |
| Selected SHA | 48a14a588ae0eb6ac3703d3fce6ef25abb1ca48d | eaf8d4045a5a3c93622c61803982954f17206b2f |
| Selected tag | v0.18.5 | v0.18.6 |

## node9-ai/node9-proxy

[Previous source](https://github.com/node9-ai/node9-proxy/tree/18d34595f86e1860177e6c17807ffb80c5dca157/) · [Current source](https://github.com/node9-ai/node9-proxy/tree/5867b2a0e5ac55b20964f1a43b0d10c4a51f4b3a/) · [Upstream code diff](https://github.com/node9-ai/node9-proxy/compare/18d34595f86e1860177e6c17807ffb80c5dca157...5867b2a0e5ac55b20964f1a43b0d10c4a51f4b3a)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 18d34595f86e1860177e6c17807ffb80c5dca157 | 5867b2a0e5ac55b20964f1a43b0d10c4a51f4b3a |
| Selected tag | v2.92.2 | v2.94.0 |

## openai/fence

[Previous source](https://github.com/openai/fence/tree/6782d29c6b53c857e5a19ac0cc890169c4513bdf/) · [Current source](https://github.com/openai/fence/tree/64ad96a236390c25e7d2c37b512a7a0bbeb4a3a0/) · [Upstream code diff](https://github.com/openai/fence/compare/6782d29c6b53c857e5a19ac0cc890169c4513bdf...64ad96a236390c25e7d2c37b512a7a0bbeb4a3a0)

| Changed | Before | After |
| --- | --- | --- |
| Input: allow\_hosted\_egress | {&quot;description&quot;: &quot;Set true to allow hosted egress compatibility with reduced assurance in block or audit mode. Disabled by default.&quot;, &quot;required&quot;: false} | null |
| Selected SHA | 6782d29c6b53c857e5a19ac0cc890169c4513bdf | 64ad96a236390c25e7d2c37b512a7a0bbeb4a3a0 |
| Selected tag | v0.15.0 | v0.16.0 |

## openqodex/openqodex

[Previous source](https://github.com/openqodex/openqodex/tree/beec7519c2cc1c03bcb10d1657a06e98c3dff3f8/) · [Current source](https://github.com/openqodex/openqodex/tree/f1483b093757e8466c7d97f7d296ab9db054126b/) · [Upstream code diff](https://github.com/openqodex/openqodex/compare/beec7519c2cc1c03bcb10d1657a06e98c3dff3f8...f1483b093757e8466c7d97f7d296ab9db054126b)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;default&quot;: &quot;0.29.3&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;0.30.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} |
| Selected SHA | beec7519c2cc1c03bcb10d1657a06e98c3dff3f8 | f1483b093757e8466c7d97f7d296ab9db054126b |
| Selected tag | v0.29.3 | v0.30.0 |

## peter-evans/create-pull-request

[Previous source](https://github.com/peter-evans/create-pull-request/tree/3ffccacd46053766916f087ce41d627c0b8cf2d1/) · [Current source](https://github.com/peter-evans/create-pull-request/tree/197560e40247a4a511e4a792e6dbcfbcabd37b03/) · [Upstream code diff](https://github.com/peter-evans/create-pull-request/compare/3ffccacd46053766916f087ce41d627c0b8cf2d1...197560e40247a4a511e4a792e6dbcfbcabd37b03)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 3ffccacd46053766916f087ce41d627c0b8cf2d1 | 197560e40247a4a511e4a792e6dbcfbcabd37b03 |
| Selected tag | v8.1.3 | v8.1.4 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/9d852ec0324b229b60a0039648a135a7f2c81f74/) · [Current source](https://github.com/pullfrog/pullfrog/tree/fdb353ab5c64bc1e0bb6cdd69fba051b1059f70a/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/9d852ec0324b229b60a0039648a135a7f2c81f74...fdb353ab5c64bc1e0bb6cdd69fba051b1059f70a)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 9d852ec0324b229b60a0039648a135a7f2c81f74 | fdb353ab5c64bc1e0bb6cdd69fba051b1059f70a |
| Selected tag | v0.1.182 | v0.1.186 |

## renovatebot/github-action

[Previous source](https://github.com/renovatebot/github-action/tree/0f8f1d776438c9c3eac685549bef128e74fc332d/) · [Current source](https://github.com/renovatebot/github-action/tree/cd01a7e29b5091242878d716318b19d554f7ee30/) · [Upstream code diff](https://github.com/renovatebot/github-action/compare/0f8f1d776438c9c3eac685549bef128e74fc332d...cd01a7e29b5091242878d716318b19d554f7ee30)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 0f8f1d776438c9c3eac685549bef128e74fc332d | cd01a7e29b5091242878d716318b19d554f7ee30 |
| Selected tag | v48.0.2 | v48.0.3 |

## subosito/flutter-action

[Previous source](https://github.com/subosito/flutter-action/tree/1a449444c387b1966244ae4d4f8c696479add0b2/) · [Current source](https://github.com/subosito/flutter-action/tree/65e5822761c45b7f5db6a348c78e39e77e3ff2dc/) · [Upstream code diff](https://github.com/subosito/flutter-action/compare/1a449444c387b1966244ae4d4f8c696479add0b2...65e5822761c45b7f5db6a348c78e39e77e3ff2dc)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 1a449444c387b1966244ae4d4f8c696479add0b2 | 65e5822761c45b7f5db6a348c78e39e77e3ff2dc |
| Selected tag | v2.23.0 | v2.24.0 |

## trustabl/trustabl-action

[Previous source](https://github.com/trustabl/trustabl-action) · [Current source](https://github.com/trustabl/trustabl-action/tree/471a7eeb421a56501237df4b8a014c376fc250b8/)

| Changed | Before | After |
| --- | --- | --- |
| Input: annotations | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Emit inline annotations for findings (on the PR diff for pull\_request events).&quot;, &quot;required&quot;: false} |
| Input: artifact-name | null | {&quot;default&quot;: &quot;trustabl-scan-results&quot;, &quot;description&quot;: &quot;Name of the uploaded artifact.&quot;, &quot;required&quot;: false} |
| Input: artifact-retention-days | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;How many days to keep the artifact (1-90). Empty = repo default.&quot;, &quot;required&quot;: false} |
| Input: auto-enrich | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Apply AI-generated fixes to source files. Requires enrich true.&quot;, &quot;required&quot;: false} |
| Input: branch | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Branch label for the report. Auto-detected from the checkout when empty.&quot;, &quot;required&quot;: false} |
| Input: comment-on-pr | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Post/update a sticky summary comment on the pull request. Requires \`permissions: pull-requests: write\`. No-op outside pull\_request events; degrades to a warning on fork PRs (read-only token).&quot;, &quot;required&quot;: false} |
| Input: create-fix-pr | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Open a PR with applied fixes. Requires auto-enrich true.&quot;, &quot;required&quot;: false} |
| Input: detectors | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Comma-separated SDK detectors (claude\_sdk,openai\_sdk,google\_adk,openshell,mcp,langchain,crewai,pydantic\_ai,vercel\_ai,autogen). Empty = all.&quot;, &quot;required&quot;: false} |
| Input: enrich | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Run AI enrichment on findings (explanations + fixes). Requires llm-key.&quot;, &quot;required&quot;: false} |
| Input: enrich-model | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Claude model to use for enrichment (e.g. claude-sonnet-4-6). Defaults to the trustabl binary default (claude-haiku-4-5).&quot;, &quot;required&quot;: false} |
| Input: enrich-rules | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Comma-separated rule IDs to enrich (e.g. ADK-201,ADK-105). Empty = all findings.&quot;, &quot;required&quot;: false} |
| Input: fix-pr-base | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Base branch for the fix PR. Defaults to the branch being scanned.&quot;, &quot;required&quot;: false} |
| Input: github-token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Token used for SARIF upload and PR comments.&quot;, &quot;required&quot;: false} |
| Input: json-file | null | {&quot;default&quot;: &quot;trustabl.json&quot;, &quot;description&quot;: &quot;Path to write the full JSON ScanResult.&quot;, &quot;required&quot;: false} |
| Input: llm-key | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;API key for the LLM provider (BYOK). Required when enrich is true.&quot;, &quot;required&quot;: false} |
| Input: llm-provider | null | {&quot;default&quot;: &quot;anthropic&quot;, &quot;description&quot;: &quot;LLM provider for enrichment (e.g. anthropic). Defaults to anthropic.&quot;, &quot;required&quot;: false} |
| Input: max-annotations | null | {&quot;default&quot;: &quot;10&quot;, &quot;description&quot;: &quot;Maximum inline annotations to emit (worst-severity first).&quot;, &quot;required&quot;: false} |
| Input: risk-score-threshold | null | {&quot;default&quot;: &quot;0&quot;, &quot;description&quot;: &quot;Fail the job when the risk score (100 - readiness) is &gt;= this number. Range 0-100. Default 0 = disabled.&quot;, &quot;required&quot;: false} |
| Input: rules-ref | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Pin agent-reliability-rules git ref. Empty = engine default.&quot;, &quot;required&quot;: false} |
| Input: rules-repo | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Override agent-reliability-rules source repo (owner/name or URL).&quot;, &quot;required&quot;: false} |
| Input: sarif-file | null | {&quot;default&quot;: &quot;trustabl.sarif&quot;, &quot;description&quot;: &quot;Path to write SARIF output.&quot;, &quot;required&quot;: false} |
| Input: severity-threshold | null | {&quot;default&quot;: &quot;none&quot;, &quot;description&quot;: &quot;Fail the job when any finding&#x27;s severity is &gt;= this level. One of: none \| low \| medium \| high \| critical. Default &#x27;none&#x27; = disabled.&quot;, &quot;required&quot;: false} |
| Input: strict | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Pass --strict (fail on any finding regardless of severity).&quot;, &quot;required&quot;: false} |
| Input: target | null | {&quot;default&quot;: &quot;.&quot;, &quot;description&quot;: &quot;Path or GitHub URL to scan. Defaults to the caller&#x27;s checkout root.&quot;, &quot;required&quot;: false} |
| Input: upload-artifact | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Upload the JSON + SARIF results as a downloadable workflow artifact.&quot;, &quot;required&quot;: false} |
| Input: upload-sarif | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Upload SARIF to GitHub Code Scanning (Security tab + inline PR alerts). Requires \`permissions: security-events: write\`. Private repos additionally need GitHub Advanced Security; fork PRs get a read-only token. When upload is not permitted the action degrades to inline annotations and warns — it does not fail the job.&quot;, &quot;required&quot;: false} |
| Input: version | null | {&quot;default&quot;: &quot;latest&quot;, &quot;description&quot;: &quot;trustabl release to run: &#x27;latest&#x27; (default) resolves the newest release at run time, so new engine releases are picked up automatically; or an exact tag (e.g. v0.1.18) to pin one.&quot;, &quot;required&quot;: false} |
| Input: vuln-scan | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Pass --vuln-scan: match declared dependencies against a pinned OSV snapshot and report known CVEs as findings (off by default). Each match becomes a finding, so it flows through the readiness score, gating, annotations, and SARIF. Fetches the OSV database on first use, then caches it.&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;artifact-name&quot;, &quot;enrich-json-file&quot;, &quot;exit-code&quot;, &quot;findings-count&quot;, &quot;fix-pr-url&quot;, &quot;json-file&quot;, &quot;max-severity&quot;, &quot;readiness-score&quot;, &quot;risk-score&quot;, &quot;sarif-file&quot;, &quot;sarif-uploaded&quot;\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | 471a7eeb421a56501237df4b8a014c376fc250b8 |
| Selected tag | null | v0.6.0 |

## voidzero-dev/setup-vp

[Previous source](https://github.com/voidzero-dev/setup-vp/tree/12ac3887d08942687c0a9b09c59b320aacd7bf11/) · [Current source](https://github.com/voidzero-dev/setup-vp/tree/3496cbd4e491436c9ab28d631857a07692cf5a74/) · [Upstream code diff](https://github.com/voidzero-dev/setup-vp/compare/12ac3887d08942687c0a9b09c59b320aacd7bf11...3496cbd4e491436c9ab28d631857a07692cf5a74)

| Changed | Before | After |
| --- | --- | --- |
| Input: cache-prune | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Prune a pnpm store restored from a fallback key before saving it. Requires pnpm 12.16.0 or later and a full, unfiltered install. Set to false to skip pruning.&quot;, &quot;required&quot;: false} |
| Selected SHA | 12ac3887d08942687c0a9b09c59b320aacd7bf11 | 3496cbd4e491436c9ab28d631857a07692cf5a74 |
| Selected tag | v1.22.1 | v1.23.0 |
