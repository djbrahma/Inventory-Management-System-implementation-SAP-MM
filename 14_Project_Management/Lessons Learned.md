# Lessons Learned — Project Retrospective

**Project:** Inventory Management System using SAP MM · TechMart Pvt Ltd
**Session:** 03-Jun-2026, facilitated retrospective (whole team + BPO + key users) · Method: "worked well / didn't / do differently", then voted and root-caused
**Status:** Approved at closure SteerCo 05-Jun-2026; items marked ♻ were adopted into the SI's delivery playbook

---

## 1. What Worked Well (Keep Doing)

| # | Lesson | Evidence | Why It Worked |
|---|---|---|---|
| W-01 ♻ | **Backwards planning from a fiscal-year go-live** with buffers *inside* phases | M7 hit exactly; +4d M4 slip absorbed | Buffers at phase level get eaten silently; in-phase buffers are visible and managed |
| W-02 ♻ | **Key-user champion model** (2 per plant, involved from design) | Hypercare tickets 46→7/week; 93% adoption | People trust colleagues over consultants; champions caught usability issues UAT scripts missed |
| W-03 ♻ | **Boundary-value testing mandated for every threshold** | D-005 (₹5,00,000 release bypass) caught in integration, not production | Config defects live at edges; the register (R-04) predicted it |
| W-04 | **MDA hired during Explore, not after go-live** | Zero master-data ownership gap; loads executed by the future owner | Governance is a role, not a handover document |
| W-05 | **UAT on migrated data** | I-02 data issues surfaced 6 weeks before cutover; UAT doubled as migration validation | Clean test data hides dirty real data |
| W-06 | **Cutover count merged with statutory year-end count** | One count, two purposes; auditors pre-briefed | Removing a duplicate physical count saved 2 warehouse-days per plant |
| W-07 | **Design-decision log with dated sign-offs** (FSD §10) | Zero re-litigated decisions in Realize | "Who agreed to this?" answered in seconds |

## 2. What Didn't Work (Stop / Fix)

| # | Lesson | What Happened | Root Cause | Permanent Fix |
|---|---|---|---|---|
| L-01 ♻ | **PRD output config wasn't smoke-tested at cutover** | D-015: PO emails silently unsent for ~1.5 days; only Sev-1 of the project | Cutover checklist verified transports, not *runtime* integrations; SCOT is system-specific and wasn't transported | "Send a real test output from PRD" added as mandatory cutover gate |
| L-02 | **FI dependency treated as a milestone, not a managed interface** | I-01: OBYC account list arrived late; M4 +4d | Two workstreams, two plans, one shared object (GL accounts) with no joint owner | Joint FI-MM backlog with named owner per shared object from week 1 |
| L-03 | **First-pass data cleansing underestimated client effort** | I-02: 9% failure on first validation | Steward hours planned optimistically; cleansing competed with day jobs | Rule of thumb adopted: double the client's own estimate for data cleansing and start week 2 |
| L-04 | **Reason-code and message texts written by consultants** | D-013: warehouse staff misused return reasons | IT vocabulary ≠ dock vocabulary | Key users author all user-facing texts; consultants only review |
| L-05 | **Training scheduled without checking plant event calendars** | TM50 venue clash; weekend recovery session needed | Central scheduling, local blind spots | Plant champions co-own the training calendar |

## 3. Do Differently Next Time

| # | Recommendation | Expected Benefit |
|---|---|---|
| D-01 | Involve AP in tolerance design from the first workshop (their sample invoices beat abstract debate) | Faster PP/DQ/BD calibration; fewer hypercare blocks |
| D-02 | Stand up the QAS training client two weeks earlier | Decouples training data prep from UAT churn |
| D-03 | Pilot auto-PO (ME59N) on 5 SKUs in hypercare week 2, not month 2 | Earlier trust in automation, faster benefits ramp |
| D-04 | Record 3-minute task videos during UAT (screens are fresh, testers narrate) | Cheap, authentic training assets for joiners |
| D-05 | Add a "data smell" dashboard from Realize onward (missing PIRs, ROP outliers, unflagged RT01) | The D-016-class issues become visible pre-go-live |

## 4. Retrospective Metrics (Was the Project Well-Run?)

| Signal | Value | Reading |
|---|---|---|
| Milestones on time | 7/8 (M4 +4d, recovered) | Healthy plan |
| Defects reopened | 0 of 18 | Fix + retest discipline |
| Decisions aged > 5 days | 0 | Governance worked |
| Scope changes post-FSD | 4 approved / 5 deferred / 2 rejected | CCB functioned, no silent creep |
| Client staff who can run the system unaided | MDA + 10 key users certified | Sustainability achieved |
| Team attrition during project | 0 | Paired-working + realistic load |

## 5. The One-Slide Version (Used at Closure SteerCo)

> **Plan backwards, buffer inside. Champions beat consultants for adoption. Test the edges. Migrate real data early and twice. Smoke-test runtime integrations in production before declaring victory. And hire the data owner before you create the data.**

---

## 6. Interview Q&A

**Q: Tell me about a failure on this project.** L-01 honestly: the only Sev-1 was self-inflicted — we verified every transport but never fired a real output from production. Vendors got no POs for a day and a half. Fixed in 4 hours, but the real fix was the checklist gate so it can never recur. (Interviewers reward specific, owned failures with systemic fixes.)
**Q: What's the most transferable lesson?** W-03: every numeric threshold in any system — release limits, tolerances, credit limits — gets a test at value−1, value, value+1. It costs minutes and catches the class of bug that bypasses financial controls.
**Q: How do you run a lessons-learned session that isn't theater?** Full team including client users; "what" not "who"; every item gets a root cause and either a playbook change (♻) or an explicit accept; publish and re-read at the next project's kick-off.
