# AI Share of Voice Question Page — Agentic Narration Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a monitor-agent narration card to the AI Share of Voice question
page (`page-question.jsx`) that explains, using the page's real data, why the
brand does/doesn't have visibility on a question and how it compares to the
competitor currently winning it — replacing the existing bare "Close this gap
with content agent" button with a richer, always-visible digest.

**Architecture:** A set of pure functions compute the narrative and the two
CTA payloads from data already assembled on the page (`question`, `trend`,
`comparison`). A new `QuestionDigest` presentational component renders the
result inside a `.card` matching the existing `AnalystDigest` visual pattern
(Summary page). No new dependencies, no changes outside
`page-question.jsx` and `styles.css`.

**Tech Stack:** Plain React (loaded via Babel-in-browser, no build step), no
test framework installed in this repo — see Global Constraints.

## Global Constraints

- This repo has no `package.json`, no test runner, and no bundler — `.jsx`
  files are transformed by Babel at page-load time in the browser. There is
  no way to `import`/`require` a `.jsx` file under plain Node.
- Because of this, pure-logic verification in this plan runs against a
  **scratch copy** of the candidate code under plain Node (`node --check` /
  `node script.mjs`) before the same code is pasted into `page-question.jsx`.
  Scratch files are temporary — never committed.
- UI verification uses the browser preview tooling against the running
  static site (routes `/ai-share-of-voice/skilling-q-e` and
  `/ai-share-of-voice/skilling-q-a`), per the spec's Verification section.
- Reuse existing globals/exports as-is — do not modify `copilot.jsx`,
  `components/agent-work.jsx`, or `page-summary.jsx`. `copilot.ask(text)`
  takes a single string argument; `Routes.content` and `navigate` come from
  `useRoute()`, already destructured in `PageQuestion`.
- Match existing code style in `page-question.jsx`: `const`/arrow functions,
  double quotes, no semicolon-free style — copy the surrounding file's
  conventions exactly.

---

### Task 1: Narrative and CTA-text pure functions

**Files:**
- Modify: `page-question.jsx` (insert new functions after `buildComparisonData`, i.e. after line 208, before `parseTrackingId`)

**Interfaces:**
- Consumes: nothing from other tasks (first task).
- Produces (for Task 3 to call):
  - `buildQuestionNarrative({ brandUrl, question, hasHit, trend, comparison, platforms }) -> { body, gapSummary }`
    - `question`: `{ sov: number, rank: number, citations: number }`
    - `trend`: `{ xLabels: string[], series: { name: string, color: string, data: number[] }[] } | undefined`
    - `comparison`: array of `{ domain: string, you: boolean, scores: Record<string, number>, ranks: Record<string, number> }` (shape produced by the existing `buildComparisonData`)
    - `platforms`: `string[]` (pass the existing `PLATFORMS` constant)
    - Returns `body` (string, the narrative paragraph) and `gapSummary` (string, a short phrase describing the competitive gap, used by Task 3's content-agent brief)
  - `buildAskWhyQuestion({ brandUrl, hasHit, questionText, rank }) -> string`

- [ ] **Step 1: Write a scratch verification script**

Create `/tmp/question-narrative-check.mjs`:

```js
import assert from "node:assert/strict";

const PLATFORMS = ["gemini", "chatgpt", "claude"];

function averageScore(entry, platforms) {
  const scores = platforms.map((p) => entry.scores[p] || 0);
  return scores.reduce((a, b) => a + b, 0) / platforms.length;
}

function platformLabel(p) {
  return p === "chatgpt" ? "ChatGPT" : p.charAt(0).toUpperCase() + p.slice(1);
}

function platformsWhereBrandLeads(youEntry, platforms) {
  const ranks = platforms.map((p) => youEntry.ranks[p]).filter((r) => r != null);
  if (ranks.length === 0) return [];
  const best = Math.min(...ranks);
  return platforms.filter((p) => youEntry.ranks[p] === best);
}

function findLosingPlatform(youEntry, comparison, platforms) {
  for (const p of platforms) {
    const yourRank = youEntry.ranks[p];
    if (yourRank == null || yourRank > 1) {
      const rival = comparison.find((c) => !c.you && c.ranks[p] === 1);
      if (rival) {
        return { platform: p, rivalDomain: rival.domain, rivalScore: rival.scores[p] || 0, yourScore: youEntry.scores[p] || 0 };
      }
    }
  }
  return null;
}

function buildQuestionNarrative({ brandUrl, question, hasHit, trend, comparison, platforms }) {
  if (!hasHit) {
    const rival = (comparison || []).find((c) => !c.you) || null;
    if (rival) {
      const avg = averageScore(rival, platforms);
      return {
        body: `${brandUrl} isn't cited by any tracked model for this question. ${rival.domain} leads with ${avg.toFixed(1)}% average share — publishing content built around this question is the fastest way into the answer set.`,
        gapSummary: `${rival.domain} leads with ${avg.toFixed(1)}% average share while ${brandUrl} has none`,
      };
    }
    return {
      body: `${brandUrl} isn't cited by any tracked model for this question yet. No competitor citations were found either — this looks like an open opportunity.`,
      gapSummary: "No visibility — question not answered by any tracked model",
    };
  }

  const youEntry = comparison.find((c) => c.you);

  if (trend) {
    const youSeries = trend.series.find((s) => s.name === brandUrl) || trend.series[0];
    const first = youSeries.data[0];
    const last = youSeries.data[youSeries.data.length - 1];
    const leadPlatforms = youEntry ? platformsWhereBrandLeads(youEntry, platforms) : [];
    const leadText = leadPlatforms.length > 0
      ? `now ranking #1 on ${leadPlatforms.map(platformLabel).join(" and ")}`
      : `now at #${question.rank} overall`;
    const losing = youEntry ? findLosingPlatform(youEntry, comparison, platforms) : null;
    const gapText = losing
      ? ` ${losing.rivalDomain} still edges ahead on ${platformLabel(losing.platform)} at ${losing.rivalScore.toFixed(1)}% vs ${losing.yourScore.toFixed(1)}% — a slight edit to the comparison angle could close that last gap.`
      : "";
    return {
      body: `${brandUrl}'s share has grown from ${first.toFixed(1)}% to ${last.toFixed(1)}% over the last ${trend.xLabels.length} scans, ${leadText}.${gapText}`,
      gapSummary: losing
        ? `${losing.rivalDomain} leads on ${platformLabel(losing.platform)} at ${losing.rivalScore.toFixed(1)}% vs ${losing.yourScore.toFixed(1)}%`
        : `${brandUrl} leads across tracked platforms`,
    };
  }

  const rival = comparison.find((c) => !c.you) || null;
  const rivalText = rival
    ? ` ${rival.domain} leads at ${averageScore(rival, platforms).toFixed(1)}% — worth a closer look at what's earning them the citation.`
    : "";
  return {
    body: `${brandUrl} holds ${question.sov.toFixed(1)}% share and ranks #${question.rank} with ${question.citations} citation${question.citations !== 1 ? "s" : ""} this scan.${rivalText}`,
    gapSummary: rival
      ? `${rival.domain} leads at ${averageScore(rival, platforms).toFixed(1)}% average share`
      : `${brandUrl} holds the only tracked citation this scan`,
  };
}

function buildAskWhyQuestion({ brandUrl, hasHit, questionText, rank }) {
  return hasHit
    ? `Why does ${brandUrl} rank #${rank} for "${questionText}"?`
    : `How can ${brandUrl} get cited for "${questionText}"?`;
}

// --- fixtures mirroring page-question.jsx's real data shapes ---

const skillingQE = {
  brandUrl: "skilling.com",
  question: { sov: 9.2, rank: 1, citations: 2 },
  hasHit: true,
  trend: {
    xLabels: ["Mar 2", "Mar 8", "Mar 15", "Mar 22", "Mar 29", "Apr 5"],
    series: [
      { name: "skilling.com", color: "var(--accent)", data: [0, 0, 4.2, 6.8, 8.1, 9.2] },
      { name: "ig.com", color: "var(--fg-muted)", data: [6.5, 7.1, 7.4, 7.9, 8.0, 8.3] },
      { name: "tradingview.com", color: "var(--fg-faint)", data: [4.8, 5.2, 5.6, 6.0, 6.2, 6.4] },
    ],
  },
  comparison: [
    { domain: "skilling.com", you: true, scores: { gemini: 9.2, chatgpt: 8.6, claude: 8.4 }, ranks: { gemini: 1, chatgpt: 1, claude: 2 } },
    { domain: "ig.com", you: false, scores: { gemini: 7.8, chatgpt: 8.1, claude: 9.5 }, ranks: { gemini: 2, chatgpt: 2, claude: 1 } },
  ],
  platforms: PLATFORMS,
};

const narrativeE = buildQuestionNarrative(skillingQE);
assert.match(narrativeE.body, /grown from 0\.0% to 9\.2%/);
assert.match(narrativeE.body, /now ranking #1 on Gemini and ChatGPT/);
assert.match(narrativeE.body, /ig\.com still edges ahead on Claude at 9\.5% vs 8\.4%/);
assert.match(narrativeE.gapSummary, /ig\.com leads on Claude at 9\.5% vs 8\.4%/);

const skillingQANoHit = {
  brandUrl: "skilling.com",
  question: { sov: 0, rank: 0, citations: 0 },
  hasHit: false,
  trend: undefined,
  comparison: [
    { domain: "jpmorgan.com", you: false, scores: { gemini: 38.57 }, ranks: { gemini: 1 } },
  ],
  platforms: PLATFORMS,
};

const narrativeA = buildQuestionNarrative(skillingQANoHit);
assert.match(narrativeA.body, /isn't cited by any tracked model for this question\./);
assert.match(narrativeA.body, /jpmorgan\.com leads with 12\.9% average share/);
assert.match(narrativeA.gapSummary, /jpmorgan\.com leads with 12\.9% average share while skilling\.com has none/);

const narrativeNoData = buildQuestionNarrative({
  brandUrl: "skilling.com",
  question: { sov: 0, rank: 0, citations: 0 },
  hasHit: false,
  trend: undefined,
  comparison: [],
  platforms: PLATFORMS,
});
assert.match(narrativeNoData.body, /No competitor citations were found either/);

assert.equal(
  buildAskWhyQuestion({ brandUrl: "skilling.com", hasHit: true, questionText: "Skilling vs IG Index: which is better for commodity trading?", rank: 1 }),
  'Why does skilling.com rank #1 for "Skilling vs IG Index: which is better for commodity trading?"?'
);
assert.equal(
  buildAskWhyQuestion({ brandUrl: "skilling.com", hasHit: false, questionText: "What is the gold price outlook for 2025 and how does it work?", rank: 0 }),
  'How can skilling.com get cited for "What is the gold price outlook for 2025 and how does it work?"?'
);

console.log("all assertions passed");
```

- [ ] **Step 2: Run the scratch script and confirm it fails before the real implementation exists elsewhere**

This script is self-contained (defines its own copy of the functions), so
run it directly — it should already pass since the implementation is
written inline here. This step exists to catch fixture/assertion mistakes
before the code is trusted enough to paste into the real file.

Run: `node /tmp/question-narrative-check.mjs`
Expected: prints `all assertions passed` with exit code 0. If any
`assert.match`/`assert.equal` throws, fix the fixture numbers or the
function logic in the scratch file (re-derive the expected string by hand
from the fixture) until it passes — do not loosen an assertion to match
a wrong output.

- [ ] **Step 3: Copy the verified functions into `page-question.jsx`**

Insert after `buildComparisonData` (page-question.jsx:208), before
`function parseTrackingId(trackingId) {` (page-question.jsx:210):

```jsx
function averageScore(entry, platforms) {
  const scores = platforms.map((p) => entry.scores[p] || 0);
  return scores.reduce((a, b) => a + b, 0) / platforms.length;
}

function platformLabel(p) {
  return p === "chatgpt" ? "ChatGPT" : p.charAt(0).toUpperCase() + p.slice(1);
}

function platformsWhereBrandLeads(youEntry, platforms) {
  const ranks = platforms.map((p) => youEntry.ranks[p]).filter((r) => r != null);
  if (ranks.length === 0) return [];
  const best = Math.min(...ranks);
  return platforms.filter((p) => youEntry.ranks[p] === best);
}

function findLosingPlatform(youEntry, comparison, platforms) {
  for (const p of platforms) {
    const yourRank = youEntry.ranks[p];
    if (yourRank == null || yourRank > 1) {
      const rival = comparison.find((c) => !c.you && c.ranks[p] === 1);
      if (rival) {
        return { platform: p, rivalDomain: rival.domain, rivalScore: rival.scores[p] || 0, yourScore: youEntry.scores[p] || 0 };
      }
    }
  }
  return null;
}

function buildQuestionNarrative({ brandUrl, question, hasHit, trend, comparison, platforms }) {
  if (!hasHit) {
    const rival = (comparison || []).find((c) => !c.you) || null;
    if (rival) {
      const avg = averageScore(rival, platforms);
      return {
        body: `${brandUrl} isn't cited by any tracked model for this question. ${rival.domain} leads with ${avg.toFixed(1)}% average share — publishing content built around this question is the fastest way into the answer set.`,
        gapSummary: `${rival.domain} leads with ${avg.toFixed(1)}% average share while ${brandUrl} has none`,
      };
    }
    return {
      body: `${brandUrl} isn't cited by any tracked model for this question yet. No competitor citations were found either — this looks like an open opportunity.`,
      gapSummary: "No visibility — question not answered by any tracked model",
    };
  }

  const youEntry = comparison.find((c) => c.you);

  if (trend) {
    const youSeries = trend.series.find((s) => s.name === brandUrl) || trend.series[0];
    const first = youSeries.data[0];
    const last = youSeries.data[youSeries.data.length - 1];
    const leadPlatforms = youEntry ? platformsWhereBrandLeads(youEntry, platforms) : [];
    const leadText = leadPlatforms.length > 0
      ? `now ranking #1 on ${leadPlatforms.map(platformLabel).join(" and ")}`
      : `now at #${question.rank} overall`;
    const losing = youEntry ? findLosingPlatform(youEntry, comparison, platforms) : null;
    const gapText = losing
      ? ` ${losing.rivalDomain} still edges ahead on ${platformLabel(losing.platform)} at ${losing.rivalScore.toFixed(1)}% vs ${losing.yourScore.toFixed(1)}% — a slight edit to the comparison angle could close that last gap.`
      : "";
    return {
      body: `${brandUrl}'s share has grown from ${first.toFixed(1)}% to ${last.toFixed(1)}% over the last ${trend.xLabels.length} scans, ${leadText}.${gapText}`,
      gapSummary: losing
        ? `${losing.rivalDomain} leads on ${platformLabel(losing.platform)} at ${losing.rivalScore.toFixed(1)}% vs ${losing.yourScore.toFixed(1)}%`
        : `${brandUrl} leads across tracked platforms`,
    };
  }

  const rival = comparison.find((c) => !c.you) || null;
  const rivalText = rival
    ? ` ${rival.domain} leads at ${averageScore(rival, platforms).toFixed(1)}% — worth a closer look at what's earning them the citation.`
    : "";
  return {
    body: `${brandUrl} holds ${question.sov.toFixed(1)}% share and ranks #${question.rank} with ${question.citations} citation${question.citations !== 1 ? "s" : ""} this scan.${rivalText}`,
    gapSummary: rival
      ? `${rival.domain} leads at ${averageScore(rival, platforms).toFixed(1)}% average share`
      : `${brandUrl} holds the only tracked citation this scan`,
  };
}

function buildAskWhyQuestion({ brandUrl, hasHit, questionText, rank }) {
  return hasHit
    ? `Why does ${brandUrl} rank #${rank} for "${questionText}"?`
    : `How can ${brandUrl} get cited for "${questionText}"?`;
}
```

- [ ] **Step 4: Sanity-check the file still parses**

Run: `node --check <(npx --yes @babel/cli --presets @babel/preset-react page-question.jsx) 2>&1 || true`

This project has no Babel CLI installed and no build step (JSX is
transformed live in-browser), so a full parse check isn't available from
the command line. Instead, visually confirm the inserted block is valid
JS (no JSX inside it — it's pure functions) and re-read the diff:

Run: `git diff page-question.jsx`
Expected: the four functions above appear, correctly indented, immediately
before `function parseTrackingId`, with no stray braces or missing commas.

- [ ] **Step 5: Remove the scratch file and commit**

```bash
rm /tmp/question-narrative-check.mjs
git add page-question.jsx
git commit -m "feat: add pure narrative/CTA-text builders for question digest"
```

---

### Task 2: Digest card CSS

**Files:**
- Modify: `styles.css:8020-8022` (immediately after the existing `.aw-summary-digest-fix:hover` rule)

**Interfaces:**
- Consumes: nothing.
- Produces: CSS classes `.aw-question-digest-title`, `.aw-question-digest-fix`, `.aw-question-digest-fix:hover` for Task 3 to reference in JSX `className`s.

- [ ] **Step 1: Confirm the exact insertion point**

Run: `grep -n "aw-summary-digest" styles.css`
Expected:
```
8020:.aw-summary-digest-title { margin-top: 4px; }
8021:.aw-summary-digest-fix { color: var(--accent); border-color: var(--accent-soft); }
8022:.aw-summary-digest-fix:hover { background: var(--accent-soft); border-color: var(--accent); }
```

- [ ] **Step 2: Add the new rules**

Insert immediately after line 8022 in `styles.css`:

```css
.aw-question-digest-title { margin-top: 4px; }
.aw-question-digest-fix { color: var(--accent); border-color: var(--accent-soft); }
.aw-question-digest-fix:hover { background: var(--accent-soft); border-color: var(--accent); }
```

- [ ] **Step 3: Verify the rules are present and well-formed**

Run: `grep -n "aw-question-digest" styles.css`
Expected: three new lines shown, matching Step 2 exactly, each a
single-line rule ending in `}`.

- [ ] **Step 4: Commit**

```bash
git add styles.css
git commit -m "feat: add CSS for question-page analyst digest card"
```

---

### Task 3: `QuestionDigest` component, wiring, and header CTA removal

**Files:**
- Modify: `page-question.jsx`
  - Add `QuestionDigest` component (near the other small components, after `LlmPanel`, page-question.jsx:260)
  - Modify `PageQuestion` body: add `askWhy` and rename/extend `closeGapWithContent` to `fixWithContent` (page-question.jsx:314-329), remove the header's inline CTA button (page-question.jsx:389-393), render `<QuestionDigest />` after the header (page-question.jsx:395)

**Interfaces:**
- Consumes: `buildQuestionNarrative`, `buildAskWhyQuestion` from Task 1 (same file, same module scope — no import needed). `PLATFORMS` (page-question.jsx:174, existing). `copilot` global (existing global per file's top comment) — same access pattern already used elsewhere in the app for `copilot.ask()`.
- Produces: nothing consumed by later tasks (last task).

- [ ] **Step 1: Add the `QuestionDigest` component**

Insert after the `LlmPanel` component (page-question.jsx:260), before
`const PageQuestion = () => {`:

```jsx
const QuestionDigest = ({ narrative, onAskWhy, onFixWithContent }) => (
  <section className="card aw-question-digest mb-24" data-od-id="question-analyst-digest">
    <div className="card-header">
      <div>
        <span className="t-eyebrow">Visibility analyst · monitor agent</span>
        <h2 className="t-h3 aw-question-digest-title">This question's read</h2>
      </div>
      <Icon name="bar-chart" size={16} className="t-faint" />
    </div>
    <div className="card-body">
      <p className="t-sm t-muted">{narrative.body}</p>
      <div className="row gap-8 mt-16">
        <button type="button" className="btn btn-ghost btn-sm" onClick={onAskWhy}>
          Ask GAIO why
        </button>
        <button type="button" className="btn btn-outline btn-sm aw-question-digest-fix" onClick={onFixWithContent}>
          Fix with content agent
        </button>
      </div>
    </div>
  </section>
);
```

- [ ] **Step 2: Compute the narrative and wire the two actions inside `PageQuestion`**

Replace the block from `const closeGapWithContent = () => {` through its
closing `};` (page-question.jsx:314-329) with:

```jsx
  const narrative = useMemo(
    () => buildQuestionNarrative({
      brandUrl: meta.url,
      question: question || { sov: 0, rank: 0, citations: 0 },
      hasHit,
      trend,
      comparison,
      platforms: PLATFORMS,
    }),
    [meta.url, question, hasHit, trend, comparison]
  );

  const askWhy = () => {
    const q = buildAskWhyQuestion({ brandUrl: meta.url, hasHit, questionText, rank: question?.rank || 0 });
    if (typeof window.copilot?.ask === "function") window.copilot.ask(q);
  };

  const fixWithContent = () => {
    const topic = questionText;
    const brief = {
      source: "question",
      topic,
      question: topic,
      goal: hasHit ? `Improve ranking on: ${topic}` : `Win visibility on: ${topic}`,
      brand: brandId,
      locale: `${meta.lang} · ${meta.loc}`,
      queries: [topic.toLowerCase()],
      gap: narrative.gapSummary,
    };
    window.GAIO_PENDING_BRIEF = brief;
    try { localStorage.setItem("gaio.content.pendingBrief", JSON.stringify(brief)); } catch {}
    navigate(Routes.content);
  };
```

Note: `trend` and `comparison` are already computed above this point in
`PageQuestion` (page-question.jsx:279-280) — no new state needed.
`window.copilot` matches how other pages in this app invoke the copilot
rail (per the shared agentic vocabulary found in `copilot.jsx`); if the
global is named differently, use `grep -n "copilot.ask" page-summary.jsx`
to confirm the exact call site pattern and match it exactly before this
step is considered done.

- [ ] **Step 3: Remove the header's inline CTA and render the digest**

Replace (page-question.jsx:389-393):

```jsx
            {!hasHit && (
              <button type="button" className="btn btn-ghost btn-sm mt-8" onClick={closeGapWithContent}>
                <Icon name="zap" size={12} /> Close this gap with content agent
              </button>
            )}
          </div>
        </header>
```

with:

```jsx
          </div>
        </header>

        {question && <QuestionDigest narrative={narrative} onAskWhy={askWhy} onFixWithContent={fixWithContent} />}
```

Per the spec's edge cases, the digest must not render when `question` is
not found (`findQuestion` returned `null`) — `narrative` is still safely
computed in Step 2 thanks to the `question || { sov: 0, rank: 0,
citations: 0 }` fallback, but it is only ever rendered when a real
question exists.

- [ ] **Step 4: Update the `motion-enter` step numbers**

Every section after the header currently increments `motion-enter-N`
based on whether `showComparison` is true. Since `QuestionDigest` is a new
section between the header and the comparison section, bump every
subsequent `motion-enter-N` by one. Update page-question.jsx:398, 494, 522,
552 (the `showComparison`, rankings, responses, and back-link sections):

```jsx
        {showComparison && (
          <section className="question-compare mb-24 motion-enter motion-enter-3" data-od-id="question-compare">
```

```jsx
        <section className={`question-rankings mb-24 motion-enter${showComparison ? " motion-enter-4" : " motion-enter-3"}`} data-od-id="question-rankings">
```

```jsx
        <section className={`question-responses motion-enter${showComparison ? " motion-enter-5" : " motion-enter-4"}`} data-od-id="question-responses">
```

```jsx
        <div className={`question-back motion-enter${showComparison ? " motion-enter-6" : " motion-enter-5"}`}>
```

Also give `QuestionDigest`'s wrapping `<section>` its own motion class —
update Step 1's markup to:

```jsx
  <section className="card aw-question-digest mb-24 motion-enter motion-enter-2" data-od-id="question-analyst-digest">
```

(this requires `QuestionDigest` to accept the className as-is since it's
static — no prop needed, it's hardcoded like the header's `motion-enter-1`).

- [ ] **Step 5: Start the preview server and load the visible+trend state**

Use `preview_start` (per this project's `.claude/launch.json`, or create
one pointing at the static file server this project already uses if none
exists — check `preview_list` first for an already-running server before
starting a new one).

Navigate to `/ai-share-of-voice/skilling-q-e`.

Expected (verify via `preview_snapshot` and `preview_screenshot`):
- A card titled "This question's read" appears directly under the page
  header, above "Score comparison".
- Its paragraph reads: "skilling.com's share has grown from 0.0% to 9.2%
  over the last 6 scans, now ranking #1 on Gemini and ChatGPT. ig.com
  still edges ahead on Claude at 9.5% vs 8.4% — a slight edit to the
  comparison angle could close that last gap."
- Two buttons: "Ask GAIO why" and "Fix with content agent".
- The old standalone "Close this gap with content agent" button is gone
  from the header (it only ever appeared in the no-hit case, so also
  confirm via the next step that it's gone there too).

- [ ] **Step 6: Verify the actions on the visible+trend state**

Click "Fix with content agent" (`preview_click`), then check via
`preview_eval`:

```js
window.GAIO_PENDING_BRIEF
```

Expected: an object with `goal: "Improve ranking on: Skilling vs IG Index: which is better for commodity trading?"` and
`gap: "ig.com leads on Claude at 9.5% vs 8.4%"`, and the page has
navigated to the content route (check via `preview_network` or
`preview_snapshot` showing the content page's layout).

Navigate back to `/ai-share-of-voice/skilling-q-e`, click "Ask GAIO why",
and confirm (via `preview_snapshot`) the copilot rail opens with the
question "Why does skilling.com rank #1 for \"Skilling vs IG Index: which
is better for commodity trading?\"?" pre-filled or sent.

- [ ] **Step 7: Verify the no-visibility state**

Navigate to `/ai-share-of-voice/skilling-q-a`.

Expected (`preview_snapshot`):
- The digest card renders with the no-hit narrative referencing the top
  fallback-ranking domain (verify exact domain/percentage against
  whatever `RANKINGS["skilling-q-a"]` currently contains for the
  highest-scoring row — this is `jpmorgan.com` at the time this plan was
  written, giving "jpmorgan.com leads with 12.9% average share").
- No standalone CTA button remains in the header — only the digest's two
  buttons.
- Click "Fix with content agent" and confirm via `preview_eval` that
  `window.GAIO_PENDING_BRIEF.goal` is `"Win visibility on: What is the
  gold price outlook for 2025 and how does it work?"` and `.gap` is the
  narrative's `gapSummary` (the "jpmorgan.com leads with 12.9%..." string,
  not the old hardcoded "No visibility — question not answered..." string
  — that string now only appears in the true no-comparison-data branch,
  which this route doesn't hit).

- [ ] **Step 8: Check the browser console for errors**

Run `preview_console_logs` with `level: "error"`.
Expected: empty — no React warnings (e.g. missing `key` props, undefined
reads) introduced by this change.

- [ ] **Step 9: Commit**

```bash
git add page-question.jsx
git commit -m "feat: agentic narration digest on AI Share of Voice question page"
```
