# Latest catalog changes

11 actions have meaningful changes. Observation timestamps and popularity fluctuations are omitted.

## actions-hub/kubectl

[Previous source](https://github.com/actions-hub/kubectl/tree/d95b167fd6c1be77bcace93d188d57d19dfc5258/) · [Current source](https://github.com/actions-hub/kubectl/tree/7fe3ac432d6dc9534aeb3474a9d2e2b34562808d/) · [Upstream code diff](https://github.com/actions-hub/kubectl/compare/d95b167fd6c1be77bcace93d188d57d19dfc5258...7fe3ac432d6dc9534aeb3474a9d2e2b34562808d)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | d95b167fd6c1be77bcace93d188d57d19dfc5258 | 7fe3ac432d6dc9534aeb3474a9d2e2b34562808d |
| Selected tag | v1.37.2 | v1.37.3 |

## anzy-renlab-ai/pronounce

[Previous source](https://github.com/anzy-renlab-ai/pronounce) · [Current source](https://github.com/anzy-renlab-ai/pronounce/tree/abdf68a967f54880ba35eb1ad921a42e555fe616/)

| Changed | Before | After |
| --- | --- | --- |
| Input: fail-on-match | null | {&quot;default&quot;: &quot;false&quot;, &quot;description&quot;: &quot;Fail the step after producing the glossary when at least one term is found.&quot;, &quot;required&quot;: false} |
| Input: files | null | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Comma- or newline-separated Markdown files. Empty means changed Markdown in a pull request, then all Markdown as a fallback.&quot;, &quot;required&quot;: false} |
| Input: include-unsourced | null | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Include dictionary entries that do not yet carry a source URL.&quot;, &quot;required&quot;: false} |
| Input: max-results | null | {&quot;default&quot;: &quot;25&quot;, &quot;description&quot;: &quot;Maximum number of unique terms in the generated glossary.&quot;, &quot;required&quot;: false} |
| Observed stability | null | observed |
| Outputs | null | \[&quot;count&quot;, &quot;markdown&quot;, &quot;words&quot;\] |
| Runtime | null | node24 |
| Security | unknown | clean |
| Selected SHA | null | abdf68a967f54880ba35eb1ad921a42e555fe616 |
| Selected tag | null | v2.43.2 |

## asklokesh/loki-mode

[Previous source](https://github.com/asklokesh/loki-mode/tree/3dbe79e0ea25d7e7fbcbcc7bed1c4d48fed1449c/) · [Current source](https://github.com/asklokesh/loki-mode/tree/05ba77321737f2b07749c05c85f44c1973998b32/) · [Upstream code diff](https://github.com/asklokesh/loki-mode/compare/3dbe79e0ea25d7e7fbcbcc7bed1c4d48fed1449c...05ba77321737f2b07749c05c85f44c1973998b32)

| Changed | Before | After |
| --- | --- | --- |
| Description | Multi-agent autonomous code review using loki-mode. Supports Claude Code and opencode providers. | Pre-condition: Pull request event and AI API keys. Transform: Analyzes code changes using multiple AI agents. Post-condition: Comprehensive code review comments posted to PR. |
| Findings | \[\[&quot;adhoc-packages&quot;, &quot;warning&quot;, &quot;ad-hoc installation of packages&quot;\], \[&quot;adhoc-packages&quot;, &quot;warning&quot;, &quot;ad-hoc installation of packages&quot;\], \[&quot;adhoc-packages&quot;, &quot;warning&quot;, &quot;ad-hoc installation of packages&quot;\], \[&quot;template-injection&quot;, &quot;error&quot;, &quot;code injection via template expansion&quot;\], \[&quot;template-injection&quot;, &quot;error&quot;, &quot;code injection via template expansion&quot;\], \[&quot;template-injection&quot;, &quot;info&quot;, &quot;code injection via template expansion&quot;\], \[&quot;template-injection&quot;, &quot;info&quot;, &quot;code injection via template expansion&quot;\], \[&quot;template-injection&quot;, &quot;info&quot;, &quot;code injection via template expansion&quot;\], \[&quot;unpinned-uses&quot;, &quot;error&quot;, &quot;unpinned action reference&quot;\]\] | \[\] |
| Input: auto\_confirm | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Skip confirmation prompts (auto-enabled in CI environments)&quot;, &quot;required&quot;: false} | null |
| Input: budget | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Alias for budget\_limit (max cost in USD before stopping)&quot;, &quot;required&quot;: false} | null |
| Input: budget\_limit | {&quot;default&quot;: &quot;5.00&quot;, &quot;description&quot;: &quot;Max cost in USD before stopping (maps to the Loki 10 --max-cost flag)&quot;, &quot;required&quot;: false} | null |
| Input: github\_token | {&quot;description&quot;: &quot;GitHub token for PR comments&quot;, &quot;required&quot;: true} | null |
| Input: install\_claude | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Deprecated: use install\_cli instead. Kept for backward compatibility.&quot;, &quot;required&quot;: false} | null |
| Input: install\_cli | {&quot;default&quot;: &quot;true&quot;, &quot;description&quot;: &quot;Automatically install the provider CLI if not present&quot;, &quot;required&quot;: false} | null |
| Input: max\_iterations | {&quot;default&quot;: &quot;3&quot;, &quot;description&quot;: &quot;Maximum loki iterations (sets LOKI\_MAX\_ITERATIONS env var)&quot;, &quot;required&quot;: false} | null |
| Input: mode | {&quot;default&quot;: &quot;review&quot;, &quot;description&quot;: &quot;Review mode: review, fix, or test&quot;, &quot;required&quot;: false} | null |
| Input: node\_version | {&quot;default&quot;: &quot;20&quot;, &quot;description&quot;: &quot;Node.js version to use&quot;, &quot;required&quot;: false} | null |
| Input: prd\_file | {&quot;default&quot;: &quot;&quot;, &quot;description&quot;: &quot;Path to PRD file relative to repo root (optional, folded into the task text passed to loki start)&quot;, &quot;required&quot;: false} | null |
| Input: provider | {&quot;default&quot;: &quot;claude&quot;, &quot;description&quot;: &quot;AI provider: claude or opencode&quot;, &quot;required&quot;: false} | null |
| Outputs | \[\] | null |
| Runtime | composite | null |
| Scan error | null | No action.yml or action.yaml at asklokesh/loki-mode@05ba77321737f2b07749c05c85f44c1973998b32 |
| Security | blocked | error |
| Selected SHA | 3dbe79e0ea25d7e7fbcbcc7bed1c4d48fed1449c | 05ba77321737f2b07749c05c85f44c1973998b32 |
| Selected tag | v11.178.0 | v11.185.0 |

## aws-actions/configure-aws-credentials

[Previous source](https://github.com/aws-actions/configure-aws-credentials/tree/e1253824e5c10ff9df46874f81ed3ec929e19cfd/) · [Current source](https://github.com/aws-actions/configure-aws-credentials/tree/45666896f5d8e0f10ae255413f3a4cdd03bdc8f5/) · [Upstream code diff](https://github.com/aws-actions/configure-aws-credentials/compare/e1253824e5c10ff9df46874f81ed3ec929e19cfd...45666896f5d8e0f10ae255413f3a4cdd03bdc8f5)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | e1253824e5c10ff9df46874f81ed3ec929e19cfd | 45666896f5d8e0f10ae255413f3a4cdd03bdc8f5 |
| Selected tag | v6.3.0 | v6.3.1 |

## fortran-lang/setup-fortran

[Previous source](https://github.com/fortran-lang/setup-fortran/tree/1f630c95fa9e0c941248f52e4674260139020365/) · [Current source](https://github.com/fortran-lang/setup-fortran/tree/369d6841433a85d859bfbd129ea01a3970167919/) · [Upstream code diff](https://github.com/fortran-lang/setup-fortran/compare/1f630c95fa9e0c941248f52e4674260139020365...369d6841433a85d859bfbd129ea01a3970167919)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 1f630c95fa9e0c941248f52e4674260139020365 | 369d6841433a85d859bfbd129ea01a3970167919 |
| Selected tag | v1.11.0 | v1.11.1 |

## openqodex/openqodex

[Previous source](https://github.com/openqodex/openqodex/tree/fc0b48bca6749b472d73d09660d1948724a2c734/) · [Current source](https://github.com/openqodex/openqodex/tree/7685c86a9fee80d0466926bc63807b292e991dc3/) · [Upstream code diff](https://github.com/openqodex/openqodex/compare/fc0b48bca6749b472d73d09660d1948724a2c734...7685c86a9fee80d0466926bc63807b292e991dc3)

| Changed | Before | After |
| --- | --- | --- |
| Input: version | {&quot;default&quot;: &quot;0.24.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} | {&quot;default&quot;: &quot;0.26.0&quot;, &quot;description&quot;: &quot;The openqodex version to run, an exact release version such as 0.6.1. The release workflow sets the default to the version it publishes.&quot;, &quot;required&quot;: false} |
| Selected SHA | fc0b48bca6749b472d73d09660d1948724a2c734 | 7685c86a9fee80d0466926bc63807b292e991dc3 |
| Selected tag | v0.24.0 | v0.26.0 |

## pullfrog/pullfrog

[Previous source](https://github.com/pullfrog/pullfrog/tree/297233107454120a5d2e9926b20fdc15d234dca6/) · [Current source](https://github.com/pullfrog/pullfrog/tree/f0c4d6113b6424c6d60c94f8d87db319d207bdaa/) · [Upstream code diff](https://github.com/pullfrog/pullfrog/compare/297233107454120a5d2e9926b20fdc15d234dca6...f0c4d6113b6424c6d60c94f8d87db319d207bdaa)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 297233107454120a5d2e9926b20fdc15d234dca6 | f0c4d6113b6424c6d60c94f8d87db319d207bdaa |
| Selected tag | v0.1.146 | v0.1.147 |

## rharkor/caching-for-turbo

[Previous source](https://github.com/rharkor/caching-for-turbo/tree/760158c05c47e7a764f78e9a22ca3b5a6ed8c52e/) · [Current source](https://github.com/rharkor/caching-for-turbo/tree/74fd4fd6e8e7771af315fea79708a924fa9107f5/) · [Upstream code diff](https://github.com/rharkor/caching-for-turbo/compare/760158c05c47e7a764f78e9a22ca3b5a6ed8c52e...74fd4fd6e8e7771af315fea79708a924fa9107f5)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 760158c05c47e7a764f78e9a22ca3b5a6ed8c52e | 74fd4fd6e8e7771af315fea79708a924fa9107f5 |
| Selected tag | v2.5.2 | v2.5.4 |

## ruzickap/action-my-broken-link-checker

[Previous source](https://github.com/ruzickap/action-my-broken-link-checker/tree/973e61c81036a180b3df2c60360e03920b0dc5d3/) · [Current source](https://github.com/ruzickap/action-my-broken-link-checker/tree/568c4e0e64c61a15d529e33b53408dfa7454ad45/) · [Upstream code diff](https://github.com/ruzickap/action-my-broken-link-checker/compare/973e61c81036a180b3df2c60360e03920b0dc5d3...568c4e0e64c61a15d529e33b53408dfa7454ad45)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | 973e61c81036a180b3df2c60360e03920b0dc5d3 | 568c4e0e64c61a15d529e33b53408dfa7454ad45 |
| Selected tag | v3.1.0 | v3.1.1 |

## taiki-e/install-action

[Previous source](https://github.com/taiki-e/install-action/tree/fe3acb53a98b62c772db35de75ce0e4595e7ca8c/) · [Current source](https://github.com/taiki-e/install-action/tree/893d6ee8d714b6c7dfe2bcd94e5759e9a7958a7e/) · [Upstream code diff](https://github.com/taiki-e/install-action/compare/fe3acb53a98b62c772db35de75ce0e4595e7ca8c...893d6ee8d714b6c7dfe2bcd94e5759e9a7958a7e)

| Changed | Before | After |
| --- | --- | --- |
| Selected SHA | fe3acb53a98b62c772db35de75ce0e4595e7ca8c | 893d6ee8d714b6c7dfe2bcd94e5759e9a7958a7e |
| Selected tag | v2.90.8 | v2.90.10 |

## tiangolo/issue-manager

[Previous source](https://github.com/tiangolo/issue-manager) · [Current source](https://github.com/tiangolo/issue-manager/tree/dc846170c36eb62fb434b3d943b36399fe240fb5/)

| Changed | Before | After |
| --- | --- | --- |
| Input: config | null | {&quot;description&quot;: &quot;Optional JSON with settings as described in the README&quot;, &quot;required&quot;: false} |
| Input: token | null | {&quot;description&quot;: &quot;Token for the repo. Can be passed in using {{ secrets.GITHUB\_TOKEN }}&quot;, &quot;required&quot;: true} |
| Observed stability | null | observed |
| Outputs | null | \[\] |
| Runtime | null | docker |
| Security | unknown | clean |
| Selected SHA | null | dc846170c36eb62fb434b3d943b36399fe240fb5 |
| Selected tag | null | 0.8.1 |
