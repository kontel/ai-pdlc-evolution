# Vendor landscape: AI agents for CX, onboarding, implementation and support of complex fintech/payments products (mid-2025 to Dec 2026)

Scope note: research date 5 Dec 2026. Grades used on every claim: **[vendor]** = vendor's own announcement/claim, not independently audited; **[practitioner]** = customer case study / named-customer anecdote (usually vendor-published, so also unaudited); **[survey]** = self-reported survey; **[field]** = large-scale telemetry or repository data; **[3rd-party]** = journalist/analyst/aggregator reporting (not an audit). Items older than mid-2025 are marked **(context, pre-window)**. Nothing found in this sweep was independently audited; every outcome metric below is vendor-reported or vendor-published customer anecdote.

"Data sources" = what the agent can see: code/config, API logs, payment/account objects, observability traces, CX metrics, tickets, calls, Slack/email.

---

## 1. Payments/fintech providers: what has shipped for AI-assisted integration, onboarding, failure diagnosis, disputes and reconciliation?

### Takeaway
Payment providers have converged on two things: (a) an MCP server/agent toolkit that lets coding agents read docs and (increasingly) read live account/payment objects, and (b) an in-Dashboard diagnostic assistant. Stripe is far ahead in breadth (Dashboard assistant that diagnoses root causes, previewed agentic "Stripe Console", AI dispute evidence, Smart Disputes for Connect, reconciliation components for connected accounts), but most of the platform/marketplace-specific pieces (onboarding-funnel tracking, verification-status monitoring, dispute auto-resolution for connected accounts) are still preview/roadmap as of Dec 2026. Plaid's Dashboard MCP is the clearest example of a provider exposing *integration-health diagnostics* (not money movement) to agents. No provider publishes audited outcome metrics.

### Cited Findings

**Stripe**
- Stripe Sessions 2026 (29 Apr 2026): 288 launches; Stripe framed it as "economic infrastructure for AI" [vendor] — [Stripe newsroom](https://stripe.com/gb/newsroom/news/sessions-2026); [Stripe blog: Everything we announced at Sessions 2026](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- Shipped: **Dashboard assistant for payments analytics** that "investigates performance issues, diagnoses root causes, and recommends next steps in natural language" [vendor]. Data sources: the merchant's own Stripe payments data (inferred from description; Stripe does not list sources). — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- Previewed: **Stripe Console**, an agentic environment in the Dashboard: ask business questions, get a structured diagnosis across Stripe products; asks for confirmation before consequential actions [vendor] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- Workbench: only a Q3-2026 private-preview roadmap item to "monitor API traffic, rate limit usage, and integration health in Workbench" — i.e. integration-health monitoring for developers, not yet GA [vendor, roadmap, non-binding] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- Sigma: no new AI feature at Sessions 2026; items were a preview of running SQL programmatically via Reports API v2 query runs and a dispute-date field for CBMP analysis [vendor] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- **Connect / platforms:** networked one-click connected-account onboarding; "Platform growth studio" (preview) for Dashboard recommendations; roadmap: onboarding funnel tracking (Q2 private preview → Q3 public preview) and verification-status monitoring (Q2 private → Q4 public preview) [vendor, roadmap] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- **Disputes:** AI recommendations for extra evidence fields (tracking number, customer usage logs); evidence library; **Smart Disputes for Connect platforms** (compiles and submits evidence on behalf of connected accounts); roadmap: AI auto-resolution of disputes for connected accounts and a dispute-rate threshold trigger (both Q4 2026 private preview) [vendor, roadmap] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- **Reconciliation:** previewed embedded component for balance and payout reconciliation reports for connected accounts; roadmap Q4 GA for connected accounts to view/export; Metronome→NetSuite invoice sync (Q1 private preview) [vendor] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- **Auth-rate / failure optimisation:** "AI-powered optimizations" reported to raise acceptance by an average 3.8% and cut processing costs by up to 3.3%; A/B testing of Authorization Boost (preview) [vendor, unaudited] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- **Radar:** custom Radar models; Radar for platforms with 0–100 fraud scores per business and transaction; bot-abuse prevention to distinguish legitimate AI agents (preview) [vendor] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- **Support/CX:** roadmap Q3 GA for in-app support via a mobile-optimised chat interface; Stripe Workflows GA with Slack/Mailchimp action previews [vendor, roadmap] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- **MCP:** Stripe MCP gained real-time subscription metrics retrieval (preview) and Treasury API support; Claimable Sandboxes API for AI partners/dev platforms; automated key exchange (preview) [vendor] — [Stripe blog](https://stripe.com/blog/everything-we-announced-at-sessions-2026)
- Stripe MCP server: remote at `https://mcp.stripe.com` (OAuth or agent API key) plus local `@stripe/mcp`; Stripe recommends restricted API keys; agent API keys carry an "Agent" badge in the Dashboard. Separate `@stripe/agent-toolkit` exposes the API as function-calling tools for OpenAI Agents SDK, LangChain etc. Data source = live Stripe API objects within key scope [vendor docs] — [Stripe docs: MCP](https://docs.stripe.com/mcp)
- Sessions 2025 (7 May 2025, context at window start): Payments Foundation Model trained on "tens of billions" of transactions; claimed 64% higher card-testing detection for large businesses; **Smart Disputes** previewed, claimed +13% chargeback win rate; Authorization Boost (AI retries/routing); Smart Refunds [vendor] — [TechCrunch, 7 May 2025](https://techcrunch.com/2025/05/07/stripe-unveils-ai-foundation-model-for-payments-reveals-deeper-partnership-with-nvidia); [Stripe newsroom Sessions 2025](https://stripe.com/newsroom/news/sessions-2025)
- Stripe is also the billing engine behind Intercom Fin's per-resolution pricing (Stripe usage-based Billing meters "resolved issues only") [vendor case study] — [Stripe customer story: Fin](https://stripe.com/customers/fin-ai)

**Adyen**
- Adyen MCP server announced as a pilot/"Alpha" in June 2025 to help developers build payments integrations with LLMs via function calling over Checkout and Management APIs (create sessions/links, refunds/cancels, terminals, webhooks) [vendor] — [Adyen: Introducing the MCP server](https://www.adyen.com/the-latest/introducing-the-mcp-server-a-smarter-way-to-build-with-adyen); [Adyen docs: MCP server](https://docs.adyen.com/development-resources/mcp-server); [Adyen developer newsletter June 2025](https://developer.adyen.com/newsletter-archive/2025/06)
- Adyen's knowledge hub example: a CS agent types "Initiate a full refund for order #12345" and MCP translates to API calls — i.e. positioned for support ops, not just dev [vendor] — [Adyen knowledge hub](https://www.adyen.com/knowledge-hub/mcp-release)
- GA status as of Dec 2026 unverified.

**Checkout.com**
- Checkout.com MCP server (remote; sandbox `checkout.mcp.sbox.cko.tech`, production `mcp.checkout.com`; Dashboard-login auth). Tools: knowledge (`Guide`, `DocsSearch`, `ApiSearch`, `SupportSearch`, `GetOperation`, `GetSchema`) and payment ops (`Payment Search`, `Get Payment Details`, `Get Payment Actions` = full payment history, `List Entities`, `List Processing Channels`, `Get Available Payment Methods`). Data sources: docs + API reference + **support site** + live payment/account objects; no logs. No release date or beta/GA label on page [vendor docs] — [Checkout.com docs: MCP server](https://www.checkout.com/docs/developer-resources/ai-tooling-for-developers/checkout-com-mcp-server); [Checkout.com blog](https://www.checkout.com/blog/building-trusted-ai-infrastructure-mcp)

**Plaid**
- May 2025: Plaid MCP servers for agents to interact with sandbox; integrations with Claude and OpenAI (context, window start) [vendor] — [Plaid blog, 1 May 2025](https://plaid.com/en-gb/blog/plaid-mcp-ai-assistant-claude/); [Plaid blog, 21 May 2025](https://plaid.com/en-gb/blog/openai-plaid-mcp/)
- **Dashboard MCP server** (hosted, production diagnostics, read-only, OAuth client_credentials): `plaid_debug_item` (diagnoses why an Item is failing using related metadata), `plaid_get_link_analytics` (Link conversion funnel and error rates), `plaid_get_usages`, `plaid_list_teams`. Plaid states it is "under active development," breaking changes possible, limited support. Data sources: integration-health telemetry (Item status, Link funnel/errors, API usage) — the closest provider analogue to "API logs for agents" [vendor docs] — [Plaid docs: Dashboard MCP server](https://plaid.com/docs/resources/mcp/); [Plaid docs: Dashboard logs and troubleshooting](https://plaid.com/docs/account/activity/)
- 3 Aug 2026: Plaid Link embedded inside Sierra AI agents so customers can connect bank accounts mid-conversation (e.g. loan applications) [vendor] — [Plaid blog](https://plaid.com/blog/plaid-link-inside-sierra-ai-agents/); [PYMNTS](https://www.pymnts.com/?p=4034302)

**Marqeta**
- Open-source MCP server (github.com/marqeta/marqeta-mcp): issue virtual cards, set spend/velocity controls, review transactions, **create and submit disputes** via Marqeta's Disputes workflows. Page undated (© 2026) [vendor] — [Marqeta blog](https://www.marqeta.com/blog/bringing-agentic-payments-to-life-with-marqetas-mcp-server)

**PayPal / Braintree**
- "Agent Ready" lets Braintree merchants accept payments from AI assistants via ACP (ChatGPT, delegated tokens) and UCP (Google AI Mode/Gemini); docs last updated 13 Oct 2026. This is agentic *checkout*, not an integration/support assistant [vendor docs] — [PayPal Agent Ready overview](https://developer.paypal.com/agent-ready/overview); [docs.paypal.ai](https://docs.paypal.ai/growth/agentic-commerce/agent-ready/overview)

**Square (Block)**
- Square AI public beta in Dashboard, June 2025 (owners/admins only); expanded at Square Releases, 8 Oct 2025 [vendor] — [Square press](https://squareup.com/us/en/press/square-releases-ai); [Business Wire 8 Oct 2025](https://www.businesswire.com/news/home/20251008312312/en/Square-AI-Gains-New-Intelligence-Capabilities-Providing-Deeper-Business-and-Neighborhood-Insights-to-Square-Sellers)
- "Early insights" press: Square claims Square AI provides faster support [vendor] — [Square press: early insights](https://squareup.com/us/en/press/square-ai-beta-insights)
- Managerbot: proactive agent that monitors a seller's business, identifies emerging problems and proposes solutions [vendor; date not confirmed in sweep] — [VentureBeat](https://venturebeat.com/data/block-introduces-managerbot-a-proactive-square-ai-agent-and-the-clearest)
- Squaremates: GA to US sellers; multi-step business agent with own workspace, "front door to Square Dashboard," plus new Square CLI and improved Square MCP [vendor; date not confirmed] — [Square press: Squaremates](https://squareup.com/us/en/press/introducing-squaremates)
- 1 Jul 2026: Square ChatGPT and Claude integrations for AI-powered discovery [vendor] — [Block](https://block.xyz/inside/square-introduces-new-chatgpt-and-claude-integrations-helping-sellers-reach-customers-through-ai-powered-discovery)

**Airwallex**
- Third-party roundup describes "Airwallex AgentOS" letting an agent operate an existing account via MCP, money-out off by default, OAuth against production account [3rd-party, UNVERIFIED — no primary Airwallex source found] — [pinkwallet.com roundup](https://pinkwallet.com/agentic/learn/best-payment-apis-for-ai-agents/)

**Rapyd** — no relevant AI integration/support launch found.

### Inferences
- The pattern for platforms/marketplaces is clear: provider MCP servers are moving from *docs-only* (2025) to *read live account state* (Checkout.com payment history, Plaid Item diagnosis, Stripe subscription metrics) to *bounded write actions* (Adyen refunds, Marqeta disputes). This makes the payment provider itself one node in a "triangulation" architecture, but none exposes the merchant's own code/config or the merchant's observability — the integration-health picture is provider-side only.
- Stripe's Connect-specific agentic pieces (funnel tracking, verification-status monitoring, connected-account dispute auto-resolution, reconciliation components) are exactly the multi-feature platform pain points, but almost all are preview/roadmap through Q4 2026, so a platform today still has to stitch these itself.
- Provider-side "diagnose root cause" assistants (Stripe Dashboard assistant/Console, Square Managerbot) are the first examples of agents that combine payments telemetry with recommendations — but they see only that provider's data.

### Gaps
- No primary-source confirmation of Stripe Sigma Assistant (launched 2023, pre-window) or Workbench (2024) specifics in this sweep; no Stripe metrics for Dashboard assistant accuracy/usage.
- Adyen MCP GA date; any Adyen AI for disputes/reconciliation (not found).
- Checkout.com MCP launch date; Marqeta MCP launch date.
- Airwallex AgentOS unverified; Rapyd nothing found; PayPal/Braintree integration-assistant (as opposed to agentic checkout) nothing found.
- No independent/audited outcome data for any provider claim.

---

## 2. CX/support agent platforms: what fintech customers and outcomes are cited, and is pricing moving to outcomes?

### Takeaway
Outcome-based pricing is now mainstream among AI-support vendors: Intercom ($0.99/resolution), Zendesk (resolution-based since 2024 → "Outcome AI Platform" with outcome budgets and AI-verified resolutions in 2026), Sierra (per outcome, e.g. resolved issue, originated loan), Decagon (per conversation/resolution on a platform fee); Salesforce remains per-action (Flex Credits). Fintech logos cited are consumer fintechs (Chime, SoFi, Rocket Money, Sharesies, Consensys, Ramp, Brex), not complex B2B payments implementations. All outcome numbers are vendor-published.

### Cited Findings

**Intercom Fin**
- Fin 3 announced 15 Oct 2025: **Procedures** (natural-language multi-step workflows with deterministic controls: data connectors, conditional steps, code snippets, approval checkpoints), **Simulations** (multi-turn regression tests), voice upgrades, Slack/Discord channels, Insights (CX Score Reasons, Topic Trends). Data sources: knowledge base, past conversations, data/API connectors into the customer's systems (unnamed) [vendor] — [Intercom: What's new with Fin 3](https://www.intercom.com/blog/whats-new-with-fin-3/); [Fin ideas blog](https://ideas.fin.ai/p/fin-3-puts-you-in-the-drivers-seat)
- Average resolution rate 66% across 6,000+ customers; >20% of customers above 80%; Intercom argues "automation rate" is the better metric [vendor] — [Intercom Fin 3 blog](https://www.intercom.com/blog/whats-new-with-fin-3/)
- Pricing: $0.99 per outcome (resolution), $1.99 per Fin Voice outcome; some outcome types $9.99 (e.g. booking a call); one outcome charged per conversation; originally $1.90 per resolution (pre-window context, per commentary) [vendor docs; 3rd-party for history] — [Intercom help: Fin pricing](https://www.intercom.com/help/en/articles/8205718-fin-pricing); [fin.ai pricing](https://fin.ai/en/pricing); [Sacra](https://sacra.com/chat/h/04312dee-4c06-4f61-a6a6-a9a60cba02d2/)
- Fintech customers: Sharesies ~70% resolution within 12 weeks over email; Rocket Money 68% of 60,000+ monthly conversations at $0.99 per resolution; Topstep 65%; Consensys 50%→70%+ [practitioner, vendor-published] — [Intercom fintech blog](https://www.intercom.com/blog/fintech-customer-service-fin-ai-agent); [fin.ai financial services](https://fin.ai/use-cases/financial-services); [Stripe customer story](https://stripe.com/customers/fin-ai)
- Anthropic case study: up to 86% resolution, 51% average out of the box [vendor (Anthropic + Intercom)] — [Claude customer story: Intercom](https://claude.com/customers/intercom)

**Zendesk (+ Forethought)**
- Aug 2024 (context): first resolution-based AI-agent pricing in CX [vendor] — [Zendesk newsroom](https://www.zendesk.com/au/newsroom/articles/zendesk-outcome-based-pricing/)
- Mar 2025 (Relate 2025): Zendesk Resolution Platform (AI agents, knowledge graph, actions, governance, measurement); reported from $1.50/resolution declining with volume [vendor; 3rd-party for price] — [Zendesk newsroom: Relate 2025](https://www.zendesk.com/in/newsroom/articles/relate-2025-resolution-platform/); [Futurum](https://futurumgroup.com/insights/will-zendesks-resolutions-driven-strategy-resonate-with-customers)
- 11 Mar 2026: Zendesk agreed to acquire Forethought (price undisclosed; reported as largest deal in two decades); closed 26 Mar 2026; claims roadmap acceleration >1 year toward self-learning agents [vendor; 3rd-party] — [TechCrunch 11 Mar 2026](https://techcrunch.com/2026/03/11/zendesk-acquires-agentic-customer-service-startup-forethought); [Zendesk press release](https://www.zendesk.com/newsroom/press-releases/zendesk-completes-acquisition-of-forethought/); [TNW 12 Mar 2026](https://thenextweb.com/news/zendesk-acquires-forethought-agentic-ai)
- **Outcome AI Platform** (announced at Zendesk AI Summit, San Francisco, 2026; exact date not confirmed): customers set an "Outcome Budget," pay for eligible resolved issues *and completed business work*; "Zendesk Unlimited" moves away from seat-based fees; every resolution verified by a dedicated AI evaluation model, low-value exchanges excluded from billing; claim of up to 84% of requests automated [vendor; 3rd-party reporting] — [TNW](https://thenextweb.com/news/zendesk-outcome-ai-platform-pay-per-result); [TechRadar](https://www.techradar.com/pro/zendesk-links-ai-pricing-to-verified-resolution-outcomes); [CMSWire](https://www.cmswire.com/the-wire/zendesk-upends-enterprise-service-with-outcome-ai-platform-unlimited-seats/)
- Relate 2026: "autonomous AI workforce" [3rd-party; details not fetched] — [CMSWire](https://cmswire.com/customer-experience/zendesk-unveils-autonomous-ai-workforce-at-relate-2026)

**Salesforce Agentforce (Service / Financial Services)**
- Flex Credits: consumption billed per agent action, not per conversation (May 2025) [vendor] — [Salesforce FY26 Q1 highlights](https://www.salesforce.com/news/stories/fy26-q1-highlights/)
- Banking Customer Service Agent and Collections Agent GA Feb 2026 (Spring '26); consume Flex Credits; Flex Credits listed at $2.50 in an FSC deck (not tied to a specific action) [vendor] — [Spring '26 Agentforce FS deck](https://www.salesforce.com/en-us/wp-content/uploads/sites/4/Industry%20-%20Financial%20Services/EXTERNAL-260-Releasely-Slide-Deck-Agentforce-Financial-Services-.pdf); [FSC release deck](https://www.salesforce.com/en-us/wp-content/uploads/sites/4/Industry%20-%20Financial%20Services/264-Release-Slide-Deck-Financial-Services-Cloud.pdf)
- BCU (credit union) "Freeda" member assistant opens cases and routes leads; headline "97%" metric unlabeled [practitioner, vendor-published] — [Salesforce: BCU](https://www.salesforce.com/customer-stories/bcu/)
- Q1 FY27 earnings: one (unnamed) customer's agent handles ~4M inquiries, double human agents [vendor, earnings call] — [Salesforce Q1 FY27 transcript](https://s205.q4cdn.com/626266368/files/doc_financials/2027/q1/Salesforce-Q1-FY27-Earnings-Transcript.pdf)

**Sierra**
- Outcome-based pricing (resolved problem, originated loan, retained subscriber) rather than usage/tokens; contracts may blend outcome with consumption charges; per-resolution price not published (one blog cites ~$1.50, unverified) [vendor via 3rd-party; competitor commentary] — [CMSWire: Sierra $30B valuation](https://www.cmswire.com/contact-center/sierra-hits-30b-valuation-on-175b-series-f/); [Futurum](https://futurumgroup.com/?p=99141); [fin.ai (competitor) on Sierra pricing](https://fin.ai/learn/sierra-ai-pricing)
- Funding: reported $1.75B Series F at $30B valuation (2026; exact date not captured) [3rd-party] — [CMSWire](https://www.cmswire.com/contact-center/sierra-hits-30b-valuation-on-175b-series-f/); conflicting report of $950M raise at >$15B in May (year ambiguous) and >$150M ARR early 2026 [3rd-party, unverified] — [eesel.ai](https://eesel.ai/blog/sierra-ai)
- Fintech customers: SoFi (agent covers banking, credit cards, investing, lending) [practitioner, vendor-published] — [Sierra: SoFi](https://sierra.ai/jp/customers/sofi); Ramp (90% case resolution), Brex ("90% faster"), Rocket Mortgage, Santander named in third-party guide [3rd-party, unverified] — [eesel.ai](https://eesel.ai/blog/sierra-ai); Backbase lists SoFi, Chime, Vanguard (conflicts on Chime, which Decagon also claims) [competitor] — [Backbase](https://www.backbase.com/blog/sierra-ai-alternatives-for-banks)
- Plaid partnership (Aug 2026): bank-account linking inside Sierra agents [vendor] — [Sierra blog](https://sierra.ai/kr/blog/our-partnership-with-plaid)

**Decagon**
- $250M Series D at $4.5B (28 Jan 2026), led by Coatue and Index; prior $1.5B (Jun 2025) [vendor press release; 3rd-party] — [Business Wire](https://www.businesswire.com/news/home/20260128580542/en); [SiliconANGLE](https://siliconangle.com/2026/01/28/decagon-ai-raises-250m-4-5b-valuation-scale-ai-concierge)
- Chime: Decagon agents credited with >60% contact-center opex reduction and doubled NPS [practitioner, vendor-promoted] — [VKTR](https://www.vktr.com/contact-center/decagon-triples-valuation-to-45b-with-250m-series-d/)
- Pricing reportedly per conversation or per resolution plus ~$50K annual platform fee [3rd-party, unverified] — [Rework](https://resources.rework.com/tools/ai-agents/sierra-vs-decagon)
- Revenue estimates conflict: Sacra $35M (2025), CB Insights $30M; ~$100M annualized by Jul 2026 (Sacra est.) [3rd-party estimates] — [Sacra](https://sacra.com/c/decagon/); [CB Insights](https://www.cbinsights.com/company/decagon/financials)

**Parloa**
- $350M Series D at $3B valuation, 15 Jan 2026; ARR >$50M; customers Allianz, Booking.com, SAP, Swiss Life, HealthEquity (no fintech/payments named) [3rd-party] — [SiliconANGLE](https://siliconangle.com/2026/01/15/parloa-raises-350m-make-enterprise-customer-experience-fully-conversational/); [TNW](https://thenextweb.com/news/parloa-turns-its-350-million-war-chest-into-a-partnership-web-spanning-sap-microsoft-and-openai)

**Critique of outcome pricing**
- Lorikeet (competitor) argues paying only on full resolution pushes vendors toward easy tickets, away from hard fintech cases (disputes, KYC) [vendor opinion] — [Lorikeet](https://www.lorikeetcx.ai/articles/sierra-alternatives-fintech-2026)

### Inferences
- Outcome pricing is becoming table stakes, and Zendesk's "AI-verified resolution" + "business work completed" model signals the next fight is over *who defines and audits an outcome*. For complex fintech (disputes, KYB remediation, payout failures), a "resolution" is often not a single conversation, so per-resolution pricing maps poorly to implementation/onboarding work.
- Data sources for these agents are still primarily KB + conversations + action connectors into CRM/back-office; none of the cited releases mention native access to code/config, observability traces, or API request logs. Engineering-grade diagnosis must come via custom connectors/MCP.
- Cited fintech outcomes are B2C support (account questions, card issues) — no CX vendor cites a B2B payments-platform implementation or integration-support outcome.

### Gaps
- Ada: no 2025–2026 fintech-specific launch or customer data found in this sweep.
- Exact date of Zendesk AI Summit / Outcome AI Platform announcement; Sierra Series F exact date.
- No independent audit of any resolution rate; Intercom's own "resolution" definition is vendor-controlled.
- No CX vendor names a payments platform/marketplace (e.g. Stripe Connect platforms) as a customer with implementation-support outcomes.

---

## 3. Customer success / implementation platforms: what agentic capabilities exist for onboarding, implementation and post-sale?

### Takeaway
Gainsight (Atlas, May 2025) and Rocketlane (Nitro, Mar 2026) are the clearest agentic moves: Gainsight agents read email/meetings/product usage for risk and now run long-tail renewals as a managed service; Rocketlane agents execute implementation tasks (migrations, configuration, testing, validation) inside project plans and expose an MCP. B2B Slack-connect support (Pylon, Plain, Thena) is well funded and AI-native but outcome data is thin. Conversation-intelligence vendors (Gong, Clari/Salesloft) moved to account views + MCP in 2026.

### Cited Findings
- **Gainsight Atlas** launched 28 May 2025 at Pulse: Staircase AI Agent (reads email, meetings, product usage to detect sentiment/risk and alert), Renewal AI Agent, Gainsight AI Agent in Slack, Adoption AI Agent, Moderation AI Agent [vendor] — [Gainsight press](https://www.gainsight.com/press/gainsight-launches-atlas-ai-agents-for-customer-retention-and-growth/); [Gainsight Pulse 2025 blog](https://www.gainsight.com/blog/pulse-2025-gainsight-reimagines-the-customer-journey-with-agentic-magic/)
- Gainsight acquired UpdateAI (date not captured) [vendor] — [Gainsight news](https://www.gainsight.com/news/gainsight-launches-atlas-ai/)
- 2026: Gainsight AI-native services business — customers hire Gainsight to own long-tail renewals with Atlas agents + humans-in-the-loop; claims >$75M customer ARR under management and >7,000 agentic interactions [vendor, unaudited] — [Gainsight press: AI-native services](https://www.gainsight.com/press/gainsight-announces-new-ai-native-services-business/); [Gainsight press: $75M ARR](https://www.gainsight.com/press/gainsight-proves-ai-native-services-model-for-retention-as-atlas-manages-over-75m-in-customer-arr/); analyst view: [Forrester](https://www.forrester.com/blogs/retention-as-a-service-is-an-intriguing-idea-heres-what-it-actually-means)
- **Rocketlane Nitro** launched ~3–4 Mar 2026 (Product Hunt lists 2 Apr 2026 — dates conflict): agents execute billable delivery tasks within project plans — migrations, system configurations, documentation, testing, validation — from SOW to go-live; three layers (Operations Automation, Delivery Governance incl. risk detection and client updates, Work Execution); Rocketlane MCP connects Claude/ChatGPT/Cursor [vendor] — [Rocketlane Nitro](https://www.rocketlane.com/nitro); [Rocketlane blog](https://blog.rocketlane.com/blogs/introducing-nitro-agentic-ai-for-psa); [DestinationCRM, 3 Mar 2026](https://www.destinationcrm.com/Articles/CRM-News/CRM-Across-the-Wire/Rocketlane-Launches-Nitro-an-Agentic-Execution-Platform-for-Professional-Services-173731.aspx)
- GE case page claims implementation time cut from 6+ months to ~30 days with Nitro agents [practitioner, vendor-published, unaudited] — [Rocketlane GE page](https://www.rocketlane.com/abx/ge)
- **Totango + Catalyst** merged 2024 (context); combined line includes Unison AI [3rd-party] — [G2 comparison](https://www.g2.com/compare/totango-catalyst-vs-churnzero-vs-totango); **ChurnZero** described as "AI-native" with custom agent builder, conversation analysis and MCP support [3rd-party listicle, unverified] — [guideflow](https://guideflow.com/blog/customer-success-software-tools)
- **Pylon**: $31M Series B (Aug 2025; a16z + Bain Capital Ventures; $51M total); AI agents aimed at B2B routing and context-gathering in Slack Connect/Teams/email; AI Agents v2 [vendor; 3rd-party] — [Pylon blog](https://usepylon.com/blog/announcing-our-31m-series-b); [Built In](https://builtin.com/articles/pylon-raises-31m-series-b-20250820); [Pylon AI Agents v2](https://usepylon.com/blog/ai-agents-v2)
- **Plain**: $15M (Feb 2025); API-first B2B support aggregating channels; customers incl. Stytch [3rd-party] — [TechCrunch 14 Feb 2025](https://techcrunch.com/2025/02/14/plain-pulls-in-15m-to-agregate-b2b-customer-services-chats-into-one-platform)
- **Gong**: MCP support announced Oct 2025 (Dynamics 365, M365 Copilot, Agentforce, HubSpot) [vendor] — [Gong press](https://www.gong.io/press/gong-introduces-model-context-protocol-mcp-support-to-unify-enterprise-ai-agents-from-hubspot-microsoft-salesforce-and-others); Mission Andromeda (25 Feb 2026) added Account Console/Account Boards for post-sale risk and expansion [vendor] — [Gong press](https://gong.io/press/gong-launches-mission-andromeda-expanding-its-revenue-ai-os-to-enablement-and-account-management); Mission Big Dipper (24 Jun 2026) agentic execution layer [vendor] — [Gong press](https://www.gong.io/press/gong-launches-mission-big-dipper-revenue-harness)
- **Clari + Salesloft** MCP Server, 14 Apr 2026 [vendor] — [Clari press](https://www.clari.com/press/clari-salesloft-forecasting-execution-mcp-server/)

### Inferences
- Implementation agents (Nitro) see *project plan + client systems they're given access to*; CS agents (Atlas/Staircase) see *email, meetings, product usage*. Neither cites access to the vendor product's own API logs or observability — so for a payments implementation, "integration health" still has to be piped in.
- Gainsight's "retention-as-a-service" is the CS analogue of outcome pricing: vendors increasingly sell owned outcomes rather than seats.

### Gaps
- Vitally, GuideCX, Arrows: no verified 2025–2026 agentic launch found (only listicle mentions).
- Totango/Catalyst and ChurnZero agent specifics unverified from primary sources.
- Thena: funding/product data conflicting and pre-window; no 2025–2026 news found.
- No fintech/payments-specific implementation outcomes from any of these vendors.

---

## 4. Observability/AIOps agents: what shipped, and does any link telemetry to customer/account context?

### Takeaway
Every major observability vendor shipped an SRE/investigation agent in the window (Datadog Bits AI SRE GA Dec 2025; PagerDuty SRE Agent GA Oct 2025; Sentry Seer GA ~Jun 2025; New Relic SRE Agent preview Feb 2026; Dynatrace autonomous SRE agents Jul 2026) and most publish MCP servers. None of the sources found productises "customer-level observability" (per-tenant SLOs joined to CRM/account context) as an agent feature; that join remains DIY.

### Cited Findings
- **Datadog Bits AI SRE**: unveiled at DASH (June 2025) in limited availability; GA 2 Dec 2025 (first of three DASH agents to GA); tested against >2,000 customer environments; HIPAA support, RBAC. Data: Datadog telemetry (metrics, logs, traces, monitors) [vendor] — [Datadog press release](https://www.datadoghq.com/newsroom/press-releases/datadog-launches-bits-ai-sre-agent-to-resolve-incidents-faster/); [Datadog DASH 2025 press](https://www.datadoghq.com/newsroom/press-releases/datadog-unveils-latest-ai-agents-to-rapidly-resolve-application-issues/)
- **Datadog MCP Server** GA ~9–10 Mar 2026 (sources differ by a day): remote MCP exposing logs, metrics, APM traces and monitor states via OAuth 2.0; AWS DevOps Agent GA with Datadog MCP integration 31 Mar 2026 (AWS claims 75% MTTR reduction — vendor) [vendor] — [Datadog press](https://www.datadoghq.com/newsroom/press-releases/datadog-launches-mcp-server/); [AWS blog](https://aws.amazon.com/blogs/devops/production-ready-autonomous-incident-resolution-with-aws-devops-agent-now-ga-and-datadog-mcp-server/)
- **PagerDuty SRE Agent** GA (changelog; ~30 Oct 2025 per roundups); Sentry connector lets the agent pull Sentry log data (connector GA reported 27 Aug 2026); branded "Paige" per one roundup [vendor; 3rd-party for dates] — [PagerDuty changelog: SRE Agent GA](https://support.pagerduty.com/main/changelog/sre-agent-is-generally-available); [PagerDuty: Sentry connector](https://support.pagerduty.com/main/changelog/new-sre-agent-connector-sentry)
- **Sentry Seer**: GA since ~June 2025, generates PRs from production error telemetry; Sentry hosted MCP (mcp.sentry.dev) for errors, performance, issue triage [3rd-party] — [Infrazen comparison](https://infrazen.io/blog/ai-sre-agents-compared-2026); [chatforest review](https://chatforest.com/reviews/monitoring-observability-mcp-servers/)
- **New Relic SRE Agent**: announced Feb 2026, preview; investigation/explanation rather than autonomous fixes; vendor survey claim of 25% faster resolution [vendor/survey via 3rd-party] — [Bronto AI SRE landscape](https://bronto.io/resources/articles/ai-sre-landscape-2026-66-tools-evaluated)
- **Dynatrace**: 27 Jul 2026 Autonomous SRE Agent, Cloud SRE Agent, no-code Agent Builder; governance emphasis, enriches investigations rather than pushing prod changes [3rd-party] — [ChannelLife](https://channellife.co.uk/story/dynatrace-adds-ai-agents-for-governed-it-operations)
- **Grafana** open-source mcp-grafana (dashboards, Prometheus, Loki, alerting, incidents, OnCall); **Honeycomb** hosted MCP (`mcp.honeycomb.io`), mostly read-only, write scope for boards/triggers/SLOs/investigations [vendor docs via 3rd-party] — [dev.to roundup](https://dev.to/grove_chatforest/monitoring-observability-mcp-servers-from-grafana-to-datadog-vendor-led-observability-meets-mcp-5cgb)
- Independent benchmark commentary: AIOps agents ~47% on ITBench, ~10% on "hard on-call," ~$6.50 per investigation; four outages where automation was the incident [practitioner essay; benchmark figures secondary] — [Ajay Kumar blog](https://www.ajayk.sh/blog/aiops-2026-incident-response-agents-mttr/)
- Per-tenant SLOs: practice documented (Nobl9, 2023, pre-window context) and recommended for agent SLOs stratified by tenant/plan, but sources are vendor content pages (Gravitee) [vendor/practitioner] — [Nobl9](https://www.nobl9.com/resources/every-customer-counts-tracking-slos-per-customer); [Gravitee](https://www.gravitee.io/corpus/gen-2378/ai-observability/ai-slos-and-slis.html)

### Inferences
- Observability MCP servers (Datadog, Sentry, Grafana, Honeycomb) + payment-provider MCP servers (Stripe, Checkout.com, Plaid) + CX/CS MCP servers (Gong, Rocketlane, Salesforce) make a triangulating "account investigator" agent technically assemblable in late 2026 — but the join key (merchant/connected-account ID ↔ trace attributes ↔ CRM account) is not productised by any vendor found.
- Honeycomb's high-cardinality model (account IDs as trace attributes) and write access to SLOs is the closest building block for per-customer SLOs, but no vendor announcement ties it to support/CS agents.

### Gaps
- No primary-source evidence of Datadog, Honeycomb, New Relic or Dynatrace shipping customer/tenant-level SLOs or account context inside their SRE agents.
- Elastic: not covered in this sweep.
- Exact GA dates for Sentry Seer and New Relic SRE Agent from primary sources not confirmed.

---

## 5. Cross-source "customer context" products: who unifies telemetry + feedback + support per account?

### Takeaway
Unification happens at two layers: enterprise search/knowledge graphs (Glean, Atlassian Rovo Teamwork Graph, Salesforce Data 360) that index tickets/CRM with permissions, and feedback-intelligence tools (Enterpret, Unwrap, Productboard Spark, Amplitude AI Feedback) that cluster tickets/calls/reviews into themes. None found joins product telemetry + API/integration health + support + revenue *per account* out of the box; vendors' own guides concede warehouse-level joins are still needed.

### Cited Findings
- **Atlassian Rovo**: Teamwork Graph indexes Salesforce data; Rovo can call Salesforce's MCP directly within user permissions and act in Salesforce with user approval [vendor] — [Atlassian blog](https://www.atlassian.com/blog/ai-at-work/connect-salesforce-to-the-teamwork-graph); Rovo MCP Gallery example summarises Intercom tickets linked to a Jira issue [vendor] — [Atlassian Rovo MCP gallery](https://www.atlassian.com/blog/rovo/rovo-mcp-gallery); Teamwork Graph tools added to Rovo MCP Server (Team '26) [vendor] — [Atlassian Rovo Team 26](https://www.atlassian.com/blog/company-news/rovo-team-26); Forrester on Rovo agents in CSM [3rd-party] — [Forrester](https://www.forrester.com/blogs/atlassian-team-26-the-new-logic-of-work/); Rovo metering change with overage billing from 3 Dec 2026 [3rd-party] — [coworker.ai](https://coworker.ai/blog/rovo-vs-glean)
- **Glean**: Freshdesk connector indexes tickets/conversations/contacts; Salesforce connector respects sharing rules, territory-based access added Mar 2026 [vendor] — [Glean release notes Mar 2026](https://docs.glean.com/release-notes/releases/2026-03-11-march-release); [Glean Service Cloud agents](https://www.glean.com/jp/agents/service-cloud)
- **Salesforce Data 360** (renamed from Data Cloud): Data 360 MCP Server developer preview (May 2026); hosted MCP servers GA from Apr 2026 [3rd-party] — [Atlan](https://atlan.com/know/ai-agent/ai-agent-applications/what-is-agentforce-360/)
- **Enterpret**: agentic customer-intelligence platform (Oct 2025) unifying 50+ feedback channels; auto-creates Jira/Linear tickets when themes cross thresholds; concedes a separate collection tool is still needed [vendor] — [Enterpret guide](https://www.enterpret.com/guides/the-6-best-tools-for-insights-teams-that-combine-research-support-and-product-analytics)
- **Productboard Spark** publicly launched Jan 2026, AI agent over insights/prioritisation/roadmaps that drafts specs [3rd-party] — [Enterpret guide](https://www.enterpret.com/guides/the-7-best-tools-to-collect-and-analyze-product-feedback-in-2026)
- **Amplitude AI Feedback** ingests support tickets, surveys, reviews, call transcripts (Zendesk, Intercom, Freshdesk integrations); **Pendo** Leo assistant for product-data questions [3rd-party] — [Enterpret guide](https://www.enterpret.com/guides/the-7-best-tools-to-collect-and-analyze-product-feedback-in-2026)
- **Unwrap** clusters tickets/surveys/reviews by underlying problem and tracks post-fix impact [vendor] — [Unwrap](https://www.unwrap.ai/post/best-product-feedback-tools-for-2026)
- Joining product events to support tickets "usually requires warehouse-level work" in Amplitude/Mixpanel/Pendo [3rd-party] — [GetDot](https://www.getdot.ai/blog/ai-tools-for-product-managers)

### Inferences
- For a payments platform, the "account context" object (merchant config + payment/failure telemetry + KYC status + tickets + calls + ARR/health) has no single owner vendor; the realistic architecture is MCP federation (provider MCP + observability MCP + CRM/CS MCP + knowledge graph) with a custom account-ID join.

### Gaps
- Snowflake/Databricks agents (Cortex Agents, Agent Bricks) not researched in this sweep.
- Pendo and Amplitude primary-source launch dates not captured.
- No vendor found offering per-account unified context specifically for fintech/payments implementations.

---

## 6. MCP adoption across these vendors (for triangulation architectures)

### Takeaway
By Dec 2026 MCP is near-universal among the relevant vendors: payments (Stripe, Adyen, Checkout.com, Plaid, Marqeta, Square), observability (Datadog GA, Sentry, Grafana, Honeycomb, PagerDuty connectors), CS/revenue (Gong, Clari/Salesloft, Rocketlane, reportedly ChurnZero), and knowledge/CRM (Atlassian Rovo, Salesforce). Maturity varies from "alpha/under active development" (Adyen 2025, Plaid Dashboard MCP) to GA (Datadog Mar 2026). Most are read-heavy with scoped write actions.

### Cited Findings
| Vendor | MCP status | What it exposes | Source |
|---|---|---|---|
| Stripe | Remote + local; agent API keys | Stripe API objects; subscription metrics (preview); Treasury | [docs](https://docs.stripe.com/mcp); [Sessions 2026](https://stripe.com/blog/everything-we-announced-at-sessions-2026) [vendor] |
| Adyen | Pilot/Alpha Jun 2025 | Checkout + Management APIs (sessions, refunds, terminals, webhooks) | [Adyen](https://www.adyen.com/the-latest/introducing-the-mcp-server-a-smarter-way-to-build-with-adyen) [vendor] |
| Checkout.com | Remote, sandbox + prod | Docs, API ref, support site, payment search/history, entities | [docs](https://www.checkout.com/docs/developer-resources/ai-tooling-for-developers/checkout-com-mcp-server) [vendor] |
| Plaid | Sandbox MCP May 2025; Dashboard MCP (dev status) | Item diagnosis, Link funnel/errors, usage | [docs](https://plaid.com/docs/resources/mcp/) [vendor] |
| Marqeta | Open source | Cards, controls, transactions, disputes | [blog](https://www.marqeta.com/blog/bringing-agentic-payments-to-life-with-marqetas-mcp-server) [vendor] |
| Square | "Improved Square MCP" + CLI | Seller business data/actions | [press](https://squareup.com/us/en/press/introducing-squaremates) [vendor] |
| Datadog | GA Mar 2026 | Logs, metrics, APM traces, monitors | [press](https://www.datadoghq.com/newsroom/press-releases/datadog-launches-mcp-server/) [vendor] |
| Sentry / Grafana / Honeycomb | Hosted / OSS / hosted | Errors & perf / dashboards, Prom, Loki, OnCall / queries, SLOs, triggers | [roundup](https://dev.to/grove_chatforest/monitoring-observability-mcp-servers-from-grafana-to-datadog-vendor-led-observability-meets-mcp-5cgb) [3rd-party] |
| Gong | Client + server, Oct 2025 | Conversation/revenue data | [press](https://www.gong.io/press/gong-introduces-model-context-protocol-mcp-support-to-unify-enterprise-ai-agents-from-hubspot-microsoft-salesforce-and-others) [vendor] |
| Clari + Salesloft | Apr 2026 | Forecast/revenue data | [press](https://www.clari.com/press/clari-salesloft-forecasting-execution-mcp-server/) [vendor] |
| Rocketlane | MCP (Nitro) | Projects, time entries, CRM push | [Nitro](https://www.rocketlane.com/nitro) [vendor] |
| Atlassian Rovo | Rovo MCP Server + Teamwork Graph tools | Jira/Confluence/JSM + graph | [Atlassian](https://www.atlassian.com/blog/company-news/rovo-team-26) [vendor] |
| Salesforce | Hosted MCP GA Apr 2026; Data 360 MCP dev preview May 2026 | CRM / Data 360 | [Atlan](https://atlan.com/know/ai-agent/ai-agent-applications/what-is-agentforce-360/) [3rd-party] |
| Third-party wrappers | StackOne, Truto, Boomi for Adyen | Managed-auth MCP over provider APIs | [StackOne](https://www.stackone.com/connectors/adyen/mcp/) [vendor] |

### Inferences
- MCP makes cross-vendor triangulation feasible, but scoping and identity are uneven (Stripe restricted/agent keys; Checkout.com Dashboard login; Plaid client_credentials; Datadog OAuth). Governance of a multi-MCP "account investigator" (least privilege, audit of agent reads/writes across a merchant's payment data) is the unsolved operational problem.
- Payment-provider MCPs are converging on exposing *the provider's view of integration health*; combined with the merchant's own observability MCP this gives two sides of an integration failure — the core of an agentic implementation-support loop.

### Gaps
- Intercom, Zendesk, Gainsight MCP server status not verified in this sweep.
- Adoption/usage numbers for any MCP server not found (no field data).
- PayPal/Braintree developer MCP (as opposed to agentic checkout) not verified.
