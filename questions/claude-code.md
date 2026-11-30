# Claude Code Specialty Quiz (CLAUDE-CODE) — Free Practice Questions

> **20 free sample scenario questions** with full explanations, option-by-option breakdowns, and official documentation links.
> Want the full timed mock exam experience (100–1000 scaled score, 870+ questions, no sign-up required for the first 20 questions)? Practice online at **[AICertExams](https://aicertexams.com/)**.

- **Track**: CLAUDE-CODE (2026 Syllabus)
- **Passing Score**: 720 / 1000
- **Domains Covered in This Sample**:
  - CLAUDE.md & Rules Hierarchy (4 questions)
  - Hooks & Permission Controls (4 questions)
  - MCP Server Integration (4 questions)
  - Plan Mode, Subagents & Skills (4 questions)
  - Headless CI/CD & Session Workflows (4 questions)

---

## Question 1: Separating personal machine overrides from shared team instructions

**Domain**: CLAUDE.md & Rules Hierarchy · **Difficulty**: applied

A payments repository commits a shared root CLAUDE.md with build commands and API invariants. One backend engineer wants Claude Code to remember their local Redis port (6389) and personal tmux test wrapper without creating noisy git diffs for teammates. Where should those machine-specific notes be placed?

- **A.** Append them to the committed root CLAUDE.md and discard the chunk before every commit.
- **B.** Place them in gitignored CLAUDE.local.md at the repo root or ~/.claude/CLAUDE.md for cross-repo personal preferences.
- **C.** Encode them as environment comments inside package.json so Claude Code parses them on startup.
- **D.** Inject them via a PostToolUse hook that rewrites root CLAUDE.md after every edit.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

CLAUDE.local.md holds gitignored repo-local preferences and ~/.claude/CLAUDE.md holds personal user-wide defaults, keeping shared git history clean. Editing committed CLAUDE.md creates merge noise, and JSON comments break package.json.

**Option Breakdown:**
- **A:** Incorrect. Appending personal overrides to committed root CLAUDE.md risks accidental commits and creates merge friction across the team.
- **B:** Correct. Storing personal preferences in gitignored CLAUDE.local.md or ~/.claude/CLAUDE.md isolates local setup cleanly.
- **C:** Incorrect. Package.json comments are not a supported mechanism for configuring Claude Code session rules.
- **D:** Incorrect. Using hooks to rewrite committed repo files creates dangerous filesystem side effects and Git working tree churn.

**Reference:** [Claude Code Memory & CLAUDE.md](https://code.claude.com/docs/en/memory)

</details>

---

## Question 2: Deterministic secret protection via deny rules and PreToolUse hooks

**Domain**: Hooks & Permission Controls · **Difficulty**: scenario

A fintech security audit finds that even though root CLAUDE.md states 'Never inspect .env.prod or private PEM keys', a prompt-injected test fixture convinced Claude Code to read .env.prod during debugging. Which control enforces a hard, non-bypassable boundary?

- **A.** Move the warning to line 1 of CLAUDE.md wrapped in bold uppercase markdown.
- **B.** Add a PostToolUse hook that runs clear in the terminal after the file has been returned to the model.
- **C.** Configure explicit deny rules in settings.json / managed-settings.json (blocking Read and shell access to .env.prod and *.pem) and reinforce with a PreToolUse hook that exits non-zero on matching paths.
- **D.** Switch every developer to bypassPermissions mode and review terminal scrollback every Friday.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

CLAUDE.md instructions are advisory context, not security enforcement. Explicit deny rules and PreToolUse hooks intercept tool invocations before secret bytes enter the model context, whereas PostToolUse runs only after the secret has already been read.

**Option Breakdown:**
- **A:** Incorrect. CLAUDE.md instructions are advisory prompt context and do not provide deterministic programmatic security enforcement.
- **B:** Incorrect. Running terminal clear after the file is read does not prevent model ingestion or transmission across the network.
- **C:** Correct. Configuring explicit deny rules in settings.json or PreToolUse hooks intercepts and blocks unauthorized file reads deterministically.
- **D:** Incorrect. Enabling bypassPermissions disables all security prompts, creating critical vulnerabilities on sensitive files.

**Reference:** [Claude Code Permissions](https://code.claude.com/docs/en/permissions)

</details>

---

## Question 3: Sharing project MCP server definitions safely without committing secrets

**Domain**: MCP Server Integration · **Difficulty**: applied

A platform team wants every developer cloning the billing monorepo to get identical Datadog and PostgreSQL read-only MCP servers out of the box, while keeping personal tokens out of git history. How should the MCP setup be structured?

- **A.** Store the team's MCP definitions exclusively in the tech lead's ~/.claude.json and share screenshots in Slack.
- **B.** Commit a shared service-account API key in plaintext inside .mcp.json so onboarding requires zero steps.
- **C.** Expose the PostgreSQL MCP server on a public unauthenticated URL to avoid token management.
- **D.** Commit server definitions in project-root .mcp.json referencing local environment variables (e.g., ${DATADOG_API_KEY}) so credentials resolve from each developer's environment.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Project-root .mcp.json version-controls standardized MCP server definitions across the team while environment variable interpolation keeps credentials out of git. Hardcoding service keys or removing auth introduces credential-leak risks.

**Option Breakdown:**
- **A:** Incorrect. Storing MCP configs in personal home directories prevents automated onboarding and repository version control.
- **B:** Incorrect. Committing plaintext service account keys to version control breaches enterprise credential security.
- **C:** Incorrect. Exposing database servers publicly without authentication creates immediate remote data breach risks.
- **D:** Correct. Committing server configs in project-root .mcp.json referencing local environment variables (${DATADOG_API_KEY}) standardizes setups safely without committing plaintext secrets to Git.

**Reference:** [Claude Code Settings](https://code.claude.com/docs/en/settings)

</details>

---

## Question 4: Combining Plan Mode and read-only subagents for high-risk refactors

**Domain**: Plan Mode, Subagents & Skills · **Difficulty**: scenario

An engineer must refactor authentication middleware across 32 TypeScript services and first needs to trace all custom JWT claim checks across 90 legacy files without polluting the main implementation context or writing premature edits. Which TWO Claude Code practices address both goals? (Choose 2)

- **A.** Run all 90 file reads sequentially in the main thread while disabling compaction so nothing is summarized.
- **B.** Start the refactor in Plan Mode so Claude explores read-only and produces an approved file-by-file change plan before modifying disk.
- **C.** Delegate the 90-file legacy JWT audit to an isolated read-only subagent that returns only a concise map of exact file paths and line numbers.
- **D.** Enable automatic write approval immediately so Claude edits each service as soon as it encounters a JWT reference.
- **E.** Delete all unit tests temporarily so planning turns finish faster.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Plan Mode prevents premature disk edits while validating edge cases upfront, and an isolated read-only subagent absorbs the 90-file search in its own context window so the main session stays clean. Reading 90 files in the main thread causes context bloat, and auto-writing mid-discovery creates partial broken refactors.

**Option Breakdown:**
- **A:** Incorrect. Reading 90 files sequentially in the main thread consumes immense token budget and drowns downstream planning in noisy traces.
- **B:** Correct. Plan Mode restricts Claude to read-only exploration and generates an approval-ready change plan before any files are touched.
- **C:** Correct. Delegating the 90-file audit to an isolated read-only subagent keeps verbose inspection logs out of the main session context.
- **D:** Incorrect. Enabling auto-writes prematurely modifies files before cross-service call sites are mapped, risking broken builds.
- **E:** Incorrect. Deleting unit tests removes essential verification gates needed to prevent regressions during the refactor.

**Reference:** [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents)

</details>

---

## Question 5: Safe unattended CI invocation with least-privilege flags

**Domain**: Headless CI/CD & Session Workflows · **Difficulty**: scenario

A GitHub Actions workflow runs Claude Code on pull requests from external contributors to emit a machine-parsed JSON report of schema-breaking API changes. Which CLI invocation is safe and reliable for unattended CI?

- **A.** Run claude -p with unrestricted Bash(*) permissions so it can install arbitrary packages from the PR branch.
- **B.** Scrape ANSI terminal output with awk instead of requesting structured output.
- **C.** Run interactive claude without flags and pipe yes into stdin.
- **D.** Run claude -p "<prompt>" --output-format json --allowedTools "Read,Grep,Glob,Bash(git diff:*)" --max-turns 8.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Headless -p mode paired with --output-format json, an explicit least-privilege --allowedTools list, and a bounded --max-turns cap guarantees deterministic CI parsing and blocks arbitrary code execution on untrusted PRs.

**Option Breakdown:**
- **A:** Incorrect. Granting unrestricted Bash access in CI on external pull requests creates critical remote code execution vulnerabilities.
- **B:** Incorrect. Scraping ANSI terminal outputs is fragile, breaks on formatting changes, and fails to provide structured machine-readable JSON.
- **C:** Incorrect. Piping 'yes' into an interactive pseudo-TTY is brittle, bypasses security safeguards blindly, and lacks structured CI output.
- **D:** Correct. Running headless print mode (`claude -p`) with `--output-format json` and an allowlist of read-only tools ensures safe automated CI execution.

**Reference:** [Claude Code Headless Mode](https://code.claude.com/docs/en/headless)

</details>

---

## Question 6: Conditional stack conventions using .claude/rules/ path globs

**Domain**: CLAUDE.md & Rules Hierarchy · **Difficulty**: scenario

A polyglot repository contains Rust ingestion workers, React web UI, and Terraform modules. Putting all three coding standards into root CLAUDE.md consumes 4,100 tokens on every turn even when an engineer only touches a single CSS file. What organization pattern eliminates irrelevant token overhead?

- **A.** Remove whitespace and punctuation from root CLAUDE.md to compress all 4,100 tokens into one line.
- **B.** Split the monorepo into three separate GitHub organizations solely to shorten CLAUDE.md.
- **C.** Move stack-specific guidelines into separate .claude/rules/*.md files with YAML frontmatter paths globs (e.g., paths: ['crates/**/*.rs']) so rules load only when matching files are touched.
- **D.** Delete all Rust and Terraform conventions and rely on model training defaults.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Path-scoped .claude/rules/ files load dynamically only when Claude reads or edits files matching their globs, keeping baseline sessions lean while enforcing exact stack conventions.

**Option Breakdown:**
- **A:** Incorrect. Stripping whitespace degrades prompt readability without solving context bloat or cross-stack instruction pollution.
- **B:** Incorrect. Fragmenting a monorepo into separate GitHub organizations creates immense repository overhead solely for prompt tuning.
- **C:** Correct. Moving stack-specific instructions into path-scoped .claude/rules/*.md files ensures guidelines load only when matching files are edited.
- **D:** Incorrect. Deleting conventions strips formatting standards and architectural invariants, forcing Claude to guess configurations.

**Reference:** [Claude Code Memory & CLAUDE.md](https://code.claude.com/docs/en/memory)

</details>

---

## Question 7: Enterprise managed-settings.json precedence over local allowlists

**Domain**: Hooks & Permission Controls · **Difficulty**: applied

A company deploys enterprise managed-settings.json denying Bash(ssh *) and Bash(scp *) across developer laptops. An engineer adds Bash(ssh *) to their repo's .claude/settings.local.json allow array. What occurs when Claude Code tries to run ssh?

- **A.** The command remains blocked because enterprise managed settings sit at the top of the precedence hierarchy and deny rules override allow rules.
- **B.** Claude Code prompts the engineer to temporarily suspend managed-settings.json for 15 minutes.
- **C.** The command succeeds because settings.local.json is closest to the working directory.
- **D.** Claude Code automatically converts the command to rsync to avoid the deny rule.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Enterprise managed settings cannot be weakened by user or project-local configurations, and explicit deny rules always take precedence over allow rules.

**Option Breakdown:**
- **A:** Correct. Enterprise managed settings occupy the highest precedence tier and cannot be overridden by user or project-local configurations.
- **B:** Incorrect. Claude Code does not allow users or projects to suspend enterprise managed policy rules.
- **C:** Incorrect. Local settings can narrow permissions but can never weaken or override enterprise-level deny rules.
- **D:** Incorrect. Claude Code does not automatically translate denied commands into alternative CLI utilities.

**Reference:** [Claude Code Settings](https://code.claude.com/docs/en/settings)

</details>

---

## Question 8: Choosing stdio vs remote Streamable HTTP MCP transports

**Domain**: MCP Server Integration · **Difficulty**: foundational

An engineering org wants Claude Code to connect to (1) a local DuckDB query helper running on each developer's workstation and (2) a central internal incident-management MCP gateway serving 400 engineers with corporate SSO/OAuth. Which transport pairing fits?

- **A.** Use stdio transport for the local workstation DuckDB child process and remote Streamable HTTP with OAuth for the centralized incident gateway.
- **B.** Use remote Streamable HTTP for both by exposing every laptop's DuckDB port to the corporate WAN.
- **C.** Use stdio for both by having all 400 engineers SSH into one shared container.
- **D.** Disable MCP and require engineers to paste CSV dumps into prompts manually.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

stdio cleanly manages local child-process tools on a developer's machine, while remote Streamable HTTP supports centrally hosted, OAuth-authenticated multi-user services.

**Option Breakdown:**
- **A:** Correct. Stdio serves local child processes, while Streamable HTTP with OAuth provides secure, authenticated access for multi-tenant enterprise gateways.
- **B:** Incorrect. Exposing developer laptops over public HTTP creates severe network ingress security vulnerabilities.
- **C:** Incorrect. Forcing 400 engineers to SSH into a single shared container causes resource contention, credential collisions, and noisy neighbor issues.
- **D:** Incorrect. Pasting CSV dumps manually destroys automation efficiency and quickly exceeds conversational token budgets.

**Reference:** [MCP Transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)

</details>

---

## Question 9: Packaging repeatable team release checks as version-controlled Skills

**Domain**: Plan Mode, Subagents & Skills · **Difficulty**: applied

Before every mobile release, engineers run a 7-step localization and deep-link verification checklist across iOS and Android configs. Today developers forget steps or paste outdated Slack snippets. How should the team standardize this workflow in Claude Code?

- **A.** Create a version-controlled Skill (.claude/skills/<name>/SKILL.md) or project command containing the exact checklist, verification commands, and pass/fail output structure.
- **B.** Keep the checklist in root CLAUDE.md so it loads on every unrelated bugfix turn.
- **C.** Paste the 7-step checklist into a PostToolUse hook so it runs on every single file save.
- **D.** Append the checklist to every developer's ~/.zshrc startup script.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Version-controlled Skills make multi-step workflows discoverable and reproducible on demand without bloating everyday session context or slowing every file edit.

**Option Breakdown:**
- **A:** Correct. Version-controlled Skills in .claude/skills/ package repeatable multi-step release checks that any engineer can invoke via slash command.
- **B:** Incorrect. Writing a single prompt script in a personal home directory prevents team sharing and version-controlled review.
- **C:** Incorrect. Bloating root CLAUDE.md with 400 lines of release runbooks pollutes every routine session with irrelevant deployment prose.
- **D:** Incorrect. PostToolUse hooks trigger automatically after file edits and are inappropriate for user-invoked pre-release checks.

**Reference:** [Extend Claude with Skills](https://code.claude.com/docs/en/skills)

</details>

---

## Question 10: Choosing /clear vs /compact vs --resume during daily coding

**Domain**: Headless CI/CD & Session Workflows · **Difficulty**: foundational

After a 110K-token debugging session on a PostgreSQL deadlock, an engineer finishes merging the fix and starts an unrelated task to add dark-mode CSS variables in a frontend package. Which session action minimizes token spend and prevents stale database context from polluting the new task?

- **A.** Leave all 110K tokens intact so Claude remembers the PostgreSQL lock graphs.
- **B.** Run /compact and continue the frontend task inside the database deadlock thread.
- **C.** Pass --resume with last week's migration session ID to reuse cached tokens.
- **D.** Run /clear to start a fresh context window before beginning the unrelated frontend task.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

/clear resets context cleanly when switching to an unrelated task. /compact is for continuing the same long task, and --resume returns to a paused session.

**Option Breakdown:**
- **A:** Incorrect. Reinstalling the CLI binary does not manage conversational context or clear in-memory session transcripts.
- **B:** Incorrect. Running /clear when continuing the same feature wipes all working decisions, requiring the user to re-explain context.
- **C:** Incorrect. Disabling compaction guarantees session crashes once the 200,000-token context limit is reached.
- **D:** Correct. Using /compact when continuing long tasks, /clear when switching to unrelated tasks, and --resume for saved sessions optimizes context.

**Reference:** [Claude Code Commands](https://code.claude.com/docs/en/commands)

</details>

---

## Question 11: Pairing PostToolUse quality hooks with PreToolUse safety gates

**Domain**: Hooks & Permission Controls · **Difficulty**: scenario

A TypeScript team wants Claude Code to (1) automatically format and typecheck any modified .ts/.tsx file immediately after editing, and (2) prevent Claude from running destructive git commands such as git push --force or git reset --hard. Which TWO hook/permission configurations achieve both requirements? (Choose 2)

- **A.** A PostToolUse hook matching Edit|Write that runs Prettier and targeted typecheck/lint checks on modified .ts/.tsx paths.
- **B.** Explicit deny rules in .claude/settings.json (e.g., Bash(git push --force*) and Bash(git reset --hard*)) reinforced by a PreToolUse shell-command validator.
- **C.** A SessionStart hook that runs Prettier once before any code has been edited.
- **D.** Adding 'please format files and never force-push' to the bottom of README.md.
- **E.** Running git commit --no-verify inside a PostToolUse hook after every tool call.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

PostToolUse matched to Edit|Write delivers immediate formatting and lint feedback on changed files, while explicit deny rules and PreToolUse validation deterministically block destructive git commands before execution. README prose is non-enforcing and SessionStart runs before edits occur.

**Option Breakdown:**
- **A:** Correct. A PostToolUse hook matching Edit|Write deterministically runs linter formatting and fixes immediately after code changes.
- **B:** Correct. A PreToolUse hook matching Write|Edit targeting locked paths aborts execution with exit code 2 and feeds the reason back to Claude.
- **C:** Incorrect. Adding prose to CLAUDE.md remains probabilistic and does not automatically format files on disk.
- **D:** Incorrect. PostToolUse hooks run after modifications complete and cannot prevent edits to protected production files.
- **E:** Incorrect. An unconstrained allow-all Bash rule removes all execution gates and fails to run deterministic linters.

**Reference:** [Claude Code Hooks](https://code.claude.com/docs/en/hooks)

</details>

---

## Question 12: Trimming bloated CLAUDE.md files to preserve instruction adherence

**Domain**: CLAUDE.md & Rules Hierarchy · **Difficulty**: applied

Over six months, a team's root CLAUDE.md grew to 2,100 lines containing old incident retros, copied library changelogs, and duplicated style essays. Engineers report that Claude regularly ignores the mandatory database-seed test command buried near line 1,700. What is the highest-impact fix?

- **A.** Copy the same 2,100-line file into every subdirectory so Claude sees it multiple times.
- **B.** Refactor root CLAUDE.md into a lean, actionable set of build/test commands, invariants, and pointers to reference docs or path-scoped rules.
- **C.** Duplicate the database-seed command twenty times throughout the 2,100-line file.
- **D.** Move the entire 2,100-line document into ~/.claude/CLAUDE.md so it applies to every repo.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Excessive prose in CLAUDE.md dilutes attention on critical commands and wastes input tokens on every turn. Keeping root CLAUDE.md concise with explicit pointers to on-demand docs restores high adherence.

**Option Breakdown:**
- **A:** Incorrect. Duplicating formatting instructions three times worsens context token consumption without improving compliance.
- **B:** Correct. Pruning CLAUDE.md to concise, high-signal commands (<150 lines) and offloading domain rules to .claude/rules/ restores adherence.
- **C:** Incorrect. Removing the build section forces Claude to guess compilation and test runner commands, causing workflow errors.
- **D:** Incorrect. Renaming CLAUDE.md prevents Claude Code from reading project rules automatically at startup.

**Reference:** [Claude Code Memory & CLAUDE.md](https://code.claude.com/docs/en/memory)

</details>

---

## Question 13: Mitigating MCP tool-schema context bloat and mis-selection

**Domain**: MCP Server Integration · **Difficulty**: scenario

A developer globally enables seven MCP servers exposing 135 total tools across Jira, Figma, Slack, Notion, Linear, Stripe, and Sentry. On a simple Go unit-test fix, context starts nearly 40% full and Claude mistakenly calls a Jira tool instead of running Grep. What is the cleanest fix?

- **A.** Scope MCP servers per project (enabling only the servers needed for that repo), disable unneeded global servers, and leverage deferred tool search where supported.
- **B.** Delete all comments from the Go codebase to free tokens for the 135 tool schemas.
- **C.** Reinstall the Claude Code CLI binary to reset MCP token counts.
- **D.** Disable built-in Read, Grep, and Edit tools so MCP schemas have more room.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Scoping MCP servers to the active workspace and disabling irrelevant global servers removes massive upfront schema overhead and eliminates cross-tool naming confusion.

**Option Breakdown:**
- **A:** Correct. Scoping MCP servers per project (enabling only required tools in .mcp.json) eliminates massive upfront schema token overhead.
- **B:** Incorrect. Deleting codebase comments damages repository documentation without solving external MCP schema token bloat.
- **C:** Incorrect. Reinstalling the CLI binary does not alter the configuration of globally registered MCP servers.
- **D:** Incorrect. Disabling built-in file editing and search tools prevents Claude Code from inspecting or modifying code.

**Reference:** [Claude Code Settings](https://code.claude.com/docs/en/settings)

</details>

---

## Question 14: Using specialized custom subagents with restricted tool sets

**Domain**: Plan Mode, Subagents & Skills · **Difficulty**: applied

A security-minded team wants a reusable code-review subagent inside Claude Code that audits pull request diffs for SQL injection and auth bypasses, but must never edit files or execute arbitrary write commands. How should this subagent be configured?

- **A.** Run the security audit inside the main editing thread with auto-accept edits turned on.
- **B.** Define a project subagent (under .claude/agents/) with a focused security-audit prompt and an explicit read-only tools allowlist (such as Read, Grep, Glob, and read-only git diff).
- **C.** Hardcode the entire OWASP manual into root CLAUDE.md without using a subagent.
- **D.** Give the subagent full Bash(*) and Edit permissions and ask it politely not to write files.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Project subagents support explicit tool restrictions, enforcing least privilege deterministically while keeping audit reasoning isolated from the main implementation context.

**Option Breakdown:**
- **A:** Incorrect. Running security audits in the main thread with auto-accept risks unvetted file edits and floods the transcript with verbose logs.
- **B:** Correct. Defining a project subagent in .claude/agents/ with read-only tools isolates security logs and prevents file modifications.
- **C:** Incorrect. Hardcoding the OWASP manual into root CLAUDE.md consumes massive context space on every routine session.
- **D:** Incorrect. Granting Bash and Edit permissions allows the security subagent to mutate code, violating least-privilege review.

**Reference:** [Claude Code Subagents](https://code.claude.com/docs/en/sub-agents)

</details>

---

## Question 15: Test-driven verification loops for concurrency bug fixes

**Domain**: Headless CI/CD & Session Workflows · **Difficulty**: scenario

An engineer uses Claude Code to resolve a flaky deadlock in a Go channel fan-in worker. Which workflow gives the highest confidence that the patch fixes the root cause without breaking adjacent invariants?

- **A.** Ask Claude to remove mutexes across the package until compilation succeeds.
- **B.** Skip go test -race in Claude Code because race detection adds 4 seconds per run.
- **C.** Instruct Claude to first write or execute a deterministic failing reproduction (e.g., go test -race -count=20), implement the minimal fix, and re-run the race detector plus full package test suite until green.
- **D.** Accept the first diff Claude proposes if its explanation sounds thorough, without running tests.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Anchoring Claude Code to an executable failing reproduction (like go test -race) turns debugging into a concrete verify-fix-reverify loop instead of guesswork.

**Option Breakdown:**
- **A:** Incorrect. Stripping mutexes indiscriminately introduces data races and corrupts concurrent Go channel memory.
- **B:** Incorrect. Skipping the race detector ignores concurrency violations and hides flaky deadlocks from verification.
- **C:** Correct. Writing an executable failing reproduction (go test -race) provides an objective benchmark for Claude to iterate and verify fixes.
- **D:** Incorrect. Accepting speculative explanations without running race detection allows subtle concurrency deadlocks to reach production.

**Reference:** [Claude Code Workflows](https://code.claude.com/docs/en/common-workflows)

</details>

---

## Question 16: Subdirectory CLAUDE.md scoping in large monorepos

**Domain**: CLAUDE.md & Rules Hierarchy · **Difficulty**: applied

In a monorepo containing apps/web and services/ledger, rules for double-entry accounting invariants apply strictly inside services/ledger and should not clutter frontend sessions. Besides .claude/rules/ path globs, what built-in hierarchy mechanism achieves directory-scoped loading?

- **A.** Put accounting invariants in ~/.claude/CLAUDE.md so they load across all repositories on the laptop.
- **B.** Place a dedicated services/ledger/CLAUDE.md file inside that subdirectory so Claude Code loads it on demand when working on files under services/ledger/.
- **C.** Embed accounting invariants inside an image file in docs/ledger.png.
- **D.** Rename services/ledger/README.md to .gitignore so Claude Code prioritizes it.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Nested subdirectory CLAUDE.md files load contextually when Claude operates inside that directory subtree, isolating domain-specific invariants from unrelated parts of the monorepo.

**Option Breakdown:**
- **A:** Incorrect. Placing accounting rules in user settings forces global loading across unrelated repositories and personal workspaces.
- **B:** Correct. Placing services/ledger/CLAUDE.md in that subdirectory scopes domain rules contextually to that directory subtree.
- **C:** Incorrect. Embedding text in PNG images hides conventions from textual context and wastes vision processing tokens.
- **D:** Incorrect. Renaming files to .gitignore breaks documentation and fails to load instructions into Claude Code.

**Reference:** [Claude Code Memory & CLAUDE.md](https://code.claude.com/docs/en/memory)

</details>

---

## Question 17: Scoped Bash permission patterns vs broad shell wildcards

**Domain**: Hooks & Permission Controls · **Difficulty**: scenario

A team wants Claude Code to run unit tests and git status automatically without permission prompts, while still requiring confirmation before any command that modifies remote git state or installs global packages. Which settings.json allow rule follows least privilege?

- **A.** Grant narrow command-prefix allow rules such as Bash(pnpm test:*), Bash(git status), and Bash(git diff:*) while leaving mutating commands unallowed or explicitly denied.
- **B.** Allow Bash(*) globally so no developer ever sees a prompt.
- **C.** Disable all Bash tool usage permanently, including test runners.
- **D.** Allow Bash(rm -rf *) and rely on git reflog to recover deleted untracked files.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Prefix-scoped Bash allow rules remove friction for safe read-only and test commands while keeping destructive or remote-mutating commands gated behind approval or deny rules.

**Option Breakdown:**
- **A:** Correct. Granting narrow prefix rules like Bash(pnpm test:*) and Bash(git status) automates safe commands while prompting on destructive actions.
- **B:** Incorrect. Allowing Bash(*) globally removes all permission boundaries and exposes the system to arbitrary shell execution.
- **C:** Incorrect. Disabling all Bash execution cripples developer productivity by blocking automated unit test runs and status checks.
- **D:** Incorrect. Allowing unconstrained rm -rf invites catastrophic data loss that cannot always be recovered by Git reflog.

**Reference:** [Claude Code Permissions](https://code.claude.com/docs/en/permissions)

</details>

---

## Question 18: Securing third-party MCP servers against prompt injection and over-privileged access

**Domain**: MCP Server Integration · **Difficulty**: scenario

A company evaluates connecting Claude Code to a third-party MCP server that queries external customer support tickets and can also mutate production CRM records. Which TWO controls reduce indirect prompt-injection and supply-chain risk? (Choose 2)

- **A.** Pin the MCP server package or container to an audited immutable version/digest and allowlist only approved MCP servers via enterprise managed settings.
- **B.** Grant the MCP server database admin credentials so queries never fail with permission errors.
- **C.** Disable all permission prompts for tools returned by the third-party MCP server.
- **D.** Store the third-party MCP API token directly in a public GitHub wiki for easy team setup.
- **E.** Scope the MCP integration to read-only credentials for ticket lookup and gate any CRM write tools behind explicit human confirmation or separate least-privilege endpoints.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Pinning audited server versions and enforcing enterprise allowlists blocks supply-chain rug pulls, while separating read-only ticket inspection from confirmed CRM writes contains indirect prompt injection inside customer tickets.

**Option Breakdown:**
- **A:** Correct. Pinning MCP packages to audited immutable versions or image digests blocks upstream supply-chain tampering and rug pulls.
- **B:** Incorrect. Granting admin credentials exposes sensitive database tables to unauthorized extraction or schema deletion.
- **C:** Incorrect. Disabling all permission prompts removes essential human review gates on untrusted third-party tool execution.
- **D:** Incorrect. Publishing API tokens in public wikis exposes enterprise credentials to external attackers.
- **E:** Correct. Scoping third-party MCP credentials to read-only access with network egress filtering limits data exfiltration risks.

**Reference:** [Claude Code Security](https://code.claude.com/docs/en/security)

</details>

---

## Question 19: Distinguishing when to use Skills vs Hooks vs CLAUDE.md

**Domain**: Plan Mode, Subagents & Skills · **Difficulty**: foundational

An engineering lead needs to implement three controls in Claude Code: (1) always run pnpm lint after every file edit, (2) provide repo build commands on every turn, and (3) expose an on-demand /release-notes workflow invoked once per sprint. What is the right feature mapping?

- **A.** Put all three inside root CLAUDE.md so there is only one file to maintain.
- **B.** Put all three inside a PreToolUse hook written in Python.
- **C.** Use a PostToolUse hook for deterministic post-edit linting, root CLAUDE.md for always-on build commands, and a Skill (.claude/skills/) for the on-demand release-notes workflow.
- **D.** Use three separate MCP servers running on Kubernetes for all three tasks.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Hooks enforce deterministic lifecycle actions (post-edit linting), CLAUDE.md carries concise always-on repo context, and Skills package on-demand repeatable workflows without bloating every turn.

**Option Breakdown:**
- **A:** Incorrect. Putting all rules in root CLAUDE.md cannot execute deterministic post-edit formatting or provide interactive slash commands.
- **B:** Incorrect. PreToolUse hooks run before tools execute and cannot format files modified by Edit or Write after the fact.
- **C:** Correct. Using PostToolUse hooks for post-edit linting, root CLAUDE.md for core build commands, and Skills for release checks cleanly separates concerns.
- **D:** Incorrect. Deploying three Kubernetes MCP servers for basic repository linting and markdown documentation introduces massive architectural overkill.

**Reference:** [Claude Code Hooks](https://code.claude.com/docs/en/hooks)

</details>

---

## Question 20: Targeted /compact focus instructions and parallel git worktrees

**Domain**: Headless CI/CD & Session Workflows · **Difficulty**: applied

An engineer is mid-way through a complex API pagination refactor in Claude Code when context approaches 85% full, and simultaneously needs to investigate an urgent production hotfix on main without disturbing uncommitted refactor files. Which combination handles both cleanly?

- **A.** Run /clear in the refactor session to discard all progress and edit the hotfix directly on top of uncommitted refactor changes.
- **B.** Stash nothing, switch branches forcefully with git checkout -f, and reuse the same Claude Code thread for both tasks.
- **C.** Keep working past 100% context in one directory until the CLI errors out.
- **D.** Run /compact with a focus instruction (e.g., '/compact preserve pagination cursor contracts and failing test output') in the refactor session, and open a separate git worktree for an isolated Claude Code session on the hotfix.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Focused /compact retains key invariants while reclaiming context for the ongoing refactor, and an isolated git worktree lets a second Claude Code session tackle the hotfix cleanly with zero file or context cross-contamination.

**Option Breakdown:**
- **A:** Incorrect. Running /clear discards all refactor decisions and progress, requiring the developer to start over.
- **B:** Incorrect. Force checkout stashes nothing and clobbers uncommitted edits across the repository.
- **C:** Incorrect. Working past context limits causes truncation, degradation of reasoning, and eventual session crashes.
- **D:** Correct. Running /compact with a focus instruction preserves key refactor invariants while a separate Git worktree handles hotfixes in parallel.

**Reference:** [Run Parallel Sessions with Worktrees](https://code.claude.com/docs/en/worktrees)

</details>

---

## Ready for the Full Timed Mock Exam?

Practice with timed exam conditions, domain-by-domain scoring (100–1000), and full question banks at **[AICertExams](https://aicertexams.com/)** (20 free questions with no sign-up required).
