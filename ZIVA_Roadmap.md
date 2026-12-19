# ZIVA — Roadmap and Prioritisation

> Independent concept. Phases are sequenced by evidence and dependency, not by calendar dates. Durations are rough planning assumptions, not commitments.

## 1. Prioritisation

Scores are **our judgement** (1 = low, 5 = high; for Risk and Dependencies a higher score means worse). They are not data and should be re-scored after Phase 0.

| Capability | User impact | Feasibility | Dependencies | Risk | Notes |
|---|---|---|---|---|---|
| Smart Activation (connect) | 4 | 4 | 2 | 2 | Mostly reuses ZLearn and ZIVA |
| Practice feedback (extend) | 3 | 3 | 3 | 2 | Needs rubric and mock-call hooks |
| Life & Trust | 5 | 2 | 4 | 5 | Highest value, highest privacy and regulatory risk |
| Growth Intelligence | 3 | 2 | 4 | 3 | Needs cross-app events |
| Everyday Productivity | n/a | n/a | n/a | n/a | Not built; consume only |

**Reasoning.** Life & Trust is the most distinctive, but it is also the riskiest and least validated, so it should not be first. Activation reuses existing assets, has the clearest metric (time to first meeting) and tests whether the core hypothesis (P1) is real.

## 2. Phases

### Phase 0. Validate (no product build)
- **Why:** Most of the proposal is hypothesis. The distributor journey has not been observed.
- **Work:** Field observation of distributors (new and experienced, including a Varanasi-type town); interviews; audit of what ZIVA/ZLearn already do; legal review of consent and advice boundary; ask ZFunds what is already planned.
- **Value:** Prevents building a duplicate or an unwanted feature.
- **Dependencies:** Access to distributors, ZFunds product team, counsel.
- **Complexity:** Low technical, medium coordination. **Risk:** Findings may invalidate parts of the concept.
- **Exit criteria:** P1 and P3 confirmed or rejected; overlap map complete; consent model reviewed.

### Phase 1. First Client Path (smallest useful release)
- **Scope:** Activation check, personalised path linking ZLearn and ZIVA practice, "first meaningful activity" tracker, RM progress summary, scenario library with rubric feedback (FR-01 to 05, 10 to 12, 50 to 52).
- **Why this first:** It needs the least new infrastructure, helps the group with the clearest need (newly certified), and tests whether connecting existing tools changes behaviour.
- **User value:** A clear next step and confidence before the first real meeting.
- **Business value:** More certified distributors become active; ZLearn and ZIVA investment is converted into activity.
- **Dependencies:** ZLearn progress data; ZIVA mock-call hooks; RM tooling.
- **Complexity:** Medium. **Risks:** Path feels like a gate; overlap with a planned ZFunds feature.
- **Validation:** Pilot with a small cohort against a matched group; qualitative interviews.

### Phase 2. Life & Trust v1
- **Scope:** One use case: the retirement-income conversation. Item model with consent, call-note extraction with confirmation, consented meeting brief, retirement and market-fall brief templates, existing ZIVA workflows consuming context (FR-20 to 25, 30).
- **Why:** Tests the differentiating hypothesis (P3) on a narrow, emotionally important case.
- **User value:** Better conversations; investors feel heard.
- **Business value:** Relationship continuity, deeper trust.
- **Dependencies:** Phase 0 legal review; investor-app surface; call-note feature (exists).
- **Complexity:** High. **Risks:** Privacy, consent, regulatory boundary, low distributor adoption.
- **Validation:** Pilot with experienced distributors and consenting investors; measure agreed items, brief use, investor corrections and opt-outs.

### Phase 3. Growth Intelligence
- **Scope:** Event instrumentation, distributor "my progress", RM support view, friction signals (FR-40 to 42).
- **Why third:** Needs events from Phases 1-2 and trust that the data is used for support.
- **Dependencies:** Analytics across apps. **Complexity:** Medium-high. **Risks:** Feels like surveillance; false signals.
- **Validation:** Does outreach based on signals recover stalled distributors faster than current practice?

### Phase 4. Extend
- Investor-side view refinements, stale-item prompts, more scenarios and languages, further life-event briefs. **Only if** earlier phases show value.

## 3. Dependency map

```
Phase 0 (validation, legal review)
   ├─> Phase 1 First Client Path ──────────┐
   └─> Phase 2 Life & Trust v1 ────────────┼─> Phase 3 Growth Intelligence ─> Phase 4
        (needs: legal review, ZIVA notes)  │
```

## 4. What would change the plan

- Phase 0 shows activation is not a real problem → move Life & Trust earlier.
- ZFunds already has a connected path → drop Phase 1, keep practice feedback.
- Legal review blocks structured life context → reduce to distributor-private notes with no investor-facing use.
- Distributors resist recording context → rely on extraction from calls, or stop.
