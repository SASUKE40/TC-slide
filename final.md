---
theme: default
title: TC Detector · Final Presentation
deckLabel: TC Detector · Final
info: |
  Final presentation of the Technical Credit (TC) Detector VS Code extension:
  what we built, how it works, how we tested it, and what comes next.
author: TechnicalCredit team
layout: cover
colorSchema: dark
routerMode: hash
mdc: true
transition: slide-left
lineNumbers: false
drawings:
  persist: false
fonts:
  sans: Inter
  serif: Inter
  mono: JetBrains Mono
  provider: none
addons:
  - slidev-addon-timing-bar
  - '@alukach/slidev-addon-laser'
  - '@alukach/slidev-addon-hotkeys'
themeConfig:
  laserColor: '#FF7900'
  laserWidth: 6
  laserFade: 900
duration: 20min
timer: countdown
---

<div class="kicker c-orange">FINAL PRESENTATION</div>

# Technical Credit Detector

<p class="text-xl c-text2">Finding design decisions that pay off, and telling them from code that only looks the part.</p>

<div class="flex gap-4 mt-8">
  <div class="stat-mini"><span class="c-orange">1 call</span> per class, single-output mode</div>
  <div class="stat-mini"><span class="c-blue">14</span> twin items, pre-registered</div>
  <div class="stat-mini"><span class="c-green">κ 0.76</span> labeller agreement</div>
</div>

<div class="flex flex-col gap-1 mt-8 small c-text2">
  <div><b class="c-blue">What we did</b> · value, capabilities, demo, follow-ups</div>
  <div><b class="c-purple">Technical</b> · architecture, components, testing, reflection, artefacts</div>
</div>

<p class="small c-muted mt-5">TechnicalCredit team · Final review · Dec 2026</p>

---

<div class="part c-blue">WHAT WE DID · VALUE</div>

# Good design decisions are invisible

<div class="key mt-1">Technical Credit: "the <b>measurable benefit</b> arising from design or infrastructure decisions which, through deliberate investment or balanced trade-offs, create <b>enduring advantages for system evolution</b>" [ICSE 2026]. It is realised only when used [CACM].</div>

<div class="grid grid-cols-3 gap-4 mt-4">
  <div class="panel red">
    <div class="head c-red"><tabler-eye-off class="icon" /> The gap</div>
    <p class="small">Debt has SonarQube and code smells; credit has no tools. It is "invisible when successful". 74% of practitioners cite unclear ROI as the barrier.</p>
  </div>
  <div class="panel blue">
    <div class="head c-blue"><tabler-user-code class="icon" /> For developers</div>
    <p class="small">Right-click a Java class and get a reviewed, <b>compilable</b> <code>@TechnicalCredit</code> record of why the design pays off, linked to an ADR.</p>
  </div>
  <div class="panel purple">
    <div class="head c-purple"><tabler-flask class="icon" /> For R&amp;D</div>
    <p class="small">A <b>benchmark and harness</b> that measures whether an LLM can tell credit from look-alikes (RQ2) and does so consistently (RQ3).</p>
  </div>
</div>

<div class="insight mt-4">
  <div class="cue c-orange"><tabler-quote class="icon" /> The call</div>
  <div class="small">CACM asks for "tools that can automatically recognize and value TC". We built one, and the evidence to say how far it can be trusted.</div>
</div>

---

<div class="part c-blue">WHAT WE DID · CAPABILITIES</div>

# What we built

<div class="grid grid-cols-3 gap-3 mt-2 caps">
  <div class="panel orange"><div class="head c-orange"><tabler-pointer class="icon" /> Analyse for TC</div><p class="small">Right-click any Java class, interface, enum or record. Activates only for Java.</p></div>
  <div class="panel orange"><div class="head c-orange"><tabler-target class="icon" /> Single-output mode</div><p class="small">One call weighs 6 categories against a <b>payoff test</b>; at most one verdict, up to 2 ranked alternatives. Default.</p></div>
  <div class="panel blue"><div class="head c-blue"><tabler-file-code class="icon" /> Previewed annotation</div><p class="small"><code>benefit</code>, <code>conditions</code>, <code>signals</code>, <code>confidence</code>, <code>status</code> (TC-ADR vocabulary, starts <code>anticipated</code>).</p></div>
  <div class="panel blue"><div class="head c-blue"><tabler-checks class="icon" /> Accept / Dismiss</div><p class="small">Compiles on Accept; previews track edits, undo and reloads, and never delete real code.</p></div>
  <div class="panel purple"><div class="head c-purple"><tabler-file-description class="icon" /> ADRs, both ways</div><p class="small">Matches existing ADRs, and <b>Create ADR from Annotation</b> writes a MADR file with <code>tc-*</code> fields and links back.</p></div>
  <div class="panel green"><div class="head c-green"><tabler-chart-dots class="icon" /> Evaluation harness</div><p class="small"><code>npm run pilot</code>: run, report, pool, <code>agreement</code>, <code>blind-export</code>, <code>h7</code>, on the production path.</p></div>
</div>

<div class="key mt-3 small">Also: API key in SecretStorage, <code>TC_MODEL</code> / <code>TC_TEMPERATURE</code> and <code>analysisMode</code> settings, typed error messages, and a clean <code>.vsix</code>.</div>

---
class: wide
---

<div class="part c-blue">WHAT WE DID · DEMO 1</div>

# Credit twin vs. its look-alike

<div class="grid grid-cols-2 gap-4 mt-1 items-start">
  <figure class="fig">
    <div class="small c-green mb-1"><tabler-check class="icon" /> <code>strategy-credit</code>: flagged as configurability, with benefit, conditions, signals and a ranked alternative</div>
    <img src="/images/final/demo-credit-preview.png" class="shot" style="max-height: 285px" />
  </figure>
  <figure class="fig">
    <div class="small c-red mb-1"><tabler-x class="icon" /> <code>strategy-no-credit</code>: same <code>RateRule</code> shape, one hard-wired rule, "no TC detected"</div>
    <img src="/images/final/demo-look-alike-no-tc.png" class="shot" style="max-height: 285px" />
  </figure>
</div>

<div class="key mt-2 small">The twins open side by side. <b>Analyse for TC</b> on each: the credit twin's rule is chosen from configuration, so the payoff is reachable; the look-alike only has the structure, so single mode says no.</div>

---
class: wide
---

<div class="part c-blue">WHAT WE DID · DEMO 2</div>

# Accept, ADR, and the evaluation harness

<div class="grid gap-3 mt-1 items-start" style="grid-template-columns: 1fr 1fr 1.3fr">
  <figure class="fig">
    <div class="small c-text2 mb-1">① Accept: the annotation is real code, with a <b>Create ADR</b> lens</div>
    <img src="/images/final/demo-accepted.png" class="shot" />
  </figure>
  <figure class="fig">
    <div class="small c-text2 mb-1">② Create ADR: MADR with the TC fields, linked back</div>
    <img src="/images/final/demo-adr-created.png" class="shot" style="max-height: 175px" />
    <div class="small c-text2 mt-1 mb-1">Re-analysis matches the ADR:</div>
    <img src="/images/final/demo-adr-matched.png" class="shot" />
  </figure>
  <figure class="fig">
    <div class="small c-text2 mb-1">③ <code>npm run pilot -- report</code> (Sprint 1 re-score)</div>
    <img src="/images/final/demo-pilot-report.png" class="shot" />
    <div class="small c-text2 mt-2 mb-1"><code>npm run pilot -- agreement r2</code> (gold vs r2)</div>
    <img src="/images/final/demo-pilot-agreement.png" class="shot" />
  </figure>
</div>

<p class="src">Backup video (2:59): <a href="https://edward40.com/TC-slide/final/video/final-demo.mp4">edward40.com/TC-slide/final/video/final-demo.mp4</a></p>

---

<div class="part c-blue">WHAT WE DID · FOLLOW-UPS</div>

# Follow-up features

<div class="grid grid-cols-3 gap-3 mt-2 caps">
  <div class="panel purple"><div class="head c-purple"><tabler-books class="icon" /> 9th category</div><p class="small"><code>knowledge-preservation</code> (ADRs, rationale) to match the APSEC draft and TC-ADR.</p></div>
  <div class="panel blue"><div class="head c-blue"><tabler-git-branch class="icon" /> History-labelled benchmark</div><p class="small">OSS Java items: credit when later commits used the mechanism (a second implementation, a vendor swap).</p></div>
  <div class="panel green"><div class="head c-green"><tabler-thumb-up class="icon" /> Accept/Dismiss feedback</div><p class="small">Every decision is a free human label for tuning and evaluation.</p></div>
  <div class="panel orange"><div class="head c-orange"><tabler-adjustments class="icon" /> Run fixed OPRO</div><p class="small">Label-based fitness is ready; run it once the benchmark reaches about 20 items.</p></div>
  <div class="panel dim"><div class="head"><tabler-robot class="icon c-blue" /> Background agent</div><p class="small">Whole-repository crawl into a project TC inventory (Ian's suggestion).</p></div>
  <div class="panel dim"><div class="head"><tabler-user-check class="icon c-red" /> Human blind labeller</div><p class="small">Replace the AI labeller for a true inter-rater κ.</p></div>
</div>

<div class="key mt-3 small">Also on the list: the DeepSeek comparison on all 14 items (its runner is in an unmerged stash), reporting secondary categories in single mode, and latency under 10 s (H6).</div>

---

<div class="part c-purple">TECHNICAL · ARCHITECTURE</div>

# Architecture walkthrough

<div class="arch">

```mermaid
flowchart LR
  U["VS Code command<br/>Analyse for TC"] --> CTX["context/<br/>tree-sitter Java parser"]
  CTX --> DET["detectCredit.ts<br/>single or<br/>per-category"]
  DET --> PR["prompts/<br/>single-mode · heuristics"]
  PR --> CL["utils/claude.ts<br/>config · errors · usage"]
  CL --> API(("Claude"))
  DET --> ADR["ADR match<br/>findAdrs · adrPrompt"]
  DET --> PEND["comment/<br/>preview · Accept / Dismiss"]
  PEND --> NEW["createAdr.ts<br/>MADR + tc-* fields"]
  RUN["study/runner<br/>npm run pilot"] -.same path.-> CTX
```

</div>

<div class="grid grid-cols-3 gap-3 mt-2">
  <div class="panel dim"><p class="small"><b>vscode-free core</b>: <code>detectCredit</code>, prompts, parser and client have no <code>vscode</code> import, so Jest and the runner use them directly.</p></div>
  <div class="panel dim"><p class="small"><b>One production path</b>: the study measures the real detector, not a copy.</p></div>
  <div class="panel dim"><p class="small"><b>Logged calls</b>: requested and returned model, tokens and latency on every call.</p></div>
</div>

---

<div class="part c-purple">TECHNICAL · COMPONENTS 1</div>

# Context and prompts: per-category vs. single

<div class="grid grid-cols-3 gap-3 mt-2">
  <div class="panel blue">
    <div class="head c-blue"><tabler-binary-tree class="icon" /> Context building</div>
    <p class="small">tree-sitter walks from the cursor to the enclosing type and sends its source, imports and metrics. Only the <b>file name</b> is sent: a folder name once flipped a verdict.</p>
  </div>
  <div class="panel dim">
    <div class="head"><tabler-arrows-split class="icon c-orange" /> Per-category (Sprint 1)</div>
    <p class="small">8 parallel calls, one heuristic each; every "yes" is an annotation. In the pilot, 62% of yeses named <b>another</b> category, which the extension overwrote.</p>
  </div>
  <div class="panel orange">
    <div class="head c-orange"><tabler-target class="icon" /> Single-output (default)</div>
    <p class="small">One call, 6 categories, criteria reused verbatim. Payoff test: <i>which change gets cheaper, and is the mechanism used?</i> At most one verdict, 8× fewer calls.</p>
  </div>
</div>

<div class="grid grid-cols-2 gap-4 mt-3 items-center">
  <div class="key small">Why: re-scoring Sprint 1 by the model's <b>reported</b> category lifted F1 from 26.7% to 67% (exploratory). Single mode makes that the design, and Sprint 2 confirmed it: H7 passes.</div>
  <div class="small c-text2">Automation and compliance-readiness are out of scope for single mode: a single class cannot show them. Their prompts stay for per-category mode.</div>
</div>

---

<div class="part c-purple">TECHNICAL · COMPONENTS 2</div>

# Annotation lifecycle, ADRs and OPRO

<div class="grid grid-cols-3 gap-3 mt-2">
  <div class="panel blue">
    <div class="head c-blue"><tabler-refresh class="icon" /> Lifecycle</div>
    <ul class="small">
      <li>Ranges tracked through edits and undo</li>
      <li>Pending state persisted and re-verified on reopen</li>
      <li>Accept generates or upgrades <code>TechnicalCredit.java</code></li>
      <li>Parses old and new annotation syntax</li>
    </ul>
  </div>
  <div class="panel purple">
    <div class="head c-purple"><tabler-file-description class="icon" /> ADRs</div>
    <ul class="small">
      <li>Match: one follow-up call per candidate against <code>docs/</code> ADRs</li>
      <li>Create: asks for confidence, writes MADR with <code>tc-category</code>, <code>tc-benefit</code>, <code>tc-conditions</code>, <code>tc-evidence</code>, <code>tc-status</code>, <code>tc-code</code></li>
      <li>Annotation and ADR point at each other</li>
    </ul>
  </div>
  <div class="panel orange">
    <div class="head c-orange"><tabler-adjustments class="icon" /> OPRO</div>
    <ul class="small">
      <li>Old reward: self-consistency only. Both tuned prompts fired <b>0 of 30</b> times</li>
      <li>New fitness: pair F1 on a held-out split by twin pair; flip rate ≤ 5% as a constraint</li>
      <li>Blocked below 20 items, to avoid tuning on the test set</li>
    </ul>
  </div>
</div>

---

<div class="part c-purple">TECHNICAL · TESTING</div>

# Testing approach

<div class="grid grid-cols-2 gap-4 mt-2">
  <div class="panel green">
    <div class="head c-green"><tabler-test-pipe class="icon" /> Software tests</div>
    <ul class="small">
      <li><code>tsc:check</code>, <code>lint:check</code>, <code>format:check</code> on pull requests</li>
      <li>PR #3 passed all <b>229 tests in 18 offline Jest suites</b>, covering the Java parser, annotations and study metrics</li>
      <li>VS Code regression retest: 17/17 + 6/6 checks, from 10 pass / 7 fail</li>
      <li>2 additional live suites call the paid Claude API and run separately</li>
    </ul>
  </div>
  <div class="panel blue">
    <div class="head c-blue"><tabler-flask class="icon" /> Detector evaluation</div>
    <ul class="small">
      <li><b>Twins</b>: 7 pairs, a credit class and a size-matched look-alike, no comments or pattern names</li>
      <li><b>Labels</b>: <code>tc</code>, 6 categories, GoF patterns; guide built on the CACM payoff test</li>
      <li><b>Pre-registered</b> H1–H7, scored mechanically against always-no, always-yes and a pattern oracle</li>
      <li><b>Agreement</b> before adjudication; <b>model comparison</b> on the same items</li>
    </ul>
  </div>
</div>

<div class="key mt-3 small">The unit is the (item, category) pair: 14 items × 6 categories = 84 pairs, majority over 5 repeats at temperature 0.</div>

---

<div class="part c-purple">TECHNICAL · RESULTS</div>

# Results: single mode passes H4 and H7

<div class="grid grid-cols-5 gap-3 mt-1">
  <div class="panel green col-span-3">
    <div class="head small c-green">Sprint 2 · 14 items × 6 categories, gold labels</div>
    <table class="compact res-table"><tbody>
      <tr><th></th><th>Single</th><th>Per-cat.</th><th>Baseline</th></tr>
      <tr><td>Pooled F1</td><td class="win">77.8%</td><td>37.8%</td><td>always-yes 21.7%</td></tr>
      <tr><td>Accuracy</td><td class="win">95.1%</td><td>72.0%</td><td>always-no 87.8%</td></tr>
      <tr><td>Items right</td><td class="win">13/14</td><td>10/14</td><td>oracle 9/14</td></tr>
      <tr><td>Cost / analysis</td><td class="win">$0.014</td><td>$0.068</td><td>5× cheaper</td></tr>
      <tr><td>p95 latency</td><td class="bad">11.1 s</td><td class="bad">11.8 s</td><td>H6 target 10 s</td></tr>
    </tbody></table>
    <p class="small mt-1"><b class="c-green">H7 passes.</b> Single: H1–H5 pass, H6 fails, the first configuration to pass H4. Per-category: H4 and H6 fail.</p>
  </div>
  <div class="col-span-2 flex flex-col gap-3">
    <div class="panel dim">
      <div class="head small c-text2">Labeller agreement (raw)</div>
      <p class="small"><b class="c-green">κ 0.76</b>: 78/84 pairs, r1 vs <b>blind AI</b> r2. Excl. unsure 76/76; <code>tc</code> κ 1.00. No outcome changes under r1 or r2; H7 also passes under r3 on the 6 Sprint 1 items.</p>
    </div>
    <div class="panel dim">
      <div class="head small c-text2">Sprint 1 re-scored · 6 categories</div>
      <p class="small">F1 37.5% vs 28.6%, accuracy 72.2% vs always-no 83.3%: H4 and H5 failed.</p>
    </div>
  </div>
</div>

<div class="key mt-2 small"><b>Caveats</b>: each mode misses a different primary (single: observer as abstraction; per-category: no abstraction on adapter). Single mode misses every secondary yes. Labellers are AI-assisted. 390 calls, $3.69, 0 errors.</div>

---

<div class="part c-purple">TECHNICAL · REFLECTION</div>

# Team reflection

<div class="grid grid-cols-2 gap-4 mt-2">
  <div class="panel green">
    <div class="head c-green"><tabler-mood-smile class="icon" /> Went well</div>
    <ul class="small">
      <li><b>Runner on the production path</b>: every number is reproducible from raw calls</li>
      <li><b>Twins and pre-registration</b>: honest negative results, no moving goalposts</li>
      <li><b>Quick fixes</b>: 7 lifecycle failures to 23/23 passing in a sprint</li>
      <li><b>Logging</b>: measured cost, tokens and returned model for every call</li>
    </ul>
  </div>
  <div class="panel red">
    <div class="head c-red"><tabler-mood-confuzed class="icon" /> Difficult</div>
    <ul class="small">
      <li><b>Accuracy vs always-no</b>: most labels are "no", so a silent detector scores well; per-category never beat it</li>
      <li><b>Tiny sample</b>: 14 synthetic items; budget of $11 for everything</li>
      <li><b>Labellers</b>: one human, then AI-assisted; a human blind labeller is still owed</li>
      <li><b>Invisible categories</b>: automation and compliance can't be seen in one class</li>
    </ul>
  </div>
</div>

<div class="insight mt-3">
  <div class="cue c-orange"><tabler-bulb class="icon" /> Lesson</div>
  <div class="small">Stability was the easy part (≤ 2.8% flips). <b>Validity</b> was the hard part: per-category never beat always-no; asking one payoff question in one call did.</div>
</div>

---

<div class="part c-purple">TECHNICAL · ARTEFACTS</div>

# Artefacts for new teams

<div class="compact mt-1">

| Artefact | Where | Use it to |
| --- | --- | --- |
| Pilot runner + dataset | `src/study/`, `study/items/` (14 twins, gold + r1/r2/r3 labels) | Re-run or extend the benchmark |
| Labelling guide | `study/labelling-guide.md` | Label new items consistently, blind |
| Run folders | `study/runs/<run>/` (`calls.jsonl`, `results.md`) | Re-score offline, no API cost |
| Pre-registration | `study/README.md` (H1–H7, threats to validity) | Know what was promised before the runs |
| Pricing table | `src/study/pricing.ts` | Budget a run before paying for it |
| Conventions | `CLAUDE.md` (OPRO-tuned prompts, vscode-free core) | Avoid the traps we hit |
| README | install, test, run, data | Get the extension running in minutes |
| Report draft | <code>main.tex</code>: the twin-benchmark paper | Method, related work, threats to validity |

</div>

<p class="src">Repo: github.com/SASUKE40/technicalcredit · Decks: edward40.com/TC-slide/ (Sprint 1) and /TC-slide/final/</p>

---
layout: center
class: text-center
---

# Questions?

<p class="c-text2">Install the <code>.vsix</code>, right-click a Java class, and run <b>Analyse for TC</b>.</p>
<p class="small c-muted mt-3">References: technical.credit · Gorton, Bucaioni, Pelliccione, <i>Technical Credit</i>, CACM 68(2), 2025 · Bucaioni, Gorton, Pelliccione, ICSE 2026 SEIP · Gorton, TC-ADR Manager, LinkedIn 2026 · <i>Towards Automatic Identification of Technical Credit</i>, APSEC 2026 draft</p>
