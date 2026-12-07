# Final presentation: speaker script

Deck: `final.md` in SASUKE40/TC-slide at `aa555ac` (live at edward40.com/TC-slide/final/). 14 slides for one presenter, about 12 minutes, then questions. The targets assume about 150 spoken words a minute. Each demo slide also has about 30 seconds of live clicking.

| # | Slide | Target |
| --- | --- | --- |
| 1 | Technical Credit Detector | 0:20 |
| 2 | Good design decisions are invisible | 0:55 |
| 3 | What we built | 0:50 |
| 4 | Credit twin vs. its look-alike | 1:30 |
| 5 | Accept, ADR, and the evaluation harness | 1:25 |
| 6 | Follow-up features | 0:40 |
| 7 | Architecture walkthrough | 0:45 |
| 8 | Context and prompts: per-category vs. single | 0:55 |
| 9 | Annotation lifecycle, ADRs and OPRO | 0:55 |
| 10 | Testing approach | 0:55 |
| 11 | Results: single mode passes H4 and H7 | 1:25 |
| 12 | Team reflection | 0:55 |
| 13 | Artefacts for new teams | 0:20 |
| 14 | Questions? | 0:10 |
| | **Total** | **12:00** |

**Before the talk:**

- Open the `tc-demo` workspace in VS Code with `strategy-credit/QuoteService.java` and `strategy-no-credit/QuoteService.java` side by side.
- Set the API key and put `analysisMode` on `single`.
- Open a terminal in the technicalcredit checkout.
- Open `final-demo.mp4` in a player and pause it at 0:00, so the fallback is one click away.

---

## 1. Technical Credit Detector · 0:20

Hi everyone. I'm presenting for the TechnicalCredit team. Our project is the Technical Credit Detector. It's a VS Code extension that looks for design decisions that pay off. It also has to tell them apart from code that just looks similar.

I'll start with what we did and then explain how it works.

## 2. Good design decisions are invisible · 0:55

We use the definition from ICSE 2026. Technical credit is "the measurable benefit arising from design or infrastructure decisions which, through deliberate investment or balanced trade-offs, create enduring advantages for system evolution". The CACM article adds that credit only counts once it is used.

Technical debt has tools like SonarQube. Credit has none. People call it "invisible when successful", and 74% of practitioners said unclear ROI held them back.

We built for two groups. A developer right-clicks a Java class and gets a reviewed `@TechnicalCredit` annotation that compiles and links to an ADR. For researchers, we built a benchmark and a harness. They measure whether an LLM can tell credit from look-alikes, which is RQ2, and whether it answers the same way every time, which is RQ3.

CACM asked for tools that can recognise technical credit. We built one and measured how far to trust it.

## 3. What we built · 0:50

This slide shows the six main features.

**Analyse for TC** works on any Java class, interface, enum or record. **Single-output mode** is the default. It makes one call that checks six categories against a payoff test, and returns at most one verdict plus up to two alternatives.

The verdict appears as a **preview annotation**. Its fields come from the TC-ADR format, and its status starts as "anticipated". You can **Accept or Dismiss** it. An accepted annotation compiles. The preview follows your edits, survives a reload and never deletes your code.

**ADRs work in both directions.** We match annotations to existing ADRs, and we can write a new ADR from an annotation. Last is the **evaluation harness**, `npm run pilot`, which uses the same code as the extension.

## 4. Credit twin vs. its look-alike · 1:30

Every item in our benchmark is a pair of twins. On the left is `strategy-credit`. On the right is `strategy-no-credit`. Both have a `RateRule` interface and a `QuoteService`, and they're about the same size.

> **Live:** in the left editor, put the cursor inside `QuoteService`, right-click and choose **Analyse for TC**. Point at the "Analysing for TC…" progress notification.

While that runs, look at how each one picks its pricing rule. On the left, the rules are in a map that's passed in, and configuration picks the active one. On the right, one rule is hard-coded.

> **Live:** the green preview appears. Point at `category = "configurability"` and read the first line of `benefit` aloud. Hover the **Alternatives: 1. abstraction** CodeLens to show the reason.

The detector flags it as configurability. The benefit says what you gain. Operators can switch shipping strategies without changing code or redeploying. The conditions say when that pays off, and the signals point to the code that supports it. The CodeLens shows abstraction as the second choice.

> **Live:** in the right editor, put the cursor inside `QuoteService`, right-click and choose **Analyse for TC**. Point at the notification "no TC detected in class_declaration QuoteService". Nothing is inserted.

The look-alike has the same structure. Nothing in it lets you use that structure, so the detector says there's no credit. The benchmark is built to test exactly this difference.

> **Fallback:** if the analysis hasn't come back after about 20 seconds, or the network or the key fails, say "here's the recording" and play `final-demo.mp4` from **0:04 to 0:53**. That covers steps 1 to 5 of 16: the twins, the right-click, the preview, the alternatives and the look-alike. The slide shows the same two screens.

## 5. Accept, ADR, and the evaluation harness · 1:25

Now I'll keep the annotation.

> **Live:** click **Dismiss** to show the preview goes away cleanly. Run **Analyse for TC** on the credit class again, then click **Accept**.

Dismiss leaves nothing behind. Running it again at temperature 0 gives the same verdict. When I accept, the annotation becomes real code. The extension also creates `TechnicalCredit.java`, so the project still compiles.

> **Live:** open `TechnicalCredit.java` and point at `confidence` and `status`. Go back to `QuoteService`, click the **Create ADR** lens and pick confidence 4.

Create ADR asks for a confidence. Then it writes an ADR file in `docs/adr` with the technical credit section filled in. The annotation now has `adr = "ADR-0001"`, and the ADR links back to the class.

If I analyse a class that has no annotation yet, the detector finds this ADR, and the new preview already links to it.

> **Live:** switch to the terminal. Run `npm run pilot -- report` on the Sprint 1 re-scored run, then `npm run pilot -- agreement r2`.

The evaluation harness runs offline with the same detector. `report` prints the table of results per pair. This one is the Sprint 1 re-score, with an F1 of 37.5%. `agreement r2` computes Cohen's kappa. This screen compares the gold labels with the blind AI labeller.

> **Fallback:** play `final-demo.mp4` from **0:58 to 1:36**, which covers re-analysis, Accept, the generated type and Create ADR. Then jump to **1:53** and play to **2:50**, which covers ADR matching, accepting the linked annotation, the pilot report and agreement. Skip **1:36 to 1:53**. That step shows a known bug: the ADR's code link points two lines above the class. If someone asks, say it's logged and it only affects the line number in the link. The full video is 2:59 long and is linked on the slide.

## 6. Follow-up features · 0:40

Here's what we'd build next.

- A ninth category, knowledge preservation, to match the APSEC draft and TC-ADR.
- A benchmark from open-source Java, labelled by whether later commits really used the design.
- Accept and Dismiss clicks as free labels from real users.
- Our fixed OPRO, once the benchmark is big enough.
- A background agent that scans a whole repository. This was Ian's idea.
- A human labeller working blind.

We'd also rerun DeepSeek on all 14 items, since its runner is still in an unmerged stash. Single mode should report more than one category, and it needs to get faster.

## 7. Architecture walkthrough · 0:45

After a right-click, the command passes the cursor to `context/`, where a tree-sitter Java parser finds the class around it. Next, `detectCredit.ts` runs single or per-category mode. It builds the prompts from `prompts/` and calls Claude through `utils/claude.ts`. The results go to ADR matching and to `comment/`, which handles the preview and Accept or Dismiss. `createAdr.ts` writes the ADR file.

The core code doesn't import `vscode` at all. Because of that, the tests and the study runner can call it directly. The dotted line shows the runner entering at the same point as the command, so the study measures the real detector. Every call logs its model, tokens and latency.

## 8. Context and prompts: per-category vs. single · 0:55

We send the class's source, its imports and some metrics. We send only the file name, without the folders, because in one test a folder name changed the verdict.

In Sprint 1 we used per-category mode. It made 8 parallel calls, one per category, and every "yes" became an annotation. In the pilot, 62% of those yeses named a different category, and the extension overwrote it.

Single-output mode is now the default. It makes one call for 6 categories with the same criteria. It adds a payoff test. The test asks which change the design makes cheaper, and whether that mechanism is actually used.

When we re-scored Sprint 1 by the category the model named, F1 went from 26.7% to 67%. That was only exploratory, so Sprint 2 tested it, and H7 passed. Automation and compliance-readiness stay in per-category mode, because one class can't show them.

## 9. Annotation lifecycle, ADRs and OPRO · 0:55

The preview keeps its position as you edit and undo. Pending previews are saved and checked again when a file reopens. Accept creates or updates `TechnicalCredit.java`, and we read both the old and new annotation syntax.

ADR matching makes one extra call for each candidate ADR in `docs/`. Creating an ADR asks for a confidence and fills in the `tc-` fields. The annotation and the ADR point to each other.

OPRO is the tool that tuned our prompts. Its old reward only measured stability, and both prompts it tuned fired 0 of 30 times. The new reward is pair F1 on a held-out split, kept apart by twin pair. The flip rate has to stay at or under 5%. It won't run with fewer than 20 items, so we never tune on the test set.

## 10. Testing approach · 0:55

For the software, every pull request runs type, lint and format checks. PR #3 passed all 229 tests in 18 offline Jest suites. The VS Code regression retest went from 10 passing and 7 failing to 17 out of 17, plus 6 out of 6 new checks. Two more suites call the paid Claude API and run separately.

For the detector, we used 7 twin pairs. Each pair has a credit class and a same-sized look-alike with no comments or pattern names. The labelling guide is based on the CACM payoff test. We wrote down H1 to H7 before any runs. Then we scored them mechanically against always-no, always-yes and a pattern oracle.

Each item and category is one pair, so 14 items times 6 categories gives 84 pairs. Each pair is a majority vote over 5 runs at temperature 0.

## 11. Results: single mode passes H4 and H7 · 1:25

These are the Sprint 2 results, scored against the gold labels.

Single mode's F1 is 77.8%. Per-category gets 37.8%, and always answering yes gets 21.7%. Single mode's accuracy is 95.1%, against 72.0% for per-category and 87.8% for always answering no. Single mode gets 13 of 14 items right. Per-category gets 10, and the pattern oracle gets 9.

Single mode costs $0.014 per analysis and per-category costs $0.068, so it's 5 times cheaper. It isn't faster. Its p95 latency is 11.1 seconds and per-category's is 11.8, both over the 10-second target.

H7 passes. Single mode passes H1 to H5 and fails H6, and it's the first setup to pass H4. Per-category fails H4 and H6.

Kappa between our first labeller and a blind AI labeller is 0.76, from 78 of 84 pairs. Without the "unsure" answers they agree on 76 of 76. H7 also passes with our third labeller on the 6 Sprint 1 items. In Sprint 1, re-scored, accuracy was 72.2% while always-no had 83.3%, so H4 and H5 failed.

Some caveats. Each mode misses a different main category. Single mode calls the observer abstraction, and per-category never finds abstraction in the adapter. Single mode misses every secondary category, and our labellers used AI help. The run took 390 calls and $3.69, with 0 errors.

## 12. Team reflection · 0:55

First, what went well. The runner uses the extension's own code, so anyone can reproduce our numbers from the logged calls. The twins and the pre-registration kept us honest when results were bad. We fixed 7 lifecycle failures in one sprint and the retest passed 23 of 23. We also logged every call.

Now the hard parts. Most labels are "no", so a detector that never fires already scores well on accuracy, and per-category never beat that. The sample was small and synthetic, and the budget for everything was $11. We had one human labeller and then AI help. Some categories, like automation and compliance, can't be seen in one class.

What we learned is that stability was easy. Flips stayed at or under 2.8%. Getting the right answer was hard, and one payoff question in a single call is what worked.

## 13. Artefacts for new teams · 0:20

If a new team picks this up, everything is in the technicalcredit repo. There's the runner, the labelled twins and the labelling guide. The run folders let you re-score offline without paying for API calls. The repo also has the pre-registration, a pricing table, `CLAUDE.md` with our conventions, the README and the report draft.

## 14. Questions? · 0:10

To try it, install the `.vsix`, right-click a Java class and run Analyse for TC. Thanks for listening. I'm happy to take questions.

---

## Q&A prep

These answers use the numbers on the slides. If an answer uses a number that isn't on a slide, the source is given.

**Your second labeller is an AI. Doesn't that make the agreement circular?**
Partly, and the slide says so. The second labeller was an AI working blind, and the first used AI help. So the agreement shows the labelling guide gets applied the same way each time. It doesn't show that experts would agree. Two things help. Every disagreement was "unsure" against a definite answer. And re-scoring with either labeller changes no hypothesis outcome. Adding a human labeller working blind is on our follow-up list.

**Fourteen items is very small. Why trust the results?**
It is small, and we put that on the "difficult" list. The design makes up for some of it. The items come in 7 twin pairs, so each comparison controls for size and structure. We wrote the hypotheses down before running anything and scored them mechanically. Each of the 84 pairs is a majority over 5 runs. The results come from a controlled benchmark. We haven't tested on real projects yet. The open-source benchmark is the next step. OPRO stays switched off until we have about 20 items.

**Why does single mode do better?**
The payoff test asks whether the design's mechanism is actually used, so look-alikes get rejected. Per-category asks a separate yes or no question for each category, and it says yes whenever it sees the structure. Single mode also gives at most one verdict per class. In Sprint 1, 62% of per-category yeses named the wrong category. The trade-off is that single mode misses every secondary category.

**H6 failed. Is it too slow to use?**
Both modes missed the 10-second target for p95 latency. Single mode makes one call, but that call writes a longer answer than any single per-category call, and the per-category calls run in parallel. It's fine for a right-click with a progress bar. We pre-registered the 10-second target, though, so we report it as a fail. On the 6 Sprint 1 items alone, single mode's p95 was 9.6 seconds. That comes from `study/sprint-2-results.md` and wasn't pre-registered. Getting under 10 seconds is on the follow-up list.

**Where is the DeepSeek comparison?**
In Sprint 1, DeepSeek Flash and Pro had a better F1 than Sonnet. No model beat always-no. That result is in the Sprint 1 deck. We didn't run DeepSeek in Sprint 2 because its runner is still in an unmerged stash. We only report runs that anyone can reproduce from the repo. It's listed on the follow-ups slide.

**Isn't the high accuracy just the "no" labels?**
That's why we compare against always-no. Single mode is the first setup to beat it. F1 ignores true negatives, and it shows the same thing. Single mode is far ahead of always-yes.

**What was the bug in the video?**
The ADR's code link points two lines above the class. It only affects the line number in the link. The annotation and the ADR still point to each other correctly.
