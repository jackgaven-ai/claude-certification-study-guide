# Claude Certified Associate – Foundations (CCAO-F v1.1) (CCAO-F) — Free Practice Questions

> **20 free sample scenario questions** with full explanations, option-by-option breakdowns, and official documentation links.
> Want the full timed mock exam experience (100–1000 scaled score, 870+ questions, no sign-up required for the first 20 questions)? Practice online at **[AICertExams](https://aicertexams.com/)**.

- **Track**: CCAO-F (v1.1 (Dec 7, 2026))
- **Passing Score**: 720 / 1000
- **Domains Covered in This Sample**:
  - Output Evaluation and Quality Control (4 questions)
  - Workflow Design and Integration (4 questions)
  - Responsible Use, Data Protection, and Governance (3 questions)
  - Task Definition and Prompting (3 questions)
  - Capability, Model, and Context Selection (3 questions)
  - Configuration and Knowledge Management (3 questions)

---

## Question 1: Detecting fabricated regulatory citations in policy briefs

**Domain**: Output Evaluation and Quality Control · **Difficulty**: scenario

A compliance analyst asks Claude to summarize upcoming state privacy obligations for a retail loyalty program. The draft cites 'State Consumer Data Act Section 412(b)' with an effective date and exact penalty tiers, none of which appear in the reference memos uploaded to the chat. What is the correct next step?

- **A.** Open the official state legislative portal or consult legal counsel to verify whether Section 412(b) exists and matches the stated penalty tiers before including it.
- **B.** Keep the citation because Claude only formats statutory section numbers when they come from verified legal databases.
- **C.** Remove the section number but keep the dollar penalty tiers so the brief remains actionable for executives.
- **D.** Ask Claude in the same thread to confirm its confidence level and retain the clause if it reports 95% or higher.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Exact statutory section numbers and penalty figures absent from uploaded sources are classic hallucination signals. Only verification against authoritative primary legal texts or counsel confirms validity; self-reported confidence is unreliable and keeping unverified penalties still spreads false compliance terms.

**Option Breakdown:**
- **A:** Correct. Consulting primary statutory portals or legal counsel grounds citations in real legal text, preventing penalty hallucination.
- **B:** Incorrect. Assuming Claude only formats verified statutes ignores generative hallucinations on numerical statutory subsections.
- **C:** Incorrect. Retaining hallucinated dollar penalty tiers exposes the company to legal miscalculations and executive misinformation.
- **D:** Incorrect. Asking Claude in-thread to evaluate its own confidence triggers sycophancy rather than objective factual validation.

**Reference:** [Reduce Hallucinations](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)

</details>

---

## Question 2: Applying AI Fluency Delegation across HR hiring stages

**Domain**: Workflow Design and Integration · **Difficulty**: scenario

A recruiting lead maps a hiring workflow for regional store managers: (1) drafting structured interview scorecards from an approved job rubric, (2) summarizing interviewer notes into a standardized comparison grid, and (3) making the final hire/no-hire offer decision. Which delegation model is appropriate?

- **A.** Keep scorecard drafting manual and use Claude only to send rejection emails automatically.
- **B.** Have Claude score candidates directly from unreviewed resumes and issue offers to the top three.
- **C.** Delegate the final hire/no-hire ranking to Claude to eliminate human scheduling delays.
- **D.** Let Claude draft scorecards and standardize interviewer notes with human verification, while keeping the final hiring decision strictly human-retained.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Under AI Fluency Delegation principles, structuring templates and synthesizing notes with human review fit AI assistance, whereas high-stakes, legally regulated employment decisions must remain human-retained.

**Option Breakdown:**
- **A:** Incorrect. Restricting AI solely to automated rejection emails wastes high-value assistance on interview guides and rubric standardization.
- **B:** Incorrect. Scoring unreviewed candidate resumes and issuing automated rejections creates severe algorithmic bias and compliance risks.
- **C:** Incorrect. Delegating final hiring decisions entirely to AI abdicates essential human judgment and accountability in employment.
- **D:** Correct. Drafting scorecards with Claude while reserving final offers for humans exemplifies AI fluency: augment preparation but keep accountability strictly human.

**Reference:** [AI Fluency: Framework and Foundations](https://academy.claude.com/courses/ai-fluency-framework-foundations)

</details>

---

## Question 3: De-identifying indirect and free-text PII before upload

**Domain**: Responsible Use, Data Protection, and Governance · **Difficulty**: scenario

A university financial-aid analyst wants to use Claude to identify common reasons students abandon aid applications. The CSV has columns for Student Name, SSN, Email, Application Status, and a free-text Advisor Notes column where advisors often type family names and phone numbers. What must the analyst do before uploading?

- **A.** Upload the full CSV to a private chat and ask Claude to anonymize the file in step one.
- **B.** Delete only the SSN column because student names are already stored in university directories.
- **C.** Strip all direct identifier columns (Name, SSN, Email), replace student IDs with random tokens, and scrub identifying details from the free-text Advisor Notes locally before uploading.
- **D.** Upload the unedited CSV inside an incognito chat so no personal data leaves the analyst's laptop.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Effective de-identification happens locally before upload and must cover unstructured free-text columns where PII frequently hides. Incognito mode controls retention/memory, not outbound transmission.

**Option Breakdown:**
- **A:** Incorrect. Uploading full PII to cloud chats and asking the model to anonymize transmits sensitive data before redaction occurs.
- **B:** Incorrect. Deleting only SSNs leaves direct student names and student IDs exposed, violating privacy policies.
- **C:** Correct. Client-side scrubbing of direct identifiers and SSNs ensures sensitive PII is never transmitted to cloud model endpoints, fulfilling privacy policy mandates.
- **D:** Incorrect. Incognito mode only prevents local browser history retention and does not sanitize personal data sent to model endpoints.

**Reference:** [Anthropic Privacy Policy](https://www.anthropic.com/legal/privacy)

</details>

---

## Question 4: Supplying missing workplace context and constraints

**Domain**: Task Definition and Prompting · **Difficulty**: applied

An internal communications specialist types: 'Draft a memo about the office move.' Claude returns a generic announcement celebrating a new open-plan headquarters in another city, whereas the actual change is a temporary two-week floor renovation requiring hybrid work for 60 finance staff. Which revision fixes the prompt directly?

- **A.** Paste the company's 2021 annual report without describing the floor renovation.
- **B.** Ask Claude to write five versions of the memo and pick the most enthusiastic one.
- **C.** Specify the exact scope (two-week 4th-floor renovation), affected audience (60 finance staff), required action (remote work schedule and badge access dates), excluded claims (no permanent relocation), word limit, and direct practical tone.
- **D.** Add 'make it very professional and clear' to the end of the original six-word prompt.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Claude cannot infer unstated internal facts. Explicitly providing scope, audience, logistics, exclusions, length, and tone eliminates invented details on the first pass.

**Option Breakdown:**
- **A:** Incorrect. Pasting a 2021 annual report introduces irrelevant financial noise without providing move dates or affected department logistics.
- **B:** Incorrect. Generating five unconstrained versions fails to inject the missing dates, locations, and logistical constraints.
- **C:** Correct. Specifying exact scope, dates, and exclusions supplies the missing factual boundaries, eliminating generic assumptions and misaligned corporate copy.
- **D:** Incorrect. Adding vague adjectives like 'professional and clear' does not supply missing factual parameters like dates or floor numbers.

**Reference:** [Prompting Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

</details>

---

## Question 5: Verifying web-sourced research claims before executive distribution

**Domain**: Output Evaluation and Quality Control · **Difficulty**: applied

A strategy associate uses Claude with web search to assemble a market-entry brief on European EV charging subsidies. Which TWO verification practices protect the brief from subtle factual errors? (Choose 2)

- **A.** Cross-check key figures against a second independent authoritative source when a single blog post or news article is cited.
- **B.** Ask Claude to rewrite the brief in a more cautious tone without checking the underlying links.
- **C.** Treat every link returned by web search as current policy even if the article is three years old.
- **D.** Skip source checks whenever Claude provides more than five inline links in a single paragraph.
- **E.** Click through to the cited government and agency pages to confirm the publication date and that the source actually states the subsidy amount.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Opening primary links confirms both recency and faithful attribution, while cross-checking non-primary articles against authoritative sources prevents repeating stale or misquoted media claims. Link count and cautious wording do not verify facts.

**Option Breakdown:**
- **A:** Correct. Cross-checking figures against independent authoritative sources detects discrepancies and validates numerical claims against primary data.
- **B:** Incorrect. Asking Claude to soften its tone does not verify whether factual market data or cited regulatory percentages are accurate.
- **C:** Incorrect. Search engine results may index outdated drafts or speculation; web links must be verified against current official policy.
- **D:** Incorrect. A high quantity of inline links is not a proxy for source credibility or faithful numerical attribution.
- **E:** Correct. Navigating to primary agency pages confirms domain authority, revision dates, and exact quote fidelity against current regulations.

**Reference:** [Citations](https://platform.claude.com/docs/en/build-with-claude/citations)

</details>

---

## Question 6: Choosing Artifacts for interactive editable workplace deliverables

**Domain**: Capability, Model, and Context Selection · **Difficulty**: applied

A sales-enablement lead wants to create a clean, interactive ROI calculator web page that account executives can preview visually, adjust assumptions on screen, and iterate on side-by-side before sharing internally. Which claude.ai capability fits this task best?

- **A.** Cross-chat memory settings, which automatically render web calculators.
- **B.** Artifacts, which renders interactive HTML/React previews and standalone structured assets side-by-side for live visual iteration.
- **C.** Incognito mode, because incognito adds interactive spreadsheet sliders.
- **D.** Plain-text chat replies copied into a Notepad document.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Artifacts renders self-contained interactive tools, visual diagrams, and formatted documents in a dedicated side-by-side pane built for iterative preview and export.

**Option Breakdown:**
- **A:** Incorrect. Cross-chat memory stores conversational preferences and facts, but does not render interactive client-side web widgets.
- **B:** Correct. Claude Artifacts isolate executable code, interactive charts, and standalone text into a dedicated side-by-side workspace without polluting chat.
- **C:** Incorrect. Incognito mode manages session privacy and local logging, with no impact on UI rendering capabilities.
- **D:** Incorrect. Copying plain text into Notepad loses all interactive spreadsheet formulas, reactive sliders, and visual styling.

**Reference:** [Prompt Engineering Overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)

</details>

---

## Question 7: Choosing static uploads vs live connectors by update frequency

**Domain**: Configuration and Knowledge Management · **Difficulty**: applied

A retail operations team manages two reference assets for store managers: (1) an annual Employee Uniform & Safety Handbook revised once each January, and (2) a live Weekly Promo & Price-Override Tracker in Google Drive updated three times a week. How should these be configured in their Claude Project?

- **A.** Upload a new PDF copy of the Weekly Promo Tracker every morning without deleting previous versions.
- **B.** Connect the annual handbook to live web search and store the promo tracker in personal memory.
- **C.** Upload the stable annual handbook directly into Project knowledge, and link the frequently changing Weekly Promo Tracker through an approved live Google Drive connector.
- **D.** Skip Project configuration and ask store managers to paste both documents into every chat.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Static Project uploads suit stable canonical references, while live connectors keep rapidly changing operational trackers fresh without manual re-uploads or version clutter.

**Option Breakdown:**
- **A:** Incorrect. Uploading daily PDFs manually introduces operational friction and rapidly exhausts Project knowledge storage limits.
- **B:** Incorrect. Connecting static handbooks to web search introduces search noise, while storing fast-changing promotions as static files causes stale data.
- **C:** Correct. Storing stable policies in Project knowledge while querying fast-changing promos via live connectors aligns storage architecture with update cadence.
- **D:** Incorrect. Pasting hundreds of pages into every ad-hoc prompt wastes token budget, increases latency, and degrades response consistency.

**Reference:** [Claude Projects](https://code.claude.com/docs/en/claude-projects)

</details>

---

## Question 8: Using code-executed analysis for multi-sheet financial reconciliation

**Domain**: Output Evaluation and Quality Control · **Difficulty**: applied

A corporate controller uploads a 2,300-row accounts-payable export to calculate vendor spend totals by cost center for an external audit package. When Claude answers in plain chat text, three department subtotals differ from the ERP ledger by $180 to $940. Which action resolves the discrepancy?

- **A.** Accept the plain-text subtotals because variances under $1,000 are immaterial in audit workpapers.
- **B.** Prompt Claude to re-sum the rows slowly in plain text and double-check its carrying digits.
- **C.** Split the CSV into ten screenshots and paste them into chat so Claude can visually read the columns.
- **D.** Run the aggregation through Claude's code-executed analysis tool on the uploaded file, export the computed table, and reconcile the grand total against the ERP control figure.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Plain-text generation estimates arithmetic across thousands of rows rather than executing exact calculations. Code-executed analysis computes programmatic totals directly on the dataset, which should then be tied out to the ERP control total.

**Option Breakdown:**
- **A:** Incorrect. Accepting unverified plain-text arithmetic across 2,300 rows risks compounding accounting discrepancies.
- **B:** Incorrect. Prompting the model to re-sum in plain text remains probabilistic and prone to multi-digit arithmetic hallucination.
- **C:** Incorrect. Screenshotting 2,300 rows across images destroys structured tabular data and introduces optical character recognition errors.
- **D:** Correct. Executing deterministic code analysis (like Python) recalculates row sums mathematically, avoiding generative arithmetic errors on 2,300 rows.

**Reference:** [Code Execution Tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool)

</details>

---

## Question 9: Designing human-in-the-loop checkpoints before irreversible actions

**Domain**: Workflow Design and Integration · **Difficulty**: applied

An accounts-receivable team builds a Claude-assisted workflow that reads overdue invoice logs and drafts personalized payment-reminder emails for enterprise clients. Where must the mandatory human checkpoint be placed?

- **A.** Only after emails have been sent, by reviewing a weekly summary of client complaints.
- **B.** Only when an invoice exceeds $1 million, allowing all smaller reminders to send automatically.
- **C.** No checkpoint is needed if the email template was approved once last year.
- **D.** Before any email is sent externally, so an account owner confirms invoice accuracy, active dispute status, and appropriate tone.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

External client outreach is irreversible and carries relationship risk (such as dunning a client with an open billing dispute). A human approval gate must sit immediately prior to sending.

**Option Breakdown:**
- **A:** Incorrect. Full autonomy without human review for customer billing corrections creates severe regulatory liability and refund errors.
- **B:** Incorrect. Allowing AI to auto-refund high amounts while humans review small amounts reverses prudent risk management.
- **C:** Incorrect. Completely prohibiting AI assistance for drafting customer emails misses massive operational efficiency gains.
- **D:** Correct. Drafting adjustments with Claude while requiring human supervisor approval before disbursement implements human-in-the-loop control for irreversible actions.

**Reference:** [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)

</details>

---

## Question 10: Preventing shadow AI and personal-account data leakage

**Domain**: Responsible Use, Data Protection, and Governance · **Difficulty**: applied

A regional sales manager's company provides an Enterprise Claude workspace with admin governance and zero-training guarantees, but the manager prefers using a free personal account on their home laptop to draft proposals from confidential client RFPs. What governance risk does this create?

- **A.** Personal accounts cannot generate multi-paragraph proposals.
- **B.** None, as long as the manager deletes the chat after copying the proposal text.
- **C.** Confidential client RFP data bypasses enterprise data-protection agreements, audit controls, and retention policies, creating a shadow-AI compliance breach.
- **D.** The only risk is slower formatting speed compared with the Enterprise workspace.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: C**

Processing confidential business or NDA-protected client data in personal consumer accounts bypasses enterprise contractual protections, admin governance, and security controls.

**Option Breakdown:**
- **A:** Incorrect. Committing to never look at personal accounts provides zero technical enforcement or auditing capability.
- **B:** Incorrect. Changing browser themes has zero bearing on data governance, network isolation, or enterprise compliance.
- **C:** Correct. Migrating to an enterprise workspace with SSO, ZDR, and administrative auditing prevents data leakage and enforces corporate acceptable use policies.
- **D:** Incorrect. Using private browsing windows on consumer plans still transmits proprietary customer data through unmanaged personal accounts.

**Reference:** [Anthropic Usage Policy](https://www.anthropic.com/legal/aup)

</details>

---

## Question 11: Using few-shot gold-standard examples to lock structure and tone

**Domain**: Task Definition and Prompting · **Difficulty**: scenario

A brand copywriter repeatedly tells Claude to write product-launch blurbs that are 'crisp, punchy, and human,' yet every draft still sounds formal and bloated. What prompting technique most reliably aligns Claude to the company's actual voice?

- **A.** Write the entire prompt in ALL CAPS so Claude treats tone rules strictly.
- **B.** Tell Claude to avoid using any nouns longer than six letters.
- **C.** Add three more adjectives like 'dynamic, authentic, and modern' to the prompt.
- **D.** Include 2–3 approved past launch blurbs as concrete reference examples alongside explicit length and claim constraints.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Abstract style adjectives are interpreted broadly, whereas concrete few-shot examples directly demonstrate sentence rhythm, level of detail, and brand register.

**Option Breakdown:**
- **A:** Incorrect. Adding exclamations and capitalization does not teach the model structural section boundaries or brand tone.
- **B:** Incorrect. Writing a 500-word essay on style remains abstract and prone to subjective interpretation compared to concrete exemplars.
- **C:** Incorrect. Generating 10 random drafts and picking one does not establish a repeatable, standardized template for future releases.
- **D:** Correct. Providing 2–3 gold-standard launch blurbs demonstrates brand tone and structural constraints by example, aligning generation far better than abstract adjectives.

**Reference:** [Prompting Best Practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices)

</details>

---

## Question 12: Converting ad-hoc personal chats into team-repeatable workflows

**Domain**: Workflow Design and Integration · **Difficulty**: applied

A product operations specialist consistently creates crisp weekly release notes in personal Claude chats, but three teammates struggle to match the structure or accuracy when taking turns. Which TWO workflow changes make the process repeatable across the team? (Choose 2)

- **A.** Remove formatting rules so each teammate develops a distinct release-note style.
- **B.** Move the workflow into a shared Claude Project with persistent formatting instructions and two gold-standard release note examples.
- **C.** Switch every teammate to incognito chats with no shared reference materials.
- **D.** Require teammates to copy the specialist's 20-turn historical chat transcript into a new chat each Friday.
- **E.** Add a short pre-publish verification checklist specifying which engineering ticket fields and customer-facing claims each rotating owner must confirm.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Shared Projects with persistent standards and exemplars establish consistent structure, while an explicit verification checklist ensures every rotating owner performs the same accuracy checks before release.

**Option Breakdown:**
- **A:** Incorrect. Leaving prompt templates in personal chat histories prevents team access, versioning, and shared process improvement.
- **B:** Correct. A shared Project with custom instructions ensures repeatable release notes across the entire team, eliminating reliance on private individual chats.
- **C:** Incorrect. Manually messaging prompt snippets over chat leads to version drift, lost instructions, and inconsistent outputs.
- **D:** Incorrect. Rebuilding prompt instructions from scratch in every chat creates workflow variance and wastes productive time.
- **E:** Correct. Documenting input schemas, gold-standard exemplars, and output rubrics in team runbooks standardizes prompting practices across all squad members.

**Reference:** [Claude Projects](https://code.claude.com/docs/en/claude-projects)

</details>

---

## Question 13: Selecting model tiers and thinking effort by workload complexity

**Domain**: Capability, Model, and Context Selection · **Difficulty**: applied

A consulting team runs two recurring Claude workflows: (1) classifying 120 short workshop feedback sticky notes into five themes in real time during a break, and (2) reconciling conflicting tax, zoning, and capital-budget trade-offs across six dense municipal policy PDFs. How should they select model capabilities?

- **A.** Use the heaviest extended-thinking tier for the quick sticky-note sorting and the lightest tier for the six-document policy trade-off analysis.
- **B.** Run both workloads exclusively on the smallest model regardless of reasoning errors.
- **C.** Randomly alternate models between paragraphs of the policy memo.
- **D.** Use a fast, lightweight tier (such as Haiku or standard Sonnet) for rapid routine categorization, and reserve a higher-capability tier with deeper reasoning (such as Opus or extended thinking) for the complex six-document trade-off synthesis.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Matching model tier and reasoning effort to task complexity preserves speed and budget on high-volume sorting while allocating deep synthesis capacity to multi-document trade-offs.

**Option Breakdown:**
- **A:** Incorrect. Using heavy extended thinking for simple sticky-note sorting dramatically inflates latency and operational cost unnecessarily.
- **B:** Incorrect. Running complex regulatory policy memos on the smallest model risks superficial analysis and omitted statutory requirements.
- **C:** Incorrect. Alternating models randomly between paragraphs creates disjointed reasoning, erratic tone, and broken argumentative flow.
- **D:** Correct. Routing high-volume sorting to fast models (Haiku) while using frontier thinking models for complex memos optimizes speed, cost, and analytical depth.

**Reference:** [Models Overview](https://platform.claude.com/docs/en/models/overview)

</details>

---

## Question 14: Separating persistent Project instructions from per-request prompts

**Domain**: Configuration and Knowledge Management · **Difficulty**: scenario

A recruiting team writes their current Q2 signing-bonus amounts and the name of a single urgent VP Engineering search directly inside their shared Recruiting Project's persistent instructions. Two months later, job postings for entry-level analysts keep mentioning the expired VP signing bonus. What configuration change fixes this?

- **A.** Reserve persistent Project instructions for enduring standards (inclusive language rules, template sections, brand voice) and supply role-specific compensation and hiring details in each per-request prompt.
- **B.** Delete the Recruiting Project every time a role closes and rebuild it from scratch.
- **C.** Move all persistent instructions into personal browser bookmarks.
- **D.** Keep adding every new role's bonus to Project instructions and tell Claude to guess which role applies.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: A**

Persistent Project instructions govern durable cross-task norms, whereas volatile campaign or role specifics belong in individual request prompts so they do not bleed into unrelated future outputs.

**Option Breakdown:**
- **A:** Correct. Storing only evergreen organizational policies in Project instructions while passing transient quarterly bonus numbers in chat prevents instruction rot.
- **B:** Incorrect. Deleting and recreating the team Project every time a role closes creates unnecessary administrative churn and deletes historical context.
- **C:** Incorrect. Storing organizational guidelines in personal browser bookmarks prevents collaborative sharing and team governance.
- **D:** Incorrect. Continuously appending transient role data to Project instructions pollutes future chats with contradictory, obsolete compensation figures.

**Reference:** [Claude Projects](https://code.claude.com/docs/en/claude-projects)

</details>

---

## Question 15: Spotting silent omissions in long-document summaries

**Domain**: Output Evaluation and Quality Control · **Difficulty**: scenario

A procurement manager uploads a 45-page logistics master services agreement and asks Claude for a one-page executive summary of key obligations. The summary reads clearly and covers pricing, delivery timelines, and insurance, but fails to mention a 90-day auto-renewal clause buried on page 38. How should the manager evaluate and improve quality control for future contract reviews?

- **A.** Ask Claude to shorten the summary to half a page so only the most urgent terms appear.
- **B.** Use a structured extraction checklist that explicitly queries high-risk clauses (auto-renewal, liability caps, termination fees) with page or section references, and verify those sections in the source PDF.
- **C.** Switch to a warmer narrative tone so Claude highlights clauses that might surprise leadership.
- **D.** Assume any clause omitted from a one-page summary is boilerplate that carries minimal commercial risk.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Open-ended summarization often drops high-impact clauses buried late in long contracts. Requiring structured extraction against an explicit risk checklist with section references and source spot-checks catches silent omissions.

**Option Breakdown:**
- **A:** Incorrect. Shortening the summary to half a page further compresses content, guaranteeing even more critical clauses are omitted.
- **B:** Correct. Querying high-risk clauses via a structured checklist guides attention and forces explicit extraction of terms buried across 40 pages.
- **C:** Incorrect. Adjusting narrative tone does not alter semantic coverage or prevent omission of legal liability sections.
- **D:** Incorrect. Assuming omitted items are standard boilerplate is dangerous; critical non-standard liabilities are often buried in late sections.

**Reference:** [Prompt Engineering Overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)

</details>

---

## Question 16: Communicating realistic AI capabilities and limits to leadership

**Domain**: Workflow Design and Integration · **Difficulty**: scenario

A Chief Legal Officer asks a legal-operations manager whether Claude can 'review all incoming vendor NDAs automatically next month with zero attorney involvement.' Which response reflects accurate, responsible capability communication?

- **A.** Agree to zero attorney involvement immediately and plan to catch any bad terms during annual renewals.
- **B.** Tell the CLO that Claude is certified by bar associations to approve standard NDAs autonomously.
- **C.** Refuse to evaluate Claude for legal operations because AI cannot guarantee perfection.
- **D.** State that Claude can pre-screen incoming NDAs against the company playbook and flag non-standard clauses to save review time, while noting edge-case/hallucination limits and proposing a measured pilot with attorney sign-off.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Strong stakeholder communication frames concrete assistive value (playbook pre-screening, clause flagging), discloses failure modes transparently, preserves legal accountability, and recommends a measurable pilot.

**Option Breakdown:**
- **A:** Incorrect. Eliminating attorney oversight on legal contracts exposes the enterprise to binding indemnification and liability risks.
- **B:** Incorrect. Claiming Claude is certified by bar associations is factually false and violates legal ethics and regulatory compliance.
- **C:** Incorrect. Blanket refusal to evaluate AI ignores substantial efficiency gains and leads to unmanaged shadow AI adoption.
- **D:** Correct. Using Claude for preliminary NDA issue-spotting while reserving legal sign-off for qualified attorneys accelerates triage while avoiding unauthorized practice.

**Reference:** [Legal Summarization Guide](https://platform.claude.com/docs/en/about-claude/use-case-guides/legal-summarization)

</details>

---

## Question 17: Deciding when to restart a polluted chat vs iterate in-thread

**Domain**: Task Definition and Prompting · **Difficulty**: applied

A product manager has spent 22 turns iterating on a pricing-tier comparison table. Along the way, the team abandoned a freemium tier, changed seat minimums twice, and merged two enterprise plans—yet Claude keeps re-inserting freemium footnotes from turn 3. What is the fastest path to a clean table?

- **A.** Continue correcting the footnotes inside the same thread until Claude stops referencing turn 3.
- **B.** Open a clean new chat with a single consolidated specification containing only the final approved tier structure, seat minimums, and formatting rules.
- **C.** Copy the entire 22-turn transcript into a second chat so Claude remembers the history.
- **D.** Ask Claude to apologize for referencing turn 3 before regenerating.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Long threads filled with superseded decisions anchor the model to outdated context. Restarting with a clean, self-contained specification resolves context drift immediately.

**Option Breakdown:**
- **A:** Incorrect. Continuing in a 22-turn thread full of discarded iterations anchors the model to stale decisions and causes context drift.
- **B:** Correct. Starting a fresh session with consolidated decisions clears conversational baggage and prevents attention dilution caused by 22 turns of discarded drafts.
- **C:** Incorrect. Copying the entire 22-turn transcript into a new session preserves the exact confusion and obsolete context being avoided.
- **D:** Incorrect. Prompting Claude to apologize does not reset conversational context or prevent attention dilution from earlier conflicting turns.

**Reference:** [Prompt Engineering Overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)

</details>

---

## Question 18: Managing cross-chat memory and client isolation

**Domain**: Capability, Model, and Context Selection · **Difficulty**: scenario

An independent PR advisor supports two competing beverage brands. After finishing a confidential product-recall drill for Brand Alpha, the advisor starts a new campaign brainstorm for Brand Beta and notices Claude referencing Brand Alpha's recall messaging style. How should the advisor prevent cross-client memory bleed?

- **A.** Disable web search so Claude cannot remember earlier chats.
- **B.** Use strictly separated per-client Projects or incognito sessions for sensitive client work, and review/prune global memory entries so client-specific details are never stored globally.
- **C.** Keep working in general chat and end every prompt with 'do not mention Brand Alpha.'
- **D.** Rename Brand Alpha to 'Brand 1' inside the same shared thread.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: B**

Cross-chat memory can carry preferences or facts across unrelated sessions. Dedicated client Projects, incognito sessions, and active memory pruning prevent cross-client contamination.

**Option Breakdown:**
- **A:** Incorrect. Disabling web search does not isolate conversational history or prevent cross-chat memory retention.
- **B:** Correct. Using separate Projects or sessions for each client isolates conversational memory, preventing confidential strategy leakage across competing brands.
- **C:** Incorrect. Prompting the model not to mention another brand remains probabilistic and fails strict professional confidentiality standards.
- **D:** Incorrect. Renaming brands within the same thread continues to expose proprietary strategy details in the shared conversation context.

**Reference:** [Claude Projects](https://code.claude.com/docs/en/claude-projects)

</details>

---

## Question 19: Vetting third-party Skills and connectors against security risks

**Domain**: Responsible Use, Data Protection, and Governance · **Difficulty**: scenario

An operations coordinator finds a community-shared Skill and third-party connector that promises to summarize Slack channels and email weekly digests automatically. Before adopting them in a corporate workspace, which TWO governance safeguards apply? (Choose 2)

- **A.** Share company API keys directly inside the chat prompt so the connector works without OAuth.
- **B.** Trust any third-party Skill automatically if its README includes polished screenshots and positive comments.
- **C.** Install them immediately on one employee's executive account to see whether anything unusual happens.
- **D.** Submit both the connector and the third-party Skill for IT/security review to verify publisher authenticity, data handling, and absence of hidden malicious instructions.
- **E.** Enforce least-privilege permissions limited only to approved, non-confidential channels rather than workspace-wide read/write access.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: undefined**

Third-party Skills can embed prompt-injection instructions and unvetted connectors can exfiltrate data. Formal security vetting and least-privilege scoping are mandatory controls.

**Option Breakdown:**
- **A:** Incorrect. Sharing corporate API keys in chat prompts exposes credentials to conversational logs and potential third-party exfiltration.
- **B:** Incorrect. Polished marketing documentation and attractive READMEs do not guarantee underlying code security, data hygiene, or safety.
- **C:** Incorrect. Testing unvetted extensions on executive accounts creates high risk due to elevated corporate permissions and sensitive data exposure.
- **D:** Correct. Formal architecture and security review audits third-party code for prompt injection, data egress vulnerabilities, and unsafe permissions.
- **E:** Correct. Restricting tool scopes to read-only non-sensitive endpoints enforces least privilege, strictly limiting the blast radius of untrusted integrations.

**Reference:** [Skill Authoring Best Practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)

</details>

---

## Question 20: Preventing contradictory citations from outdated knowledge files

**Domain**: Configuration and Knowledge Management · **Difficulty**: scenario

A customer-support Project contains four files named `Return_Policy_2023.pdf`, `Return_Policy_2024.pdf`, `Return_Policy_Draft_v2.docx`, and `Return_Policy_2026_Final.pdf`. Agents report that Claude sometimes quotes a discontinued 60-day return window instead of the current 30-day rule. What is the clean knowledge-management fix?

- **A.** Add a fifth file called `Read_This_First.txt` telling Claude to ignore older files.
- **B.** Keep all four files so agents can see historical policy trends while answering live tickets.
- **C.** Switch to a faster model tier so Claude skips older PDFs.
- **D.** Remove the three superseded and draft files from Project knowledge so only the single authoritative `Return_Policy_2026_Final.pdf` (with a clear effective date) remains active.

<details>
<summary>Show Answer & Explanation</summary>

**Correct Answer: D**

Storing superseded drafts alongside active policies creates retrieval ambiguity and conflicting answers. Maintaining a single canonical current document eliminates version collisions.

**Option Breakdown:**
- **A:** Incorrect. Adding supplementary advisory files creates competing instructions and does not resolve retrieval confusion between contradictory years.
- **B:** Incorrect. Retaining historical draft policies alongside current rules causes the model to cite obsolete terms unpredictably.
- **C:** Incorrect. Switching model tiers does not resolve semantic contradictions present within the retrieved Project documents.
- **D:** Correct. Removing outdated and draft return policies from Project knowledge leaves a single source of truth, preventing contradictory retrieval across years.

**Reference:** [Claude Projects](https://code.claude.com/docs/en/claude-projects)

</details>

---

## Ready for the Full Timed Mock Exam?

Practice with timed exam conditions, domain-by-domain scoring (100–1000), and full question banks at **[AICertExams](https://aicertexams.com/)** (20 free questions with no sign-up required).
