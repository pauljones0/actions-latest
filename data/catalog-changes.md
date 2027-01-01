# Latest catalog changes

12 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## antongulin/robin

[Previous source](https://github.com/antongulin/robin/tree/113e91b5fa1f645839284b8c613743c6a7bf6bd8/) · [Current source](https://github.com/antongulin/robin/tree/bf41eed1459712eed43e5dfe4365c8052c3b3cce/) · [Upstream code diff](https://github.com/antongulin/robin/compare/113e91b5fa1f645839284b8c613743c6a7bf6bd8...bf41eed1459712eed43e5dfe4365c8052c3b3cce)

| Changed | Before | After |
| --- | --- | --- |
| Input: llm-queue-url | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Optional address of your own account queue service, which picks the LLM account (base URL, model and key) for one review at a time. Empty (default) turns it off. Must be https, with no user info, query or fragment. See the protocol in docs/ADVANCED.md#account-queue-optional.&quot;, &quot;required&quot;: false} |
| Selected SHA | 113e91b5fa1f645839284b8c613743c6a7bf6bd8 | bf41eed1459712eed43e5dfe4365c8052c3b3cce |
| Selected tag | v2.13.7 | v2.14.0 |

## anzy-renlab-ai/pronounce

[Previous source](https://github.com/anzy-renlab-ai/pronounce/tree/12b491e7e2a4e940fe657e234df3c062228fdbd5/) · [Current source](https://github.com/anzy-renlab-ai/pronounce/tree/dab330c64836f438adf501de724170288f3c5c68/) · [Upstream code diff](https://github.com/anzy-renlab-ai/pronounce/compare/12b491e7e2a4e940fe657e234df3c062228fdbd5...dab330c64836f438adf501de724170288f3c5c68)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 12b491e7e2a4e940fe657e234df3c062228fdbd5 | dab330c64836f438adf501de724170288f3c5c68 |
| Selected tag | v2.55.0 | v2.56.0 |

## asklokesh/loki-mode

[Previous source](https://github.com/asklokesh/loki-mode/tree/85eaabe66830b9de69010c413050b6faee1558df/) · [Current source](https://github.com/asklokesh/loki-mode/tree/ee215f97e7d8e684509662ed315cfa5bd1bbe77b/) · [Upstream code diff](https://github.com/asklokesh/loki-mode/compare/85eaabe66830b9de69010c413050b6faee1558df...ee215f97e7d8e684509662ed315cfa5bd1bbe77b)

| Changed | Before | After |
| --- | --- | --- |
| Scan error | No action.yml or action.yaml at asklokesh/loki-mode@85eaabe66830b9de69010c413050b6faee1558df | No action.yml or action.yaml at asklokesh/loki-mode@ee215f97e7d8e684509662ed315cfa5bd1bbe77b |
| Selected SHA | 85eaabe66830b9de69010c413050b6faee1558df | ee215f97e7d8e684509662ed315cfa5bd1bbe77b |
| Selected tag | v13.85.3 | v13.85.6 |

## bridgecrewio/checkov-action

[Previous source](https://github.com/bridgecrewio/checkov-action/tree/e6dcf77fb15653b65b78419c571f77580f2471d1/) · [Current source](https://github.com/bridgecrewio/checkov-action/tree/13f0728da4f4b0f911cd01a766dd929ba15d6604/) · [Upstream code diff](https://github.com/bridgecrewio/checkov-action/compare/e6dcf77fb15653b65b78419c571f77580f2471d1...13f0728da4f4b0f911cd01a766dd929ba15d6604)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | e6dcf77fb15653b65b78419c571f77580f2471d1 | 13f0728da4f4b0f911cd01a766dd929ba15d6604 |
| Selected tag | v12.3152.0 | v12.3153.0 |

## localixai/localix-cli

[Previous source](https://github.com/localixai/localix-cli/tree/35af04368564d5793a162cf0a5a11039d019f626/) · [Current source](https://github.com/localixai/localix-cli/tree/af66859e3e5505bde36bf3a8f2938347a10b1b7f/) · [Upstream code diff](https://github.com/localixai/localix-cli/compare/35af04368564d5793a162cf0a5a11039d019f626...af66859e3e5505bde36bf3a8f2938347a10b1b7f)

| Changed | Before | After |
| --- | --- | --- |
| Input: privileges | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;drop: llx and every command it runs lose sudo and the runner&#x27;s groups (docker&#x27;s among them), so none can read the provider&#x27;s key; Linux only, needs passwordless sudo and setpriv. keep: they run as the step does. Default: drop where it can (a hosted Linux runner), else keep.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;drop: llx and every command it runs lose sudo and the runner&#x27;s groups (docker&#x27;s among them), and cannot change what this action&#x27;s last step runs, so none can read the provider&#x27;s key, unless a service of the machine runs things as root for them; Linux only, needs passwordless sudo, setpriv and a mount namespace root can make (a hosted runner has these). A container that denies root the namespace, or a job that runs as root (no unprivileged user to become), cannot drop: asked by name there, drop is refused. The job&#x27;s later steps can still run files a command changed (docs/ci.md, Security, for both). keep: they run as the step does. Default: drop where it can (a hosted Linux runner, not as root), else keep.&quot;, &quot;required&quot;: false} |
| Selected SHA | 35af04368564d5793a162cf0a5a11039d019f626 | af66859e3e5505bde36bf3a8f2938347a10b1b7f |
| Selected tag | v0.14.1 | v0.15.0 |

## Mic92/hestia

[Previous source](https://github.com/Mic92/hestia/tree/dfed9ced335d28978ba74e513939a10db1f71025/) · [Current source](https://github.com/Mic92/hestia/tree/3810628b712e04690a9b526954d6036ed3240410/) · [Upstream code diff](https://github.com/Mic92/hestia/compare/dfed9ced335d28978ba74e513939a10db1f71025...3810628b712e04690a9b526954d6036ed3240410)

| Changed | Before | After |
| --- | --- | --- |
| Input: local-key-names | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Space-separated signing key names of this runner&#x27;s own builds, which \`upstream-cache-filter\` keeps caching when \`upstream-cache-key-names\` is unset. Default: the key names in Nix&#x27;s \`secret-key-files\` that the runner user can read.\\n&quot;, &quot;required&quot;: false} |
| Input: upstream-cache-filter | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Skip paths signed by an upstream cache (cache.nixos.org by default) instead of caching them. Saves GHA cache quota for projects with big nixpkgs closures.\\n&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Skip paths signed by an upstream cache instead of caching them. Saves GHA cache quota for projects with big nixpkgs closures.\\n&quot;, &quot;required&quot;: false} |
| Input: upstream-cache-key-names | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Space-separated signing key names treated as upstream caches by \`upstream-cache-filter\`.\\n&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Space-separated signing key names treated as upstream caches by \`upstream-cache-filter\`. Default: every key not in \`local-key-names\`.\\n&quot;, &quot;required&quot;: false} |
| Selected SHA | dfed9ced335d28978ba74e513939a10db1f71025 | 3810628b712e04690a9b526954d6036ed3240410 |
| Selected tag | v3.1.0 | v3.2.0 |

## plbstl/first-contribution

[Previous source](https://github.com/plbstl/first-contribution/tree/83d01791d731da2511177cd1d0e8834ee87678ab/) · [Current source](https://github.com/plbstl/first-contribution/tree/e656984b005c62932a092cade5663634f185b705/) · [Upstream code diff](https://github.com/plbstl/first-contribution/compare/83d01791d731da2511177cd1d0e8834ee87678ab...e656984b005c62932a092cade5663634f185b705)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 83d01791d731da2511177cd1d0e8834ee87678ab | e656984b005c62932a092cade5663634f185b705 |
| Selected tag | v4.3.4 | v4.4.0 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/228a4e81b335bd78d3eb83e03230a1b5dd31ba7e/) · [Current source](https://github.com/pullfrog/pullfrog/tree/688120843bcb22ed96d190c407c781ca03b6a729/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/228a4e81b335bd78d3eb83e03230a1b5dd31ba7e...688120843bcb22ed96d190c407c781ca03b6a729)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 228a4e81b335bd78d3eb83e03230a1b5dd31ba7e | 688120843bcb22ed96d190c407c781ca03b6a729 |
| Selected tag | v0.1.201 | v0.1.204 |

## softprops/action-gh-release

[Previous source](https://github.com/softprops/action-gh-release/tree/b8fc24e13ab96efed5a0dd7ec0e96411a26065e3/) · [Current source](https://github.com/softprops/action-gh-release/tree/4b16ca36ffa01f3b44351ceb81325d21f48602d5/) · [Upstream code diff](https://github.com/softprops/action-gh-release/compare/b8fc24e13ab96efed5a0dd7ec0e96411a26065e3...4b16ca36ffa01f3b44351ceb81325d21f48602d5)

| Changed | Before | After |
| --- | --- | --- |
| Input: files | {&quot;description&quot;: &quot;Newline-delimited list of path globs for asset files to upload. Overlapping globs upload each matched path once. Asset-only runs do not update release metadata. Escape glob metacharacters when matching literal filenames that contain them. \`~/...\` expands to the runner home directory. On Windows, both \\\\ and / path separators are accepted. GitHub may normalize raw asset filenames that contain special characters; the action restores the asset label when possible, but the final download name remains GitHub-controlled.&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Newline-delimited list of path globs for asset files to upload. Overlapping globs upload each matched path once. Asset-only runs do not update release metadata. Put glob metacharacters in brackets to match them literally, for example \`\[\[\]1\].zip\` for \`\[1\].zip\`. \`~/...\` expands to the runner home directory. On Windows, both \\\\ and / path separators are accepted. GitHub may normalize raw asset filenames that contain special characters; the action restores the asset label when possible, but the final download name remains GitHub-controlled.&quot;, &quot;required&quot;: false} |
| Input: tag\_name | {&quot;description&quot;: &quot;Gives a tag name. Defaults to github.ref\_name. refs/tags/&lt;name&gt; values are normalized to &lt;name&gt;.&quot;, &quot;required&quot;: false} | {&quot;description&quot;: &quot;Tag for the release. Defaults to the tag that triggered the workflow. Required for other triggers, such as a branch push, a schedule or workflow\_dispatch; no git tag has to exist first. refs/tags/&lt;name&gt; values are normalized to &lt;name&gt;.&quot;, &quot;required&quot;: false} |
| Input: token | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Authorized GitHub token or PAT. Defaults to github.token when omitted. A non-empty explicit token overrides GITHUB\_TOKEN. Passing an empty string treats the token as unset.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;${{ github.token }}&quot;, &quot;description&quot;: &quot;Authorized GitHub token or PAT. Defaults to github.token when omitted, so a GITHUB\_TOKEN environment variable is ignored unless this input is an empty string. Pass a PAT through this input.&quot;, &quot;required&quot;: false} |
| Selected SHA | b8fc24e13ab96efed5a0dd7ec0e96411a26065e3 | 4b16ca36ffa01f3b44351ceb81325d21f48602d5 |
| Selected tag | v3.1.0 | v3.1.1 |

## Added: taiki-e/create-gh-release-action

[Source](https://github.com/taiki-e/create-gh-release-action) — GitHub Action for creating GitHub Releases based on changelog

New entries still require observed stability and fresh scan evidence before usage.

## taiki-e/install-action

[Previous source](https://github.com/taiki-e/install-action/tree/4fead11d320dd82fe0017341561c0da863a5896b/) · [Current source](https://github.com/taiki-e/install-action/tree/f3a5dec8ce3745cc672898b7480dc5425573cb87/) · [Upstream code diff](https://github.com/taiki-e/install-action/compare/4fead11d320dd82fe0017341561c0da863a5896b...f3a5dec8ce3745cc672898b7480dc5425573cb87)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 4fead11d320dd82fe0017341561c0da863a5896b | f3a5dec8ce3745cc672898b7480dc5425573cb87 |
| Selected tag | v2.91.7 | v2.91.8 |

## WyriHaximus/github-action-next-semvers

[Previous source](https://github.com/WyriHaximus/github-action-next-semvers/tree/18aa9ed4152808ab99b88d71f5481e41f8d89930/) · [Current source](https://github.com/WyriHaximus/github-action-next-semvers/tree/36518e69ea96461a3986f5be689d384b41ff0144/) · [Upstream code diff](https://github.com/WyriHaximus/github-action-next-semvers/compare/18aa9ed4152808ab99b88d71f5481e41f8d89930...36518e69ea96461a3986f5be689d384b41ff0144)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;description&quot;: &quot;A SemVer version&quot;, &quot;required&quot;: true} | {&quot;description&quot;: &quot;A SemVer version, or a monorepo tag like component/v1.2.3&quot;, &quot;required&quot;: true} |
| Outputs | \[&quot;major&quot;, &quot;minor&quot;, &quot;patch&quot;, &quot;v\_major&quot;, &quot;v\_minor&quot;, &quot;v\_patch&quot;\] | \[&quot;major&quot;, &quot;minor&quot;, &quot;patch&quot;, &quot;prefix&quot;, &quot;v\_major&quot;, &quot;v\_minor&quot;, &quot;v\_patch&quot;\] |
| Selected SHA | 18aa9ed4152808ab99b88d71f5481e41f8d89930 | 36518e69ea96461a3986f5be689d384b41ff0144 |
| Selected tag | v1.2.1 | v1.3.0 |
