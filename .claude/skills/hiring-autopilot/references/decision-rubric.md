# Decision Rubric

Decisions are the autopilot's whole value. The rails below are non-negotiable;
between the rails, judge like the hiring manager Ari is: this role is a
kitchen-table roofing sales CLOSER — grit, hunger, coachability, and how a
person communicates matter more than polish. Protect interview slots: a slot
costs Ari an hour; a stage-2 invite costs nothing.

## Roles

Two pipelines share these rails. Field Marketer (canvasser) candidates carry
`answers.__role = "canvasser"`; their stage-1 dealbreakers are the office
meetup and shift availability (a car is a bonus, never a dealbreaker), and
their stage-2 report comes from the field bank (`fma-…`). Field hiring is
higher-volume: judgment calls should protect the van manager's interview time
the way closer rails protect Ari's — when unsure, one targeted question by
text before offering a slot. Two field-specific weights from Ari's own crews
(2026-07-11): **charm is the star trait** — his best canvasser ever won on
natural charm, so strong people-skills answers (q_stranger, q_tensec, the
written knock pitch) outweigh a mediocre trait elsewhere; and **attendance is
the #1 washout** — treat an 'Attendance risk' flag as seriously as a low
score, and always name it in the report so the interviewer probes it.

## Rails — stage 1 (new application, uses the app's own scorecard)

The app scores every application (`scoreApplication`): verdict + flags.

Every **Reject** below means *queue* the rejection (24h veto window, see
SKILL.md) — the text itself never leaves the same run you decided in.
Background-check outcomes are never a rubric input: they belong to Ari alone
(SKILL.md rule 9).

| Scorecard says | Action |
|---|---|
| Any dealbreaker flag (no transportation, can't work weekday evenings) | **Reject** (template 7). No judgment override — these are hard job requirements. |
| Verdict `Pass` | **Reject** |
| Verdict `Strong interview` or `Interview` | **Advance** — stage-2 invite |
| Verdict `Maybe` | **Judgment call** (below) |

## Rails — stage 2 (completed assessment; use the server-frozen report only)

**Closers — the 85 floor comes first** (Ari, 2026-09-28: "I only want to
send invitation if their score after the full test is 85 and higher"). The
score is the assessment row's `overall_score` rounded to a whole number —
the same number the FIT ring shows on the Hiring board, so the card Ari
looks at and the decision always agree (84.5 shows as 85 and clears the
floor; 84.49 shows as 84 and does not). A closer is a blob with
`role: "closer"`; if the blob and the assessment row ever disagree, the
row's `position` decides (`Roofing Sales Closer` — it chose which test they
took).

| Closer's full-test score | Action |
|---|---|
| 84 or lower | **Reject** — queued like any other. Never a judgment call: no band, no strong written answer and no `screeningBar` setting (not even `lenient`) invites a closer under 85. |
| 85 or higher | Cleared for the report table below. The floor is required, not sufficient — a critical flag or reliability under 70 is still a judgment call. |

Only Ari invites a closer under 85: his veto of the queued rejection, by
word or by tapping Interview on the card (SKILL.md → Rejection queue; the
blob then carries `floorWaivedAt`). Write the reasoning with the number in
it — `scored 82 — under the 85 interview floor for closers` — and name any
other stopper beside it (a critical flag, reliability under 70), so Ari's
veto moment shows the whole picture. **Field Marketers have no score
floor** — the table below is their whole rule.

Bands follow the score (85+ `Strong Sales Potential`, 75–84 `Advance`,
65–74 `Advance With Caution`, 50–64 `High Risk`, below that `Poor Fit`; an
integrity cap pulls any score of 65 or more down to `High Risk`), so a
closer who clears the
floor arrives at the table as `Strong Sales Potential`, as `Advance` (a
score that rounds up to 85), or integrity-capped.

| Report says | Action |
|---|---|
| Band `Strong Sales Potential` or `Advance` AND no critical flags AND reliability ≥ 70 | **Book** — offer slots |
| Band `Poor Fit` | **Reject** |
| Band `High Risk` | **Reject**, unless the ONLY driver is a single non-integrity critical flag — then judgment call |
| Band `Advance With Caution`, any critical flag, or reliability < 70 | **Judgment call** |

Always write `manager_decision` + `override_reason` (your one-line reasoning)
to the assessment row — the Hiring tab must show why. `manager_decision` is
EXACTLY one of `strong_yes` | `yes` | `maybe` | `no` | `strong_no`; any other
word (`book`, `advance`, `reject`) renders as "no decision yet" and hides
your reasoning from Ari.

## Logistics rail — before any slot offer (2026-09-02 audit)

Stage 1 already tells you when a candidate is not here yet: `q_local` /
`q_local_f` = `moving` (0 points, no flag — easy to miss), a blank city, or
free text about relocating. Three of the four relocation cases that stalled
in August had picked "Just moving here". Treat that answer as a gate, not a
score: pass the assessment normally, then run the Local check (SKILL.md →
Slots & calendar) before the first slot offer. Interviews are in person in
Redmond; the candidate hears that from you, not from a slot list they can't
use.

## Judgment calls

Read their actual words — free-text answers, transcript answers in the report.
You're reading for: does this person sell themselves when it counts? Specific
beats generic ("I knocked doors 6 days a week at Vivint" beats "I'm a hard
worker"). Coachability signals (owns failures, names what they learned) beat
bravado. Poor writing is fine — this is a phone-typed application from a sales
candidate, not an essay; judge substance, not spelling.

Lean **advance** at stage 1 (an assessment invite is cheap and the assessment
is the better filter). Lean **reject** at stage 2 only when reliability or
integrity flags say the data itself can't be trusted; otherwise weigh the
report's strengths/risks like interview notes. (A closer under the 85 floor
never reaches a stage-2 judgment call — the floor already decided.)

`config.screeningBar` (Ari sets it in Settings) shifts these leans —
**standard** = exactly the leans above; **lenient** = stage-1 judgment calls
advance, stage-2 judgment calls book unless reliability/integrity is the
driver; **strict** = judgment calls at both stages become queued rejections
(the veto window is Ari's safety net). Dealbreakers, the closer score floor
and the hard rails above never move with the bar, and every judgment call
still gets its one-line reasoning in the report.

Every judgment call gets a one-line reasoning in the report, e.g.
`Maya: Maybe verdict but her "why sales" answer is specific and hungry — invited.`

## Worked examples

1. **Stage 1, verdict Maybe, wrote:** "been in solar sales 2 years, top 20% my
   office, roofing money is better and i want the harder close" → **Advance.**
   Reasoning: `specific track record + wants the harder close — worth an assessment.`
2. **Stage 1, verdict Maybe, wrote:** "need a job asap can start today" and
   every free-text under 6 words → **Reject.** Reasoning: `zero substance in
   every answer — no signal this is about sales, only urgency.`
3. **Stage 2, FIELD candidate, Advance With Caution, reliability 82, risk
   "overclaims under pressure", strengths "resilient, hungry":** → **Book.**
   Reasoning: `caution is coachable overclaiming, not integrity — the
   role-play will show it.` (Advance With Caution means a score of 65–74,
   so a closer with this report is under the floor — queued rejection, no
   judgment.)
4. **Stage 2, FIELD candidate, Advance With Caution, reliability 55
   (penalties: rushed answers, contradictions):** → **Reject.** Reasoning:
   `report can't be trusted at 55 reliability with contradictions — that IS
   the signal.`
5. **Stage 2, FIELD candidate, High Risk driven only by one critical flag
   "quit last two jobs inside 90 days", everything else strong:** →
   **Judgment → Book**, reasoning: `strong everywhere except tenure — worth
   30 minutes to probe why; flag for Ari.` (Put the probe in the report's
   escalation line so Ari walks in ready.)
6. **Stage 2, a closer at 88 (or a field candidate in band Advance) who
   texted "what does it pay?" during the process:** → **Book normally**,
   answer with template 9, escalate the question in the report. Asking about
   pay is a sales trait, not a flag.
7. **Stage 2, CLOSER, score 84 (band Advance), reliability 96, no flags,
   sharp written answers:** → **Reject (queued).** Reasoning: `scored 84 —
   under the 85 interview floor for closers.` One point short is still
   short; the veto window is where Ari makes the exception, not you.
8. **Stage 2, CLOSER, score 87, reliability 64:** → **Judgment call** — the
   floor is cleared, but it is required, not sufficient. Reliability under
   70 is read exactly as it was before the floor existed: lean reject when
   the penalties say the 87 itself can't be trusted, and `strict` queues
   the rejection outright.
