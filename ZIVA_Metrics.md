# ZIVA — Metrics and Measurement Framework

> **No baselines are known and none are invented here.** Every target is a hypothesis; the first job in Phase 0/1 is to measure the current state. "Direction" means what we expect to move if the concept works (E).

## 1. Principles

- Measure outcomes (a first meeting held, an investor staying invested) before activity (logins).
- Compare against a matched group or earlier period, never against a guess.
- Pair every adoption metric with a quality or trust metric.
- Segment: newly certified vs experienced; Hindi vs English; tier of town.
- Metrics about people are for support, not ranking.

## 2. Metric definitions

### Distributor activation
| Metric | Definition | Direction (E) |
|---|---|---|
| Activation rate | % of newly certified distributors who complete the **first meaningful activity** (first investor profile created **and** first investor meeting logged) within a defined window | Up |
| Time to first meeting | Median days from joining (or certification) to first logged meeting | Down |
| 30/90-day activity | % with at least one defined business action per 30-day period | Up |
| Path completion | % completing the path steps they were assigned | Up, not at the cost of forced completion |

### Learning effectiveness
| Metric | Definition | Direction |
|---|---|---|
| Practice completion | % who finish at least one mock scenario | Up |
| Rubric improvement | Change in rubric score between first and later attempts on the same scenario | Up |
| Lesson follow-through | % who open the linked ZLearn lesson after weak feedback | Up |
| Confidence (self-reported) | 1-5 rating before first real meeting | Up; supplement, never replace, behaviour data |

### ZIVA adoption
| Metric | Definition | Direction |
|---|---|---|
| Weekly active ZIVA distributors | Distinct distributors completing at least one ZIVA **task** (not just opening) per week | Up |
| Task variety | Number of distinct task types used per distributor per month | Up |
| Return after first task | % performing a second task within 7 days | Up |

### Productivity
| Metric | Definition | Direction |
|---|---|---|
| Meeting prep time | Self-reported and observed minutes to prepare a meeting | Down |
| Follow-up completion | % of recorded commitments closed by their due date | Up |
| Proposal-to-meeting conversion | Share of ZIVA proposals that lead to a logged meeting | Monitor (company reports volumes but not conversion) |

### Workflow success
| Metric | Definition | Direction |
|---|---|---|
| Task success rate | % of started ZIVA tasks that end in an approved output | Up |
| Abandonment | % of started flows abandoned, by step | Down |
| Support contacts per distributor | RM or support contacts for a stalled step | Down (after initial rise from better detection) |

### Investor engagement and relationship continuity
| Metric | Definition | Direction |
|---|---|---|
| SIP continuation after volatility | % of investors keeping SIPs through a defined market-fall period, vs comparison group | Up |
| Investor-agreed items | % of recorded life-context items the investor confirmed | Up (quality) |
| Investor corrections | Items corrected or removed by investors | Monitor. Healthy if non-zero; high rates signal poor recording |
| Follow-up cadence | Median days between meetings with each investor | Track |
| Investor retention with distributor | % of investors still tagged to the same distributor after 12 months | Up |

### AI accuracy and reliability
| Metric | Definition | Direction |
|---|---|---|
| Output error rate | % of sampled outputs with a factual or calculation error, by expert review | Down |
| User-flagged incidents | Flags per 1,000 outputs, and median time to resolution | Resolution time down |
| Source coverage | % of outputs that show sources for each material claim | Up to 100% |
| Regression after fix | Recurrence of a corrected incident type | Zero |

### Trust and safety
| Metric | Definition | Direction |
|---|---|---|
| Consent coverage | % of context items used in briefs that have recorded consent | 100% |
| Consent withdrawal | Rate and reasons | Monitor |
| Unapproved sends | Investor messages sent without distributor approval | Zero |
| Compliance exceptions | Outputs flagged by compliance review | Down |
| Distributor trust in ZIVA | Survey: "I know when to check ZIVA's work" | Up |

## 3. Measurement framework

| Layer | Metrics | Cadence | Owner (proposed) |
|---|---|---|---|
| North star (E) | Activation rate for newly certified; SIP continuation after volatility for investors | Monthly | Product |
| Health | Task success, error rate, consent coverage | Weekly | Product, Compliance |
| Diagnostic | Step abandonment, friction signals | Weekly | Product, RM |
| Guardrails | Unapproved sends, incidents, consent withdrawal | Continuous | Compliance |

## 4. Experiment design
- Phase 1: pilot cohort vs matched newly certified distributors who receive current experience; primary metric time to first meeting; secondary activation rate and practice completion; qualitative interviews.
- Phase 2: experienced distributors with consenting investors; primary metric brief use and agreed items; guardrails consent and opt-out; qualitative investor feedback.
- Pre-register definitions (first meaningful activity, market-fall period) before the pilot starts.

## 5. Known measurement problems
- "Meetings" may happen offline and go unlogged; behaviour data under-counts.
- Pilot numbers published by ZFunds were from top partners; effects may differ for others.
- SIP continuation is confounded by market conditions; comparison groups are essential.
