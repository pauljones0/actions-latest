# Latest catalog changes

20 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## Added: alokemajumder/Shai-Hulud-2.0-Detector

[Source](https://github.com/alokemajumder/Shai-Hulud-2.0-Detector) — Detect Shai-Hulud npm supply chain attacks (2.0 + ChainDrop) - 1,240+ packages, SHA256 hashing, IDE persistence &amp; backdoor detection

New entries still require observed stability and fresh scan evidence before usage.

## asklokesh/loki-mode

[Previous source](https://github.com/asklokesh/loki-mode/tree/11974982bc1c176cae983f80994ac3a8f7ab2b66/) · [Current source](https://github.com/asklokesh/loki-mode/tree/7d75d10c6e27a7e2193ad4c9a121a1ddfe5640ef/) · [Upstream code diff](https://github.com/asklokesh/loki-mode/compare/11974982bc1c176cae983f80994ac3a8f7ab2b66...7d75d10c6e27a7e2193ad4c9a121a1ddfe5640ef)

| Changed | Before | After |
| --- | --- | --- |
| Scan error | No action.yml or action.yaml at asklokesh/loki-mode@11974982bc1c176cae983f80994ac3a8f7ab2b66 | No action.yml or action.yaml at asklokesh/loki-mode@7d75d10c6e27a7e2193ad4c9a121a1ddfe5640ef |
| Selected SHA | 11974982bc1c176cae983f80994ac3a8f7ab2b66 | 7d75d10c6e27a7e2193ad4c9a121a1ddfe5640ef |
| Selected tag | v11.216.1 | v11.243.0 |

## aws-actions/amazon-ecr-login

[Previous source](https://github.com/aws-actions/amazon-ecr-login/tree/7290e214a610b32bc0eef81748948b6d466a8783/) · [Current source](https://github.com/aws-actions/amazon-ecr-login/tree/4e2d8e39d7a39068ab482ed3757ebcfbe06f5e47/) · [Upstream code diff](https://github.com/aws-actions/amazon-ecr-login/compare/7290e214a610b32bc0eef81748948b6d466a8783...4e2d8e39d7a39068ab482ed3757ebcfbe06f5e47)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 7290e214a610b32bc0eef81748948b6d466a8783 | 4e2d8e39d7a39068ab482ed3757ebcfbe06f5e47 |
| Selected tag | v2.2.0 | v2.2.1 |

## aws-actions/aws-secretsmanager-get-secrets

[Previous source](https://github.com/aws-actions/aws-secretsmanager-get-secrets/tree/e952bd7125c27e5be0060e50955b90a7e5addd99/) · [Current source](https://github.com/aws-actions/aws-secretsmanager-get-secrets/tree/bead814eeb03652a37ff9666716466c9148f14c5/) · [Upstream code diff](https://github.com/aws-actions/aws-secretsmanager-get-secrets/compare/e952bd7125c27e5be0060e50955b90a7e5addd99...bead814eeb03652a37ff9666716466c9148f14c5)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | e952bd7125c27e5be0060e50955b90a7e5addd99 | bead814eeb03652a37ff9666716466c9148f14c5 |
| Selected tag | v4.0.0 | v4.0.1 |

## cpp-linter/cpp-linter-action

[Previous source](https://github.com/cpp-linter/cpp-linter-action) · [Current source](https://github.com/cpp-linter/cpp-linter-action/tree/f00129419240baeb5d34e89d087f5f013514b309/)

| Changed | Before | After |
| --- | --- | --- |
| Input: auto-fix | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Set this option to \`true\` to apply clang-format fixes (\`clang-format -i\`)\\nand commit them to the branch. Fixes respect\\n\[\`lines-changed-only\`\](#lines-changed-only): Only the changed lines are\\nreformatted accordingly.\\n\\nOn \`pull\_request\` events the action checks out the pull request&#x27;s head\\ncommit before linting: the default checkout is the merge commit, and a fix\\ncommitted on it would carry that merge into the branch. Pull requests from\\nforks are skipped.\\n\\nOn other events the fix is committed only when the checked out commit is\\nthe one that triggered the workflow (\`GITHUB\_SHA\`). If the workflow checked\\nout another commit, for example a pull request&#x27;s head on an\\n\`issue\_comment\` event, auto-fix is skipped with a warning.\\n\\nThis option has no effect on clang-tidy issues.\\n&quot;, &quot;required&quot;: false} |
| Input: auto-fix-commit-msg | null | {&quot;default&quot;: &quot;style: apply clang-format fixes&quot;, &quot;description&quot;: &quot;Custom commit message for the auto-fix commit.\\nOnly used when \`\`auto-fix\`\` is \`\`true\`\`.\\n&quot;, &quot;required&quot;: false} |
| Input: auto-fix-git-email | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Git email for the auto-fix commit.\\nDefaults to the value of \`\`$GITHUB\_ACTOR\_ID+$GITHUB\_ACTOR@users.noreply.github.com\`\`.\\nOnly used when \`\`auto-fix\`\` is \`\`true\`\`.&quot;, &quot;required&quot;: false} |
| Input: auto-fix-git-user | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Git username for the auto-fix commit.\\nDefaults to the value of \`\`$GITHUB\_ACTOR\`\`.\\nOnly used when \`\`auto-fix\`\` is \`\`true\`\`.&quot;, &quot;required&quot;: false} |
| Input: cache-enable | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Controls the caching of cpp-linter dependencies.\\nThe installed \`clang-format\` and \`clang-tidy\` tools are not cached.\\n\\nBy default, this is enabled.\\nAny cached assets are kept within the path to this action&#x27;s source\\n(not in the runner&#x27;s workspace or temp directory).&quot;, &quot;required&quot;: false} |
| Input: database | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;The directory containing compilation database (like compile\_commands.json) file.\\n\\n\*\*As of v2.24\*\*, a relative path is relative to the runner&#x27;s \`GITHUB\_WORKSPACE\`,\\nnot to the \[\`repo-root\`\](#repo-root).\\n&quot;, &quot;required&quot;: false} |
| Input: extensions | null | {&quot;default&quot;: &quot;c,h,C,H,cpp,hpp,cc,hh,c++,h++,cxx,hxx&quot;, &quot;description&quot;: &quot;The file extensions to run the action against. This is a comma-separated string.&quot;, &quot;required&quot;: false} |
| Input: extra-args | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;A string of extra arguments passed to clang-tidy for use as compiler arguments.\\nMultiple arguments are separated by spaces so the argument name and value should\\nuse an \`=\` sign instead of a space.\\n\\n!!! example\\n\\n    \`\`\` yaml\\n    extra-args: &#x27;-std=c++17 -Wall&#x27;\\n    \`\`\`\\n    This will be passed to clang-tidy as multiple \`--extra-arg\` options:\\n    \`\`\`\\n    clang-tidy --extra-arg=-std=c++17 --extra-arg=-Wall\\n    \`\`\`\\n&quot;, &quot;required&quot;: false} |
| Input: file-annotations | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Set this option to false to disable the use of file annotations as feedback.\\n&quot;, &quot;required&quot;: false} |
| Input: files-changed-only | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Set this option to false to analyze any source files in the repo.\\nThis is automatically enabled if \[\`lines-changed-only\`\](#lines-changed-only) is enabled.\\n\\n!!! info \\&quot;Important\\&quot;\\n    This feature requires special permissions to perform successfully.\\n    See our \[documented permissions\](permissions.md)\\n&quot;, &quot;required&quot;: false} |
| Input: format-review | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Set this option to \`true\` to enable Pull Request reviews from clang-format.\\n\\n!!! info \\&quot;Important\\&quot;\\n    This feature requires special permissions to perform successfully.\\n    See our \[documented permissions\](permissions.md).\\n\\n    See also \[the PR review feature caveats\](pr-review-caveats.md).\\n\\n&gt; \[!NOTE\]\\n&gt; The \[\`no-lgtm\`\](#no-lgtm) option is applicable to Pull Request reviews.\\n&quot;, &quot;required&quot;: false} |
| Input: ignore | null | {&quot;default&quot;: &quot;.github&quot;, &quot;description&quot;: &quot;Set this option with string of path(s) to ignore.\\n\\n- In the case of multiple paths, you can use a pipe character (\`\|\`)\\n  to separate the multiple paths. Multiple lines are forbidden as an input to this option;\\n  it must be a single string.\\n- This can also have files, but the file&#x27;s relative path has to be specified\\n  as well.\\n- There is no need to use \`./\` for each entry; a blank string (\`&#x27;&#x27;\`) represents\\n  the \[\`repo-root\`\](#repo-root) path.\\n- Submodules are automatically ignored. Hidden directories (beginning with a \`.\`) are also ignored\\n  automatically.\\n- Prefix a path with a bang (\`!\`) to make it explicitly \_not\_ ignored. The order of\\n  multiple paths does \_not\_ take precedence. The \`!\` prefix can be applied to\\n  a submodule&#x27;s path (if desired) but not hidden directories.\\n- \*\*As of v2.12\*\*, glob patterns are supported here.\\n  All asterisk characters (\`\*\`) were previously literal.\\n- \*\*As of v2.24\*\*, a path only matches relative to the \[\`repo-root\`\](#repo-root).\\n  For example, \`build\` ignores \`build/\` but not \`src/build/\`.\\n  Use \`\*\*/\` to ignore a folder at any depth.\\n\\n!!! example\\n\\n    \`\`\` yaml\\n    # ignore every folder named build, and the .github folder\\n    ignore: &#x27;\*\*/build\|.github&#x27;\\n    \`\`\`\\n&quot;, &quot;required&quot;: false} |
| Input: ignore-format | null | {&quot;default&quot;: &quot;.github&quot;, &quot;description&quot;: &quot;Use this option to allow clang-format to ignore certain paths/files.\\nSee \[\`ignore\`\](#ignore) for more details on possible values.&quot;, &quot;required&quot;: false} |
| Input: ignore-tidy | null | {&quot;default&quot;: &quot;.github&quot;, &quot;description&quot;: &quot;Use this option to allow clang-tidy to ignore certain paths/files.\\nSee \[\`ignore\`\](#ignore) for more details on possible values.&quot;, &quot;required&quot;: false} |
| Input: jobs | null | {&quot;default&quot;: &quot;0&quot;, &quot;description&quot;: &quot;The number of jobs to run in parallel.\\nIf less than or equal to 0, the number of jobs is set to\\nuse the number of all available CPU cores.\\n&quot;, &quot;required&quot;: false} |
| Input: lines-changed-only | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;This controls what part of the files are analyzed. The following values are accepted:\\n\\n- \`false\`: All lines in a file are analyzed.\\n- \`true\`: Only lines in the diff that contain additions are analyzed.\\n- \`diff\`: All lines in the diff are analyzed (including unchanged lines but not subtractions).\\n\\n!!! info \\&quot;Important\\&quot;\\n    This feature requires special permissions to perform successfully.\\n    See our \[documented permissions\](permissions.md)\\n&quot;, &quot;required&quot;: false} |
| Input: no-lgtm | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Set this option to true or false to enable or disable the use of a\\nthread comment or pull request review that basically says &#x27;Looks Good To Me&#x27; (when all checks pass).\\nThe default value, \`true\` means no LGTM comment posted.\\n\\nSee \[\`thread-comments\`\](#thread-comments), \[\`tidy-review\`\](#tidy-review),\\nand \[\`format-review\`\](#format-review) options for further details.\\n&quot;, &quot;required&quot;: false} |
| Input: passive-reviews | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Set this option to \`true\` to prevent Pull Request reviews from approving or requesting changes.\\n&quot;, &quot;required&quot;: false} |
| Input: repo-root | null | {&quot;default&quot;: &quot;.&quot;, &quot;description&quot;: &quot;The relative path to the repository root directory. This path is relative to the path designated as the runner&#x27;s \`GITHUB\_WORKSPACE\` environment variable.\\n&quot;, &quot;required&quot;: false} |
| Input: step-summary | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Set this option to true to append content as part of workflow&#x27;s job summary.\\n\\nSee implementation details in GitHub&#x27;s documentation about\\n\[Adding a job summary\](https://docs.github.com/en/actions/using-workflows/workflow-commands-for-github-actions#adding-a-job-summary).\\nThis option is independent of the \[\`thread-comments\`\](#thread-comments) option,\\nrather this option uses the same content that the\\n\[\`thread-comments\`\](#thread-comments) option would use.\\n\\n&gt; \[!NOTE\]\\n&gt; The \[\`no-lgtm\`\](#no-lgtm) option is \_not\_ applied to step summaries.\\n&quot;, &quot;required&quot;: false} |
| Input: style | null | {&quot;default&quot;: &quot;llvm&quot;, &quot;description&quot;: &quot;The style rules to use.\\n\\n- Set this to \`file\` to have clang-format use the closest relative .clang-format file.\\n- Set this to a blank string (\`&#x27;&#x27;\`) to disable the use of clang-format entirely.\\n- Any code style supported by the specified version of clang-format.\\n&quot;, &quot;required&quot;: false} |
| Input: summary-output-file | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Supply a path to which the step summary will be written.\\nLeave empty to not write summary to a file.\\n\\n&gt; \[!NOTE\]\\n&gt; Any relative path shall be relative to the \[\`repo-root\`\](#repo-root) path.&quot;, &quot;required&quot;: false} |
| Input: thread-comments | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;This controls the behavior of posted thread comments as feedback. The following options are supported:\\n\\n- \`true\`: enable the use of thread comments. This will always delete an outdated thread comment and post a new comment (triggering a notification for every comment).\\n- \`update\`: update an existing thread comment if one already exists. This option does not trigger a new notification for every thread comment update.\\n- \`false\`: disable the use of thread comments.\\n\\n!!! info \\&quot;Important\\&quot;\\n    This feature requires special permissions to perform successfully.\\n    See our \[documented permissions\](permissions.md)\\n&quot;, &quot;required&quot;: false} |
| Input: tidy-checks | null | {&quot;default&quot;: &quot;boost-\*,bugprone-\*,performance-\*,readability-\*,portability-\*,modernize-\*,clang-analyzer-\*,cppcoreguidelines-\*&quot;, &quot;description&quot;: &quot;Comma-separated list of globs with optional \`-\` prefix.\\nGlobs are processed in order of appearance in the list.\\nGlobs without \`-\` prefix add checks with matching names to the set,\\nglobs with the \`-\` prefix remove checks with matching names from the set of enabled checks.\\nThis option&#x27;s value is appended to the value of the &#x27;Checks&#x27; option in a .clang-tidy file (if any).\\n\\n- It is possible to disable clang-tidy entirely by setting this option to \`&#x27;-\*&#x27;\`.\\n- It is also possible to rely solely on a .clang-tidy config file by specifying this option as a blank string (\`&#x27;&#x27;\`).\\n&quot;, &quot;required&quot;: false} |
| Input: tidy-review | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Set this option to \`true\` to enable Pull Request reviews from clang-tidy.\\n\\n!!! info \\&quot;Important\\&quot;\\n    This feature requires special permissions to perform successfully.\\n    See our \[documented permissions\](permissions.md).\\n\\n    See also \[the PR review feature caveats\](pr-review-caveats.md).\\n\\n&gt; \[!NOTE\]\\n&gt; The \[\`no-lgtm\`\](#no-lgtm) option is applicable to Pull Request reviews.\\n&quot;, &quot;required&quot;: false} |
| Input: verbosity | null | {&quot;default&quot;: &quot;info&quot;, &quot;description&quot;: &quot;This controls the action&#x27;s verbosity in the workflow&#x27;s logs.\\nSupported options are \`info\` or \`debug\`.\\nThis option does not affect the verbosity of resulting thread comments or file annotations.\\n\\nThe verbosity can also be engaged by enabling debug logs when\\n\[re-running jobs or workflows\](https://docs.github.com/en/actions/managing-workflow-runs/re-running-workflows-and-jobs).\\n&quot;, &quot;required&quot;: false} |
| Input: version | null | {&quot;default&quot;: &quot;21&quot;, &quot;description&quot;: &quot;The desired version of the \[clang-tools\](https://github.com/cpp-linter/clang-tools-pip) to use.\\nAccepted options are strings which can be 23, 22, 21, 20, 19, 18, 17, 16, 15, 14, 13 or 12.\\n\\n- Set this option to a blank string (\`&#x27;&#x27;\`) to use the platform&#x27;s default installed version.\\n- This value can also be a path to where the clang tools are installed (if using a custom install location).\\n&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;checks-failed&quot;, &quot;clang-format-checks-failed&quot;, &quot;clang-tidy-checks-failed&quot;\] |
| Runtime | null | composite |
| Security | unknown | clean |
| Selected SHA | null | f00129419240baeb5d34e89d087f5f013514b309 |
| Selected tag | null | v2.24.2 |

## DeterminateSystems/determinate-nix-action

[Previous source](https://github.com/DeterminateSystems/determinate-nix-action/tree/d807decd753207f0fad037e6bef17ded35c92b04/) · [Current source](https://github.com/DeterminateSystems/determinate-nix-action/tree/cd3e3d6d91e9e7ba9b416a3ad5e5ea1fbc2c072f/) · [Upstream code diff](https://github.com/DeterminateSystems/determinate-nix-action/compare/d807decd753207f0fad037e6bef17ded35c92b04...cd3e3d6d91e9e7ba9b416a3ad5e5ea1fbc2c072f)

| Changed | Before | After |
| --- | --- | --- |
| Input: source-tag | {&quot;default&quot;: &quot;v3.24.5&quot;, &quot;description&quot;: &quot;The tag of \`nix-installer\` to use (conflicts with \`source-revision\`, \`source-branch\`, \`source-pr\`)&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;v3.25.0&quot;, &quot;description&quot;: &quot;The tag of \`nix-installer\` to use (conflicts with \`source-revision\`, \`source-branch\`, \`source-pr\`)&quot;, &quot;required&quot;: false} |
| Selected SHA | d807decd753207f0fad037e6bef17ded35c92b04 | cd3e3d6d91e9e7ba9b416a3ad5e5ea1fbc2c072f |
| Selected tag | v3.24.5 | v3.25.0 |

## duriantaco/skylos

[Previous source](https://github.com/duriantaco/skylos/tree/bff3152d0638f153d2931d727d80a719bdefd611/) · [Current source](https://github.com/duriantaco/skylos/tree/448e521504af333b544cd44241b93599745ef027/) · [Upstream code diff](https://github.com/duriantaco/skylos/compare/bff3152d0638f153d2931d727d80a719bdefd611...448e521504af333b544cd44241b93599745ef027)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | bff3152d0638f153d2931d727d80a719bdefd611 | 448e521504af333b544cd44241b93599745ef027 |
| Selected tag | v5.11.0 | v5.12.0 |

## fabasoad/nsfw-detection-action

[Previous source](https://github.com/fabasoad/nsfw-detection-action/tree/d0be35aab488b7ca0d38d4e9eaee75ed3425a143/) · [Current source](https://github.com/fabasoad/nsfw-detection-action/tree/1f16b724f1006136120a1dcb322fe9aa04ce8673/) · [Upstream code diff](https://github.com/fabasoad/nsfw-detection-action/compare/d0be35aab488b7ca0d38d4e9eaee75ed3425a143...1f16b724f1006136120a1dcb322fe9aa04ce8673)

| Changed | Before | After |
| --- | --- | --- |
| Input: extensions | {&quot;default&quot;: &quot;jpeg,jpg,png,gif,webp,tiff,bmp&quot;, &quot;description&quot;: &quot;Comma-separated list of file extensions for NSFW detection.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;jpeg,jpg,png,gif,webp,tiff,bmp&quot;, &quot;description&quot;: &quot;Comma-separated list of file extensions for NSFW detection.\\nNote that some providers support only a subset of them:\\nAPI4AI supports jpeg, jpg and png; Hive, Imagga and OpenAI\\nsupport jpeg, jpg, png, gif and webp.\\n&quot;, &quot;required&quot;: false} |
| Selected SHA | d0be35aab488b7ca0d38d4e9eaee75ed3425a143 | 1f16b724f1006136120a1dcb322fe9aa04ce8673 |
| Selected tag | v3.1.0 | v3.2.0 |

## fabasoad/translation-action

[Previous source](https://github.com/fabasoad/translation-action/tree/e93c7566c42d8462a950c8c23cd4f56839db6e97/) · [Current source](https://github.com/fabasoad/translation-action/tree/bcea122459bdc532bef51cac9bbb321b6d727404/) · [Upstream code diff](https://github.com/fabasoad/translation-action/compare/e93c7566c42d8462a950c8c23cd4f56839db6e97...bcea122459bdc532bef51cac9bbb321b6d727404)

| Changed | Before | After |
| --- | --- | --- |
| Input: api-additional-parameter | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Additional parameter for the API. eg the region for Microsoft: canadacentral.\\n&quot;, &quot;required&quot;: false} |
| Input: api-key | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;API key that should be used for chosen provider.&quot;, &quot;required&quot;: false} |
| Input: api\_additional\_parameter | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Additional parameter for the API. eg the region for Microsoft: canadacentral.\\n&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;deprecationMessage&quot;: &quot;api\_additional\_parameter is deprecated, use api-additional-parameter\\ninstead. It will be removed in the next major version.\\n&quot;, &quot;description&quot;: &quot;Deprecated alias of api-additional-parameter. Use\\napi-additional-parameter instead.\\n&quot;, &quot;required&quot;: false} |
| Input: api\_key | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;API key that should be used for chosen provider.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;&quot;, &quot;deprecationMessage&quot;: &quot;api\_key is deprecated, use api-key instead. It will be removed in the\\nnext major version.\\n&quot;, &quot;description&quot;: &quot;Deprecated alias of api-key. Use api-key instead.&quot;, &quot;required&quot;: false} |
| Input: lang | {&quot;description&quot;: &quot;The translation direction. Should be one of the option proposed by chosen\\nprovider.\\n&quot;, &quot;required&quot;: true} | {&quot;description&quot;: &quot;The translation direction in the format expected by the chosen provider:\\n\\&quot;&lt;source&gt;-&lt;target&gt;\\&quot; (e.g. \\&quot;en-uk\\&quot;) for aws, deepl, libretranslate and\\nlinguatools; \\&quot;&lt;source&gt;\|&lt;target&gt;\\&quot; (e.g. \\&quot;en\|zh-CN\\&quot;) for google and\\nmymemory; a single target language (e.g. \\&quot;uk\\&quot; for microsoft, \\&quot;klingon\\&quot;\\nfor funtranslations). See README for the values supported by each\\nprovider.\\n&quot;, &quot;required&quot;: true} |
| Input: provider | {&quot;description&quot;: &quot;Provider identifier.&quot;, &quot;required&quot;: true} | {&quot;description&quot;: &quot;Provider identifier. One of: aws, deepl, google, funtranslations,\\nlibretranslate, linguatools, microsoft, mymemory.\\n&quot;, &quot;required&quot;: true} |
| Selected SHA | e93c7566c42d8462a950c8c23cd4f56839db6e97 | bcea122459bdc532bef51cac9bbb321b6d727404 |
| Selected tag | v4.2.9 | v4.3.0 |

## fabasoad/twilio-voice-call-action

[Previous source](https://github.com/fabasoad/twilio-voice-call-action/tree/25ea4677650dc27ca1f0abde352f6c3391dd7f83/) · [Current source](https://github.com/fabasoad/twilio-voice-call-action/tree/57394ad6b2bcb3d1f0291a37d2c5b131ad61fa34/) · [Upstream code diff](https://github.com/fabasoad/twilio-voice-call-action/compare/25ea4677650dc27ca1f0abde352f6c3391dd7f83...57394ad6b2bcb3d1f0291a37d2c5b131ad61fa34)

| Changed | Before | After |
| --- | --- | --- |
| Input: twilio-log-level | {&quot;default&quot;: &quot;debug&quot;, &quot;description&quot;: &quot;Twilio log level.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;info&quot;, &quot;description&quot;: &quot;Twilio log level. Use \\&quot;debug\\&quot; only for troubleshooting, as it may expose call metadata in logs.&quot;, &quot;required&quot;: false} |
| Outputs | \[\] | \[&quot;call-sid&quot;, &quot;call-status&quot;\] |
| Selected SHA | 25ea4677650dc27ca1f0abde352f6c3391dd7f83 | 57394ad6b2bcb3d1f0291a37d2c5b131ad61fa34 |
| Selected tag | v3.0.8 | v3.1.0 |

## gradle/actions

[Previous source](https://github.com/gradle/actions/tree/8da46b539cd8fe6ab27ca75128919a18d757604c/) · [Current source](https://github.com/gradle/actions/tree/e8fca55a592a1b6a1217db26eec54c8faaf5aceb/) · [Upstream code diff](https://github.com/gradle/actions/compare/8da46b539cd8fe6ab27ca75128919a18d757604c...e8fca55a592a1b6a1217db26eec54c8faaf5aceb)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 8da46b539cd8fe6ab27ca75128919a18d757604c | e8fca55a592a1b6a1217db26eec54c8faaf5aceb |
| Selected tag | v6.4.1 | v6.5.0 |

## hooosberg/SOP.md

[Previous source](https://github.com/hooosberg/SOP.md/tree/a51473dbf9ef425757cd6a6e2000c7883fb0de06/) · [Current source](https://github.com/hooosberg/SOP.md/tree/3b854741c64e67c073f43b7b1f968ada1acd645d/) · [Upstream code diff](https://github.com/hooosberg/SOP.md/compare/a51473dbf9ef425757cd6a6e2000c7883fb0de06...3b854741c64e67c073f43b7b1f968ada1acd645d)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | a51473dbf9ef425757cd6a6e2000c7883fb0de06 | 3b854741c64e67c073f43b7b1f968ada1acd645d |
| Selected tag | v0.3.10 | v0.3.11 |

## linear/linear-release-action

[Previous source](https://github.com/linear/linear-release-action/tree/7c338db3f9f3930c39ad7931e80ff25d4271ba92/) · [Current source](https://github.com/linear/linear-release-action/tree/48a14a588ae0eb6ac3703d3fce6ef25abb1ca48d/) · [Upstream code diff](https://github.com/linear/linear-release-action/compare/7c338db3f9f3930c39ad7931e80ff25d4271ba92...48a14a588ae0eb6ac3703d3fce6ef25abb1ca48d)

| Changed | Before | After |
| --- | --- | --- |
| Input: cli\_version | {&quot;default&quot;: &quot;v0.18.2&quot;, &quot;description&quot;: &quot;Linear Release CLI version to install (e.g., \\&quot;v0.18.2\\&quot;). Set to \\&quot;latest\\&quot; to always use the newest CLI.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;v0.18.3&quot;, &quot;description&quot;: &quot;Linear Release CLI version to install (e.g., \\&quot;v0.18.3\\&quot;). Set to \\&quot;latest\\&quot; to always use the newest CLI.&quot;, &quot;required&quot;: false} |
| Selected SHA | 7c338db3f9f3930c39ad7931e80ff25d4271ba92 | 48a14a588ae0eb6ac3703d3fce6ef25abb1ca48d |
| Selected tag | v0.18.4 | v0.18.5 |

## mablhq/github-run-tests-action

[Previous source](https://github.com/mablhq/github-run-tests-action) · [Current source](https://github.com/mablhq/github-run-tests-action/tree/e46db148f0124be267acff561cd4d9303375852a/)

| Changed | Before | After |
| --- | --- | --- |
| Input: api-url | null | {&quot;description&quot;: &quot;^ &#x27;The base URL to run API TESTS against. If provided, this will override the default API URL associated with the environment in mabl&#x27;&quot;, &quot;required&quot;: false} |
| Input: app-url | null | {&quot;description&quot;: &quot;^ &#x27;The base URL to run WEB BROWSER TESTS against. If provided, this will override the default web browser URL associated with the environment in mabl (note, this replaces \`uri\`, and will override the value in \`uri\` if both are provided)&#x27;&quot;, &quot;required&quot;: false} |
| Input: application-id | null | {&quot;description&quot;: &quot;^ &#x27;Mabl id for the deployed application.  You can get the id using the curl builder at https://app.mabl.com/workspaces/-/settings/apis. Either this or environment-id must be provided&#x27;&quot;, &quot;required&quot;: false} |
| Input: await-completion | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Set to false to trigger tests without waiting for results. Only the mabl-deployment-id output will be set.&quot;, &quot;required&quot;: false} |
| Input: browser-types | null | {&quot;description&quot;: &quot;^ &#x27;Override browser types to test.  If not provided, mabl will test the browsers configured on the triggered test plans (comma or new line delimited).&#x27;&quot;, &quot;required&quot;: false} |
| Input: continue-on-failure | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;^ &#x27;Set to true to continue the build even if there are test failures&#x27;&quot;, &quot;required&quot;: false} |
| Input: environment-id | null | {&quot;description&quot;: &quot;^ &#x27;Mabl id for the deployed environment. You can get the id using the curl builder at https://app.mabl.com/workspaces/-/settings/apis.  Either this or application-id must be provided&#x27;&quot;, &quot;required&quot;: false} |
| Input: event-time | null | {&quot;description&quot;: &quot;Event time the deployment occurred.  Defaults to now.&quot;, &quot;required&quot;: false} |
| Input: http-headers | null | {&quot;description&quot;: &quot;^ &#x27;Headers to add to all requests e.g. \\&quot;My-Header:the-value\\&quot; (comma or new line delimited).&#x27;&quot;, &quot;required&quot;: false} |
| Input: mabl-branch | null | {&quot;description&quot;: &quot;^ &#x27;Run tests on the mabl branch of tests with this name. Defaults to \\&quot;master\\&quot;.&#x27;&quot;, &quot;required&quot;: false} |
| Input: plan-labels | null | {&quot;description&quot;: &quot;^ &#x27;Include all plans with ANY of the supplied labels (comma or new line delimited).&#x27;&quot;, &quot;required&quot;: false} |
| Input: rebaseline-images | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;^ &#x27;Set to true to reset the visual baseline to the current deployment&#x27;&quot;, &quot;required&quot;: false} |
| Input: set-static-baseline | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;^ &#x27;Set to true to use the current deployment as an exact static baseline.  If this is set, mabl will not model dynamic areas and will use the current deployment as a pixel-exact visual baseline.&#x27;&quot;, &quot;required&quot;: false} |
| Input: uri | null | {&quot;deprecationMessage&quot;: &quot;use &#x27;app-url&#x27; instead&quot;, &quot;description&quot;: &quot;^ &#x27;The base uri to test browser based tests against. If provided, this will override the default uri associated with the environment in mabl&#x27;&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;mabl-deployment-id&quot;, &quot;plans\_failed&quot;, &quot;plans\_passed&quot;, &quot;plans\_run&quot;, &quot;tests\_failed&quot;, &quot;tests\_passed&quot;, &quot;tests\_run&quot;\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | e46db148f0124be267acff561cd4d9303375852a |
| Selected tag | null | v1.16 |

## openai/fence

[Previous source](https://github.com/openai/fence/tree/d1c866e8c3b6f05c26f76ba84d8a2e402d61ba81/) · [Current source](https://github.com/openai/fence/tree/6782d29c6b53c857e5a19ac0cc890169c4513bdf/) · [Upstream code diff](https://github.com/openai/fence/compare/d1c866e8c3b6f05c26f76ba84d8a2e402d61ba81...6782d29c6b53c857e5a19ac0cc890169c4513bdf)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | d1c866e8c3b6f05c26f76ba84d8a2e402d61ba81 | 6782d29c6b53c857e5a19ac0cc890169c4513bdf |
| Selected tag | v0.14.3 | v0.15.0 |

## openqodex/openqodex

[Previous source](https://github.com/openqodex/openqodex/tree/87fe8f8df7862da80951315b53fec42d3b214078/) · [Current source](https://github.com/openqodex/openqodex/tree/beec7519c2cc1c03bcb10d1657a06e98c3dff3f8/) · [Upstream code diff](https://github.com/openqodex/openqodex/compare/87fe8f8df7862da80951315b53fec42d3b214078...beec7519c2cc1c03bcb10d1657a06e98c3dff3f8)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;default&quot;: &quot;0.29.2&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;0.29.3&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} |
| Selected SHA | 87fe8f8df7862da80951315b53fec42d3b214078 | beec7519c2cc1c03bcb10d1657a06e98c3dff3f8 |
| Selected tag | v0.29.2 | v0.29.3 |

## peter-evans/create-issue-from-file

[Previous source](https://github.com/peter-evans/create-issue-from-file/tree/fca9117c27cdc29c6c4db3b86c48e4115a786710/) · [Current source](https://github.com/peter-evans/create-issue-from-file/tree/317443de07254248210a7c9e4ecd6633ed4822fa/) · [Upstream code diff](https://github.com/peter-evans/create-issue-from-file/compare/fca9117c27cdc29c6c4db3b86c48e4115a786710...317443de07254248210a7c9e4ecd6633ed4822fa)

| Changed | Before | After |
| --- | --- | --- |
| Input: type | null | {&quot;description&quot;: &quot;The name of the issue type to set on the issue. Requires push access. When updating, omitting this leaves the existing type unchanged.&quot;} |
| Selected SHA | fca9117c27cdc29c6c4db3b86c48e4115a786710 | 317443de07254248210a7c9e4ecd6633ed4822fa |
| Selected tag | v6.0.0 | v6.1.0 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/a10f21b2690e5d395ce5ca734ea3906dba1f0c55/) · [Current source](https://github.com/pullfrog/pullfrog/tree/db7757e033ccb314214c62e07d5edf1ab7b89fb9/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/a10f21b2690e5d395ce5ca734ea3906dba1f0c55...db7757e033ccb314214c62e07d5edf1ab7b89fb9)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | a10f21b2690e5d395ce5ca734ea3906dba1f0c55 | db7757e033ccb314214c62e07d5edf1ab7b89fb9 |
| Selected tag | v0.1.174 | v0.1.176 |

## taiki-e/install-action

[Previous source](https://github.com/taiki-e/install-action/tree/b1bff72f9b577aab3eca17ec2d85fb5926c2c457/) · [Current source](https://github.com/taiki-e/install-action/tree/6b1983e84476c97f6b18dcdbcd440e2c7b9cb579/) · [Upstream code diff](https://github.com/taiki-e/install-action/compare/b1bff72f9b577aab3eca17ec2d85fb5926c2c457...6b1983e84476c97f6b18dcdbcd440e2c7b9cb579)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | b1bff72f9b577aab3eca17ec2d85fb5926c2c457 | 6b1983e84476c97f6b18dcdbcd440e2c7b9cb579 |
| Selected tag | v2.90.19 | v2.91.0 |

## UiPath/coder\_eval

[Previous source](https://github.com/UiPath/coder_eval/tree/1255c46eec3b41f038fd82a8efc21cec9b8d67fc/) · [Current source](https://github.com/UiPath/coder_eval/tree/4e7363a3cf2f4d9b40a2813d1af4891371f74e63/) · [Upstream code diff](https://github.com/UiPath/coder_eval/compare/1255c46eec3b41f038fd82a8efc21cec9b8d67fc...4e7363a3cf2f4d9b40a2813d1af4891371f74e63)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;default&quot;: &quot;0.12.19&quot;, &quot;description&quot;: &quot;coder-eval version to install from PyPI, or \\&quot;local\\&quot; to install from the action checkout&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;0.12.20&quot;, &quot;description&quot;: &quot;coder-eval version to install from PyPI, or \\&quot;local\\&quot; to install from the action checkout&quot;, &quot;required&quot;: false} |
| Selected SHA | 1255c46eec3b41f038fd82a8efc21cec9b8d67fc | 4e7363a3cf2f4d9b40a2813d1af4891371f74e63 |
| Selected tag | v0.12.19 | v0.12.20 |
