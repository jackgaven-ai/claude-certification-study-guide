# Claude Certified Architect – Foundations (CCAR-F) (CCAR-F) — Free Practice Questions

> **20 free sample scenario questions** with full explanations, option-by-option breakdowns, and official documentation links.
> Want the full timed mock exam experience (100–1000 scaled score, 870+ questions, no sign-up required for the first 20 questions)? Practice online at **[AICertExams](https://aicertexams.com/)**.

- **Track**: CCAR-F (v1.0)
- **Passing Score**: 720 / 1000
- **Domains Covered in This Sample**:
  - Agentic Architecture & Orchestration (5 questions)
  - Claude Code Configuration & Workflows (4 questions)
  - Prompt Engineering & Structured Output (4 questions)
  - Tool Design & MCP Integration (4 questions)
  - Context Management & Reliability (3 questions)

---

## Question 1: Agentic loop termination and stop_reason handling

**Domain**: Agentic Architecture & Orchestration · **Difficulty**: scenario

A warranty-claims coordinator loop invokes Claude through the Messages API and keeps iterating until the assistant returns no text. After a billing API upgrade, the agent enters an infinite loop calling lookup_claim repeatedly even after receiving a final summary. Which loop condition fixes this defect cleanly?

- **A.** Continue iterating only while response.stop_reason equals tool_use, and exit when stop_reason is end_turn or when a bounded max-steps guard triggers.
- **B.** Parse the assistant text block for phrases like 'claim complete' and exit the loop whenever that phrase appears in the output.
- **C.** Clear the message history after every second tool call so the model stops repeating earlier lookups.
- **D.** Limit every conversation to exactly three model turns regardless of whether pending tool_use blocks remain unresolved.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Checking response.stop_reason === 'tool_use' paired with a hard iteration cap is the canonical loop boundary for Claude agent harnesses. Parsing free-form text (B) breaks on phrasing variations, while arbitrary turn caps (D) or wiping history (C) drop valid multi-step tool results.

**Option Breakdown:**
- **A:** Correct. Checking response.stop_reason === 'tool_use' combined with a bounded max-steps guard is the canonical termination condition for agentic loops.
- **B:** Incorrect. Parsing unstructured text for heuristics like 'claim complete' is brittle because phrasing varies and it ignores actual tool execution state.
- **C:** Incorrect. Clearing message history drops prior tool outputs and context, preventing Claude from tracking completed steps and causing repeated work.
- **D:** Incorrect. Imposing an arbitrary three-turn limit prematurely aborts legitimate multi-step workflows while leaving unresolved tool calls.

**Reference:** [Implement Tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/implement-tools)

</details>

---

## Question 2: Coordinator and subagent context isolation

**Domain**: Agentic Architecture & Orchestration · **Difficulty**: applied

A financial research coordinator spawns three specialist subagents in parallel to inspect earnings filings, regulatory dockets, and supply-chain alerts. Subagents frequently contradict each other because they inherit the coordinator's 90K-token scratchpad full of unrelated drafts. How should context passing be structured?

- **A.** Run all three analyses inside a single sequential chat turn to avoid spawning separate subagent contexts.
- **B.** Set temperature to zero on all subagents while continuing to broadcast the full parent transcript.
- **C.** Give each subagent a clean context containing only its scoped objective, required input artifacts, and an explicit output schema to return to the coordinator.
- **D.** Pass the entire parent conversation transcript to every subagent so none of them miss background nuance.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Subagents work best with isolated, minimal context scoped to their task and a structured summary contract back to the coordinator. Passing the full 90K transcript (D) causes attention dilution and token bloat, while temperature zero (B) does not remove irrelevant context noise.

**Option Breakdown:**
- **A:** Incorrect. Running all analyses in a single sequential turn creates context contention, eliminates parallel speedups, and risks prompt token exhaustion.
- **B:** Incorrect. Setting temperature to zero reduces randomness but does not clean up or isolate the 90K tokens of irrelevant scratchpad noise.
- **C:** Correct. Providing each subagent with an isolated minimal context and explicit output schema eliminates irrelevant noise and prevents cross-worker hallucinations.
- **D:** Incorrect. Broadcasting the entire 90K parent transcript causes attention dilution, increases latency and token costs, and leads to cross-agent contradictions.

**Reference:** [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

</details>

---

## Question 3: Agent SDK hooks for deterministic enforcement

**Domain**: Agentic Architecture & Orchestration · **Difficulty**: scenario

A procurement agent built on the Claude Agent SDK must never execute issue_purchase_order for amounts over $5,000 without a signed approval token from finance. Prompt instructions already state this rule, yet stress tests show the model occasionally bypasses it when an urgent vendor email arrives. What architectural control enforces the rule deterministically?

- **A.** Repeat the $5,000 limit in uppercase inside both the system prompt and every user message.
- **B.** Add a PreToolUse hook that inspects issue_purchase_order arguments in code and blocks execution whenever amount > 5000 without a verified approval_token.
- **C.** Ask a second Claude call to review the final chat response after issue_purchase_order has already executed.
- **D.** Lower the model's max_tokens budget so it cannot generate large purchase order payloads.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

A PreToolUse hook intercepts tool arguments programmatically before side effects occur, making enforcement deterministic even under prompt pressure. Post-execution review (C) detects damage too late, and repeating prompt text (A) remains probabilistic.

**Option Breakdown:**
- **A:** Incorrect. Repeating prompt instructions in uppercase remains probabilistic and can still be bypassed by adversarial or urgent context.
- **B:** Correct. A PreToolUse hook executes deterministic validation code to inspect parameters and reject unauthorized orders before external side effects occur.
- **C:** Incorrect. Post-execution review evaluates actions after the purchase order has already been executed, failing to prevent irreversible external effects.
- **D:** Incorrect. Lowering max_tokens limits generation length rather than enforcing financial authorization rules, causing malformed tool arguments.

**Reference:** [Agent SDK Hooks](https://code.claude.com/docs/en/agent-sdk/hooks)

</details>

---

## Question 4: Workflow vs autonomous agent selection

**Domain**: Agentic Architecture & Orchestration · **Difficulty**: applied

An insurance team automates quarterly policy renewals that follow a fixed four-stage sequence: extract coverage fields, run an actuarial pricing API, generate a compliance checklist, and archive a PDF. Auditors require identical execution order on every run. Which architecture fits best?

- **A.** A deterministic chained workflow in application code that invokes Claude only at the bounded extraction and checklist steps.
- **B.** An open-ended autonomous agent that chooses its own tools and step order at runtime.
- **C.** A single zero-shot prompt that instructs Claude to simulate the pricing calculation without calling the actuarial API.
- **D.** A swarm of five peer agents negotiating renewal terms via shared memory.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

When step order is fixed and auditable, a deterministic code workflow calling Claude at specific LLM-suited stages outperforms an autonomous agent in predictability, cost, and compliance. An open-ended agent (B) adds unnecessary nondeterminism.

**Option Breakdown:**
- **A:** Correct. A deterministic sequential code pipeline guarantees strict stage ordering and audit compliance, invoking Claude only for targeted extraction and drafting.
- **B:** Incorrect. An open-ended autonomous agent introduces runtime nondeterminism and step ordering variations that violate audit compliance requirements.
- **C:** Incorrect. Zero-shot simulation of pricing calculations bypasses the authoritative actuarial API and risks numerical hallucinations.
- **D:** Incorrect. An agent swarm introduces unnecessary communication overhead, high token costs, and coordination nondeterminism for a fixed sequence.

**Reference:** [Building Agents](https://platform.claude.com/docs/en/agents-and-tools/agent-sdk/building-agents)

</details>

---

## Question 5: Deterministic controls for autonomous treasury payouts

**Domain**: Agentic Architecture & Orchestration · **Difficulty**: scenario

A multi-agent treasury pipeline automates supplier wire disbursements. During red-team testing, a crafted invoice attachment tricked a subagent into invoking submit_wire twice for the same invoice and raising the payout above daily limits. Which TWO architectural controls deterministically block both failure modes? (Choose 2)

- **A.** Require deterministic idempotency keys derived from invoice_id on submit_wire so duplicate invocations are rejected by the payout service.
- **B.** Increase the subagent's extended thinking budget so it double-checks arithmetic before calling tools.
- **C.** Enforce a PreToolUse hook that validates beneficiary allowlists and per-invoice/daily payout caps in code before submit_wire executes.
- **D.** Log all wire transfers to a PostToolUse audit table and send a nightly email digest to finance.
- **E.** Add bold warning text to the system prompt reminding the subagent never to trust amounts inside PDF attachments.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

A PreToolUse hook (C) enforces allowlist and spending caps before money moves, while deterministic idempotency keys (A) prevent duplicate disbursements at the service boundary. System prompt warnings (E) and higher thinking budgets (B) remain probabilistic under prompt injection, and PostToolUse digests (D) only report losses after funds have left.

**Option Breakdown:**
- **A:** Correct. Deterministic idempotency keys derived from invoice_id ensure duplicate payment invocations are rejected by the payout service at the API level.
- **B:** Incorrect. Increasing thinking budget remains probabilistic and does not prevent repeated invocations triggered by adversarial prompt injection.
- **C:** Correct. A PreToolUse hook validates beneficiary allowlists and daily caps in code, deterministically halting execution before submit_wire can fire.
- **D:** Incorrect. PostToolUse audit logs only record transactions after funds have been disbursed, offering no preventive protection against unauthorized wires.
- **E:** Incorrect. System prompt warnings are susceptible to jailbreaks and prompt injection within untrusted invoice attachments.

**Reference:** [Agent SDK Hooks](https://code.claude.com/docs/en/agent-sdk/hooks)

</details>

---

## Question 6: CLAUDE.md hierarchy and team scoping

**Domain**: Claude Code Configuration & Workflows · **Difficulty**: applied

A 40-engineer monorepo has shared build conventions for everyone, stricter SQL migration rules only for the billing service, and individual editor preferences for each developer. Where should each set of instructions live in Claude Code?

- **A.** Move all instructions into git commit hooks because Claude Code ignores nested directory files.
- **B.** Store all three rule sets in ~/.claude/CLAUDE.md and distribute that file over Slack during onboarding.
- **C.** Put everything in a single root CLAUDE.md file and ask developers not to commit their personal sections.
- **D.** Put shared conventions in root CLAUDE.md, billing rules in services/billing/CLAUDE.md (or scoped .claude/rules/), and personal preferences in ~/.claude/CLAUDE.md or CLAUDE.local.md.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Claude Code layers user-level (~/.claude/CLAUDE.md), project-root CLAUDE.md, local untracked CLAUDE.local.md, and directory/path-scoped rules so each team gets shared standards without leaking personal preferences or bloating unrelated workspaces. Putting everything at root (C) creates git merge conflicts and irrelevant context.

**Option Breakdown:**
- **A:** Incorrect. Claude Code fully supports directory-scoped and path-scoped rules; hooks are for executable gates rather than static prose conventions.
- **B:** Incorrect. Distributing local user files manually over chat breaks version control and fails to establish unified team repositories.
- **C:** Incorrect. Putting all rules in root CLAUDE.md causes merge conflicts and exposes personal user overrides across the entire team.
- **D:** Correct. Hierarchical layering—root CLAUDE.md for shared standards, directory/rules for domain logic, and ~/.claude/ or CLAUDE.local.md for user preferences—ensures clean separation.

**Reference:** [Claude Code Memory & CLAUDE.md](https://code.claude.com/docs/en/memory)

</details>

---

## Question 7: Plan mode vs direct execution

**Domain**: Claude Code Configuration & Workflows · **Difficulty**: scenario

An engineer needs to refactor authentication middleware across 18 microservices that share a custom JWT library, with unclear call-site dependencies. What is the lowest-risk Claude Code workflow?

- **A.** Use headless CI mode (-p) with --dangerously-skip-permissions on the main branch.
- **B.** Run in direct auto-edit mode immediately so Claude begins modifying files on the first turn.
- **C.** Start in Plan Mode so Claude inspects call sites, maps dependencies, and produces a reviewable multi-file change plan before any edits occur.
- **D.** Paste all 18 service repositories into a single prompt outside Claude Code and copy-paste the diff back.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Plan Mode restricts Claude to read-only exploration until the architect reviews and approves the dependency map and edit plan—essential for high-blast-radius refactors. Direct auto-edit (B) risks partial, inconsistent edits before dependencies are understood.

**Option Breakdown:**
- **A:** Incorrect. Headless mode with dangerously skipped permissions directly on main risks unverified breaking changes across production services.
- **B:** Incorrect. Direct auto-edit mode modifies files before dependencies are mapped, risking inconsistent edits and broken call sites.
- **C:** Correct. Plan Mode allows Claude Code to explore call sites read-only and generate an approval-ready multi-file plan before applying edits.
- **D:** Incorrect. Copy-pasting 18 repositories into external prompts is error-prone, exceeds token limits, and loses local tooling context.

**Reference:** [Claude Code Workflows](https://code.claude.com/docs/en/common-workflows)

</details>

---

## Question 8: Path-specific rules in .claude/rules/

**Domain**: Claude Code Configuration & Workflows · **Difficulty**: applied

A platform team wants Terraform files under infra/**/*.tf to enforce mandatory state-locking and tag checks whenever Claude Code edits them, without adding Terraform instructions to sessions that only touch React components. Which mechanism achieves this cleanly?

- **A.** Create a custom MCP server solely to serve static Terraform style prose.
- **B.** Add a path-scoped rule file in .claude/rules/terraform.md with YAML frontmatter paths: ['infra/**/*.tf'] so it loads conditionally when matching files are touched.
- **C.** Append 600 lines of Terraform standards to the root CLAUDE.md and instruct Claude to ignore them during frontend work.
- **D.** Require frontend developers to pass --no-claude-md on every CLI invocation.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Files in .claude/rules/ with path globs load conditionally only when matching paths are in scope, keeping frontend contexts lean. Stuffing root CLAUDE.md (C) wastes context tokens on every unrelated task.

**Option Breakdown:**
- **A:** Incorrect. Creating an MCP server solely to host static prose adds unnecessary protocol overhead when native rules files exist.
- **B:** Correct. Path-scoped rules in .claude/rules/ with frontmatter globs load conditionally only when matching files are edited, preserving context space.
- **C:** Incorrect. Bloating root CLAUDE.md with hundreds of lines of infrastructure standards pollutes unrelated frontend sessions and wastes tokens.
- **D:** Incorrect. Requiring CLI flags on every run is error-prone, burdens developers, and fails to enforce automated repository policies.

**Reference:** [Claude Code Settings](https://code.claude.com/docs/en/settings)

</details>

---

## Question 9: Headless Claude Code in CI/CD pipelines

**Domain**: Claude Code Configuration & Workflows · **Difficulty**: scenario

A release pipeline runs Claude Code inside GitHub Actions to classify pull request risk and output structured JSON for downstream merge gates. The pipeline occasionally hangs waiting for interactive permission prompts. Which CLI configuration resolves this safely?

- **A.** Invoke claude -p with --output-format json and an explicit --allowedTools whitelist restricted to read-only inspection commands.
- **B.** Grant unrestricted Bash write access to every PR job so prompts never appear.
- **C.** Pipe 'yes' continuously into an interactive claude terminal session inside the runner.
- **D.** Run claude interactively inside tmux on a self-hosted runner and scrape terminal output.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Headless print mode (-p) combined with --output-format json and a minimal --allowedTools allowlist delivers deterministic machine-readable CI output with least-privilege execution. Unrestricted Bash access (B) exposes CI secrets on untrusted pull requests.

**Option Breakdown:**
- **A:** Correct. Invoking claude -p with --output-format json and an explicit read-only --allowedTools whitelist ensures non-interactive, secure CI execution.
- **B:** Incorrect. Granting unrestricted Bash write access in CI creates severe security vulnerabilities on untrusted pull requests.
- **C:** Incorrect. Piping 'yes' into an interactive session is brittle, bypasses safety guards indiscriminately, and fails to guarantee structured JSON output.
- **D:** Incorrect. Running interactive tmux sessions on self-hosted runners and scraping terminal output is fragile and unsuitable for enterprise CI/CD.

**Reference:** [Claude Code Headless Mode](https://code.claude.com/docs/en/headless)

</details>

---

## Question 10: Explicit rubric criteria over vague adjectives

**Domain**: Prompt Engineering & Structured Output · **Difficulty**: applied

A code-review prompt tells Claude to 'flag important security issues and skip trivial style nits.' Across 50 pull requests, reviewers complain that output severity varies wildly from run to run. What prompt change best stabilizes classification?

- **A.** Switch from a system prompt to putting all instructions inside the final user message.
- **B.** Add 'Be extremely thorough and never miss anything' to the end of the system prompt.
- **C.** Increase max_tokens to 8192 so Claude writes longer explanations for every comment.
- **D.** Replace subjective adjectives with explicit severity definitions, concrete inclusion/exclusion criteria, and 2–3 labeled edge-case examples.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Explicit categorical criteria paired with calibrated few-shot edge cases remove ambiguity around what constitutes a blocking issue versus a nit. Telling the model to 'never miss anything' (B) increases false positives rather than consistency.

**Option Breakdown:**
- **A:** Incorrect. Moving instructions from system prompt to user message does not resolve semantic vagueness or stabilize severity thresholds.
- **B:** Incorrect. Adding hyperbolic directives like 'never miss anything' increases false-positive hallucinations rather than calibration consistency.
- **C:** Incorrect. Increasing max_tokens increases output length and verbosity without defining what qualifies as a high-severity vulnerability.
- **D:** Correct. Providing explicit rubric criteria, clear severity boundaries, and labeled few-shot edge cases directly stabilizes classification decisions.

**Reference:** [Prompting Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

</details>

---

## Question 11: Schema-enforced structured output and validation loops

**Domain**: Prompt Engineering & Structured Output · **Difficulty**: scenario

An invoice-ingestion service parses vendor PDFs into JSON for an ERP ledger. Even with 'return valid JSON only' in the prompt, 4% of responses wrap JSON in markdown fences or omit required tax_rate fields, crashing downstream inserts. What is the most reliable fix?

- **A.** Ask Claude in a second prompt whether its first response looks like valid JSON without checking the schema in code.
- **B.** Strip the first and last lines of every response with a regex before calling JSON.parse.
- **C.** Use schema-enforced structured outputs (or a strict tool schema) with required fields and enums, paired with application-level validation and targeted retry on semantic violations.
- **D.** Add three exclamation marks to 'ONLY OUTPUT RAW JSON' in the prompt.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Schema-constrained structured outputs guarantee syntactic conformance and required keys, while programmatic validation catches domain invariants (like tax math) before ERP writes. Regex stripping (B) breaks whenever valid JSON lacks fences or includes trailing prose.

**Option Breakdown:**
- **A:** Incorrect. Asking Claude in natural language to evaluate its own JSON remains probabilistic and fails to guarantee machine-readable schema compliance.
- **B:** Incorrect. Stripping lines with regex fails when JSON is valid without fences or contains nested code blocks and trailing prose.
- **C:** Correct. Using schema-enforced structured outputs guarantees schema compliance, while application-level validation catches business logic errors.
- **D:** Incorrect. Adding exclamation marks to prompt instructions does not change the probabilistic nature of output formatting or guarantee required keys.

**Reference:** [Structured Output](https://platform.claude.com/docs/en/build-with-claude/structured-output)

</details>

---

## Question 12: Clinical adverse-event extraction accuracy and grounding

**Domain**: Prompt Engineering & Structured Output · **Difficulty**: scenario

A pharmacovigilance team extracts drug dosages, onset dates, and severity grades from clinician narratives into a regulatory database. Audits show two recurring errors: Claude invents onset dates when notes omit them, and severity grades drift when clinicians use informal phrasing. Which TWO changes directly eliminate both defects? (Choose 2)

- **A.** Remove the severity enum from the schema and accept arbitrary free-text descriptions.
- **B.** Define explicit CTCAE severity grading criteria in the system prompt accompanied by 3–4 edge-case few-shot examples mapping informal clinical phrasing to exact enum grades.
- **C.** Make onset_date nullable (string | null) in the strict JSON schema and instruct Claude to return null whenever no date appears in the narrative.
- **D.** Raise temperature to 0.7 so the model produces more flexible interpretations of clinician shorthand.
- **E.** Strip all punctuation from the clinical narrative before sending it to the Messages API.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Allowing onset_date to be nullable with an explicit null instruction (C) eliminates forced fabrication on missing dates, while an explicit grading rubric plus boundary few-shot examples (B) anchors informal phrasing to consistent enum values. Raising temperature (D) increases variance and removing enums (A) breaks downstream standardization.

**Option Breakdown:**
- **A:** Incorrect. Accepting arbitrary free text removes standardized enum boundaries and breaks downstream regulatory database schemas.
- **B:** Correct. Defining explicit severity criteria with boundary few-shot examples anchors ambiguous clinical shorthand to standardized enum grades.
- **C:** Correct. Marking onset_date as nullable with an explicit instruction to return null when missing prevents hallucinated dates.
- **D:** Incorrect. Raising temperature increases stochastic sampling and variance, worsening extraction hallucination and classification drift.
- **E:** Incorrect. Stripping punctuation destroys clinical sentence structure and temporal context needed for onset dates and dosages.

**Reference:** [Prompt Engineering Overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)

</details>

---

## Question 13: Few-shot prompting for ambiguous edge cases

**Domain**: Prompt Engineering & Structured Output · **Difficulty**: applied

A support ticket router classifies customer messages into six billing categories. Accuracy is 94% overall, but drops to 58% when customers mention both a failed payment and a plan cancellation in the same paragraph. What is the highest-leverage prompt refinement?

- **A.** Remove the category descriptions and rely solely on category names.
- **B.** Add a priority tie-breaking rule and 3–4 few-shot examples demonstrating multi-intent messages mapped to the correct primary category.
- **C.** Provide 50 single-intent examples of easy cases to increase training volume in the prompt.
- **D.** Translate the system prompt into bullet points without adding any tie-breaking logic.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Targeted few-shot examples plus an explicit precedence rule directly resolve boundary ambiguity where errors concentrate. Adding 50 trivial examples (C) inflates token cost without teaching multi-intent precedence.

**Option Breakdown:**
- **A:** Incorrect. Removing category descriptions strips semantic context and increases misclassification on overlapping customer intents.
- **B:** Correct. Providing explicit precedence tie-breaking rules and multi-intent few-shot examples directly resolves boundary classification conflicts.
- **C:** Incorrect. Adding 50 trivial single-intent examples inflates token consumption without demonstrating how to resolve complex multi-intent cases.
- **D:** Incorrect. Formatting without adding precedence rules does not teach the model how to resolve competing payment vs cancellation intents.

**Reference:** [Prompting Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

</details>

---

## Question 14: Tool description clarity and parameter disambiguation

**Domain**: Tool Design & MCP Integration · **Difficulty**: scenario

An incident-response agent exposes two tools—query_logs and search_events—whose descriptions both read 'Search system telemetry.' Traces show the model picks the wrong tool 35% of the time and passes natural-language dates instead of ISO-8601 timestamps. What change fixes both issues directly?

- **A.** Rewrite both tool descriptions to contrast exact scope, when NOT to use each tool, and document parameter schemas with ISO-8601 format constraints and examples.
- **B.** Concatenate the full OpenAPI specification of the entire logging platform into the user message.
- **C.** Expose six more specialized telemetry tools so each query type has its own endpoint.
- **D.** Keep the short descriptions and add a retry loop that swaps tools whenever an error occurs.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Claude selects tools and formats arguments primarily from tool names, descriptions, and JSON parameter schemas. Contrasting scope boundaries and stating expected ISO-8601 format eliminates misrouting at selection time, whereas adding more tools (C) worsens selection ambiguity.

**Option Breakdown:**
- **A:** Correct. Clarifying distinct scope, contrasting anti-use boundaries, and defining strict ISO-8601 parameter constraints directly resolves tool mis-selection.
- **B:** Incorrect. Dumping the entire OpenAPI specification floods context with irrelevant endpoints and degrades argument formatting.
- **C:** Incorrect. Adding six additional tools increases semantic overlap and exacerbates selection confusion.
- **D:** Incorrect. A reactive retry loop that swaps tools treats symptoms rather than root causes and wastes latency and API quota.

**Reference:** [Define Tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)

</details>

---

## Question 15: Structured MCP tool errors for self-recovery

**Domain**: Tool Design & MCP Integration · **Difficulty**: applied

A custom MCP server wraps an internal CRM API. When a rate limit or missing field occurs, the server currently returns a generic string 'Request failed.' As a result, the agent immediately abandons recoverable tasks or retries invalid arguments forever. How should the MCP tool report errors?

- **A.** Throw an unhandled exception that terminates the MCP server process on invalid inputs.
- **B.** Return a 400-line raw server stack trace so the model can infer what went wrong.
- **C.** Return an empty HTTP 200 JSON object {} so the model assumes no records matched.
- **D.** Return structured error payloads distinguishing error category (validation vs transient rate limit), retryable flag, and actionable correction guidance.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Structured, compact tool errors tell the agent whether to fix an argument, back off, or escalate. Returning {} (C) silently masquerades errors as empty results, and huge stack traces (B) waste context tokens.

**Option Breakdown:**
- **A:** Incorrect. Hiding the error and returning an empty object prevents the model from understanding why the lookup failed or attempting recovery.
- **B:** Incorrect. Forcing client process termination converts recoverable API errors into total workflow crashes.
- **C:** Incorrect. Retrying indefinitely inside the tool handler blocks the thread and can trigger gateway timeouts during extended outages.
- **D:** Correct. Returning structured error envelopes with error codes, clear messages, and actionable recovery hints enables Claude to adapt or retry intelligently.

**Reference:** [MCP Tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)

</details>

---

## Question 16: Built-in tool selection in Claude Code

**Domain**: Tool Design & MCP Integration · **Difficulty**: applied

A developer configures a coding agent to locate every TypeScript file importing a deprecated billing helper and inspect line-level usages. Which built-in tool pairing is purpose-built for this task?

- **A.** Read every file in the repository sequentially with Read until the helper is found.
- **B.** Write a temporary Python script with Write and execute it via Bash on every turn.
- **C.** Use Glob to narrow files by path pattern and Grep to search content matches, followed by Read on matched files rather than shelling out via Bash.
- **D.** Run Bash with recursive grep and sed pipes for every search and file read.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Glob, Grep, and Read are structured, permission-safe, token-efficient built-in tools for file discovery and inspection. Defaulting to Bash (D) broadens command permissions unnecessarily and produces noisy stdout.

**Option Breakdown:**
- **A:** Incorrect. Requesting a custom MCP server for standard file searching is unnecessary and adds maintenance overhead.
- **B:** Incorrect. Subagents are intended for delegated workflows; simple code searches should utilize built-in tools directly.
- **C:** Correct. Using built-in Glob, Grep, and Read tools provides fast, permission-safe, and token-efficient codebase exploration.
- **D:** Incorrect. Piping shell commands through Bash unnecessarily broadens execution permissions and produces noisy stdout.

**Reference:** [Claude Code Overview](https://code.claude.com/docs/en/overview)

</details>

---

## Question 17: Securing a shared remote MCP server

**Domain**: Tool Design & MCP Integration · **Difficulty**: scenario

An enterprise platform team deploys a shared remote MCP server over Streamable HTTP that wraps HR directory lookup and payroll-adjustment APIs for internal Claude clients. During security review, auditors flag secret leakage in repository configs and privilege escalation by non-HR employees. Which TWO measures resolve both findings? (Choose 2)

- **A.** Rely on each user's system prompt to instruct Claude never to call payroll tools for non-HR employees.
- **B.** Switch the shared multi-tenant company server from HTTP to local stdio so credentials stay inside stdin.
- **C.** Reference credentials via environment variable expansion (${HR_MCP_TOKEN}) in client configs rather than committing plaintext secrets to Git.
- **D.** Authenticate each caller with user-scoped OAuth/bearer tokens and enforce role-based authorization on the MCP server before invoking payroll endpoints.
- **E.** Commit a shared super-admin bearer token in the repository's .mcp.json so every developer connects without setup.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Server-side role-based authorization tied to per-user tokens (D) prevents privilege escalation deterministically, and environment-variable indirection (C) keeps secrets out of versioned .mcp.json files. Shared admin tokens (E) and prompt-only restrictions (A) fail security audits, while stdio (B) only serves local single-machine processes.

**Option Breakdown:**
- **A:** Incorrect. Prompt-based instructions are easily bypassed by prompt injection and do not provide cryptographically secure access control.
- **B:** Incorrect. The stdio transport is limited to local single-machine processes and cannot serve a distributed multi-tenant corporate environment.
- **C:** Correct. Referencing credentials via environment variable expansion (${HR_MCP_TOKEN}) prevents secrets from being committed to Git.
- **D:** Correct. Authenticating callers via OAuth/bearer tokens and enforcing server-side RBAC deterministically prevents privilege escalation.
- **E:** Incorrect. Committing a shared super-admin token grants unrestricted access to all employees and violates least-privilege standards.

**Reference:** [MCP Transports](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)

</details>

---

## Question 18: Tool-output pruning and context window discipline

**Domain**: Context Management & Reliability · **Difficulty**: scenario

A log-investigation agent fetches 120KB JSON payloads from an observability API on each turn. By turn 6, the context window fills with stale raw logs, token costs spike 5x, and the agent loses track of its initial hypothesis. What context strategy fixes this?

- **A.** Keep appending full 120KB payloads and double the model's max_tokens output limit.
- **B.** Shape tool responses to return compact filtered fields and prune or summarize superseded raw tool outputs once key findings are extracted into working notes.
- **C.** Drop the system prompt after turn 3 to free space for raw API payloads.
- **D.** Truncate the first half of the user's original incident ticket on every turn.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Response shaping at the tool boundary plus pruning stale bulky tool outputs preserves reasoning fidelity and controls input cost. Dropping the system prompt (C) or original ticket (D) destroys task constraints and provenance.

**Option Breakdown:**
- **A:** Incorrect. Appending full 120KB payloads on every turn accelerates context exhaustion and increases costs without improving reasoning.
- **B:** Correct. Shaping tool outputs to return only essential fields and pruning superseded logs preserves context fidelity and token budget.
- **C:** Incorrect. Dropping the system prompt strips foundational constraints, output formats, and safety rules.
- **D:** Incorrect. Truncating the original incident ticket destroys the baseline user objective and problem context.

**Reference:** [Context Windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)

</details>

---

## Question 19: Provenance tracking and escalation thresholds

**Domain**: Context Management & Reliability · **Difficulty**: applied

A medical-billing assistant answers policy coverage questions by retrieving payer bulletins. Occasionally two bulletins conflict on effective dates, and the assistant blends both rules into a single confident answer without citing either document. How should reliability be enforced?

- **A.** Require claim-level source citations tied to document IDs and effective dates, and define an explicit escalation rule when retrieved sources conflict or lack coverage.
- **B.** Instruct the model to pick whichever bulletin appears longer and present it decisively.
- **C.** Retry the same prompt three times and return the response with the highest word count.
- **D.** Suppress citations in the final output so answers look shorter for support reps.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Preserving source provenance (document ID + effective date) and escalating on conflicting evidence prevents silent policy fabrication. Picking the longer document (B) or longest answer (C) introduces arbitrary errors in high-stakes workflows.

**Option Breakdown:**
- **A:** Correct. Requiring provenance citations tied to document IDs and effective dates with explicit human escalation prevents confident policy hallucinations.
- **B:** Incorrect. Arbitrarily choosing the longer bulletin has no correlation with legal correctness or recency and leads to regulatory non-compliance.
- **C:** Incorrect. Voting on response word counts is computationally wasteful and fails to resolve factual contradictions.
- **D:** Incorrect. Suppressing citations obscures decision provenance and prevents human auditors from validating policy coverage.

**Reference:** [Citations](https://platform.claude.com/docs/en/build-with-claude/citations)

</details>

---

## Question 20: Error propagation across multi-agent boundaries

**Domain**: Context Management & Reliability · **Difficulty**: applied

In a three-agent underwriting pipeline, the credit-check subagent times out against an external bureau API and returns an empty array []. The parent coordinator treats [] as 'zero credit flags' and auto-approves high-risk applicants. What design change prevents this silent failure?

- **A.** Have the subagent fabricate a placeholder warning string inside the empty array.
- **B.** Increase the coordinator's temperature so it scrutinizes empty arrays more skeptically.
- **C.** Ignore timeouts because external bureau outages are temporary.
- **D.** Return an explicit typed status object distinguishing ok, partial, and failed (with error code and source) so the coordinator halts auto-approval and escalates on incomplete checks.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Distinguishing 'verified empty' from 'lookup failed' via explicit status envelopes stops error states from being misinterpreted as clean passes. Returning [] for both cases creates a classic fail-open reliability defect.

**Option Breakdown:**
- **A:** Incorrect. Fabricating placeholder warning strings pollutes clean data models and introduces parsing errors into downstream systems.
- **B:** Incorrect. Increasing temperature increases sampling randomness rather than solving missing data or communication failure.
- **C:** Incorrect. Ignoring timeouts treats network outages as clean passes, causing high-risk applicants to be erroneously auto-approved.
- **D:** Correct. Returning a typed status object distinguishing ok, partial, and failed allows the coordinator to halt auto-approvals and trigger escalation.

**Reference:** [Building Agents](https://platform.claude.com/docs/en/agents-and-tools/agent-sdk/building-agents)

</details>

---

## Ready for the Full Timed Mock Exam?

Practice with timed exam conditions, domain-by-domain scoring (100–1000), and full question banks at **[AICertExams](https://aicertexams.com/)** (20 free questions with no sign-up required).
