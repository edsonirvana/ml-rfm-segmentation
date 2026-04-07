# 📐 rfm-segmentation

> RFM customer segmentation with quintile scoring computed per venue — two variants: transactional venues and event ticketing.

RFM (Recency, Frequency, Monetary) is a proven segmentation framework that scores customers based on three dimensions of their purchase behavior. This implementation adds a critical nuance: **scores are computed per venue, not globally** — so a customer's segment reflects their behavior at a specific location, not their overall profile across all venues.

---

## Why this exists

Most RFM implementations assign a single global score to each customer. But in multi-venue or multi-location businesses, a customer who is a "Champion" at one venue might be a "Lost Customer" at another. Global scoring collapses this nuance and produces misleading segments for location-level decisions.

This pipeline was built to produce **per-location RFM scores** that enable venue managers to identify their best customers, at-risk customers, and dormant customers — independently for each location.

---

## What it solves

| Problem | How this pipeline addresses it |
|---|---|
| Global RFM ignores per-venue behavior | Scores computed within each `place_id` group using `groupby` before quantiling |
| Ties in quantile splitting cause inconsistent scoring | `rank(method='first')` before `pd.qcut` ensures deterministic tie-breaking |
| Large venue counts cause memory issues | Batched processing (100 venues per batch) with explicit garbage collection |
| Two product lines with different data sources | Two independent variants sharing the same scoring logic |
| Scores need to be version-controlled | Feature views registered in Snowflake Feature Store with `reference_date` |

---

## Use cases

- **Venue operators** — identify Champions (retain), At-Risk (re-engage), and Lost (win-back campaign) customers per location
- **CRM teams** — personalize communication based on per-venue RFM segment rather than global profile
- **Marketing automation** — trigger campaigns when a previously active customer's recency score drops
- **Loyalty programs** — reward customers based on their engagement at specific locations
- **Event ticketing platforms** — segment buyers by recency and frequency of event attendance
- **Revenue analytics** — track segment migration over time (are Champions becoming At-Risk?)

---

## The two variants

### Variant 1 — Venue RFM (`house_rfm`)
Scores users based on their transaction history at physical venues (bars, restaurants, clubs):
- **Recency:** days since the user's last transaction at this venue (relative to the venue's most recent transaction date)
- **Frequency:** number of distinct visits (unique events) at this venue
- **Monetary:** average transaction value at this venue

### Variant 2 — Tickets RFM (`tickets_rfm`)
Scores users based on their event ticket purchase history:
- **Recency:** days since the user's last ticket purchase (relative to current date)
- **Frequency:** number of distinct orders (tickets purchased)
- **Monetary:** average order value (producer value)

Both variants share the same scoring logic — only the data source and entity keys differ.

---

## Scoring methodology

Scores are computed on a quintile scale (1–5) within each `place_id` group:

| Dimension | Direction | Score 5 means |
|---|---|---|
| R (Recency) | Inverse | Bought most recently |
| F (Frequency) | Direct | Visited most often |
| M (Monetary) | Direct | Spent the most |

### Why quintiles within each venue?

A customer who ranks in the top 20% of spenders at a small neighborhood bar is a "5" for that bar — even if their absolute spend would only be a "2" globally. Per-venue scoring makes segments actionable at the location level.

### Why `rank(method='first')` before `pd.qcut`?

When multiple customers have identical values (e.g., all spent exactly R$50.00), standard `pd.qcut` may fail or assign inconsistent labels. Ranking first with `method='first'` assigns unique positions before quantile splitting, making the output deterministic across runs.

### Output scores

```
rfm       string    Concatenated score string (e.g., "543", "211", "555")
rfm_avg   float     Arithmetic mean of R, F, M scores (e.g., 4.0, 2.7, 5.0)
r_score   int       Recency score (1–5)
f_score   int       Frequency score (1–5)
m_score   int       Monetary score (1–5)
```

### Segment interpretation (classic mapping)

| rfm_avg | Segment |
|---|---|
| 4.5 – 5.0 | Champions |
| 3.5 – 4.4 | Loyal Customers |
| 3.0 – 3.4 | Potential Loyalists |
| 2.5 – 2.9 | At Risk |
| 1.0 – 2.4 | Lost / Hibernating |

---

## Memory management

For businesses with thousands of venues, loading all user-venue transaction data into memory at once is impractical. The pipeline processes venues in batches of 100, writing each batch to storage before loading the next:

```python
BATCH_SIZE = 100   # Venues processed per batch
```

After each batch, Python's garbage collector is called explicitly to release memory before the next load.

---

## Tunable parameters

```python
BATCH_SIZE = 100            # Venues per processing batch
N_QUINTILES = 5             # Score range (default: 1–5)
REFERENCE_DATE = "today"    # Point-in-time for recency calculation
WINDOW_MONTHS = 12          # Transaction history window (tickets variant)
```

---

## Input schema

**Venue variant:**
```
user_id           string    Unique user identifier
place_id          string    Unique venue identifier
transaction_date  date      Date of transaction
total_value       float     Transaction amount
event_id          string    Unique visit/event identifier
```

**Tickets variant:**
```
user_id           string    Unique user identifier
whitelabel        string    Ticketing platform identifier
order_date        date      Date of ticket purchase
order_value       float     Order total value
order_id          string    Unique order identifier
```

---

## Output schema

```
user_id         string    User identifier
place_id        string    Venue identifier (venue variant only)
whitelabel      string    Platform identifier (tickets variant only)
recency         int       Days since last transaction
frequency_count int       Number of distinct visits/orders
average_mean_ticket float Average transaction value
r_score         int       Recency quintile score (1–5)
f_score         int       Frequency quintile score (1–5)
m_score         int       Monetary quintile score (1–5)
rfm             string    Combined score string (e.g., "543")
rfm_avg         float     Average of R, F, M scores
```

---

## Quick start

```python
from src.rfm import calculate_rfm_scores

# Load transaction history
transactions = pd.read_csv("transactions.csv", parse_dates=["transaction_date"])

# Compute RFM scores (per venue)
rfm_results = calculate_rfm_scores(
    df=transactions,
    entity_col="place_id",
    user_col="user_id",
    date_col="transaction_date",
    value_col="total_value",
    visit_col="event_id"
)

print(rfm_results[["user_id", "place_id", "rfm", "rfm_avg"]].head(20))
```

---

## Project structure

```
rfm-segmentation/
├── README.md
├── requirements.txt
├── src/
│   ├── rfm.py              ← Core scoring logic (shared by both variants)
│   ├── venue_rfm.py        ← Venue variant (batched loading + scoring)
│   ├── tickets_rfm.py      ← Tickets variant
│   └── utils.py            ← Quintile scoring, batch helpers
├── examples/
│   ├── example_venue.py
│   ├── example_tickets.py
│   └── sample_data.csv
└── docs/
    ├── segment_playbook.md    ← What to do with each segment
    └── tuning_guide.md
```

---

## Production-validated insights

- **Per-venue scoring doubles the actionability of segments** — global RFM produces one segment per customer; per-venue produces one per customer-venue pair, enabling location-specific retention actions
- **Batch processing at 100 venues prevented OOM errors** — loading all venues at once in production caused pod restarts; 100-venue batches ran stably within memory limits
- **`rank(method='first')` eliminated scoring inconsistencies** — without it, rerunning the pipeline on the same data occasionally produced different scores for tied customers, which confused CRM integrations
- **rfm_avg is more useful than rfm string for thresholding** — the string "543" is useful for segment labeling, but `rfm_avg = 4.0` is directly usable in WHERE clauses and dashboard filters
- **Recency relative to venue's max date (not current date)** — using current date would penalize customers of venues that have recently become inactive; relative recency keeps scores fair across venues with different activity levels

---

## Requirements

```
pandas>=2.0
numpy>=1.26
```

---

## License

MIT
