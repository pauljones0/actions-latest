# Latest catalog changes

22 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## actions/create-github-app-token

[Previous source](https://github.com/actions/create-github-app-token/tree/f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc/) · [Current source](https://github.com/actions/create-github-app-token/tree/acaece7d8da19e4b5d04e168913c70a76932682e/) · [Upstream code diff](https://github.com/actions/create-github-app-token/compare/f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc...acaece7d8da19e4b5d04e168913c70a76932682e)

| Changed | Before | After |
| --- | --- | --- |
| Input: private-key | {&quot;description&quot;: &quot;GitHub App private key&quot;, &quot;required&quot;: true} | {&quot;description&quot;: &quot;GitHub App private key. If omitted, authenticate using GitHub Actions OIDC (requires client-id and id-token: write, and a private app owned by the workflow repository&#x27;s organization).&quot;, &quot;required&quot;: false} |
| Selected SHA | f418cff399f7aef4c2f0ad47e25ca7a6abbdd6fc | acaece7d8da19e4b5d04e168913c70a76932682e |
| Selected tag | v3.4.0 | v3.5.0 |

## Aletheore/Aletheore

[Previous source](https://github.com/Aletheore/Aletheore/tree/012d7b330095f96a72d0ac875ef777180e3b3cb8/) · [Current source](https://github.com/Aletheore/Aletheore/tree/f4b0804ed436a278edd5cf3749dc0d35199f072e/) · [Upstream code diff](https://github.com/Aletheore/Aletheore/compare/012d7b330095f96a72d0ac875ef777180e3b3cb8...f4b0804ed436a278edd5cf3749dc0d35199f072e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 012d7b330095f96a72d0ac875ef777180e3b3cb8 | f4b0804ed436a278edd5cf3749dc0d35199f072e |
| Selected tag | v0.18.0 | v0.18.1 |

## alokemajumder/Shai-Hulud-2.0-Detector

[Previous source](https://github.com/alokemajumder/Shai-Hulud-2.0-Detector) · [Current source](https://github.com/alokemajumder/Shai-Hulud-2.0-Detector/tree/2755f94762bf5012bc7be82c93e172eabbcd0802/)

| Changed | Before | After |
| --- | --- | --- |
| Input: allowlist-path | null | {&quot;default&quot;: &quot;.shai-hulud-allowlist.json&quot;, &quot;description&quot;: &quot;Path to allowlist JSON file for excluding false positives (default: .shai-hulud-allowlist.json)&quot;, &quot;required&quot;: false} |
| Input: fail-on-any | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Fail the action if any compromised packages or security findings are detected&quot;, &quot;required&quot;: false} |
| Input: fail-on-critical | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Fail the action if critical severity issues are found&quot;, &quot;required&quot;: false} |
| Input: fail-on-high | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Fail the action if high or critical severity issues are found&quot;, &quot;required&quot;: false} |
| Input: ignore-allowlist | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Ignore allowlist file and report all findings (useful for security audits)&quot;, &quot;required&quot;: false} |
| Input: output-format | null | {&quot;default&quot;: &quot;text&quot;, &quot;description&quot;: &quot;Output format: text, json, or sarif&quot;, &quot;required&quot;: false} |
| Input: scan-lockfiles | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Scan lockfiles (package-lock.json, yarn.lock) for transitive dependencies&quot;, &quot;required&quot;: false} |
| Input: scan-node-modules | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Scan node\_modules directory for installed packages&quot;, &quot;required&quot;: false} |
| Input: warn-on-allowlist | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Show allowlisted items as warnings instead of hiding them completely&quot;, &quot;required&quot;: false} |
| Input: working-directory | null | {&quot;default&quot;: &quot;.&quot;, &quot;description&quot;: &quot;Directory to scan (defaults to repository root)&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;affected-count&quot;, &quot;allowlisted-count&quot;, &quot;results&quot;, &quot;sarif-file&quot;, &quot;scan-time&quot;, &quot;security-findings&quot;, &quot;security-findings-count&quot;, &quot;status&quot;\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | 2755f94762bf5012bc7be82c93e172eabbcd0802 |
| Selected tag | null | v2.2.0 |

## anzy-renlab-ai/pronounce

[Previous source](https://github.com/anzy-renlab-ai/pronounce/tree/1bfd2a832f04eab963d4572b4718747efe9523de/) · [Current source](https://github.com/anzy-renlab-ai/pronounce/tree/3cffacfbf0385b02410736a4137d08cd36d56f5a/) · [Upstream code diff](https://github.com/anzy-renlab-ai/pronounce/compare/1bfd2a832f04eab963d4572b4718747efe9523de...3cffacfbf0385b02410736a4137d08cd36d56f5a)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 1bfd2a832f04eab963d4572b4718747efe9523de | 3cffacfbf0385b02410736a4137d08cd36d56f5a |
| Selected tag | v2.52.0 | v2.53.0 |

## aws-actions/amazon-ecs-deploy-express-service

[Previous source](https://github.com/aws-actions/amazon-ecs-deploy-express-service/tree/7c48a2de16441d528a3c89829831968dc1455010/) · [Current source](https://github.com/aws-actions/amazon-ecs-deploy-express-service/tree/fac9328e4cb23fdf572526b66626700cae2dfa39/) · [Upstream code diff](https://github.com/aws-actions/amazon-ecs-deploy-express-service/compare/7c48a2de16441d528a3c89829831968dc1455010...fac9328e4cb23fdf572526b66626700cae2dfa39)

| Changed | Before | After |
| --- | --- | --- |
| Input: cpu-architecture | null | {&quot;description&quot;: &quot;The CPU architecture for the service tasks (cpuArchitecture): X86\_64 or ARM64. Use ARM64 to run Graviton-based linux/arm64 container images. If not specified, Express Mode defaults to X86\_64.&quot;, &quot;required&quot;: false} |
| Input: execution-role-arn | {&quot;description&quot;: &quot;The ARN of the task execution role that grants the ECS agent permission to pull container images and publish logs&quot;, &quot;required&quot;: true} | {&quot;description&quot;: &quot;The ARN of the task execution role that grants the ECS agent permission to pull container images and publish logs. Required unless task-definition-arn is provided.&quot;, &quot;required&quot;: false} |
| Input: image | {&quot;description&quot;: &quot;The container image URI to deploy (e.g., 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest)&quot;, &quot;required&quot;: true} | {&quot;description&quot;: &quot;The container image URI to deploy (e.g., 123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest). Required unless task-definition-arn is provided.&quot;, &quot;required&quot;: false} |
| Input: task-definition-arn | null | {&quot;description&quot;: &quot;The ARN of a task definition to use for the service (taskDefinitionArn), instead of having Express Mode manage one. Allows full control over the task, such as adding sidecar containers. The task definition must be FARGATE-compatible and have a container named \\&quot;Main\\&quot; with a single TCP port mapping that includes a container port and port name. Cannot be combined with image, execution-role-arn, task-role-arn, cpu, memory, cpu-architecture, or the container configuration inputs — define those in the task definition instead.&quot;, &quot;required&quot;: false} |
| Runtime | node20 | node24 |
| Selected SHA | 7c48a2de16441d528a3c89829831968dc1455010 | fac9328e4cb23fdf572526b66626700cae2dfa39 |
| Selected tag | v1.2.2 | v1.3.0 |

## Added: brunnojob/cifuse

[Source](https://github.com/brunnojob/cifuse) — Group CI failures, verify source evidence and compare runs. Local-first reports without AI keys.

New entries still require observed stability and fresh scan evidence before usage.

## Added: brunnojob/patchscope

[Source](https://github.com/brunnojob/patchscope) — Git diff review checklists for risky changes, tests and CI permissions. Markdown, JSON and SARIF. No AI keys.

New entries still require observed stability and fresh scan evidence before usage.

## Added: brunnojob/stackatlas

[Source](https://github.com/brunnojob/stackatlas) — Validate a StackAtlas backup and flag domain renewals and unlinked infrastructure costs.

New entries still require observed stability and fresh scan evidence before usage.

## chromaui/action

[Previous source](https://github.com/chromaui/action/tree/9aca33c55a08693ae01e4242ffb6b4c9dea27cbd/) · [Current source](https://github.com/chromaui/action/tree/b89b03bdfe16d94ac5117dde8d322d02d278d9ff/) · [Upstream code diff](https://github.com/chromaui/action/compare/9aca33c55a08693ae01e4242ffb6b4c9dea27cbd...b89b03bdfe16d94ac5117dde8d322d02d278d9ff)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 9aca33c55a08693ae01e4242ffb6b4c9dea27cbd | b89b03bdfe16d94ac5117dde8d322d02d278d9ff |
| Selected tag | v19.0.1 | v19.0.3 |

## google-github-actions/auth

[Previous source](https://github.com/google-github-actions/auth/tree/7c6bc770dae815cd3e89ee6cdf493a5fab2cc093/) · [Current source](https://github.com/google-github-actions/auth/tree/9f7340860df7cdfaba9f643d21e26ff0024a5e77/) · [Upstream code diff](https://github.com/google-github-actions/auth/compare/7c6bc770dae815cd3e89ee6cdf493a5fab2cc093...9f7340860df7cdfaba9f643d21e26ff0024a5e77)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 7c6bc770dae815cd3e89ee6cdf493a5fab2cc093 | 9f7340860df7cdfaba9f643d21e26ff0024a5e77 |
| Selected tag | v3.0.0 | v3.1.0 |

## google-github-actions/upload-cloud-storage

[Previous source](https://github.com/google-github-actions/upload-cloud-storage/tree/6397bd7208e18d13ba2619ee21b9873edc94427a/) · [Current source](https://github.com/google-github-actions/upload-cloud-storage/tree/7098b6aca19d2b43620ba38a5c29b610ac159702/) · [Upstream code diff](https://github.com/google-github-actions/upload-cloud-storage/compare/6397bd7208e18d13ba2619ee21b9873edc94427a...7098b6aca19d2b43620ba38a5c29b610ac159702)

| Changed | Before | After |
| --- | --- | --- |
| Input: headers | {&quot;description&quot;: &quot;Set object metadata. For example, to set the \`Content-Type\` header to\\n\`application/json\` and custom metadata with key \`custom-field\` and value\\n\`custom-value\`:\\n\\n\`\`\`yaml\\nheaders: \|-\\n  content-type: &#x27;application/json&#x27;\\n  x-goog-meta-custom-field: &#x27;custom-value&#x27;\\n\`\`\`\\n\\nSettable fields are: \`cache-control\`, \`content-disposition\`,\\n\`content-encoding\`, \`content-language\`, \`content-type\`, \`custom-time\`. See\\n\[the\\ndocument\](https://cloud.google.com/storage/docs/gsutil/addlhelp/WorkingWithObjectMetadata#settable-fields;-field-values)\\nfor details. All custom metadata fields must be prefixed with\\n\`x-goog-meta-\`.&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Set object metadata. For example, to set the \`Content-Type\` header to\\n\`application/json\` and custom metadata with key \`custom-field\` and value\\n\`custom-value\`:\\n\\n\`\`\`yaml\\nheaders: \|-\\n  content-type: &#x27;application/json&#x27;\\n  x-goog-meta-custom-field: &#x27;custom-value&#x27;\\n\`\`\`\\n\\nSettable fields are: \`cache-control\`, \`content-disposition\`,\\n\`content-encoding\`, \`content-language\`, \`content-type\`, \`custom-time\`. See\\n\[the\\ndocument\](https://docs.cloud.google.com/storage/docs/metadata)\\nfor details. All custom metadata fields must be prefixed with\\n\`x-goog-meta-\`.&quot;, &quot;required&quot;: false} |
| Selected SHA | 6397bd7208e18d13ba2619ee21b9873edc94427a | 7098b6aca19d2b43620ba38a5c29b610ac159702 |
| Selected tag | v3.0.0 | v4.0.0 |

## JetBrains/qodana-action

[Previous source](https://github.com/JetBrains/qodana-action/tree/190c8a80ad0bd07a33eab63aa7f0c2f36ce6c623/) · [Current source](https://github.com/JetBrains/qodana-action/tree/190c8a80ad0bd07a33eab63aa7f0c2f36ce6c623/)

| Changed | Before | After |
| --- | --- | --- |
| Selected tag | v2026.3.3 | v2026.3.4 |

## node9-ai/node9-proxy

[Previous source](https://github.com/node9-ai/node9-proxy/tree/da3cbe6927dfc300ae278e4b7b7c76ee4ba99663/) · [Current source](https://github.com/node9-ai/node9-proxy/tree/ed03882b7477729ba9ec5f0d7581f2229971225d/) · [Upstream code diff](https://github.com/node9-ai/node9-proxy/compare/da3cbe6927dfc300ae278e4b7b7c76ee4ba99663...ed03882b7477729ba9ec5f0d7581f2229971225d)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | da3cbe6927dfc300ae278e4b7b7c76ee4ba99663 | ed03882b7477729ba9ec5f0d7581f2229971225d |
| Selected tag | v2.97.1 | v2.97.2 |

## openai/codex-action

[Previous source](https://github.com/openai/codex-action/tree/7c536bb5d85a1862fb9196883f1e73ac7f857114/) · [Current source](https://github.com/openai/codex-action/tree/72a8252ca7bc8723ad872daa57b92783c378dc11/) · [Upstream code diff](https://github.com/openai/codex-action/compare/7c536bb5d85a1862fb9196883f1e73ac7f857114...72a8252ca7bc8723ad872daa57b92783c378dc11)

| Changed | Before | After |
| --- | --- | --- |
| Description | Run \`codex exec\` with a prompt. | Run Codex in GitHub Actions for pull request reviews, code changes, and custom automation. |
| Selected SHA | 7c536bb5d85a1862fb9196883f1e73ac7f857114 | 72a8252ca7bc8723ad872daa57b92783c378dc11 |
| Selected tag | v1.15 | v1.16 |

## openai/fence

[Previous source](https://github.com/openai/fence/tree/5535fc9f7c81384d308ffe32b83501f1d3d29b5c/) · [Current source](https://github.com/openai/fence/tree/18976ccaadd8b5f75a4cd02c9a5a7bd9d565db9b/) · [Upstream code diff](https://github.com/openai/fence/compare/5535fc9f7c81384d308ffe32b83501f1d3d29b5c...18976ccaadd8b5f75a4cd02c9a5a7bd9d565db9b)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 5535fc9f7c81384d308ffe32b83501f1d3d29b5c | 18976ccaadd8b5f75a4cd02c9a5a7bd9d565db9b |
| Selected tag | v0.17.0 | v0.18.0 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/9ba30269a58e5bc1a84e247aac5487272d6b06c8/) · [Current source](https://github.com/pullfrog/pullfrog/tree/620f8beaaedb187846a9ccd22bb92b5ca1028f71/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/9ba30269a58e5bc1a84e247aac5487272d6b06c8...620f8beaaedb187846a9ccd22bb92b5ca1028f71)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 9ba30269a58e5bc1a84e247aac5487272d6b06c8 | 620f8beaaedb187846a9ccd22bb92b5ca1028f71 |
| Selected tag | v0.1.190 | v0.1.192 |

## reviewdog/action-hadolint

[Previous source](https://github.com/reviewdog/action-hadolint/tree/a1cdd83bb88786e06c66709a6c7e0862c4ba575e/) · [Current source](https://github.com/reviewdog/action-hadolint/tree/51420894b1014f78e75ada23c1a2732291ffc774/) · [Upstream code diff](https://github.com/reviewdog/action-hadolint/compare/a1cdd83bb88786e06c66709a6c7e0862c4ba575e...51420894b1014f78e75ada23c1a2732291ffc774)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | a1cdd83bb88786e06c66709a6c7e0862c4ba575e | 51420894b1014f78e75ada23c1a2732291ffc774 |
| Selected tag | v1.57.0 | v1.58.0 |

## Songmu/tagpr

[Previous source](https://github.com/Songmu/tagpr/tree/047aec4b6c0ce166f52958b5a97f5a3d927fd65b/) · [Current source](https://github.com/Songmu/tagpr/tree/73186501bab29a71f1a712b7b2268ee84ba29ed4/) · [Upstream code diff](https://github.com/Songmu/tagpr/compare/047aec4b6c0ce166f52958b5a97f5a3d927fd65b...73186501bab29a71f1a712b7b2268ee84ba29ed4)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;default&quot;: &quot;v1.22.0&quot;, &quot;description&quot;: &quot;A version to install tagpr&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;v1.22.1&quot;, &quot;description&quot;: &quot;A version to install tagpr&quot;, &quot;required&quot;: false} |
| Selected SHA | 047aec4b6c0ce166f52958b5a97f5a3d927fd65b | 73186501bab29a71f1a712b7b2268ee84ba29ed4 |
| Selected tag | v1.22.0 | v1.22.1 |

## step-security/harden-runner

[Previous source](https://github.com/step-security/harden-runner/tree/a0aec960f8e7f7f2a0335a089fb53d28a4bedeab/) · [Current source](https://github.com/step-security/harden-runner/tree/2729a7c62761011636927c1fdd6ae297c79cf96c/) · [Upstream code diff](https://github.com/step-security/harden-runner/compare/a0aec960f8e7f7f2a0335a089fb53d28a4bedeab...2729a7c62761011636927c1fdd6ae297c79cf96c)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | a0aec960f8e7f7f2a0335a089fb53d28a4bedeab | 2729a7c62761011636927c1fdd6ae297c79cf96c |
| Selected tag | v2.24.0 | v2.24.1 |

## taiki-e/install-action

[Previous source](https://github.com/taiki-e/install-action/tree/501bf3595e5fdb7b77ce4ef5d2296dfecfe6602c/) · [Current source](https://github.com/taiki-e/install-action/tree/8ec25d6ca4de8cb6c8261af8377a9b9bab4fa112/) · [Upstream code diff](https://github.com/taiki-e/install-action/compare/501bf3595e5fdb7b77ce4ef5d2296dfecfe6602c...8ec25d6ca4de8cb6c8261af8377a9b9bab4fa112)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 501bf3595e5fdb7b77ce4ef5d2296dfecfe6602c | 8ec25d6ca4de8cb6c8261af8377a9b9bab4fa112 |
| Selected tag | v2.91.3 | v2.91.5 |

## techpivot/terraform-module-releaser

[Previous source](https://github.com/techpivot/terraform-module-releaser/tree/c23a8dc9664cb802aa74a9759c575fcdaeed974e/) · [Current source](https://github.com/techpivot/terraform-module-releaser/tree/4dc14c78e8c187bb35678b318c06d1fe7c42ce66/) · [Upstream code diff](https://github.com/techpivot/terraform-module-releaser/compare/c23a8dc9664cb802aa74a9759c575fcdaeed974e...4dc14c78e8c187bb35678b318c06d1fe7c42ce66)

| Changed | Before | After |
| --- | --- | --- |
| Input: module-path-ignore | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;A comma-separated list of module paths to completely ignore during processing. Paths matching these patterns will not be considered for versioning, releases, or documentation generation. These patterns follow glob syntax and are  relative to the repository root. Use this to exclude example modules, test modules, or other paths that should not  be treated as releasable modules.\\nThis is a top-level filter: if a module matches any of these patterns, it is completely excluded from all release, versioning, and documentation logic. No releases will ever happen for a module that matches this filter.\\nThe minimatch syntax is used for pattern matching. Patterns are relative to the workspace directory (no leading slash).\\nNOTE: To match both a directory and its contents, use separate patterns (e.g., \\&quot;dir,dir/\*\*\\&quot;).\\n&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;A comma-separated list of module paths to completely ignore during processing. Paths matching these patterns will not be considered for versioning, releases, or documentation generation. These patterns follow glob syntax and are  relative to the repository root. Use this to exclude example modules, test modules, or other paths that should not  be treated as releasable modules.\\nThis is a top-level filter: if a module matches any of these patterns, it is completely excluded from all release, versioning, and documentation logic. No releases will ever happen for a module that matches this filter.\\nThe minimatch syntax is used for pattern matching. Patterns are relative to the workspace directory (no leading slash) and use forward slashes on every runner, including Windows.\\nNOTE: To match both a directory and its contents, use separate patterns (e.g., \\&quot;dir,dir/\*\*\\&quot;).\\n&quot;, &quot;required&quot;: false} |
| Input: modules-directory | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;The directory that contains the Terraform modules, relative to the repository root, such as \\&quot;modules\\&quot; or \\&quot;terraform/modules\\&quot;. It is left out of module names, tags, releases, and wiki pages. With \\&quot;modules\\&quot;, the module in modules/aws/vpc is released as aws/vpc/v1.2.0 instead of modules/aws/vpc/v1.2.0. Its existing tags stay, and its versions continue from them. When empty (the default), modules can be anywhere in the repository.\\nOnly directories below it are modules, and the run fails when there is none. The releases of other directories no longer belong to a module, so delete-legacy-tags deletes them. If you remove the input later, modules get their long names back, and the short tags are deleted. See \\&quot;Directory Structure Best Practices\\&quot; in the README before setting it in a repository that has releases.\\nPatterns in module-path-ignore stay relative to the repository root.\\n&quot;, &quot;required&quot;: false} |
| Selected SHA | c23a8dc9664cb802aa74a9759c575fcdaeed974e | 4dc14c78e8c187bb35678b318c06d1fe7c42ce66 |
| Selected tag | v2.3.1 | v2.4.0 |

## treosh/lighthouse-ci-action

[Previous source](https://github.com/treosh/lighthouse-ci-action/tree/f7e634c1119b73c70851271c2182a2be93d762a1/) · [Current source](https://github.com/treosh/lighthouse-ci-action/tree/f7fbad214a576787230bb9581f4137bc3cbef008/) · [Upstream code diff](https://github.com/treosh/lighthouse-ci-action/compare/f7e634c1119b73c70851271c2182a2be93d762a1...f7fbad214a576787230bb9581f4137bc3cbef008)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | f7e634c1119b73c70851271c2182a2be93d762a1 | f7fbad214a576787230bb9581f4137bc3cbef008 |
| Selected tag | 13.8.0 | 13.9.0 |
