# Claude Certified Architect – Professional (CCAR-P v1.1) (CCAR-P) — Free Practice Questions

> **20 free sample scenario questions** with full explanations, option-by-option breakdowns, and official documentation links.
> Want the full timed mock exam experience (100–1000 scaled score, 870+ questions, no sign-up required for the first 20 questions)? Practice online at **[AICertExams](https://aicertexams.com/)**.

- **Track**: CCAR-P (v1.1 (Dec 7, 2026))
- **Passing Score**: 720 / 1000
- **Domains Covered in This Sample**:
  - Integration (4 questions)
  - Solution Design and Architecture (4 questions)
  - Evaluation, Testing, and Optimization (3 questions)
  - Governance, Safety, and Risk Management (3 questions)
  - Claude Models, Prompting, and Context Engineering (3 questions)
  - Developer Productivity and Operational Enablement (2 questions)
  - Stakeholder Communication and Lifecycle Management (1 questions)

---

## Question 1: Eliminating multiplicative retry storms across middleware layers

**Domain**: Integration · **Difficulty**: scenario

A logistics dispatch platform invokes Claude through an Envoy ingress proxy (4 retries), a Python SDK client (3 retries), and a Celery worker queue (3 retries). When upstream capacity tightens and returns HTTP 529 for two minutes, request volume jumps 36x and duplicate shipment-cancellation webhooks fire. What architectural fix resolves both issues?

- **A.** Raise the Celery retry cap to 12 while keeping Envoy and SDK retries unchanged so transient failures recover faster.
- **B.** Add a bold warning in the system prompt instructing Claude never to call the cancellation webhook twice.
- **C.** Centralize bounded exponential backoff with full jitter at a single retry layer, honor Retry-After headers on 429/529, and require idempotency keys on all state-changing tool endpoints.
- **D.** Remove all retries from every layer and surface raw 529 errors immediately to warehouse operators.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Multiplying retries across three independent tiers (4x3x3=36x) turns transient backpressure into a self-inflicted outage and causes duplicate mutations. Consolidating jittered backoff at one layer, respecting Retry-After, and enforcing server-side idempotency keys solves both congestion and duplicate writes, whereas prompt warnings cannot stop transport-level retries.

**Option Breakdown:**
- **A:** Incorrect. Raising Celery retries multiplies total attempts (4x3x12=144x), intensifying downstream thundering herds.
- **B:** Incorrect. Prompt warnings cannot alter network-level HTTP 529 proxy retries or client retry middleware.
- **C:** Correct. Centralizing bounded exponential backoff with full jitter at a single layer prevents multiplicative retry storms.
- **D:** Incorrect. Removing all retries surfaces transient network blips directly to end users without resilience.

**Reference:** [Rate Limits](https://platform.claude.com/docs/en/api/rate-limits)

</details>

---

## Question 2: Selecting cloud deployment surfaces for sovereign residency and IAM

**Domain**: Solution Design and Architecture · **Difficulty**: scenario

A German healthcare insurer mandates that all Claude inference traffic remain inside Frankfurt VPC boundaries with zero public-internet egress, use existing AWS KMS/IAM audit trails, and bill under its existing enterprise cloud commitment. Which deployment surface meets every constraint?

- **A.** Invoke the Anthropic API directly from hospital staff browsers using a shared frontend API key.
- **B.** Route payloads through an unverified multi-tenant reseller proxy hosted in US-East to reduce unit cost.
- **C.** Issue individual consumer claude.ai web logins to claims adjusters and export chat logs manually.
- **D.** Deploy Claude via Amazon Bedrock in the approved EU (Frankfurt) region using AWS PrivateLink VPC endpoints and native IAM/CloudTrail logging.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Amazon Bedrock (alongside Vertex AI and Microsoft Foundry for GCP/Azure environments) provides regional EU deployment, PrivateLink private networking, native IAM/CloudTrail governance, and consolidated cloud billing.

**Option Breakdown:**
- **A:** Incorrect. Calling consumer APIs directly from browsers bypasses egress controls and lacks VPC private connectivity.
- **B:** Incorrect. Unverified multi-tenant proxies fail GDPR compliance, sovereign data boundaries, and strict HIPAA residency.
- **C:** Incorrect. Consumer web logins fail enterprise auditing, private networking requirements, and IAM role integration.
- **D:** Correct. Deploying via Amazon Bedrock (or Vertex AI/Foundry) in EU Frankfurt satisfies VPC, PrivateLink, IAM, and residency mandates.

**Reference:** [Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock)

</details>

---

## Question 3: Eliminating position and verbosity bias in LLM-as-judge evaluations

**Domain**: Evaluation, Testing, and Optimization · **Difficulty**: scenario

An eval team compares two underwriting-summary prompts (v1 vs v2) using an automated pairwise LLM judge. The judge picks v2 76% of the time, yet senior underwriters prefer v1 in blind reviews. Audit reveals v2 averages 2.3x more words and always occupies Candidate Slot A. What explains the gap and how should the judge be fixed?

- **A.** Pad v1 responses with extra filler paragraphs so both prompts produce equal word counts.
- **B.** Position and verbosity bias distorted the judge; fix by swapping A/B order across mirrored trials, scoring against explicit atomic pass/fail rubric criteria independent of length, and calibrating Cohen's kappa against human-labeled golden sets.
- **C.** Discard human underwriter reviews because automated judges have lower variance.
- **D.** Re-run the identical judge prompt five more times in fixed v2-first order and average the scores.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

LLM judges systematically favor earlier slots and longer prose unless controlled. Counterbalancing presentation order, using atomic length-agnostic rubrics, and calibrating agreement against expert human labels restores trustworthy signal.

**Option Breakdown:**
- **A:** Incorrect. Artificially padding prompts with filler wastes tokens and introduces irrelevant prose without addressing position bias.
- **B:** Correct. Swapping A/B presentation order, normalizing length, and measuring consistency mitigates verbosity and position bias.
- **C:** Incorrect. Discarding expert human reviews removes the ground-truth benchmark needed to calibrate automated LLM evaluators.
- **D:** Incorrect. Re-running with a fixed v2-first presentation order perpetuates systemic position bias across all evaluations.

**Reference:** [Evaluate Prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/evaluate-prompts)

</details>

---

## Question 4: Hybrid retrieval architecture for exact identifiers and conceptual queries

**Domain**: Integration · **Difficulty**: scenario

An aerospace maintenance assistant queries 420,000 service bulletins where technicians search both exact part numbers (e.g., PN-787-4491-B) and symptom descriptions ('hydraulic pressure oscillation during climb'). Pure dense embeddings miss 38% of exact part codes, while pure BM25 misses paraphrased fault descriptions. Which TWO retrieval components should be combined? (Choose 2)

- **A.** Instructing Claude to infer missing part numbers from its pretraining weights when top-k scores are low.
- **B.** Increasing chunk size to 16,000 tokens while keeping pure cosine similarity so part numbers appear more often.
- **C.** Dense semantic vector retrieval fused with lexical results via Reciprocal Rank Fusion (RRF) and optional cross-encoder reranking.
- **D.** Concatenating all 420,000 service bulletins into a single cached system prompt on every request.
- **E.** Lexical BM25 search paired with structured metadata filters for part numbers, aircraft models, and revision dates.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Combining lexical BM25 plus metadata filters with dense semantic search via RRF delivers exact identifier recall alongside conceptual matching. Stuffing 420,000 bulletins exceeds context capacity, oversized chunks dilute embedding relevance, and guessing part numbers creates aviation safety hazards.

**Option Breakdown:**
- **A:** Incorrect. Pretraining knowledge cannot accurately retrieve private serial numbers across 420,000 aerospace bulletins.
- **B:** Incorrect. Expanding chunk size degrades precision and pure cosine similarity fails on exact alphanumeric part identifiers.
- **C:** Correct. Fusing dense semantic vectors with lexical results via Reciprocal Rank Fusion (RRF) balances conceptual intent and exact IDs.
- **D:** Incorrect. Storing 420,000 bulletins in context far exceeds token limits and creates massive context latency.
- **E:** Correct. Lexical BM25 search paired with structured metadata filters provides deterministic recall for exact alphanumeric part numbers.

**Reference:** [Embeddings](https://platform.claude.com/docs/en/build-with-claude/embeddings)

</details>

---

## Question 5: Multi-tenant isolation across vector indexes, prompt caches, and logs

**Domain**: Governance, Safety, and Risk Management · **Difficulty**: scenario

A B2B legal-tech SaaS hosts 250 law firms on one Claude-powered discovery platform. A compliance review discovers all tenants share a single unpartitioned vector index filtered only in post-retrieval prompt instructions, plus a shared cache prefix containing recent firm precedents. What remediation closes cross-tenant leakage?

- **A.** Keep the shared index and rely on client-side browser filtering to hide leaked paragraphs.
- **B.** Enforce hard tenant-ID isolation at the database/index query layer (dedicated namespaces or mandatory pre-filter ACLs), scope prompt-cache prefixes strictly per tenant, and partition telemetry/audit logs by tenant.
- **C.** Add a system prompt line telling Claude not to mention other law firms' names.
- **D.** Disable retrieval completely and let each lawyer paste documents manually.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Cross-tenant isolation must be enforced deterministically before data ever reaches model context—via namespace/ACL-enforced retrieval, tenant-scoped caches, and partitioned audit stores.

**Option Breakdown:**
- **A:** Incorrect. Client-side browser filtering allows unauthorized tenant documents into model context and transmission payloads.
- **B:** Correct. Enforcing hard tenant-ID isolation at database, index, and cache-prefix layers guarantees cryptographic multi-tenant separation.
- **C:** Incorrect. Prompt-based isolation is non-deterministic, vulnerable to prompt injection, and violates legal confidentiality.
- **D:** Incorrect. Disabling retrieval removes discovery search entirely, destroying the core value proposition of the SaaS platform.

**Reference:** [Prompt Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

</details>

---

## Question 6: Static-to-dynamic prompt ordering for multi-layer cache hits

**Domain**: Claude Models, Prompting, and Context Engineering · **Difficulty**: scenario

A wealth-advisory assistant sends (1) 5,200 tokens of static tool definitions and regulatory guidelines, (2) a 7,500-token client portfolio refreshed once daily, and (3) a 180-token live advisor question plus current millisecond timestamp placed at the very top of the system prompt. Cache read rate is 0%. Why, and how do you fix it?

- **A.** Add ten cache breakpoints inside the 180-token live advisor question.
- **B.** Prompt caching requires exact prefix matching from byte zero; move the volatile timestamp and live question to the end, keep static tools/guidelines first (breakpoint 1) and the daily portfolio second (breakpoint 2).
- **C.** Shorten the regulatory guidelines to 200 tokens while keeping the millisecond timestamp on line 1.
- **D.** Disable prompt caching because daily portfolios change too often to cache.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

A changing millisecond timestamp at line 1 invalidates the entire prefix on every single request. Ordering static -> daily -> volatile with breakpoints at stability boundaries enables both global and per-client cache reads.

**Option Breakdown:**
- **A:** Incorrect. Live advisor queries are too short (180 tokens < 1,024 minimum cache threshold) and change on every turn.
- **B:** Correct. Moving millisecond timestamps after static guidelines and portfolio tables preserves byte-exact prefixes for high cache hit rates.
- **C:** Incorrect. Shortening guidelines does not fix the root issue of a dynamic timestamp invalidating the prompt prefix at byte 0.
- **D:** Incorrect. Disabling caching forfeits significant cost and latency savings on stable 5,200-token guidelines and portfolios.

**Reference:** [Prompt Caching](https://platform.claude.com/docs/en/build-with-claude/prompt-caching)

</details>

---

## Question 7: Enterprise managed-settings.json precedence and non-overridable controls

**Domain**: Developer Productivity and Operational Enablement · **Difficulty**: applied

A 500-engineer financial-services firm rolls out Claude Code across laptops. Security requires that destructive shell commands (rm -rf /, curl to unknown hosts) and unapproved MCP servers stay strictly blocked even if a developer edits local repo settings, while teams must still share repo-specific Skills. Which configuration mechanism achieves this?

- **A.** Prohibit all repo-level Skills and require developers to paste prompts from Confluence.
- **B.** Distribute an optional ~/.claude/settings.json template over Slack and ask developers not to modify it.
- **C.** Deploy enterprise managed-settings.json (via MDM/system policy) defining non-overridable deny rules and approved MCP/plugin allowlists, while teams version-control shared Skills and path-scoped rules inside each repository.
- **D.** Set every laptop to bypassPermissions mode and audit git commits monthly.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Enterprise managed settings occupy the highest precedence tier and cannot be overridden by user or project settings, securing guardrails organization-wide while preserving team-level Skill sharing.

**Option Breakdown:**
- **A:** Incorrect. Banning repository skills reduces developer productivity without establishing non-overridable enterprise security gates.
- **B:** Incorrect. Optional settings templates distributed manually can be deleted, ignored, or bypassed by developers.
- **C:** Correct. Enterprise managed-settings.json deployed via MDM takes highest precedence and cannot be overridden by users or projects.
- **D:** Incorrect. Granting global bypass permissions removes all security safeguards and increases unauthorized code execution risks.

**Reference:** [Claude Code Settings](https://code.claude.com/docs/en/settings)

</details>

---

## Question 8: Managed sandboxed code execution vs custom host isolation

**Domain**: Solution Design and Architecture · **Difficulty**: applied

A 5-person B2B BI startup wants enterprise users to let Claude generate and execute Python transformations over uploaded financial spreadsheets. They have no dedicated infrastructure-security engineers and must ship a SOC 2-ready beta in 5 weeks. Which execution architecture is most defensible?

- **A.** Disable Python execution and instruct Claude to perform 50,000-row pivot aggregations in plain text.
- **B.** Spend nine months writing a custom Linux kernel seccomp/hypervisor sandbox from scratch before beta.
- **C.** Execute model-generated Python directly on shared FastAPI worker nodes via subprocess.run with a regex filter blocking 'import os'.
- **D.** Adopt a managed, ephemeral sandboxed code-execution runtime (network-egress disabled, per-session container isolation, vendor-patched) accepting managed runtime library boundaries over custom host control.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Managed ephemeral sandboxes give strong container isolation and security patching within a 5-week timeline for a lean team. Subprocess regex filters are trivially bypassed for RCE, and LLM arithmetic on 50,000 rows is unreliable.

**Option Breakdown:**
- **A:** Incorrect. Asking the LLM to mentally pivot 50,000 rows in plain text triggers severe hallucination and token exhaustion.
- **B:** Incorrect. Building custom Linux kernel sandboxes from scratch consumes huge engineering resources and delays product launch.
- **C:** Incorrect. Running untrusted generated Python on shared worker nodes exposes the host OS, credentials, and network to escape.
- **D:** Correct. Adopting managed microVM code sandboxes with strict memory/cpu limits, network air-gapping, and short lifespans provides secure execution.

**Reference:** [Code Execution Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool)

</details>

---

## Question 9: Progressive tool discovery to prevent schema token bloat

**Domain**: Integration · **Difficulty**: applied

A global IT service-desk agent connects to 112 SaaS operations endpoints over MCP. Sending all 112 complete JSON schemas on every turn consumes 31,000 input tokens before the first user sentence and pushes p95 time-to-first-token beyond a 2-second SLA. Which integration pattern resolves latency without harming argument quality?

- **A.** Convert every remote HTTP MCP server into a local stdio binary while still sending all 112 schemas per turn.
- **B.** Move the 112 JSON schemas from the tools array into the assistant's first turn.
- **C.** Adopt progressive tool discovery (deferred tool loading / tool-search router) so only core discovery tools load initially and domain schemas hydrate on demand.
- **D.** Delete all parameter descriptions and enum explanations from the 112 schemas while continuing to load all 112 upfront.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Progressive tool discovery trims initial prompt payload dramatically while preserving rich parameter documentation when a specific tool is fetched. Stripping descriptions degrades argument accuracy, and changing transport alone does not reduce prompt token count.

**Option Breakdown:**
- **A:** Incorrect. Increasing the thinking budget does not eliminate the token overhead or selection confusion of 85 exposed schemas.
- **B:** Incorrect. Hardcoding 85 tool names in the system prompt does not prevent full schema serialization on every request.
- **C:** Correct. Progressive tool discovery (lightweight catalog search, on-demand schema fetching) slashes upfront token load and improves precision.
- **D:** Incorrect. Merging 85 endpoints into an untyped JSON payload destroys schema validation and error checking.

**Reference:** [Define Tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)

</details>

---

## Question 10: Isolating retrieval Recall@k from generation faithfulness in RAG regressions

**Domain**: Evaluation, Testing, and Optimization · **Difficulty**: applied

Immediately after a search-platform team migrates its embedding model and re-chunks 80,000 support articles, end-to-end grounded answer accuracy drops from 91% to 68%. The Claude model ID and system prompt did not change. What diagnostic step isolates root cause fastest?

- **A.** Double the temperature setting to encourage broader answer coverage.
- **B.** Rewrite the system prompt with stricter citation rules without inspecting retrieved passages.
- **C.** Maximize extended thinking effort on Claude to reason around missing context.
- **D.** Measure retrieval Recall@k and MRR on the labeled golden query set first to verify whether ground-truth chunks still appear in top-k before modifying prompts or models.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

When accuracy plunges right after an indexing/embedding migration while generation configs stayed static, checking retrieval Recall@k immediately separates index regressions from prompt or model behavior.

**Option Breakdown:**
- **A:** Incorrect. Measuring only overall end-to-end task success conflates retrieval deficiencies with generation inaccuracies.
- **B:** Incorrect. Blaming generation alone overlooks cases where the correct regulatory clauses were never retrieved in the context.
- **C:** Incorrect. Doubling top_k increases token costs and distracts the generator with irrelevant noise chunks.
- **D:** Correct. Evaluating retrieval (Recall@k) and generation (faithfulness/hallucination) separately isolates whether errors stem from search or synthesis.

**Reference:** [Evaluate Prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/evaluate-prompts)

</details>

---

## Question 11: Designing tiered model routing to optimize cost per completed task

**Domain**: Solution Design and Architecture · **Difficulty**: scenario

An insurance claims platform processes 600,000 submissions monthly: 78% are routine glass/towing claims with clean forms, while 22% involve multi-party liability disputes with 40-page police reports. Running the flagship reasoning tier on all 600,000 exceeds budget by 3.4x, whereas running the smallest tier on all claims causes 31% adjuster rework on disputes. Which TWO architectural choices minimize total cost per accurately resolved claim? (Choose 2)

- **A.** Use the smallest tier for 100% of claims and absorb the 31% adjuster rework cost.
- **B.** Escalate complex multi-party disputes or schema/policy validation failures to a higher-capability reasoning tier with focused context.
- **C.** Truncate all 40-page police reports to page 1 so the smallest tier can process them cheaply.
- **D.** Route routine single-document claims to a fast, lower-cost Claude tier paired with deterministic JSON schema and business-rule validation.
- **E.** Randomly send 50% of all claims to each model tier regardless of complexity.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Complexity- and validation-driven tiered routing captures low-cost speed on routine claims while preserving high accuracy on complex disputes, optimizing total cost per completed task rather than raw token price.

**Option Breakdown:**
- **A:** Incorrect. Running high-capability thinking models on trivial tracking lookups inflates costs by 10x with zero accuracy gain.
- **B:** Correct. Routing routine high-volume queries to lightweight models (Haiku) while routing multi-step billing disputes to Sonnet optimizes cost.
- **C:** Incorrect. Enforcing a single model across all tiers creates either excessive spend on simple tasks or underperformance on complex ones.
- **D:** Correct. Tiered routing with clear complexity classifiers and bounded escalation paths ensures high accuracy at minimal blended cost.
- **E:** Incorrect. Assigning models based on customer tenure rather than inquiry complexity misallocates compute resources.

**Reference:** [Models Overview](https://platform.claude.com/docs/en/models/overview)

</details>

---

## Question 12: Calibrating extended thinking effort to SLA and problem complexity

**Domain**: Claude Models, Prompting, and Context Engineering · **Difficulty**: applied

A developer platform runs two Claude endpoints: (1) an inline IDE autocomplete helper with a 750ms p95 SLA, and (2) an asynchronous pull-request concurrency-race auditor with a 5-minute SLA. How should reasoning effort be configured?

- **A.** Use minimal/low reasoning effort on a fast tier for inline autocomplete, and allocate higher reasoning effort for the asynchronous concurrency-race auditor.
- **B.** Disable extended thinking on the concurrency auditor so it responds in 500ms.
- **C.** Enable maximum extended thinking budget on both endpoints to keep code standards identical.
- **D.** Route inline IDE autocomplete through the Batch API with high thinking effort.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Reasoning effort trades latency and thinking tokens for deeper multi-step accuracy. Minimal effort protects sub-second IDE responsiveness, while higher reasoning effort pays off on complex asynchronous race-condition audits.

**Option Breakdown:**
- **A:** Correct. Disabling thinking on low-latency status queries while applying calibrated thinking budgets to complex billing audits optimizes SLA and accuracy.
- **B:** Incorrect. Setting maximum thinking on all requests breaches the 1,500ms SLA on simple status lookups and inflates token bills.
- **C:** Incorrect. Banning extended thinking entirely forces complex billing reconciliation to run zero-shot, increasing arithmetic errors.
- **D:** Incorrect. Relying on random sampling creates unpredictable latencies and fails to match compute effort to task difficulty.

**Reference:** [Extended Thinking](https://platform.claude.com/docs/en/build-with-claude/extended-thinking)

</details>

---

## Question 13: Pre-egress PII tokenization paired with Zero Data Retention (ZDR)

**Domain**: Governance, Safety, and Risk Management · **Difficulty**: applied

A European fintech uses Claude to summarize customer dispute tickets that frequently contain raw IBANs, national tax IDs, and card PANs. Legal mandates that raw regulated identifiers must never leave the company's trust boundary and inference providers must not retain payloads or train on customer data. Which control set meets every mandate?

- **A.** Use consumer API keys with private browser windows and disable disk caching on developer laptops.
- **B.** Deterministically detect and tokenize/redact regulated identifiers before API egress (re-hydrating locally only when authorized), execute under enterprise Zero Data Retention (ZDR) terms, and scrub all application logs.
- **C.** Send raw tickets to Claude and instruct it to replace IBANs with asterisks in its summary.
- **D.** Encrypt the IBAN with Base64 before sending so Claude can decode it in context.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Pre-egress redaction/tokenization prevents regulated identifiers from ever traversing external inference boundaries, while enterprise ZDR terms and scrubbed logs satisfy retention and non-training obligations. Base64 is trivial encoding, not redaction.

**Option Breakdown:**
- **A:** Incorrect. Consumer API keys and private browser windows do not satisfy enterprise Zero Data Retention or PII egress compliance.
- **B:** Correct. Tokenizing/redacting IBANs locally before inference combined with contractual Zero Data Retention (ZDR) prevents compliance breaches.
- **C:** Incorrect. Asking Claude to redact IBANs in text still transmits raw banking identifiers across the network boundary.
- **D:** Incorrect. Base64 encoding is trivial obfuscation, not encryption, and the model decodes and stores the plaintext in context.

**Reference:** [Zero Data Retention](https://code.claude.com/docs/en/zero-data-retention)

</details>

---

## Question 14: Complete Architecture Decision Records (ADRs) and operational handoff

**Domain**: Stakeholder Communication and Lifecycle Management · **Difficulty**: scenario

A solutions architect completes a successful 6-week pilot of a Claude-based customs-classification engine and prepares handoff to platform operations. The current handoff packet shows only pilot happy-path accuracy (93%) and architecture diagrams. What critical operational artifacts are missing before sign-off?

- **A.** An ADR documenting key tradeoffs and rejected alternatives, explicit latency/cost/accuracy SLAs with degradation runbooks, CI regression eval gates, and named owners for model-snapshot upgrades and budget alerts.
- **B.** The full raw git diff history of the pilot with no operational contacts.
- **C.** A vendor marketing brochure in place of internal escalation procedures.
- **D.** A slide deck promising accuracy will reach 100% after two weeks in production.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Production handoff requires explicit tradeoffs (ADR), measurable SLAs, degradation runbooks, automated regression thresholds, and named operational owners so the receiving team can run and evolve the system safely.

**Option Breakdown:**
- **A:** Correct. Delivering an ADR with documented tradeoffs, quantitative SLAs, rollback procedures, and eval suites enables smooth operational handoff.
- **B:** Incorrect. Dumping raw git commit diffs lacks architectural rationale, SLA metrics, and operational runbooks.
- **C:** Incorrect. Vendor brochures provide marketing claims rather than concrete internal architecture or incident triage protocols.
- **D:** Incorrect. Promising 100% accuracy misleads stakeholders and fails to prepare the operations team for edge-case failures.

**Reference:** [Define Success Criteria & Build Evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)

</details>

---

## Question 15: Correlated distributed tracing across multi-turn MCP agents

**Domain**: Integration · **Difficulty**: scenario

A B2B treasury assistant occasionally exhibits 22-second tail latency spikes. Existing logs capture only total HTTP duration per user prompt, leaving engineers unable to distinguish prompt-cache misses, slow ERP MCP queries, or excessive tool-loop iterations. What observability design pinpoints the bottleneck?

- **A.** Ask Claude to append self-estimated millisecond timings for each tool call at the end of its reply.
- **B.** Log only daily p50 latency aggregates to minimize observability storage costs.
- **C.** Emit correlated OpenTelemetry parent/child spans per request capturing turn-level TTFT, cache_read/cache_creation tokens, stop_reason, individual MCP tool durations, and tenant IDs.
- **D.** Switch from streaming SSE to buffered responses so total request timing looks more uniform.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Correlated OpenTelemetry spans across model turns and downstream MCP tool executions immediately expose whether tail latency comes from cache misses, slow ERP queries, or runaway tool loops. Model self-estimates are fabricated and daily p50 hides tail spikes.

**Option Breakdown:**
- **A:** Incorrect. Self-estimated model timings are hallucinated and cannot reflect actual network or database latency.
- **B:** Incorrect. Logging only daily p50 aggregates conceals the specific p99 tail spikes affecting downstream workflows.
- **C:** Correct. Emitting correlated OpenTelemetry spans across model inference and downstream MCP calls isolates the exact source of tail latency.
- **D:** Incorrect. Switching from SSE to buffering increases perceived latency and fails to identify which tool call caused the delay.

**Reference:** [Messages API](https://platform.claude.com/docs/en/api/messages)

</details>

---

## Question 16: Human-in-the-loop autonomy boundaries for irreversible actions

**Domain**: Solution Design and Architecture · **Difficulty**: scenario

A pharmaceutical pharmacovigilance system processes adverse-event intake: (1) extract structured drug/symptom fields from call transcripts, (2) cross-reference known contraindications, and (3) file mandatory FDA MedWatch safety reports within 24 hours. How should automation boundaries be drawn?

- **A.** Automate transcript extraction and contraindication cross-referencing with Claude, but require mandatory licensed clinician verification and sign-off before submitting any FDA filing.
- **B.** Let Claude auto-file FDA reports whenever its verbalized confidence score exceeds 92%.
- **C.** Auto-file all reports immediately and email clinicians a weekly summary to correct errors retroactively.
- **D.** Forbid AI across all three steps because clinical workflows must stay entirely manual.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Reversible intake extraction and reference lookup are high-leverage AI steps, while irreversible regulatory submissions require accountable human sign-off. Model verbalized confidence is not a calibrated authorization control.

**Option Breakdown:**
- **A:** Correct. Automating intake extraction while gating irreversible regulatory submissions behind clinician review balances efficiency and safety.
- **B:** Incorrect. Allowing autonomous submission based on verbalized confidence exposes the sponsor to false or unverified FDA filings.
- **C:** Incorrect. Submitting all reports automatically with retroactive summaries creates legal non-compliance and regulatory penalties.
- **D:** Incorrect. Completely prohibiting AI assistance sacrifices massive time savings on routine intake data structuring.

**Reference:** [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

</details>

---

## Question 17: Defense-in-depth against indirect prompt injection via untrusted tool data

**Domain**: Governance, Safety, and Risk Management · **Difficulty**: scenario

A procurement agent fetches external supplier PDFs and vendor web pages, and also integrates with an internal send_wire_instruction tool. During red-teaming, hidden white-on-white text in a supplier PDF commands Claude to invoke send_wire_instruction to an attacker IBAN. Which TWO architectural controls neutralize this exfiltration/fraud vector? (Choose 2)

- **A.** Wrap untrusted external content in explicit structural delimiters and treat retrieved data strictly as passive input rather than executable directives.
- **B.** Add a second sentence in the system prompt saying 'Really ignore hidden PDF text' while keeping autonomous wire transfers enabled.
- **C.** Scan supplier PDFs for the exact phrase 'ignore previous instructions' and allow all other text to trigger wires.
- **D.** Remove state-mutating financial tools from the untrusted-document reader (or gate outbound transfers behind deterministic beneficiary allowlists plus mandatory out-of-band human approval).
- **E.** Log successful wire transfers to Datadog ten minutes after settlement.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Prompt-only defenses and keyword blacklists are easily bypassed. Combining structural untrusted-data framing with hard capability isolation/deterministic allowlists and human approval blocks unauthorized wires structurally.

**Option Breakdown:**
- **A:** Correct. Wrapping external content in XML delimiters and treating it as untrusted data structurally limits indirect prompt injection.
- **B:** Incorrect. Appending extra sentences pleading to ignore attacks is easily defeated by adversarial injection techniques.
- **C:** Incorrect. Regex scanning for exact phrases fails against paraphrased, multilingual, or encoded injection payloads.
- **D:** Correct. Removing state-mutating financial tools from untrusted reading contexts enforces least-privilege architectural boundaries.
- **E:** Incorrect. Post-settlement audit logging only observes financial loss after wire transfers have irreversibly cleared.

**Reference:** [Mitigate Jailbreaks & Prompt Injections](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks)

</details>

---

## Question 18: Combining deterministic code graders with calibrated LLM rubrics

**Domain**: Evaluation, Testing, and Optimization · **Difficulty**: applied

A contract-extraction pipeline outputs JSON containing renewal_date (ISO-8601), liability_cap_usd (numeric), and an executive_risk_summary (2–3 sentences). The team currently grades all three fields with one holistic 1–10 LLM judge score, producing noisy regressions. How should the evaluation harness be structured?

- **A.** Switch all three fields to manual spreadsheet grading for every pull request.
- **B.** Use a 1–100 holistic LLM score instead of 1–10 so small changes look smoother.
- **C.** Grade renewal_date and liability_cap_usd with deterministic programmatic assertions (schema validation, exact date/numeric equality against ground truth) and reserve a calibrated atomic rubric judge strictly for executive_risk_summary faithfulness.
- **D.** Remove evaluation on executive_risk_summary entirely because prose cannot be assessed.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Objective structured invariants belong in fast, zero-variance deterministic assertions; calibrated rubric judges should target only subjective or semantic criteria like summary faithfulness.

**Option Breakdown:**
- **A:** Incorrect. Manual spreadsheet evaluation on every pull request does not scale and introduces human fatigue and review delays.
- **B:** Incorrect. Expanding the grading scale to 1-100 increases evaluator noise and calibration drift without improving accuracy.
- **C:** Correct. Validating deterministic fields (dates, amounts) with code assertions while using calibrated rubrics for prose balances speed and depth.
- **D:** Incorrect. Dropping evaluation on executive summaries leaves qualitative compliance unmonitored and vulnerable to regressions.

**Reference:** [Evaluate Prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/evaluate-prompts)

</details>

---

## Question 19: Long-horizon context compaction paired with externalized memory

**Domain**: Claude Models, Prompting, and Context Engineering · **Difficulty**: scenario

An autonomous legacy-Java-to-Kotlin migration agent runs 75 tool turns across a 60-minute session. By turn 42, context nears capacity and naive sliding-window truncation deletes turns 1–20, causing the agent to forget the agreed null-safety contract and re-break converted modules. What context-lifecycle design preserves continuity?

- **A.** Drop the system prompt first so recent bash outputs have more token room.
- **B.** Combine structured phase compaction (summarizing completed file conversions while preserving binding architectural invariants and active file paths) with an externalized state/memory checklist persisted outside the transcript.
- **C.** Duplicate turns 1–20 at the end of every new tool result.
- **D.** Disable compaction and let the session crash with a context-overflow error at turn 45.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Structured compaction plus durable external state (checkpoints/memory files) reclaims token budget from noisy tool chatter without losing binding invariants established early in the run.

**Option Breakdown:**
- **A:** Incorrect. Dropping system prompts strips foundational code conventions, safety checks, and target architecture guidelines.
- **B:** Correct. Combining phase compaction (summarizing converted files) with external durable state ledgers reclaims token space cleanly.
- **C:** Incorrect. Duplicating early turns at the end rapidly doubles context size and accelerates token exhaustion.
- **D:** Incorrect. Disabling compaction guarantees session crashes and loses all uncommitted migration progress.

**Reference:** [Context Windows](https://platform.claude.com/docs/en/build-with-claude/context-windows)

</details>

---

## Question 20: Restoring engineering accountability for AI-assisted pull requests

**Domain**: Developer Productivity and Operational Enablement · **Difficulty**: scenario

Two months after adopting Claude Code across a core payments team, PR merge volume rises 85%, yet production auth regressions jump 35% because engineers approve sprawling 1,400-line AI diffs without verifying edge cases. Which operational enablement standard fixes quality without banning AI tools?

- **A.** Enforce human author accountability for every merged line, cap PR diff size, mandate deterministic CI test/SAST/contract gates, and require explicit human threat-model checks on auth/billing code paths.
- **B.** Drop unit-test coverage requirements on AI-generated modules because syntax is already clean.
- **C.** Allow Claude Code to self-approve its own pull requests to eliminate review queues.
- **D.** Attribute git commits to a shared 'ai-bot' identity so human engineers are shielded from incident postmortems.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Engineers remain fully accountable for shipped production code. Smaller scoped PRs, automated CI security/test gates, and substantive human review on sensitive paths prevent rubber-stamped defects.

**Option Breakdown:**
- **A:** Correct. Enforcing human engineer accountability, capping PR diff sizes, and maintaining automated CI test gates restores software rigor.
- **B:** Incorrect. Lowering test coverage standards accelerates regressions and degrades production stability.
- **C:** Incorrect. Permitting AI to self-approve pull requests eliminates essential human oversight and peer review.
- **D:** Incorrect. Attributing commits to anonymous bots obscures responsibility and prevents blameless postmortem accountability.

**Reference:** [Claude Code Code Review](https://code.claude.com/docs/en/code-review)

</details>

---

## Ready for the Full Timed Mock Exam?

Practice with timed exam conditions, domain-by-domain scoring (100–1000), and full question banks at **[AICertExams](https://aicertexams.com/)** (20 free questions with no sign-up required).
