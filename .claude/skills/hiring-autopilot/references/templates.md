# SMS Templates — v2 (Ari, 2026-07-11: shorter, human, to the point)

Use verbatim, filling `{placeholders}`. Sound like a busy hiring manager
texting from their phone — not a system. Never add employment promises, pay
figures, or reasons for rejection. Never "Ask for …" phrasing. In dry-run,
prefix `[DRY RUN → {first}] ` and send to Ari instead.

If a candidate mentions illness, injury, hospital, family or anything else
personal, **never echo it** — not to them, not to the van manager, not in the
morning report. No "feel better", no "out sick". Send the template unchanged;
an internal line says "candidate-side reason" at most. Pre-offer health
details do not belong in a hiring record (rule 7).

## 1 · Stage-2 invite (screening advanced them)

> Hi {first}, it's NearMe Roofing — good news, you're moving forward. Next
> step is a quick assessment, about 15 min on your phone: {link}

(The app's manual invite button sends the same copy — keep them identical.)

## 2 · Nudge 1 — day 2

Assessment:
> Hey {first}, your assessment's still waiting — about 15 min. We're setting
> up interviews this week: {link}

Slots:
> Hey {first} — those interview times are still open. Reply 1, 2 or 3 and
> you're in.

## 3 · Nudge 2 / final — day 5

Assessment:
> {first}, last call — we close out applications this week. Finish here: {link}

Slots:
> {first}, last call on those interview times — reply 1, 2 or 3 today.

## 4 · Slot offer (opener 1 after a lost slot, opener 2 for a reopen, else opener 3)

> {Ah — that one just got taken. Fresh options: | No problem, {first} — glad
> you reached out. Fresh options: | Hi {first}, thanks for applying! We'd
> like to invite you for an in-person interview at our Redmond location.
> Here are a few options — reply with a number and let me know what works:}
> 1) {Tue, Jul 14 — 10:30 AM}
> 2) {Wed, Jul 15 — 11:00 AM}
> 3) {Fri, Jul 17 — 10:30 AM}
> About 30 min.

## 5 · Booking confirmation

> You're set, {first} — {Tue, Jul 14, 10:30 AM} at {address}. You'll be
> meeting {interviewerName}. About 30 min, nothing to bring. (Standard
> background check comes with any offer.) Text here if anything changes.

## 6 · Factual answers (where / how long / what to bring / parking / who)

> {It's at {address}. | {parkingNote} | About 30 minutes. | Nothing to
> bring. | You'll be meeting {interviewerName}.}

## 7 · Rejection (any stage; never reasons)

> Hi {first} — thanks for giving us a shot. We went with other candidates
> for this one. Good luck out there.

## 8 · Unresponsive close-out (day 7)

> Hey {first}, haven't heard back so we're closing your application for now.
> Door's open if timing changes down the road.

## 9 · Escalation holding line (pay/legal/benefits questions)

> Good question — that one's for the interview. I'll make sure it gets covered.

## Midpoint check-in (booking→interview gap ≥5 days; skip once confirmed)

> Hey {first}, NearMe Roofing — your interview's set: {Mon, Jul 27 —
> 11:00 AM} at {address}. Still good? Reply YES and we're all set.

## Day-before reminder

Unconfirmed:
> Hey {first} — seeing you tomorrow, {Wed, Jul 22 — 11:00 AM}, at
> {address}. Reply YES to keep your spot, or tell me if anything's changed.

Confirmed:
> See you tomorrow, {first} — {11:00 AM} at {address}. Anything changes,
> text here.

## Morning-of confirmation

Confirmed:
> See you today, {first} — {10:30 AM} at {address}. You'll be meeting
> {interviewerName}.

Unconfirmed:
> See you today, {first} — {10:30 AM} at {address}. You'll be meeting
> {interviewerName}. Reply YES so I know you're set.

## Confirm ack (only when the webhook didn't already answer)

> Locked in — see you {Wed} at {11:00 AM}.

## Cancel ack + rebook offer (their one rebook)

> No problem, {first} — thanks for the heads-up. Want a different time?
> Reply YES and I'll send fresh options.

## Withdrawal close (cancelled and done, or second cancel)

> All good, {first} — thanks for letting us know. Door's open if timing
> changes down the road.

## No-show rebook (one only)

> We missed you today, {first} — life happens. Want another shot? Reply and
> I'll send new times.

## VM booking notification (internal — to config.vmInterviewer.phone the moment a field interview books)

> {VM-first-name} — interview set: {Jordan Torres}, {Tue, Jul 14 — 2:00 PM}.
> Report: {https://app.nearmeroofingcompany.com/hiring/{applicationId}}

## VM cancel notification (internal — the moment a field interview cancels)

> {VM-first-name} — heads up: {Derek Boyd}'s {Wed, Jul 22 — 5:30 PM}
> interview just cancelled. Calendar's updated.{ Offering him new times. |}

## VM morning list (internal — to config.vmInterviewer.phone on field-interview days)

> Morning {VM-first-name} — {n} interview{s} today: {2:00 — Jordan T},
> {5:30 — Casey M}. Reports are on the Hiring tab.

## Internal escalations (to Ari's phone, out-of-cycle)

Cancellation with a slot today/tomorrow:
> ⚠ Hiring: {name} cancelled {today's 10:30 AM} interview. Calendar
> cleared.{ Offering new times. |}

Morning-of missed (run woke <30 min before the slot, or after it):
> ⚠ Hiring: {name}'s {10:30 AM} interview — morning-of reminder never sent
> (runs were down). {Confirmed ✓|Never confirmed} — consider a call:
> {phone}.

## Unconfirmed heads-up (internal — to Ari, and to config.vmInterviewer.phone for a field interview; the last run ≥30 min before the slot)

> ⚠ Hiring: {name}'s {10:30 AM} interview — never confirmed (no reply to the
> booking or either reminder). Unconfirmed candidates have no-showed 8 of 11
> times so far. Worth a call: {phone}.

## Reopen ack (a closed-out candidate came back within 7 days — their one reopen)

Assessment still waiting:
> No problem, {first} — thanks for reaching out. Your assessment link still
> works: {link}

They finished the assessment after our close-out text:
> Got it, {first} — your assessment came through right after my last text.
> Ignore that one; I'll be back to you with next steps.

(Picking a time: no separate ack — send template 4 with its reopen opener.
One text, hard rule 4.)

## Local check (before any slot offer when stage 1 said "just moving here", the city is blank, or the free text mentions relocating)

> Hi {first}, it's NearMe Roofing — quick one before I send interview times:
> interviews are in person at our Redmond office. Are you in the area now,
> or when will you be?

## In-person only (a request for a video / phone interview)

Not booked yet:
> Interviews here are in person at our Redmond office — that part's firm.
> If you'll be in the area, tell me roughly when and I'll line up times
> for then.

Already booked (their slot stays theirs):
> Interviews here are in person at our Redmond office — that part's firm.
> Your {Tue, Aug 24 — 11:00 AM} spot at {address} is still yours. If you
> can't make it in person, tell me and I'll find another day.

## Hold ack (they named a date past the slot window)

> Sounds good, {first} — I'll check back around {Sep 15}. If it changes,
> text here anytime.

## Local check nudge (chase-pace nudge days, same question again)

> Hey {first} — still need a quick answer before I send interview times:
> are you in the Redmond area now, or when will you be?

## Fresh link (their assessment link expired, or they asked for it again — any time)

> Hi {first}, it's NearMe Roofing — fresh assessment link for you (the old
> one expired): {link}

## Floor hold (a closer under the 85 floor is asking for interview times — the real answer follows: Ari's invitation, or template 7 once the veto window closes; outbound kind `floor_hold`, once)

> Thanks for reaching out, {first} — let me check on that and get back to
> you.

## Hold check-in (once, on `waitingUntil`)

> Hey {first}, NearMe Roofing — checking in like I said. In the area yet?
> Reply and I'll send interview times.
