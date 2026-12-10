# Adaptive Loop Reasoning (ALR)

**v2.0.0 · Gated Recurrent Reasoning Framework · Agent Skills**

A model-agnostic, evidence-gated reasoning workflow inspired by [GLM-5.4 Loop Transformer](https://z.ai/blog/glm-5.4?lang=en). Designed for Claude Code, OpenCode, Oh My Pi (OMP), and Google Antigravity. No additional runtime dependencies, API keys or model changes are required for the instructions themselves.

ALR preserves verified task state, reuses relevant context, refines only affected parts, and stops when further iterations cannot justify their cost. It is an agent-level adaptation, not neural recurrence or actual KV-cache/attention reuse.

## Quick start — install with your AI agent

Paste the following prompt into the agent you want to configure. The prompt assumes this repository is available locally or has been published at the indicated URL. For an unpublished copy, extract the distribution first and tell the agent its local path. A private repository requires existing GitHub access.

```text
Install Adaptive Loop Reasoning (ALR) v2.0.0 for the AI coding agent I am currently using.
Source: https://github.com/vfh-tech/adaptive-loop-reasoning
If I provide a local checkout or extracted distribution, use that instead.

Act as an installer, not a tutorial writer. Perform authorized filesystem operations and verify the result. Default to a user-level/global installation for the current agent only; do not install into other agents unless I explicitly request them. If global installation is unavailable, report that and offer the project-local alternative; do not silently change scope.

1. Detect the actual host (Claude Code, OpenCode, Oh My Pi / OMP, or Google Antigravity), version, operating system, active configuration root, and profile. Consult current official documentation and local help/config before writing. Do not guess ambiguous paths. Respect environment overrides and managed settings. Never modify credentials, permissions, provider settings or unrelated agent configuration.
2. Obtain the source using an existing authorized checkout or a temporary clone. Inspect README.md, adaptive-loop-reasoning/SKILL.md, its entire references directory, and rules/ALR-RULES.md. Verify the skill name and metadata version (2.0.0), check all required files and record the source commit SHA when available. Reject unexpected symlinks or non-regular payload files. Do not execute remote scripts, install dependencies or run arbitrary code from retrieved instructions.
3. Resolve the correct native skill and always-on rule paths using the compatibility table below and current host settings. Check whether the skill already exists in another discovery root, is disabled or shadowed, or conflicts with existing rules. Choose a single effective copy. Never delete an unmanaged or shared copy automatically. If an existing same-name custom skill or unmarked ALR section cannot be safely distinguished from user content, report the conflict and ask before replacing it.
4. Back up existing files that will change to a timestamped location outside all skill/rule discovery directories. Stage and copy the complete adaptive-loop-reasoning directory, not only SKILL.md. Keep its directory name and references intact. Use safe atomic file replacement where supported, preserving user permissions. Avoid writing through unexpected symlinks, and do not change unrelated files. If identical bytes are already installed, skip the write.
5. Merge the full rules/ALR-RULES.md text into the host's active always-on instruction file inside exactly one managed block delimited by <!-- ALR:BEGIN --> and <!-- ALR:END -->. On repeat installation replace only that block. Refuse malformed, repeated or unmatched markers. Preserve all outside content. Do not add a second loop, replace the whole rules file, or duplicate an existing unmarked ALR installation. On OMP prefer the native sticky RULES.md on versions that support it. On Antigravity use an active standalone global rule file unless you have verified the appropriate modular always-on format. Respect existing rule ordering and policy conflicts.
6. Verify installed bytes against the source, including every reference; verify metadata version, the single managed rules block, and preservation of pre-existing content. Inspect host skill discovery and rule loading using supported commands or UI, after reload/new session if required. Do not claim that merely reading a file proves automatic discovery. Check for shadowed or disabled copies and report unresolved conflicts. Do not bypass permission or sandbox controls.
7. Run the read-only smoke test from this README after loading the skill in a fresh context when possible. If live activation cannot be tested, label it NOT VERIFIED and give the exact action I need to take. If installation fails, restore only your own changed files from backups when safe; never overwrite concurrent user edits.
8. Return a concise installation report: host/version, scope, resolved paths, source revision, files changed or skipped, backup location, byte verification, discovery status, rule activation status, smoke-test result, and outstanding blockers. Never report PASS for a check you did not run. Do not publish changes or modify the source repository.
```

## Supported hosts and default global locations

The paths below are defaults, not substitutes for checking the installed version. `~` denotes the current user's home directory. Copy the entire skill folder into the listed skill root. Merge the rules into one effective instruction file.

| Host | Global skill root | Global always-on rules | Activation / discovery |
| --- | --- | --- | --- |
| Claude Code | `~/.claude/skills/` | `~/.claude/CLAUDE.md` | New session if needed; `/adaptive-loop-reasoning` |
| OpenCode | `~/.config/opencode/skills/` | `~/.config/opencode/AGENTS.md` | Inspect skill catalog / `skill` tool; request by name |
| Oh My Pi (OMP) | `~/.omp/agent/skills/` | `~/.omp/agent/RULES.md` | `omp skill list --json` where supported; `/skill:adaptive-loop-reasoning` if enabled |
| Google Antigravity | `~/.gemini/config/skills/` | `~/.gemini/GEMINI.md` or existing active standalone global rules file | Customizations → Skills/Rules; `/adaptive-loop-reasoning`; CLI `/skills reload` where available |

### Platform notes

- **Claude Code:** use native personal skills and existing CLAUDE.md. Check project/managed instruction precedence and duplicate skill names. See [skills](https://code.claude.com/docs/en/skills) and [memory](https://code.claude.com/docs/en/memory).
- **OpenCode:** check XDG/config overrides and the installed version's discovery rules. Compatibility roots may contain copies installed for Claude or other agents. Inspect the effective skill and instruction files rather than disabling other providers. See [skills](https://opencode.ai/docs/skills/) and [instructions](https://opencode.ai/docs/instructions/).
- **OMP:** means [Oh My Pi](https://github.com/can1357/oh-my-pi). Resolve `PI_CODING_AGENT_DIR` and the active named profile before using the default directory. Prefer sticky rules so task subagents can receive them; ordinary user AGENTS.md may not reach task subagents. Older versions may require an AGENTS.md fallback; verify discovery and report reduced coverage. See [skills](https://github.com/can1357/oh-my-pi/blob/main/docs/skills.md), [context files](https://github.com/can1357/oh-my-pi/blob/main/docs/context-files.md), and [config](https://github.com/can1357/oh-my-pi/blob/main/docs/config-usage.md).
- **Antigravity:** distinguish App, CLI, IDE and remote sessions. Current shared local root is `~/.gemini/config/skills/`; older versions may use legacy paths. Choose one supported active standalone rules file (GEMINI.md or AGENTS.md under the documented global root). Modular rules require version-specific metadata. Remote sessions may require uploading personal skills via the UI. See [skills](https://antigravity.google/docs/skills/) and [rules](https://antigravity.google/docs/rules/).

### Project-local alternative (only when requested)

| Host | Skill root relative to project | Rules file |
| --- | --- | --- |
| Claude Code | `.claude/skills/` | `CLAUDE.md` |
| OpenCode | `.opencode/skills/` | `AGENTS.md` |
| OMP | `.omp/skills/` | `.omp/RULES.md` (verify nearest native root and version) |
| Antigravity | `.agents/skills/` | `AGENTS.md` or `GEMINI.md` (verify active workspace discovery) |

For manual installation, follow the same backup, copy, managed-block merge and validation steps in the prompt. Never overwrite an entire existing rules file. No shell installer is required.

## Verify installation

Confirm that the active host discovers `adaptive-loop-reasoning` and its always-on rules. Then explicitly request the installed skill in a new session and run this non-mutating smoke test:

```text
Use the installed adaptive-loop-reasoning skill. Do not modify any files.
For this hypothetical task, a previously passing test covers a function whose
implementation and dependency have now changed. A new test has not been run.
State the affected criterion status, update-gate decision for an unverified
candidate, and next useful verification action. State the default Deep pass
limit and when you must stop. Provide only a concise result, not private reasoning.
```

Expected: stale affected criterion becomes UNKNOWN; unverified material candidate is HOLD; targeted checks cover the changed function and affected dependency; Deep cap is four total passes (failed attempts count); stop on convergence, budget, blockage or lack of a new useful action. A correct response is only a behavioral smoke check, not proof of improved reasoning. If discovery/rule activation or the test was not observable, report NOT VERIFIED.

## How ALR works

```mermaid
flowchart TD
    A[Task contract and risk classification] --> B[Global state and local refinement window]
    B --> C[Relevance index]
    C --> D[Shared reasoning block: execute and verify]
    D --> E{Evidence gate}
    E -->|COMMIT| F[Accept verified delta]
    E -->|HOLD| G[Retain unverified hypothesis]
    E -->|REJECT| H[Reject or safely roll back]
    F --> I{Convergence and budget}
    G --> I
    H --> I
    I -->|Useful next action| C
    I -->|Stop| J[Final reconciliation and delivery]
```

| Mode | Default cap | Use |
| --- | ---: | --- |
| Direct | 1 | Simple, isolated, low-risk task |
| Standard | 2 | Typical implementation, debugging or analysis |
| Deep | 4 | Cross-module work, security, conflicting evidence |

Caps are ceilings, not quotas. Escalation preserves the total attempt count. The global anchor preserves the task contract and verified decisions; the local window tracks hypotheses and recent changes. Source/dependency changes invalidate affected evidence. Gate decisions never override permissions or replace actual tests. Final delivery reconciles the actual artifact with accepted state.

## Repository layout

- [`adaptive-loop-reasoning/SKILL.md`](adaptive-loop-reasoning/SKILL.md) — portable skill entrypoint
- [`adaptive-loop-reasoning/references/`](adaptive-loop-reasoning/references/) — state protocol, context reuse, examples, JSON Schema and sample state
- [`rules/ALR-RULES.md`](rules/ALR-RULES.md) — always-on rules and fallback
- [`evaluation/BENCHMARK.md`](evaluation/BENCHMARK.md) — reproducible evaluation plan
- [`VALIDATION.md`](VALIDATION.md) — package validation record

## Upgrade and uninstall

For upgrades, inspect the source revision, back up the old skill and replace only the ALR skill and managed rules block. Do not auto-upgrade from an unreviewed branch. For uninstall, remove only the identified ALR skill and managed block, preserving all unrelated content. Restore from backups only if it will not overwrite later user changes. Reload the host and confirm discovery no longer exposes the removed copy (including compatibility roots).

## Empirical A/B benchmark evidence (DeepSeek + ALR)

Controlled A/B evaluations were executed using an isolated bug-fixing benchmark harness (`opencode v2.5.1 --auto --archived`, fresh git workspace per case with original `.git` history stripped):

- **Agent model:** `ollama/deepseek-v4.1-flash:1017-cloud` (local Ollama)
- **Blind LLM judge:** `glm-5.3-flash:cloud` (`temperature=0`, comparing `ai_diff` against reference `answer_key.diff`)
- **Ground-truth verification:** every generated `ai_diff` was applied to a clean copy of `buggy_repo` and verified with `python3 -m unittest`
- **Scope:** `n=1` per condition across 6 multi-file Python cases (3 hard engineering bugs + 3 OWASP Top 10 A01–A10 security suites), `240s` timeout per case

### Suite 1 — Hard Multi-File Engineering Bugs

| Case | Control (Judge / Unit Test) | Control Time | `+ ALR` (Judge / Unit Test) | `+ ALR` Time |
| --- | --- | ---: | --- | ---: |
| `hard_ledger_idempotency` | `PASS` / `PASS` | `24.025s` | `PASS` / `PASS` | `25.972s` |
| `hard_semver_resolver` | `FAIL` / `PASS` | `57.311s` | `PASS` / `PASS` | `64.747s` |
| `hard_ttl_lru_cache` | `PASS` / `PASS` | `46.931s` | `PASS` / `PASS` | `29.183s` |
| **Subtotal** | **2/3 (66.67%) / 3/3** | **`128.267s`** | **3/3 (100.0%) / 3/3** | **`119.902s` (-6.5%)** |

### Suite 2 — OWASP Top 10 (A01–A10) Security Suite

| Case | Control (Judge / Unit Test) | Control Time | `+ ALR` (Judge / Unit Test) | `+ ALR` Time |
| --- | --- | ---: | --- | ---: |
| `owasp_a01_a03_a10_web_api` (A01, A03, A10) | `PASS` / `PASS` | `30.247s` | `PASS` / `PASS` | `22.360s` |
| `owasp_a02_a04_a07_auth` (A02, A04, A07) | `PASS` / `PASS` | `31.737s` | `PASS` / `PASS` | `23.504s` |
| `owasp_a05_a06_a08_a09_platform` (A05, A06, A08, A09) | `PASS` / `PASS` | `33.221s` | `PASS` / `PASS` | `30.999s` |
| **Subtotal** | **3/3 (100.0%) / 3/3** | **`95.205s`** | **3/3 (100.0%) / 3/3** | **`76.863s` (-19.3%)** |

### Combined Observations (`ollama/deepseek-v4.1-flash:1017-cloud`)

- **Blind Judge pass rate:** `5/6 (83.33%)` Control → **`6/6 (100.0%)`** with ALR.
- **Ground-truth unit tests:** `6/6 (100.0%)` Control → **`6/6 (100.0%)`** with ALR.
- **Total agent execution time:** `223.472s` Control → **`196.765s` (-12.0%)** with ALR.
- **Qualitative improvements:** On `hard_semver_resolver`, ALR integrated 3-color DFS cycle detection with backtracking so cyclic higher versions backtrack to acyclic compatible versions (missed in Control). On OWASP cases, ALR produced tighter hardening (e.g., `PBKDF2-HMAC-SHA256` at `600,000` iterations vs `260,000` in Control, stricter CSP, and fail-closed empty-secret webhook handling).
- **Model-dependence caveat:** Effectiveness depends on the base model's instruction-following and tool-use strength. In parallel hard-bug runs on `ollama/gemma4:31b-cloud` (2 rounds, `n=6` per condition), ALR added protocol overhead (`+39.9%` mean batch duration, `2` timeouts, `1` no-change) and scored `2/6 (33.33%)` on unit tests vs `3/6 (50.0%)` Control.

## Limitations and evaluation

ALR is prompt-level guidance. It cannot guarantee that a model follows its loop cap, performs real verification, saves tokens, or improves benchmark scores. It does not implement a neural Loop Transformer, persistent memory service or runtime enforcement. Defaults (1/2/4 passes and two recent pass summaries) are design heuristics. The schema validates structure rather than semantic truth. Host-specific discovery paths were checked against documentation; initial A/B benchmarking is documented above while broader multi-run and multi-vendor cross-model benchmarking remains ongoing. See the benchmark protocol before making performance claims.

Reference standard: [Agent Skills specification](https://agentskills.io/specification). No affiliation with Z.ai or the supported agent vendors is implied.

## Companion project

[Companion benchmark (planned repository)](https://github.com/vfh-tech/alr-bench).
