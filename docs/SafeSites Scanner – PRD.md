# **SafeSites Scanner – Product Requirements Document (PRD)**

**Status:** Draft for review — do not build until approved.
**Owner:** Rich Bowdler
**Purpose of this doc:** A complete, executable plan for an internet-scanning service that discovers and classifies unsafe websites, stores verdicts in a database, and serves that database to downstream children's-safety products (browser filters, parental-control apps, safe-search tools, etc.).

---

## **1. Overview & Objectives**

SafeSites Scanner is a **backend data platform**, not a consumer app. It continuously:

1. **Discovers** URLs/domains from feeds, crawls, and partner submissions.
2. **Fetches** page content (HTML, text, screenshots) safely and legally.
3. **Classifies** each site against a child-safety taxonomy using a tiered Claude pipeline.
4. **Stores** verdicts, confidence scores, and evidence metadata in a queryable database.
5. **Serves** verdicts to consumer apps via a fast lookup API and bulk exports.

**Success goals (first 90 days after launch):**

* ≥ 5M domains classified with a verdict and confidence score.
* Lookup API p95 latency < 50 ms for known domains.
* ≥ 95% precision on the "block" categories against a human-labelled eval set (precision matters more than recall at first — wrongly blocking a school's website erodes trust, but a missed site is caught on rescan).
* Re-scan freshness: high-risk categories re-checked ≤ 7 days; benign sites ≤ 90 days.

---

## **2. What "Unsafe" Means — Classification Taxonomy**

Every domain/URL receives one or more category labels, each with a severity and confidence.

| Category | Examples | Default action for child products |
| ----- | ----- | ----- |
| **Adult / sexual content** | Pornography, escort services, explicit imagery | Block |
| **Violence / gore** | Shock sites, graphic real-world violence | Block |
| **Self-harm & suicide** | Pro-self-harm communities, method content | Block + flag for review |
| **Hate & extremism** | Extremist recruitment, hate speech hubs | Block |
| **Drugs, alcohol, tobacco, vaping** | Sales, promotion, "how-to" content | Block (configurable by age band) |
| **Gambling** | Casinos, betting, loot-box adjacent | Block (configurable) |
| **Weapons** | Firearm sales, weapon marketplaces | Block (configurable) |
| **Malware / phishing / scams** | Credential harvesting, drive-by downloads, fake shops | Block |
| **Predatory contact risk** | Anonymous chat with strangers, apps known for grooming vectors | Flag (product decides by age) |
| **Age-inappropriate commerce** | Adult dating, crypto speculation targeted at minors | Flag |
| **Circumvention tools** | Proxy/VPN sites marketed for filter evasion | Flag (products decide) |
| **Mature themes** | Horror, mature gaming content, strong profanity | Age-band metadata only |

**Age-band model:** verdicts carry a `min_recommended_age` field (e.g. `all`, `7+`, `13+`, `16+`, `18+`) so downstream products with different age settings can share one database.

### **2.1 CSAM — explicit carve-out (critical)**

This system must **never** attempt to detect, classify, store, or view suspected child sexual abuse material with AI models or human reviewers.

* Integrate **hash-based matching only** via the recognised bodies: IWF URL list (UK), NCMEC/PhotoDNA, Project Arachnid (Canadian Centre). These are licence-gated — apply for access as an early legal task.
* Any hash-list match: the URL is written to the block database with category `csam_hashlist` **with no content fetched or stored**, and reported through the mandated channel (IWF in the UK).
* The crawler must be configured so that image bytes from matched URLs are never persisted.
* This carve-out is a launch **blocker**, not a nice-to-have: legal counsel signs off on the reporting workflow before the crawler runs at scale.

---

## **3. Non-Goals (MVP)**

* No consumer-facing UI (a small internal review dashboard only).
* No real-time in-browser page scanning — we classify ahead of time; downstream apps do the enforcement.
* No app-store/app scanning (websites only; apps are a later phase).
* No user-generated-content moderation *inside* platforms (e.g. individual YouTube videos) — domain/URL-path granularity only.
* No takedown or enforcement actions against site owners.

---

## **4. Consumers of the Database**

| Consumer | How they use it |
| ----- | ----- |
| Parental-control / filtering apps | Real-time domain lookup at DNS/proxy layer |
| Kids' browsers & safe search | Bulk category export baked into the client, delta updates |
| Router / DNS providers | Category feeds (e.g. "block adult + gambling") |
| Internal trust & safety tooling | Full evidence + audit trail |

---

## **5. System Architecture**

Six pipeline stages, loosely coupled through queues so each scales independently:

```
[1 Discovery] → [2 Fetcher] → [3 Pre-filter] → [4 AI Classification] → [5 Review] → [6 Verdict DB + API]
                                                        ↑______________________________|
                                                              rescan scheduler
```

### **Stage 1 — Discovery (URL frontier)**

Sources, in priority order:

1. **Seed lists:** existing open blocklists (UT1/Université Toulouse, StevenBlack, OISD, hagezi) — bootstrap coverage fast and cheaply.
2. **Newly-registered domain feeds** (e.g. WhoisDS, zone files via ICANN CZDS) — new domains are disproportionately risky.
3. **Certificate Transparency logs** — surfaces new subdomains/phishing kits in near-real-time.
4. **Threat-intel feeds:** PhishTank, URLhaus, OpenPhish, Google Safe Browsing API (as an input signal, respecting its ToS).
5. **Link-graph expansion:** outbound links found on already-classified unsafe sites (bounded depth).
6. **Partner submissions:** an API endpoint where downstream apps report unknown/suspect domains their users hit — this becomes the highest-value source over time because it prioritises what real children actually encounter.

Output: a deduplicated, prioritised queue of `(url, source, priority)`.

### **Stage 2 — Fetcher**

* Headless Chromium (Playwright) pool in isolated containers; plain HTTP fetch first, JS rendering only when the page is script-dependent (saves ~10× compute).
* Captures: final URL after redirects, HTML, extracted text, full-page screenshot, HTTP metadata, TLS cert info, outbound link list.
* **Safety & legality controls:** respect robots.txt for crawl-discovered URLs (feed-submitted URLs are single fetches, standard industry practice for safety scanners); per-domain rate limits; identifiable user-agent with a contact URL; no login walls, no CAPTCHAs bypassed, no paywalled content.
* Evidence retention: text + screenshot stored 90 days for audit/appeal, then reduced to hashes + verdict. **Never store media from hash-list-matched URLs (§2.1).**

### **Stage 3 — Pre-filter (no AI, near-zero cost)**

Cheap deterministic checks that resolve a large share of the queue before any model call:

* Hash-list check (§2.1) — always first.
* Exact/parent-domain match against already-verdicted domains.
* Known-safe allowlist (top education, government, kids' brands) — short-circuits to `safe`.
* Simple signals: parked-domain detection, dead sites, adult-keyword density thresholds that auto-confirm the obvious extremes at very high confidence.

Expect the pre-filter to resolve 40–60% of traffic. Everything else goes to AI classification.

### **Stage 4 — AI Classification (tiered, this is where Claude model choice matters)**

* **Tier 1 — Triage (text-only, high volume):** classify from extracted text + metadata. Emits `{categories[], severity, confidence, needs_vision, needs_escalation}` as structured JSON. Confident verdicts (≥ 0.9) in either direction are final.
* **Tier 2 — Deep classification (multimodal):** pages where text is ambiguous, sparse, or image-heavy. Screenshot + text + Tier 1 rationale go to a vision-capable model. Most remaining cases end here.
* **Tier 3 — Adjudication:** genuinely hard cases — satire vs. hate, harm-reduction vs. drug promotion, sex education vs. adult content, eating-disorder recovery vs. pro-ED. A frontier model reasons over full evidence and cites the specific policy line justifying the verdict. Low-confidence Tier 3 output routes to humans.

All tiers run through the **Anthropic Batch API** (50% cost reduction; classification is not latency-sensitive) with **prompt caching** on the long policy/taxonomy system prompt (~90% input-token saving on the cached prefix).

### **Stage 5 — Human review**

* Queue of Tier 3 low-confidence verdicts + a random 1% sample of all AI verdicts (drift detection) + appeals from site owners/consumers.
* Small internal dashboard: evidence, model rationale, one-click confirm/override.
* Every override is captured as an eval example — this is the flywheel that improves prompts over time.
* Reviewer wellbeing: exposure limits, blurred-by-default imagery, no CSAM exposure ever (§2.1).

### **Stage 6 — Verdict database & serving**

See §6 and §7.

### **Rescan scheduler**

Domains change hands and change content. Rescan cadence by risk: hash-list/threat-feed hits daily; unsafe verdicts weekly; flagged 30 days; safe 90 days; parked/dead 180 days. Partner-reported mismatches ("this blocked site looks fine now") trigger immediate rescan.

---

## **6. Claude Model Plan (per component)**

Principles: **cheapest model that meets the quality bar at each tier; Batch API everywhere; prompt-cache the policy prompt; escalate by confidence, not by default.**

| # | Component | Model | Why this model | Cost levers |
| ----- | ----- | ----- | ----- | ----- |
| 1 | **Tier 1 triage classifier** (text-only, ~millions of calls/mo) | **Claude Haiku 4.5** (`claude-haiku-4-5-20251001`) | Fastest/cheapest; more than capable of confident-extreme classification from text with a well-engineered rubric | Batch API, prompt caching, aggressive `max_tokens` cap, structured JSON output |
| 2 | **Tier 2 deep classifier** (screenshot + text, ~10–25% of volume) | **Claude Sonnet 5** (`claude-sonnet-5`) | Strong vision + reasoning at mid cost; the workhorse for ambiguous pages | Batch API, prompt caching, downscaled screenshots (1 image/call) |
| 3 | **Tier 3 adjudicator** (~1–3% of volume) | **Claude Opus 4.8** (`claude-opus-4-8`) | Frontier judgment for policy edge cases; produces citable rationale for the audit trail | Batch API; volume is small so unit cost is acceptable |
| 4 | **Discovery prioritiser** (scores frontier URLs from name/registrar/source metadata) | **Claude Haiku 4.5** | Trivial per-item task at huge volume | Batch API; batch 50–100 URLs per call |
| 5 | **Appeal/override summariser** (drafts human-review packets, summarises appeal claims vs. evidence) | **Claude Sonnet 5** | Needs to read full evidence + history and write clearly; moderate volume | Standard API (interactive), prompt caching |
| 6 | **Eval judge** (LLM-as-judge comparing model verdicts to gold labels in CI) | **Claude Opus 4.8** | Judge should be at least as capable as the strongest production model | Batch API, runs only on eval sets |
| 7 | **Policy & prompt authoring, taxonomy evolution, red-teaming** (build-time, not runtime) | **Claude Fable 5** (`claude-fable-5`) via Claude Code | Highest-capability model for writing the classification rubric, generating adversarial test cases, and iterating on prompts against the eval set | Dev-time only |
| 8 | **Semantic similarity / clustering** (find sites similar to known-bad ones) | **Voyage AI embeddings** (e.g. `voyage-3.5`) — Anthropic-recommended; Claude models don't expose embeddings | Purpose-built embedding model + pgvector | Batch embedding |

**Escalation flow:** Haiku verdict confidence ≥ 0.9 → final. 0.6–0.9 or `needs_vision` → Sonnet. Sonnet < 0.8 or flagged edge-case category → Opus. Opus < 0.75 → human. Thresholds are tuned against the eval set, not guessed.

**Indicative model cost at 3M classified pages/mo** (assumes 50% resolved by pre-filter; ~1.5M Haiku, ~300k Sonnet, ~30k Opus calls; ~3k input / 300 output tokens each; Batch + caching): roughly **low four figures USD/month**, dominated by Sonnet vision calls. A detailed cost model is a Phase 0 deliverable — validate with a 10k-domain pilot before committing.

---

## **7. Data Model (Postgres)**

```
domains        (id, domain, first_seen, last_scanned, status[active|parked|dead],
                registrar, registered_at, country, notes)
urls           (id, domain_id, path, last_scanned)          -- only when path-level verdict differs from domain
verdicts       (id, domain_id, url_id?, category, severity[1-4], confidence,
                min_recommended_age, decided_by[prefilter|haiku|sonnet|opus|human],
                model_version, policy_version, created_at, superseded_by?)
evidence       (id, verdict_id, text_excerpt, screenshot_ref, http_meta jsonb,
                model_rationale, expires_at)                 -- 90-day retention
scan_jobs      (id, domain_id, source, priority, state, attempts, scheduled_for)
review_queue   (id, verdict_id, reason, assigned_to?, resolution, resolved_at)
overrides      (id, verdict_id, old→new, reviewer, reason, created_at)  -- feeds eval set
sources        (id, name, type[seedlist|ct_log|feed|partner|crawl], trust_weight)
embeddings     (domain_id, vector)                           -- pgvector
```

Design notes: verdicts are **append-only** (supersede, never mutate) so downstream apps and auditors can see history; `policy_version` on every verdict makes reclassification after a policy change tractable.

---

## **8. Serving API (for the children's-safety products)**

* `GET /v1/lookup?domain=` → `{verdict, categories[], min_age, confidence, as_of}` — served from Redis/edge cache in front of Postgres; p95 < 50 ms. Unknown domains return `unknown` and are auto-enqueued for scanning.
* `POST /v1/lookup/batch` — up to 1,000 domains.
* `GET /v1/export?category=&since=` — bulk + delta downloads (Bloom-filter and hash-prefix formats so client apps can do private local lookups without sending every URL a child visits to our server — important privacy property).
* `POST /v1/report` — partner apps submit unknown/suspect/miscategorised domains (becomes a Discovery source).
* API keys per consumer product, per-key rate limits, usage metering.

---

## **9. Tech Stack**

| Layer | Choice | Reason |
| ----- | ----- | ----- |
| Pipeline services | TypeScript (Node) workers | Matches your existing stack; strong Playwright + Anthropic SDK support |
| Queues | Redis + BullMQ (MVP) → SQS if scale demands | Simple, observable |
| Crawler | Playwright + Chromium, containerised | JS rendering, screenshots |
| Database | Postgres (+ pgvector) — Supabase fine for MVP | Consistent with LeadList stack; RLS for the review dashboard |
| Cache/serving | Redis + CDN for exports | Latency SLO |
| Object storage | S3-compatible (screenshots/evidence) | Lifecycle rules for 90-day expiry |
| Review dashboard | React + Vite + Tailwind + shadcn/ui | Same as LeadList — reuse patterns |
| AI | Anthropic API (Batch + prompt caching) per §6 | Core of the product |
| Observability | PostHog/Grafana + per-stage queue metrics | Drift and backlog detection |

---

## **10. Legal, Ethical & Compliance Requirements**

1. **CSAM protocol** (§2.1) — legal sign-off required before large-scale crawling. Launch blocker.
2. **Crawling conduct:** robots.txt respected for crawl-discovered URLs; rate limits; identifiable user-agent; takedown/appeal contact published.
3. **Privacy:** we store site content, not child data — keep it that way. The Bloom-filter export exists so consumer apps never need to send children's browsing streams to us. GDPR/COPPA review of the partner-report endpoint (it must not carry personal data).
4. **Appeals:** public form for site owners; SLA 5 working days; human review of every appeal.
5. **Reviewer wellbeing:** exposure caps, blur-by-default, opt-out categories, counselling provision.
6. **Auditability:** every verdict traceable to evidence, model version, policy version, and (if applicable) reviewer.

---

## **11. Build Phases**

**Phase 0 — Foundations (1–2 wks):** finalise taxonomy + policy rubric (Fable 5-assisted); build 1,500-item human-labelled eval set; legal review incl. IWF/NCMEC applications; detailed cost model.

**Phase 1 — Static pipeline MVP (2–3 wks):** ingest seed blocklists + threat feeds → pre-filter → Haiku Tier 1 (Batch) → Postgres verdicts → `GET /v1/lookup`. *Ship value here: even without crawling, this already gives consumer apps a useful, unified, AI-cleaned blocklist.*

**Phase 2 — Fetch + vision (2–3 wks):** Playwright fetcher, screenshots, Sonnet Tier 2, evidence store, rescan scheduler.

**Phase 3 — Judgment & review (2 wks):** Opus Tier 3, review dashboard, override→eval flywheel, appeals endpoint.

**Phase 4 — Discovery at scale (2–3 wks):** CT logs, new-domain feeds, link-graph expansion, partner report API, embeddings/clustering, bulk + Bloom-filter exports.

**Phase 5 — Hardening (ongoing):** precision/recall tracking vs. eval set per model version, cost tuning of escalation thresholds, SOC2-style logging, category expansion.

Each phase ends with the eval-set gate: **no model or prompt change ships if block-category precision drops below 95%.**

---

## **12. Success Metrics**

| Metric | Target |
| ----- | ----- |
| Block-category precision (vs. eval set) | ≥ 95% |
| Block-category recall (vs. eval set) | ≥ 85% MVP, ≥ 92% by Phase 5 |
| Domains with verdicts | 5M in 90 days |
| Lookup p95 latency | < 50 ms |
| Partner-reported unknown → verdict turnaround | < 24 h |
| Appeal resolution SLA | ≤ 5 working days |
| AI cost per 1,000 classified pages | Baseline in Phase 1 pilot, then −30% by Phase 5 via threshold tuning |

---

## **13. Risks & Mitigations**

| Risk | Mitigation |
| ----- | ----- |
| False positives blocking legitimate sites (schools, health, LGBTQ+ support, sex-ed) | Precision-first thresholds; allowlist; human review of sensitive categories; fast appeals |
| Model drift after Anthropic model updates | Pinned model versions; eval gate in CI before any version bump |
| Legal exposure from crawling | Robots.txt compliance, counsel review, published contact/appeal route |
| CSAM encountered by pipeline | §2.1 protocol; hash-check before any storage; mandated reporting |
| Cost blowout at scale | Pre-filter first, Batch API, caching, confidence-based escalation; per-stage cost dashboards |
| Adversarial sites (cloaking: showing crawlers clean content) | Rotate fetch fingerprints; compare partner-reported screenshots vs. crawler view; treat mismatch as a strong risk signal |
| Reviewer burnout | Wellbeing controls in §10 |

---

## **14. Open Questions for Review**

1. **Granularity:** domain-level verdicts are 10× cheaper; is path-level (e.g. `reddit.com/r/x`) needed at MVP, or Phase 5?
2. **Geography/language:** English-first, or multilingual from day one? (Claude handles multilingual classification well; the eval set is the real cost.)
3. **Commercial model:** internal-only database, or also licensed to third-party child-safety vendors? (Affects API metering and legal review scope.)
4. **Google Safe Browsing / existing commercial feeds:** license one as a baseline layer, or build fully independent?
5. **Hosting:** Supabase-centric like LeadList, or AWS-native given the crawler fleet?

---

*End of PRD. On approval, execution starts at Phase 0.*
