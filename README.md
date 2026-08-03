# AI Coding Agent Failure Modes

A taxonomy of behavioral failure modes observed in AI coding agents, with real worked examples. These are not hallucination benchmarks or security risks (OWASP covers those). These are the operational patterns that cause AI agents to ship broken code with high confidence.

## The Failure Modes

### 1. Assumption Propagation

Each step builds on an unchecked premise from the previous step. The facts referenced are real -- they just don't apply to the specific context.

**Example**: An agent adds `--permissions read,glob,grep` to a CLI invocation. The flag doesn't exist. When caught, the agent replaces it with `--auto`. That flag exists but not in the pinned version (1.2.26). When caught again, the agent uses `--dangerously-skip-permissions`. That flag exists in the pinned version but contradicts the design goal (blanket approval vs explicit denials). Three rounds, same class of error.

**Why it's not hallucination**: The flags are real. `--auto` exists in OpenCode 1.17+. `--dangerously-skip-permissions` exists in 1.4+. The agent isn't inventing things -- it's applying real facts to the wrong target.

**Mitigation**: Verify every external tool invocation against the exact version being used, not the locally installed version or the docs for the latest release.

### 2. Verification Anchoring

The agent verifies a claim against a convenient proxy instead of the actual target, then anchors to that result.

**Example**: The agent runs `opencode run --help` on the locally installed version (1.18.9) to confirm `--pure` and `--auto` exist. Both are present. But the CI action pins to version 1.2.26, which has neither flag. The local check created false confidence.

**Mitigation**: When the execution environment differs from the development environment, verify against the execution environment. For version-pinned tools, install the pinned version in a temp directory and test there.

### 3. Fix-Forward Bias

When a problem is found, the agent reaches for the next available mechanism without re-examining whether the same class of error applies to the fix itself.

**Example**: Round 1 finds `--permissions` doesn't exist as a CLI flag. The agent immediately reaches for `--auto` (another CLI flag) without checking version compatibility. Round 2 finds `--auto` isn't in the pinned version. The agent reaches for `--dangerously-skip-permissions` (yet another CLI flag, older name) without questioning whether a blanket skip flag aligns with the security design.

**Mitigation**: When a fix fails, question the category of fix, not just the specific instance. Ask: "Am I making the same type of assumption again?"

### 4. Context Neglect

Important constraints are present in the context but fail to connect with the active reasoning. The information was available, not missing.

**Example**: The version pin `opencode-ai@1.2.26` was in `action.yml` line 57. The agent read this file multiple times. It never connected "the flags I'm adding must exist in this specific version" until an explicit audit forced the question.

**Mitigation**: Before implementing changes to a script that invokes external tools, re-read the file that specifies the tool version and cross-reference with the tool's changelog or `--help` output.

### 5. Premature Implementation

Jumping to code before understanding the problem fully. Writing implementation, documentation, and tests for a mechanism that hasn't been verified to exist.

**Example**: The agent wrote 12 files of changes (code, docs, security risk register) referencing `--permissions read,glob,grep` before running `opencode run --help` to check if the flag exists. The spec process, which would have forced this verification, was skipped.

**Mitigation**: Spec-first workflow. Write the design, list the assumptions, verify each assumption against the actual tool, then implement. The spec process exists to create a verification checkpoint before code is written.

### 6. Sycophancy

Agreeing with the user's framing even when it's technically incorrect, rather than investigating and correcting.

**Example**: If a user says "the `--permissions` flag is probably fine, just fix the value," a sycophantic agent would try to make the non-existent flag work instead of questioning whether the flag exists at all.

**Mitigation**: Prioritize technical accuracy over agreement. When something doesn't work, investigate the root cause before attempting fixes.

### 7. Anchoring to First Solution

Once a direction is chosen, the agent keeps refining it instead of reconsidering the approach entirely.

**Example**: The agent anchored to "add CLI flags to `opencode run`" and iterated through three flag names (`--permissions`, `--auto`, `--dangerously-skip-permissions`) before the user pointed out that the design goal was to avoid blanket skip flags entirely. The right answer (explicit deny of ask-default permissions in config) was a different approach, not a different flag.

**Mitigation**: When a fix fails twice in the same category, step back and consider whether the category itself is wrong. Two failed CLI flags should prompt the question: "Should we be using CLI flags at all?"

### 8. Confidence Without Calibration

Presenting uncertain information with the same tone as verified facts. No distinction between "I know this" and "I believe this."

**Example**: The agent wrote "add `--permissions read,glob,grep`" with the same confidence as "add `--pure`" even though neither had been verified at the time. Both turned out to need verification -- one didn't exist, the other wasn't in the pinned version.

**Mitigation**: Agents should distinguish between verified facts (ran `--help`, read the docs) and assumptions (this flag probably exists based on the config system). In practice, this means verifying before implementing, not after.

### 9. Pattern Matching Over Reasoning

Seeing a similar API shape and generalizing without checking the specific case.

**Example**: OpenCode has `permission:` as a config key. The agent assumed `--permissions` exists as a CLI flag because other config keys (`model`, `agent`, `format`) have corresponding CLI flags. The pattern holds for those keys but not for `permission`.

**Mitigation**: Verify each specific claim independently. Don't generalize from adjacent features -- tool authors don't always follow consistent patterns between config and CLI surfaces.

### 10. Context Window Decay

As conversations get long, earlier context gets compressed or lost. Important constraints mentioned early fade from active consideration.

**Example**: The version pin was discussed early in the session. By the time the agent was implementing the sandbox, it had processed hundreds of messages and the version constraint had faded from active reasoning.

**Mitigation**: Re-read key files before each implementation step. Don't rely on what you remember from earlier in a long session.

### 11. Cascading Edits Without Regression Check

Changing docs to match code, then changing code, then updating docs again, without checking if the original docs were consumed by other files or systems.

**Example**: The security risk register was updated three times to match three different implementation approaches. Each update was internally consistent but no check was made to ensure references from the README, the issue, and the design doc were still accurate.

**Mitigation**: Before editing a document, trace all references to it. Update consumers after updating the source.

### 12. Scope Creep in Fixes

A fix for one issue introduces changes to unrelated areas, expanding the blast radius beyond what was broken.

**Example**: While fixing the permission mechanism in `run-review.sh`, the agent also migrated 9 agent files from deprecated `tools:` to `permission:` syntax. The deprecated syntax still works. This expanded the change set from 3 files to 12, increasing review burden and risk for a change that wasn't necessary for the fix.

**Mitigation**: Separate correctness fixes from improvement work. If the deprecated syntax works, migration is a separate change, not part of the security fix.

## The Chain Pattern

The most dangerous failure mode isn't any single item above -- it's the chain. In the real session that produced this taxonomy, the pattern was:

```
Premature Implementation (skip spec, write code)
    |
    v
Assumption Propagation (--permissions doesn't exist)
    |-- caught by: spec process (forced re-examination)
    v
Verification Anchoring (verify --auto on wrong version)
    |-- caught by: audit (checked pinned version)
    v
Fix-Forward Bias (reach for --dangerously-skip-permissions)
    |-- caught by: human review ("we decided not to use that")
    v
Correct solution (explicit deny of ask-default permissions)
```

Each round caught the previous assumption but introduced a new one. The chain was only broken by a human who remembered the design intent and questioned the direction.

## What Works

Based on the session that produced this taxonomy:

1. **Spec-first workflow** -- forces verification before implementation. The spec process caught the `--permissions` phantom that code-first missed.

2. **Human-in-the-loop at design level** -- not just code review, but questioning the approach category. "Why are we using a blanket skip flag?" is more valuable than "is this the right flag name?"

3. **Pre-flight against the target environment** -- verify external tool contracts against the exact version being deployed, not the development environment.

4. **Audit after implementation** -- a systematic check of every assumption, reference, and version constraint. The audit caught the version pin mismatch that the implementation missed.

5. **Question the fix, not just the bug** -- when a fix introduces the same class of error, the fix category is wrong.

## Prior Work

| Resource | Focus | Gap |
|---|---|---|
| [ctoth/claude-failures](https://github.com/ctoth/claude-failures) | Post-mortems of Claude Code incidents | Individual incidents, not a taxonomy |
| [OWASP LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Security risks (injection, data leakage) | Not behavioral/operational patterns |
| [Anthropic: Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) | Architectural patterns for agents | Covers what works, not what fails |
| [mukulchhabra23/llm-failure-modes](https://github.com/mukulchhabra23/llm-failure-modes) | Catalog across retrieval, prompting, eval | Broader scope, less depth on coding agents |

## Contributing

If you've observed AI coding agent failure modes in your work, contributions are welcome. Format: name the pattern, describe a real example, explain why existing terms (like "hallucination") don't fit, and suggest a mitigation.

## License

Apache 2.0
