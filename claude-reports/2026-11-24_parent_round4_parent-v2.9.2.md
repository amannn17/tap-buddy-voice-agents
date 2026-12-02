# Parent round 4 campaign report (24 Nov 2026)

**Source:** VocalLabs export of the 24 Nov 7 PM parent campaign (kept in `raw-exports/`, not committed)
**Agent:** Parent Bot v2 (VocalLabs agent version v1.30)
**Prompt:** `parent-v2.9.2` ([`prompts/parent/parent-v2.9.2.md`](../prompts/parent/parent-v2.9.2.md))
**Contacts:** 200 parents (200 attempts; no retry yet)
**Timing:** 137 calls at 7:04 to 7:59 PM, concurrency about 3, as planned. The other 63 went out at 9:35 to 9:43 PM at roughly concurrency 20, an hour past the 8:30 PM cutoff. Cause not yet known.
**Pre-launch checks:** agent and prompt version confirmed ☑ (after the round) · variables heard correctly on a test call ☐ · post-call fields present in a test export ☑ (partly; see below) · internal test calls run ☐

Counts come from the post-call fields, checked against the call summaries. Counts read from summaries only are marked "about". Row numbers (#n) are 0-based positions in the export.

## Hypotheses going in

From the v2.9 change table. v2.9.2 kept all three changes and moved "automated call, being recorded" one step later, to a bridge line after the awareness question.

| Change | Measure it should move | From (round 3) | Goal |
| --- | --- | --- | --- |
| School and purpose first; "automated" said later | Ended at 11 to 20 s, of answered | 24% | track; within 10 s under 10% |
| Main block cut from about 45 s to about 20 to 30 s | Loss between the awareness question and the teach-back | 17 of 62 (27%) | about 15% |
| Teach-back asks the parent's own action | Accurate teach-back, of contacts | 0 of 45 (old definition) | 5% |

## Results

| Measure | Last round (R3) | This round (R4) | Goal | Met? |
| --- | --- | --- | --- | --- |
| Answer rate (first attempt / with retries) | 49.5% / 62% | 64% (128 of 200) / retry not run | 75% | Missed (retry pending) |
| Ended within 10 s, of answered | 9.7% | 4.7% (6 of 128; 1 voicemail) | under 10% | Met |
| Ended at 11 to 20 s, of answered | 24% | 6.3% (8 of 128) | track | |
| Core message heard | 22.5% | 35% (70 of 200) | 40% | Missed |
| Accurate teach-back | 0% (old definition) | 14.5% (29 of 200; 29 of 68 asked) | 5% | Met |
| Agreed to act | 14% | 22% (44 of 200), plus 13 unclear | | |
| Technical breaks | not measured | 3% (4 of 128: 2 no-user-response, 1 media timeout, 1 websocket) | under 10% | Met |
| Credits (per answered call / per core message) | 2.7 / 7 | 3.1 / 5.6 (393 in all; 8.9 per agreement) | | |

## Funnel

| Stage | Count | Lost here | Main reasons |
| --- | --- | --- | --- |
| Dialled | 200 | | |
| Answered | 128 | 72 | 29 busy, 43 no answer. No retry yet |
| Opening said (Last Step 1 or more) | 96 | 32 | 25 labelled greeting only and 7 with no step: silent pickups, voicemail and early hang-ups |
| Identity confirmed (Step 2 started) | 86 | 10 | Not the parent, wrong number, unclear |
| Heard the core message (main block or SHORT VERSION) | 70 | 16 | About 7 never answered the awareness question (calls ended at 25 to 66 s); about 6 said "no" and dropped at 47 to 75 s |
| Reached the teach-back | 68 | 2 | SHORT VERSION or teach-back skipped |
| Reached the commitment (Step 5) | 58 | 12 | Hung up after the teach-back reply |
| Agreed | 44 | 14 | 13 unclear, 2 no |

Between 83% and 88% of real people stayed through the opening (from the summaries; the range depends on whether 7 silent pickups count as real people). Round 3: 69%.

### Call length (answered calls)

| | Calls | Median | Mean |
| --- | --- | --- | --- |
| All answered | 128 | 85 s | 76 s |
| Reached the commitment | 58 | 97.5 s | 111 s |
| Ended before the commitment | 63 | 45 s | 51 s |

By length: 25 calls up to 30 s, 21 at 31 to 60 s, 27 at 61 to 90 s, 39 at 91 to 120 s, 14 at 121 to 180 s, 2 longer. About 196 billed minutes in all. Calls are slightly longer per answered call than in round 3 because more parents stayed to the end.

## Hypotheses: confirmed or rejected?

| Change | Result | Verdict |
| --- | --- | --- |
| School and purpose first | 11 to 20 s loss fell from 24% to 6.3%; within 10 s from 9.7% to 4.7%; staying through the opening rose from 69% to 83 to 88% | Confirmed, with the caveat that the list and date also changed |
| Shorter main block | 70 of 86 (81%) went from Step 2 to the core message. Most loss now sits around the awareness question, not inside the routine | Mostly confirmed; a little below the 85% expected |
| Teach-back on the parent's action | 29 of 68 accurate (43%); 14.5% of contacts against a 5% goal | Confirmed. Most "wrong" answers were "ठीक है" or "ok", not a wrong action |

## Findings

1. **Early hang-ups halved.** The opening with the school first held people. Combined with the shorter main block, calls reaching the commitment rose from 29% to 45% of answered, and cost per agreement fell from 12 to 8.9 credits.
2. **The main loss has moved to the awareness question.** 7 parents never answered it and the call ended 25 to 66 s in. The script says to continue after 3 s of silence, so some of these may be the agent waiting rather than parents leaving. Listen to #18, #52, #108, #113, #118, #125 and #178 before changing the script.
3. **The teach-back question isn't heard as a question.** 28 of 68 answers were scored wrong, mostly "ठीक है", "ok ma'am" or "देखेंगे". 44 parents still agreed at the commitment step, so the message lands; the wording needs work.
4. **The agent broke rules the script already has.**
   - It explained the whole programme to an older brother, who was then scored as an accurate teach-back (#72). #59 and #74 handled other adults correctly, though #59 took 150 s.
   - A child said he was the student himself, and the call was handled as a wrong number instead of asking for an adult (#172).
   - A child's hold ran 87 s against the 30 s limit (#62).
   - The teach-back may have been skipped in one call (#163); check whether it was the SHORT VERSION.
5. **VocalLabs' idle check still interrupts.** "Are you still on the call?" fired where the script says to continue: at teach-back silence (#17) and at the awareness question (#178).
6. **Trust questions came up.** One parent worried about fake accounts (#183) and one said the video hadn't arrived (#110).
7. **Timing side note.** The 9:35 PM batch did better (71% answered, 53% of answered reached the end, against 61% and 41% earlier). It is confounded and outside agreed hours, so it isn't a reason to call later.

## Data and configuration issues

- **Calls outside the agreed window:** 63 calls at 9:35 to 9:43 PM at about concurrency 20.
- **No retry yet:** all 200 numbers were dialled once; 72 are eligible.
- **Upload list fixes not applied:**
  - Two placeholder words in the name column and several misspelled names went out unchanged.
  - One real parent was lost when the agent treated a spelling mismatch in the child's name as a wrong number (#55).
  - Three names flagged as possibly parents' names were children's; one flagged row was a wrong number.
- **Post-call fields:**
  - Old and new fields ran side by side (`Last Step reached` vs `Last Step Reached`, `Teach Back Result` vs `Teach-back Result`).
  - The built-in `success_metric` was False on every row.
  - `Callback Required` was still active; `Unhandled Topics` was empty on every row.
  - `wrong_frame` never appeared, even where it applied (#148), so the option is probably missing from the field.
  - End Reason and Identity Confirmed were not in the export.
- **Mislabelled voicemail:** #137 was a real conversation tagged as voicemail.
- **Opt-out:** #192 asked not to be called again and was told so. Remove this number from every future list.

## Decisions for the next round

Proposed; nothing below is built yet.

1. Retry the 72 unanswered numbers in the 7:00 to 8:30 PM window and report the retry separately.
2. Listen to the 7 awareness-question calls, then build `parent-v2.9.3`:
   - Remove the "pause after each line" rule, which conflicts with the one-turn main block.
   - Require Devanagari only.
   - Handle a parent who confirms and asks who is calling in one breath.
   - Reword the teach-back so "ठीक है" isn't an easy answer.
   - Firm up the awareness silence rule: continue after 3 s, never ask whether they're still there.
3. Turn off the VocalLabs idle check or raise it above 10 s.
4. Fix the upload list before the next round.
5. Replace the post-call fields with the new set only, adding `wrong_frame`, End Reason and Identity Confirmed.
6. Remove the opted-out number and agree who maintains the opt-out list.
7. Find out why calls ran at 9:35 PM and lock the campaign to 7:00 to 8:30 PM.
8. Test calls for another adult, a child and a hold before going live.
9. Plan the randomised comparison of WhatsApp only against WhatsApp plus a call, measured on photo submissions.

Answer-rate goal for round 5: 75% (it was 80% for round 4).

## Who did what

- **Me:** prompt changes, test design, analysis, decisions.
- **Intern:** campaign setup, export shared in the agreed format.
- **Claude:** funnel counts and draft report from the export (checked by me).
