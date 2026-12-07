# Final presentation: speaker script

Deck: `final.md` in SASUKE40/TC-slide, branch `finalSlidesEdit` (live at edward40.com/TC-slide/final/ once merged). 13 slides for one presenter, about 12 minutes, then questions. The targets assume about 150 spoken words a minute. Each demo slide also has about 30 seconds of live clicking.

| # | Slide | Target |
| --- | --- | --- |
| 1 | Technical Credit Detector | 0:20 |
| 2 | What we built, and why it matters | 1:10 |
| 3 | Credit twin vs. its look-alike | 1:30 |
| 4 | Accept, ADR, and the evaluation harness | 1:25 |
| 5 | Follow-up features | 0:50 |
| 6 | Architecture walkthrough | 0:45 |
| 7 | Context and prompts: per-category vs. single | 0:50 |
| 8 | ADRs and OPRO | 0:45 |
| 9 | Testing approach | 1:05 |
| 10 | Results: single mode passes H4 and H7 | 1:30 |
| 11 | Team reflection | 1:00 |
| 12 | Artefacts for new teams | 0:20 |
| 13 | Questions? | 0:10 |
| | **Total** | **11:40** |

**Before the talk:**

- Open the `tc-demo` workspace in VS Code with `strategy-credit/QuoteService.java` and `strategy-no-credit/QuoteService.java` side by side.
- Set the API key and put `analysisMode` on `single`.
- Open a terminal in the technicalcredit checkout.
- Open `final-demo.mp4` in a player and pause it at 0:00, so the fallback is one click away.

---

## 1. Technical Credit Detector · 0:20

Hi everyone. We're the TC VSCode Extension team, and this is our final presentation for the Technical Credit Detector. In short, it's a VS Code extension that spots design decisions that actually pay off, and it tries not to get fooled by code that only looks like it does.

I'll start with what we built and a quick demo, then get into how it works and how we tested it.

## 2. What we built, and why it matters · 1:10

A quick recap first, since we covered this in Sprint 1. Technical credit is the flip side of technical debt. It's the payoff from a good design decision, and it only counts once you actually use it. Debt has plenty of tools. Credit has basically none, and that's the gap we're going after.

In Sprint 1 we shipped the basics. You right-click a class, run Analyse for TC, get a preview annotation, and accept or dismiss it.

This sprint, three things are new. The big one is **single-output mode**, which is now the default. Instead of asking about each category separately, it makes one call that weighs all six categories against a payoff test, and it gives back at most one verdict. Second, **ADRs work both ways now**. We match annotations to existing ADRs, and you can also generate a new ADR straight from an annotation. Third, there's the **evaluation harness**, `npm run pilot`, which runs the same code the extension does.

So developers get a compilable record of why a design pays off, and researchers get a benchmark to check whether an LLM can tell real credit from look-alikes, and whether it answers the same way every time.

## 3. Credit twin vs. its look-alike · 1:30

Let me show you how this works. Every item in our benchmark is a pair of twins. On the left is `strategy-credit`, and on the right is `strategy-no-credit`. They both have a `RateRule` interface and a `QuoteService`, and they're about the same size.

> **Live:** in the left editor, put the cursor inside `QuoteService`, right-click and choose **Analyse for TC**. Point at the "Analysing for TC…" progress notification.

While that runs, look at how each one picks its pricing rule. On the left, the rules come in as a map and configuration decides which one is active. On the right, there's just one rule, hard-coded.

> **Live:** the green preview appears. Point at `category = "configurability"` and read the first line of `benefit` aloud. Hover the **Alternatives: 1. abstraction** CodeLens to show the reason.

It flags this one as configurability. The benefit says what you get out of it: operators can switch strategies without touching code or redeploying. The conditions say when that pays off, and the signals point at the code that backs it up. And down here, abstraction shows up as the runner-up.

> **Live:** in the right editor, put the cursor inside `QuoteService`, right-click and choose **Analyse for TC**. Point at the notification "no TC detected in class_declaration QuoteService". Nothing is inserted.

Now the look-alike. Same shape, but nothing in it actually uses that shape, so the detector says there's no credit. That difference is exactly what the benchmark is built to test.

> **Fallback:** if the analysis hasn't come back after about 20 seconds, or the network or the key fails, say "here's the recording" and play `final-demo.mp4` from **0:04 to 0:53**. That covers steps 1 to 5 of 16: the twins, the right-click, the preview, the alternatives and the look-alike. The slide shows the same two screens.

## 4. Accept, ADR, and the evaluation harness · 1:25

Now let's keep that annotation.

> **Live:** click **Dismiss** to show the preview goes away cleanly. Run **Analyse for TC** on the credit class again, then click **Accept**.

Dismiss leaves nothing behind. If I run it again, I get the same verdict, since we're at temperature 0. When I accept, the annotation turns into real code, and the extension adds `TechnicalCredit.java` so the project still compiles.

> **Live:** open `TechnicalCredit.java` and point at `confidence` and `status`. Go back to `QuoteService`, click the **Create ADR** lens and pick confidence 4.

Create ADR asks how confident I am, then writes an ADR into `docs/adr` with the technical credit fields filled in. The annotation now says `adr = "ADR-0001"`, and the ADR links back to the class.

And if I analyse a class that doesn't have an annotation yet, the detector finds this ADR, so the new preview is already linked to it.

> **Live:** switch to the terminal. Run `npm run pilot -- report` on the Sprint 1 re-scored run, then `npm run pilot -- agreement r2`.

Last piece is the harness. `report` prints the results table, and this one is the Sprint 1 re-score. `agreement` works out Cohen's kappa between two sets of labels, here our gold labels against our second labeller.

> **Fallback:** play `final-demo.mp4` from **0:58 to 1:36**, which covers re-analysis, Accept, the generated type and Create ADR. Then jump to **1:53** and play to **2:50**, which covers ADR matching, accepting the linked annotation, the pilot report and agreement. Skip **1:36 to 1:53**. That step shows a known bug: the ADR's code link points two lines above the class. If someone asks, say it's logged and it only affects the line number in the link. The full video is 2:59 long and is linked on the slide.

## 5. Follow-up features · 0:50

Here's where we'd take it next.

The first one is about categories we can't judge yet. The APSEC draft and TC-ADR have a ninth category, knowledge preservation, which covers things like ADRs and design rationale. We also skipped automation and compliance-readiness. All three have the same problem: you can't really judge them by looking at one class. So they belong with the background agent at the bottom, which would scan the whole repository. That one was Ian's idea.

We'd also like a benchmark built from open-source Java, labelled by whether later commits actually used the design. Every Accept and Dismiss click is basically a free label, so we'd collect those too. Our fixed OPRO is ready to run once the benchmark hits about 20 items. And we'd love an unassisted human expert to label the items, so we get a real inter-rater score.

Smaller things: reporting secondary categories in single mode, and getting under 10 seconds. A DeepSeek comparison on all 14 items is optional.

## 6. Architecture walkthrough · 0:45

Here's what happens after a right-click. The command hands the cursor position to `context/`, where a tree-sitter Java parser finds the class around it. Then `detectCredit.ts` runs either single or per-category mode, builds the prompt from `prompts/`, and calls Claude through `utils/claude.ts`. The result goes to ADR matching and to `comment/`, which handles the preview and Accept or Dismiss. `createAdr.ts` writes the ADR file.

The important thing is that the core never imports `vscode`. So the tests and the study runner can call it directly. That dotted line is the runner coming in at the same point as the command, which means the study measures the real detector, not a copy of it. And every call logs its model, tokens and latency.

## 7. Context and prompts: per-category vs. single · 0:50

For context, we send the class source, its imports and a few metrics. We only send the file name, not the folders, because in one test a folder name actually flipped the verdict.

You saw per-category mode in Sprint 1: eight parallel calls, one per category. The big problem we found there was that the model often named a different category than the one it was asked about, and the extension threw that away.

Single mode fixes that. It's one call covering six categories, with the same criteria, plus a payoff test. Basically: which change does this design make cheaper, and is that mechanism actually being used?

When we re-scored Sprint 1 using the category the model named, F1 jumped from about 27% to 67%. That was exploratory, so we tested it properly in Sprint 2 as H7, single mode versus per-category, and it passed. We skip automation and compliance-readiness here, because they're hard to judge from one class.

## 8. ADRs and OPRO · 0:45

On ADRs: matching makes one extra call for each candidate ADR in `docs/`. Creating one asks for your confidence and fills in all the `tc-` fields, and the annotation and ADR point at each other.

OPRO is what we used to tune prompts. The old reward only measured whether answers were stable, and it turned out both tuned prompts fired zero times out of thirty. So they were stable, but they never said yes. The new reward is F1 on a held-out set, split by twin pair, with the flip rate capped at 5%. It also refuses to run below 20 items, so we don't end up tuning on our test set.

The annotation lifecycle hasn't changed since Sprint 1, so I'll skip it.

## 9. Testing approach · 1:05

We split testing into what's free and what costs money.

On every pull request we run the type, lint and format checks. New this sprint, thanks to our teammate, we also run `npm run test:offline` in CI. That's 229 tests in 18 Jest suites, covering the parser, annotations, the extension and the study metrics. It needs no API key, so it runs on a fresh checkout. Before, the documented offline command only covered the study folder, so extension regressions could slip through.

The paid tests run on demand. The two Prototype suites that actually call Claude are now named `.live.test.ts`. The offline command skips them, and a full `npm test` still picks them up. Benchmark runs are paid too, but once a run is saved we can re-score it offline for free.

To check that the offline suite really catches problems, our teammate changed the default status from "anticipated" to "realised". The formatter and parser round-trip tests both failed, which is exactly what we wanted.

The two halves work together. The offline tests guard the code, the benchmark measures the detector, and since both use the same production path, a passing suite means we're benchmarking the code we actually ship. For the benchmark itself, we grew the Sprint 1 twin set from three pairs to seven and added H7. That gives us 84 item-and-category pairs, each a majority vote over five runs.

## 10. Results: single mode passes H4 and H7 · 1:30

Two hypotheses matter most here. H4 asks whether we beat trivial guessing, so better F1 than always saying yes and better accuracy than always saying no. H7 asks whether single mode beats per-category.

Single mode's F1 is 77.8%, against 37.8% for per-category and about 22% for always-yes. Accuracy is 95%. That beats always-no at about 88%, which per-category never managed. Single mode gets 13 of 14 items right, compared to 10 for per-category and 9 for the pattern oracle.

It's also five times cheaper, about a cent and a half per analysis. It isn't faster, though. Both modes are a little over our 10-second target, so H6 fails.

Overall, H7 passes, and single mode is the first setup we've had that passes H4.

On the right, agreement between our two labellers is a kappa of 0.76. All the disagreements were "unsure" versus a definite answer, and swapping labellers doesn't change any outcome.

A few caveats. Each mode misses a different main category. Single mode never reports secondary categories. And our labels were made with AI help. The whole run was 390 calls, under four dollars, with no errors.

## 11. Team reflection · 1:00

What went well: because the runner uses the extension's own code, every number here can be reproduced from the logged calls. Writing our hypotheses down beforehand kept us honest when results came back bad. We also fixed seven lifecycle failures in one sprint and logged cost and tokens for every call.

What was hard: most labels are "no", so a detector that never fires already looks accurate, and per-category never beat that. The sample size is small, 14 synthetic items, on an $11 budget for everything. And on labelling, honestly, none of us has senior Java design-pattern expertise, so we consulted LLMs while labelling. That's why an expert labeller is on our follow-up list. Some categories also just can't be seen in one class.

The main lesson: stability turned out to be easy, with at most about 3% of answers flipping. Getting the right answer was the hard part, and asking one payoff question in a single call is what finally worked.

## 12. Artefacts for new teams · 0:20

If another team picks this up, everything's in the technicalcredit repo: the runner, the labelled twins, the labelling guide, and the saved runs, so you can re-score without paying for API calls. There's also the pre-registration, a pricing table, `CLAUDE.md` with our conventions, the README and the report draft.

## 13. Questions? · 0:10

If you want to try it, install the `.vsix`, right-click a Java class and run Analyse for TC. Thanks for listening, and we're happy to take questions.

---

## Q&A prep

These answers use the numbers on the slides. If an answer uses a number that isn't on a slide, the source is given.

**Your labellers used AI help. Doesn't that make the agreement circular?**
Partly, and the slides say so. We didn't have senior Java design-pattern expertise on the team, so we consulted LLMs while labelling. The agreement shows our labelling guide gets applied consistently. It doesn't show that experts would agree. Two things help: every disagreement was "unsure" against a definite answer, and re-scoring with either labeller changes no hypothesis outcome. Getting an unassisted human expert to label the items is on our follow-up list.

**Fourteen items is a small sample. Why trust the results?**
It is small, and we put that on the "difficult" list. The design makes up for some of it. The items come in 7 twin pairs, so each comparison controls for size and structure. We wrote the hypotheses down before running anything and scored them mechanically. Each of the 84 pairs is a majority over 5 runs. These are results on a controlled benchmark, not real projects yet. The open-source benchmark is the next step, and OPRO stays off until we have about 20 items.

**What's new in the test setup?**
`npm run test:offline` now runs on every pull request with Node 22 and no API key: 18 suites, 229 tests. The two paid Prototype suites are named `.live.test.ts`, so the offline command skips them and `npm test` still runs all 20. We checked it works by changing the default annotation status, which broke the formatter and parser round-trip tests.

**Why does single mode do better?**
The payoff test asks whether the design's mechanism is actually used, so look-alikes get rejected. Per-category asks a separate yes or no question for each category, and it tends to say yes whenever it sees the structure. Single mode also gives at most one verdict per class. The trade-off is that it misses every secondary category.

**H6 failed. Is it too slow to use?**
Both modes missed the 10-second p95 target. Single mode makes one call, but that call writes a longer answer, while the per-category calls run in parallel. It's fine for a right-click with a progress bar, but we pre-registered 10 seconds, so we report it as a fail. On the 6 Sprint 1 items alone, single mode's p95 was 9.6 seconds. That comes from `study/sprint-2-results.md` and wasn't pre-registered.

**Where is the DeepSeek comparison?**
In Sprint 1, DeepSeek Flash and Pro had a better F1 than Sonnet, but no model beat always-no. That's in the Sprint 1 deck. We didn't rerun it in Sprint 2 because its runner is still in an unmerged stash, and we only report runs anyone can reproduce from the repo. It's listed as optional on the follow-ups slide.

**Isn't the high accuracy just the "no" labels?**
That's exactly why we compare against always-no. Single mode is the first setup to beat it. F1 ignores true negatives, and it tells the same story: single mode is far ahead of always-yes.

**What was the bug in the video?**
The ADR's code link points two lines above the class. It only affects the line number in the link. The annotation and the ADR still point to each other correctly.
