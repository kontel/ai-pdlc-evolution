# Framing agentic CX for complex B2B fintech / payments implementations: friction anatomy, frameworks and metrics

Research date: 5 December 2026. Evidence grades in square brackets: [experiment], [field], [survey], [practitioner], [vendor], [model]. "Snippet-level" means the figure came from a search-result summary of the page, not a full fetch. Read those as lower confidence. "Foundational" marks pre-2025 sources, included on purpose. A URL marked "not fetched this session" is a well-known canonical address that was not re-checked.

Scope note: the user's case is an e-commerce platform or marketplace using many payment features: pay-ins, split payouts, KYC/KYB of sub-merchants, reconciliation, disputes and fraud tooling. Public data on *payments-provider* implementation friction is thin and mostly vendor-authored. The best quantitative onboarding data comes from bank corporate-KYC surveys (Fenergo). That data is an analogue for sub-merchant KYB, not a direct measure of it.

---

## Q1. Friction anatomy: where payments and marketplace implementations stall, and what manual work they create

### Takeaway
Friction clusters in four places. (a) Compliance gates: KYB/UBO mapping, sanctions and PEP partial matches, enhanced due diligence. (b) The sandbox-to-production cutover: credentials, webhooks, token migration, PCI and security review. (c) Ownership gaps between merchant, provider and partner teams. (d) Continuous post-go-live obligations: rescreening, reverification, monitoring. Most of the delay is coordination and review time, not coding time. Only vendors publish time-to-go-live figures, and nobody publishes a standard metric. That gap is itself a finding.

### Cited Findings

**Compliance and KYB/KYC onboarding (bank analogue)**
- **Fenergo 2025 survey (n=600 decision-makers, fielded August 2025):** 70% of financial institutions lost clients in the past year because onboarding was slow. That is up from 67% (2024) and 48% (2023). Average abandonment is about 10%. UK corporate banks report the slowest onboarding, often more than 6 weeks. On average only about one-third of periodic KYC reviews are automated. [survey; vendor-run] — [fintech.global, 8 Oct 2025](https://fintech.global/2025/10/08/70-of-banks-lose-clients-due-to-slow-onboarding/)
- **Fenergo "KYC in 2024" (n>450 C-level executives at corporate, institutional and commercial banks; announced 22 Oct 2024 at Sibos):** [survey; vendor-run; foundational]
  - Annual KYC review cost is about $60M at a corporate/institutional bank and about $175M at a commercial bank. Cost per case is about $2,250 (corporate) and about $2,089 (commercial).
  - 86% blame poor data management and siloed processes. 77% blame poor CX and process delays. Just under 45% blame complex onboarding processes.
  - Only 4% have automated most KYC workflows.
  - Caveat: the page's structured data shows a datePublished of 25 Sep 2026, which conflicts with the 2024 announcement. The page does not say whether "up 19%" means percentage points or relative change.
  - Source: [Fenergo newsroom](https://www.fenergo.com/newsroom/share-of-banks-losing-clients-to-poor-kyc-practices-surges-to-record-high)
- **Moody's Entity Verification study:** 90% of respondents rate entity verification "essential" or "important". Sources disagree on the sample: 350 respondents from 50 countries in one, 310 respondents plus 30 interviews in another. The study appears to date from 2024. [survey; vendor-run; conflicting n; foundational] — [fintech.global, 10 Jul 2024](https://fintech.global/2024/07/10/rising-regulatory-challenges-propel-the-necessity-for-robust-entity-verification/); [Moody's KYB FAQ](https://www.moodys.com/web/en/us/kyc/resources/faq/kyb.html)

**Sub-merchant / seller onboarding on platforms (Stripe guidance, updated 10 Sep 2026)**
- Manual friction points:
  - Partial sanctions or identity matches wait for manual compliance review.
  - Layered ownership "slows down approval until the structure is fully mapped out".
  - Higher-risk industries and jurisdictions trigger extra review.
  - Documents that don't match records cause delays.
  - Chasing updates across a large seller base "can quickly cause a team to fall behind".
  - [practitioner/vendor] — [Stripe: How platforms manage seller compliance](https://stripe.com/resources/more/how-platforms-manage-seller-compliance)
- Ongoing (post-go-live) work:
  - Rolling sanctions rescreens ("a seller who passed last month might be on a list today").
  - UBO identification at 25% ownership or more.
  - Transaction monitoring: volume shifts, refund and chargeback rates, activity that doesn't match the business type.
  - Adverse media checks.
  - Periodic reverification.
  - [vendor] — [same source](https://stripe.com/resources/more/how-platforms-manage-seller-compliance)
- Recommended practice:
  - Hold payouts until identity is confirmed ("No seller should start moving money before the platform knows who they are").
  - Run a separate higher-risk path with enhanced due diligence and human review.
  - Let automation flag cases while people decide borderline ones.
  - Track drop-off, approval time and escalation outcomes *together*.
  - Low-risk sellers "typically pass standard verification within minutes to a few hours".
  - The page gives no numeric benchmarks. [vendor] — [same source](https://stripe.com/resources/more/how-platforms-manage-seller-compliance)
- Diagnostic heuristic: high drop-off with few escalations suggests the flow asks for more than it needs. Low drop-off with problem accounts slipping through suggests checks that are too loose. [vendor; snippet-level] — [Stripe seller compliance](https://stripe.com/resources/more/how-platforms-manage-seller-compliance)
- Localizing requirements by country raises completion for international sellers, but multiplies the verification workflows a platform must maintain. [vendor; snippet-level] — [Stripe: Reducing seller onboarding friction](https://stripe.com/resources/more/reducing-seller-onboarding-friction)
- Collecting the national ID number up front can raise first-pass verification rates. Stripe Identity (selfie plus document) is recommended for accounts that fail automatic checks. [vendor; snippet-level] — [Stripe Docs: Upcoming requirements updates](https://docs.stripe.com/connect/upcoming-requirements-updates?program=eu-2025)
- Stripe "strongly recommends" embedded or hosted onboarding over API onboarding, because those options need fewer resources to build and maintain. This is a self-serve versus custom trade-off. [vendor; snippet-level] — [Stripe Docs: API onboarding](https://docs.stripe.com/connect/api-onboarding)

**Integration cutover and time-to-production (time-to-go-live)**
- Yuno (15 Jul 2026) defines *time-to-production* as contract signature to first live transaction. It argues that vendors don't publish this metric.
  - Named stages:
    1. Sandbox-to-production cutover (entity structures, regional flags, approval chains)
    2. Webhook and callback configuration ("unclear ownership")
    3. Token provisioning and migration
    4. Per-provider credentials and compliance (KYC, certifications, per-entity credentials)
  - Unsourced FAQ figures:
    - Greenfield enterprise PSP integration takes 3–6 months, against the 2–4 weeks vendors quote.
    - Security and compliance reviews cause about 40–50% of unplanned extensions.
    - A single Head of Payments with budget authority correlates with timelines 25–35% shorter.
    - Each 30-day delay costs a $500M online business $2–8M in GMV.
  - [vendor; figures unsourced; treat as model] — [Yuno blog](https://y.uno/en/blog/time-to-production-the-payment-metric-nobody-publishes)
- Vendor build-time estimates: hosted payment pages take 1–3 days, SDK integration 2–4 weeks, server-to-server 4–8 weeks, and orchestration layers 6–12 weeks. [vendor; snippet-level] — [SPD Technology](https://spd.tech/fintech-development/fintech-payment-integration-timeline/)
- A merchant can be approved internally and still wait weeks for a MID. Development often starts only after contract signature, so it runs *serially* after review instead of in parallel. [practitioner; snippet-level] — [Financial IT: Merchant onboarding is where payment businesses win or stall](https://financialit.net/node/72857); see also [Financial IT: Why payment integrations still take months](https://financialit.net/blog/payments/why-payment-integrations-still-take-months-and-what-costs-you)
- A Censuswide survey of 750 ISV and software-provider leaders (US/UK/CA) reports that 96% say AI has already made payment integration faster, easier or cheaper. This measures perception only, not elapsed time. [survey; vendor-commissioned; snippet-level, attribution to page unverified] — [The Paypers](https://thepaypers.com/payments/news/97-per-cent-of-software-providers-lose-revenue-to-integrations)

**Macro context**
- McKinsey Global Payments Report 2025 (Sep 2025):
  - About $2.5T in industry revenue, projected to reach about $3.2T by 2030.
  - The report says growth drivers are "leveling off" and low-cost alternative networks are compressing transaction margins.
  - [field + model] — [McKinsey](https://www.mckinsey.com/industries/financial-services/our-insights/global-payments-report-2025)
  - Implication (inference): margin pressure raises the value of lower cost-to-serve in implementation and support.

### Inferences
- **A friction taxonomy for the user's case (synthesis; [model]).** Group the documented points into six lanes. Each lane has a distinct "who is waiting on whom" signature.
  1. **Identity and risk:** KYB/UBO, sanctions and PEP partial matches, EDD, high-risk MCC or jurisdiction.
  2. **Money movement setup:** payout bank details, payout holds, split rules, multi-entity and multi-currency settlement.
  3. **Integration plumbing:** credentials, webhooks, tokens, sandbox-to-production configuration drift.
  4. **Assurance:** PCI scoping, security and pen-test review, DPA review.
  5. **Post-go-live ops:** reconciliation breaks, disputes, rescreens, reverification.
  6. **Governance:** diffuse ownership, serial sequencing.
- **The big queues are review queues.** Fenergo's 86% "siloed data" finding and Yuno's 40–50% "security/compliance review" claim agree on this. Neither queue is a coding problem. Agentic help should target pre-assembling evidence for human reviewers and parallelizing the sequence. Generating integration code matters less.
- **Implementation does not end at go-live.** Stripe's ongoing-obligation list means the "implementation lifecycle" for a marketplace is continuous: every new sub-merchant is a mini-implementation. Frame metrics at two levels: platform-level go-live, and sub-merchant-level time-to-first-payout.

### Gaps
- I found **no independent (non-vendor) benchmark** for payments time-to-go-live, sub-merchant KYB drop-off, or manual-review cost per sub-merchant at PSPs. Stripe, Adyen and Checkout.com publish no medians that I could find.
- **3DS/SCA, payment-method enablement, disputes and reconciliation:** no 2025–26 source in this session quantified their implementation burden. These friction points remain asserted, not measured. A follow-up should target Adyen/Checkout.com docs, the EBA PSD2/SCA reviews and Chargebacks911/Verifi reports.
- TSIA PS benchmarks for time-to-value and implementation backlog sit behind the TSIA portal and could not be extracted.
- I did not find a 2025–26 Signicat or Moody's KYB survey with verifiable figures. The Moody's study has conflicting sample sizes.

---

## Q2. Frameworks and metrics to frame and manage the problem, and how each changes when AI agents can triangulate config, telemetry, CX metrics and team communications

### Takeaway
No single framework fits. The strongest stack has four layers:
1. **JTBD:** the merchant's "job" is *to start and keep moving money compliantly*, not "to integrate the API".
2. **Service blueprint:** makes the frontstage, backstage and support lines of the implementation visible.
3. **Flow metrics (ToC / VSM / DORA-style):** expose where implementation work waits.
4. **Outcome metrics:** time-to-first-transaction or payout, per-customer SLOs, health and CES.

Opportunity Solution Trees and product ops then turn the findings into roadmap decisions. What agents change is mostly the *measurement cost* of these frameworks. Blueprints, journeys and health scores can become continuously computed from config, telemetry, ticket and chat data instead of being periodic workshop artifacts. The cost is new failure modes: hallucinated insights and data fragmentation.

### Cited Findings

**Service blueprinting (NN/g)**
- NN/g (Sarah Gibbons) defines a service blueprint as "a diagram that visualizes the relationships between different service components". Its elements: customer actions, frontstage, backstage, processes, evidence. Its lines: interaction, visibility and internal interaction.
  - Recommended for experiences that span many touchpoints or channels, or that need cross-department coordination.
  - A service may need several blueprints for different scenarios.
  - [practitioner; published 27 Aug 2017, last reviewed 15 Jul 2026; foundational] — [NN/g](https://www.nngroup.com/articles/service-blueprints-definition/)

**Opportunity Solution Tree / continuous discovery (Teresa Torres)**
- The OST is a visual map of the paths to a desired outcome. It is the central artifact of *Continuous Discovery Habits*. [practitioner; foundational] — [Product Talk](https://producttalk.org/opportunity-solution-tree)
- AI-generated OSTs: Product Talk documents Vistaly rebuilding its product around AI interview synthesis that proposes tree updates as new interviews arrive. The write-up's framing is that trees need **evals and repair loops**, not just better prompts. Torres reportedly advises teams to synthesize interviews themselves before comparing against AI output. [practitioner; title and secondary summary only, article not fetched] — [Product Talk: Generating OSTs with AI (Vistaly)](https://www.producttalk.org/generating-opportunity-solution-trees-with-ai-how-vistaly-rebuilt-its-product-around-interview-synthesis-evals-and-repair-loops/); [Madison's Morning Memo summary](https://buttondown.com/madsford22/archive/what-vistalys-ai-rebuild-teaches-about-repair/)
- Baseline cadence: at least one customer touchpoint per week. A tree updated only at kickoff "encodes outdated assumptions". [practitioner; secondary, 2026] — [Perspective AI guide](https://getperspective.ai/blog/the-opportunity-solution-tree-a-2026-guide-for-continuous-discovery)

**Time-to-value / time-to-first-transaction as North Star**
- TSIA's State of PS 2026 lists **customer time-to-value (CTTV)** and outcome achievement among the metrics PS should track. It gives no public benchmark. [practitioner/analyst; updated 16 Jan 2026] — [TSIA blog](https://www.tsia.com/blog/state-of-professional-services-2026-ai-economics)
- Yuno proposes *contract → first live transaction* as the payments-specific time-to-value. It recommends timestamping four stages on every deployment and tracking the portfolio median. [vendor; 15 Jul 2026] — [Yuno](https://y.uno/en/blog/time-to-production-the-payment-metric-nobody-publishes)

**Customer health, outcome-based CS (TSIA)**
- TSIA State of CS 2026:
  - CS is shifting from relationship-led to measurable value.
  - CSMs are becoming "Value Managers".
  - AI is becoming the "operating fabric" of CS.
  - Fragmented systems mean "AI only sees fragments of the customer story".
  - [analyst; 2026; snippet-level] — [TSIA blog](https://www.tsia.com/blog/state-of-customer-success-2026-ai-economics); [TSIA CS capabilities framework](https://www.tsia.com/blog/ai-in-customer-success-capabilities-framework)
- "57% of CS peers are failing to measure AI impact". [analyst; promotional page, unverified against the report] — [TSIA 2026 ebook page](https://www.tsia.com/ebooks/state-of-customer-success-2026)
- ChurnZero 2026 (n=580): AI use is near-universal but mostly tactical. More than half of firms with a measurement gap have no consistent way to measure AI. [survey; vendor-run; snippet-level] — [ChurnZero](https://churnzero.com/customer-success-leadership-study/cs-influence/)
- Gainsight lists CS AI use cases in use or under exploration: churn prediction, sentiment analysis, auto-summarization, next best action. [vendor; 2026; snippet-level] — [Gainsight blog](https://www.gainsight.com/blog/what-customer-success-teams-are-prioritizing-in-2026-and-what-the-data-shows-is-working/)

**Foundational frameworks (pre-2025; URLs not fetched this session)**
- **Customer Effort Score:** reducing effort predicts loyalty better than "delight". [survey; foundational, 2010] — [HBR: Stop Trying to Delight Your Customers](https://hbr.org/2010/07/stop-trying-to-delight-your-customers)
- **JTBD:** customers "hire" products to make progress in specific circumstances. [practitioner/academic; foundational, 2016] — [HBR: Know Your Customers' "Jobs to Be Done"](https://hbr.org/2016/09/know-your-customers-jobs-to-be-done)
- **SLOs and error budgets** as the contract between reliability and change velocity. [practitioner; foundational] — [Google SRE Book: Service Level Objectives](https://sre.google/sre-book/service-level-objectives/)
- **DORA metrics:** lead time, deployment frequency, change failure rate, time to restore. [field/survey; foundational] — [dora.dev](https://dora.dev/guides/dora-metrics-four-keys/)
- **Wardley mapping:** value chain mapped against evolution, from genesis to commodity. [practitioner; foundational] — [Learn Wardley Mapping](https://learnwardleymapping.com/)

### Inferences (framework by framework; all [model] unless noted)

| Framework | How to apply it to payments implementation | What changes when agents triangulate config + telemetry + CX + comms |
|---|---|---|
| **JTBD (B2B)** | Separate jobs by actor: the platform CTO (go live without re-architecture), the finance/ops lead (reconcile payouts to the ledger daily), the compliance officer (prove KYB coverage), and the sub-merchant (get paid fast). The functional job is "move money compliantly at my scale"; the emotional job is "don't get surprised by holds or breaks". | Agents can mine tickets, Slack threads and call notes for "struggling moments" tagged to each job. Hypothesis: job-level demand evidence shifts from interviews to observational data. Interviews remain needed for *why*, as the Torres caution above implies. |
| **Service blueprint (NN/g)** | Customer actions (integrate, submit KYB, configure splits). Frontstage (dashboard, solution engineer calls). Backstage (compliance review, MID provisioning, risk). Support processes (sanctions vendors, acquirer, card schemes). Put each lane from Q1 on the backstage and support rows. | Blueprints become **live, instrumented artifacts**. Each step gets a timestamp from event logs and a queue size from case tools. Each "line of visibility" crossing gets a measured wait. The agent can flag when a backstage step, such as manual review, is invisible to the customer and generating "where is my account?" tickets. |
| **Journey analytics / orchestration** | Instrument the implementation journey: signup → KYB submitted → KYB approved → first test txn → production keys → first live txn → first payout → first reconciliation closed. | Agents shift journey management from dashboards to **next-best-action orchestration**: nudge the merchant, pre-fill KYB from registries, route to a solution engineer. Risk: autonomous nudges on compliance-gated steps need human-review boundaries, in line with Stripe's "automation flags, humans decide borderline". |
| **North Star / time-to-value** | Candidate North Star: *share of new platforms (and of new sub-merchants) reaching first successful payout within X days with zero manual touch*. Input metrics: time-to-first-transaction, KYB first-pass rate, webhook delivery success, and the reconciliation match rate in the first 30 days. | Agents make it cheap to compute **per-account stage timestamps** (Yuno's four-stage proposal) across the portfolio. They can also explain outliers by joining config diffs, error logs and email threads. |
| **Opportunity Solution Tree** | Desired outcome is reduced time-to-first-payout. Opportunities are the Q1 friction lanes. Solutions include registry pre-fill, config linting and payout simulators. | Opportunity nodes can be **auto-proposed and auto-sized** from ticket, telemetry and config clusters. Per Vistaly/Product Talk, this needs evals and repair loops, and PMs must still validate with direct customer contact. |
| **Product ops (SVPG, Reforge)** | Product ops owns the insight pipeline: tagging, VoC, usage data, and implementation-friction taxonomies. | Product ops shifts from manual tagging to **curating agent pipelines and their evals**: taxonomy governance, sampling for hallucination checks, provenance links back to raw tickets. |
| **Customer Effort Score** | Measure CES at milestones (after KYB, after go-live, after the first dispute), not just after tickets. | Agents can infer effort passively (repeat contacts, re-submissions, back-and-forth email count, configuration rework) and so reduce survey burden. Survey CES remains the ground truth for calibration. |
| **TSIA LAER (Land-Adopt-Expand-Renew)** | Implementation is the "Adopt" gate. For payments, adoption means *feature-level* activation: split payouts on, disputes API in use, auto-reconciliation enabled. | Agents compare contracted features, configured features and features in production use, then generate adoption plays per account. TSIA's warning about fragmented data is the binding constraint. |
| **Health scoring / outcome-based CS** | Blend payment outcomes (auth rate, payout success, dispute rate, reconciliation breaks) with relationship signals. | Health becomes *explainable*: an agent can say why an account is red by citing a config change, an incident and a frustrated email. It must avoid the vanity-metric trap TSIA flags (57% not measuring AI impact). |
| **Per-customer SLOs** | Define SLOs per platform: webhook delivery latency and success, payout timeliness, KYB decision time (p50/p90), reconciliation file availability. Error budgets set when to pause risky config changes. | Agents watch per-tenant SLO burn and correlate it with the tenant's recent config changes and ticket spikes. That makes "customer-specific incident" detection proactive. |
| **ToC / VSM / DORA-for-implementations** | Implementation DORA analogues: **lead time to go-live**; **config change failure rate** (share of production config changes causing incidents or rollbacks); **MTTR for integration incidents**; **go-live frequency** (implementations completed per week per solution engineer). ToC: find the single constraint, likely manual compliance review or security review, and subordinate everything else to it. | Value stream maps can be computed from event and case logs, as process mining, rather than drawn in workshops. The constraint becomes visible as a growing queue. Agents can raise throughput at the constraint by pre-assembling reviewer packets. |
| **Wardley mapping** | Map components: hosted checkout and card acquiring are commodity; KYB orchestration, split-payout logic and reconciliation are custom or product; agentic implementation copilots are genesis. | This decides what to build versus buy (e.g., KYB data from Moody's-type providers) and where agentic implementation is a differentiator rather than a utility. |

- **Measurement shift.** Hypothesis [model]: the main framework change is from *sampled and episodic* measurement (workshops, quarterly surveys, journey maps) to *continuous and computed* measurement. That makes provenance, evals and human calibration first-class product-ops responsibilities.

### Gaps
- I found no published case of a payments provider applying DORA-style metrics to implementations. The "implementation DORA" set above is a proposed model.
- Teresa Torres' primary article on AI-generated OSTs was not fetched. The summary is second-hand.
- I could not retrieve a primary TSIA source for LAER in this session, only my knowledge of TSIA's *Consumption Economics* (2011, foundational, unverified).
- Customer journey orchestration vendor claims (Gartner Magic Quadrant etc.) were not researched.
- SVPG and Reforge 2025–26 writing on product ops plus AI was not found in this session. The table's product-ops row is inference.

---

## Q3. What 2025–2026 analysts and practitioners say about AI agents changing CX, implementation management, product ops, and the support / implementation / product boundary

### Takeaway
Analysts converge on four points:
- **Augmentation over replacement.** Gartner finds few headcount cuts, role expansion, and rehiring predicted. Customers insist on human access.
- **Spending is outrunning measured value.** Gartner reports AI spend up 38% against a 2% budget rise. TSIA and ChurnZero report measurement gaps. McKinsey reports 39% with enterprise EBIT impact.
- **Services become the "last mile" moat.** TSIA describes Forward-Deployed Engineers who sit between product engineering and delivery.
- **CX quality is declining while AI rolls out.** This is Forrester's finding.

On the support/implementation/product boundary, the explicit signal is TSIA's FDE framing and the rise of AI ticket-to-insight loops. Direct analyst treatment of the boundary is sparse.

### Cited Findings

**Gartner (customer service and support), 2025–2026 press releases; all [survey] unless noted; figures snippet-level, as most pages were not fetched (one fetch returned 403)**
- 21% of service and support leaders (n=275) have reduced human-agent headcount because of AI, up from 20% (n=321, Oct 2025). — [Gartner, 5 Nov 2026](https://www.gartner.com/en/newsroom/press-releases/2026-11-05-gartner-survey-finds-21-percent-of-service-and-support-leaders-have-reduced-human-agent-headcount-because-of-ai)
- 85% are expanding human agents' responsibilities and 75% are moving agents into new roles. — [Gartner, 28 Apr 2026](https://www.gartner.com/en/newsroom/press-releases/2026-04-28-gartner-survey-finds-eighty-five-percent-of-service-and-support-leaders-are-expanding-human-agent-responsibilities-despite-expectations-of-mass-ai-layoffs)
- 31% have implemented or plan AI-driven frontline layoffs through 1Q27. — [Gartner, 23 Apr 2026](https://www.gartner.com/en/newsroom/press-releases/2026-04-23-gartner-survey-finds-31-percent-of-service-and-support-leaders-have-implemented-or-are-planning-ai-driven-frontline-layoffs-through-1q27)
- Gartner predicts half of companies that cut service staff because of AI will rehire by 2027. [model] — [Gartner, 3 Feb 2026](https://www.gartner.com/en/newsroom/press-releases/2026-02-03-gartner-predicts-half-of-companies-that-cut-customer-service-staff-due-to-ai-will-rehire-by-2027)
- AI spending by service leaders rose 38% while overall budgets rose 2% (n=199). — [Gartner, 26 Aug 2026](https://www.gartner.com/en/newsroom/press-releases/2026-08-26-gartner-survey-finds-ai-spending-by-customer-service-leaders-has-surged-by-38-percent-despite-overall-service-and-support-function-budgets-rising-by-just-2-percent)
- 87% of customers (n=3,566) say companies using GenAI for service must provide access to a human. — [Gartner, 4 Aug 2026](https://www.gartner.com/en/newsroom/press-releases/2026-08-04-gartner-survey-finds-87-percent-of-customers-say-companies-using-genai-for-customer-service-must-provide-access-to-a-human-agent0)
- Only 27% of customers would try a chatbot again after a bad experience. — [Gartner, 2 Sep 2026](https://www.gartner.com/en/newsroom/press-releases/2026-09-02-gartner-finds-only-27-percent-of-customers-would-try-a-chatbot-again-after-a-negative-experience)
- Customers are 3× more likely to use third-party GenAI than company-provided chatbots for service. — [Gartner, 8 Jul 2026](https://www.gartner.com/en/newsroom/press-releases/2026-07-08-gartner-survey-finds-customers-are-three-times-more-likely-to-use-third-party-genai-than-company-provided-chatbots-for-customer-service)
- GenAI cost per resolution will exceed $3 by 2030, above many offshore human agents. [model] — [Gartner, 26 Jan 2026](https://www.gartner.com/en/newsroom/press-releases/2026-01-26-gartner-predicts-genai-cost-per-resolution-for-customer-service-will-exceed-offshore-human-agent-costs-by-2030)
- 91% of service leaders feel pressure to implement AI in 2026. — [Gartner, 18 Feb 2026](https://gartner.com/en/newsroom/press-releases/2026-02-18-gartner-survey-finds-ninety-one-percent-of-customer-service-leaders-under-pressure-to-implement-ai-in-2026)
- More than 50% of service organizations will double tech spend by 2028. [model] — [Gartner, 31 Mar 2026](https://www.gartner.com/en/newsroom/press-releases/2026-03-31-gartner-predicts-over-50-percent-of-customer-service-organizations-will-double-their-technology-spend-by-2028)
- Gartner's 2026 priority is "blending human strengths with AI intelligence". Details not retrieved (403). — [Gartner, 17 Dec 2025](https://gartner.com/en/newsroom/press-releases/2025-12-17-customer-service-and-support-leaders-must-prioritize-blending-human-strengths-with-ai-intelligence-in-2026)

**Forrester CX Index 2025**
- US CX quality fell for a fourth straight year to a record-low average of 68.3/100.
- Globally, 21% of brands declined, 6% improved and 73% were unchanged. In APAC, 37% fell.
- Poor CX puts about $4T in sales at risk each year. [model]
- Forrester introduced a "Total Experience Score" (BX + CX).
- [survey; released 24 Jun 2025, US snapshot Sep 2025] — [Forrester blog](https://www.forrester.com/blogs/cx-index-2025-results); [Business Wire](https://www.businesswire.com/news/home/20250624954941/en/Forresters-2025-Global-Customer-Experience-Index-Rankings-21-Of-Brands-Declined-6-Improved-And-73-Remained-Unchanged)
- Caveat: this is a B2C brand index, not B2B fintech implementation.

**McKinsey (customer care and agentic AI)**
- Customer care is reframed from cost center to growth lever. McKinsey advises using AI to improve CX at flat cost rather than to cut cost. Only 39% of organizations report enterprise-level EBIT impact from AI. [survey; the 39% is snippet-level and its underlying survey is not identified] — [McKinsey: Building trust: How customer care leaders pull ahead with AI](https://www.mckinsey.com/capabilities/operations/our-insights/building-trust-how-customer-care-leaders-pull-ahead-with-ai)
- Hybrid human/AI contact-center model. [practitioner] — [McKinsey: The contact center crossroads](https://www.mckinsey.com/capabilities/operations/our-insights/the-contact-center-crossroads-finding-the-right-mix-of-humans-and-ai)
- Entel Connect case: inbound service sales rose 40% within 10 weeks with no negative NPS impact. [practitioner/vendor; McKinsey client case] — [McKinsey](https://mckinsey.com/industries/technology-media-and-telecommunications/how-we-help-clients/transforming-every-call-into-an-opportunity-how-entel-connect-reimagined-customer-conversations-with-mckinsey-and-google-cloud)
- "Rewiring customer experience for the agentic era" exists, but the fetch timed out and its content is unverified. — [McKinsey](https://www.mckinsey.com/capabilities/growth-marketing-and-sales/our-insights/rewiring-customer-experience-for-the-agentic-era)

**TSIA (professional services and customer success)**
- State of PS 2026 (Bo DiMuccio, updated 16 Jan 2026):
  - Only "a tiny percentage" of PS organizations rate their AI maturity high, and most lack a formal AI roadmap.
  - AI erodes per-seat pricing ("If you don't change your pricing model, AI eats your revenue").
  - Services shift from hours to outcomes. Value and outcome pricing are still a small share of revenue.
  - Services become a moat because the "last mile" of adoption (integration, data governance, security, compliance) doesn't commoditize.
  - Forward-Deployed Engineers sit "at the intersection of product engineering and service delivery".
  - [analyst; qualitative, no public n] — [TSIA](https://www.tsia.com/blog/state-of-professional-services-2026-ai-economics)
- A TSIA advisory-board survey found more than half can't routinely show the value they promised. [survey; secondary via Teamwork, snippet-level] — [Teamwork: TSIA World 2026 insights](https://www.teamwork.com/blog/tsia-world-2026-insights/)
- Kantata 2025: nearly half of PS firms use outcome-based pricing, but many aren't "outcome ready". [survey; vendor; snippet-level] — [Kantata 2025 State of PS](https://get.kantata.com/rs/677-LEJ-696/images/2025StateOfPSSurveyReport.pdf)

**Practitioner (product management and product ops)**
- Tal Raviv in Lenny's Newsletter (Apr 2025) describes a Gumloop agent workflow that root-causes support complaints and links back to raw conversations. [practitioner; paywalled, summary only] — [Lenny's Newsletter](https://www.lennysnewsletter.com/p/make-product-management-fun-again)
- Notion reportedly cut its monthly user-insights report from 2 weeks to 3 days by unifying tickets with other signals. [practitioner; secondary aggregator, unverified] — [How Founders Use AI](https://echai.ventures/how-founders-use-ai/customer-support/how-do-founders-use-support-conversations-as-product-research-with-ai)
- Caitlin Sullivan (Feb 2026) describes four failure modes in which LLMs hallucinate "insights" from ticket data. [practitioner; publication venue not confirmed, URL not retrieved] → see Gaps.

### Inferences
- **The boundary is blurring toward a "forward-deployed" model.** TSIA's FDE framing plus agentic ticket-to-insight loops suggest that implementation engineers increasingly produce *product-grade artifacts*: config templates, linters and reusable connectors. Support produces *structured product signal*. Product ops owns the pipelines. [model]
- **Gartner's data argues for keeping humans visible in B2B implementation.** The relevant findings are 87% wanting human access and the 27% chatbot retry rate. In payments, failures carry financial and compliance stakes, so "agent prepares, human decides and communicates" is the defensible default. [model]
- **The value-measurement gap is the main risk.** Gartner's 38% spend rise, TSIA's 57% and ChurnZero's findings all point the same way. Programs should pre-register outcome metrics (Q2 North Star, implementation DORA) before deploying agents. [model]

### Gaps
- Caitlin Sullivan's Feb 2026 article was not located at a verifiable URL.
- No 2025–26 SVPG, Reforge or Mind the Product primary piece on product ops and AI agents was retrieved.
- Gartner's "customer service operating model" research and the full Dec 2025 priorities release could not be read (403).
- Bain NPS 2025–26 material on AI was not researched.
- No analyst source specifically addressed **B2B payments implementation** with AI agents. All analyst evidence is about general service and CS.

---

## Q4. Closing the loop: friction signals → roadmap, and self-serve versus white-glove implementation tiers

### Takeaway
The loop has five steps:
1. Instrument implementation stages, using Yuno-style stage timestamps and Stripe-style drop-off/approval/escalation triads.
2. Let agents cluster friction from tickets, configs and telemetry, with provenance back to raw evidence.
3. Feed product ops' Opportunity Solution Tree.
4. Validate with direct customer contact.
5. Ship self-serve fixes (embedded onboarding, pre-fill, linting) that move accounts down the tier ladder.

Tiering should follow risk and complexity, not just revenue: Stripe separates low-risk automated paths from high-risk human-review paths.

### Cited Findings
- Stripe recommends tracking drop-off, approval time and escalation outcomes together and revisiting the setup regularly. Higher-risk sellers get a separate path with enhanced due diligence and human review. [vendor; 10 Sep 2026] — [Stripe](https://stripe.com/resources/more/how-platforms-manage-seller-compliance)
- Stripe recommends embedded or hosted onboarding over API onboarding for lower build and maintenance cost. This is a self-serve default with custom as the exception. [vendor; snippet-level] — [Stripe Docs](https://docs.stripe.com/connect/api-onboarding)
- Build-time tiers by integration type: hosted at 1–3 days, server-to-server at 4–8 weeks, orchestration at 6–12 weeks. [vendor; snippet-level] — [SPD Technology](https://spd.tech/fintech-development/fintech-payment-integration-timeline/)
- Yuno's suggested buyer questions include "Who owns webhook configuration?" and "Can we run production-shaped traffic in shadow mode before cutover?". Its suggested scorecard weights time-to-production at 20–30%. [vendor; 15 Jul 2026] — [Yuno](https://y.uno/en/blog/time-to-production-the-payment-metric-nobody-publishes)
- Product Talk/Vistaly: AI synthesis proposes OST updates as new evidence arrives, gated by evals and repair loops. [practitioner] — [Product Talk](https://www.producttalk.org/generating-opportunity-solution-trees-with-ai-how-vistaly-rebuilt-its-product-around-interview-synthesis-evals-and-repair-loops/)
- An unresolved-questions report from a support AI works as "a ranked list of where your docs and product confuse people". [practitioner; secondary; snippet-level] — [How Founders Use AI](https://echai.ventures/how-founders-use-ai/customer-support/how-do-founders-use-support-conversations-as-product-research-with-ai)
- TSIA warns that fragmented systems leave AI seeing "fragments of the customer story". This makes data unification a prerequisite for the loop. [analyst; snippet-level] — [TSIA](https://www.tsia.com/blog/ai-in-customer-success-capabilities-framework)
- Gartner: 87% of customers want human access; only 27% retry a chatbot after a bad experience. [survey] — [Gartner, 4 Aug 2026](https://www.gartner.com/en/newsroom/press-releases/2026-08-04-gartner-survey-finds-87-percent-of-customers-say-companies-using-genai-for-customer-service-must-provide-access-to-a-human-agent0); [Gartner, 2 Sep 2026](https://www.gartner.com/en/newsroom/press-releases/2026-09-02-gartner-finds-only-27-percent-of-customers-would-try-a-chatbot-again-after-a-negative-experience)

### Inferences
- **Proposed friction-to-roadmap pipeline [model]:**
  1. **Capture:** stage timestamps per account and per sub-merchant, config diffs, per-tenant SLO burn, tickets, Slack/email threads, CES at milestones.
  2. **Triangulate (agent):** join the sources into "friction episodes". Each episode is an account, a stage, the evidence links, the hours of manual effort and the revenue delayed.
  3. **Classify:** map episodes to the six friction lanes (Q1) and to JTBD jobs.
  4. **Size:** frequency × delay × GMV at risk, using Yuno-style GMV-per-day-of-delay logic computed from the provider's own data rather than vendor figures.
  5. **Decide (humans):** update the OST in a weekly product-ops review and validate with at least one customer touchpoint per week.
  6. **Act:** route each fix to one of four homes: product (self-serve feature), docs/linting, implementation playbook, or policy/risk appetite.
  7. **Verify:** check whether the stage median and p90 moved and whether manual-touch share dropped.
- **Tiering by complexity × risk, not ARR alone [model]:**
  - **Self-serve:** hosted or embedded onboarding, single entity, standard MCCs, default payout schedule. Agents act as copilots for the merchant.
  - **Guided / assisted:** multi-entity, split payouts, custom reconciliation. An agent pre-builds configs and reviewer packets; a human solution engineer approves.
  - **White-glove / FDE:** marketplace with high-risk verticals, multi-currency, orchestration, bespoke dispute flows. A human leads, agents prepare.
  - Movement between tiers should itself be a metric: the share of accounts whose complexity *class* is served one tier lower than last year.
- **Guardrail [model]:** compliance-gated decisions (KYB approval, payout release, sanctions match disposition) stay human-decided with agent-prepared evidence. This is consistent with Stripe's guidance and Gartner's human-access findings.

### Gaps
- I found no published case study of a payments provider running an agentic friction-to-roadmap loop with measured outcomes.
- I found no benchmark for the share of payments implementations served self-serve versus white-glove, or for the cost per tier.
- The cost-of-delay figures (Yuno's $2–8M per 30 days) are unsourced vendor numbers. Each organization needs its own GMV-at-risk model.
