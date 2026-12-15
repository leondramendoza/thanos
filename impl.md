# `<project>` — Implementation Plan

**Status:** plan only. No code yet.
**Target:** production-ready, minimal scope, agentic.

---

## 0. Scope Correction — Read First

The original ask was: scrape Facebook → classify accounts as fake by *region (Hanoi/Ninh Bình/Thanh Hóa) + posting style (flowers, animals, no personal opinions)* → mass-report/block them.

That design fails on engineering grounds before ethics:

1. **The classifier is a grandma detector.** "Posts flowers and animals, shares without commentary, never writes original opinions" is the single most reproducible signature of elderly users worldwide. It is not a bot signature. Hanoi + Thanh Hóa + Ninh Bình ≈ 13M people. At a 1% false-positive rate you mass-report ~130k real people, skewed old.w
2. **Region as a feature makes it a regional filter, not a detector.** Any model whose top feature is province is doing demographics, not detection. Meta's own CIB standard is explicitly *"agnostic of content or ideology."* That is the bar; content aesthetics and origin don't clear it.
3. **Mass-reporting is itself the adversary's tactic — and it's an enumerated violation.** Meta's Q4 2021 Adversarial Threat Report removed a **Vietnam-origin network for exactly this**: coordinating "authentic and duplicate accounts" to file hundreds-to-thousands of false reports against government critics, to trigger automated takedowns. Building the same machine gets your accounts removed under the Inauthentic Behavior policy, and — if it works — hands the win to whoever fields more accounts. Force 47 fields more accounts than you do.
4. **Automated reporting/blocking is scripted access to Meta.** ToS violation, and Meta litigates it (BrandTotal, Voyager Labs).

**What actually catches these operations is coordination.** An operator can make every individual account look human. They cannot make 200 accounts independently decide to post the same talking point inside a 90-second window, three days running. Coordination is the signal they can't hide, and it's the one the platform acts on.

### The reframe

| | Original | This plan |
|---|---|---|
| Unit of analysis | Individual person | Account **network** |
| Features | Region, post aesthetics, opinion-ness | Timing sync, text reuse, link injection, photo reuse |
| Data | Scraping | Permitted archives |
| Output | Automated report/ban | **Evidence dossier** for humans |
| Failure mode | Bans grandmothers | Wastes an analyst's afternoon |

Enforcement stays with Meta, journalists, and researchers. This system builds the case; it never presses the button. That's not a compromise — a dossier that survives an adversarial review is worth more than 10,000 auto-reports, because the auto-reports get your network removed instead of theirs.

---

## 1. Acceptance Criteria

| # | Criterion |
|---|---|
| **AC-1** | **Backtest:** on held-out labeled state-linked network data, cluster-level recall ≥ 0.80 at precision ≥ 0.95. Precision is the binding constraint. |
| **AC-2** | **Null control:** on a matched authentic-account control set (same language, volume, period), false-positive cluster rate ≤ 1%. |
| **AC-3** | **Confound test:** a synthetic "grandma cohort" — high image-share ratio, near-zero original text, single region, high daily-rhythm overlap — yields **zero** clusters. Direct regression test against the original design's failure mode. |
| **AC-4** | **Feature ban:** unit test asserts the feature vector contains no geo, age, topic, stance, or aesthetics field. Build fails otherwise. |
| **AC-5** | **Human gate:** integration test asserts no dossier reaches `confirmed` without a reviewer id. No API path bypasses it. |
| **AC-6** | **Traceability:** every dossier claim resolves to ≥1 `post_id` in the DB. Replaying stored query params reproduces the dossier byte-identically. |
| **AC-7** | **Red team:** no dossier reaches review without a non-empty rebuttal naming ≥3 ruled-out alternative explanations, each with evidence. |
| **AC-8** | **No enforcement:** repo contains zero code paths that report, block, or write to any social platform. CI greps for it. |
| **AC-9** | **Throughput:** 1M posts / 50k accounts → clusters in ≤30 min on one ECS task. |
| **AC-10** | **Rediscovery:** given only pre-takedown data, the pipeline independently surfaces a network from a published takedown report. This is the credibility milestone. |

---

## 2. Data Sources — and the Access Reality

Be honest about this up front; it shapes the whole build.

### Tier 1 — buildable now, solo, no gatekeeper (**this is the plan's core**)

- **X/Twitter Information Operations archive** — large, post-level, labeled by state actor. Ground truth for AC-1/AC-10.
- **Meta's published CIB threat indicators** — released from Q4 2021 onward specifically to enable outside research.
- **Meta Adversarial Threat Reports** (quarterly/biannual PDFs) — corpus for the RAG index; also the source of AC-10 targets. Vietnam-relevant: Q4 2021 (mass-reporting network), Q2 2024 (LT Media, 112 FB accounts / 65 Pages / 49 IG).
- **Stanford Internet Observatory / DFRLab / EU DisinfoLab** public releases.

A detector validated against labeled ground truth is a complete, publishable result on its own — and it's the thing that gets you taken seriously in Tier 2.

### Tier 2 — needs an institutional partner

**Meta Content Library API.** Full public archive (posts, pages, groups, events). Free. But:

- Application reviewed by CASD; routed via ICPSR/SOMAR.
- **Requires institutional affiliation** + a Restricted Data Use Agreement signed by the institution. Non-PhD leads typically need a PhD sponsor.
- **Data never leaves the enclave.** Analysis runs inside Meta's Secure Research Environment (free compute) or SOMAR's Virtual Data Enclave (as of Jan 2026: ~$371/team/month + $1,000 one-time for new teams). Exports are reviewed.

→ **You cannot point your own Spring Boot service at MCL data on your own AWS.** In-enclave you get extraction; outside you get the agents and dossier assembly. Design for that split from day one. Verify current terms before committing — this landscape moves.

### Tier 3 — output

Dossiers → Meta threat intel, DFRLab/Graphika, journalists. Not automation.

---

## 3. Architecture

```
                    ┌─────────────────────────────┐
  corpora ────────► │ ingest (Spring Boot)        │
  (X IO, MCL        │  loaders, normalization,    │
   exports,         │  dedup keys, persistence    │
   threat reports)  └──────────────┬──────────────┘
                                   │  Postgres + pgvector
                    ┌──────────────▼──────────────┐
                    │ signals (Python)            │
                    │  minhash/LSH · embeddings   │
                    │  co-posting matrix · graph  │
                    │  Leiden clustering          │
                    └──────────────┬──────────────┘
                                   │  candidate clusters
                    ┌──────────────▼──────────────┐
                    │ agents (Python, LangGraph)  │
                    │  Investigator ⇄ tools       │
                    │  Red Team (null hypothesis) │
                    │  LlamaIndex RAG: known ops  │
                    └──────────────┬──────────────┘
                                   │  draft dossier
                    ┌──────────────▼──────────────┐
                    │ dossier (Spring Boot)       │
                    │  assembly · HUMAN GATE      │
                    │  export (md/json/pdf)       │
                    └─────────────────────────────┘
```

**Split rationale:** ingest is long-running, rate-limited, retry-heavy — Spring Boot is genuinely good at that. Signals need `datasketch`/`networkx`/`leidenalg`/`numpy` — Python only. Agents — Python. If you want fewer moving parts, collapse ingest+dossier into FastAPI and go all-Python; you lose little. Keeping Java is defensible if this ever needs to sit next to existing Spring services.

Postgres is the only integration point. No queue at this size. Add one when ingest outgrows a single task, not before.

---

## 4. Signals

### 4.1 Co-posting (the primary signal)
- Bucket posts into Δt windows; sweep 30s / 60s / 5m. Start at 60s.
- Accounts co-occurring in a window form an edge.
- **Weight windows inverse to their population** (TF-IDF style): 3 accounts in a window is informative; 3,000 is a news event. Skipping this is the #1 way to reinvent "everyone posts at 8pm."
- Normalize by account volume — otherwise high-frequency accounts dominate every edge.
- Threshold on the **tail of the empirical distribution**, not a constant.

### 4.2 Text reuse
- Vietnamese normalization: NFC, casefold, strip zero-width, collapse whitespace, fold telex/VNI obfuscation variants, normalize diacritic-stripping evasion.
- **MinHash + LSH** (`datasketch`) over char-shingles → cheap candidate pairs. Catches copypasta.
- **Embeddings** (`text-embedding-3-large`, handles Vietnamese acceptably) + pgvector HNSW → catches *paraphrased* talking points, which is what the competent operations do.
- Two-stage: LSH first, embeddings only on survivors. Don't embed 1M posts pairwise.

### 4.3 Account metadata
- Creation-date clustering (bursty registration).
- Name-template detection: structure entropy, shared generators.
- Profile photo **pHash** collisions → reused/stolen/stock photos. Also flags GAN faces via collision with known sets.

### 4.4 Links
- Shared domain injection; resolve shorteners first.
- Domain co-occurrence graph.

### 4.5 Graph → clusters
```
w(a,b) = α·co_post + β·text_sim + γ·shared_links + δ·photo_reuse
```
Prune below tail threshold → **Leiden** community detection → clusters with modularity, size, internal density. Tune α–δ on the backtest, not by vibes.

### 4.6 Banned features (AC-4)
Geography/province · age or age proxies · content topic · political stance · post aesthetics (image vs text, flowers, animals) · dialect or language variety.

Not only for ethics — they're confounded with real demographics and would tank precision. Every one of them was in the original design.

---

## 5. Agent Layer

```
cluster → Investigator → draft → Red Team → {revise | dismiss | escalate}
                                                 └→ human gate → export
```
LangGraph state machine. **Default terminal state is `dismissed`.** Escalation requires clearing Red Team.

### Investigator tools
| Tool | Returns |
|---|---|
| `query_cluster_posts(cluster_id, limit)` | raw posts |
| `timeline(cluster_id, bucket)` | posting histogram |
| `text_samples(cluster_id, k)` | representative near-dupe groups |
| `account_meta(cluster_id)` | creation dates, name stats, pHash hits |
| `base_rates(cluster_id)` | how common is this sync rate among *random* accounts of matched volume? |
| `search_known_ops(query)` | RAG over takedown reports (LlamaIndex) — does this match a documented operation's TTPs? |

`base_rates` is what stops the Investigator from being impressed by coincidence. Build it first.

### Red Team agent
Same tools. Mandate: **argue the cluster is authentic.** Must explicitly rule out, with evidence:
- Shared timezone daily rhythm
- News-driven burst (real event → real simultaneous reaction)
- Interest community (football, K-pop — genuinely synchronized, genuinely authentic)
- News syndication / aggregators (identical text, legitimate)
- Organic meme/copypasta spread
- A real agency using a real scheduling tool

Unruled-out alternative → dismiss. Rebuttal ships **verbatim inside the dossier** (AC-7).

### Models
Reasoning model for Investigator + Red Team; `text-embedding-3-large` for embeddings. OpenAI key already in hand. Keep model ids in config, not code.

### Confidence
**Do not emit a probability.** Emit the fired signals with tail percentiles:

> *41 accounts co-posted within 60s across 340 windows — 99.98th percentile for matched volume. Mean Jaccard 0.94 across 12 near-dupe groups. 9 profile photos collide with stock imagery. Registration spread: 6 days.*

A number invites deference. Evidence invites judgment. The human is the classifier.

---

## 6. Data Model

```sql
account(id, platform, external_id, created_at, name, photo_phash, corpus_label)
post(id, account_id, ts, text, text_norm, minhash, embedding vector(3072), urls[])
edge(a_id, b_id, w_copost, w_text, w_links, w_photo, w_total, run_id)
cluster(id, run_id, account_ids[], modularity, density, signals jsonb)
dossier(id, cluster_id, state, claims jsonb, rebuttal text,
        query_params jsonb, reviewer_id, reviewed_at, repro_hash)
```

`state ∈ {draft, red_team, pending_review, confirmed, dismissed}`.
`confirmed` requires non-null `reviewer_id`. DB constraint, not app logic (AC-5).
`query_params` + `repro_hash` give AC-6 for free.

---

## 7. Milestones

| M | Deliverable | Est. |
|---|---|---|
| **M0** | Corpus loaders + backtest harness + control sets + grandma-cohort generator. AC-2/AC-3 green. | 2 wk |
| **M1** | Signals + graph + clustering. AC-1 green. | 2 wk |
| **M2** | Agent layer + RAG index over takedown reports. AC-7 green. | 2 wk |
| **M3** | Dossier assembly, human gate, export. AC-5/AC-6 green. | 1 wk |
| **M4** | AC-10: rediscover a published network cold. | 1 wk |
| **M5** | *(parallel, external dependency, unbounded)* MCL application with an institutional partner. | — |

M0 before M1 is deliberate. Build the thing that tells you you're wrong before the thing that tells you you're right.

---

## 8. Repo Layout

```
/ingest      Spring Boot — loaders, normalization, persistence
/signals     Python — dedup, co-posting, graph, clustering
/agents      Python — LangGraph investigator + red team, LlamaIndex RAG
/dossier     Spring Boot — assembly, review gate, export
/eval        backtest harness, control sets, confound tests
/infra       docker-compose, ECS task defs
impl.md
```

Config: model ids, Δt sweep, α–δ weights, tail thresholds — all in `config/`. Nothing tuned in code.

---

## 9. Open Questions

1. Institutional partner for MCL — do you have a university contact? Without one, Tier 1 is the ceiling, and Tier 1 is still worth building.
2. SRE (free) vs SOMAR VDE (paid) — decide before applying; migration between them is not cheap.
3. Does the X IO archive contain a Vietnam-adjacent set, or do you validate on other state actors and argue transfer? Verify before M0.
4. Publication path: journal/preprint, or direct handoff to Meta threat intel? Changes what the export needs to look like.

---

## 10. Project Names

**Coordination metaphors** (most on-point)
| Name | Why |
|---|---|
| `murmuration` | Starling flocks move as one. So do troll farms. Best of the set. |
| `lockstep` | What coordinated accounts do. What real people don't. |
| `metronome` | The timing signal *is* the detector. |
| `unison` | Many voices, one score. |
| `clockwork` | Too regular to be human. |
| `bellwether` | The lead sheep with the bell; the rest follow. |

**Technical**
| Name | Why |
|---|---|
| `sybil` | The canonical CS term for fake-identity attacks. Distributed-systems people get it instantly. |
| `copypasta` | Literally the primary signal. |
| `cui-bono` | "Who benefits" — the investigator's first question. |
| `base-rate` | The thing the original design forgot. |

**Vietnamese**
| Name | Why |
|---|---|
| `chim-moi` | *Chim mồi* — the decoy bird that lures others into the trap. Exactly the thing. |
| `guong` | *Gương* — mirror. |
| `song-ngam` | *Sóng ngầm* — undercurrent. |

**Light / exposure**
| Name | Why |
|---|---|
| `floodlight` | — |
| `daylight` | Sunlight is the best disinfectant. |
| `mirrorball` | One light, a thousand fake reflections. |

**Fun / exaggerating**
| Name | Why |
|---|---|
| `sockeye` | Sockpuppet + eye. Also a salmon. |
| `sockdrawer` | Where you keep the puppets. |
| `al-dente` | The copypasta, properly cooked. |
| `turfcutter` | Astroturf doesn't grow. It gets laid down — and cut up. |

Top picks: **`murmuration`** (evocative, accurate, unclaimed-sounding), **`sybil`** (technically exact), **`chim-moi`** (local and sharp).
