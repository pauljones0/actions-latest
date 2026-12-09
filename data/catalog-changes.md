# Latest catalog changes

26 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## anthropics/claude-code-action

[Previous source](https://github.com/anthropics/claude-code-action/tree/4411a9e9b0283becf4b924f7bce360fd7756c78c/) · [Current source](https://github.com/anthropics/claude-code-action/tree/9f8ede8e419ef9c96137a6e6da7e943d25a08412/) · [Upstream code diff](https://github.com/anthropics/claude-code-action/compare/4411a9e9b0283becf4b924f7bce360fd7756c78c...9f8ede8e419ef9c96137a6e6da7e943d25a08412)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 4411a9e9b0283becf4b924f7bce360fd7756c78c | 9f8ede8e419ef9c96137a6e6da7e943d25a08412 |
| Selected tag | v1.0.290 | v1.0.292 |

## astral-sh/setup-uv

[Previous source](https://github.com/astral-sh/setup-uv/tree/1db35dd8eee11c5894872e0b383ae6c406cf738d/) · [Current source](https://github.com/astral-sh/setup-uv/tree/2a39bcff78b189a5800d31cfcf0205c7a3e8381e/) · [Upstream code diff](https://github.com/astral-sh/setup-uv/compare/1db35dd8eee11c5894872e0b383ae6c406cf738d...2a39bcff78b189a5800d31cfcf0205c7a3e8381e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 1db35dd8eee11c5894872e0b383ae6c406cf738d | 2a39bcff78b189a5800d31cfcf0205c7a3e8381e |
| Selected tag | v10.4.0 | v10.4.1 |

## aws-actions/configure-aws-credentials

[Previous source](https://github.com/aws-actions/configure-aws-credentials/tree/45666896f5d8e0f10ae255413f3a4cdd03bdc8f5/) · [Current source](https://github.com/aws-actions/configure-aws-credentials/tree/dc15517bef6b1d2dbba9c6871a971c61ecfbc08e/) · [Upstream code diff](https://github.com/aws-actions/configure-aws-credentials/compare/45666896f5d8e0f10ae255413f3a4cdd03bdc8f5...dc15517bef6b1d2dbba9c6871a971c61ecfbc08e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 45666896f5d8e0f10ae255413f3a4cdd03bdc8f5 | dc15517bef6b1d2dbba9c6871a971c61ecfbc08e |
| Selected tag | v6.3.1 | v6.3.2 |

## bcomnes/deploy-to-neocities

[Previous source](https://github.com/bcomnes/deploy-to-neocities) · [Current source](https://github.com/bcomnes/deploy-to-neocities/tree/3aacf5fffcde566990d808cf1015d906aca43ae0/)

| Changed | Before | After |
| --- | --- | --- |
| Input: api\_key | null | {&quot;description&quot;: &quot;Neocities API key for site to deploy to&quot;, &quot;required&quot;: true} |
| Input: api\_token | null | {&quot;deprecationMessage&quot;: &quot;api\_token is deprecated, use api\_key instead&quot;, &quot;description&quot;: &quot;Neocities API key for site to deploy to&quot;, &quot;required&quot;: false} |
| Input: cleanup | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Delete orphaned files on neocities that don&#x27;t exist in distDir&quot;, &quot;required&quot;: true} |
| Input: dist\_dir | null | {&quot;default&quot;: &quot;public&quot;, &quot;description&quot;: &quot;Local folder to deploy to neocities&quot;, &quot;required&quot;: true} |
| Input: neocities\_supporter | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Set to true if you are a Neocities supporter to bypass file type upload restrictions&quot;, &quot;required&quot;: true} |
| Input: preview\_before\_deploy | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Set to true if you want to print deploy preview stats prior to deploying.&quot;, &quot;required&quot;: false} |
| Input: protected\_files | null | {&quot;description&quot;: &quot;A glob string that prevents matched files from ever being deleted.&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | 3aacf5fffcde566990d808cf1015d906aca43ae0 |
| Selected tag | null | v3.0.7 |

## bridgecrewio/checkov-action

[Previous source](https://github.com/bridgecrewio/checkov-action/tree/b782b35c8411ff565b881fba67ceebdb426d7dc4/) · [Current source](https://github.com/bridgecrewio/checkov-action/tree/fbad74212186c2f7e34d7c9ca11520926da12d14/) · [Upstream code diff](https://github.com/bridgecrewio/checkov-action/compare/b782b35c8411ff565b881fba67ceebdb426d7dc4...fbad74212186c2f7e34d7c9ca11520926da12d14)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | b782b35c8411ff565b881fba67ceebdb426d7dc4 | fbad74212186c2f7e34d7c9ca11520926da12d14 |
| Selected tag | v12.3147.0 | v12.3150.0 |

## brunnojob/ForgeLabs

[Previous source](https://github.com/brunnojob/ForgeLabs) · [Current source](https://github.com/brunnojob/ForgeLabs/tree/a93d1286d060974a0d9dd50bb2a400c8971adca9/)

| Changed | Before | After |
| --- | --- | --- |
| Input: github-token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Token with Actions and Checks read access. Defaults to the workflow token.&quot;, &quot;required&quot;: false} |
| Input: run-url | null | {&quot;description&quot;: &quot;GitHub Actions run URL, optionally with /attempts/&lt;number&gt;. Defaults to the triggering workflow\_run.&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;case-path&quot;, &quot;evidence-count&quot;\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | a93d1286d060974a0d9dd50bb2a400c8971adca9 |
| Selected tag | null | v1.0.0 |

## chromaui/action

[Previous source](https://github.com/chromaui/action/tree/0a7067e5ffc663a631b14db505d8a94b26e1bf2f/) · [Current source](https://github.com/chromaui/action/tree/be7717762c5efa8c59c1e51b7ee173ae9968aa73/) · [Upstream code diff](https://github.com/chromaui/action/compare/0a7067e5ffc663a631b14db505d8a94b26e1bf2f...be7717762c5efa8c59c1e51b7ee173ae9968aa73)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 0a7067e5ffc663a631b14db505d8a94b26e1bf2f | be7717762c5efa8c59c1e51b7ee173ae9968aa73 |
| Selected tag | v18.15.3 | v18.15.5 |

## dprint/check

[Previous source](https://github.com/dprint/check/tree/371a959e3c77f34a76a03d2c50df2e3f2302d016/) · [Current source](https://github.com/dprint/check/tree/84bad67496489d795764b52b60d0667746b2961f/) · [Upstream code diff](https://github.com/dprint/check/compare/371a959e3c77f34a76a03d2c50df2e3f2302d016...84bad67496489d795764b52b60d0667746b2961f)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 371a959e3c77f34a76a03d2c50df2e3f2302d016 | 84bad67496489d795764b52b60d0667746b2961f |
| Selected tag | v2.6 | v2.7 |

## duriantaco/skylos

[Previous source](https://github.com/duriantaco/skylos/tree/7fff87665c7e03833d02e2d5d732688981a56cbc/) · [Current source](https://github.com/duriantaco/skylos/tree/754355dec981b0b6520753dbf6842fb258814242/) · [Upstream code diff](https://github.com/duriantaco/skylos/compare/7fff87665c7e03833d02e2d5d732688981a56cbc...754355dec981b0b6520753dbf6842fb258814242)

| Changed | Before | After |
| --- | --- | --- |
| Input: postgres-policy | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;In gate or review mode, check changed production PostgreSQL migrations using the pull request or merge queue base policy. Requires fetch-depth: 0.&quot;, &quot;required&quot;: false} |
| Selected SHA | 7fff87665c7e03833d02e2d5d732688981a56cbc | 754355dec981b0b6520753dbf6842fb258814242 |
| Selected tag | v5.8.0 | v5.9.0 |

## esphome/build-action

[Previous source](https://github.com/esphome/build-action/tree/ae5408cdbc4f70692bf8e345c4982bca05a93667/) · [Current source](https://github.com/esphome/build-action/tree/1ea591a88df2ba3f54cdb205620eefea29400d2e/) · [Upstream code diff](https://github.com/esphome/build-action/compare/ae5408cdbc4f70692bf8e345c4982bca05a93667...1ea591a88df2ba3f54cdb205620eefea29400d2e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | ae5408cdbc4f70692bf8e345c4982bca05a93667 | 1ea591a88df2ba3f54cdb205620eefea29400d2e |
| Selected tag | v8.1.0 | v8.2.0 |

## game-ci/steam-deploy

[Previous source](https://github.com/game-ci/steam-deploy/tree/1c487ecde10efac6b6630e38978187c09497c427/) · [Current source](https://github.com/game-ci/steam-deploy/tree/71da67d5c633aeb43b9a646eff88276f49446594/) · [Upstream code diff](https://github.com/game-ci/steam-deploy/compare/1c487ecde10efac6b6630e38978187c09497c427...71da67d5c633aeb43b9a646eff88276f49446594)

| Changed | Before | After |
| --- | --- | --- |
| Input: githubToken | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Token used to authenticate the GitHub requests that install the game-ci CLI: resolving cliVersion: latest to a concrete release tag, and downloading the release itself. Defaults to the token GitHub Actions provides for every run automatically - no need to set this unless you have a reason to override it.&quot;, &quot;required&quot;: false} |
| Selected SHA | 1c487ecde10efac6b6630e38978187c09497c427 | 71da67d5c633aeb43b9a646eff88276f49446594 |
| Selected tag | v3.3.0 | v3.3.1 |

## ghalactic/github-release-from-tag

[Previous source](https://github.com/ghalactic/github-release-from-tag) · [Current source](https://github.com/ghalactic/github-release-from-tag/tree/30770b91acccc8e1e2f14562d813cb30af08f1c6/)

| Changed | Before | After |
| --- | --- | --- |
| Input: assets | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Assets to be associated with releases, encoded as a YAML (or JSON) array. The schema of this value matches the schema for the \\&quot;assets\\&quot; config file property.&quot;} |
| Input: checksumGenerateAssets | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Set to \\&quot;false\\&quot; to disable generation of checksum assets for the release.&quot;} |
| Input: discussionCategory | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;If specified, a discussion of the specified category is created and linked to the release. The value must be a category that already exists in the repository.&quot;} |
| Input: discussionReactions | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;A comma-separated list of reactions to create for discussions linked to releases. A valid value with all available reactions is \\&quot;+1,-1,laugh,hooray,confused,heart,rocket,eyes\\&quot;.&quot;} |
| Input: draft | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Set to \\&quot;true\\&quot; to produce releases in a draft state.&quot;} |
| Input: generateReleaseNotes | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Set to \\&quot;true\\&quot; to append automatically generated release notes to the release body.&quot;} |
| Input: makeLatest | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Strategy for setting the published release as the repo&#x27;s latest release. Valid values are \\&quot;if-new\\&quot;, \\&quot;semver\\&quot;, \\&quot;legacy\\&quot;, \\&quot;always\\&quot;, and \\&quot;never\\&quot;.&quot;} |
| Input: prerelease | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Set to \\&quot;true\\&quot; or \\&quot;false\\&quot; to override the automatic tag name based pre-release detection.&quot;} |
| Input: reactions | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;A comma-separated list of reactions to create for the release. A valid value with all available reactions is \\&quot;+1,laugh,hooray,heart,rocket,eyes\\&quot;.&quot;} |
| Input: summaryEnabled | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Set to \\&quot;false\\&quot; to disable GitHub Actions job summary creation.&quot;} |
| Input: token | null | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;The GitHub token to use when managing releases.&quot;} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;assets&quot;, &quot;discussionId&quot;, &quot;discussionNumber&quot;, &quot;discussionUrl&quot;, &quot;generatedReleaseNotes&quot;, &quot;releaseBody&quot;, &quot;releaseId&quot;, &quot;releaseName&quot;, &quot;releaseUploadUrl&quot;, &quot;releaseUrl&quot;, &quot;releaseWasCreated&quot;, &quot;tagBody&quot;, &quot;tagBodyRendered&quot;, &quot;tagIsSemVer&quot;, &quot;tagIsStable&quot;, &quot;tagName&quot;, &quot;tagSubject&quot;, &quot;taggerAvatarUrl&quot;, &quot;taggerLogin&quot;\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | 30770b91acccc8e1e2f14562d813cb30af08f1c6 |
| Selected tag | null | v6.1.0 |

## Added: hooosberg/SOP.md

[Source](https://github.com/hooosberg/SOP.md) — Validate SOP.md workflow contracts, workspace graphs, and secret/path sanitization with zero dependencies.

New entries still require observed stability and fresh scan evidence before usage.

## hoverkraft-tech/compose-action

[Previous source](https://github.com/hoverkraft-tech/compose-action/tree/cdaf49f2d715a87c3387e86cb35c772b14f0efe0/) · [Current source](https://github.com/hoverkraft-tech/compose-action/tree/2b5b9a275511b1f6f417d2095608d6290c10aec4/) · [Upstream code diff](https://github.com/hoverkraft-tech/compose-action/compare/cdaf49f2d715a87c3387e86cb35c772b14f0efe0...2b5b9a275511b1f6f417d2095608d6290c10aec4)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | cdaf49f2d715a87c3387e86cb35c772b14f0efe0 | 2b5b9a275511b1f6f417d2095608d6290c10aec4 |
| Selected tag | v3.2.1 | v3.2.2 |

## jdx/mise-action

[Previous source](https://github.com/jdx/mise-action/tree/3277a0f272901982804abc53abd93520db809be4/) · [Current source](https://github.com/jdx/mise-action/tree/7e2b3c3d1450331892809a84e22e30e3f52c1e92/) · [Upstream code diff](https://github.com/jdx/mise-action/compare/3277a0f272901982804abc53abd93520db809be4...7e2b3c3d1450331892809a84e22e30e3f52c1e92)

| Changed | Before | After |
| --- | --- | --- |
| Input: min\_version | null | {&quot;description&quot;: &quot;When version is not specified, the oldest mise to accept, such as 2026.12.0. A cached mise older than this is updated, and this version is installed if the newest release allowed by minimum\_release\_age is older.\\nFails if version is set to an older release.\\n&quot;, &quot;required&quot;: false} |
| Selected SHA | 3277a0f272901982804abc53abd93520db809be4 | 7e2b3c3d1450331892809a84e22e30e3f52c1e92 |
| Selected tag | v5.4.0 | v5.5.0 |

## JetBrains/qodana-action

[Previous source](https://github.com/JetBrains/qodana-action/tree/aa698739cd4b8204ad53291bea7e16cd75da3c9f/) · [Current source](https://github.com/JetBrains/qodana-action/tree/ebc36052f1e11cb3d0c02c2de950d70d538d9e30/) · [Upstream code diff](https://github.com/JetBrains/qodana-action/compare/aa698739cd4b8204ad53291bea7e16cd75da3c9f...ebc36052f1e11cb3d0c02c2de950d70d538d9e30)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | aa698739cd4b8204ad53291bea7e16cd75da3c9f | ebc36052f1e11cb3d0c02c2de950d70d538d9e30 |
| Selected tag | v2026.3.1 | v2026.3.2 |

## node9-ai/node9-proxy

[Previous source](https://github.com/node9-ai/node9-proxy/tree/ef567ab178a3dea56e835dd5713e96e3ae0547eb/) · [Current source](https://github.com/node9-ai/node9-proxy/tree/8204b7201859d7ecf6545d3bc462dd38b8b5af5d/) · [Upstream code diff](https://github.com/node9-ai/node9-proxy/compare/ef567ab178a3dea56e835dd5713e96e3ae0547eb...8204b7201859d7ecf6545d3bc462dd38b8b5af5d)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | ef567ab178a3dea56e835dd5713e96e3ae0547eb | 8204b7201859d7ecf6545d3bc462dd38b8b5af5d |
| Selected tag | v2.76.2 | v2.80.0 |

## Added: OctopusDeploy/install-octopus-cli-action

[Source](https://github.com/OctopusDeploy/install-octopus-cli-action) — GitHub Action to install the Octopus CLI

New entries still require observed stability and fresh scan evidence before usage.

## onramper/action-deploy-aws-static-site

[Previous source](https://github.com/onramper/action-deploy-aws-static-site) · [Current source](https://github.com/onramper/action-deploy-aws-static-site/tree/5d45059f72f7faaa963680fe96931cdc86335060/)

| Changed | Before | After |
| --- | --- | --- |
| Input: AWS\_ACCESS\_KEY\_ID | null | {&quot;description&quot;: &quot;The key id of your AWS Credentials&quot;, &quot;required&quot;: true} |
| Input: AWS\_SECRET\_ACCESS\_KEY | null | {&quot;description&quot;: &quot;The secret key of your AWS Credentials&quot;, &quot;required&quot;: true} |
| Input: domain | null | {&quot;description&quot;: &quot;Full qualified domain (eg: subdomain.example.com) where the site will be deployed&quot;, &quot;required&quot;: true} |
| Input: publish\_dir | null | {&quot;description&quot;: &quot;Local directory to be published as a static site&quot;, &quot;required&quot;: true} |
| Observed stability | null | observed |
| Outputs | null | \[\] |
| Runtime | null | node12 |
| Security | unknown | clean |
| Selected SHA | null | 5d45059f72f7faaa963680fe96931cdc86335060 |
| Selected tag | null | v3.2.0 |

## openqodex/openqodex

[Previous source](https://github.com/openqodex/openqodex/tree/7685c86a9fee80d0466926bc63807b292e991dc3/) · [Current source](https://github.com/openqodex/openqodex/tree/e7f57c4ac2a387f9b8f93a5fba444904e8c22e90/) · [Upstream code diff](https://github.com/openqodex/openqodex/compare/7685c86a9fee80d0466926bc63807b292e991dc3...e7f57c4ac2a387f9b8f93a5fba444904e8c22e90)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;default&quot;: &quot;0.26.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;0.27.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} |
| Selected SHA | 7685c86a9fee80d0466926bc63807b292e991dc3 | e7f57c4ac2a387f9b8f93a5fba444904e8c22e90 |
| Selected tag | v0.26.0 | v0.27.0 |

## peakoss/anti-slop

[Previous source](https://github.com/peakoss/anti-slop/tree/57858eead489d08b255fab2af45a506c2ca6eab2/) · [Current source](https://github.com/peakoss/anti-slop/tree/5de8894f2b5a196bd261fd7a4cdd275218c0284e/) · [Upstream code diff](https://github.com/peakoss/anti-slop/compare/57858eead489d08b255fab2af45a506c2ca6eab2...5de8894f2b5a196bd261fd7a4cdd275218c0284e)

| Changed | Before | After |
| --- | --- | --- |
| Input: exempt-author-association | {&quot;default&quot;: &quot;OWNER,MEMBER,COLLABORATOR&quot;, &quot;description&quot;: &quot;Comma-separated list of GitHub author associations exempt from all checks.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;OWNER,MEMBER,COLLABORATOR&quot;, &quot;description&quot;: &quot;Comma-separated list of GitHub author associations exempt from all checks in a public repository.&quot;, &quot;required&quot;: false} |
| Input: require-public-profile | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Require the PR author to have a public GitHub profile.&quot;, &quot;required&quot;: false} | null |
| Selected SHA | 57858eead489d08b255fab2af45a506c2ca6eab2 | 5de8894f2b5a196bd261fd7a4cdd275218c0284e |
| Selected tag | v0.3.0 | v0.4.0 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/3207e8e5d5908a538e44a1ccf36ef9e14002e400/) · [Current source](https://github.com/pullfrog/pullfrog/tree/fd8ce94ae6a0ce79e0074b89b58cf4903180bf8c/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/3207e8e5d5908a538e44a1ccf36ef9e14002e400...fd8ce94ae6a0ce79e0074b89b58cf4903180bf8c)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 3207e8e5d5908a538e44a1ccf36ef9e14002e400 | fd8ce94ae6a0ce79e0074b89b58cf4903180bf8c |
| Selected tag | v0.1.152 | v0.1.156 |

## ruzickap/action-my-broken-link-checker

[Previous source](https://github.com/ruzickap/action-my-broken-link-checker/tree/568c4e0e64c61a15d529e33b53408dfa7454ad45/) · [Current source](https://github.com/ruzickap/action-my-broken-link-checker/tree/3b3e1f23594cd7aed3a8107e3e28e27c04f0b46f/) · [Upstream code diff](https://github.com/ruzickap/action-my-broken-link-checker/compare/568c4e0e64c61a15d529e33b53408dfa7454ad45...3b3e1f23594cd7aed3a8107e3e28e27c04f0b46f)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 568c4e0e64c61a15d529e33b53408dfa7454ad45 | 3b3e1f23594cd7aed3a8107e3e28e27c04f0b46f |
| Selected tag | v3.1.1 | v3.1.2 |

## taiki-e/install-action

[Previous source](https://github.com/taiki-e/install-action/tree/073e1fd0bc889c9aee68dbaaa927cde1b5653a83/) · [Current source](https://github.com/taiki-e/install-action/tree/43dc658ea8a4fa76c68a84c0acd17c34169b6e2a/) · [Upstream code diff](https://github.com/taiki-e/install-action/compare/073e1fd0bc889c9aee68dbaaa927cde1b5653a83...43dc658ea8a4fa76c68a84c0acd17c34169b6e2a)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 073e1fd0bc889c9aee68dbaaa927cde1b5653a83 | 43dc658ea8a4fa76c68a84c0acd17c34169b6e2a |
| Selected tag | v2.90.11 | v2.90.12 |

## tmatens/compose-lint

[Previous source](https://github.com/tmatens/compose-lint/tree/18ee1e6a646acbdcc7eb674fb27a164ad179c2e4/) · [Current source](https://github.com/tmatens/compose-lint/tree/4afe5df0fcb342ec92a9fb11a51377e04b3e2487/) · [Upstream code diff](https://github.com/tmatens/compose-lint/compare/18ee1e6a646acbdcc7eb674fb27a164ad179c2e4...4afe5df0fcb342ec92a9fb11a51377e04b3e2487)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 18ee1e6a646acbdcc7eb674fb27a164ad179c2e4 | 4afe5df0fcb342ec92a9fb11a51377e04b3e2487 |
| Selected tag | v1.9.1 | v1.10.0 |

## warpdotdev/oz-agent-action

[Previous source](https://github.com/warpdotdev/oz-agent-action/tree/b0c640eb560d1f2fc283244c582830aa16cefd8c/) · [Current source](https://github.com/warpdotdev/oz-agent-action/tree/49dddc025357963f8741dc14b199e2b8f900dc2e/) · [Upstream code diff](https://github.com/warpdotdev/oz-agent-action/compare/b0c640eb560d1f2fc283244c582830aa16cefd8c...49dddc025357963f8741dc14b199e2b8f900dc2e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | b0c640eb560d1f2fc283244c582830aa16cefd8c | 49dddc025357963f8741dc14b199e2b8f900dc2e |
| Selected tag | v1.0.39 | v1.0.40 |
