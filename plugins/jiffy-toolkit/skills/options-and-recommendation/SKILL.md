---
name: options-and-recommendation
description: >
  Turns open questions into a decision: options, pros and cons, a recommendation with its
  justification, and what would change it. Use when the user says
  "/options-and-recommendation", "what are the options", "pros and cons of each",
  "what do you recommend and why", "give me your recommendation for each question",
  "which should we pick", or hands over a list of open questions, design decisions or RFC
  open points to decide; also when the user asks what to do about a set of fixes, PR review
  points or ticket decisions and wants a reasoned choice rather than an action.
---

# Options and recommendation

## 1. Fix the question list

Use the user's list if they gave one. Otherwise collect the open questions from the session
(open points in an RFC, unresolved review comments, decisions a plan left open) and show the
list before analysing it. Restate each question in
one line so a wrong reading is visible early.

## 2. Analyse each question

For each question write:

- **The situation**: what is true now and why a choice is needed, in a few sentences. Write it
  as one person explaining it to another across a desk, for a reader who skipped the session
  and does not know this system. Use ASD-STE100 Simplified Technical English (STE):
  - One idea per sentence. At most 25 words per sentence.
  - Define each technical term the first time you use it.
  - Say what the thing does for a person before you name it.
  - Keep identifiers, version numbers and quoted output exact.
- **Options** A, B, C: only options someone would actually choose. Include "leave it as it
  is" or "defer" when that is a real choice, and leave it out when it is not. Do not add a weak
  option to make the recommended one look better.
- **Pros and cons** of each, specific to this case: name the file, the user, the cost, the
  failure. "More flexible" or "simpler" with no object is not a pro.
- **Recommendation and justification**: pick one. Tie the reason to the pros and cons above,
  and say which con of the chosen option you accept and why. If two options are truly close,
  still pick, and name the tie-breaker.

Mark each claim as checked (you opened the source, cite it) or assumed. A pro that rests on an
assumption is weaker than it looks, and the user needs to see which is which.

## 3. Find what would change your mind

For each recommendation, name the facts that would make you recommend a different option, and
say which option each would flip you to and why. A crux that would not change the
recommendation is not a crux; leave it out.

Sort every crux into one of three kinds:

1. **The user probably knows it**: a preference, a constraint, a plan, a promise to someone,
   something they saw. Do not research these.
2. **You can find it yourself**: in code, docs, tickets, chat history, logs, metrics or the web.
3. **You could find it if the user unblocked you**: missing access, an expired login, a tool
   that is not connected, or a step that needs their permission.

## 4. Ask first, then research

Order matters, because one answer from the user can make research unnecessary.

1. Put every kind-1 crux, across all questions, to the user in one `AskUserQuestion` call. Each question says which
   recommendation it bears on and what each answer would change.
2. With their answers in hand, research the kind-2 cruxes that still matter. Any depth is
   fine. Research is read-only: never post, push, deploy, send, edit
   shared state or spend money to find something out. If the only way to learn a fact has an
   effect, treat it as kind 3.
3. List the kind-3 cruxes for the user: what is blocked, the exact thing they would need to do,
   and what it would let you check.

Do not present results while research is still running in the background; a running subagent
means this step is not done.

## 5. Report and ask for the decision

Per question, in this order:

- The situation, the options with pros and cons, and the recommendation with its justification.
- The cruxes and what happened to each: answered by the user, found by research (with the
  source), still open and blocked (with what would unblock it), or not checked.
- **If the recommendation changed** because of an answer or a finding, say so in one line:
  what it was, what it is now, and the fact that moved it.

Then end with one `AskUserQuestion` call that puts every question to the user. In each, the recommended option comes first and its label ends with "(Recommended)".
Each option's description carries its main pro and con.

Recommend only; the user decides. Do not act on any option until they choose.

## Example of one question, before the final ask (illustrative figures)

> **Q1. Which version does the page show after a release is stopped?**
>
> **The situation.** Someone stopped release 29975. So users now get the older release, 27982.
> But the editor still shows 29975, because it is the newest saved release.
>
> **A. Show what users get (27982); mark 29975 "Stopped".** Pro: the page matches production,
> so on-call reads the truth. Con: the editor and the page disagree until the next save.
> **B. Show the newest saved version (29975).** Pro: no change to the editor. Con: on-call
> sees a version no user gets, which is the confusion that started this.
>
> **Recommendation: A.** The page exists to say what is live; B's con defeats that. I accept
> the editor mismatch because it lasts only until the next save.
>
> **What would change my mind.** If on-call reads the editor and not this page, B costs
> nothing and avoids the work (asked you: you said on-call uses the page). If stopped releases
> often restart within minutes, the "Stopped" mark is noise (checked the release log: 3 of 41
> stops in 90 days restarted, so no).
