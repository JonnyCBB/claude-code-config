---
name: show-me
description: >
  Builds a visual-first explainer page for any subject - a research document, a pull request, a
  concept or a system - where every section opens with a figure, an animated clip or a clickable
  mockup and a one-line takeaway, with full plain-English prose below. Interactive controls appear
  only when moving them changes a live model and proves a claim. Every number is fact-checked and
  every visual is screenshot-checked at desktop and phone width by reviewers who did not build it.
  Use this by default whenever someone wants something explained, shown, walked through or made easy
  to grasp as a page, even if they do not name the skill.
when_to_use: >
  Use for "/show-me", "show me how X works", "explain this visually", "make an explainer",
  "visual explainer", "interactive explainer", "walk me through this research / PR / design", "make
  this easy for my manager to get", or any request for a page that explains something. Prefer it over
  /teach-me and /explain unless the user names one of those. NOT for slides (frontend-slides),
  editorial review of an existing document (review-document), publishing a page, or
  a code question answered in chat ("what does this function do").
argument-hint: "[<doc-path>|<pr-url>|<topic>]"
---

# Show me

Make a page that gets the point across faster and more engagingly than a wall of text, so that
people actually read it and use it. The main reader is the person who asked. They often forward the
page to someone, such as a manager, who reads only the visuals and the one-line takeaways. Serve both:
the skimmer gets the point from the figures alone, and the deep reader gets complete prose below each
one.

## 1. Find the subject and harvest its context

With no argument, infer the subject from the conversation and say what you inferred. If two
candidates are equally likely, ask.

- **Research document** (a `.md` path): run the context harvest in
  [`../explain/references/research-mode.md`](../explain/references/research-mode.md) Step 1 and
  cover what its Step 2 lists.
- **Pull request** (a URL or `owner/name#N`): run the harvest in
  [`../explain/references/pr-mode.md`](../explain/references/pr-mode.md). Keep its merge verdict as
  the page's verdict.
- **Concept or system with no document**: research it, then order the ideas with
  [`../teach-me/references/prerequisite-reasoning.md`](../teach-me/references/prerequisite-reasoning.md)
  so that nothing is used before it is explained.

Record every source you looked for, including the ones that found nothing. The page's footer lists
them.

Copy each source file into `checks/source/` and record its SHA-256 in `plan.md`. Build and review
against the copy. Other sessions edit research documents while a run is in progress: in one run the
source was rewritten during the last review, and 13 claims went out of date. Before you deliver,
hash the live source again. If it changed, the page is not ready, and the change is an open item.

## 2. Plan the page before building it

Write `plan.md` in the output folder. It holds:

1. **The verdict**: the one sentence the reader must leave with. The reader must get it, with the
   hero figure, in about one minute.
2. **The sections**, in order. For each: its one-line takeaway, the visual that carries it, and
   which source findings its prose covers. Every finding in the source appears in some section.
3. **The visual type for each section**, chosen by what the reader must see:

| The reader must see | Use |
| --- | --- |
| How a state changes over time or with an input | An animated clip rendered from the page's model, or a live figure with a control (step 4) |
| A few distinct cases side by side | Static small multiples. Often better than a control, because the reader sees every variant at once |
| A trend or a comparison of numbers | A plotted chart with axes and real values |
| Structure, flow or ownership | A diagram invented for this subject, not a generic box chart |
| A product or UI change | A clickable mockup in the product's own look (step 5), or a real screen recording |
| A real tool or screen doing something | A screen recording (step 6) |

4. **The interaction contract** (`contract.md`) for every control you plan. One row per control,
   with these columns: reader action, model change, visible consequence, claim it proves. A row with
   an empty consequence or claim is rejected now, before it is built. Navigation and show/hide
   disclosure are exempt and are not counted as teaching.

## 3. The strict rule for controls

A control earns its place only if both are true:

1. Moving it visibly changes the figure, because it changed an input of the page's model.
2. That change demonstrates a claim the page makes.

These patterns fail the rule. They were all found in earlier generated pages:

- a stepper or toggle that only moves a highlight over rows that are already visible;
- a toggle that swaps one block of pre-written text for another;
- a slider that changes only its own label;
- quiz buttons that accept any answer, or checkboxes that do nothing;
- a stepper or timeline scrubber that replays a fixed script. Test it like this: at a fixed step or
  time, change a reader-controlled input. If no readout changes, it is a script, and it fails.

A control that fails is removed from the delivered page. Do not keep it as decoration. When no
variable is worth pushing, use small multiples or a clip instead.

## 4. Build the model when the subject has state

If the subject has state that a function can compute (a rollout, a queue, a cache, a failure
spreading), write `assets/model.js`: a pure function with no DOM access, which every figure, clip,
readout and number in the prose reads from. End it with
`if (typeof module !== 'undefined') module.exports = Model; else window.Model = Model;` so that the
page loads it as a classic script and `node --test` can `require` it.

Write `tests/model.test.js` before the scenes. Test direction (more X gives more Y), bounds, no `NaN`
across the parameter grid, and every number the page quotes. Where the source gives an observed
result, the model must reproduce it. Label any number the model computes, rather than one that was
observed, as model output on the page.

If the subject has no computable state, say so in `plan.md` and use static figures, small multiples
and clips. Do not invent a fake model to justify a control.

## 5. Design: visual first, prose below

Use `/frontend-design:frontend-design` to design the page. Give it the subject's own imagery as the
brief. Do not use these defaults, which earlier skills converged on: the Archivo, Atkinson and Source
Code Pro font trio; navy `#1e2a3a` with orange; a sticky figure with scroll steps beside it as the
default layout; numbered plates and corner verdict chips, which belong to `/explain`.

Layout rules:

- **The first screen**, at desktop and at phone width, shows the hero figure and the one-line
  verdict without scrolling. The `h1` is the reader's question or the verdict, not a neutral title.
- **Every section opens with its visual and its one-line takeaway**, in large type. The full prose
  follows below. A forwardee who reads only the visuals and takeaways must still get the argument.
- **Never cut prose because a figure exists.** Each figure needs a sentence that says what it is, a
  sentence on how to read it when that is not obvious, and the explanation of why. A figure replaces
  a description, never an explanation.
- Beside each interactive figure, one line says what to touch and what to watch.
- **One highlighted thing per figure state**, and at most two callouts. The causal change must be
  visible when the figure is at rest, not only while it moves.

**Product or UI topics.** Build a clickable mockup in the product's own look: match its real fonts,
colours, spacing and components from screenshots of the real product or from the user. If a
design-system tool for the product is connected, take the design tokens and components from it;
without one, match the screenshots. The mockup walks the reader through the main click path, and each click
changes what the screen shows.

## 6. Clips

**Animated clips from the model.** For each clip, step the model through time, set the figure to
each state and screenshot the figure element. Then encode the frames with ffmpeg as WebM (VP9) and
MP4 (H.264). H.264 rejects odd frame sizes, so add `-vf "scale=trunc(iw/2)*2:trunc(ih/2)*2"` and
`-pix_fmt yuv420p`. Keep each clip under about 5 MB. Embed it as
`<video autoplay loop muted playsinline poster="...">` with WebM first. Chrome blocks autoplay
without `muted`.

**Captions.** Put the caption and any labels in HTML next to or over the video, not burned into the
frames. A 1440-pixel frame shown at phone width shrinks burned-in text until nobody can read it. If
text must be in the frame, check a frame at its displayed phone size.

**Real screen recordings** help when a real tool or screen does something the reader should see.
Record only what you can open without changing anything, with Playwright's `record_video_dir`, or use
a recording the user supplies. Ask for one when the screen needs a login you do not have. Trim with
ffmpeg and treat it like any clip.

Clips have no narration.

## 7. Write the prose

Write in ASD-STE100 Simplified Technical English (STE), and make it conversational, as one person
talking to another, addressing the reader as "you".

- At most 20 words in an instruction and 25 in a description. One idea in each sentence. Split long
  content into more short sentences; do not cut the content.
- Active voice and simple present tense. No idioms.
- One word for one meaning in the whole page. If you call it a "cohort" once, do not call it a
  "batch" later.
- Define every technical term and acronym the first time it appears, in prose, not only in a
  glossary. Keep a term of art (a name the reader meets again in code, docs or tickets) and gloss it.
  Replace your own uncommon words with common ones: "where it came from", not "provenance".
- The same rules apply to takeaways, captions, labels and control text. A control label says the
  action and its effect: "Drag to send the new config to more pods."
- Do not claim formal STE compliance. You applied its rules; you did not check its dictionary.

## 8. Output

Write everything to `~/.claude/show-me/<slug>/`: `index.html`, `assets/` (scripts, styles,
`vendor/`, `media/`), `tests/`, `checks/`, `plan.md` and `contract.md`. With JavaScript off,
`index.html` still reads in full, with poster images in place of live figures.

- Use classic `<script src>` tags, not ES modules. Chrome blocks module scripts from `file://`.
- Ship data as a JS global in a script file, never `fetch()` it; fetches fail from `file://`.
- Vendor any library into `assets/vendor/`. No CDN, no web fonts from the network; every font falls
  back to a system stack. Most pages need no library. Use D3 for data-heavy charts. Avoid three.js
  unless the subject is truly 3D: it has no classic-script build, so the page needs a local server.

## 9. Check it, with reviewers who did not build it

Run every check. Fix what they find, then check again. There is no round limit, but each round
must cost less than the first:

1. **Round 1** is a full pass: every automatic check and both reviewers on the whole page.
2. **Later rounds** re-run the automatic checks in full. The reviewers re-check only the open items
   and the sections you changed. Give them the list of open items and the changed sections.
3. **The final round** is a full pass by fresh reviewers on the page exactly as delivered. Any edit
   after it, even a one-line fix, voids it. Then that fix needs a fresh re-check, and you cannot
   re-check it yourself.

Keep going while a round finds fewer DEFECT items, or fewer wrong and unsupported claims, than the
round before. Do not stop with an item you can fix still unfixed. Stop only when two rounds in a
row fail to reduce the count, or when the cause is outside the page (for example, the source keeps
changing). Then deliver it as not ready, and give the cause.

### Automatic browser checks

Write `tests/checks.py` for this page and run it with
`uv run --with playwright python tests/checks.py`, launching with `channel="chrome"`. The system
Python has no Playwright module, and Playwright's bundled headless shell may be missing. Run at
1440x900 and at 390x844. For each width, check:

- the page loads from `file://` with zero console errors and zero network requests;
- the `h1`, the verdict and the hero figure are all inside the first viewport;
- **overlap**: no two text boxes intersect. Collect the bounding boxes of every text node, label and
  SVG `<text>` (use `getBoundingClientRect` for both) and every figure shape that carries meaning,
  and test each pair;
- **overflow and cut-off**: the document is no wider than the viewport, no element is wider than its
  parent, no text is clipped by an `overflow: hidden` ancestor (`scrollWidth > clientWidth`), and no
  SVG text extends past its `viewBox`;
- **every reachable state**: move each control to its minimum, its maximum and a middle value; open
  every disclosure; hover and focus every control with the keyboard; walk every mockup click path.
  Run the overlap and overflow checks and take a screenshot in each state;
- **state-diff**: for each row in `contract.md`, the model readouts and the figure DOM differ before
  and after the action. For a stepper or scrubber, also run the fixed-step test from step 3;
- **clips**: each `<video>` is playing (`paused === false`) without a click, and is muted. Scroll
  each clip into view and wait about a second first: Chrome pauses a muted autoplay clip while it is
  off the screen, so a check from the top of the page reports a working clip as paused. Sample
  frames with ffmpeg: the first, the last and at least one every two seconds, into `checks/`.

Two traps in these checks gave false results in earlier runs:

- Text inside a closed `<details>` still returns layout boxes, so it appears to overlap the text
  around it. Skip it in the closed state, and check it in the state where it is open.
- Chrome repeats the top of the page in a full-page screenshot taller than about 16,384 pixels. A
  long page at phone width passes that easily. Take tall screenshots in bands of 8,000 pixels or
  less with `clip`, and look at the last band.

Run `node --test tests/` for the model. Count sentence lengths in the prose with a short script and
list every sentence over the limits.

### Independent fact check

Spawn a fresh subagent that did not build the page. Give it the source material, `index.html` and
`assets/model.js`, and nothing about your reasoning. Ask it to list every number and factual claim
on the page in `checks/claims.md`, each with where it comes from (a source line, a model output or a
test) and a status: **matches**, **wrong** or **unsupported**. A claim that is true but misleads
the reader counts as **wrong**. It must read the source, not recall
it. It must also check that the model's behaviour matches what the prose says it does.

### Independent visual check

Spawn a second fresh subagent. Give it only the screenshots and sampled frames from `checks/`, with
no code, so that it judges what a reader sees. Ask it to report any text that overlaps other text or
a shape, anything cut off or overflowing its box or the screen, any clip caption that is hard to
read, and any figure whose point is not clear without the prose. It reviews every file, at both
widths.

Both reviewers label every finding. **DEFECT** means a reader sees something wrong: overlap, a cut-off
or unreadable item, a figure that contradicts its caption or the prose, or a wrong claim.
**TASTE** means a design preference. DEFECT items block "ready", and TASTE items are only listed.
A finding that comes from how the check took the screenshot, not from the page,
is not a page DEFECT. Fix the check and take the screenshot again.

Where the Codex CLI is available, a model from a different family can be one of the reviewers, for
example `codex exec --skip-git-repo-check -s read-only -m gpt-6.2-sol -i shot1.png -i shot2.png
"<brief>" </dev/null`. Always pass `-m`, because the Codex default is an older model. Close stdin, or
it waits for input. Keep `-s read-only`.

## 10. Deliver

Open `index.html` in the browser with `open`.

The page is **ready** only when all of these are true:

- the automatic checks report no defect;
- the final full pass found no **wrong** or **unsupported** claim and no DEFECT;
- the page has not changed since that pass;
- the live source still has the SHA-256 that you recorded.

Otherwise the status is **not ready**. There is no third status: "ready with one caveat" is not
ready. List each open item with its evidence.

Report in this order: the verdict of the page in one line; ready or not ready; the open items; the
checks you ran, with their pass counts and the reviewers' findings; the path to the page.
