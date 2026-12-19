# ZIVA — Distributor Growth & Trust Experience: Product Requirements

> Independent concept. Not an official ZFunds document. Requirements describe a *proposal layered on existing ZFunds capabilities* (see `ZIVA_Product_Strategy.md` §6). Anything marked **[Exists]** is documented publicly and must be reused, not rebuilt. Personas and people below are **fictional**.

## 1. Scope and status

| In scope | Out of scope |
|---|---|
| Activation path, practice scenarios and feedback, context hand-off to existing ZIVA workflows, Life & Trust workspace, growth insights, minimal investor consent view | Rebuilding proposals, research, notes, portfolio review (exist), new products, order execution, automated investor communication, personalised investment advice by AI |

Phased delivery is in `ZIVA_Roadmap.md`. Unverified assumptions are in `ZIVA_Research_Gaps.md`.

## 2. Personas (fictional; to be replaced by research)

| Persona | Description | Needs | Key risk |
|---|---|---|---|
| **Asha**, newly certified distributor | 26, tier-3 town, passed NISM V-A last week, prefers Hindi, mobile only | Confidence, a clear first step, a safe place to practise | Drops off before a first meeting |
| **Rakesh**, experienced distributor | 45, ~150 client households, uses WhatsApp heavily | Less prep, better continuity, compliance comfort | Distrusts AI that adds work |
| **Priya**, first-time investor | 29, SIP of a small amount, follows headlines | Plain explanations, reassurance when markets fall | Stops SIP in a downturn |
| **Mr. Singh**, retired Army officer | 63, savings, worried the money won't last | Predictable income, reassurance, family planning | Feels reduced to a risk score |
| **Meera**, ZFunds RM (internal) | Supports ~N distributors | Know who needs help, and why | Alert overload |

## 3. Problems to solve (all hypotheses [E] until validated)

P1 New distributors lack a connected path from certificate to first meaningful client activity.
P2 Practice isn't tied to individual knowledge gaps or life-event scenarios.
P3 Investors' life context is held in memory or scattered notes, not a consented structure.
P4 Support teams can't see where distributors stall.
P5 Distributors may not know where ZIVA helps or where it's unreliable.

## 4. Capability specifications

### 4.1 Smart Activation  — *Connect*
- **User problem:** P1, P5. **Target user:** Asha; also returning inactive distributors.
- **Goal:** Reach a first meaningful investor activity with confidence.
- **Solution:** 2-minute check → personalised path → defined "first meaningful activity".
- **Core functionality:** experience/language/goal check; recommended ZLearn modules **[Exists]**; guided walkthrough of the distributor app; a ZIVA practice assignment; checklist for first investor profile and meeting; progress view.
- **Journey:** Join → check → path → practise → first meeting → follow-up.
- **AI role:** Personalises order and explains steps in context.
- **Human role:** RM joins at defined checkpoints; distributor decides readiness.
- **Trust/safety:** Assessment is for guidance, not gating; results are visible to the distributor first; no public scoring.
- **Success metrics:** Activation rate, time to first meeting, 30-day activity (see Metrics).
- **Dependencies:** ZLearn content and progress API; distributor app navigation; RM tooling (all unverified, F).

### 4.2 AI Learning & Practice — *Extend*
- **User problem:** P2. **Target:** Asha; Rakesh for difficult conversations.
- **Goal:** Rehearse realistic conversations and learn from feedback.
- **Solution:** Scenario library on top of existing mock calls **[Exists]** plus rubric feedback linked to ZLearn.
- **Core functionality:** scenarios (first-time investor, retired investor income worry, market-fall panic, jargon-heavy objection); voice/text in the distributor's language; rubric (listening, plain language, risk honesty, no guarantees, when to escalate); link to exact ZLearn lesson; repeat attempt.
- **AI role:** Plays investor, scores against a visible rubric, explains scores.
- **Human role:** Rubric authored and reviewed by ZFunds experts/compliance; RM may review recorded practice with permission.
- **Trust/safety:** Scenarios are fictional and labelled; scoring explained; practice data not shown to other distributors.
- **Metrics:** Practice completion, rubric improvement across attempts, link between practice and first-meeting confidence.
- **Dependencies:** Existing mock-call engine; ZLearn lesson taxonomy.

### 4.3 Everyday Distributor Productivity — *Consume only*
- **Problem:** Prep and follow-up load. **Status:** largely **[Exists]** (proposals, research, notes, summaries, drafts).
- **Requirement:** Existing workflows accept consented Life & Trust context (FR-30) and show when it was used. No new module.
- **Metrics:** Prep time and follow-up completion, measured on existing workflows.

### 4.4 Life & Trust — Investor Relationship Intelligence — *New*
- **User problem:** P3. **Target:** Rakesh, Asha (after first investors); investors as owners.
- **Goal:** Walk into each conversation knowing what matters to this household, with the investor's agreement.
- **Solution:** Per-investor workspace of structured context items.
- **Core functionality:** items with category (goal, priority, concern, income need, life change, commitment), source (said by investor, date), consent state (not asked / agreed / declined), visibility; meeting history; follow-up tracker; "meeting brief" generated only from consented items; stale-item prompts; investor view to see, correct, remove.
- **Journey:** Record after a conversation → investor sees note → brief for next meeting → commitments tracked.
- **AI role:** Suggests extracting items from existing call notes for the distributor to confirm; summarises; proposes *questions and facts*; flags stale items.
- **Human role:** Distributor confirms every item; investor owns and may correct; RM sees nothing unless the distributor and investor allow.
- **Trust/safety:** consent by category; collect minimum; no sensitive inferences (e.g. health) unless the investor states it and agrees; no use for sales targeting without consent; encryption, audit log; ZIVA outputs show sources.
- **Metrics:** Items agreed by investor, brief usage, commitments closed, investor corrections (a good signal), opt-outs.
- **Dependencies:** ZIVA call notes and client context **[Exists]**; investor app surface; legal review.

### 4.5 Distributor Growth Intelligence — *New*
- **User problem:** P4. **Target:** Distributor (self-view first), RM.
- **Goal:** Direct support to where it is needed.
- **Core functionality:** activation stage; learning and practice progress; ZIVA task use; friction signals (repeated status checks, abandoned flows, unanswered ZIVA errors); suggested next support action; distributor-visible "my progress".
- **AI role:** Detects patterns and drafts a suggested action.
- **Human role:** RM interprets and chooses outreach.
- **Trust/safety:** Distributor sees the same data first; no ranking or leaderboards; defined retention; not used for commission decisions.
- **Metrics:** Time to support after stall; recovery rate after outreach.
- **Dependencies:** Event instrumentation across apps (F).

## 5. User stories (selected)

| ID | Story |
|---|---|
| US-01 | As Asha, I answer a short check so ZFunds shows me only what I need next. |
| US-02 | As Asha, I rehearse an investor meeting in Hindi before a real one. |
| US-03 | As Asha, I see exactly which ZLearn lesson to revisit after a weak practice. |
| US-04 | As Rakesh, I get a two-minute brief before each meeting with open commitments. |
| US-05 | As Rakesh, I record what an investor told me and mark that they agreed. |
| US-06 | As Mr. Singh, I see what my adviser has noted about me and can correct or remove it. |
| US-07 | As Rakesh, I prepare a retirement-income conversation without ZIVA telling me what to recommend. |
| US-08 | As Meera, I see which distributors stalled and why, so I call the right one. |
| US-09 | As any distributor, I see where ZIVA is reliable and where I must check its work. |
| US-10 | As Priya, my adviser's message is in simple language, and sent by my adviser. |

## 6. Functional requirements

| ID | Requirement | Phase |
|---|---|---|
| FR-01 | Short activation check covering experience, language, goals; skippable | 1 |
| FR-02 | Generate path from check; show reason for each step | 1 |
| FR-03 | Link path steps to existing ZLearn modules and ZIVA practice | 1 |
| FR-04 | Define and track "first meaningful activity" (default: first investor profile + first held meeting) | 1 |
| FR-05 | Visible progress for distributor; summary for RM | 1 |
| FR-10 | Scenario library with at least four fictional scenarios | 1 |
| FR-11 | Rubric feedback with visible criteria | 1 |
| FR-12 | Link feedback to ZLearn lessons | 1 |
| FR-20 | Life & Trust item model: category, text, source, date, consent, visibility | 2 |
| FR-21 | Extract suggested items from call notes; distributor confirms | 2 |
| FR-22 | Meeting brief uses only consented items; shows count of excluded items | 2 |
| FR-23 | Retirement-income conversation brief template | 2 |
| FR-24 | Market-fall conversation brief template | 2 |
| FR-25 | Investor view: see, correct, remove | 2/3 |
| FR-26 | Stale-item prompts | 3 |
| FR-30 | Existing ZIVA workflows consume consented context and label its use | 2 |
| FR-40 | Growth events and friction signals | 3 |
| FR-41 | Distributor "my progress" view | 3 |
| FR-42 | RM support view with suggested action | 3 |
| FR-50 | Every ZIVA output shows sources and unverified parts | 1 |
| FR-51 | No investor-facing message sends without distributor approval | 1 |
| FR-52 | Incident flow: flag output → mark unsafe → investigate cause (data, calculation, assumption, logic) → correct → monitor | 1 |

## 7. Non-functional requirements

- **Privacy and consent:** per-category consent, minimisation, investor access and deletion, audit log. Compliance with applicable Indian data-protection obligations to be confirmed by counsel (F).
- **Accuracy:** calculations deterministic and tested; ZIVA must not invent figures; traceable to data or source.
- **Language:** Hindi and English at launch of each feature; other languages follow ZIVA's existing support.
- **Performance and access:** works on mid-range Android and low bandwidth; briefs load without long waits; resilient to dropped connection.
- **Security:** role-based access, encryption in transit and at rest, client data remains within ZFunds systems, consistent with existing public claim (A).
- **Explainability:** plain-language reasons for recommendations and scores.
- **Accessibility:** legible type, sufficient contrast, voice alternative for text.
- **Reliability:** graceful fallback to existing ZIVA when new services fail.

## 8. Acceptance criteria (key)

- **FR-22:** *Given* an investor with 6 items, 4 agreed, *when* the distributor generates a brief, *then* the brief contains only the 4 agreed items, states "2 items not included (no consent)", and lists source dates.
- **FR-51:** *Given* ZIVA drafts a follow-up, *when* the distributor has not approved, *then* nothing is sent and the draft remains editable.
- **FR-25:** *Given* an investor removes an item, *when* the next brief is generated, *then* the item is absent and the removal is logged.
- **FR-23:** *Given* a retirement brief, *then* it contains questions and facts about existing holdings, and contains no instruction to buy, sell or switch, and no guarantee.
- **FR-52:** *Given* a user flags an incorrect ZIVA calculation, *then* the output is marked "do not rely", an incident is created, and the user is told the status.
- **FR-11:** *Given* a practice call, *then* feedback lists each rubric criterion with evidence from the transcript.

## 9. Edge cases and failure handling

| Case | Handling |
|---|---|
| Investor declines to share any context | Workspace works with portfolio data only; no prompts to push |
| Investor withdraws consent | Items removed from future briefs; history of the withdrawal kept |
| Distributor leaves ZFunds or investor changes distributor | Context does not transfer by default; investor decides; no use by the former distributor |
| Joint or family accounts | Notes tied to the person who agreed; family members not exposed to each other |
| ZIVA unsure or sources conflict | Says so, shows both, asks distributor to verify |
| Incorrect output | FR-52 process; unsafe output blocked from being relied on; cause investigated; reliability monitored |
| Sensitive disclosure (bereavement, illness) | Not auto-extracted; recorded only if the investor asks and agrees |
| Distributor refuses the activation path | Skip always allowed; experienced users enter at preparation |
| Low connectivity | Offline notes sync later; no data lost |
| Language mismatch | Fall back to English with a flag; never silently translate legal or risk text |
| Growth signal misread | Distributor can mark "not accurate"; RM sees that flag |

## 10. Open questions
See `ZIVA_Research_Gaps.md`.
