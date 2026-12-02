# Tap Buddy Voice Agents: Case Study

Last updated: 2 Dec 2026

## Designing for the first 20 seconds: voice AI for school parents in India


**How I took Tap Buddy's outbound calling from a broken first pilot to a measured, versioned conversation system: 1,086 call attempts across seven campaigns, seven tracked prompt versions across two agents, and a funnel that shows exactly where each listener drops off.**

| At a glance |  |
| --- | --- |
| Organisation | The Apprentice Project (TAP), Tap Buddy programme |
| My role | Led the voice agent initiative: conversation design, prompt engineering, test design, campaign analysis, vendor coordination |
| Timeline | 19 Oct to 24 Nov 2026 (four parent rounds and three valid teacher rounds so far; parent round 5 and teacher round 5 planned) |
| Agents | Parent awareness, teacher awareness |
| Stack | VocalLabs (voice platform), Claude (prompt drafting, analysis, reporting), Excel test logs, FigJam call-flow maps |
| Scale | 599 parents over four rounds and 400 teachers over three valid rounds (1,086 call attempts; a further 100 teacher calls on 1 to 2 Nov ran the parent agent by mistake and are excluded) |
| Language | Hindi in Devanagari with common English words; English fallback |


## The challenge

Tap Buddy reaches students through WhatsApp alone, and only about 20% of them send in their weekly work. The programme needed parents and teachers to understand it, and a phone call in Hindi reaches people that a WhatsApp message doesn't.

**Why voice AI.** Tap Buddy is a school-approved learning programme: each week a student gets a short video and activity on WhatsApp, then sends a photo of their work. Calling hundreds of families by hand wasn't feasible for a nonprofit team. An outbound Hindi voice agent could explain the routine in two minutes, check understanding, and log the result for every call.

**The design problem.** A voice call has no screen. The listener can't scroll back, skim, or see a button, and they decide whether to hang up in the first few seconds. Every design choice has to work by ear, in turns, for people who:

- often answer quietly, with "हाँ" or "जी", which speech recognition can miss;
- are wary of unknown numbers, OTP scams and sales calls;
- range from first-time smartphone users to English speakers;
- may hand the phone to a child or another adult mid-call.

**What round 1 showed (19 Oct, 201 calls).** The first pilot gave a clear list of failures, which became the brief for everything after it.

| Friction point | What happened | Type |
| --- | --- | --- |
| Malformed variable | The school name came through as `_name}}` and was empty on every row | Data |
| Dead air | The parent prompt paused after listing courses without asking anything | Conversation design |
| Broken flow | Step 1 skipped to Step 3 | Prompt logic |
| Wrong first impression | The opening led with "this call is recorded" | Conversation design |
| Wrong time | Both agents called at about noon on Monday 19 Oct, when teachers teach and many parents work; 11 of 16 failed teacher calls were hang-ups | Operations |
| Mispronounced names | Names stored in ALL CAPS were read out badly | Data |
| Nothing measured | `success_metric` was False on every row; 256 export rows against 201 calls placed | Analytics |

Only 14 of 68 connected parent calls (21%) and 9 of 61 connected teacher calls (15%) were clean. The goal for every round after this was the same: get more people to hear the core message, and prove whether they understood it.

## Process 1: prompt engineering with Claude

I treated the system prompt as the interface. Each version answered a specific failure in the last campaign's data, and no change was built until it had been discussed and agreed.

**How I worked with Claude.** Claude acted as a drafting and analysis partner, not an author of decisions. The loop for each round was:

1. Feed Claude the campaign export, call summaries and the live prompt.
2. Have it build the funnel and name where listeners were lost, with call IDs as evidence.
3. Agree the smallest set of changes that targets the biggest leak.
4. Draft the new version with a change table: what changed, why (with the round's number), and which measure should move.
5. Write internal test calls that exercise each change before any real parent hears it.

**Prompt architecture.** The parent prompt (`parent-v2.9`, about 28 KB including notes) is organised so the model can follow it reliably under pressure. `parent-v2.9.2`, the version that ran in round 4, keeps the same blocks in a shorter form; where it differs, the table says so.

| Block | What it does | Why it's there |
| --- | --- | --- |
| VARIABLE CHECK | Never say an empty or placeholder variable; fall back to "आपके बच्चे" | Round 1 read out `_name}}`; round 2 read out `{{student_name}}` once |
| WHEN THE CALL MAY END | A closed list of the only reasons to hang up (v2.9.2: one rule, end only where a line says to) | Internal tests showed the bot hanging up on an OTP question and an English question |
| TURN-TAKING | Backchannels ("हाँ", "जी", "हम्म") don't interrupt; every turn ends on a question | Quiet parents were being missed or talked over |
| TURN BLOCKS | Named groups of lines said as one turn | Stops the bot pausing mid-explanation and losing the listener |
| HOLDS | "एक minute" means wait up to 30 s, not end | Round 2 bot hung up when a parent said "hold" |
| Silence rules per question | 3 s at the awareness question, 5 s elsewhere, 7 s at the teach-back | One silence rule for every question ended calls that should have moved on |
| FIXED LINES | CALLBACK, TEAM, UNKNOWN, RESUME defined once, with English versions (v2.9.2: BUSY and END replace CALLBACK) | Consistent wording; a cap of three UNKNOWNs per call |
| Steps 1 to 5 | Opening, trust, routine, teach-back, commitment | The script itself |
| PARENT QUESTIONS, SITUATIONS, ALWAYS-ON RULES | Short facts and a priority order (opt-out, then safety, then identity) | Real questions from transcripts become FAQ lines |

**Keeping the prompt short.** From teacher-v2.3, the question-and-answer lines live in a separate FAQ knowledge base (22 rows) instead of the prompt. The prompt keeps only what controls the flow: the steps, the reasons a call may end, and the follow-up for "extra work" and fraud worries. That brings it from about 4.5k to 6.8k tokens down to about 3.7k to 5.6k (estimates; the count depends on the tokenizer), towards a target of under 5k, so the model follows it more reliably and is less likely to make up answers. Rules for one-off cases were left out for the same reason: a hold branch and a rule for WhatsApp call requests each covered about one call per round.

**Key design decisions**

- **Purpose before disclosure.** The first sentence names the school and the programme; "automated call" comes later (in v2.9.2, straight after the awareness question). Round 3 opened with "यह एक automated call है" and lost 38 of 122 real people at the opening. In round 4, hang-ups at 11 to 20 s fell from 24% to 6% of answered calls.
- **A listening break about 15 s in.** One easy question where any answer is right ("has your child mentioned this?"), so the call feels like a conversation, not a recording.
- **Teach-back, not agreement.** Saying yes doesn't show understanding: in round 2, all 7 parents with wrong teach-backs still agreed to help. The first answer is scored, corrected once, and never re-tested.
- **Ask for the action that matters.** Teacher round 4 showed the photo was the step teachers most often left out. teacher-v2.3's commitment asks "Monday को video दिखाकर, क्या आप class के काम की एक photo Tap Buddy chat पर भेज पाएँगे?" It says "class के काम" rather than "पूरी class के काम" so the ask sounds small; "whole class" is explained only if asked.
- **Test the listener's own job.** Up to v2.8 parents were asked to repeat the child's three steps; 0 of 45 managed it in round 3. v2.9 asks "मंगलवार को video आने पर आप क्या करेंगे?", which is the parent's real role: give the phone and remind. In round 4, v2.9.2's version of the question ("इस हफ़्ते का video आ गया है — अब आप क्या करेंगे?") was answered accurately by 29 of 68 parents.
- **Words that build trust.** "कोई फ़ीस नहीं" instead of "free"; "activity" instead of "homework"; a fixed fraud line saying Tap never asks for money, OTP or bank details.
- **No promises at the close.** Thanks only. Up to v2.9, every "the team will contact you" line was logged so someone could follow it up. With no one assigned to that, v2.9.2 removed the promises and points parents to the child's teacher instead.
- **Devanagari for spoken lines.** Romanised Hindi doesn't save cost and is pronounced worse.

**Version history**

| Version | Date | Change | Driven by |
| --- | --- | --- | --- |
| parent-v2.9.2 | before 24 Nov | "Automated call, being recorded" moved to after the awareness question; no promises of contact (TEAM and UNKNOWN point to the child's teacher); teach-back and commitment reworded around this week's video; silence rules in their own section | Round 3 funnel and the unassigned follow-up promises |
| teacher-v2.3 | 19 Nov | Commitment asks for the photo; teacher's part as three actions; FAQ moved to a knowledge base; meaning-based teach-back scoring in the post-call fields | Teacher round 4 funnel and listening |
| parent-v2.9 | 12 Nov | School first in the opening; main block cut from about 45 s to 20 s; teach-back on the parent's action; new post-call fields | Round 3 funnel |
| parent-v2.8 | before 11 Nov | When the call may end, holds, backchannels, turn blocks, variable check, SHORT VERSION | Internal tests on v2.4 |
| teacher-v2.2-opt | before 3 Nov | "Tap team" identity, RAPID SUMMARY for busy teachers, no callback promises | Round 1 teacher hang-ups |
| parent-v2.4, teacher-v2.0 | 2 Nov | Fixed variables and step order, listening break, teach-back of at most three items | Round 1 audit |

## Process 2: data hygiene and variable injection

The agent says each listener's school and child name aloud, so a bad row in the upload list is a broken sentence in someone's ear. I made the contact list part of the design, with checks in the data and a safety net in the prompt.

**In the data**

- **Variable names in snake\_case, checked by ear.** Round 1's `_name}}` came from a malformed template variable. After the fix, `{{school_name}}` was spoken correctly on round 2 calls.
- **Names in Devanagari or title case.** ALL-CAPS names were mispronounced in round 1.
- **The right field in the right column.** Round 3 showed some `student_name` cells holding a parent's name. The pre-launch checklist now requires student names only and no empty rows. In round 4 the agreed list fixes weren't applied before launch: placeholder words and misspelled names went out, and one real parent was lost when the agent treated a spelling mismatch in the child's name as a wrong number.
- **Clean lists per audience.** At least 3 numbers on the teacher list belonged to students' families, and 28 teacher numbers never connected across two rounds. Both are flagged for removal or checking.
- **Reconcile before reading.** Round 1's export had 256 rows for 201 calls. From round 2, rows were reconciled to attempts and unique contacts (200 = 200 = 200) before any rate was calculated.
- **Mask before sharing.** Phone numbers are masked in every analysis file.

**In the prompt**

The VARIABLE CHECK block means a bad row degrades gracefully instead of breaking the call. If a variable is empty or looks like a placeholder (braces, underscores, or the words "student" and "name"), the agent never says it. It says "आपके बच्चे" or "बच्चे के school" instead and switches to a fallback identity question.

## Process 3: vendor ops and parameter tuning

The agents run on VocalLabs. Many failures that looked like prompt problems were platform settings, so I tuned the platform as deliberately as the script.

| Parameter | Before | After | Evidence |
| --- | --- | --- | --- |
| Parent calling window | Noon (round 1); 6:30 PM (round 2); 6:28 to 7:04 PM (round 3) | 7:00 to 8:30 PM | Round 3 first-attempt answer rate was 49.5%. Round 4 reached 64% on the first attempt, but 63 of its 200 calls went out at 9:35 PM, outside the agreed window; the cause isn't known yet |
| Teacher calling window | Noon Monday, then 5:05 PM | From 11 AM (round 4: 11:26 AM to 12:04 PM) | At 5:05 PM many teachers were driving or still in class. At 11 AM answers rose from 50% to 62.5%, but 25% of answered teachers still hung up within 10 s |
| Concurrency | 10 parallel calls (teachers), not recorded (parents) | 3 (parents); 6 in teacher round 4, then 3 to 4 to cover the full 11 AM hour | 100 teacher calls placed in 8 minutes all hit the same bad moment. Parent round 4 held about 3 for its first 137 calls, then placed 63 in about 8 minutes |
| Retries | None, then one retry 1 hour later | One retry the next evening (parents); one retry at 2 to 3 PM the same day (teachers) | The 1-hour retry reached 25 more parents, but the gap was too short. Teacher round 4 ran with retries off by mistake, so 75 unanswered teachers got one attempt. Parent round 4's 72 unanswered numbers haven't been retried yet |
| No-response timeout | Off or longer than the prompt assumed | Parents: about 3 to 5 s, and it must hand the bot a turn. Teachers: the platform nudges after 7 s and hangs up after 25 s | Silence stalled calls in tests; greeting silence took 30 to 32 s to end on teacher calls. In parent round 4, the platform's "still on the call?" check cut in at least twice where the script says to move on |
| Agent assignment | Teacher campaign ran the parent agent | Check agent and prompt version before launch | Round 2: about 50 teachers were asked if they were the child's parent |
| Post-call fields | Not used in the round 3 report; success\_metric False on every row of all six exports | Checked in the export before any analysis; new fields for parent-v2.9 and teacher-v2.3 | The 11 Nov export does hold the fields, and they match the summary-based counts within 1. Teacher round 4: Unhandled Topics empty on every row, and teach-back labels too strict. Parent round 4: the new fields came through but ran beside the old duplicates; `wrong_frame` never appeared and End Reason was missing |

**Post-call field spec.** Logging is kept out of the spoken prompt. VocalLabs fills structured fields from each transcript, which I specified so they map to the funnel: `last_step_reached` (0 to 5), `teach_back_result` (accurate, wrong\_frame, wrong, no\_answer), `teach_back_photo`, `end_reason`, `team_followup_needed`, `prior_awareness`, `commitment_given`, `unhandled_topics`. `success_metric` is set to an accurate teach-back.

For teacher-v2.3, five fields are added: `RAPID Summary`, `Teach-back Missing` (which of the three steps was left out), `Correction Given`, `Teacher Feedback` (anything the teacher volunteers about how Tap runs in their school) and `Retry Eligible`. The teach-back rubric is rewritten to judge meaning, read past speech-recognition errors, and keep "agreed without stating a step" separate from a partial answer.

**Cost.** VocalLabs bills about 1 credit per 30 s, so call length drives cost and prompt length doesn't. That made trimming the main block from about 45 s to 20 s a cost decision as well as a UX one. Round 3 cost about 7 credits per parent who heard the core message and 12 per parent who agreed. Round 4 cost 5.6 and 8.9: each call ran slightly longer (3.1 credits per answered call against 2.7) because more parents stayed to the end. Teacher round 4 cost about 6.5 credits per teacher who heard it, and about 10 per teacher who agreed to act. Prompt length doesn't change the bill, but it does affect how reliably the model follows the script, which is why teacher-v2.3 moved the FAQ out.

**Vendor evaluation.** I wrote an evaluation checklist for Gnani.ai so the same prompt could be run side by side on a second platform. Requests to VocalLabs included `ended_by` and `seconds_to_end` in the export, automatic callback scheduling, and voicemail detection (one answering machine was missed in teacher round 3).


## Results and measurement

The agents went from broken to reliable: technical breaks fell to about 5% of answered parent calls in round 2, within the 10% pass mark. Up to round 3 the core message reached only 15% to 25% of contacts, and the funnel showed why. In parent round 4 it reached 35%.

The full parent funnels are in [`claude-reports/2026-11-11_parent_round3_parent-v2.8.md`](../claude-reports/2026-11-11_parent_round3_parent-v2.8.md) (stage counts read from call summaries, so each is about ±2) and [`claude-reports/2026-11-24_parent_round4_parent-v2.9.2.md`](../claude-reports/2026-11-24_parent_round4_parent-v2.9.2.md) (counts from the post-call fields).

In round 3 the biggest losses came before the explanation started: 76 parents never answered, and 38 hung up during the opening line. That's what parent-v2.9 targeted, and round 4 shows it worked.

| Measure | Parents R1 (19 Oct) | Parents R2 (2 Nov, v2.4) | Parents R3 (11 Nov, v2.8) | Parents R4 (24 Nov, v2.9.2) | Teachers R1 (19 Oct) | Teachers R3 (3 Nov, v2.2-opt) | Teachers R4 (18 Nov, v2.2-opt) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Contacts (attempts) | 99 (99) | 100 (100) | 200 (285) | 200 (200) | 100 (102) | 100 (100) | 200 (200) |
| Calling time | Noon | 6:30 PM | 6:28 PM, retry about 1 h later | 7:04 PM (63 calls at 9:35 PM), no retry yet | Noon | 5:05 PM | 11:26 AM, no retries |
| Answer rate | 69% | 73% | 62% (49.5% first attempt) | 64% (first attempt) | 61% | 50% | 62.5% |
| Ended within 10 s, of answered | 26% | 8% | 10% | 4.7% | 20% | 22% | 25% |
| Ended at 11 to 20 s, of answered | 3% | 15% | 24% | 6.3% | 13% | 18% | 11% |
| Listened through to the teach-back | not measured | 24 | 44 | 68 | not measured | 11 | 40 |
| Accurate teach-back | not measured | 0 of 24 | 0 of 44 | 29 of 68 (new definition) | not measured | 2 of 11 | 4 of 40 in the export; 8 of 40 after listening |
| Agreed to act | not measured | 17 | 28 | 44 | not measured | 5 | 30 |
| Credits per answered call | 3.0 | 2.8 | 2.7 | 3.1 | 2.3 | 2.0 | 2.4 |

All figures are recomputed from the seven VocalLabs exports. Teacher round 2 (1 to 2 Nov) is left out because it ran the parent agent. Round numbers follow the [CHANGELOG](../CHANGELOG.md). The listened-through counts come from the export's own field, so they run 1 below the summary-based counts in the round reports (25 and 45). Teacher round 3 also had 4 teachers who heard the RAPID SUMMARY only, which that field doesn't capture; teacher round 4 had about 6.

**Parent round 4 (24 Nov).** parent-v2.9.2 on a new list of 200. The funnel: 200 dialled, 128 answered, 96 heard the opening, 86 confirmed they were the parent, 70 heard the core message, 68 reached the teach-back, 58 reached the commitment, 44 agreed. Hang-ups at 11 to 20 s fell from 24% to 6% of answered calls, and calls reaching the commitment rose from 29% to 45%. The loss has moved later: about 14 parents left around the awareness question, and in 7 calls nobody answered it and the call ended 25 to 66 s in, which may be the agent waiting rather than parents leaving. Most wrong teach-backs were "ठीक है" or "ok", so the question needs rewording rather than the message. The agent also broke rules it already had, explaining the programme to an older brother and holding a child on the line past the 30 s limit. The list, date and script all changed, so this is strong evidence for the new opening, not proof.

**Teacher round 4 (18 Nov).** The same prompt as round 3, at 11 AM, on a new list of 200. The funnel: 200 dialled, 125 answered, 87 past the opening, 62 past the identity and time check, about 46 heard the core message, 40 reached the teach-back, 30 agreed. The biggest losses came before the explanation again: 75 didn't answer, and 30 hung up within 8 s, probably in class. Calling at 11 AM and the new list together raised answers from 50% to 62.5% and agreement from 5% to 15%, but hang-ups within 10 s didn't improve.

Listening changed the teach-back result. The export labelled 4 of 40 accurate. All 4 held up, and all 4 checked "wrong" answers were also accurate; in one, speech recognition heard "chat" as "ChatGPT". That makes at least 8 of 40, with 2 "wrong" calls still unchecked. Of the steps teachers did miss, the photo was the most common.

**The clearest win so far:** among answered parent calls, hang-ups in the first 10 s fell from 26% in round 1 to 8% in round 2. Two things changed at once, the opening and the move from noon to evening, so the drop can't be credited to either alone. In round 4 the school-first opening cut it again, to 4.7%, and hang-ups at 11 to 20 s fell from 24% to 6%.

**Measurement framework.** I defined the measures before reading results, and logged any change to a definition so rounds stay comparable. Pass marks for each pilot: technical breaks under 10%, hang-ups in the first 10 s under 15%, teach-back recorded on over 90% of calls that reach it, and post-call fields correct in 19 of 20 audited calls.

**What these results don't show yet.** None of this measures weekly submissions. The planned test is a randomised comparison of WhatsApp only against WhatsApp plus a call, needing about 1,100 contacts per arm to detect a rise from 20% to 25%. For a portfolio, present the work as a rigorous design and measurement process with early results, not as a proven lift.

## Retrospective and iterations

The biggest lesson: the core message wasn't failing in the middle of the call. Most listeners were lost in the first 20 seconds or never answered, so parent-v2.9 targeted the opening, the length of the explanation, and what the teach-back asks. Round 4 confirmed all three, and moved the main loss to the awareness question.

**What each round taught**

| Round | Lesson | What changed next |
| --- | --- | --- |
| 4, parents (24 Nov) | School first and a shorter explanation worked: 11 to 20 s hang-ups fell from 24% to 6%, and 45% of answered calls reached the commitment | The loss moved to the awareness question; listen to those calls before changing it |
| 4, parents | Many "wrong" teach-backs were only "ठीक है" or "ok" | Reword the teach-back question in v2.9.3 |
| 4, parents | The agent broke rules it already had (another adult, a child, a hold), and the platform's idle check cut in | Test calls for these cases; turn off the idle check |
| 4, parents | 63 calls went out at 9:35 PM, and the list fixes weren't applied | Check the campaign window and the upload list at launch, not only in the plan |
| 3, parents (11 Nov) | "Automated call" in the first sentence plus the identity question lost 56 of 122 real people (46%) | v2.9 names the school first |
| 3, parents | 17 of 62 left during a 45-second unbroken explanation | Main block cut to about 20 s |
| 3, parents | 0 of 45 could name the child's three steps; parents said "the child will know" | Teach-back now asks what the parent will do |
| 4, teachers (18 Nov) | Same prompt at 11 AM on a new list: answers rose from 50% to 62.5% and agreement from 5% to 15%, but 25% still hung up within 10 s | Retry at 2 to 3 PM; listen to early hang-ups before changing the opening |
| 4, teachers | The photo was the step most often missing from the teach-back | teacher-v2.3 asks for the photo in the commitment |
| 4, teachers | The export labelled accurate teach-backs as wrong | Meaning-based scoring rubric in the post-call fields |
| 3, teachers (3 Nov) | RAPID SUMMARY worked for busy teachers; silence and "एक minute" ended calls | A hold branch was planned, but round 4 ran v2.2-opt unchanged. It was left out of v2.3, since holds ended about one call per round |
| Internal tests (3 Nov) | A question the bot couldn't answer ended the call | A closed list of reasons the call may end |
| 2, parents (1 to 2 Nov) | The parent agent also ran on the teacher list by mistake | Version and agent checked before every launch |
| 1, both (19 Oct) | Broken variables, noon calls, nothing measured; 26% of answered parents hung up within 10 s | Variable check, evening calls, post-call fields; that figure fell to 8% in round 2 |

**What round 4 showed for the v2.9 hypotheses.** Each change was tied to one measure:

- New opening → drop-off at 11 to 20 s should fall from 24%. **Confirmed:** 6.3%.
- Shorter main block → fewer than 17 of 62 lost between the awareness question and the teach-back. **Mostly confirmed:** 16 of 86 (19%, against 27%), and most of that loss now sits around the awareness question rather than inside the explanation.
- New teach-back → accurate answers above 0%. **Confirmed:** 29 of 68 (14.5% of contacts, against a 5% goal). This is a new definition, so it isn't comparable with rounds 2 and 3.

**How the teacher-v2.3 hypotheses will be checked:**

- Photo in the commitment → 10% of contacts agree to send the photo, with agreement of any kind staying at or above 12%. This is a new question, so it isn't comparable with round 4's 15%.
- Retry at 2 to 3 PM → answer rate with retries at 70%, against 62.5% on one attempt.
- New scoring → accurate teach-back at 6% of contacts, compared with round 4 rescored under the same rubric.

**What I'd do differently**

- Agree the measurement plan and export fields before the first call, not after. Round 3's missing fields cost a round of precise data.
- Run the full internal test suite before every live round. Calls 8 to 14, including opt-out and safety, weren't run before round 3.
- Change one thing per round where possible. v2.9 changed three, and round 4 also ran on a new list and date, so the gains are clear but can't be split between the changes.
- Check automatic labels by ear in the first round they're used. Round 4's teach-back labels caught at most half of the accurate answers.
- Plan the randomised comparison early. Only WhatsApp-only versus WhatsApp-plus-call, at about 1,100 per arm, can show an effect on weekly submissions.

**Still open:** who maintains the parent opt-out list; why parents leave around the awareness question; why a quarter of answered teachers still hang up within 10 s; and whether any of this moves the 20% submission rate.
