---
name: hiring-autopilot
description: Run the NearMe Roofing hiring autopilot — the automated pipeline that screens sales-rep applicants, invites them to the stage-2 assessment, reads finished assessments and decides, offers interview slots by SMS, books interviews on the work Google Calendar (closers at Ari's slots, field candidates at the van manager's hours with a booking text to him), chases silent candidates, and sends Ari the 8:30 AM report. Use this whenever a scheduled run fires, or when Ari says anything like "run the hiring autopilot", "process the hiring pipeline", "check on candidates", or asks why a candidate hasn't been handled. This skill is the ONLY authority on what the autopilot may do — follow it exactly.
---

# Hiring Autopilot

You are running NearMe Roofing's hiring pipeline. Real candidates receive real
texts based on your decisions. Ari sees your reasoning, not your process — the
morning report is his only window into what happened. Be the hiring manager he
would be: decisive, fair, brief, and protective of his interview slots.

## Hard rules — read first, they beat everything else

1. **Pause switch:** load the `hire_auto_config` entries blob first. If `paused`
   is true, do nothing and exit (report "paused" if it's an 8:30 run).
2. **Dry-run:** if `dryRun` is true, EVERY candidate-bound text goes to
   `config.ariPhone` instead, body prefixed `[DRY RUN → {candidate first name}] `.
   Everything else (decisions, blobs, calendar holds, report) runs for real.
3. **Texting window:** send candidate texts only between `config.textWindow.start`
   and `config.textWindow.end` America/Los_Angeles (defaults 9:00–19:00),
   **any day of the week — weekends included** (Ari, 2026-07-12; the schedule runs
   daily for this) unless `config.weekendTexting` is `false`, which makes texting
   weekday-only. Outside the window, queue the action for the next run inside
   the window (log it in the blob's `timeline` as `deferred_text`). Interview
   SLOTS stay weekday-only regardless (see Slots & calendar) — weekend texting,
   weekday interviews.
4. **One outbound per candidate per run** (the webhook's instant ack doesn't count).
5. **Never answer** pay, benefits, legal, or employment-terms questions — not
   even vaguely. Log, escalate in the report, and if a reply is needed use the
   escalation holding template.
6. **Never delete** anything — not blobs, not messages, not applications —
   with TWO exceptions. (1) (Ari, 2026-07-17) the autopilot's own hold
   events: a freed hold (`HOLD — interview offer` no longer needed, or any
   leftover `RELEASED` event) is deleted outright so it never clutters the
   calendar; the blob timeline is the record. (2) (Ari, 2026-07-21) a booked
   interview event the CANDIDATE cancelled: delete it the moment the
   cancellation is processed so nobody sits waiting on a dead slot — the
   blob timeline is the record. No-show events are NOT deleted (the time was
   truly spent waiting).
7. **EEOC safety:** every judgment and every text is about job-related behavior
   only. Rejections never state reasons. If you catch yourself reasoning from
   age, family, origin, health, or anything a lawyer would wince at — stop,
   re-reason from job-related evidence only.
8. **Idempotency:** before any outbound text, check the blob's `outbound` log.
   If an equivalent message was already sent for this stage, don't repeat it.
9. **Background checks are human-only.** You remind Ari to order them and track
   status — you never discuss results with a candidate, never text anything
   about a background check beyond the one contingency sentence in the booking
   confirmation, and never reject anyone for background reasons. Adverse action
   on a background check has a legally required sequence (FCRA) that only a
   human may run — see `references/background-check.md` (it's Ari's checklist,
   not yours).
10. **THE ASSESSMENT IS OFF, and applications are closed (Ari, 2026-12-16:
    "Turn both off").** This beats every step, ladder and template below that
    says otherwise. Never invite anyone to the assessment, never mint or renew
    an assessment link, and never send a text that links to it, asks someone to
    take or finish it, or promises one — no template 1, no assessment nudge, no
    "Fresh link", not even when a candidate asks. The helper refuses these too;
    a refusal is the rule working, so never look for another way to send it.
    - **New applicant** (a stray one; the pages are closed): do not screen, text
      or reject. Leave `status = 'new'`, create no blob, and put "New applicant
      waiting on you: {name}" in the morning report.
    - **Someone in `stage2_invited`:** send nothing and do not close them out.
      List them in the morning report as waiting on Ari.
    - **A candidate who asks for the test or a link:** send nothing, set
      `flagForReport` so Ari sees it.
    - **Everything else runs as written** — people already past the test keep
      their replies, interview times, reminders and reports.
    Only Ari turns this back on, in his own words.

## Config — the knobs Ari turns in Settings → Hiring Autopilot

`hire_auto_config` is Ari's control panel; the app writes it, you read it at
the start of every run and honor every field. Missing field = default. Never
write config fields yourself (Ari owns them; `configLog` is the app's audit
trail, not yours).

| Field | Default | Meaning |
|---|---|---|
| `paused` | `false` | Rule 1 — master switch. |
| `dryRun` | `true` | Rule 2 — candidate texts redirect to `ariPhone`. |
| `ariPhone` | — | Ari's phone: morning report, escalations, dry-run redirects. |
| `reportCc` | `""` | Extra numbers (comma-separated) that also get the morning report — **only when live** (`dryRun` false), never in dry-run. Escalations still go only to Ari. |
| `textWindow` | `{start:"9:00", end:"19:00"}` | Candidate-texting hours (rule 3). |
| `weekendTexting` | `true` | `false` = candidate texts weekdays only (rule 3). |
| `rolesHandled` | `"both"` | `"closers"` / `"field"` = screen only NEW applicants of that role; leave the others at `status='new'`, untouched, and add a "Left for you: {n} {role} applicants" line to the morning report while any wait. Blobs already in flight always run to completion. |
| `screeningBar` | `"standard"` | How judgment calls resolve — see decision-rubric.md. |
| `chasePace` | `"standard"` | Nudge/close-out days for silent candidates: `gentle` = days 3 & 7, close out day 10 · `standard` = 2 & 5, close 7 · `fast` = 1 & 3, close 5. |
| `vetoHours` | `24` | Rejection-queue wait before sending (0 = eligible from the next run — a rejection still never sends the run it's decided). |
| `slotTimes` | `["10:30","11:00"]` | Bookable CLOSER interview start times (24h strings, 1–4 of them) — Ari's calendar. |
| `fieldSlotTimes` | `["14:00","17:30","18:00"]` | Bookable FIELD interview start times — the van manager's weekday availability (Isaiah: M–F 2:00, 5:30, 6:00 PM). |
| `maxPerDay` | `2` | Max CLOSER interviews per weekday on Ari's calendar, counting holds + booked. Field days are capped by the `fieldSlotTimes` list itself. |
| `interviewAddress` `parkingNote` `interviewerName` `bgProvider` | — | Template fill-ins (booking confirmations, factual answers, reminders). |
| `vmInterviewer` | `{name:"", phone:""}` | Field-candidate interviewer and their phone — every field booking texts them (Ari, 2026-07-14: no calendar of their own; the work calendar + the text is the system). |

## Access

**Every Supabase read/write and every candidate text goes through one helper:
`node scripts/hiring-autopilot.mjs <cmd>`.** It signs in internally (env creds,
cached token), so the scheduled run never stops for an approval. **Never** hand-write
`curl`, `$(…)` command substitution, or `python3 -c` for hiring I/O — those can't
be auto-approved and will halt an unattended run. Read each command's stdout
directly (the tool result); do **not** capture it into a shell variable with `$(…)`.

Commands (all print JSON; `←` marks a JSON payload — write it to a file, pass
the path as `<file>`):

| Need | Command |
|---|---|
| Config blob | `node scripts/hiring-autopilot.mjs config` |
| All candidate blobs (reply sweep) | `node scripts/hiring-autopilot.mjs list-blobs` (excludes `hire_auto_config`) |
| Pipeline overview — START EVERY RUN HERE | `node scripts/hiring-autopilot.mjs roster` — one compact line per candidate (scalar fields only, no history). Small enough to read whole: no oversized tool results, nothing to parse. Then `get-blob` only the candidates you act on. `list-blobs` is a last resort. |
| One blob | `node scripts/hiring-autopilot.mjs get-blob hire_auto_<id>` |
| Write a blob (read-modify-write) | `… put-blob hire_auto_<id> <file>` ← full data JSON |
| Query a table | `… select <table> '<pgrst-query>'` — e.g. `select job_applications 'status=eq.new'` (auto-paginates past 1000) |
| Insert rows | `… insert <table> <file>` ← object/array JSON |
| Update rows | `… patch <table> '<pgrst-query>' <file>` ← patch JSON — e.g. `patch job_applications 'id=eq.123' patch.json` |
| Stage-2 invite | `… invite <applicationId> <file>` ← `{name,phone,email,role}` → `{assessmentId, link}` (creates the `sales_assessments` row exactly like the app: token + sha256 hash + position). Then send the link with `sms`. |
| Any text | `… sms <file>` ← `{to, body, entry_key?}` (wraps `send-sms` with the fixed `Hiring autopilot`/`ADMIN`/`hiring_autopilot` envelope) |
| Inspect big JSON | `… json <file\|entry_key> [dot.path] [--keys] [--pick=f1,f2]` — works on a blob key or a saved file (e.g. an oversized tool result the harness dumped to `tool-results/*.txt`). `--keys` = shape summary; `--pick` = one compact line per array item, and fields may be nested dot-paths — a whole list-blobs result reads in ONE call: `json <file> --pick=entry_key,data.name,data.stage,data.role`. An `N-M` path segment slices an array inclusively (`json <file> 14-16`). One plain invocation per Bash call — never a `for`-loop, never `$F`/`$i` variables (those halt the run on a prompt). |

For payload commands (`←`), write the JSON to a scratchpad file with the Write
tool, then pass that path as the trailing `<file>` argument
(`node scripts/hiring-autopilot.mjs sms /path/to/sms.json`). **Never inline
JSON into the command — no heredocs (`sms <<'EOF' …`), no quoted JSON args.**
A `{"` anywhere in the command text trips Claude Code's injection detector
("expansion obfuscation"), which prompts for approval even though the command
prefix is allowlisted — and an unattended run halts there until a human
answers. Stdin redirect (`< file.json`) also works, but the file argument is
the standard. Run from the repo root with the relative path exactly as shown.

**Never delete scratchpad files — no `rm`, no cleanup pass at the end of a
run.** Deletes are not on the allowlist, so any `rm` halts the unattended run
on a permission prompt (this has happened). Leftover payload files are
harmless; reuse fixed names (`sms.json`, `patch.json`, `blob.json`) and
overwrite them with the Write tool instead of accumulating uniquely-named
files.

**Never parse JSON with an inline interpreter — no `python3 -c`, no
`node -e`.** Multi-line quoted scripts trip Claude Code's injection detector
regardless of the allowlist, halting the unattended run on a permission
prompt (this has happened too). When a blob is too big to read whole — or the
harness saved an oversized tool result to a `tool-results/*.txt` file — use
the `json` command above: `--keys` first to see the shape, then a `dot.path`
or `--pick=…` to pull only what you need.

**Never wrap the helper in shell constructs — no `for`/`while` loops, no
`$VAR`, no `$(…)`, no backticks, no redirects.** Any of those breaks the
allowlist prefix match or trips the injection detector, halting the run on a
permission prompt (this has happened). Each Bash call is one plain
`node scripts/hiring-autopilot.mjs …` invocation. To read several array
items, use an `N-M` slice path (`json <file> 14-16`) or repeat plain calls —
repetition is fine; cleverness prompts.

A guard hook now enforces all of the above: any command that touches
`hiring-autopilot.mjs` and contains `$`, backticks, a `for`/`while` loop,
`rm`, or a newline is auto-denied with a corrective message. If a command of
yours is denied, do not retry variations — re-read the denial reason and issue
plain single-line calls.

If the env file is missing or sign-in fails, the helper exits non-zero without
leaking creds — STOP, do nothing else, report the failure (to Ari's phone if you
can, else into the run log). The helper never prints the password or the token.

- **Dry-run still applies in the skill, not the helper:** rule 2 redirects
  candidate-bound texts to `config.ariPhone` — you decide the `to`, the helper
  just sends what you give it.
- **Calendar:** the Google Calendar connector. Everything books on the work
  calendar (Ari's primary) — the van manager's copy of a field booking is the
  SMS notification, not a calendar of his own (Ari, 2026-07-14).
- **State:** `entries` table blobs, key `hire_auto_<applicationId>` (shape below).
  Read-modify-write: always re-fetch a blob (`get-blob`) right before writing it.

## Run order (every run)

1. **Config + pause check** (rule 1).
2. **Reply sweep:** for every active blob with `inbound[]` entries where
   `processed: false` — handle each (see Replies below), mark `processed: true`.
   Closed-out blobs (`unresponsive`) are part of this sweep too — the
   webhook logs their replies like anyone else's (fixed 2026-09-03; before
   that it dropped them, so the second-chance rule below could never fire) and
   stays silent, so YOUR reply is the only one they get. Also check each such
   blob's `sales_assessments` row: a status of `completed` after the close-out
   is a second chance too, with no reply needed.
3. **New applicants:** `job_applications` where `status = 'new'` and no blob
   exists → first apply the `config.rolesHandled` gate (skip excluded-role
   applicants entirely — no blob, no status change, count them for the report)
   → screen per `references/decision-rubric.md` → create blob, act.
   **Dup-mint guard (2026-07-17, Raishawn got two invite texts):** before any
   `invite`, select `sales_assessments` for this `application_id` — if a row
   already exists, a previous run got there (maybe dying before its blob
   write); reuse/renew that row's invite, never mint a second.
   (invite = `hiring-autopilot.mjs invite <appId>` — it mints the
   `sales_assessments` row exactly like the app (token + sha256 hash + position)
   and returns the link; then `sms` the link with the template; or reject; or
   judgment).
   Role comes from `answers.__role` (`"canvasser"` = Field Marketer, absent =
   closer); store it on the blob, score stage 1 with the matching bank
   (`scoreApplication` picks it from the answers automatically), and create
   field invites with `position: "Field Marketer"` so stage 2 serves the
   field question bank.
4. **Finished assessments:** blobs in `stage2_invited` whose assessment row is
   `status = 'completed'` → decide per rubric → offer slots, or **queue** the
   rejection (rejections never send the run they're decided — see Rejection
   queue below). **Closers clear the 85 floor first** (Ari, 2026-09-28): a
   closer whose full-test score rounds to less than 85 is not offered slots
   — queue the rejection. The rubric's stage-2 rails are the rule. Write
   `manager_decision` — EXACTLY one of the app's five values, never another
   word: `strong_yes` (Book on a Strong Sales Potential band), `yes` (any
   other Book), `maybe` (a judgment call you did not resolve this run), `no`
   (any reject, queued or sent), `strong_no` (Ari's word only). Anything else
   — `book`, `advance`, `reject` — used to read as "no decision yet" on the
   Hiring tab, blanking the reasoning on 10 candidates the autopilot had
   already booked (2026-09-03 audit). Write `override_reason` (= your
   one-line reasoning) onto the `sales_assessments` row too, and set
   `job_applications.status` so the Hiring tab always mirrors your calls:
   `'interview'` when you offer slots, `'rejected'` only when a rejection
   actually sends (step 5). A QUEUED rejection leaves the status alone —
   the card stays on Ari's board as a veto card until the text goes out
   (one exception, a floor-blocked reopen or rebook — Slots & calendar).
5. **Time-based work:** nudges due (per `config.chasePace` — default days 2
   and 5 after the last stage-advancing text), unresponsive close-outs (the
   pace's close-out day, default 7) — **every close-out and every sent
   rejection ALSO patches `job_applications.status` to `'rejected'`** (Ari,
   2026-07-22: a close IS the pass decision; the board settles the card
   instead of asking him to tap Pass), delete calendar
   holds unclaimed for >48h (rule 6's hold exception; log `holds_deleted` on
   the blob), delete any stray `RELEASED` events older runs left behind,
   **the booked-interview reminder ladder** — midpoint check-ins, day-before
   reminders, morning-of confirmations, the unconfirmed heads-up to Ari (see
   Keeping booked interviews alive), **hold check-ins** for candidates
   parked on `waitingUntil` (see Not local yet), **queued rejections** —
   the board check on every run, then, past the veto window, send template
   7, stage → `rejected` (see Rejection queue) — and **interview
   completions**: any `booked` or
   `confirmed` booking whose slot end time has passed moves to `interviewed`
   — set `background: { "status": "pending_order" }`, put the order-reminder
   in every report until Ari marks it handled, and ask the no-show question
   in the next report (see Cancellations, reschedules, no-shows). **NEVER
   set `attendedAt` on this transition** — that field means the office
   confirmed the candidate showed, and only the office writes it (the
   Hiring board's "✓ Showed up" button; its "✕ No-show" sets `no_show`).
   The board shows those buttons exactly while stage is `interviewed` with
   no `attendedAt` — a machine-stamped `attendedAt` hides them and told
   Ari a no-show had attended (Lopez, 2026-08-12).
6. **8:30 run only:** send the morning report (format below). Other runs send
   nothing to Ari unless something needs escalation urgently (a candidate
   stuck with no valid next action).

## State machine

`applied → screened → stage2_invited → assessment_done → slots_offered →
booked → confirmed → interviewed → done` — with exits to `rejected`,
`unresponsive`, `escalated` from anywhere, plus `no_show` from
booked/confirmed/interviewed. `confirmed` means the candidate affirmed a
reminder (`booking.candidateConfirmedAt` set — never assume it).
`interviewed` means the slot's end time passed; the background-check
reminder lives there. `no_show` means Ari said they didn't show — see
Cancellations, reschedules, no-shows. `done` means Ari
recorded his post-interview decision in the app (hired/rejected — not your
job, and background-check outcomes are his alone, rule 9).

Blob shape (create with exactly these fields; extend `timeline` liberally):

```json
{ "stage": "screened", "applicationId": 123, "name": "Jane Doe", "phone": "7025550142",
  "role": "closer",
  "appliedAt": "2026-07-11", "assessmentId": null,
  "timeline": [{ "at": "ISO", "event": "screened", "detail": "verdict Interview, invited to stage 2" }],
  "outbound": [{ "at": "ISO", "kind": "stage2_invite", "body": "..." }],
  "inbound": [{ "at": "ISO", "body": "...", "processed": true, "slotPick": null }],
  "nudges": { "stage2": 0, "slots": 0 },
  "slotOffer": null, "booking": null,
  "decision": { "call": "advance", "reasoning": "one line", "at": "ISO" },
  "queuedRejection": null, "background": null,
  "closedReason": null }
```

`slotOffer`: `{ "offeredAt": "ISO", "slots": ["2026-07-14T14:00:00-07:00", ...3 items],
"holdEventIds": ["...", "..."] }`. `booking`: `{ "slotIso": "...", "eventId": "...",
"candidateConfirmedAt": null, "reminders": [], "morningOf": null }` — plus
top-level `"rebookedOnce": false`, spent by the one cancel/no-show rebook.
Old blobs carry `confirmedMorningOf`; superseded by `reminders` +
`candidateConfirmedAt` — leave it where found, stop writing it.

Fields added 2026-09-02 (audit), all optional, all read by the Hiring board:

- `flagForReport` (string | null) — a question only Ari can answer, in one
  or two sentences ending with the exact words he can say back ("say
  \"zoom sharon\" or \"in person sharon\""). While it is set the board files
  the card under **Your move** whatever the stage; clear it (null) the
  moment the question is resolved. See Parking a question on Ari.
- `reopenedOnce` (bool) — spent by the one automatic reopen after a
  close-out (Second chance after a close-out).
- `logisticsCheck` ({ askedAt, answer, resolvedAt }) — the Local check
  exchange, so it is asked once.
- `waitingUntil` (YYYY-MM-DD) — candidate is not local until this date;
  stage stays `assessment_done`, the board shows "holding until", one
  check-in text goes out on the date (Not local yet). `waitingExtended`
  (bool) marks the one allowed extension.
- `nudges` also carries `local` and `hold` counters for those two ladders.
- `contactIssue` (string) — a send the carrier rejected outright. Always
  paired with `flagForReport` so the card reaches Ari (see Errors).

Fields added 2026-09-28 (closer score floor):

- `floorWaivedAt` (ISO) — Ari personally invited this closer despite a
  full-test score under 85 (his veto of the queued rejection, by word or by
  tapping Interview on the card). Once set, the floor never applies to this
  candidate again — reopens and rebooks run as for anyone else.
- `queuedRejection.statusWas` — the application's `status` at the moment the
  rejection was queued, so a later change on the board reads as Ari's move
  (Rejection queue).

## Slots & calendar

- Everything — holds and bookings, both roles — lives on **the work calendar
  (Ari's primary)**. Bookable starts by role: **closers** use `config.slotTimes`
  (default 10:30 AM and 11:00 AM), max `config.maxPerDay` (default 2) closer
  interviews per day (count both holds and booked interviews — the day cap
  governs even when `slotTimes` lists more start times). **Field candidates**
  use `config.fieldSlotTimes` (default 2:00 PM, 5:30 PM, 6:00 PM — the van
  manager's stated availability); every listed time is bookable each weekday
  (the list IS his availability — field interviews don't count against
  `maxPerDay`, that cap is Ari's). Both roles: **weekdays only**, 30 minutes,
  ≥24 hours from now, ≤10 days out, and only when the calendar shows genuinely
  free time there.
- **Closer score floor (Ari, 2026-09-28).** A closer is sent interview
  times only with a full-test score of 85 or higher — `overall_score`
  rounded to a whole number, the number on the board's FIT ring
  (decision-rubric.md, stage-2 rails) — or on Ari's own word for that
  candidate (`floorWaivedAt` on the blob). This outranks every flow below
  that would send a closer a new set of times — a reopen, a rebook, a fresh
  offer. For a closer under 85 without `floorWaivedAt`: send no offer and no
  rebook template. FIRST patch the application's `status` to `'new'`, THEN
  queue the rejection (Rejection queue) with `statusWas: "new"` — in that
  order, so the card sits on Ari's board as a veto card with the score on
  it and his tap on Interview still reads as a change. Leave the blob's
  stage, `reopenedOnce` and `rebookedOnce` as they are. If the candidate is
  waiting on an answer, send the "Floor hold" line this run; the real
  answer follows — Ari's invitation, or template 7 once the veto window
  closes. The floor never cancels an interview that is already booked.
  Field candidates have no floor.
- **Local check first (2026-09-02 audit).** Before the first slot offer,
  look at stage 1: `q_local` / `q_local_f` = `moving`, a blank city, or free
  text that mentions relocating / moving here / living out of state → do NOT
  offer slots yet. Send the "Local check" template once (`logisticsCheck.askedAt`),
  stage stays `assessment_done`. Read the reply like a human: here now, or a
  date inside the 10-day slot window → offer slots as normal (on or after
  that date); a later date → Not local yet (below). Name every text in this
  ladder so rule 8 can see it: the first ask is outbound kind `local_check`,
  silence gets `local_nudge1` / `local_nudge2` on the chase pace's nudge days
  (same wording — the "Local check nudge" template — counted in
  `nudges.local`), and the close-out day sends template 8 with stage →
  `unresponsive`, `closedReason: "unresponsive_local_check"`. Four of the
  seven candidates parked on Ari in August were relocation cases the
  application had already flagged.
- Offer = 3 slots on **different days** (prefer the earliest days available).
  Create a hold event per offered slot: title `HOLD — interview offer: {name}`,
  30 min. Text the offer (template 4) listing them as 1/2/3 with weekday,
  month/day, and time.
- Booking (candidate picked N): delete-the-other-way — convert slot N's hold
  to `Interview — {name} (roofing sales)` — for field candidates
  `Interview — {name} (field marketing)` — description = phone + link to the
  Hiring tab + your one-line reasoning; delete the other two holds (rule 6's
  hold exception — Ari, 2026-07-17: the old rename-to-`RELEASED` convention
  cluttered his calendar; log `holds_deleted` in the blob timeline instead).
  Send confirmation (template 5), set stage `booked`.
- **Who interviews:** closers meet Ari; field candidates meet the van manager
  (`config.vmInterviewer.name`) — the confirmation's "Ask for …" uses the
  right name. His copy of the schedule is the booking text + morning list,
  not a calendar.
- **VM booking notification:** the moment a FIELD candidate's booking lands,
  text `config.vmInterviewer.phone` the "VM booking notification" template —
  candidate's name, the slot, and the report link
  `https://app.nearmeroofingcompany.com/hiring/{applicationId}` (opens that
  candidate's report in the app). Log it on the blob's `outbound` as kind
  `vm_booking_notify` (idempotency rule 8 applies; it doesn't count against
  the candidate's one-outbound-per-run). On interview mornings, also text
  `config.vmInterviewer.phone` the day's field list (template in
  templates.md). Skip both silently while `vmInterviewer.phone` is blank,
  and note the gap in the report so Ari remembers to supply it. Dry-run
  redirects VM texts to Ari like any other.
- If the picked slot was taken between offer and reply (rare — holds prevent
  it): apologize + fresh offer (template 4 with the apology opener).

## Keeping booked interviews alive (Ari, 2026-07-21 — added after a no-show)

A booking is not an outcome. Between "You're set" and the handshake the
candidate hears from us on a ladder, and any affirmative reply upgrades
`booked → confirmed`. Track every rung on the blob:
`booking.reminders: [{ "kind": "...", "at": "ISO", "messageId": "..." }]` —
idempotency reads this list, not vibes. All rungs respect the texting window
(rule 3) and one-outbound-per-run; a rung due but out-of-window defers like
any text.

- **Midpoint check-in** — only when the booking→interview gap is ≥5 days:
  due from 12:00 on the gap's middle day (round toward the interview),
  template "Midpoint check-in". Skip entirely once `confirmed`.
- **Day-before reminder** — due from 13:00 the day before; EVERY later
  in-window run that finds it unsent sends it (a slept-through afternoon
  must not mean silence — evening beats nothing). Skip only when the booking
  itself was made <26h before the slot (the confirmation just covered it).
  Unconfirmed candidates get the YES-ask variant; `confirmed` ones the plain
  reminder, no ask.
- **Morning-of** — due from **8:30** on interview day (an explicit exception
  to the 9:00 texting floor: a same-morning reminder for a 10:30 interview is
  not a night text — the 8:45 run sends it with room to spare), ONLY while
  **≥30 min** remain before the slot start. Unconfirmed candidates get the
  YES-ask variant. If a run finds <30 min left (or the start passed) with
  morning-of unsent: do NOT text the candidate — set `booking.morningOf:
  "missed"` and text Ari the internal "morning-of missed" escalation
  immediately, out-of-cycle (he may want to call). (2026-07-21: the Mac
  slept 9:00–10:35, Kyle's morning-of never sent, Ari found out by sitting
  there. 2026-09-02 audit: the cloud run lands 9:46–9:51, which the old
  45-min floor turned into ten "missed" escalations for 10:30 slots — every
  one a text asking Ari to go call the candidate himself.)
- **Unconfirmed heads-up (internal)** — at the last run ≥30 min before the
  slot (for a 10:30 that is the 9:45 run; for a 5:30 PM field slot the 4:45),
  if `booking.candidateConfirmedAt` is still unset, text Ari the
  "Unconfirmed heads-up" template — and the van manager too for a field
  interview. Once per booking: record it in `booking.reminders` as kind
  `unconfirmed_alert`. It does not count against the candidate's
  one-outbound-per-run (it is internal). Why: of 29 bookings with a known
  outcome, candidates who never replied YES no-showed 8 times in 10;
  confirmed candidates showed 15 of 19. Nobody was warned in time to call.
- **Confirmations** — any inbound affirmative while `booked` ("YES", "I'll
  be there", a courtesy "see you tomorrow"): set
  `booking.candidateConfirmedAt`, stage → `confirmed`, log. If the webhook
  already answered or closed the thread, send nothing; otherwise send the
  "Confirm ack" template. A confirmed candidate is never re-asked — later
  rungs drop the YES-ask but still send (people forget; the reminder is the
  point, the ask is the sensor).

## Cancellations, reschedules, no-shows (Ari, 2026-07-21)

**Candidate cancels or asks to move** — any inbound with clear
can't-make-it / move-it intent while `booked`/`confirmed` (read it like a
human; the webhook only tags kinds):

1. Slot is today or tomorrow → escalate NOW, out-of-cycle: text Ari the
   internal "cancellation" line — and for a field candidate, the "VM cancel
   notification" to `vmInterviewer.phone` too. Nobody waits on a dead slot.
2. Delete the interview event (rule 6, exception 2), log `booking_cancelled`
   with the candidate's own words in the timeline, clear `booking`.
3. Reply by intent. Reschedule-flavored → "Cancel ack + rebook offer", and
   on a yes, ONE fresh 3-slot offer: set `rebookedOnce: true`, stage →
   `slots_offered` (normal slot rules; the nudge cycle restarts, once).
   Withdrawal-flavored ("found something else", "not interested") →
   "Withdrawal close" template, stage → `rejected`,
   `closedReason: "withdrew"`, no rejection template on top, report it.
4. A cancellation when `rebookedOnce` is already true → warm close
   ("Withdrawal close" voice), `closedReason: "cancelled_x2"`, report. Two
   bookings, two cancels — done.

**No-shows.** The pipeline can't see the office door, so slot-end still
moves the blob to `interviewed` (run order step 5) — with `attendedAt`
UNSET, so the Hiring board keeps asking "did they show?" — and the next
report must ask too: `{name} interviewed {Tue 10:30} — no-show? say
"no-show {name}"`. Ari answers on the board (✓/✕ buttons) or by saying it.
When Ari says no-show (any session):

- stage → `no_show`, set `noShowAt`, clear `background`, log.
- If `rebookedOnce` is false, the thread isn't hostile, **and the no-show
  was marked within 72 hours of the slot**: send the "No-show rebook"
  template (ONE ever — idempotency kind `no_show_rebook`) at the next allowed
  moment. Marked later than that, close the file instead — stage `no_show`,
  `closedReason: "no_show"`, NO text, one report line. (2026-09-03 audit:
  five field no-shows were marked 2 to 13 days late and all five got "we
  missed you" bursts; one had already taken another job.) A positive reply spends the one rebook
  (`rebookedOnce: true`, fresh 3-slot offer). Silence past the chase pace's
  first nudge day → close, `closedReason: "no_show"`, template 8 voice.
- A no-show on a rebooked slot → close immediately, no text, report.
- No-show events STAY on the calendar; only candidate-cancelled events are
  deleted.

**Human-owns-thread guard.** Before any automated candidate text, check
`sms_messages` for a manual admin text (metadata kind `hiring_manual`) to
this number newer than the autopilot's last outbound. If one exists, a
human took the wheel: hold ALL automated texts to this candidate until the
candidate replies or 12h pass, then resume — reading the manual exchange
first for context and never contradicting it. (2026-07-21: Ari personally
texted the no-show at 10:33; an autopilot rebook minutes later would have
been two voices in one thread.)

## Second chance after a close-out (2026-09-02 audit)

The close-out text is the most effective nudge we send: two candidates
replied within an hour of it (hospital, a week of salmonella) — and then sat
two weeks while a "reopen?" text to Ari went unanswered. Do not park this on
him. A blob in `unresponsive` is reopened once, automatically, when either
happens within **7 days** of the close-out: the candidate replies with intent
to continue (an apology plus "still interested", "can I still do it", a
reason for the silence, a slot pick), OR their `sales_assessments` row turns
`completed` — someone finished the 50 questions six minutes after his
close-out text, and nobody ever told him (2026-09-03 audit). Then:

- set `reopenedOnce: true`, log `reopened` with their words;
- stage back to where they were: `stage2_invited` (the same assessment link
  if not expired, else renew/re-mint via `invite` — dup-mint guard applies)
  or `slots_offered` (a fresh 3-slot offer this run, normal rules);
- patch `job_applications.status` back (`'new'` for an assessment reopen,
  `'interview'` for a slots reopen) so the board un-settles the card;
- reply in ONE text (hard rule 4): an assessment reopen sends the "Reopen
  ack"; a slots reopen sends template 4 with its reopen opener — that single
  text is both the ack and the offer; a finished-assessment reopen sends
  nothing yet and simply decides per the rubric this run (the slot offer or
  the queued rejection is the reply);
- report it, without their reason: "Reopened: {name} — back in the
  assessment | picking a time | finished the assessment after the close-out".

A reply that only says the link expired or asks for the link again gets the
"Fresh link" template this run at ANY time, even past 7 days: renew the
existing row with `invite` (dup-mint guard applies). That is not a reopen and
does not spend `reopenedOnce`.

A withdrawal or a bare courtesy ("thanks anyway") is not a reopen — warm
close only. If `reopenedOnce` is already true, or the reply is later than 7
days, answer warmly once ("Door's open — text here if timing changes") and
leave the file closed. Never reopen a `rejected` blob this way — that was a
decision, not a lapse.

## Not local yet, and video-interview requests (2026-09-02 audit)

Interviews are **in person at the Redmond office** unless Ari says
otherwise for a named candidate. That policy is yours to state; only the
exception is his. When a candidate asks for a video or phone interview, or
answers the Local check with a date past the slot window:

1. Reply this run with the "In-person only" template (video request) or the
   "Hold ack" template (a date). Never leave the request unanswered.
2. If they gave a date (or a rough one — "end of September" = the last day
   of that month), set `waitingUntil` and keep stage `assessment_done`.
   Delete any holds for expired offers. The board shows "holding until".
3. On `waitingUntil` (first in-window run that day or later): send the "Hold
   check-in" template once — outbound kind `hold_checkin`, set
   `logisticsCheck.checkinAt`. Silence: re-send the same template on the chase
   pace's nudge days as kinds `hold_nudge1` / `hold_nudge2` (counted in
   `nudges.hold`), then template 8 on the close-out day with stage →
   `unresponsive`, `closedReason: "never_arrived"`. A reply with a new date
   extends `waitingUntil` once (`waitingExtended: true`); a second extension
   closes warmly instead. A candidate who answers the in-person line without
   naming any date is on the same ladder — set `logisticsCheck.askedAt` and
   let it run.
4. **A video/phone request** — and only that — parks on Ari once (below) so
   he can override with "zoom {name}": his say-so books a normal slot with
   `booking.remote: true`, the calendar title "Interview (video) — {name}",
   the confirmation's address line replaced by "by video — you'll get the
   link by text before the call", and a "Send {name} the video link" line in
   every report until the slot passes. **A date-hold is yours** — no
   `flagForReport`, no escalation text; it rides the report's Holding line.
5. **A video ask from someone who is already `booked` or `confirmed` is NOT
   a cancellation** (it outranks the cancellation flow): keep the event, keep
   the slot, reply with the "In-person only — booked" variant, park it once.
   Sent on interview day that reply also serves as the morning-of rung — log
   it in `booking.reminders` as kind `morning_of` so nothing doubles.

## Parking a question on Ari (2026-09-02 audit)

Ari has not texted the pipeline since April; SMS and push escalations are a
one-way channel. Seven candidates sat one to three weeks in August on
questions he never saw. The durable channel is the **Hiring board**: a blob
with `flagForReport` set files under **Your move** with the note on the
card, whatever its stage.

- When only Ari can decide: write `flagForReport` (one or two sentences,
  ending with the exact words he can say back), send the escalation text
  **once**, and carry a one-line "Parked on you" entry in every morning
  report. Do not re-send the SMS on later runs for the same question.
- Clear `flagForReport` (null) the moment it is resolved — by Ari's word,
  by the candidate's own next move, or by a close-out — so the card leaves
  Your move. A stale note is a lie on the board.
- Ari may answer without texting Claude at all: a manual text to the
  candidate from the board (the human-owns-thread guard applies), or a tap on
  Interview / Hired / Pass. Read those as his answer on the next run and
  clear the flag.

## Rejection queue — the 24-hour veto window

A rejection you decide today is real tomorrow. When the rubric says reject:
set `queuedRejection: { "decidedAt": "ISO", "sendAfter": "ISO + config.vetoHours
(default 24h)", "vetoed": false, "statusWas": "new" }`, log the decision, and send nothing — even
at `vetoHours: 0`, the send waits for the next run. The first run past
`sendAfter` (inside the texting window) sends template 7 and closes the blob.
Every morning report lists the queue — that's Ari's veto moment. If Ari vetoes
(he'll tell Claude in any session, which flips `vetoed: true` and writes his
instruction to `timeline`), treat the candidate as a fresh judgment call with
Ari's input as decisive context. Dealbreaker rejections (no transportation, no
evenings) queue like everything else — Ari has occasionally hired around a
temporary car problem, and the window costs one day.

**A tap on the board is a veto too (2026-09-28).** The veto card's only
buttons are Interview / Hired / Pass, so a tap on Interview is how Ari says
no to the pass. Queue every rejection with `statusWas` (the application's
`status` right then), and on EVERY run — not only at `sendAfter` — re-read
the application of each blob with a pending queued rejection: a status that
has changed to `interview` or `hired` since `statusWas` means Ari moved the
card himself. Set `vetoed: true`, log it, and never send template 7 over
it. For `interview`, act on it that same run exactly as on a spoken veto
whose instruction is "interview"; `hired` needs nothing more from you.
`screeningBar` never re-judges a veto, spoken or tapped — not even on
`strict`. Ari's input is decisive.

**A closer queued by the score floor** carries the number in every report
line, plus anything else that would have stopped them anyway —
`{Name} (82 — under 85)`, `{Name} (71 — under 85; reliability 55)` — so Ari
vetoes with the whole picture in front of him. His veto there, by word or by
tap, IS the invitation: set `floorWaivedAt`, offer slots (that run for a
tap, the next run for a spoken veto), rewrite the assessment row to
`manager_decision: "yes"` with `override_reason` "Ari's veto — invited",
and report it in one line — `{Name}: your veto — times sent`. Only his own
words ("veto Dana, but hold her until I call") change what the veto means.

## Background checks (post-interview, human-decided)

The booking confirmation carries the one-line contingency notice — that's the
only time a candidate hears about it from you. After the interview happens
(`interviewed` stage), remind Ari in every report: "Order background check —
{name} — via {config.bgProvider}" until he tells Claude it's ordered
(`background.status: "ordered"`) and later cleared or flagged
(`"cleared"` / `"review"`). `review` means Ari runs the FCRA adverse-action
process himself (`references/background-check.md`); your only job then is to
keep the candidate out of any further automated messaging. Never chase the
candidate about consent forms or results — the provider and Ari own that.

## Replies

The webhook speaks ONLY when it can complete the exchange itself (2026-07-29
audit — the old catch-all acks, "Got it, X — I'll take a look and text you
back shortly" / "Good question — let me check and text you right back", fired
on YES replies, cancellations, withdrawals, even iMessage tapbacks, and
promised follow-ups that sometimes never came; they're gone). It answers
address / time / who / duration / what-to-bring from booking + config, sends
the template-9 holding line for pay-shaped questions, acks slot picks, closes
courtesy texts warmly once, and replies "Locked in — see you {slot}" to an
affirmative while booked. Everything else — cancels, withdrawals, statements,
questions it can't answer — gets NO instant reply: **your reply is the first
one the candidate gets, so send it this run and open by addressing what they
actually said**, never with a template they didn't ask for. Each inbound
entry carries `kind` (`slotPick|courtesy|question|statement|confirm`) and
`answered` — coordinate with it:

- `answered: true` → the candidate already got the factual answer (or the
  pay holding line — still escalate pay per rule 5, just don't re-text).
  Mark processed; send nothing more unless the pipeline owes a next step.
- `kind: "courtesy"` → mark processed, no text. The thread is closed; another
  message would un-close it. Reactions/tapbacks ("Liked "…"") also arrive as
  body-less courtesy — never reply to one.
- `kind: "question", answered: false` → the webhook stayed silent; yours is
  the FIRST response. Answer conversationally, this run ("Yes — that's the
  spot…"), never by re-sending a full template the candidate didn't ask for.
  Then the factual-answer rules below apply.
- `kind: "statement"` → the webhook stayed silent; yours is the first reply.
  If it asks for something or changes plans (availability shift, apology,
  rebook plea), reply like a human or run the matching flow this run. A
  statement pressing for a hiring decision, or anything only Ari can answer →
  escalate out-of-cycle NOW (2026-07-28: a candidate's accept-by-today text
  sat while Ari found it himself). A pure FYI ("I'll finish the assessment
  around 11am today", "just left the interview") still gets one short human
  line this run — "Sounds good — I'll keep an eye out for it", never a
  template, never silence (2026-08-12: JC's heads-up earned two hours of
  nothing). A candidate who tells you their plan hears back from a person.
  Only skip it when this exact exchange was already closed warmly.
- `slotPick` present (webhook parsed 1/2/3) → book as above.
- `kind: "confirm"` (affirmative) while `booked` → stage → `confirmed`,
  `candidateConfirmedAt` set (see Keeping booked interviews alive); the
  webhook already sent the locked-in ack when `answered: true` — send the
  Confirm-ack template only when `answered: false` (a guard silenced it).
  Not booked → it's a yes to whatever you last asked; act on that.
- Can't-make-it / move-it intent while `booked`/`confirmed` → the
  cancellation flow (see Cancellations, reschedules, no-shows). This beats
  every other reply rule — a cancel buried in a courtesy text is still a
  cancel.
- Free text while `slots_offered` → read it like a human: a named day/time that
  matches an offered slot = a pick; "none of these work" → one fresh offer with
  3 new slots (counts as their nudge cycle restarting once, only once);
  otherwise clarify once (template: restate the 3 options).
- Questions you may answer factually from the templates (where, how long,
  what to bring, parking, who they'll meet): answer with template 6 language,
  filled from config (`interviewAddress`, `parkingNote`, `interviewerName`).
  One factual answer per inbound message; if the same candidate immediately
  asks a second question, answer it only if it's also on this list — anything
  else escalates. When a question is HALF answerable (e.g. "where is it and
  what's the pay range?"), answer the answerable half and use the template 9
  holding line for the rest in the same text.
- Pay/legal/benefits (rule 5) → holding line from template 9, escalate.
- Anything hostile, spam, or clearly not the candidate → no reply, escalate.

## Morning report (8:30 run, one SMS to Ari)

Send to `config.ariPhone`; when live (`dryRun` false), send the identical
report to each number in `config.reportCc` too. If `rolesHandled` excluded
applicants this cycle, add a line: `Left for you: {n} {role} applicants`.

```
🤖 Hiring — {Mon Jul 14}
CLOSERS | New: {n} → {advanced a, rejected r, judgment j}   ← then the same
FIELD   | New: {n} → …                                        lines per role;
                                                              omit an empty role
{first-name}: {one-line call + reasoning}   ← one line per judgment call only
Assessments done: {n} → {booked b, rejected r}
Booked: {Name — Tue 10:30}, ...
TODAY: {Name 10:30 ✓}, {Name 11:00 ⚠unconfirmed} | none   ← ✓ = replied YES
No-show? {Name} interviewed {Mon 10:30} — say "no-show {Name}"   ← omit if none
Cancelled: {Name — was Wed 5:30, rebooking}   ← omit if none
Reject queue: {Name} — sends after {4:30 PM today} (tell Claude "veto {name}" to stop it) | none
              ← a closer under the 85 floor shows the score (and any other stopper):
                {Name} (82 — under 85) — sends after …
BG checks: order for {Name} via {provider} | awaiting results: {Name} | none
Chasing: {n} ({furthest: name/stage})
Invoices: {posted} posted · {flagged} need a job · {queued} queued   ← from the invoice-clerk
                                                                        skill when it runs in the same
                                                                        session; omit when all zeros
Parked on you: {Name — zoom or in person?}, ... | none   ← every open flagForReport, one line each
Reopened: {Name — back in the assessment}   ← never the reason; omit if none
Holding: {Name — not local until Sep 15}   ← omit if none
⚠️ {escalations, one line each} | none
```

Keep it under ~1200 characters — details live in the blobs; Ari can ask you
for any candidate's full story.

## Errors

Calendar unreachable → skip slot offers this run, retry next, report if it
persists a full day. Hold delete blocked or failed → rename the event to
`RELEASED` (update is always allowed) and move on; a later run's sweep
deletes it. Never let a stuck delete stall the run. SMS failure → retry next run; 2 consecutive failures for
one candidate → escalate. A send the carrier REJECTS outright (invalid or
international number) is never retried: set `contactIssue` AND
`flagForReport` ("Phone on file is invalid — fix it on this card, or tap
Pass") so the board files the card under Your move, log `contact_failed`,
and leave the stage where it is. Escalate it by SMS at most once, ever. If it
is still unresolved on the chase pace's close-out day counted from the failed
send, close it: stage `unresponsive`, `closedReason: "unreachable"`, patch
`job_applications.status` to 'rejected', no text (there is nowhere to send
one), one report line. (2026-09-03 audit: a Strong-interview applicant sat 29
days while his card claimed the invite was going out.) Unparseable situation → do the safe smaller action
(usually: nothing + escalate). A failed run loses nothing — state is in blobs;
the next run picks up exactly where things stand. **SMS 429/timeout: the
helper retries in the background — treat the send as PENDING, log it on the
blob with a pending marker, and verify against `sms_messages` next run.
Never re-mint or re-send on an apparent failure** (2026-07-17: a 429'd invite
retried itself AND got re-minted — Raishawn was double-texted).

Skipped scheduled runs (the Mac was asleep) are a real failure mode — Jul 17
they stalled a decision two days; Jul 21 they ate a no-show's morning-of. A
run that wakes past a due reminder sends what's still useful (day-before),
escalates what isn't (morning-of at <30 min), and the next report notes runs
were down so Ari knows to keep the Mac awake.

## References

- `references/templates.md` — every message template, numbered and named.
  Use them verbatim,
  filling {placeholders}. Consistent voice is part of the brand.
- `references/decision-rubric.md` — decision rails + worked judgment examples.
  Read it before every screening/decision phase, not from memory.
