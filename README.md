# KLARITEE

**Headless Geometric Contract Verification Engine**

`< 0.1s` execution on 32 KB contracts · Zero token spend · Zero data retention · Canonical JSON + SHA-256 receipts

`klaritee.com` · `focus.klaritee.com` · `klaritee.com/discovery`

---

## Stop Burning LLM Tokens to Parse Contracts

Most automated contract review systems spend **99%+ of their token budget** having language models repeatedly read, map defined terms, trace cross-references, and verify playbook rules across 40–100+ page agreements before generating a single redline.

**Klaritee Focus** (`klaritee-level-one`) runs locally in deterministic code **before** a language model ever touches a document:

* **99.20% to 100.00% Token Reduction:** Resolves structure, **1,967 legal terms** (**2,547 aliases** across 21 categories), numerical dependencies, and playbook violations locally at `0` token cost—passing only compact JSON deltas downstream when generative phrasing is needed.
* **Sub-Second Execution:** Evaluates a 32 KB contract in roughly **a tenth of a second** (`< 0.1s`, and a contract ten times that size in under `1 second`) with zero third-party API latency or rate limits, backed by **420 automated tests**.
* **Zero Data Custody Risk:** Self-host via local HTTP REST API (`localhost:3002`), CLI, or Model Context Protocol (MCP) server. Raw contract text never leaves your infrastructure.
* **Cryptographic Audit Receipts:** Outputs byte-for-byte identical canonical JSON with exact UTF-16 character offsets and six layered SHA-256 hashes.

---

## Demo Illusion vs. Production Break-Even (\$250 / Seat / Month)

Single-shot prototype prompts (`$0.09–$0.38/run`) hide production unit economics. Once engineering adds multi-turn cross-reference checks, playbook loops, and reasoning passes (`$5.06–$25.31/run`), flat-rate seats breach the **80% SaaS gross-margin threshold** (`$35.00` monthly inference budget after `$15.00` hosting/support COGS) at just **1.4 to 6.9 contracts per month**.

Klaritee restores single-pass cost structure while preserving full multi-rule accuracy:

| Architecture / First-Pass Mode | Cost / Run | Max Runs for 80% Margin (\$35 Budget) | Cash Break-Even (0% Margin) | Gross Margin @ 50 Runs / Mo |
| :--- | :--- | :--- | :--- | :--- |
| **Single-Pass Low** (Basic 1-shot extraction) | \$0.0900 | 388.9 runs | 2,611.1 runs | 92.20% |
| **Single-Pass High** (Full 1-shot prompt) | \$0.3800 | 92.1 runs | 618.4 runs | 86.40% |
| **Multi-Turn Loop** (Mid-tier models, \$3/\$15) | \$5.0625 | 6.9 runs | 46.4 runs | -7.25% |
| **Frontier Reasoning** (Complex 77–137p redline) | \$10.7700 | 3.2 runs | 21.8 runs | -121.40% |
| **Multi-Turn Loop** (Flagship / long ctx, \$15/\$75) | \$25.3125 | 1.4 runs | 9.3 runs | -412.25% |
| **Klaritee Hybrid** (Mid-tier redline on JSON delta) | **\$0.0405** | **864.2 runs** | **5,802.5 runs** | **93.19%** |
| **Klaritee Hybrid** (Flagship redline on JSON delta) | **\$0.2025** | **172.8 runs** | **1,160.5 runs** | **89.95%** |
| **Klaritee Standalone** (Local deterministic pass) | **\$0.0000** | **Unlimited** | **Unlimited** | **94.00%** |

---

## Production Token-Savings Benchmark (1,000 to 100,000 Runs)

In production pipelines, a 15-turn automated review loop re-ingests system prompts, playbooks, a 60-page contract, and reasoning tokens across every tool call (`~1,425,000` input / `52,500` output tokens per run). Pre-processing with Klaritee eliminates those recursive context loops—reducing downstream LLM usage to **1 targeted call** (`6,000` input / `1,500` output tokens) in **Hybrid Mode**, or **`0` tokens** in **Standalone Verification Mode**:

| Contract Volume | Raw Loop Spend (Mid-Tier) | Klaritee Hybrid (99.2% Cut) | Net Savings (Mid-Tier) | Raw Loop Spend (Flagship) | Klaritee Hybrid (99.2% Cut) | Net Savings (Flagship) | Klaritee Standalone |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1,000 runs** | \$5,062.50 | \$40.50 | **\$5,022.00** | \$25,312.50 | \$202.50 | **\$25,110.00** | **\$0.00** |
| **5,000 runs** | \$25,312.50 | \$202.50 | **\$25,110.00** | \$126,562.50 | \$1,012.50 | **\$125,550.00** | **\$0.00** |
| **10,000 runs** | \$50,625.00 | \$405.00 | **\$50,220.00** | \$253,125.00 | \$2,025.00 | **\$251,100.00** | **\$0.00** |
| **25,000 runs** | \$126,562.50 | \$1,012.50 | **\$125,550.00** | \$632,812.50 | \$5,062.50 | **\$627,750.00** | **\$0.00** |
| **50,000 runs** | \$253,125.00 | \$2,025.00 | **\$251,100.00** | \$1,265,625.00 | \$10,125.00 | **\$1,255,500.00** | **\$0.00** |
| **100,000 runs** | \$506,250.00 | \$4,050.00 | **\$502,200.00** | \$2,531,250.00 | \$20,250.00 | **\$2,511,000.00** | **\$0.00** |

*Benchmark basis: Mid-tier production rates at \$3.00 / \$15.00 per 1M input/output tokens (\$5.0625/run raw vs. \$0.0405/run hybrid); Flagship / long-context rates at \$15.00 / \$75.00 per 1M input/output tokens (\$25.3125/run raw vs. \$0.2025/run hybrid).*

---

## SaaS Gross-Margin Recovery (\$250 / Seat / Month)

When contract software vendors charge a flat monthly seat fee, recursive LLM pipelines push gross margins negative as user adoption grows. Inserting Klaritee restores **85.90% to 94.00% software-grade gross margins** across every usage tier:

| Monthly Usage / Seat | Raw Margin (Mid-Tier) | Klaritee Hybrid (Mid-Tier) | Raw Margin (Flagship) | Klaritee Hybrid (Flagship) | Klaritee Standalone |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **10 Contracts** (Light) | 73.75% | **93.84%** | -7.25% | **93.19%** | **94.00%** |
| **25 Contracts** (Median) | 43.38% | **93.59%** | -159.12% | **91.97%** | **94.00%** |
| **50 Contracts** (Active) | -7.25% | **93.19%** | -412.25% | **89.95%** | **94.00%** |
| **100 Contracts** (Power User) | -108.50% | **92.38%** | -918.50% | **85.90%** | **94.00%** |

> **200-Seat Enterprise Account Impact (\$50,000 MRR @ 50 runs/seat/month):**
> Eliminates **-\$3,625 to -\$206,125/month** in gross margin losses and recovers **+\$50,220 to +\$251,100/month** (`$602K–$3.01M` annually) in gross profit on a single enterprise deployment.

---

## Pipeline Architecture

```text
[ Raw Contract (.pdf / .docx / .txt) ]
                  │
                  ▼
┌───────────────────────────────────────────────────┐
│ KLARITEE FOCUS GEOMETRIC ENGINE (Local)           │
│ • 0 Tokens • < 0.1s (32 KB) • 0 Data Retained     │
│ • 1,967 legal terms (2,547 aliases) & rules       │
└───────────────────────────────────────────────────┘
                  │
                  ├──► [ Standalone Mode ] ──► Canonical JSON + SHA-256 Receipt ($0.00 API Spend)
                  │
                  └──► [ Hybrid Mode ] ──────► Compact JSON Delta (~6K tokens) ──► LLM Redline Drafting
```

---

## Repositories & Quick Start

[klaritee-level-one](https://github.com/Klaritee/klaritee-level-one) — Open-source Klaritee Focus deterministic contract verification engine (AGPL-3.0), local HTTP API (localhost:3002), MCP server, Chrome extension, and Word add-in.

```bash
git clone https://github.com/Klaritee/klaritee-level-one.git
cd klaritee-level-one
npm run install:all
npm run dev:focus
```

For enterprise licensing, commercial engine suites, and technical specifications, visit klaritee.com or focus.klaritee.com.
