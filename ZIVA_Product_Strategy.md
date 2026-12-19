# ZIVA — Distributor Growth & Trust Experience

*An AI-powered experience for distributor productivity, investor relationships and long-term business growth.*

> **Status.** An independent product concept created from public research. It is **not** an official ZFunds product, roadmap or claim. Evidence reviewed up to **20 December 2026**. I have not used the distributor app hands-on; see §4.

---

## 1. Executive summary

**What the research changed.** The brief assumed some capabilities might be missing. Public sources show ZFunds already ships much of what a first draft of this concept would propose: ZIVA already offers mock client calls, proposals, meeting notes and multilingual voice/text, and ZLearn already covers NISM certification and a 12-week wealth-management programme. Building those again would repeat existing work.

**So the proposal is narrower and sharper.** ZFunds has strong parts but, from public information, no description of a *connected* journey from "newly certified" to "trusted adviser", nor of a consented memory of what investors care about in their lives. The concept therefore has three jobs:

1. **Connect** what exists (ZLearn → ZIVA practice → first client → RM support) into one personalised activation path.
2. **Add** a consented, investor-owned *life context* layer ("Life & Trust") that makes ZIVA's help specific to the person across the table.
3. **Add** growth intelligence that shows where distributors get stuck, so ZFunds' human support goes where it is needed.

**Recommendation.** Validate first (Phase 0, no code). Then release the smallest useful slice: a **First Client Path** for newly certified distributors, built mostly from existing ZFunds assets. Life & Trust follows as the differentiator, starting with one use case: the retirement-income conversation.

---

## 2. How to read the evidence

Every claim carries a tag. Nothing is presented as fact unless tagged A.

| Tag | Meaning |
|---|---|
| **A** | Documented on an official ZFunds page or app-store listing (accessed 20 Dec 2026). *Not hands-on tested by me.* |
| **B** | Company claim in a press release or media coverage of it (figures may be dated or defined differently) |
| **C** | Founder or podcast statement (from the user's research notes; I could not re-watch the podcast) |
| **D** | The user's own observation (investor app impressions) |
| **E** | Product hypothesis. Needs validation |
| **F** | Unknown |

---

## 3. The ZFunds ecosystem today

**Business model [A/B].** B2B2C. ZFunds gives independent wealth managers and MFDs technology, products, research, training and support; they serve investors. Accounts opened through a distributor's link stay tagged to that distributor's ARN and show on their dashboard [A]. Retail investors can also register in the client app, after which a ZFunds team member contacts them and assigns a wealth manager [B, Business Standard interview].

**Products [B].** Mutual funds, SIFs, PMS, AIFs, US stocks and ETFs (launched 22 Oct 2026), GIFT City funds, bonds, fixed deposits, loans against mutual funds. Insurance and a PMS platform for independent fund managers are planned.

**Company facts.** Founded 2019 by Manish Kothari and Vidhi Tuteja [B]. Series A of ₹50 crore (Dec 2026) led by Elevation Capital, total funding ₹75 crore [B]. Contribution-margin positive since June 2026 [B]. Funds are earmarked for ZIVA, ZLearn, insurance and PMS [B].

| Component | What public sources say | Tag |
|---|---|---|
| **ZIVA** | "Thinking partner" and execution engine. Portfolio reviews, fund and market research, client communication, business insights, meeting preparation | B |
| | Mock client calls; goal-aligned portfolio construction; contextual prompts from investor history and profile | B |
| | Recording, transcription, meeting summaries with action items; past notes and account activity summarised before meetings | B |
| | Voice and text in Hindi, Gujarati, Bengali, Tamil, Telugu; a marketing engine for client communication and social content | B |
| | Proposals scored out of 10, ranked and explained; drafts messages and suggests the next step, but the adviser decides whether it sends; client data stays inside ZFunds | A (zfunds.in/ziva) |
| | Pilot of 500 top partners: 5,000+ client-ready proposals, 9,000+ minutes of mock meetings, workload cut "up to 60%" | B (company-reported pilot; method unpublished) |
| **ZLearn** | Free NISM prep (live classes, mock tests); 12-week wealth-management programme with goal-based planning, portfolio construction, communication; upskilling programme with behavioural finance and tools | A |
| **Distributor app** (store name "ZFunds Advisor") | Internal and external portfolio tracking, instant UPI mandates, pause SIP, ARN fee claims, share portfolios and invest links over WhatsApp, fixed deposits, research team access, relationship manager support, 15-day commission payout | A (store listing) |
| **Investor app** | Mutual funds, fixed deposits, family-wide tracking, portfolio review by distributors, capital-gains reports, SIPs from ₹100/day | A (store listing) + D |
| **Relationship Manager** | Experienced, certified RM available "24×7" for distributors | B (store listing claim) |

**Founder philosophy** [C, user notes; consistent with public statements]. Wealth management rests on trust and long-term relationships. Technology should strengthen the human relationship, not replace it. Customer ownership stays with the distributor. Kothari has publicly framed the goal as a well-trained adviser bringing the relationship and AI bringing the firepower (YourStory, Dec 2026), and said a family with ₹2 crore deserves the same quality of guidance as a ₹50 crore client (DealStreetAsia, Dec 2026).

**Figures differ by date and definition. Do not merge them.** See Appendix A.

---

## 4. The two applications, analysed separately

The distributor app and the investor app are different products for different people. Treating them as one would blur every later decision.

| | **Distributor / MFD app** | **Investor app** |
|---|---|---|
| **User** | Independent distributor or wealth manager; new to veteran | Individual or family investor, often first-time, often tier-2/3 India |
| **Job to be done** | Run a practice: onboard clients, transact, track books, get paid, prepare, communicate, learn | Invest, set up and track SIPs, see family wealth, feel confident and informed |
| **Success looks like** | Growing, retained client book with less admin and more confidence | Understands what they own; SIPs continue through volatility |
| **Evidence** | Store listing and company pages [A]. **No direct observation by us** | Store listing [A] and our observation: clean, simple, light, easy navigation, SIP setup and tracking appreciated [D] |
| **Not established** | The actual screens, navigation, activation flow, where ZIVA and ZLearn live in the journey [F] | Depth of usability, how investors see their distributor [F] |
| **Where this concept touches it** | Most of it: activation, practice, preparation, growth insight | Minimally: a consented "what your adviser has noted" view; no new navigation burden |

**Honest limit.** The distributor journey in this proposal is a *hypothesised* journey built from public information. Phase 0 includes an observation protocol (Research Gaps, §4) to capture the real journey before any design is committed.

---

## 5. Problem statement

**Who.** (1) Newly certified distributors who have passed NISM but not yet earned trust from a first investor. (2) Established distributors with many clients, where memory and preparation, not product access, limit service quality. (3) Their investors: first-time and retired, who need explanation and reassurance as much as products.

**Jobs.** Become credible and productive quickly. Walk into each meeting knowing the person, not just the portfolio. Keep follow-up promises. Stay compliant. For investors: understand, feel safe, and stick with the plan.

**The problem [E].** ZFunds provides strong individual pieces, but the transition between them (certified → practising → trusted) may rely on the distributor to assemble the path. And while ZIVA appears to hold client history and notes, an investor's *life context* (income worries, family obligations, concerns) may not be captured in a structured, consented and investor-visible way. If true, three things follow:

- New distributors have knowledge but low confidence, and may not reach a first meaningful investor interaction. [E]
- Experienced distributors rely on memory or scattered notes for what matters most to each household. [E]
- ZFunds' RM and training teams cannot easily see where distributors get stuck. [E]

None of these is verified. §9 and Research Gaps list how to test each.

### How the research shapes decisions (not decoration)

| Insight | Source | Decision it changes |
|---|---|---|
| Founders spent about 90 days in Varanasi watching distributors and AMCs before building; they saw paper forms, manual workflows and status-checking pain | C (user notes; not independently verified) | **Phase 0 is field research, not code.** The journey is built from observed workflows. Requirements are mobile-first, Hindi-first, WhatsApp-native and tolerant of patchy connectivity. "Status checking" is a defined friction signal in Growth Intelligence |
| A distributor's father retired from the army worried about retirement income | C (founder-shared personal story; not a customer case) | Life & Trust's **first use case is the retirement-income conversation**. Its data model is *income need, concern, family obligation*, not a risk score. A "market-fall conversation brief" is an early feature. ZIVA gives facts and questions, never an income plan |
| Sahi and Aasaan | C / A (ZFunds' own tagline) | Each feature must be usable in one sitting by someone in a tier-3 town. Features that need a manual to use are cut |
| Technology should strengthen, not replace, the human relationship | C | Every investor-facing output is a draft the distributor edits and sends. ZIVA never contacts an investor |
| Maintain customer ownership | C | Life & Trust data is tied to the distributor-investor relationship, is visible to the investor, and is not used to move the investor elsewhere |
| Distributors don't adopt tools they don't understand | E (from our notes) | Value shown through a real task in the first session; "where ZIVA is not reliable" is shown in plain words |

---

## 6. Gap analysis: what to build, connect or leave alone

| Capability | Exists today? | Gap hypothesis (E) | Verdict |
|---|---|---|---|
| **1. Smart Activation** | NISM prep and 12-week programme (A); onboarding and RM support (A/B) | No single personalised path joining assessment → ZLearn → ZIVA practice → first client | **Connect** |
| **2. AI Learning & Practice** | Mock client calls in ZIVA (B); ZLearn modules (A) | Practice may not be linked to a distributor's specific knowledge gaps, nor use life-event scenarios | **Extend** (scenario library plus feedback tied to ZLearn) |
| **3. Everyday Productivity** | Proposals, research, notes, summaries, messages (A/B) | None proposed. Needs only a clean context hand-off from capability 4 | **Do not build.** Consume |
| **4. Life & Trust** | History-based prompts and call notes (B) | A structured, consented, investor-visible life-context layer is not publicly described | **New** (the differentiator, to be validated) |
| **5. Growth Intelligence** | AUM/SIP dashboards (A) | No visible coaching or friction view for distributors or RMs | **New** (to be validated) |

Net result: **two new, one extended, one connected, one not built.** The five names are kept to preserve the brief, but the scope is a layer around ZIVA, not a larger product.

---

## 7. Product concept

### Why ZIVA is central
ZIVA is already where distributors do research, proposals and meeting work. If activation, practice and relationship context all lived outside it, they would be separate tools to open. Instead ZIVA becomes the **contextual work companion**: it knows where a distributor is in their journey, which investor is in front of them and what that investor has agreed to share. A distributor opens ZIVA daily because it answers "what should I do next, and how do I walk into this meeting?" using their own context. This is the difference from a generic chatbot.

### The five capabilities (full specs in PRD)

1. **Smart Activation.** A short experience-and-goals check, then a personalised path: the two or three ZLearn modules that matter now, a ZIVA practice assignment, and a defined "first meaningful activity" (e.g. first investor profile created and first SIP conversation held). An RM sees progress and joins at defined points.
2. **AI Learning & Practice.** Mock calls drawn from a scenario library (first-time investor; retired investor worried about income; investor frightened by a market fall). Feedback scores listening, plain language, risk honesty and when to escalate, then links to the exact ZLearn lesson.
3. **Everyday Productivity.** Existing ZIVA workflows, now receiving consented investor context.
4. **Life & Trust.** A relationship workspace per investor: goals, priorities, concerns, income needs, life changes, meeting history, commitments. Each item records who said it, when, and whether the investor agreed to its use. ZIVA uses it only to prepare the distributor.
5. **Distributor Growth Intelligence.** Activation stage, practice and learning progress, ZIVA task use, and friction signals (repeated status checks, abandoned flows). Used to direct support, not to rank people.

### Human and AI roles

| | AI (ZIVA) | Human |
|---|---|---|
| Learning | Explains, simulates, scores practice | RM coaches, distributor decides when ready |
| Preparation | Summarises history; suggests questions and facts | Distributor chooses what to say |
| Communication | Drafts in the investor's language | Distributor edits and sends; never auto-sent |
| Life context | Organises what was said; flags stale items | Investor owns and can correct; distributor records |
| Growth insight | Surfaces patterns | RM interprets and reaches out |

### Trust, safety and consent (summary)
Consent per category of life context; collect only what a use needs; investor can see, correct and remove; role-based access (distributor, assigned RM only if allowed); every ZIVA output states its sources and what is unverified; consequential outputs wait for human review; ZIVA never gives personalised regulated advice or a guarantee. The boundary between a distributor's incidental guidance and investment advice, and consent duties under India's data-protection law, **must be reviewed by qualified compliance counsel** before build (F).

---

## 8. End-to-end journey

**Distributor-facing unless marked "investor".**

| Stage | What happens | ZIVA's role | Human | Exists / proposed |
|---|---|---|---|---|
| 1 Join | Signs up, completes NISM or links certificate | Welcome, short intro | Onboarding support | Exists |
| 2 Understand needs | 2-minute check: experience, language, goals, comfort with tools | Adapts the path | RM sees summary | **Proposed** |
| 3 Activate | Personalised path of ZLearn modules and walkthroughs | Explains in context | RM nudge | **Connect** |
| 4 Practise | Mock call matched to gaps | Plays investor, scores | Optional RM review | **Extend** |
| 5 First activity | First investor profile and first conversation | Prepares checklist | RM available | **Connect** |
| 6 Prepare | Meeting brief from history and consented context | Drafts brief | Distributor reviews | Exists + **new context** |
| 7 Understand context | Life & Trust card | Suggests questions | Distributor records with consent | **Proposed** |
| 8 Follow up | Draft message and commitments | Drafts, reminds | Distributor edits, sends | Exists + **new context** |
| 9 Grow | Progress and friction view | Surfaces patterns | RM support | **Proposed** |
| *Investor* | Sees what their adviser has noted; corrects or removes | None | Investor | **Proposed** (minimal) |

**Variants**
- *Newly certified:* stages 2-5 matter most; success is a first meeting held with confidence.
- *Experienced:* skip activation; enter at 6-9; success is less preparation time and better continuity. Never forced through a beginner path.
- *Serving a first-time investor:* plain-language explanation of SIP and volatility, Hindi or local language, follow-up checks that the investor understood.
- *Serving a retired investor:* income-need conversation brief, market-fall reassurance brief, family obligations; distributor, not ZIVA, shapes any income guidance.

---

## 9. Scenarios

*Illustrative scenarios with fictional people. The army-retirement example originates from a founder-shared personal story; no customer or interview is implied.*

| | **A. Retired army officer** | **B. First-time investor** | **C. Newly certified distributor** | **D. Experienced distributor** |
|---|---|---|---|---|
| **Before** | Distributor reviews portfolio and returns; income worry surfaces late or never | Trusts the local distributor but follows market headlines; stops SIP when markets fall | Passed NISM; has not had a real investor meeting | Prepares each meeting from memory and scattered notes |
| **Problem** | Investor needs predictable income and reassurance, not just fund performance | Doesn't understand SIPs or risk; distrust builds silently | Knowledge without confidence | Time lost; earlier promises forgotten |
| **How ZIVA helps** | Prepares conversation brief: stated income need, concerns, family obligations, facts on portfolio cash-flow; practice call beforehand | Explains in simple Hindi; drafts a short "what to expect if markets fall" note | Assigns mock first-meeting; scores it; points to one ZLearn lesson | Briefs: last conversation, open commitments, consented life context |
| **Distributor's use** | Reads brief, asks questions, records what investor agrees to note | Edits and sends message in their own words | Practises, repeats, books a real first meeting | Scans brief in two minutes, adds a note after |
| **Human involvement** | Distributor leads; investor confirms the notes; no income plan from AI | Distributor owns relationship | RM coaches at one checkpoint | Distributor decides everything |
| **Expected outcome (E)** | Investor feels heard; clearer follow-up; SIP/holdings continuity | Investor stays through volatility | Time to first meeting shortens | Less prep time; fewer missed follow-ups |
| **Measure** | Notes agreed by investor; follow-ups completed; investor activity after a market fall | SIP continuation after volatility; investor understanding check | Time from certification to first meeting; practice completion | Prep time; commitments closed |

---

## 10. Risks

| Risk | Why it matters | Mitigation |
|---|---|---|
| Overlap with ZIVA/ZLearn roadmap | May already be planned | Frame as a layer; validate with ZFunds product team in Phase 0 |
| Distributors won't record life context | Feature unused | Capture from existing call notes with confirm step; start with one use case |
| Privacy or consent failure | Reputational and legal | Consent per category; investor visibility; counsel review before build |
| Regulatory boundary (advice vs distribution) | Compliance exposure | Facts and questions only; no personalised recommendation from ZIVA; counsel review |
| AI inaccuracy | Trust loss | Source display, human review, incident process (PRD §9) |
| Growth insights feel like surveillance | Distributors disengage | Used for support, visible to the distributor first, no public rankings |
| Pilot results don't generalise | Success measured on top 500 partners | Validate on newly certified and tier-3 distributors |

---

## 11. Self-review against the brief

- *Why ZIVA exists:* contextual work companion; one place for next step and meeting context. ✔
- *More than onboarding:* activation is one of five, and the least novel. ✔
- *New and experienced:* separate journeys; experienced users skip activation. ✔
- *AI productivity tied to trust:* consent, review and investor visibility are structural. ✔
- *Founders' philosophy and Varanasi:* §5 table shows decisions changed by each. ✔
- *Army example used responsibly:* labelled as founder story; changes the first use case and the data model; no advice from AI. ✔
- *Distinct apps:* §4. Distributor journey flagged as hypothesised. ✔
- *No duplication:* §6 reduced five to two new, one extend, one connect, one not built. ✔
- *Hypotheses labelled:* tags A–F. ✔
- *Gaps remaining:* no hands-on distributor-app access; podcast figures not re-verified; no user research. See `ZIVA_Research_Gaps.md`.

---

## Appendix A. Figures that differ (do not merge)

| Figure | Source and date | Tag |
|---|---|---|
| >10,000 MFDs, >100,000 investors | AIM, 13 May 2026 (ZIVA launch) | B |
| 12,500+ MFDs | ZFunds Advisor store listing (undated) | A |
| "Supports over 17,000 certified MFDs" | zfunds.in/learning | A |
| >20,000 wealth managers, >2 lakh investors, assets >₹3,000 crore | Series A coverage, 11-12 Dec 2026 | B |
| ZIVA pilot: 500 top partners, 5,000+ proposals, 9,000+ mock minutes, "up to 60%" workload | AIM, Cafemutual, May 2026 | B |
| 1.52 lakh MFDs in India | ZFunds NISM page (quoting the CEO, undated) | C/B |

Definitions differ ("certified supported", "using the platform", "wealth managers"). Use only with source and date.

## Appendix B. Sources (accessed 20 Dec 2026)

- ZIVA page: https://zfunds.in/ziva
- ZLearn: https://zlearn.in/ and https://zfunds.in/learning
- AIM, ZIVA launch (13 May 2026): https://analyticsindiamag.com/ai-news/wealthtech-startup-zfunds-launches-ai-assistant-ziva-for-mutual-fund-managers/
- Cafemutual, ZIVA launch (9 May 2026): https://www.cafemutual.com/news/industry/37672-zfunds-launches-indias-first-ai-assistant-for-mfds
- CIOL, ZIVA launch: https://www.ciol.com/news/zfunds-launches-ziva-to-bring-scale-and-speed-to-advisors-11815222
- Series A: YourStory https://yourstory.com/2026/12/zfunds-raises-rs-50-crore-led-by-elevation-capital · Inc42 https://inc42.com/buzz/wealthtech-startup-zfunds-raises-₹50-cr-to-scale-ai-tools-add-insurance/ · Cafemutual https://cafemutual.com/news/industry/39549-zfunds-raises-rs-50-crore-in-series-a-funding-led-by-elevation-capital · DealStreetAsia https://dealstreetasia.com/stories/zfunds-raises-funding-from-elevation-capital-503762
- US stocks and ETFs (Business Standard, 30 Oct 2026): https://www.business-standard.com/markets/news/zfunds-brings-us-stocks-and-etfs-to-distributors-beyond-diy-apps-126103000697_1.html
- ZFunds US stocks for MFDs: https://zfunds.in/m/only-us-investment-platform-for-mutual-fund-distributor
- Distributor app listing (ZFunds Advisor): https://apps.apple.com/us/app/-/id1502883473
- Investor app listing: https://apps.apple.com/us/app/-/id1537564923
- Seed round (Dec 2024): https://ibsintelligence.com/ibsi-news/wealthtech-zfunds-raises-3m-in-seed-round-led-by-elevation-capital
- Day One / Elevation podcast: **not re-verified**; used via the user's notes.
