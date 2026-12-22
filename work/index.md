Title & Abstract 

Title: Prioritizing Content Refreshes Under Search Decay: A Time-Aware, Leakage-Free Baseline vs. ML Framework

Author: Arayan Aziz

Lane: Lane 1 — Page Decay & Content Refresh Prioritization

Repository: [https://github.com/aryanazizabbasi222-cyber/flyrank-ml-internship](https://github.com/aryanazizabbasi222-cyber/flyrank-ml-internship)

Abstract (5 sentences: question → method → result):
Content teams face a resource-allocation bottleneck when deciding which existing URLs to refresh first to prevent organic traffic loss. We frame this as a binary classification and ranking problem (is_decaying: ≥20% next-month click drop) evaluated on a mid-panel snapshot (month = 2026-03). Using five strictly knowable features (clicks_prev_3m_avg, impressions, avg_position, days_since_update, word_count), we verify key signals via bucket tables, establish a hand-written rule baseline (baseline_action_score.csv), and enforce leakage prevention by removing post-decision metrics. Our signal verification confirms that staleness drives decay monotonically while search volume acts primarily as an impact multiplier, and our leakage test demonstrates why honest, time-aware validation is essential before trusting high AUC scores. The resulting ranked refresh queue enables editors to target high-risk pages immediately instead of relying on ad-hoc manual reviews.

1. Introduction / Problem Statement
Publishing new content is expensive, and neglecting aging URLs silently erodes organic traffic. The decision this work supports is weekly/monthly content refresh prioritization: given limited editorial bandwidth, which specific pages should be updated right now (REFRESH_NOW), queued for review (QUEUE_REVIEW), or left alone (MONITOR)?

2. Data
Source & Release: Public-safe FlyRank Search Console & Analytics monthly page-performance panel (refresh_queue.csv / matching Lane 1 schema).

Grain (Unit of Analysis): 1 row = 1 unique (page_id, month).

Date Windows: Snapshot month 2026-03 with trailing 3-month history for features; subsequent month (2026-04) reserved strictly for defining the target label.

Exclusions:

Pages with < 50 monthly impressions (excluded to filter out low-signal tail noise).

Unavailable pages (is_available IS FALSE filtered out).

Post-decision / future columns (clicks_next_month, click_change_pct) excluded from model inputs to prevent target leakage.

3. Methodology
Task Type & Target: Binary classification (is_decaying = 1 if clicks drop ≥20% next month; 0 otherwise) paired with probability/risk scoring to rank the refresh queue.

Five Knowable Features (Decision-Time Safe):

clicks_prev_3m_avg (trailing 3-month traffic logged prior to decision).

impressions (current-month search visibility).

avg_position (ranking position as of snapshot date).

days_since_update (CMS last-modified age).

word_count (published HTML length).

Baseline (Week 4 Rule): Transparent weighted score combining normalized staleness (60%), volume (25%), and position slippage risk (15%), outputting a single reason_code (STALE_CONTENT_365D, HIGH_VOL_POS_SLIP, RANKING_DECAY_RISK, ROUTINE_MONITOR) and action_label. Exported to work/outputs/baseline_action_score.csv.

Validation Design & Leakage Check: Time-aware split with 2026-03 features predicting 2026-04 outcomes. We intentionally injected a label-derived feature (leaky_click_change_pct) to observe ROC-AUC jump artificially toward 1.00, then deleted it to keep only the honest baseline score.

Metrics: PR-AUC (primary, suited for imbalanced decay classes) and Precision@K / ROC-AUC for ranking quality.

4. Results (Signal Verification & Baseline vs. Model)
Signal 1 — Staleness (days_since_update): CONFIRMED — Decay rate increases monotonically from fresh (0–180d) to very stale (540d+) pages.

Signal 2 — Volume (impressions): MIXED — High volume does not strictly cause higher decay rates; it is best used as an impact multiplier in prioritization rather than a standalone decay trigger.

Baseline vs. Model Comparison: Evaluate your Week 5+ model on the exact same split used in w03_data_contract_and_leakage.ipynb and w04_rule_baseline.ipynb, comparing baseline_score against your trained model on PR-AUC and Precision@10, and embed your generated charts (bucket bar charts + ROC/PR curves).

5. Limitations & Honest Framing
Observed vs. Causal: Staleness correlates with decay, but updating a page does not guarantee recovery if the drop is driven by seasonality, brand shifts, or domain-authority issues.

Synthetic Fallback Note: Where production warehouse rows are unavailable locally, matching schema slices are used strictly for pipeline verification and reproducibility.

Next Steps: Incorporate content-level intent features, expand rolling time-window validation across multiple months, and track post-refresh lift in a real A/B test.
