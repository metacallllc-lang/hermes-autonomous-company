# MetaBot · Autonomous company systems

An AI CEO and C-suite connected to durable company state, governed tools and independently checked results.
Built on [Hermes Agent](https://github.com/NousResearch/hermes-agent) ([our fork](https://github.com/metacallllc-lang/hermes-agent)). MetaBot is a division of MetaCall LP.

[Architecture](ARCHITECTURE.md) · [Current state](CURRENT_STATE.md) · [For collaborators and investors](INVESTORS.md) · [Evidence index](PUBLIC_EVIDENCE_INDEX.md)

![The VEXO Command Center on November 24: the company's read-only operations dashboard (cash, spend, credit and target figures withheld; veto notices omitted)](https://github.com/metacallllc-lang/hermes-autonomous-company/raw/main/assets/command-center-overview-2026-11-24.jpg)

## What it is

- **An operating system for an AI-run company under an owner.** A Hermes-native CEO wakes on a schedule, selects work and delegates
  to six executive seats (CEO, CFO, COO, CRO, CMO, CTO). The owner keeps root authority and a veto.
- **Governed actions.** Email, social publishing and spending go through charter-gated tools with daily caps,
  idempotency, suppression lists and an owner pause.
- **Checked results.** Every cycle and executive result is recorded with its evidence; the VEXO Command Center shows
  that record, read-only, with unknowns left as unknown.

## Where it stands — November 28, 2026

The VEXO Command Center showed one healthy authorized gateway and an available CEO route. The CEO cycle reported stagnation, with zero active executive assignments at the checkpoint. The first verified paying customer milestone remains open. [Dashboard checkpoint](evidence/VEXO_DASHBOARD_CHECKPOINT_2026-11-28.md).

## Where it stands — November 24, 2026

The CEO and CRO had been stalling, and marketplace buyers waited hours for replies. The causes were a single-provider
inference rule, an executive lane that never cleared after a gateway crash, a wake that could not restart after being
killed, and two tasks driving one browser tab. Each is repaired; the lane and retry repairs were seen working live, and
the rest have passed targeted tests only. Executive assignments passed verification 71% of the time over seven days.
**No customer, payment or revenue is claimed.**

The loop code was then run through randomized scenarios in an isolated simulator. Before repairs, 42 of 120 broke a rule; after
them, none of the first 1,082 scenarios of a 2,000-scenario run did. The repairs make unreadable veto records hold an action and stop
interrupted sends from repeating. The queued marketplace reply was later sent and verified by the company's own receipt.
The simulator does not cover model routing, real marketplace pages, email or delivery. **No customer, payment or revenue is claimed.**

[Simulator results and limits](evidence/SCENARIO_SIMULATOR_2026-11-24.md) ·
[Causes, repairs and what is not yet proven](evidence/RUNTIME_RECOVERY_AND_REPLY_SPEED_2026-11-24.md)

## Where it stands — November 23, 2026

The Command Center, now named **VEXO**, was checked panel by panel against its sources. The activity chart, headline,
inference-credit tile, mission tile, two executive views and the economy lanes were wrong or misleading and now read
the canonical stores. The company itself had idle gaps: social publishing had stopped and executives waited up to
six hours between turns. Publishing now runs every wake, revenue and marketing seats act every three hours, turns
are larger, and actions the executive model split across calls are combined. **No customer, payment or revenue is claimed.**

[Dashboard review and company fixes](evidence/VEXO_DASHBOARD_REVIEW_2026-11-23.md)

## Where it stands — November 21, 2026

The operating plan now centers on one verified paid customer and accepted delivery. The first CRO assignment ran and failed result verification. A later review closed with the underlying objective still unresolved. The weekly scorecard records zero verified customer payments and zero accepted deliveries.

The private company scheduler now records blocked model admission without crashing. Two scheduled wakes verified that behavior with zero model calls. Gateway admission still awaits reconciliation of the configuration and runtime fingerprints.

[First customer focus and scheduler verification](evidence/FIRST_CUSTOMER_AND_ADMISSION_2026-11-21.md)

## Where it stands — November 20, 2026

The executives now look for income as well as act. The company opened four marketplace gigs it can deliver itself
(three live), built an order desk that acknowledges, works, reviews and delivers an order under the owner's veto,
and gave each seat a growth engine: brainstorm, run a measured experiment, research prospects, and launch an offer
only when it clears the margin rule and maps to a delivery the company can perform. The first executive-launched
offer and the first experiment followed. Thirteen faults that stopped the loop from acting were found and repaired.
**No customer, order, payment or revenue is claimed.**

[Gigs, order desk, growth engine and repair evidence](evidence/GROWTH_ENGINE_AND_ORDER_DESK_2026-11-20.md)

<details>
<summary>Build history — November 16 and earlier</summary>

## November 16 — executives act under an owner veto

The executives now act. Each seat has a governed action tool for its own outcomes: internal actions run at once,
and external ones (email, marketplace replies, publishing, invoices) post a veto notice with the full message and
run automatically after 60 minutes unless the owner vetoes. On November 16 two executive-written emails went out
(one to an inbound prospect, one to a cloud startup program), four posts were published and the CFO read the bank
of record. Five faults that had kept the loop from acting were found and repaired.
**No customer, payment or revenue is claimed, and neither email has a reply yet.**

[Action authority and repair evidence](evidence/CSUITE_ACTION_AUTHORITY_2026-11-16.md)

![C-Suite view of the Command Center on November 16](https://github.com/metacallllc-lang/hermes-autonomous-company/raw/main/assets/command-center-csuite-2026-11-16.jpg)

## November 13 — audit and owner-approved repairs

A full audit of the runtime's own ledgers found why the company had not earned: 66% of 4,336 CEO cycles ended
refusing to idle while no work was executable, outreach required buyer intent that its sources could not supply,
and completed executive work was discarded on citation format. Owner-approved repairs are deployed (growth
generation, a governed daily outreach wave, model routing that follows the owner's Hermes model picker,
Facebook/Instagram/LinkedIn publishing) and the dashboard was rebuilt.
**The repairs are not yet verified live, and no customer, payment or revenue is claimed.**

[Audit and repair evidence](evidence/COMPANY_AUDIT_AND_REPAIR_2026-11-13.md)


An AI CEO and C-suite connected to durable company state, governed tools and independently checked results. Built on [Hermes Agent](https://github.com/NousResearch/hermes-agent). MetaBot is a division of MetaCall LP.

[Architecture](ARCHITECTURE.md) · [For collaborators and investors](INVESTORS.md) · [Evidence index](PUBLIC_EVIDENCE_INDEX.md)

## November 9 — GitHub evidence review (not a runtime check)

[Repository-only review](evidence/GITHUB_REPOSITORY_REVIEW_2026-11-09.md): latest inspected full frozen-source audit remains **155/163** on November 7. The elapsed OpenRouter trial window has no verified final result in the reviewed published documents. GitHub changes do not restart or repair the live CEO, prove revenue, or certify a current company state.

## November 7 — recovery engineering follow-through

New qualified evidence now interrupts lane waiting checkpoints; timestamps and
duplicate rows cannot rearm work. Independent source failures remain scoped.
The health report clears a superseded blocker when the current objective clears
it. Dashboard trigger timing and lazy recovery-code deployment checks are corrected.
Supported idle maintenance verified one healthy current gateway and preserved work.

The new frozen-source audit ran **163 suites: 155 passed,
8 nonpassing**. Original fixture and history-read limits remain intact.
Separate discovery-to-queue fixtures verify one admitted synthetic signal exactly
once; they do not establish a new real buyer, payment or funding award. Full company
and commercial acceptance remains incomplete. The original 48-hour trial clock is unchanged.

[Repair evidence and remaining limits](evidence/RECOVERY_ENGINEERING_2026-11-07.md).

## Earlier November 6–7 checkpoint — execution repair

The VEXO dashboard is redesigned and responsive. Normal scheduling independently
reconciled at least two single-occurrence CRO tasks on OpenRouter/DeepSeek. The
root CEO now also has independent proof of exactly one scheduled occurrence.
The company mission remains open.

The final frozen-source audit ran **159 suites: 150 passed,
9 did not pass**. The final repair checks include 15 CEO lifecycle
scenarios, eight research-receipt tests, 19 supervisor checks and 11 mission-evidence tests. A separate
read-only public-site check passes **31/31**. Historical proof, offline coverage,
snapshot timing and multi-minute preparation overhead remain explicit; complete
company and commercial acceptance are not established.

The public [Hermes build repair PR #4](https://github.com/metacallllc-lang/hermes-agent/pull/4)
is merged after hosted verification, including native Windows installation and
upgrade testing. Its process inventory now calls the active scanner while retired
compatibility shims remain inert. The managed installation has the same narrow fix.
Private company integration is archived
separately. The original 48-hour trial ends November 8 at 10:36 AM Guatemala time.

[Repair, verification and remaining limits](evidence/CYCLE_DASHBOARD_REPAIR_2026-11-06.md).

Earlier checkpoints below retain their original dates and scope.

---

<details>
<summary>Preserved earlier build notes and observations</summary>

## November 6, 2026 — OpenRouter field trial running

The six executive routes now select **DeepSeek V4.1 Flash 1017 on OpenRouter**.
Separate inert native TOOL and CEO checks passed using four paid requests;
ordinary Hermes requests were then observed on that exact provider and model.
The 48-hour observation window runs **November 6, 10:36 AM → November 8,
10:36 AM, Guatemala time (UTC−6)**. Interactive activity and autonomous executive
work are measured separately. Results are pending.

Paid-route, transport and lifecycle verification passed **41 focused checks**.
The latest complete company audit remains **133/149**; separate repaired reruns
bring the latest-result view to **147/149**, with two historical evidence suites
unresolved. This is not a new full passing audit. Earlier source, mailbox,
scheduling and observer repairs remain scoped engineering evidence.

The public Hermes build repair PR #3 is merged. PR #4 remains open and unmerged;
private integration changes are not shipped by the public fork. No new verified
client, collected customer payment, funding award, self-funding or sustained
commercial autonomy is established by this trial. Earlier records below retain
their original dates and are historical observations.

[Trial scope and evidence](evidence/OPENROUTER_TRIAL_2026-11-06.md).

---

## Work completed — November 5, 2026

Completed milestones include the merged public Hermes build repair, independently
verified native executive completion and automatic continuation, qualification
deadline/policy-refresh repairs, and the November 4 scheduling repair with
**57 focused checks passing**. The latest complete company audit remains
**133/149 passing**; separate repaired reruns produce **144/149 latest results**,
with five suites unresolved. These are different validation scopes.

The public fork's [catalog-test repair PR #4](https://github.com/metacallllc-lang/hermes-agent/pull/4)
and the private recovery archive are still unmerged. The November 5 local health
artifact reports **DEGRADED**; cash and recognised revenue are **UNKNOWN**. No new
verified customer conversion, collected payment, funding award or continuous
commercial autonomy is established. [Completed work, sources and limits](evidence/WORK_COMPLETED_2026-11-05.md).

All checkpoints below are preserved historical observations, including their
original use of “current” or “latest”; they are not November 5 runtime telemetry.

---

**November 2 review:** the company still reports **STAGNATION**. The false missing-terminal alert is repaired. The earlier **137/149** audit predates that six-file follow-up; only its three targeted suites were rerun. Full company build and commercial acceptance remain incomplete. [Current evidence and GitHub maintenance](evidence/GITHUB_REVIEW_2026-11-02.md). Earlier checkpoints below are historical.

**Preserved repair checkpoint — November 1, 2026:** 79 reviewed local sources applied; complete audit **137/149 passed, 12 failed**. A later startup observation passed all ten checks with one healthy gateway and six free-only executive routes. The company remains commercially stalled: no verified client, collected customer revenue, funding award or continuous autonomy. [Dated evidence and outstanding work](evidence/COMPANY_AUDIT_2026-11-01.md). Earlier checkpoints below remain historical.

**Preserved verified checkpoint — October 31, 23:00 UTC:** 21 reviewed private-runtime files were applied. Compute and delegation were enabled; one healthy authorized gateway and all ten executive-start preconditions passed. All six roles selected guarded free routes. The [fork build repair](https://github.com/metacallllc-lang/hermes-agent/pull/3) passed all expected hosted workflows on reviewed head `fc1c81404f20` and was merged. See the dated audit for platform results and boundaries. No verified client, collected customer revenue, funding award or continuous commercial autonomy is established. [Dated repairs, evidence and limits](evidence/COMPANY_AUDIT_2026-10-31.md). Earlier checkpoints below remain historical.

# Hermes Autonomous Company

**Dated recovery — October 31, 00:35 UTC (October 30 in Guatemala):** Compute and delegation were enabled; exactly one gateway was healthy and admitted; all ten CEO preconditions passed. All six roles selected the qualified free Nous/Beam route, subject to proof expiry and normal admission. Internal executive execution and verified reconciliation were observed. **No verified client, collected customer revenue, funding award or continuous commercial autonomy was established.** Hosted fork build acceptance remains incomplete. [Repairs, evidence and limits](https://github.com/metacallllc-lang/hermes-autonomous-company/blob/main/evidence/COMPANY_AUDIT_2026-10-30.md). Earlier dated checkpoints below are preserved history, not current telemetry.

**Preserved availability — October 29, 22:14 UTC:** the provider withdrew the newly qualified free model. The production wake correctly refused unavailable current price evidence. Full autonomous C-suite execution remains blocked; delegation permission is enabled, while a capacity hold preserves pending events and existing scheduled checks re-evaluate normal free admission. The earlier qualification checkpoint below remains historical evidence. [Current audit and build limits](https://github.com/metacallllc-lang/hermes-autonomous-company/blob/main/evidence/COMPANY_AUDIT_2026-10-29.md).

**MetaBot: one Hermes-native AI CEO, a governed executive team, and an evidence trail for what the company actually did.**

The human owner retains **root + veto**. The CEO selects authorized work; executives execute; independent verification determines what can be recorded as an outcome.

**Start here:** [60-second evidence walkthrough](DEMO.md) · [Current proof and limits](CURRENT_STATE.md) · [Claim-by-claim evidence](PUBLIC_EVIDENCE_INDEX.md)

![MetaBot operating model: owner authority, one Hermes CEO, executives, verification and canonical state. Architecture illustration, not a live runtime capture.](assets/company-loop.svg)

## Latest operating progress — October 29, 21:25 UTC

A newly catalogued exact free model passed separate independently verified TOOL and inert CEO qualification. Normal admission accepted it with a six-hour CEO-proof deadline; delegation was enabled and the satisfied model-wake hold cleared. **The resumed production wake is still being verified; full C-suite economic autonomy is not established.** [Qualification, safety repair and evidence limits](evidence/COMPANY_AUDIT_2026-10-29.md). The earlier unavailable/paused checkpoints below are historical.

## Latest verified wake repair — October 29, 2026

The scheduled launcher now records correlated completion and keeps deterministic checks available when company compute is ON and delegation is paused. A real pass completed with `MODEL_WAKE_HELD`, zero inference calls and no event acknowledgements. **Executive autonomy remains unproven at this checkpoint.** [Audit and build boundaries](evidence/COMPANY_AUDIT_2026-10-29.md).

## Current operating boundary — October 29, 2026

**Measured engineering progress; not yet autonomous commercial operation.** The owner can now park resource-intensive company compute independently of the C-suite delegation pause, with Windows owner authentication, durable audit, restart prevention and observable process/resource status. At the recorded acceptance, **zero identified executive processes** remained while parked. Total PC CPU nevertheless fluctuated widely; no overall performance cure or controlled speedup is claimed.

**The next hard blocker is model admission:** the production CEO route was **NONE** in the latest verified operating cycle; no current admissible TOOL + CEO proof pair was available. Genuine CEO/C-suite autonomous completion, a paying customer, collected new revenue and a live sponsor checkout remain **unproven**. Background schedules are intentionally parked when the owner needs the computer, not continuously running.

**For engineering reviewers and potential sponsors:** [October 29 scoped production milestone](evidence/OWNER_RESOURCE_CONTROL_2026-10-29.md) · [Evidence and outstanding limits](CURRENT_STATE.md) · [Support verification and inference capacity](SPONSORSHIP.md). Sponsorship supports validation, not privileged access or relaxed governance. Older dated milestones below remain historical evidence, **not current live status**.

## Preserved operating checkpoint — October 26, 2026

**MetaBot / MetaCall is now prioritizing customer conversion over additional broad infrastructure work.**

The October 26 reconciliation adds a stricter commercial boundary:

- recent acceptance evidence measured exactly one healthy authorized gateway, healthy cron admission and scheduler/supervisor continuity;
- a free Solar CEO route was admitted during a bounded proof window, while later Command Center views became stale/degraded and must not be treated as stronger than canonical evidence;
- CRO assignment **7b2c5c7d1592** was reconciled as **TIMED_OUT_NEVER_RAN / terminal TIMED_OUT** after the subagent failed to execute; no blind replay was performed;
- the latest commercial-readiness snapshot reports outbound send, reply detection and governed reply send as **READY**, with B1 authorized;
- Mercury ACH/wire and invoicing are enabled and **collect_payment is CONFIGURED**, but no real customer payment has yet live-verified the collection path;
- a ContactOut representative offered an extended no-cost trial of approximately **2,000 contacts**; this is a resource/vendor opportunity, not customer, revenue, cash or funding;
- MetaBot social queue exhaustion is now treated as **CONTENT_GENERATION_DUE** when fresh verified material exists; MetaCall publishing and LinkedIn remain separately blocked on credential/review conditions in the latest accepted observation;
- **CURRENT CASH remains UNKNOWN** unless freshly measured; **LAST VERIFIED CASH remains $0.96** from the dated treasury observation.

The commercial priority is now **SELL → FOLLOW UP → CLOSE → COLLECT → ONBOARD → FULFILL → VERIFY → DELIVER → RETAIN**. Engineering should outrank commercial execution only when a fresh measured defect directly blocks that chain.

See the [October 26 production reconciliation](evidence/PRODUCTION_RECONCILIATION_2026-10-26.md), [current proof and limits](CURRENT_STATE.md), and [claim-by-claim evidence](PUBLIC_EVIDENCE_INDEX.md).

**Next milestone:** convert a qualified buyer into a governed close and independently verified payment receipt while funding/resource acquisition and social distribution continue in parallel.

## Preserved October 25 production boundary

**MetaBot has now restored a naturally executed production CEO route and recorded its first verified current semantic commercial effect.**

October 25 reconciliation establishes:

- natural production execution through `nous/reflection/beam-1.0-501b-a23b:free`;
- four-way agreement across canonical route, selector, runtime and company-state route at acceptance time;
- no route-state divergence in the natural acceptance cycle;
- stale Command Center `CEO route: NONE` treated as projection debt unless it affects real execution;
- ContactOut reconciled as an already handled external response with a future follow-up, preventing duplicate-send behavior;
- an independently initiated Equisettle inbound answered through a governed B1 reply and independently Sent-folder verified;
- typed commercial transition `HUMAN_INBOUND → B1_REPLY_SENT → SEND_VERIFIED → AWAITING_BUYER_RESPONSE`;
- that transition counted once as a **new semantic commercial effect**;
- follow-up state semantics hardened so future-dated/awaiting-response work is not collapsed to EMPTY;
- Fiverr QBO cleanup correctly held on unsupported attestation, while the AI-automation gig remains the preferred executable marketplace path via native real-Chrome control;
- **CURRENT CASH remains UNKNOWN** while the dated **LAST VERIFIED CASH** observation is **$0.96**, because Mercury API reachability is presently blocked.

Pipeline records, sends, provider acceptance, meetings, internal artifacts and dated treasury observations remain distinct from customers, recognized revenue and current cash.

See the [October 25 production reconciliation](evidence/PRODUCTION_RECONCILIATION_2026-10-25.md), [current proof and limits](CURRENT_STATE.md), and [claim-by-claim evidence](PUBLIC_EVIDENCE_INDEX.md).

**Next milestone:** produce one **new verified external effect**—preferably publish the Fiverr AI-automation gig or advance a real buyer/resource interaction—then continue through **SELL → CLOSE → ONBOARD → COLLECT → FULFILL → VERIFY → DELIVER → COLLECT BALANCE → RETAIN**.

## Preserved October 24 route-admission boundary

At the October 24 boundary, capability qualification was separated from production authority. Beam and Solar Mini4 had measured TOOL + CEO capability evidence but were not yet production-admitted; Step-3.7 had been admitted, consumed by a real CRO turn, failed independent verification and was revoked. That route-none state remains valid historical evidence for its own observation window and is superseded by the October 25 natural Beam acceptance.

The failed Step identity remains preserved and lesson **L-304** remains part of the failure-learning record.

See the [October 24 production reconciliation](evidence/PRODUCTION_RECONCILIATION_2026-10-24.md).

## Preserved October 22 semantic progress proof

October 22 production acceptance added semantic progress accounting to the existing CEO/company loop:

- canonical CEO-cycle records compare substantive pre/post company state rather than timestamps, command wording, model choice or mere tool/process success;
- after **2 no-effect attempts**, bounded recovery switches through method → independent source → lane → objective → existing governed exact-blocker repair;
- natural cycle `ceo-cycle-20261022T235228Z` persisted **STAGNATION** with streak **11**, identical semantic pre/post fingerprints and zero verified transitions/effects;
- failed identities are fenced instead of replayed or renamed;
- charter/seal, protected history, owner root+veto, PT2H watchdog cadence and existing authority paths remained intact.

See the [October 22 semantic progress watchdog evidence](evidence/SEMANTIC_PROGRESS_WATCHDOG_2026-10-22.md).

## Preserved October 21 commercial proof

**The company can now naturally discover a current external buyer signal and preserve a truthful decline when the work exceeds verified capacity.**

October 21 added four accepted operating proofs:

- commercial deadlines earlier than the PT2H watchdog naturally re-arm the existing CEO task;
- the inbound adapter covered all four configured company INBOXes and classified **279 messages** without the earlier false incomplete-coverage state;
- one policy-compliant live MetaCall source naturally admitted a current public QuickBooks buyer signal through the existing EconomicDiscovery path;
- the subsequent internal CRO result was correctly rejected, and independent capacity review declined the published full role because it exceeded the verified MetaCall delivery envelope.

No customer application or send was required or attempted by that internal CRO assignment. No customer conversion, recognized revenue or collected cash is claimed.

The currently verified MetaCall delivery envelope is narrower than the broader commercial roadmap: bounded, export-based QuickBooks cleanup/reconciliation/categorization/proposed-entry/reporting work, one entity, with an approximately 20-hour delivery cap.

See the [October 21 production reconciliation](evidence/PRODUCTION_RECONCILIATION_2026-10-21.md).

**Next milestone:** verified-offer-fit buyer → valid CRO artifact → separately governed outbound action → independently verified external effect → **CLOSE → COLLECT → DELIVER → RETAIN**.

### Preserved October 15 production evidence

| Observed in the October 15 production evidence | Proof boundary |
|---|---|
| October 15 observed production was **Hermes v0.22.2**, base commit `d923a5eb487a17c0a68801bba9ef0f56c81040a8`, with preserved local runtime repairs | Git HEAD and live runtime identity agree. v0.22.1 remains the historical migration/rollback milestone. See the [current scoped record](evidence/HERMES_V0_22_2_SELF_FUNDING_2026-10-15.md). |
| Rollback checkpoint independently verified before cutover | **8/8** database integrity checks passed; git bundle + HEAD matched; **23,622** manifest entries had zero missing files or hash mismatches. |
| Governance loaded in production and synthetic cron admission/recovery passed | One owner; governance hook evidence advanced during the synthetic session; in-flight restart produced `claimed → running → unknown` with one execution row and no replay. |
| Pre-existing automatic paid fallbacks were removed | All six approved paid primaries remain configured; housekeeping/per-job free selection is explicit and automatic fallback chains remain empty. Paid admission requires funding proof; this is not a total-cost measurement. |
| Earlier event-driven company evidence remains preserved | October 12–14 evidence still documents CEO wake/delegation, terminal handling, concurrency and bounded outreach verification; it is historical context, not the latest milestone. |

**October 15 status: v0.22.2 admission PASS WITH QUALIFICATION / PROVEN-SCOPED; self-funding enforcement activated with ordinary paid admission CLOSED pending a recovery-cost bound; full company convergence remains PARTIAL.** `max_iterations` is a hard bound; `run_budget_seconds` is not a hard wall-clock kill. Replacement-lineage and D20 repairs are proven within the reported repair scope. The [current record](evidence/HERMES_V0_22_2_SELF_FUNDING_2026-10-15.md) separates the runtime repair report, new funding acceptance, provider renewal cancellation and remaining unknowns. Self-funding status is **UNKNOWN**, not a claim that the company pays for itself. The [October 15 migration record](evidence/HERMES_V0_22_1_PRODUCTION_MIGRATION_2026-10-15.md) establishes the exact-pin cutover, governance activity, durable cron admission and scoped restart recovery. The 18 executives still use Hermes' temporary standalone compatibility arrangement, Command Center does not yet surface `execution_id` / `owner_epoch` / `generation` / receipt state, canonical receipt settlement was not observed in the cutover window, and no economic outcome is claimed. Full 24/7 autonomous operation therefore remains unproven. Public revenue and cash measurements remain **UNKNOWN** unless authoritatively measured.

The October 15 economic-resume mission was delivered to the native CEO; its current portfolio winner remains **UNKNOWN**. The Arcade.dev A23 draft remains internal and unsent, with unsupported claims and owner-approval wording returned for correction. See the [dated follow-through and nonclaims](evidence/HERMES_V0_22_2_SELF_FUNDING_2026-10-15.md#economic-resume-follow-through--october-15-2026).

Built on [Nous Research's Hermes Agent](https://github.com/NousResearch/hermes-agent). This public repository contains sanitized evidence and architecture; implementation remains private.

For technical review, start with [the walkthrough](DEMO.md). For pilots, research support or infrastructure sponsorship, see [SPONSORSHIP.md](SPONSORSHIP.md) and [INVESTORS.md](INVESTORS.md).

---

This repository documents an operating experiment in **human-governed autonomous companies**: one AI CEO coordinates an executive layer and digital workforce to pursue real business objectives while the human owner retains root authority, veto power and reserved decisions.

> **Core v1 status:** BUILT / PRODUCTION  
> **Public scope:** facts, architecture, product, evidence, failures, corrections, business model and roadmap  
> **Not published here:** source code, credentials, private customer/prospect data, banking details, security-sensitive implementation paths or raw private transcripts

## What is being built

MetaBot Solutions is developing an **Autonomous Company OS**: a governed operating architecture for AI executives and digital workers that can observe company state, reason, delegate, execute within authority, verify results, persist evidence, recover from faults and continue operating.

The system is intentionally model-independent. The language model supplies reasoning; the operating system supplies company state, authority, workflows, evidence, persistence and controls.

The operating pattern is:

```text
Human owner (root + veto)
        ↓
AI CEO
        ↓
C-suite executives
        ↓
Digital workers / tools / channels
        ↓
Verification + evidence + persisted company state
        ↺
```

## Why this repository exists

Most AI-agent demonstrations show a successful interaction. This project is documenting a harder question:

**Can an AI-led company operate continuously, economically and safely under explicit human authority — including failures, repairs, evidence and commercial execution?**

We publish the facts because credibility requires more than demos.

This repository therefore preserves:

- what has been demonstrated;
- what remains unproven;
- failures and corrections;
- commercial progress;
- governance boundaries;
- product and pricing direction;
- sponsorship and investment opportunities;
- the path from digital workers to a full Autonomous Company OS.

## Evidence language

We deliberately distinguish different levels of proof.

For example:

```text
PROVIDER ACCEPTED
≠ RECIPIENT DELIVERED
≠ RECIPIENT READ
≠ HUMAN REPLY
≠ SIGNED CUSTOMER
≠ CASH COLLECTED
```

A claim is not upgraded merely because the next state would be convenient.

## Preserved public status — October 12–15

**October 15: Hermes v0.22.1 production cutover PASS; architectural convergence remains open.** The [dated migration evidence](evidence/HERMES_V0_22_1_PRODUCTION_MIGRATION_2026-10-15.md) records the exact pin to `297552a9d646119871391d202509822cd86330df`, independently verified rollback checkpoint, production governance-hook activity, removal of pre-existing automatic paid fallbacks, and scoped idle/in-flight restart recovery. Executives still use the temporary standalone compatibility arrangement; served-profile convergence and Command Center execution identity remain outstanding. Receipt settlement is UNKNOWN. This milestone establishes no economic outcome or full 24/7 continuity.

The later [October 14 reconciliation and continuation proof](evidence/RECONCILIATION_CONTINUATION_PROOF_2026-10-14.md) closes the `health_fresh` reconciliation deadlock: event wakes used a 90-second health-collector timeout, while the successful scan needed 160.5 seconds. The repair uses the existing 300-second bound without weakening freshness or verifier requirements. The original result and a distinct successor were independently reconciled and retired; another CRO sponsorship-preparation run followed. Global health remains **DEGRADED**, the two-hour watchdog is unchanged, and `paid_model_budget_usd=0` with free-only routing remains the recorded constraint. No paid-model spend was observed in this scoped repair/continuation record; model cost remains unmeasured.

The [October 14 economic-coverage and recovery addendum](evidence/ECONOMIC_COVERAGE_AND_RECOVERY_2026-10-14.md) adds scoped social execution, CEO-selected sponsorship preparation and scheduled-path reboot continuity. Fresh post-Hermes-restart reconciliation progressed, but full restart recovery remains open. The overall classification remains **PARTIAL / PROVEN-SCOPED**.

The following preserves the 2026-10-13 public reconciliation of operating evidence:

- Core v1 remains **BUILT / PRODUCTION**.
- Human owner remains **root + veto**, not routine dispatcher or option selector; execution improvements cannot expand protected authority.
- One canonical Hermes-native CEO loop remains the company operating loop.
- A natural scheduled CEO wake has now demonstrated real CEO inference, work selection, governed executive delegation and isolated CTO-home execution on the ordinary production path.
- The earlier CTO attempt remains failed. Later evidence proves real event-driven failure continuation and CFO/CMO concurrency; full continuous operation remains **PARTIAL / PROVEN-SCOPED**, not fully proven.
- The follow-up routing repair passed independent acceptance; three bounded follow-up sends were **SEND ACCEPTED + SENT-FOLDER VERIFIED**, with matching pipeline updates and no duplicate sends. This does not prove delivery, reading, replies, customers, revenue or cash.
- The commercial mission is now explicitly **multi-engine**: marketplace/Fiverr fast cash, MetaCall services, MetaBot pilots/licensing, investors/acquirers, and sponsorship/resources.
- Recognized revenue and treasury state remain **UNKNOWN unless independently measured**; the public record does not convert missing measurement into $0.
- Real outbound commercial activity exists, but recipient delivery, signed-customer revenue and cash collection are not yet proven.
- Failures and corrections remain part of the public evidence trail rather than being rewritten as success.

See [CURRENT_STATE.md](CURRENT_STATE.md), [TRACTION.md](TRACTION.md) and [COMMERCIAL_OPERATING_STRATEGY.md](COMMERCIAL_OPERATING_STRATEGY.md).

## Continuous company direction

The intended end state is not a company that wakes every few hours.

It is a **continuous event-driven autonomous company** in which meaningful events wake the CEO immediately, independent C-suite lanes can work concurrently, and terminal executive results trigger verification/reconciliation/continuation. The two-hour schedule is watchdog/recovery only.

The system should be:

> **Always available, not always consuming inference.**

When authorized useful work exists, the company should keep moving. An empty event inbox alone does not justify idle: review eligible opportunities, due follow-ups, pipeline review, due discovery and economically useful capability repair. When those checks find nothing due or eligible, it may sleep cheaply until an event or watchdog wake occurs.

The existing loop has scoped production evidence; the priority is proactive economic execution and remaining acceptance, without new architecture layers. Scoped successful reconciliation/retirement and next economic work are now evidenced by the [October 14 reconciliation and continuation proof](evidence/RECONCILIATION_CONTINUATION_PROOF_2026-10-14.md); repeatable unattended operation and immediate wake latency across all successful completions remain acceptance requirements. Reconciled dashboard rows alone do not establish that chain.

See [CONTINUOUS_COMPANY_LOOP.md](CONTINUOUS_COMPANY_LOOP.md).

## Why this is an ambitious bet

The project is not trying to win by making a prettier chatbot.

The bet is that the next valuable layer above individual AI agents is a **governed autonomous economic operating system**: a system that can carry durable authority, company state, executive roles, tools, verification, recovery and commercial objectives across models and sessions.

The credible version of that idea must survive real failure.

That is why the public record deliberately preserves failed repairs, stale state, refused actions, unknown measurements and incorrect prior claims instead of polishing them away.

The target proof is stronger than agent orchestration:

```text
economic objective
→ authorized CEO decision
→ delegated executive work
→ real tool execution
→ independently verified outcome
→ durable company state
→ next autonomous decision
→ external economic result
```

If that loop becomes repeatable, the value is not the prompt or the model. The value is the operating system around them.

## Hermes Desktop / Agent OS surface

On October 12, 2026 the existing MetaBot Command Center was integrated into Hermes Desktop as a standalone local plugin surface named **METABOT COMPANY**.

The integration preserves the chosen architecture:

```text
Hermes runtime
= agent execution

AI-OS
= canonical company / governance / economic state

MetaBot Command Center
= read-only company projection

Hermes Desktop
= primary owner Agent OS shell
```

The company surface can correlate executive assignments with exact Hermes profiles, jobs, attempts and stored sessions, and can navigate between the company-level view and the owning Hermes session.

The integration does not create a second scheduler, second authority plane or second source of company truth.

A real ordinary CTO cycle was observed through dispatch, running activity and terminal failure with changing model/tool counters. The UI preserved the failure rather than promoting process completion to success.

That failed October 12 attempt remains historical evidence. Later event-driven failure continuation and CFO/CMO concurrency are proven within scope. October 14 adds scoped successful reconciliation/retirement and autonomous economic continuation; universal successful executive continuation and full 24/7 operation are not claimed.

## Product direction

The commercial product has evolved from individual AI agents into a hierarchy:

```text
MetaBot Autonomous Company OS
        ↓
Autonomous executive / C-suite layer
        ↓
Department workforces
        ↓
Specialized digital workers
        ↓
Integrations + governance + audit + human checkpoints
        ↓
Ongoing workforce operations
```

The historical product thesis remains:

> **Build Your Workforce — not Buy an AI Agent.**

See [PRODUCT.md](PRODUCT.md) and [product/PRICING.md](product/PRICING.md).

## Multi-engine commercial operating model

MetaBot / MetaCall is not relying on one commercial funnel.

The governed company operating system supports multiple parallel economic engines:

- **marketplace / fast-cash services** — including Fiverr-style service offers where current demand can be measured quickly;
- **MetaCall Solutions** — bookkeeping, QuickBooks, cleanup, reconciliation, reporting and CFO-support services;
- **MetaBot Solutions** — digital workforces, autonomous-company infrastructure, pilots, licensing, partnerships and strategic transactions;
- **investment / acquisition** — strategic investors, angels, venture capital, potential acquirers and licensing partners;
- **sponsorship / non-dilutive resources** — model credits, cloud/API credits, hardware, startup programs, grants and research partnerships.

The CEO is expected to allocate effort dynamically toward the highest expected economic value rather than treating every channel equally.

The strongest near-term proof is not another internal architecture milestone. It is externally verified economic progress: a paid order, cash received, a serious investor/acquirer meeting, diligence, a sponsor commitment, model credits, hardware/resources, or another measurable transaction advance.

See [COMMERCIAL_OPERATING_STRATEGY.md](COMMERCIAL_OPERATING_STRATEGY.md).

## Public evidence policy

The deeper build history remains private because it contains implementation detail and sensitive operational evidence. This public repository publishes sanitized, supportable facts derived from that record.

We do **not** publish:

- source code;
- API keys, tokens or secrets;
- private email addresses or prospect identities;
- banking identifiers;
- private correspondence;
- security-sensitive local paths;
- raw transcripts that may contain sensitive data.

See [SECURITY_AND_PRIVACY.md](SECURITY_AND_PRIVACY.md).

## For customers, sponsors, partners and investors

We are looking for aligned parties who want to help move autonomous-company technology from production proof toward commercial scale.

You can engage as a:

- **pilot customer** — deploy a digital workforce or governed autonomous workflow;
- **enterprise partner** — integrate the operating model into a real organization;
- **infrastructure/model sponsor** — provide inference, compute, API or hardware resources;
- **research/technical partner** — help test governance, safety, verification and human-AI collaboration;
- **strategic investor or acquirer** — support scale, licensing, distribution and enterprise value creation.

See [SPONSORSHIP.md](SPONSORSHIP.md), [INVESTORS.md](INVESTORS.md) and [ROADMAP.md](ROADMAP.md).

## Repository map

- [CURRENT_STATE.md](CURRENT_STATE.md) — latest public state
- [ARCHITECTURE.md](ARCHITECTURE.md) — operating architecture
- [GOVERNANCE.md](GOVERNANCE.md) — human authority and autonomous execution boundaries
- [PRODUCT.md](PRODUCT.md) — product hierarchy and customer value
- [BUSINESS_MODEL.md](BUSINESS_MODEL.md) — paths to revenue and enterprise value
- [COMMERCIAL_OPERATING_STRATEGY.md](COMMERCIAL_OPERATING_STRATEGY.md) — multi-engine revenue, capital and resource-acquisition operating model
- [CONTINUOUS_COMPANY_LOOP.md](CONTINUOUS_COMPANY_LOOP.md) — event-driven 24/7 CEO/C-suite operating model
- [TRACTION.md](TRACTION.md) — demonstrated commercial and operating progress
- [ROADMAP.md](ROADMAP.md) — next milestones
- [SPONSORSHIP.md](SPONSORSHIP.md) — sponsorship and infrastructure support
- [INVESTORS.md](INVESTORS.md) — investor / strategic-partner thesis
- [PUBLIC_EVIDENCE_INDEX.md](PUBLIC_EVIDENCE_INDEX.md) — claim/evidence map
- [INDUSTRY_LANDSCAPE_AND_COMPETITIVE_LEARNING.md](INDUSTRY_LANDSCAPE_AND_COMPETITIVE_LEARNING.md) — external benchmark, lessons and continuous-learning doctrine
- [case-study/FROM_AGENT_TO_AUTONOMOUS_COMPANY.md](case-study/FROM_AGENT_TO_AUTONOMOUS_COMPANY.md)
- [white-paper/AUTONOMOUS_COMPANY_OS.md](white-paper/AUTONOMOUS_COMPANY_OS.md)

## Important distinction

This is currently a **public evidence and architecture repository**, not a public source-code repository.

The software implementation remains private. No open-source software license is implied by publication of these documents.

---

**MetaBot Solutions — humans retain authority; AI expands execution capacity.**


## Continuous competitive learning

The project continuously studies serious autonomous-company systems, multi-agent research, agent control planes and production failure reports. Useful external lessons are tested against MetaBot's governance and evidence requirements before adoption. See [INDUSTRY_LANDSCAPE_AND_COMPETITIVE_LEARNING.md](INDUSTRY_LANDSCAPE_AND_COMPETITIVE_LEARNING.md).


</details>

</details>
