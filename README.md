# CCAR-P practice questions with answers and explanations

10 original practice questions for **CCAR-P: Claude Certified Architect – Professional**, each with the correct answer, a short explanation and links to the official documentation it is based on.

These questions are written from the official skills outline. They are not copied from the real exam and are not a substitute for the official study guide.

## Exam domains

| Domain | Weight |
| --- | --- |
| Solution Design and Architecture | 18% |
| Claude Models, Prompting, and Context Engineering | 13% |
| Integration | 21% |
| Evaluation, Testing, and Optimization | 17% |
| Governance, Safety, and Risk Management | 16% |
| Stakeholder Communication and Lifecycle Management | 7% |
| Developer Productivity and Operational Enablement | 8% |

Always check the current outline on the vendor's exam page before you book: weights and objectives change.

## Questions

Try each question before opening the answer.

### Question 1

*Domain: Stakeholder Communication and Lifecycle Management*

An online learning company's decision record sends every tutoring message to the most capable model tier. The CFO's constraint, missing from the record, is a monthly inference ceiling of 60,000. Measured pilot traffic projects 95,000 per month on that tier. The pilot also found that 70 percent of messages are short definition or formatting questions, on which a smaller tier scored within one point on the team's rubric, while multi-step problem explanations dropped eight points. Which revision should the record adopt?

- **A.** Keep the decision and ask finance to raise the ceiling, recording that tutoring quality cannot be compromised on any message type at all.
- **B.** Record the ceiling and projection, route short questions to the smaller tier, and state the measured one-point loss and the remaining spend risk.
- **C.** Keep the decision and note that model prices tend to fall, so the projected spend will probably come within the ceiling before the next budget cycle.
- **D.** Move all traffic to the smaller tier to stay under the ceiling, and record that the quality difference is negligible across the tutoring product.

<details>
<summary>Show answer</summary>

**Correct answer: B**

The record must state the stakeholder's ceiling, the measured projection that breaks it, and the trade-off taken: routing the easy majority to a smaller tier, as Anthropic's routing pattern describes, at a measured one-point cost, while multi-step explanations stay on the capable tier; any remaining spend risk is stated rather than hidden. Hoping for lower prices leaves the constraint unaddressed. Moving everything ignores the measured eight-point drop, and demanding a higher ceiling ignores the constraint instead of recording a trade-off.

References:
- [Building effective agents](https://www.anthropic.com/research/building-effective-agents)

</details>

### Question 2

*Domain: Developer Productivity and Operational Enablement*

An energy utility's grid-software repositories enforce a GitHub rule that every commit on protected branches must be signed, so that each change can be traced to an accountable key holder. The team starts using the Claude Code GitHub Action, and the commits it pushes are rejected by the rule. One engineer proposes exempting the action from the signing requirement. Which approach keeps the traceability the rule exists for?

- **A.** Enable use_commit_signing or ssh_signing_key on the action, so its commits are signed and appear as verified.
- **B.** Exempt the Claude GitHub App from the signed-commit rule, since Claude's commits already pass through the action's checks.
- **C.** Rely on the Co-Authored-By trailer in each commit message, which already records that Claude helped write the change.
- **D.** Turn off the signed-commit rule for branches that the action creates, and keep it on only for the default branch.

<details>
<summary>Show answer</summary>

**Correct answer: A**

Commits made by Claude through the action are unsigned by default, and the action offers two ways to sign them: GitHub API commit signing with use_commit_signing, or an SSH signing key with ssh_signing_key, whose commits show as verified and attributed to the account that owns the key. That satisfies the rule instead of weakening it. Exempting the app or the action's branches removes the traceability the rule was created for, and a co-author trailer is plain text in the message, not a signature.

References:
- [Claude Code Action security](https://github.com/anthropics/claude-code-action/blob/main/docs/security.md)

</details>

### Question 3

*Domain: Integration*

A law firm's case-law assistant uses contextual embeddings with contextual BM25, takes the top 150 candidates and passes the top 20 to the model. Evaluation shows the decisive precedent is among the 150 candidates in 97% of queries but outside the top 20 in a quarter of them. A test that passed 60 chunks lowered answer accuracy, and the latency budget allows about 400 ms more per query. Which change improves retrieval quality within these limits?

- **A.** Replace contextual BM25 with plain BM25 so that the lexical scores are not diluted by the added context.
- **B.** Score the 150 candidates with a reranking model and pass the 20 it ranks most relevant.
- **C.** Pass the top 60 candidates instead of 20, which brings most of the missed precedents into the context.
- **D.** Pass all 150 candidates to the model so that the decisive precedent is always present in its context.

<details>
<summary>Show answer</summary>

**Correct answer: B**

The precedent is already among the candidates, so the problem is ordering, and a reranking step over the initial 150 that keeps the top 20 fixes it at a small runtime cost that fits the 400 ms budget. Passing 60 was measured to lower accuracy, and passing 150 adds even more distracting material plus cost and latency. Removing context from BM25 undoes a change that improves retrieval.

References:
- [Introducing Contextual Retrieval](https://www.anthropic.com/research/contextual-retrieval)

</details>

### Question 4

*Domain: Solution Design and Architecture*

An asset manager produces a quarterly regulatory filing that must be signed by a named compliance officer, who is personally accountable to the regulator for its content. Preparing it takes three analysts two weeks: pulling positions from five systems, reconciling differences, and drafting the narrative. The officer has two days per quarter for the filing. Which division of work keeps accountability where it must sit while removing most of the effort?

- **A.** Claude pulls, reconciles, drafts and submits the filing under the officer's credential after the officer approves the quarterly template.
- **B.** Claude pulls, reconciles and drafts, listing every unresolved difference and its source; the officer reviews the full filing and signs it.
- **C.** The analysts keep the whole preparation, and Claude checks the finished filing for spelling and formatting before the officer signs it.
- **D.** Claude pulls and drafts the filing, and the officer reviews only the sections Claude marks as low confidence before submitting it.

<details>
<summary>Show answer</summary>

**Correct answer: B**

Accountability for the content rests with the named officer, so the officer must review the whole filing and sign; the preparation, which is where the effort is, can go to Claude, with unresolved differences surfaced so the review is informed. Approving a template does not make the officer accountable for this quarter's numbers, and reviewing only the sections Claude flags lets the model's self-assessment decide what the accountable person sees.

References:
- [Our framework for developing safe and trustworthy agents](https://www.anthropic.com/news/our-framework-for-developing-safe-and-trustworthy-agents)
- [Building effective AI agents](https://www.anthropic.com/research/building-effective-agents)

</details>

### Question 5

*Domain: Integration*

A healthcare software team shares a project .mcp.json in its repository that configures a remote analytics MCP server with a literal bearer token in the Authorization header. Sixty developers and two contractors clone the repository, and the token reads usage data from the team's products. Which change addresses the credential exposure?

- **A.** Base64-encode the token in .mcp.json so that it is no longer readable as plain text anywhere in the repository.
- **B.** Rotate the token, then reference a per-developer variable with ${VAR} expansion or generate it with headersHelper.
- **C.** Replace the token with Bearer ${ANTHROPIC_API_KEY} so that each developer authenticates with a key they already have.
- **D.** Keep the literal token but restrict the repository so that the contractors can no longer clone it.

<details>
<summary>Show answer</summary>

**Correct answer: B**

A token committed to a shared file is already exposed, so it must be rotated; .mcp.json supports ${VAR} expansion so each person supplies the value from their own environment, and headersHelper can generate the header at connect time. Restricting who can clone leaves the token in the repository and its history for sixty people, and Base64 is an encoding anyone can reverse. Claude Code reads its own credentials such as ANTHROPIC_API_KEY as empty in a remote server's headers, precisely to avoid sending them to servers a project names, so that reference would fail and would be the wrong credential anyway.

References:
- [Connect Claude Code to tools via MCP](https://code.claude.com/docs/en/mcp)

</details>

### Question 6

*Domain: Governance, Safety, and Risk Management*

A hospital group drafts discharge summaries with Claude, and a clinician signs each one. The release gate reports 94 percent of summaries complete against a checklist, averaged over 2,000 test cases. A nurse manager notices that summaries for patients who were treated through an interpreter seem to miss medication changes more often. Those patients are about 5 percent of the test set, and the gate has never broken results down by patient group. What should the team do first to evaluate the evidence?

- **A.** Accept the 94 percent result, since a gap in a group that small cannot move the overall completeness score enough to matter for the gate.
- **B.** Replace the checklist with a clinician panel that hand-grades every summary in the test set, to get a more nuanced completeness score.
- **C.** Add an instruction to the prompt asking Claude to double-check medication changes for patients who were treated through an interpreter.
- **D.** Report completeness separately for the interpreter group and the other patients, with enough cases in each to compare the two rates.

<details>
<summary>Show answer</summary>

**Correct answer: D**

An average across all cases can hide a large gap in a small group, which is exactly why a disparity this small cannot move the overall score; the evidence is evaluated by stratifying the metric by group, with enough cases in the minority group to compare rates. Anthropic's bias evaluation notes that averaging across items equally is itself a design choice with limits. A prompt instruction acts before the gap is measured, and hand-grading everything is slower and more expensive without separating the groups.

References:
- [Measuring political bias in Claude](https://www.anthropic.com/research/political-even-handedness)
- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)

</details>

### Question 7

*Domain: Evaluation, Testing, and Optimization*

A hospital network grades patient discharge summaries with an LLM judge that scores clarity from 1 to 5. Nurse reviewers prefer the concise summaries, but the judge's scores rise steadily with word count, and the longer summaries add no fact that the discharge checklist requires. Each summary is scored on its own, and the judge comes from a different model family than the generator. Which change to the judge most directly removes the disagreement?

- **A.** Use a judge from the same family as the generator so that it shares the generator's conventions for clinical writing.
- **B.** State in the rubric that length earns no credit, and score each summary against the checklist facts it must contain.
- **C.** Show each summary twice at different positions in the judge prompt and average the two clarity scores it receives.
- **D.** Cap the generator's max_tokens so that every summary falls in one narrow length band before the judge ever reads it.

<details>
<summary>Show answer</summary>

**Correct answer: B**

Scores that track word count while human reviewers prefer brevity are verbosity bias, and the documented fix is a rubric that tells the judge not to reward length, ideally scored against concrete checkable properties. Capping max_tokens changes the system under test and can cut summaries off, while the judge keeps the same bias. Each summary is graded alone, so there is no position effect to average away, and a same-family judge adds self-preference risk.

References:
- [Eval health checklist (Anthropic claude-api skill)](https://github.com/anthropics/skills/blob/main/skills/claude-api/shared/evals/eval-audit.md)

</details>

### Question 8

*Domain: Claude Models, Prompting, and Context Engineering*

A retailer's order-support agent calls a get_customer_orders tool about four times per conversation. Each call returns the full JSON of every order the customer ever placed, about 6,000 tokens with warehouse metadata, line items and internal IDs, and each result is still in use when the next call is made. Traces show that in 90 % of conversations the agent uses only the status and date of the three most recent orders, and needs order IDs only when it then calls a return tool. Conversations hit the context budget within those four calls. Which change most directly reduces consumption without removing information the agent needs?

- **A.** Cut each tool result to its first 2,000 characters before returning it, without telling the agent the result was cut.
- **B.** Enable tool result clearing so older get_customer_orders results become placeholders once the context passes a threshold.
- **C.** Give the tool filtering and pagination parameters with small defaults and a concise or detailed response option.
- **D.** Add a cache breakpoint after each tool result so that the repeated order data is billed at the cache-read rate.

<details>
<summary>Show answer</summary>

**Correct answer: C**

The tokens come from what the tool returns, so the fix belongs in the tool response: filtering, pagination and a concise versus detailed response format let the agent fetch three recent orders by default and request IDs only when it needs them for a return. Tool result clearing only removes results after they stop being needed, but here every result is still in use when the budget is hit. Silent truncation can drop orders the agent needs without steering it to a narrower query, and caching lowers price, not the context the results occupy.

References:
- [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents)

</details>

### Question 9

*Domain: Claude Models, Prompting, and Context Engineering*

A university rewrites about 50,000 short administrative notices a month into plain language. A clear zero-shot prompt that states the audience, length and tone passes the editors' rubric on 97% of the evaluation set. One proposal adds six example rewrites, about 2,500 extra input tokens per request; another also asks the model to reason step by step in its output before rewriting. Each proposal also scores 97%, and the second triples output tokens. Which technique should the university use?

- **A.** Few-shot prompting plus step-by-step reasoning in the output, to make every rewrite as robust as possible.
- **B.** Structured outputs with a JSON schema for the rewritten notice, so that every rewrite has the same shape.
- **C.** The existing zero-shot prompt, since neither proposal raises the score and both add tokens per call.
- **D.** Few-shot prompting with the six examples, since examples are among the most reliable ways to steer output.

<details>
<summary>Show answer</summary>

**Correct answer: C**

The task is simple and the zero-shot prompt already meets the rubric; the measured alternatives score the same, so they only add input or output tokens on every one of 50,000 calls a month. Examples are a strong steering tool when output is failing, but here nothing is failing, and adding reasoning text or a schema addresses no observed problem in a plain-prose task.

References:
- [Prompt engineering overview](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/overview)
- [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests)

</details>

### Question 10

*Domain: Solution Design and Architecture*

A European tax agency is building a citizen-correspondence assistant on Google Cloud, which it already uses for billing and IAM. Its legal mandate requires inference to stay inside the European Union, and the workload needs the newest Sonnet-class model. The platform team has confirmed three facts: on Google Cloud's Agent Platform, regional endpoints serve only older models while global and multi-region endpoints serve newer ones; the Claude API's inference_geo parameter accepts only us and global today; multi-region endpoints are priced above the global endpoint. Which deployment decision fits?

- **A.** Claude Models on Google Cloud (Google managed) on the eu multi-region endpoint, accepting its price premium.
- **B.** The Claude API directly, with a workspace that restricts inference_geo to its most restrictive allowed value.
- **C.** Claude Models on Google Cloud (Google managed) on a single EU regional endpoint such as europe-west1.
- **D.** Claude Models on Google Cloud (Google managed) on the global endpoint, for maximum availability and the base price.

<details>
<summary>Show answer</summary>

**Correct answer: A**

The eu multi-region endpoint keeps requests within the European Union and serves newer models, so it meets both the residency mandate and the model requirement; the agency accepts a price premium over the global endpoint and less availability than global routing. The global endpoint can send requests to any region, a single regional endpoint serves only older models, and the Claude API's inference_geo offers only us or global, neither of which keeps inference in the EU.

References:
- [Claude Models on Google Cloud (Google managed)](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed)
- [Data residency](https://platform.claude.com/docs/en/manage-claude/data-residency)

</details>

## More practice

- [CCAR-P sample questions on the web](https://www.certifydeck.com/en/certifications/claude-certified-architect-professional/sample-questions), same format with instant feedback.
- [CCAR-P practice test and mock exam](https://www.certifydeck.com/en/certifications/claude-certified-architect-professional): 333 questions across all domains. You can start free without an account.

## About

Maintained by [CertifyDeck](https://www.certifydeck.com/en), where I build these question banks. Found a mistake or an outdated answer? Open an issue and I'll fix it here and in the bank.

Questions and explanations are licensed under [CC BY 4.0](LICENSE). This project is not affiliated with or endorsed by the certification vendor; exam names and codes are trademarks of their owners.
