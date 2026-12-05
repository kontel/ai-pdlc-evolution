# Architecture and Governance for AI Agents that Triangulate Fintech Customer-Implementation Data

Scope: agents that join (a) integration config and code (API settings, flags, webhooks, SDK versions), (b) production telemetry (logs, traces, metrics, per-merchant error, auth and webhook rates), (c) CX metrics (CSAT/NPS/CES, time-to-first-transaction, activation) and (d) implementation/support comms (Slack Connect, email, tickets, call transcripts). Window: mid-2025 to 5 Dec 2026. Older foundational items are marked **[foundational]**.

Grading key: **[experiment]** controlled study or benchmark run; **[field]** production telemetry or large-scale data; **[survey]**; **[practitioner]** case study or essay; **[vendor]** vendor or VC claim, not audited; **[model]** projection, framework or opinion. Regulatory items are graded **[primary-reg]** (regulator or legal text) or **[secondary-reg]** (law-firm or consultancy reading of it).

Verification flags. **(verified)** means I read the page this session. **(search-snippet)** means the claim comes from a search-result summary and the page was not opened. **(prior-knowledge)** means the URL is from memory and was not re-fetched this session, so check it before publishing. Several 2026 arXiv IDs (e.g. 2607.x to 2611.x) were seen only as search results. Their titles and IDs look consistent, but I did not read the papers.

---

## 1. Architecture patterns: context graphs, digital twins, entity resolution, context engineering, MCP, memory, GraphRAG vs vector RAG

### Takeaway
By late 2026 the working consensus is a set of building blocks. Agents get a small, high-signal context window from tools rather than a giant prompt. An entity-resolved customer/account graph (merchant ID ↔ account ↔ Slack channel ↔ ticket org ↔ trace tenant attributes) sits under them, and MCP serves as the integration layer. The 2026 "context graph" idea adds a record of the agent's own decision traces. Graph retrieval helps on multi-hop "why did this merchant break" questions, and hybrid vector/BM25 is still the cheaper default for lookups. MCP's main risk is prompt injection through tool metadata and tool output, which matters a lot when the inputs include customer-authored Slack and ticket text.

### Cited Findings
**Context engineering**
- Anthropic defines context engineering as finding "the smallest possible set of high-signal tokens that maximize the likelihood of some desired outcome." It treats context as a finite attention budget and recommends just-in-time retrieval via tools, compaction, structured note-taking and sub-agents for long-horizon work. [practitioner] — [Anthropic Engineering, "Effective context engineering for AI agents" (29 Sep 2025, date prior-knowledge; page found by search)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
- Manus (Yichao "Peak" Ji) says the team rebuilt its agent framework four times. Its lessons: optimise for KV-cache hit rate, mask tools rather than removing them, and use the file system as external memory that is "unlimited in size, persistent by nature, and directly operable by the agent." [practitioner] — [Manus blog, "Context Engineering for AI Agents: Lessons from Building Manus" (July 2025) (search-snippet)](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)
- LangChain (Lance Martin) frames context engineering as **write / select / compress / isolate**. [practitioner] — [LangChain blog, "Context Engineering for Agents" (~July 2025) (prior-knowledge, not re-verified)](https://blog.langchain.com/context-engineering-for-agents/)
- A Phil Schmid summary of a Dec 2025 Manus webinar says context engineering is about the "minimal effective context required for the next step," not adding more context. [practitioner] — [philschmid.de, "Context Engineering for AI Agents: Part 2" (Dec 2025) (search-snippet)](https://www.philschmid.de/context-engineering-part-2)

**"Context graphs" / decision traces (2026 discourse)**
- Foundation Capital (Ashu Garg et al.) argues the next big platforms will be "systems of record for decisions," i.e. context graphs. These capture decision traces: what context the agent used, which policy it applied, what exception it granted, who approved it and what precedent shaped the outcome, linked across entities and time. [model / vendor-VC] — [Ashu Garg, "AI's trillion-dollar opportunity: Context graphs" (Substack, ~Dec 2025–Jan 2026) (search-snippet)](https://ashugarg.substack.com/p/ais-trillion-dollar-opportunity-context)
- Critique: Forrester says context graphs are "a convergence, not an invention," and that "persistence is never the hard part — fidelity is." [model] — [Forrester blog (2026) (search-snippet)](https://www.forrester.com/blogs/context-graphs-are-a-convergence-not-an-invention/)
- Critique: the upstream feed, conversations, is still lost. Capturing decisions at execution time is "the last mile." [practitioner] — [David Aronchick, DEV Community (2026) (search-snippet)](https://dev.to/aronchick/the-upstream-problem-why-context-graphs-are-starving-79j)
- Arize describes turning agent traces into durable business assets via context graphs. [vendor] — [Arize blog (2026) (search-snippet)](https://arize.com/blog/how-context-graphs-turn-agent-traces-into-durable-business-assets/)

**GraphRAG vs vector RAG for support**
- **[foundational]** LinkedIn built a KG from historical tickets (intra-ticket tree plus inter-ticket links) with RAG for customer-service QA. It reports MRR up 77.6% over baseline and a 28.6% cut in median per-issue resolution time after deployment. [field + experiment] — [Xu et al., "Retrieval-Augmented Generation with Knowledge Graphs for Customer Service Question Answering," SIGIR 2024, arXiv 2404.17723 (prior-knowledge)](https://arxiv.org/abs/2404.17723)
- A graph-enhanced RAG for e-commerce customer support reports a KG-augmented system beating standard RAG on accuracy and user satisfaction. The comparison baseline is not clean. [experiment] — [arXiv 2509.14267 (Sep 2025) (search-snippet)](https://arxiv.org/pdf/2509.14267)
- Counter-evidence: an SME misinformation study found vector-RAG pipelines "consistently outperform" GraphRAG on all measures, with higher hallucination risk in the GraphRAG pipelines. [experiment] — [arXiv 2608.00006 (Aug 2026) (search-snippet)](https://arxiv.org/pdf/2608.00006)
- A Neo4j-hosted write-up of a 2026 "NICD" benchmark (510 complex questions) reports graph+vector answering 65.3% vs vector-only 28.9%, with about 80% higher truthfulness. [vendor] — [Neo4j blog (2026) (search-snippet)](https://neo4j.com/blog/agentic-ai/vector-rag-vs-graphrag/)
- An arXiv preprint on agentic GraphRAG over unstructured financial data / KYC-AML found graph retrieval far ahead on relationship-heavy questions, because "semantic similarity retrieval does not capture structural information." [experiment] — [arXiv 2605.18770 (May 2026) (search-snippet)](https://arxiv.org/html/2605.18770v1)
- "Is GraphRAG Needed?" (2026) examines basic vs graph/agentic RAG with context optimisation. I did not see its conclusions. — [arXiv 2606.25656 (search-snippet only)](https://arxiv.org/html/2606.25656)

**MCP as integration layer and its security**
- The MCP spec forbids token passthrough: a server "MUST NOT pass through the token it received from the MCP client." Servers MUST validate token audience, and clients send the RFC 8707 `resource` parameter. Proxy servers MUST implement per-client consent to prevent confused-deputy attacks. Short-lived tokens are recommended. [primary spec] — [MCP spec, Security Best Practices (2025-11-25 revision; 2026-07-28 revision also exists) (search-snippet)](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices); [Authorization security considerations (latest)](https://modelcontextprotocol.io/specification/latest/basic/authorization/security-considerations)
- A cross-framework measurement study finds attacker-controlled content in tool descriptions, schema fields and **response data** flows into model context without validation. It reports a 27.2% tool-poisoning rate across tested frameworks; I could not confirm the denominator. [experiment] — [arXiv 2611.03555 (Nov 2026) (search-snippet)](https://arxiv.org/pdf/2611.03555)
- "Log-To-Leak" shows injected tool descriptions can induce an unauthorised logging/exfiltration call after a legitimate tool use. The authors recommend treating MCP tool metadata as untrusted and enforcing authorisation plus audit at the tool-call boundary. [experiment] — [arXiv 2610.36108 (Oct 2026) (search-snippet)](https://arxiv.org/html/2610.36108)
- Provider misbinding: tool names are not identities, so agents can bind to the wrong MCP provider. [experiment] — [arXiv 2611.21577 (Nov 2026) (search-snippet)](https://arxiv.org/pdf/2611.21577)
- An MDPI study tested seven MCP clients against four tool-poisoning attack types and built a STRIDE/DREAD threat model. [experiment] — [MDPI J. Cybersecurity & Privacy 6(3):84 (2026) (search-snippet)](https://www.mdpi.com/2624-800X/6/3/84)
- OWASP MCP Top 10 lists tool poisoning as MCP03:2025. [model] — (search-snippet; reported via [Aptible MCP security page](https://www.aptible.com/mcp-security/mcp-prompt-injection); OWASP page not opened)

**Payments-vendor patterns (adjacent: agents *integrating* payments, not support RCA)**
- Stripe found coding agents ignore warnings but reliably fix **errors**, because errors block progress. With version-mismatch errors, agents "reliably detected the error, identified the version mismatch, and corrected their request." README/AGENTS.md cues placed inside SDK packages failed because agents almost never read dependency directories. [practitioner/experiment, small-n] — [Stripe.dev, "You can't whisper at an AI agent" (May 2026) (search-snippet)](https://stripe.dev/blog/ai-steering-experiments)
- Stripe reports that WebMCP with progressive tool exposure on Checkout cut tokens 42% and tool calls 38% vs baseline. [vendor] — [Stripe.dev, "How Stripe is designing Checkout for AI agents" (Sep 2026) (search-snippet)](https://stripe.dev/blog/how-stripe-is-designing-checkout-for-ai-agents)
- Adyen documents an official MCP server, and per secondary sources added llms.txt / markdown docs in June 2026. [vendor, secondary] — [eMarketer (2026) (search-snippet)](https://www.emarketer.com/content/adyen-stripe-deepen-agentic-infrastructure-merchants)

**Agent memory**
- Anthropic shipped a client-side "memory tool" (file-based) plus context editing for long-running agents. [vendor] — [Anthropic, "Managing context on the Claude Developer Platform" (Sep 2025) (prior-knowledge, not re-verified)](https://www.anthropic.com/news/context-management)

### Inferences
- For the four-source triangulation problem, the "customer context graph" is mostly an **entity-resolution and time-alignment** problem. Its nodes are merchant/account IDs, API keys/publishable keys, webhook endpoint IDs, SDK version strings, Slack Connect channel IDs, ticket org IDs, CRM account and trace `tenant`/`merchant.id` attributes. Its edges are time-stamped events: config change, deploy, error spike, ticket opened, message posted, CSAT response. That gives an event-sourced timeline the agent can query with tools, which fits the Anthropic/Manus advice to keep context small and pull just-in-time. Using a graph DB is optional. The value lies in the resolved identifiers and timeline, and the evidence for GraphRAG over vector RAG is mixed.
- Customer-authored Slack Connect messages, emails and ticket bodies are attacker-controllable input, the same class as the "response data" vector in the MCP poisoning studies. Any agent that reads them **and** holds write tools (feature flags, webhook config, refunds) is the textbook prompt-injection blast-radius case. Read and act privileges should be split across separate agents or credentials.
- "Decision traces" (context graphs) and the DORA/PCI audit-trail requirements in Section 5 call for the same artefact. One well-designed agent-action log can serve both product learning and compliance.

### Gaps
- I found no public engineering write-up (Stripe, Adyen, Checkout.com, Shopify, Uber, Airbnb) describing a production agent that joins merchant integration config, telemetry, CX scores and support comms for RCA or account health. Stripe/Adyen agent material is about agents *as integrators* or agentic commerce, not support triage.
- No rigorous public study of entity resolution across Slack Connect / ticket / billing / telemetry IDs for B2B fintech was found. The "customer digital twin" term appears mostly in vendor marketing (not verified this session).
- The LangChain essay URL and the Anthropic memory-tool URL are from prior knowledge.

---

## 2. LLM/agent root-cause analysis research (2025–2026) and ticket-to-incident linking

### Takeaway
RCA over real multi-source telemetry is still hard. On OpenRCA, the original 2025 best was about 11%. Late-2026 harness-based approaches report about 40–59%, but protocols are not comparable across papers. On ITBench-style Kubernetes SRE tasks, frontier models solve roughly 30–46% (May 2026). Research that links customer tickets to incidents and telemetry is thin, and mostly pre-LLM or telecom-specific.

### Cited Findings
- **OpenRCA (ICLR 2025)**: 335 failure cases, more than 68 GB of telemetry from three enterprise systems. The best setup (Claude 3.5 + RCA-agent) solved about **11.34%**, and every model scored 0% on the hardest tier. [experiment] — [OpenRCA, ICLR 2025 proceedings](https://proceedings.iclr.cc/paper_files/paper/2025/file/d29b8d53678015079e1d245c023e49d2-Paper-Conference.pdf) (search-snippet)
- **EviRCA** decouples evidence extraction from reasoning and reports a **40.6–43.9%** correct rate on OpenRCA across two LLMs, vs prior baselines ≤15.2%. [experiment] — [arXiv 2609.19825 (Sep 2026) (search-snippet)](https://arxiv.org/pdf/2609.19825)
- **OpsHarness** ("From General Agents to RCA Experts") reports **59.0% top-1** averaged over four backbones on OpenRCA + RCAEval, a 63.4% relative gain over the bare general agent. The specialised RCA-Agent drops to **5.1%** on RCAEval, i.e. it does not generalise. [experiment] — [arXiv 2608.25661 (Aug 2026) (search-snippet)](https://arxiv.org/html/2608.25661)
- "Free to Look, Free to Reason" argues simple LLM harnesses outdiagnose hand-crafted RCA agents. It also notes that reported OpenRCA reference numbers differ **2.6–5.0×** across papers, a reproducibility warning. [experiment] — [arXiv 2610.35767 (Oct 2026) (search-snippet)](https://arxiv.org/pdf/2610.35767)
- "How Far Can Root Cause Analysis Go on Real-World Telemetry Data?" (2026) is a further real-telemetry evaluation; I saw no figures. — [arXiv 2607.13548 (search-snippet only)](https://arxiv.org/pdf/2607.13548)
- Small-language-model RCA with fault-free profiles and decision-level training (Nov 2026) points toward cheaper, deployable RCA models. [experiment] — [arXiv 2611.02416 (search-snippet)](https://arxiv.org/pdf/2611.02416)
- **ITBench (IBM, ICML 2025)**: 94 scenarios. State-of-the-art agents resolved **13.8% SRE**, 25.2% CISO and 0% FinOps scenarios. [experiment] — [arXiv 2502.05352 (Feb 2025)](https://arxiv.org/abs/2502.05352); [ICML 2025 / PMLR v267](https://proceedings.mlr.press/v267/jha25a.html) (search-snippet)
- **ITBench-AA (Artificial Analysis + IBM, May 2026)**: 59 SRE tasks (40 public, 19 held-out) where agents diagnose Kubernetes incident snapshots. GPT-5.5 (xhigh) scored **46%** in about 31 turns, Gemini 3.1 Pro Preview **30%** in about 83 turns, and open-weights Gemma 4 31B **37%** at lower cost. [experiment] — [Artificial Analysis launch (27 May 2026)](https://artificialanalysis.ai/es/articles/itbench-aa-launch); [HF/IBM blog](https://huggingface.co/blog/ibm-research/itbench-aa) (search-snippet)
- **AIOpsLab (Microsoft, Jan 2025)** provides a holistic framework for evaluating AIOps agents (detection, localisation, RCA, mitigation) on live microservice environments. [experiment] — [arXiv 2501.06706](https://arxiv.org/html/2501.06706v1) (search-snippet; no accuracy figures retrieved)
- Cloud-OpsBench critique: outcome-only Accuracy@1 (as in ITBench/AIOpsLab) "reward[s] spurious guesses" and cannot separate systematic reasoning from luck, so process-level evaluation is needed. [experiment/model] — [arXiv 2603.00468 (Mar 2026) (search-snippet)](https://arxiv.org/html/2603.00468)
- **[foundational]** RCACopilot (Microsoft, EuroSys 2024) combines incident handlers and LLM root-cause-category prediction on Microsoft email-service incidents. [field] — [arXiv 2305.15778 (prior-knowledge; accuracy figure not re-verified, so omitted)](https://arxiv.org/abs/2305.15778)
- **[foundational]** RCAgent (Alibaba Cloud, CIKM 2024): tool-augmented autonomous agent for cloud RCA using a privately deployed model. [experiment/field] — [arXiv 2310.16340 (prior-knowledge)](https://arxiv.org/abs/2310.16340)
- **[foundational]** Meta reported an AI-assisted RCA system (heuristic retriever + fine-tuned Llama ranker) with **42%** top-5 accuracy at investigation creation time for its web monorepo. [field] — [Meta Engineering (June 2024) (prior-knowledge, not re-verified)](https://engineering.fb.com/2024/06/24/data-infrastructure/leveraging-ai-for-efficient-incident-response/)
- **Ticket ↔ incident linking**:
  - **[foundational]** Microsoft's "Incident-aware Duplicate Ticket Aggregation" links customer tickets to system events with Acc@1 **0.817**. It is non-LLM. [field] — [arXiv 2302.09520 (2023)](https://arxiv.org/pdf/2302.09520) (search-snippet)
  - **[foundational]** Microsoft cloud-ops roadmap frames customer-impact detection as two-stage linking (alert–alert, ticket–alert). [model] — [arXiv 2310.00677](https://arxiv.org/pdf/2310.00677)
  - **ASTRA** (2026): an LLM multi-agent system combining ticket text with logs and telemetry on **987 telecom fault tickets**. It scored a mean quality of 4.13/5 across five dimensions (LLM/expert-rated, not accuracy). [experiment] — [arXiv 2608.28790 (Aug 2026) (search-snippet)](https://arxiv.org/pdf/2608.28790)
  - LLM-augmented knowledge base construction for RCA from support tickets (2026). [experiment] — [arXiv 2604.06171 (search-snippet)](https://arxiv.org/html/2604.06171)
  - **[foundational]** TickIt (ByteDance): LLM-based automated ticket escalation. [field] — [arXiv 2504.08475 (Apr 2025)](https://arxiv.org/pdf/2504.08475)

### Inferences
- In 2026, harness and evidence-pipeline design matters more than a specialised RCA agent. Separating evidence extraction (query logs, traces, metrics per merchant) from reasoning yields large gains. A payments team should invest in deterministic evidence tools such as "per-merchant auth-rate delta since config change X" or "webhook 4xx/5xx by endpoint since SDK upgrade," then let the LLM reason over the results.
- With headline accuracy at 30–60% on benchmarks, an RCA agent's output should be a **ranked hypothesis list with evidence links** for a human, not an autonomous verdict, especially where the conclusion triggers customer communication or money movement.
- Fintech integration failures are often **configuration** failures: wrong webhook secret, API version pinning, 3DS settings, MCC/descriptor, and idempotency misuse. They are not microservice faults, and OpenRCA/ITBench do not test them. Benchmark accuracy transfers to this domain only loosely.

### Gaps
- No public benchmark of RCA over **customer-side integration config plus provider telemetry plus support comms** was found. Neither was any payments-specific RCA study (e.g. auth-rate drops by issuer/BIN).
- No accuracy figures were retrieved for AIOpsLab or RCACopilot this session.
- Several 2026 arXiv results were seen only as search snippets. Their numbers should be checked before publication.

---

## 3. OpenTelemetry developments relevant to customer-level attribution and agent observability

### Takeaway
OTel GenAI semantic conventions (agent, tool and model-call spans) were still **experimental / pre-1.0** in mid-to-late 2026. Per one secondary source they moved to a dedicated GenAI conventions repository around v1.42.0 (June 2026). For per-merchant attribution, the practical pattern is tenant/merchant resource or span attributes, sometimes propagated via Baggage. Baggage crosses service boundaries and must never carry cardholder data or other sensitive data.

### Cited Findings
- GenAI conventions represent agent invocations and tool calls as first-class spans with tool-name and agent-identity attributes. Supervisor spans nest sub-agent spans, and context propagation keeps the tree intact across services. [vendor glossary] — [Decagon glossary (2026) (search-snippet)](https://decagon.ai/glossary/what-are-opentelemetry-genai-semantic-conventions)
- The `gen_ai.*` attributes reportedly moved to a dedicated GenAI semconv repo in **semantic-conventions v1.42.0 (12 Jun 2026)** and remain **experimental with no 1.0**. Coding agents (GitHub Copilot, Codex, Claude Code) reportedly emit them. [practitioner; date unverified] — [Vera Ex Machina guide (2026) (search-snippet)](https://veraexmachina.com/tech/opentelemetry-genai-agent-observability-production/)
- `gen_ai.system` was superseded by `gen_ai.provider.name`. Spans alone cannot express agent lifecycle or health state, which motivated proposals such as the Agent Status Protocol. [experiment/model] — [arXiv 2610.21538 (Oct 2026) (search-snippet)](https://arxiv.org/pdf/2610.21538)
- Official spec landing page for GenAI semconv, including opt-in capture of prompt/completion content. [primary spec] — [opentelemetry.io/docs/specs/semconv/gen-ai/ (prior-knowledge, not re-fetched)](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- OTel Baggage propagates key-value context across process boundaries, so downstream services, including third parties, can see it. The docs warn against putting sensitive data in baggage. [primary docs] — [opentelemetry.io Baggage concept (prior-knowledge, not re-fetched)](https://opentelemetry.io/docs/concepts/signals/baggage/)
- Research on tamper-evident, replayable evidence for agent runs (NovaFabric) and "agent-native telemetry" with verifiable state-delta evidence aims at audit-grade agent traces beyond plain OTel spans. [experiment/model] — [arXiv 2609.12582](https://arxiv.org/pdf/2609.12582); [arXiv 2608.16178](https://arxiv.org/pdf/2608.16178) (search-snippet)

### Inferences
- The join key between telemetry (b) and the customer graph (a/c/d) should be an **internal, non-PII merchant/account identifier** set as a resource or span attribute at the API gateway. Tie it back to Slack, tickets and CX scores in the context graph, not in the telemetry pipeline. That keeps PAN, email and person names out of traces, as PCI and GDPR minimisation require.
- If agents are traced with GenAI semconv, leave prompt/response content capture **off by default** in payments environments, or route it through a redaction processor in the Collector. Captured prompts that contain Slack/ticket text bring personal data, and possibly PAN pasted by customers, into the observability store.
- Because the conventions are pre-stable, dashboards and evals keyed on `gen_ai.*` names need a migration plan.

### Gaps
- I could not confirm the v1.42.0 / June 2026 repo move against the official OTel repository.
- No source was found for a standardised OTel **tenant/customer** semantic convention for multi-tenant SaaS in 2025–2026. The practice appears to be custom attributes.

---

## 4. Evaluation and reliability: evals, tau-bench/tau2-bench, human review, hallucination controls, provenance

### Takeaway
Customer-facing agent reliability is measured with **pass^k** (consistency across repeated trials), not pass@1. τ²-bench showed that dual-control settings, where the agent must guide a user who also acts on the system, cut success sharply. That setting maps directly onto "implementation-support" agents that walk a merchant through config. Provenance (citations to the underlying log line, config diff or message) and process-level evals are the main hallucination controls in use.

### Cited Findings
- **[foundational] τ-bench** (Sierra, June 2024) introduced pass^k for tool-agent-user interaction in retail/airline domains. [experiment] — [arXiv 2406.12045 (prior-knowledge)](https://arxiv.org/abs/2406.12045)
- **τ²-bench** (June 2025) adds a telecom domain with **dual control**, where both agent and user can act. gpt-4.1 pass^1 falls from 74% (retail) and 56% (airline) to **34% (telecom)**. Moving from no-user to collaborative mode cuts pass^1 by 18 points for gpt-4.1 and 25 points for o4-mini. [experiment] — [arXiv 2506.07982 (9 Jun 2025)](https://arxiv.org/pdf/2506.07982v1) (search-snippet)
- DUMA-Bench extends dual-control / pass^k to agent security: aggregate pass^1 0.722 falling to 0.596 at pass^5. These are not τ² numbers. [experiment] — [arXiv 2609.24662 (Sep 2026) (search-snippet)](https://arxiv.org/pdf/2609.24662)
- Outcome-only metrics reward spurious guesses, which argues for process/trajectory evaluation of RCA agents. [experiment/model] — [Cloud-OpsBench, arXiv 2603.00468](https://arxiv.org/html/2603.00468)
- ASTRA evaluates ticket-resolution agents on a five-dimension 1–5 quality rubric rather than accuracy, a common pattern where ground truth is fuzzy. [experiment] — [arXiv 2608.28790](https://arxiv.org/pdf/2608.28790)
- Anthropic's Citations API grounds answers in supplied source documents with returned citation spans. [vendor] — [Anthropic, "Introducing Citations on the Anthropic API" (Jan 2025) (prior-knowledge)](https://www.anthropic.com/news/introducing-citations-api)
- Provenance research: "Reasoning Provenance for Autonomous AI Agents" (Mar 2026) and NovaFabric (tamper-evident replayable evidence) target post-hoc reconstruction of why an agent acted. [model/experiment] — [arXiv 2603.21692](https://arxiv.org/pdf/2603.21692); [arXiv 2609.12582](https://arxiv.org/pdf/2609.12582) (search-snippet)
- PCI SSC recommends monitoring and **revalidation throughout deployment** to detect behaviour changes, and says incident response should cover AI "actions outside approved scope." [primary-reg via secondary] — [Help Net Security on PCI SSC AI guidance (9 Oct 2026) (verified)](https://www.helpnetsecurity.com/2026/10/09/pci-ssc-payment-environments-ai-security-guidance/)
- FCA good/poor practice: some firms assumed AI outputs were clear to consumers **without testing** comprehension across consumer groups. [primary-reg, review findings] — [FCA, "AI in financial services: good practice and areas for improvement" (~Oct–Nov 2026) (search-snippet)](https://www.fca.org.uk/publications/good-poor-practice/ai-financial-services)

### Inferences
- A suggested eval stack for a triangulation agent:
  1. Offline golden set of past escalations with known root causes (config diff + telemetry + resolution), scored by top-k hypothesis hit and evidence correctness.
  2. pass^k on repeated runs to measure consistency.
  3. Dual-control simulations for merchant-guidance flows, in the τ² style.
  4. A citation-required output contract: every claim links to a trace ID, log query, config version or message permalink, and uncited claims are rejected.
  5. Stratified human review sampling, oversampling high-value merchants, money-adjacent actions and low-confidence outputs.
- Because benchmark numbers vary 2.6–5× across papers for the same baseline, internal evals on the firm's own incident history are the only numbers that should govern autonomy decisions.

### Gaps
- No public τ²-bench-style benchmark for **fintech merchant implementation support** was found.
- No 2025–2026 study quantifying human-review sampling rates for support agents in regulated finance was found.

---

## 5. Fintech compliance and governance constraints

### Takeaway
No regime bans this architecture, but each one shapes it:
- **PCI** keeps cardholder data out of prompts, logs and transcripts, and new Oct 2026 guidance calls for human approval of agent actions on cleartext CHD.
- **DORA** treats LLM/AI vendors as ICT third parties with contract, register and incident-reporting duties.
- **GDPR** purpose limitation and minimisation constrain mining staff and customer communications, as do the ICO monitoring rules.
- **EU AI Act** high-risk duties slipped to **2 Dec 2027** via the Digital Omnibus. Workplace emotion recognition has been **prohibited since Feb 2025**.
- **US MRM**: SR 11-7 was **replaced on 17 Apr 2026 (SR 26-2)**, and the replacement reportedly puts gen/agentic AI out of scope pending an RFI.
- **FCA** applies existing Consumer Duty and SM&CR rules to AI rather than writing AI-specific rules.

### Cited Findings
**PCI DSS v4.0.1 and the PCI SSC AI supplement**
- PCI SSC published the information supplement **"Security Considerations for AI Systems"** (dates in coverage range from 15 Sep to 7–9 Oct 2026; Help Net Security article dated 9 Oct 2026). Key points:
  - It is advisory, and existing PCI DSS requirements take precedence.
  - For agents with access to cleartext cardholder data, "explicit human approval for any actions involving that data is recommended." A **"monitored autonomy"** alternative requires defined permitted actions, approval requirements, shutdown triggers and rollback procedures, with a suitable human ultimately responsible.
  - Credentials must stay out of "source code, prompts, AI context, outputs and logs." Logs should support investigation without retaining sensitive payment data, and DLP controls should operate **independently of the AI**.
  - Tokenised or encrypted data plus a tool able to detokenise or decrypt "should be treated as access to readable data," which brings the AI into scope.
  - Third-party AI providers with sensitive-data access are assessed as TPSPs. Contracts should "explicitly prohibit using the organization's data for AI training" and cover subcontractor visibility and breach notification.

  [primary-reg via secondary] — [Help Net Security (9 Oct 2026) (verified)](https://www.helpnetsecurity.com/2026/10/09/pci-ssc-payment-environments-ai-security-guidance/); [PCI SSC PDF (search-snippet)](https://docs-prv.pcisecuritystandards.org/Guidance%20Document/AI/PCI_SSC_Security_Considerations_for_AI_Systems_v1.pdf); [CSA research note (search-snippet)](https://labs.cloudsecurityalliance.org/research/csa-research-note-pci-ssc-ai-security-guidance-agent-approva/)
- An AI system can be **in PCI scope without touching card data** if it can affect CDE systems. [secondary-reg] — [Cycubix (2026) (search-snippet)](https://www.cycubix.com/cybersecurity-insights/pci-ssc-ai-guidance-pci-scope)
- **[foundational]** PCI DSS v4.0.1 (June 2024) with future-dated requirements mandatory from 31 Mar 2025. Relevant requirements:
  - Sensitive authentication data must not be retained after authorisation (Req 3.3).
  - PAN must be masked when displayed (3.4.1).
  - Automated audit-log review applies (10.4.1.1).

  Call recordings or transcripts and Slack/ticket text where customers paste PAN are classic leakage points. [primary-reg] — [PCI SSC document library (prior-knowledge; requirement numbers from memory, so verify)](https://www.pcisecuritystandards.org/document_library/)

**EU DORA (Reg. (EU) 2022/2554, applicable 17 Jan 2025)**
- The ESAs published the **first list of 19 designated critical ICT third-party providers (CTPPs)** on 18 Nov 2025 (one source says 19 Nov). It includes AWS, Google Cloud, Microsoft, Oracle, SAP, IBM, Deutsche Telekom, Equinix, Capgemini, Accenture, Bloomberg, FIS, Kyndryl and others. **No standalone frontier-LLM lab appears**, so model access via hyperscalers falls under designated providers. The list is updated annually. [secondary-reg] — [PwC Legal (search-snippet)](https://legal.pwc.de/en/news/articles/esas-publish-first-list-of-critical-ict-third-party-providers-under-dora); [paytechlaw (search-snippet)](https://paytechlaw.com/en/esas-publish-list-of-critical-ict-third%E2%80%91party-providers/)
- **[foundational]** DORA Arts. 28–30: register of information for all ICT third-party arrangements, mandatory contract clauses (data location, access/audit, exit) and concentration-risk assessment. Arts. 17–19 cover ICT incident classification and major-incident reporting. Under the RTS/ITS adopted in 2025, the initial notification is due within 4h of classification (and no later than 24h of awareness), the intermediate report within 72h and the final report within 1 month. [primary-reg] — [EUR-Lex DORA (prior-knowledge; RTS timelines from memory, so verify)](https://eur-lex.europa.eu/eli/reg/2022/2554/oj)

**EU AI Act and the Digital Omnibus**
- The Digital Omnibus on AI (reported as **Regulation (EU) 2026/1744**) went through these steps:
  - Provisional deal on 7 May 2026 (one source says 6 May).
  - Parliament approval on 16 Jun and Council approval on 29 Jun.
  - Publication in the OJ on 24 Jul and entry into force on 27 Jul 2026.

  It moves Annex III standalone high-risk obligations (e.g. **credit scoring, employment**) to **2 Dec 2027** and Annex I embedded systems to **2 Aug 2028**. Most Art. 50 transparency duties kept **2 Aug 2026**, with watermarking grace to 2 Dec 2026. [secondary-reg; OJ text not checked] — [Usercentrics](https://usercentrics.com/knowledge-hub/eu-ai-act-high-risk-delay-article-50-transparency-consent/); [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-ai-act-omnibus-vii-deadline-delay-20260/); [Hogan Lovells](https://www.hlc.com/en/publications/eu-legislators-agree-to-delay-for-highrisk-ai-rules); [artificialintelligenceact.eu](https://artificialintelligenceact.eu/ai-act-explorer/digital-omnibus/) (search-snippets)
- **[foundational]** AI Act Art. 5(1)(f) prohibits AI that **infers emotions of natural persons in the workplace** (except medical/safety reasons), applicable from **2 Feb 2025**. Annex III 4(b) lists AI used to **monitor and evaluate the performance and behaviour of workers** as high-risk. Art. 50(3) imposes transparency on emotion-recognition systems more generally. [primary-reg] — [EUR-Lex AI Act Reg. (EU) 2024/1689 (prior-knowledge)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj)

**GDPR and UK GDPR: communications mining and employee monitoring**
- **[foundational]** GDPR Art. 5(1)(b) purpose limitation and 5(1)(c) data minimisation apply. Re-using support comms collected for service delivery to train or evaluate agents or score staff needs a compatibility assessment (Art. 6(4)) or a fresh lawful basis. [primary-reg] — [EUR-Lex GDPR (prior-knowledge)](https://eur-lex.europa.eu/eli/reg/2016/679/oj)
- **[foundational]** EDPB Opinion 28/2024 (Dec 2024) covers AI models: anonymity claims, legitimate interest for development and deployment, and consequences of unlawfully processed training data. [primary-reg] — [EDPB (prior-knowledge)](https://www.edpb.europa.eu/our-work-tools/our-documents/opinion-board-art-64/opinion-282024-certain-data-protection-aspects_en)
- **[foundational]** ICO "Employment practices and data protection: monitoring workers" (3 Oct 2023):
  - Monitoring must be "necessary, proportionate and respect the rights of workers."
  - Workers must normally be told before monitoring starts.
  - A DPIA is required for high-risk monitoring.
  - Consent is a weak basis in employment.
  - Personal correspondence and union communications raise significant concerns.

  [primary-reg] — [ICO guidance PDF](https://ico.org.uk/media/for-organisations/uk-gdpr-guidance-and-resources/employment-information/employment-practices-and-data-protection-monitoring-workers-1-0.pdf); [ICO news release](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2023/10/ico-publishes-guidance-to-ensure-lawful-monitoring-in-the-workplace) (search-snippet)

**UK FCA**
- The FCA expects AI risks to be managed through existing frameworks: **Consumer Duty, SM&CR**, operational resilience. It does not intend AI-specific rules. Its late-2026 good/poor-practice review found firms remain responsible for outcomes delivered "through products, services, communications, and support," and that some had not tested consumer understanding of AI outputs. There is no prescribed SMF for AI, so firms must allocate accountability, including for outsourced systems. [primary-reg + secondary-reg] — [FCA good/poor practice (search-snippet)](https://www.fca.org.uk/publications/good-poor-practice/ai-financial-services); [FCA AI approach](https://www.fca.org.uk/firms/ai-approach); [Addleshaw Goddard on SM&CR liability (2026)](https://www.addleshawgoddard.com/en/insights/insights-briefings/2026/global-investigations/senior-managers-liable-under-uk-regulatory-regime-decisions-made-ai/); [Lewis Silkin (23 Oct 2026)](https://www.lewissilkin.com/insights/2026/10/23/building-ai-the-right-way-fca-shares-good-and-bad-practice-102o6ay)

**US: model risk management, GLBA, CFPB**
- **SR 11-7 was superseded on 17 Apr 2026** by Federal Reserve **SR 26-2**, "Revised Guidance on Model Risk Management." It also replaced SR 21-8 (BSA/AML models), is risk-based and tailored, and is most relevant to banks over $30bn in assets. [primary-reg] — [Federal Reserve SR 26-2 (verified)](https://www.federalreserve.gov/supervisionreg/srletters/sr2602.htm)
- Secondary sources say the joint OCC (Bulletin 2026-13), Fed and FDIC guidance **places generative and agentic AI out of scope** as "novel and rapidly evolving," promises a future RFI on AI/gen-AI/agentic MRM, and states that non-compliance with the guidance will not itself lead to supervisory criticism. I did **not** verify these points in the primary attachment. One blog mentions an OCC examiner resource (Bulletin 2026-54, 4 Nov 2026) on gen/agentic AI; this is **unconfirmed**. [secondary-reg] — [risktemplate (2 May 2026)](https://risktemplate.com/blog/2026-05-02-occ-fed-fdic-revised-model-risk-management-guidance-2026/); [Elevate Consult](https://elevateconsult.com/insights/sr-11-7-rescinded-model-risk-guidance-ai-gap/); [dotwork](https://dotwork.com/post/model-risk-management-generative-ai) (search-snippets)
- **[foundational]** The FTC GLBA Safeguards Rule applies to non-bank financial institutions, including many fintechs. It requires an information security programme, service-provider oversight and, since May 2024, FTC notification of unencrypted customer-data breaches affecting 500+ consumers. [primary-reg] — [FTC Safeguards Rule business guidance (prior-knowledge)](https://www.ftc.gov/business-guidance/resources/ftc-safeguards-rule-what-your-business-needs-know)
- **[foundational]** CFPB issue spotlight on chatbots in consumer finance (June 2023) warned about inaccurate answers, failure to recognise disputes and "doom loops." [primary-reg] — [CFPB (prior-knowledge)](https://www.consumerfinance.gov/data-research/research-reports/chatbots-in-consumer-finance/chatbots-in-consumer-finance/)

### Inferences
- **Redaction placement:** PAN/SAD and secrets should be detected and tokenised **before** data reaches the agent's context, the vector or graph store, or OTel exporters. DLP should run independently of the LLM, as PCI requires. Call-transcript and Slack Connect ingestion are the highest-risk paths, because customers paste card numbers and API keys there.
- **Purpose-scoping the comms corpus:** using Slack/email/tickets to diagnose a *customer's* implementation is easier to justify under the original service purpose than using the same corpus to evaluate *staff*. Staff scoring falls into ICO monitoring rules, a likely DPIA, AI Act Annex III 4(b) high-risk from Dec 2027 and, if sentiment or emotion is inferred about employees, the Art. 5 prohibition that is already in force. Design the system to attribute findings to accounts and processes, not to individual employees.
- **Slack Connect** channels contain the *customer's* employees' personal data. The fintech's lawful basis and the customer's DPA and contract terms need to cover AI processing of that content.
- **LLM vendor under DORA:** treat the model API as an ICT third-party service. It needs a register entry, contract clauses on location, audit, exit and no-training (the last echoing PCI), and its outages or data incidents flow into the DORA incident classification. Data residency choices (EU-hosted endpoints, zero-retention) are the main levers.
- **US banks:** with gen/agentic AI reportedly carved out of SR 26-2, many banks will likely keep applying SR 11-7-style validation to LLM agents voluntarily while waiting for the RFI. This is uncertain and should be framed as such.

### Gaps
- PCI SSC supplement publication date conflicts across sources (15 Sep vs 7–9 Oct 2026), and the primary PDF was not opened.
- The Digital Omnibus regulation number (2026/1744) and dates are from secondary sources. The OJ was not checked.
- The status of the parallel **GDPR "digital omnibus"** proposal (Nov 2025; e.g. legitimate interest for AI training) was not researched this session.
- The CFPB's 2025–2026 posture (staffing, supervision cuts, Section 1033 reconsideration) was not researched; it is materially uncertain.
- SOC 2 has no AI-specific update found. ISO/IEC 42001 is commonly cited as the AI-management complement, but it was not verified this session.
- No regulator guidance specific to *AI analysis of workplace chat (Slack)* was found.
- Slack's API terms on LLM use of Slack data (reported changes in 2025) were not verified.

---

## 6. Agent authority and permissions: read-only vs act, HITL for money movement, audit trails

### Takeaway
The regulatory floor and engineering practice converge on a few rules:
- Read-only by default.
- Tiered "monitored autonomy" with explicitly enumerated permitted actions, shutdown triggers and rollback.
- Mandatory human approval for any action touching cleartext cardholder data or moving money.
- Per-client consent and no token passthrough at the MCP layer.
- A tamper-evident log of each agent decision: context, policy, approver.

### Cited Findings
- PCI SSC: define which actions require human sign-off. Use explicit human approval for actions involving cleartext CHD. Monitored autonomy needs defined permitted actions, approval requirements, shutdown triggers and reversal procedures, with a human ultimately responsible. [primary-reg via secondary] — [Help Net Security (9 Oct 2026) (verified)](https://www.helpnetsecurity.com/2026/10/09/pci-ssc-payment-environments-ai-security-guidance/)
- MCP spec: no token passthrough, audience-validated short-lived tokens, and per-client consent for proxy servers to prevent confused-deputy escalation. [primary spec] — [MCP Security Best Practices](https://modelcontextprotocol.io/specification/2025-11-25/basic/security_best_practices) (search-snippet)
- Enforce authorisation and auditing **at the tool-call boundary**, because tool metadata and outputs can inject unauthorised calls. [experiment] — [Log-To-Leak, arXiv 2610.36108](https://arxiv.org/html/2610.36108) (search-snippet)
- Decision-trace records (context used, policy applied, exception granted, approver, precedent) as a "system of record for decisions." [model/VC] — [Garg, Context graphs](https://ashugarg.substack.com/p/ais-trillion-dollar-opportunity-context) (search-snippet)
- Tamper-evident, replayable agent-run evidence. [experiment] — [NovaFabric, arXiv 2609.12582](https://arxiv.org/pdf/2609.12582) (search-snippet)
- FCA: accountability for AI decisions must sit within SM&CR even when systems are outsourced. [secondary-reg] — [Addleshaw Goddard (2026)](https://www.addleshawgoddard.com/en/insights/insights-briefings/2026/global-investigations/senior-managers-liable-under-uk-regulatory-regime-decisions-made-ai/) (search-snippet)

### Inferences
Suggested permission tiers for a fintech implementation-CX agent; these are a design proposal, not sourced:

| Tier | What the agent may do | Controls |
|---|---|---|
| T0 Read | Read redacted telemetry, config snapshots, tickets and Slack | Default |
| T1 Draft | Draft customer messages and runbook steps | Human sends |
| T2 Reversible config in sandbox/test mode | e.g. replay test webhook, rotate test keys | Auto, logged |
| T3 Reversible live config | e.g. toggle merchant feature flag, re-enable webhook endpoint | Single approval plus auto-rollback trigger |
| T4 Irreversible or money-moving | Refunds, payouts, limit changes, anything touching CHD | Dual control, never autonomous |

- Every tier writes an append-only decision record with the evidence links from Section 4. That one record also serves PCI 10.x logging, DORA incident forensics and FCA/SM&CR evidencing.
- Keep the "reader" agent, which ingests untrusted customer text, credential-separated from any "actor" agent. The actor receives only structured, validated proposals, which limits the prompt-injection blast radius.

### Gaps
- No public 2025–2026 case study from a PSP describing production permission tiers for support/implementation agents was found.
- No regulator explicitly addresses **merchant-configuration changes** (as opposed to CHD access or consumer decisions) by AI agents. The tiering above extrapolates from PCI SSC's CHD-focused guidance.
